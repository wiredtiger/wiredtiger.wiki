<font color=blue>Summary: there's some trickiness here, but not a lot of code changes.  I've written almost all of this, and unless I've missed something significant, it's going to be less than 500 lines of code, including tests (not counting the code changes that have already gone into the truncate branch).</font>

### WT_REF
Add a new transaction ID to the WT_REF structure:
```
struct __wt_ref {
        WT_PAGE *page;
        void *addr;
        union {
                uint64_t recno;
                void *key;
        } u;
        wt_txnid_t txnid;
        volatile WT_PAGE_STATE state;
};
```
<font color=green>Mistake: I originally placed the additional transaction ID in the WT_REF union.  That doesn't work because the union's recno/key fields are set for all internal pages (we still need a search key) even when the page isn't in memory.  The good news is this doesn't increase the size of the WT_REF on 64-bit machines, it stays at 32B.</font>

### WT_TXN
Change the WT_TXN structure to include an additional list of modifications, the modifications the transaction has made to WT_REF structures:

```
struct __wt_txn {
        ...
        WT_REF **ref;
        size_t ref_alloc;
        u_int ref_count;
};
```
Add a new function:
```
__wt_txn_modify_ref(WT_SESSION_IMPL *session, WT_REF *ref);
```
that behaves like __wt_txn_modify but stores a pointer to a WT_REF structure instead of a pointer to a wt_txnid_t;

### Truncate
The session.truncate operation takes the following steps to delete an on-disk leaf page:
```
if (WT_ATOMIC_CAS(ref.state, WT_REF_DISK, WT_REF_READING)) {
        ref.txnid = session->txn.txnid;
        ret = __wt_txn_modify_ref(ref);
        __wt_page_modify_init(session, page);
        __wt_page_modify_set(page);
        WT_PUBLISH(ref.state, WT_REF_DELETED);
}
```
We have to "modify" the page while we have it "locked", we're not in a serialized routine.

Note: if we go down this path, we probably want to rename WT_REF_READING to be WT_REF_TRANSITION or something else, we're not using it exclusively for reading pages any more.

<font color=green>Michael: I've reviewed the WT_REF_LOCKED state and the only problem I see is the code in __evict_page_request_walk() that blindly sets WT_REF_LOCKED regardless of the previous state.   If we changed that code to only set WT_REF_LOCKED if the previous state was WT_REF_MEM, I think we can think of WT_REF_LOCKED as a general "lock this WT_REF structure state", but I want you to review and agree.  It also seems to me we would replace WT_REF_READING with WT_REF_LOCKED?</font>

<font color=green>We should also consider what happens if a second truncate overlaps the first.  My inclination is we treat it like we do a cursor read: if a second or subsequent truncate can see the first truncate's change, we skip the page, otherwise we fall back to instantiating the page and letting them fight it out (slowly).</font>

### Truncate rollback:

Change __wt_txn_rollback to additionally walk the list of WT_REF's the operation has modified, and revert the pages to WT_REF_DISK if they have not been instantiated by a read, or clean up the pages if they have been instantiated by a read.

```
for entries in WT_TXN.ref:
    for (;;) {
        /* The page has never been instantiated. */
        if (WT_ATOMIC_CAS(ref.state, WT_REF_DELETED, WT_REF_READING)) {
                XXX:
                Is it OK if these changes just disappear?

                WT_PUBLISH(ref.state, WT_REF_DISK);
        }
        /* The page was instantiated. */
        if (WT_ATOMIC_CAS(ref.state, WT_REF_MEM, WT_REF_READING)) {
                Every non-insert/append item on the page will have a
                WT_UPDATE structure with the truncate's transaction ID:
                set each of them to WT_TXN_ABORT.

                WT_PUBLISH(ref.state, WT_REF_MEM);
        }
        /*
         * The page state better be WT_REF_READING: the page cannot be
         * evicted, it's got an active transaction on it, so the only
         * thing that can happen is it's being instantiated.  Yield the
         * processor and wait for the state to settle down.  This means
         * that we're spinning on I/O, but truncation rollback combined
         * with another thread reading should be sufficiently rare that
         * we don't care.
         */
         yield();
    }
```

<font color=green>Call out that we're spinning while I/O is going on.</font>

### Truncate commit
Truncate commit requires no changes.

### Read operations

If a reading thread encounters a WT_REF structure in a WT_REF_DELETED state, it has to read the page and make the page look like each row was individually deleted.   This happens if there's a random reach (searching the tree), or cursor iteration where the results of the "deleted" operation aren't visible to the cursor).

```
        /*
         * Attempt to set the state to WT_REF_READING; if successful, we've
         * won the race, read the page.
         */
        if (WT_ATOMIC_CAS(ref->state, WT_REF_DISK, WT_REF_READING))
                previous_state = WT_REF_DISK;
        else if (WT_ATOMIC_CAS(ref->state, WT_REF_DELETED, WT_REF_READING))
                previous_state = WT_REF_DELETED;

        Read the page from disk
        Instantiate the page in memory

        /*
         * If the page was deleted, make the page look like each row was
         * individually deleted.
         */
        if (previous_state == WT_REF_DELETED) {
                Mark the page dirty.

                for each entry on the page create a WT_UPDATE structure
                        the WT_UPDATE structure is marked "deleted"
                        the WT_UPDATE structure txn ID is WT_REF.txnid
        }

        WT_PUBLISH(ref.state, WT_REF_MEM);
```

### Cursor reads

Cursor iterators have the information available to avoid reading a page if the deleted records are visible to them: if walking a page and we find a WT_REF_DELETED slot, test if the deleted records are visible to us, in which case we skip the slot instead of instantiating it, at the cost of an atomic swap:

```
        /*
         * Do a simple test first, avoid the atomic operation unless it's
         * demonstrably necessary.
         */
        if (ref->state != WT_REF_DELETED)
                return (0);

        /*
         * It's possible the state is changing underneath us, we could race
         * between checking for a deleted state and looking at the stored
         * transaction ID to see if the delete is visible to us.  Lock down
         * the structure.
         */
        if (!WT_ATOMIC_CAS(ref->state, WT_REF_READING, WT_REF_DELETED))
                return (0);

        skip-the-page = __wt_txn_visible(session, ref->txnid) ? 1 : 0;

        WT_PUBLISH(ref->state, WT_REF_DELETED);
```

### Reconciliation

If reconciliation encounters a WT_REF structure in a WT_REF_DELETED state, use the WT_REF.txnid value to determine if the change is visible.  If the change is visible, treat the page as empty, if the change is not visible, treat the page as on-disk.

There is a general "is a child page modified" function reconciliation uses I think it needs to look something like this:

```
static inline int
__page_modified(
    WT_SESSION_IMPL *session, WT_REF *ref, WT_PAGE **rpp, int *skipp)
{
        WT_RECONCILE *r;

        r = session->reconcile;
        *rpp = ref->page;
        
        for (;; __wt_yield())
                switch (ref->state) {
                case WT_REF_DISK:
                case WT_REF_READING:
                        /* On disk or being read, not modified by definition. */
                        return (0);
                case WT_REF_DELETED:
                        /*
                         * Lock down the WT_REF and decide if any deleted page
                         * is visible to this reconciliation.
                         */
                        if (!WT_ATOMIC_CAS(
                            ref->state, WT_REF_DELETED, WT_REF_READING))
                                break;
                        if (__wt_txn_visible(session, ref->txnid))  
                                *skipp = 0;
                        else {
                                r->upd_skipped = 
                                *skipp = 1;
                        }
                        WT_PUBLISH(ref->state, WT_REF_DELETED);
                        return (1);
                case WT_REF_EVICT_FORCE:
                case WT_REF_EVICT_WALK:
                case WT_REF_MEM:
                        /* In-memory states, check page's modify structure. */
                        return (ref->page->modify == NULL ? 0 : 1);
                case WT_REF_LOCKED:
                        /* In transition, wait for page's state to settle. */
                default:
                        break;
                }
}
```

<font color=green>I've expanded on this code to include the spin until a page is resolved.  The problem here is if we've done a truncate, then subsequently a reading thread is forcing us to instantiate the page, and then a checkpoint happens, the checkpoint potentially waits on the page to be read.  I think I'm OK with that because the checkpoint is waiting on lots of write I/O, what's a bit more read I/O going to matter?</font>

### Notes on concurrent operations

<table>
<tr><th>Phase</th><th>cursor access</th><th>checkpoint</th><th>LRU eviction</th><th>truncate</th></tr>

<tr>
<td><b>truncate in progress</b></td>
<td>if truncate not visible, instantiate page creating WT_UPDATEs</td>
<td>if truncate visible treat as empty, else previous on-disk version</td>
<td>ignore</td>
<td>if truncate not visible, instantiate page creating WT_UPDATEs</td>
</tr>

<tr>
<td><b>truncate rolling back</b></td>
<td>if page not in-memory: reset to disk<br>if page in-memory: reset WT_UPDATEs</td>
<td>no special case</td>
<td>ignore</td>
<td>no special case</td>
</tr>

<tr>
<td><b>truncate committed</b></td>
<td>create empty page</td>
<td>treat as empty</td>
<td>evict</td>
<td>no special case</td>
</tr>
</table>

<font color=green>The "create an empty page" section is going to be tricky; we don't have to worry about this until the truncation is committed.  When the truncation is committed, the next checkpoint will discard the underlying blocks, but that can obviously race with reads.  The test is difficult: the read would have to know that (a) the truncation has committed, and (b) a checkpoint has discarded the blocks.  I suspect the simpler solution is to not try and create an empty page, instead, make sure the original page isn't discarded until the page has been evicted, that lets us always fall back to the slower "instantiate the page" solution at the cost of having to evict all the way up the tree to get all of our pages free'd.</font>
