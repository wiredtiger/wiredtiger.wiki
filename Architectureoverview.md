### Purpose

The purpose of this document is to give a high level overview of the WiredTiger architecture.

### Target Audience

Users with a deep knowledge of data storage engines.

### Design Goals for WiredTiger

See the page "WiredTiger Architecture" in the Documentation.

WiredTiger is a B+tree implementation, that supports row-store, column-store and LSM-style access.

There is a schema layer, but it can be by-passed to access the key/value store characteristics directly.

### API Overview

See the page "Getting Started with the API" in the Documentation.
See the page "Error handling" in the Documentation.

There are three handles: WT_CONNECTION (the handle for a database), WT_SESSION (the handle for an object as an object), and WT_CURSOR (the handle for an object in order to retrieve data).  Generally, WT_SESSION is what you use to operate on an object (create, drop, rename), and WT_CURSOR is how you get data from the object.

Generally, applications open a WT_CONNECTION (a single one, it's multi-threaded), then open WT_SESSIONs (one per thread), and WT_CURSORs (one per thread).

A "database" is a set of objects and an "object" is a data-source.  An object can be a single file or table (where a table is one or more files, including things like secondary indices).   Objects can also be things like statistics or a list of files to backup: generally, any data you need from the system you get with a cursor.

Objects are named with URIs (for example, file:XXX, table:yyy, index:zzz).

### Configuration

WiredTiger does all of its configuration using strings in JSON syntax (most strings are "key=value" pairs).

See the page "Configuration Strings" in the Documentation.

### Cursors (Data Access)

### Data Layout and Transitions

### In Memory Data Structures

### On Disk Data Structures

### Reconciling Pages From Memory to Disk

### Cache Management (Eviction)

### Checkpoints

### Transactions