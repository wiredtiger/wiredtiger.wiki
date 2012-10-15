## Motivation

If an application has multiple WiredTiger databases on a single machine, and are not sure which of those databases will benefit most from a larger cache. It would be handy the application could specify a single pool of cache that is shared amongst databases in an optimal way.

## Requirements

* Configuring a cache pool that can be shared for multiple databases.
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


The first connection will initialize the cache pool infrastructure, and start a thread that manages the cache pool.

The cache configuration can't be changed by subsequent connections. Any configuration options specified by those connections will be ignored.

### Implementation

The existing src/include/api.h WT_PROCESS structure will have a pointer to a shared resource structure added to it. The shared resource structure will contain:

    struct __wt_shared_cache {
    	uint64_t pool_size;
    	uint64_t quota;
    	uint64_t granularity;
    	uint64_t currently_used;
    	TAILQ_HEAD(__wt_shared_cache_qh, __wt_shared_cache_entry) shared_cache_qh;
    };

Each connection that is participating in the shared cache will have an entry added to the queue.

The shared cache entry will look like (incomplete):

    struct __wt_shared_cache_entry {
    	uint64_t cache_size;
    	uint64_t cache_used;
    	uint64_t read_pressure;
    	uint64_t write_pressure;
    	uint32_t active; /* flags? */
    };

The first connection to specify a shared cache setting will setup the WT_PROCESS structure.

The first connection to specify a shared cache setting will start a 'shared_resource' thread. The shared_resource thread will be responsible for managing the use of the shared pool of resources.

When a new connection joins the shared cache, an entry will be added to the shared cache queue.

The 'shared_resource' thread will:
 * Loop through the queue regularly checking for new connections - and try to ensure an initial cache size can be found for any new connection.
 * Loop through the queue occasionally checking for in-active connections. Their cache can be distributed across the pool. Only the 'shared_resource' thread will remove entries from the queue.
 * Loop around a occasionally review the statistics in each of the active entries. Reallocate resources amongst the connections if required. The actual re-allocation will be handled by each connection. The 'shared_resource' thread will update the `WT_CONNECTION_IMPL::cache_size`, `WT_CACHE::evict_trigger` and `WT_CACHE::evict_target` settings in connections.

## Open issues

 * What happens if the connection that opened the shared pool is closed. How do we manage the life span of the cache pool thread. Can it safely live until the queue is empty?
 * I have not yet planned how the read_pressure and write_pressure fields will be calculated. Probably using statistics kept by a connection about the cache. It's difficult because we really want those stats to be from a time window - since as connections are open for longer, the stats will become skewed.
