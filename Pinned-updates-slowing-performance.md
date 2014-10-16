# What is this page

This page attempts to describe a performance issue with some WiredTiger workloads.

# Problem description

If there are updates in the cache that are required to satisfy a transaction snapshot they must remain available.

At the moment this causes two issues:

1. If a page has an update that is required by a transaction when it grows large enough to trigger forced eviction. We will continually attempt to reconcile the page (and fail) due to the old update.
1. If a transaction lives for a long time updates can grow to fill the entire cache, which will mean WiredTiger will stall.

# Possible solutions

## Discard intermediate updates

If the issue is that there are occasional old transactions and many small transactions. It may be possible to maintain a window of transaction IDs that it's safe to remove. That is:

* Keep track of a set of IDs that belong to long running transactions, call them long lived IDs.
* Keep track of a "current old ID" from short lived transactions, call them old IDs.

Maintain a window where it's safe to throw away updates, which would be:

Unsafe to remove:
* Anything with an ID between oldest long lived and youngest long live ID.
* Anything with an ID between oldest old ID and active ID.

Safe to remove:
* Anything between youngest live ID and oldest old ID.

A concrete example. An application has the following transactions open:

| name | transaction ID | state |
|---|---|---|
| txn1 | 30 | oldest long lived |
| txn2 | 33 | long lived |
| txn3 | 35 | youngest long lived |
| txn4 | 4000 | oldest active |
| txn5 | 4020 | active ID |

With the current code we need to keep any updates newer than 30 to satisfy potential reads.

Technically we only need to maintain updates between 30 and 35, and updates between 4000 and 4020. Any updates with IDs between 36 and 3999 can be discarded, since no transaction could ever request those updates.

To implement this we would need to:
* Implement a method of defining a long lived transaction
* Implement code that can track the obsolete update window
* Add test code to stress test the feature

## Split pages in memory

At the moment we attempt to reconcile pages with active updates. If it turns out we can't discard any updates at the end of a reconciliation attempt, we give up and return EBUSY from reconciliation.

It is possible to instead split the page in-memory in that situation. We could either:
* Mark when a reconciliation of a force-eviction fails, and next time eviction sees the page split it in memory.
* Have reconciliation do an actual page split when it notices the situation. This means that reconciliation would need to track (or recreate) split points in the page and build new in-memory sub-tree for the split.

## Write old updates to disk

If we get into a state where the updates require more data than will fit into cache, we will eventually need some mechanism to flush old updates to disk (and retrieve them on access).

This is likely to perform poorly, and lead to some code that sweeps flushed-old-updates freeing them when they are no longer required.

## Expose a way for applications to limit which tables a transaction will touch

Then WiredTiger could safely discard updates if they apply to a table that isn't in the "table group" for the required transaction ID.