## Motivation

If an application has multiple WiredTiger databases managed by a single process, and are not sure which of those databases will benefit most from a larger cache. It would be useful if the application could specify a single pool of cache that is shared amongst databases automatically.

## Requirements

* Configuring a cache pool that can be shared by multiple databases.
* Managing the allocation of the shared pool inside the WiredTiger storage engine.
* Support dynamically adding and removing database connections

## Design

In the following discussion, a connection is used to refer to a WT_CONNECTION object opened via wiredtiger_open. It is analogous to a database in the above discussion.

### API changes

Add the following new configuration options to wiredtiger_open:

    shared_cache=<name> /* Use the shared cache with given name. */
    shared_cache_pool=<size> /* Set the shared cache pool size. */
    shared_cache_chunk=<size> /* Set the granularity with which a connections cache size is adjusted. */
    shared_cache_quota=<size> /* Set the maximum amount of cache a connection can use. */


The first connection will initialize the cache pool.

The cache configuration can't be changed by subsequent connections. Any configuration options specified by those connections will be ignored.

### Implementation

The existing src/include/api.h WT_PROCESS structure will have a pointer to a shared resource structure added to it. The shared resource structure will contain:

    struct __wt_shared_cache {
	WT_SPINLOCK cache_pool_lock;
	const char *name;
	uint64_t size;
	uint64_t quota;
	uint64_t chunk;
	uint64_t currently_used;
	uint32_t flags;
	TAILQ_HEAD(__wt_cache_pool_qh,
	    __wt_cache_pool_entry) cache_pool_qh;
    };

Each connection that is participating in the shared cache will have an entry added to the queue.

The shared cache entry will look like:

    struct __wt_shared_cache_entry {
	WT_CONNECTION_IMPL *conn;
	uint64_t cache_size;		/* Amount of cache assigned */
	uint64_t saved_evict;		/* Evict count from last pass */
	uint64_t current_evict;		/* Evict count from current pass */
	int32_t skip_count;		/* Post change stabilization */
	uint32_t active;		/* Whether to include the chunk */
	TAILQ_ENTRY(__wt_cache_pool_entry) q;
    };

The first connection to specify a shared cache setting will setup the WT_CACHE_POOL structure. Each time a new connection joins the shared cache, an entry will be added to the shared cache queue.

There is a utility function that balances the allocation of the shared resources across connections. It is expected that the balancing will be done regularly (though not necessarily often).

Adding a new connection will trigger a call to the balancing function.

A single balancing pass will:
 * Check for new connections - and try to ensure an initial cache size can be found for any new connection.
 * Check for and remove inactive connections, and return their resources to the pool.
 * Review the statistics in each of the active entries. Reallocate resources amongst the connections if required. The balancing utility will update the `WT_CONNECTION_IMPL::cache_size`, `WT_CACHE::evict_trigger` and `WT_CACHE::evict_target` settings in a connection - each connections eviction thread is responsible for honouring the allocated resources.

## Open issues

### When to run the balancing

There are three options for running the balancing:

1) Create a new cache pool manager thread that belongs to the WT_CACHE_POOL (i.e outside the scope of any one connection). The sole job of the thread will be to manage the cache pool. It will be terminated when the last connection leaves the cache pool. The primary concern with this approach is that there is no obvious session handle to use for error and verbose message logging.

2) Have the existing eviction threads balance the cache pool. The first connection in the cache pool would be the only one to do any actual work. A call to the cache pool balance function would be made every N iterations of the eviction server. The primary concerns with this approach are that it adds more work for the eviction thread to do, it will also be run more often if a connection has a hot cache (because the eviction thread will be woken often).

3) Have each connection in the cache pool create a thread to manage the cache pool. Only a single thread will do the actual management, but another will be ready to take over if the connection owning the current manager closes. The issue with this approach is that we create another thread for each connection (each thread will own a session handle). Not sure if this is a real problem.

Solution 1) is implemented here:
https://github.com/wiredtiger/wiredtiger/pull/376

Solution 2) is implemented here (as an extension to solution 1):
https://github.com/wiredtiger/wiredtiger/pull/377

Solution 3) has not been implemented, but is a simple change based on 2.

### Locking

We already have a process wide lock that is used to ensure only a single connection to a database is opened at any one time.

There are two choices:
1) Use the process lock to control all access to the cache pool. Which can potentially block opening a connection.

2) Use the process lock to control creating and deleting a cache pool, use a new lock to manage access/updates to the cache pool. Having two locks complicates the locking code, but means cache pool usage does not interfere with non-cache pool operations.

The current implementation uses the second option, but could be simplified.

### Cache overdraft

At the moment we allocate a connection cache if we can find another connection that we can take it from. We don't wait for a connection to reduce the amount of cache actually in use before allowing the other connection to begin using it's allocated chunk.

It is likely that there will be a period when more than the total cache pool is in use.

This could be a large overhead if many new connections are started in parallel.

We can add code to wait for a connection to give up it's share of the pool before proceeding, but that will block new connections - meaning it can take an indeterminate amount of time for a connection to open.

