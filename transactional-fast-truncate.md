### WT_REF
Change the WT_REF union to support an additional field, a transaction ID:
```
struct __wt_ref {
        ...
        union {
                uint64_t recno;
                void *key;
                wt_txnid_t txnid;
        } u;
};
```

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
        ref.u.txnid = txnid;
        ret = __wt_txn_modify_ref(ref);
        WT_PUBLISH(ref.state, WT_REF_DELETED);
}
```

Note: if we go down this path, we probably want to rename WT_REF_READING to be WT_REF_TRANSITION or something else, we're not using it exclusively for reading pages any more.

### Truncate rollback:

Change __wt_txn_rollback to additionally walk the list of WT_REF's the operation has modified, and revert the pages to WT_REF_DISK if they have not been instantiated by a read, or clean up the pages if they have been instantiated by a read.  The tricky part is if they are in the process of being read: as we can't detect that state, we have to wait for the page to settle.   Presumably truncate rollback is rare enough that wouldn't be a problem?

```
for entries in WT_TXN.ref:
        if (WT_ATOMIC_CAS(ref.state, WT_REF_DELETED, WT_REF_READING)) {
                XXX:
                Is it OK if these changes just disappear?

                WT_PUBLISH(ref.state, WT_REF_DISK);
        }

        if (WT_ATOMIC_CAS(ref.state, WT_REF_MEM, WT_REF_READING)) {
                Every non-insert/append item on the page should have a
                WT_UPDATE structure with the truncate's transaction ID,
                set each of them to WT_TXN_ABORT.

                WT_PUBLISH(ref.state, WT_REF_MEM);
        }

        XXX:
        The page state had better be WT_REF_READING, and we're
        waiting on a reading thread to instantiate the page.
        sleep(1);
        retry the same entry again.
```

### Truncate commit
Truncate commit requires no changes.

### Read operations
If a reading thread encounters a WT_REF structure in a WT_REF_DELETED state:

```
if (WT_ATOMIC_CAS(ref.state, WT_REF_DELETED, WT_REF_READING))
        Read the page from disk 
        Instantiate the page in memory

        for each entry on the page create a WT_UPDATE structure
                the WT_UPDATE structure is marked "deleted"
                the WT_UPDATE structure txn ID is WT_REF.u.txnid

        WT_PUBLISH(ref.state, WT_REF_MEM);
```

### Cursor reads

Cursor operations have the information available to avoid reading a page if the deleted records are visible: if we're walking a page and we find a WT_REF_DELETED slot, we can test if the deleted records are visible to us, in which case we skip the slot instead of instantiating it, at the cost of an atomic swap:

```
if (WT_ATOMIC_CAS(ref.state, WT_REF_DELETED, WT_REF_READING)) {
        set is-visible flag;
        WT_PUBLISH(ref.state, WT_REF_DELETED);
}
if (is-visible)
        skip page
else
        instantiate page
```

Alternatively, if this is rare, we could let cursors always instantiate the pages, even if it's to discover none of the records are visible.

### Reconciliation

If reconciliation encounters a WT_REF structure in a WT_REF_DELETED state:

Use the WT_REF.u.txnid value to determine if the change is visible: if the change is visible, treat the page as empty, if the change is not visible, treat the page as on-disk.

There are two problems here:

First, we can't trust the WT_REF.state value unless we reset the state to WT_REF_READING, so it's something like:
```
if (ref.state == WT_REF_DELETED && WT_ATOMIC_CAS(ref.state, WT_REF_DELETED, WT_REF_READING)) {
        set is-visible flag;
        WT_PUBLISH(ref.state, WT_REF_DELETED);
}
if (is-visible)
        ignore page
else
        it's an on-disk page
```

Second, if the state is WT_REF_READING, we can no longer say the page hasn't been modified, we have to wait until the state settles to WT_REF_MEM or WT_REF_DELETED (then check the usual information).  That means reconciliation is spinning on a page state, waiting for a read to finish instantiating the page.  That is pretty unlikely to happen, but it's certainly possible.

### Notes on concurrent operations

<table>
<tr><th>Phase</th><th>cursor access</th><th>checkpoint</th><th>LRU eviction</th><th>truncate</th></tr>
<tr><td><b>truncate in progress</b></td><td>read page<br>instantiate <code>WT_UPDATE</code>s</td><td>treat as clean</td><td>ignore</td><td>?</td></tr>
<tr><td><b>truncate rolling back</b></td><td>?</td><td>treat as clean</td><td>ignore</td><td>?</td></tr>
<tr><td><b>truncate committed</b></td><td>create empty page</td><td>treat as empty</td><td>ignore</td><td>treat as empty<br>i.e., ignore</td></tr>
</table>
