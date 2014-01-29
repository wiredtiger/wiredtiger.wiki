Imagine each internal page has an array of pointers, each of which point to a WT_REF structure.  The WT_REF structures are allocated in chunks (so, there's an initial set when the page is read into memory), and then each time the page splits, a new set are allocated.  The WT_REF chunks are not sorted in any way, but the array of pointers to WT_REF structures is in key-sort order.

So, something like this:

    WT_PAGE_MODIFY {
        WT_REF *child_ref[];     /* Allocated arrays of
    } modify;                         WT_REFs for split pages */

    WT_PAGE {
        WT_REF *child[];         /* Child pages in collation order */ 

        WT_REF original[10];     /* Array of WT_REFs for
    } page;                            original child pages */


When the page is read into memory, page.original is populated with the 10 children pages (L1 ... L10), referenced by this internal page:

    parent.child[0] = &parent.original[0]
    ...
    parent.child[9] = &parent.original[9]

Then, imagine L5 splits into 3 new pages

1. initially, L5's WT_REF is `parent.original[4]`, and `parent.child[4] = &parent.original[4]`.
2. a new array is allocated to hold the WT_REF arrays in the modify structure
3. a new array is allocated to hold the WT_REFs for 3 new pages
4. at the end of step 3, `parent.modify.child_ref[0]` is an array of 3 WT_REF structures.
5. a new parent.child is allocated at size 12 ((10 - 1) original pages + 3 new pages)
6. `page.child[0...3]` are unchanged, `page.child[3] = &page->original[3]`
7. `page.child[4...6]` point to elements in `page.modify.child_ref[0]`, `page.child[4] = &page.modify.child_ref[0][0]`
8. `page.child[7...11]` point to the elements in `page.original, `page.child[7] = &page->original[5]`


The atomic update point for splitting a page is the reference to the parent's page.child field, that is, the act of splitting completes when page.child is updated with the newly allocated and initialized array.

### Serialization

Here's what we know:

For a page to split, the split page's WT_REF state is WT_REF_LOCKED, and we know no thread of control holds a hazard pointer on the page.   Any thread of control attempting to access the page will block, waiting on the page's WT_REF state to revert to WT_REF_MEM.

Additionally because we've locked eviction out of the parent , we've set the parent page's WT_REF state to WT_REF_LOCKED. That helps us not at all, as a thread of control descending the tree may acquire a hazard pointer on the parent then sleep, and we can race with that thread.  It might be possible to (1) lock the parent, (2) wait for hazard pointers in the parent to drain, (3) lock the split page, but that would require quite a bit of restructuring, as we don't know a  page will split until long after we've locked it.

There are 3 types of page access to worry about, eviction, cursor-next/previous operations, and random search.

### Eviction
Eviction requires neither the page we're splitting, nor the parent page of the page being split can be considered for eviction.

We'll solve this problem by setting the parent page's WT_REF entry from WT_REF_MEM to WT_REF_LOCKED; I believe we can do that as soon as we start splitting the page, there aren't any interesting constraints on when and how that gets done as far as I know.   If the parent page's WT_REF.state value isn't WT_REF_MEM, we wait for it, it shouldn't be set to anything other than WT_REF_MEM anyway, and any other state should be short-lived.

### Cursor movements and random search
Cursor movements require any next/previous movement between pages not use an out-of-date version of the page we're splitting. The way this works in the current system, a thread of control moving between pages will hazard pointer couple one leaf page with another leaf page.   In the example, a thread holds a hazard pointer on L4, and attempts to exchange that hazard pointer for a hazard pointer on page L5.

Random search requires any search down through the tree not use an out-of-date version of the page we're splitting.   The way this works in the current system, a thread of control descending the tree will hazard pointer couple the parent page and the child page. In the example, a thread holds a hazard pointer on the parent and attempts to exchange that hazard pointer for a hazard pointer on page L5.

In other words, cursor-movement and random-search are the same, except for the hazard pointer we're swapping for the new page.

We'll solve this problem by introducing a new state in the split page's WT_REF, WT_REF_SPLIT.  Any thread of control waiting on that WT_REF will eventually see the split state, and will have to re-evaluate its procedural state.   In the case of a search, the thread of control could restart its search from the current parent page (or from the top of the tree).  In the case of a cursor movement, the thread of control has to repeat its test for the logically "next" WT_REF.

This is a hard question for the design: are we guaranteed any thread of control will either access the old page, acquiring a hazard pointer and blocking a split, or be blocked on the page's state and eventually see a WT_REF_SPLIT state, causing re-evaluation.

### Order of operations:
1. Lock the page to be evicted.  (I'm deliberately using "evicted" here, because this doesn't happen when a page is reconciled, it only happens on eviction, that's the only time the page is truly locked down.   I think it's still an open question when these kinds of splits should happen.)
2. Split the page into N pages.
3. Lock the parent to avoid eviction entering it (spin until we successfully change WT_REF_MEM to WT_REF_LOCKED).
4. Allocate a new WT_PAGE.child field for the parent and initialize it.  (We could do this before the parent lock, but that implies the possibility of racing with another thread attempting to split up into the same parent.   We could also do this by some other locking mechanism, I'd rather not do the malloc & initialization of the parent's child field while holding the parent page locked.)
5. Reset the parent page's child field to the new version.
6. Unlock the parent page.
7. Change the split page's original WT_REF state from WT_REF_LOCKED to WT_REF_SPLIT, blocked threads proceed.

### Miscellaneous notes:
* Search: instead of a loop doing a binary search through an array of fixed-size WT_REF objects, it's doing a binary search through an array of references to fixed-size objects.   This will certainly cost us performance, and it's inside the inner loop of the btree search function.
* Freeing previous WT_PAGE.child memory: I don't see any easy solution to knowing when it's safe to remove the parent's original child array. I'm leaning toward some kind of generational value set as threads enter/exit the library (which is swatting gnats with sledgehammers and Michael hates), but I don't see anything easier/simpler.
* Leaking WT_REF structures; we waste a WT_REF structure per split (it goes out of service and is never used again), I'm not going to worry about it.
* Page discards: during page discard, we discard all of the allocated chunks by walking the page's list in the WT_PAGE_MODIFY structure.
* I believe this design allows us to continue to use a (WT_REF *) from the page, the only change is we can't use it to figure out the "next" or "previous" WT_REF, that code just got a bunch more complicated.  I haven't thought about it in detail, but I'm wondering if we can't store information in the WT_CURSOR that gives us what we need.
