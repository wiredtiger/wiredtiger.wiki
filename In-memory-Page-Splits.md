Imagine each internal page has an array of pointers, each of which point to a WT_REF structure.  The WT_REF structures are allocated in chunks (so, there's an initial set when the page is read into memory), and then each time the page splits, a new set are allocated.  The WT_REF chunks are not sorted in any way, but the array of pointers to WT_REF structures is in key-sort order.

So, something like this:

    WT_PAGE_MODIFY {
        WT_REF *child_ref[];     /* Allocated arrays of
    } modify;                         WT_REFs for split pages */

    WT_PAGE {
        WT_REF *index[];         /* Child pages in collation order */ 

        WT_REF orig_ref[10];     /* Array of WT_REFs for
    } page;                            original child pages */


When the page is read into memory, page.orig_ref is populated with the 10 children pages (L1 ... L10), referenced by this internal page:

    parent.index[0] = &parent.orig_ref[0]
    ...
    parent.index[9] = &parent.orig_ref[9]

Then, imagine L5 splits into 3 new pages

1. initially, L5's WT_REF is `parent.orig_ref[4]`, and `parent.index[4] = &parent.orig_ref[4]`.
1. a new array is allocated to hold the WT_REF arrays in the modify structure
1. a new array is allocated to hold the WT_REFs for 3 new pages
1. at the end of step 3, `parent.modify.child_ref[0]` is an array of 3 WT_REF structures.
1. a new parent.index is allocated at size 12 ((10 - 1) original pages + 3 new pages)
1. `page.index[0...3]` are unchanged, `page.index[3] = &page.orig_ref[3]`
1. `page.index[4...6]` point to elements in `page.modify.child_ref[0]`, `page.index[4] = &page.modify.child_ref[0][0]`
1. `page.index[7...11]` point to the elements in `page.orig_ref, `page.index[7] = &page.orig_ref[5]`


The atomic update point for splitting a page is the reference to the parent's page.index field, that is, the act of splitting completes when page.index is updated with the newly allocated and initialized array.

###Splitting leaf pages:
####Serialization

For a page to split, the split page's WT_REF state is WT_REF_LOCKED, and we know no thread of control holds a hazard pointer on the page.   Any thread of control attempting to access the page will block, waiting on the page's WT_REF state to revert to WT_REF_MEM.

Additionally because we've locked eviction out of the parent , we've set the parent page's WT_REF state to WT_REF_LOCKED. That helps us not at all, as a thread of control descending the tree may acquire a hazard pointer on the parent then sleep, and we can race with that thread.  It might be possible to (1) lock the parent, (2) wait for hazard pointers in the parent to drain, (3) lock the split page, but that would require quite a bit of restructuring, as we don't know a  page will split until long after we've locked it.

There are 3 types of page access to worry about, eviction, cursor-next/previous operations, and random search.

####Eviction
Eviction requires neither the page we're splitting, nor the parent page of the page being split can be considered for eviction.

We'll solve this problem by setting the parent page's WT_REF entry from WT_REF_MEM to WT_REF_LOCKED; I believe we can do that as soon as we start splitting the page, there aren't any interesting constraints on when and how that gets done as far as I know.   If the parent page's WT_REF.state value isn't WT_REF_MEM, we wait for it, it shouldn't be set to anything other than WT_REF_MEM anyway, and any other state should be short-lived.

####Cursor movements and random search
Cursor movements require any next/previous movement between pages not use an out-of-date version of the page we're splitting. The way this works in the current system, a thread of control moving between pages will hazard pointer couple one leaf page with another leaf page.   In the example, a thread holds a hazard pointer on L4, and attempts to exchange that hazard pointer for a hazard pointer on page L5.

Random search requires any search down through the tree not use an out-of-date version of the page we're splitting.   The way this works in the current system, a thread of control descending the tree will hazard pointer couple the parent page and the child page. In the example, a thread holds a hazard pointer on the parent and attempts to exchange that hazard pointer for a hazard pointer on page L5.

In other words, cursor-movement and random-search are the same, except for the hazard pointer we're swapping for the new page.

We'll solve this problem by introducing a new state in the split page's WT_REF, WT_REF_SPLIT.  Any thread of control waiting on that WT_REF will eventually see the split state, and will have to re-evaluate its procedural state.   In the case of a search, the thread of control could restart its search from the current parent page (or from the top of the tree).  In the case of a cursor movement, the thread of control has to repeat its test for the logically "next" WT_REF.

This is a hard question for the design: are we guaranteed any thread of control will either access the old page, acquiring a hazard pointer and blocking a split, or be blocked on the page's state and eventually see a WT_REF_SPLIT state, causing re-evaluation.

####Order of operations:
1. Lock the page to be evicted.  (I'm saying "evicted", because this doesn't happen when a page is reconciled, only on eviction, that's the only time the page is truly locked down.   I think it's still an open question when these kinds of splits should happen.)
1. Split the page into N pages.
1. Allocate a new WT_PAGE.index field for the parent and initialize it.
1. Atomically set the parent page's index field to the new version (repeat until operation succeeds).
1. Change the split page's original WT_REF state from WT_REF_LOCKED to WT_REF_SPLIT, blocked threads proceed.

###Splitting internal pages:
Eventually, an internal page will become large enough we want to split it.  Splitting an internal page deepens the tree by creating a new set of internal pages referenced by the original page, and an additional complication: child pages for that internal page have a pointer to their parent, and those parent pointers have to be updated.

For example, imagine internal page N, that references 1,000 child pages.   To split N, we create 10 pages of the same type as N, and move 100 of the WT_REF objects onto each page.  Page N's WT_PAGE.index is updated to reference those 10 created pages.

####Order of operations:
1. Split the internal page's contents into N pages.
    * Some locking is probably advisable to avoid simultaneous splits, but I don't yet see a reason the page needs to be locked down from access.
    * This split implies the creation of full-blown internal Btree pages, that is, exactly as if an internal page was read from backing storage.
1. Build a new WT_PAGE.child_ref array entry which contains WT_REF objects for the newly created pages.
1. Build a new WT_PAGE.index array which references the WT_REF objects for the newly created pages.
1. Atomically set the parent page's WT_PAGE.index field to the new version.
1. Walk the newly created pages, and for every in-memory WT_REF, update the WT_REF.page.parent field to point to their new parent, one of the newly created pages.

Obviously, there's a race between steps 4 and 5, where a page's parent pointer references the page two-levels up.  This is safe because we can detect it: any cursor moving through the original internal page's children will eventually use its parent pointer in order to find its WT_REF structure.   If the parent pointer has been updated, it will find it.  If the parent pointer has not been updated, the cursor will fail to find its WT_REF structure, at which point, it has to wait for its parent pointer to be updated with the new value, at which point it can proceed and will find its WT_REF.   This requires none of the newly created pages be themselves split until the original split has completed updating all of the WT_REF.page fields.

###Problems:
* Freeing previous WT_PAGE.index memory: I don't yet have any solution to knowing when it's safe to remove the parent's original index array; they won't be that large, and so could be discarded when the page is discarded, but I'd prefer something better.
* Checkpoints: if we change the in-memory structure such that there are literally different internal/leaf page sets, the two-pass checkpoint process may have problems.
* The code to figure out the "next" or "previous" WT_REF just got more complicated (the current procedure, where each page contains a WT_REF pointer to its WT_REF entry no longer works, that pointer will have to go away).  We can obviously do a linear scan of the parent's page.index array until we find "our" page, and then move to the next/previous slot.  Alternatively, we could store an offset "hint" in the page to replace the WT_REF pointer, which should almost always work (unless a page before it in the WT_REF array has split).

###Notes:
* Search: instead of a loop doing a binary search through an array of fixed-size WT_REF objects, it's doing a binary search through an array of references to fixed-size objects.   This will certainly cost us performance, and it's inside the inner loop of the btree search function.
* Leaking WT_REF structures; we waste a WT_REF structure per split (it goes out of service, marked with WT_REF_SPLIT, and is never used again); that shouldn't matter.
* Page discards: during page discard, we discard all of the allocated chunks by walking the page's list in the WT_PAGE_MODIFY structure.


### Concurrency analysis

Attempt at a conflict matrix for this design, for discussion:

| | search | next / prev | lru walk | checkpoint | split internal | evict/split child | reading | evict
--- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:
search | | | | | | | X | X
next / prev | | | | | | | X | X
lru walk | | | | | | | | X
checkpoint | | | | X | X | X | | X
split internal | | | | X | X | X | X | X
evict/split child | | | | X | X | X | X | X
reading | X | X | | | X | X | X | X
evict | X | X | X | X | X | X | X | X

The idea is that "X" marks operations that can't happen to the same page concurrently.  We currently enforce some of these at different levels: e.g., there is only ever one checkpoint active in the whole system, whereas eviction uses page states and hazard pointers to get exclusive access to a page.

"lru walk" is the pass through a file by the eviction server to find eviction candidates.

"split internal" is an operation to split an internal page without evicting it (we don't currently do this: instead, we try to avoid creating internal pages that are "too big" by stopping merges once they reach a certain size).

"evict/split child" means access to a parent page while a child page is being evicted or split while in cache.  We don't know when we start eviction whether a page will split or not, so these cases are difficult to separate.

A few things to note about this:

* we currently have interactions between LRU walks and some other operations: they don't block, exactly, but the `WT_REF_EVICT_WALK` state adds complexity to an operation that should be almost equivalent to a cursor walk apart from skipping over pages that can't be evicted.

* if I am understanding correctly, we could not evict two pages with the same parent in this design, in case both split.  We could relax that somewhat (e.g., for read-only pages), but it is a constraint we don't have now.

* if we switch parent pages to `WT_REF_LOCKED`, that will block searches (and possibly new scans starting?): I don't think that is the intention.