## Upstream Storage Engine API

The mongo storage engine api has a FAQ [here](https://github.com/mongodb/mongo/tree/master/src/mongo/db/storage#frequently-asked-questions) but it hasn't been kept up to date much (last update was 4 months ago as of this writing).

Roughly, the api has these components that need to be implemented:
* [`RecordStore`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/storage/record_store.h): responsible for storing BSON documents accessible by `RecordId`.  May be capped.
* [`SortedDataInterface`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/storage/sorted_data_interface.h): implements an index (including the `_id` index), which maps index keys to `RecordId`s.  May be unique.
* [`RecoveryUnit`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/storage/recovery_unit.h): manages a transaction for the storage engine, essentially.  Lives inside an [`OperationContext`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/operation_context.h) which is passed around through most functions in the code.  Arguably the most complicated part of the api because it has strange rules around atomicity and read-your-own-writes that don't always map directly to typical transactional semantics.  However, we've got this mostly figured out, it shouldn't need much tweaking.
* [`StorageEngine`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/storage/storage_engine.h): just provides the initialization and glue that lets the server create the above three objects

You'll also be exposed to the following types of objects:
* [`RecordId`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/record_id.h): usually just an autoincrement integer (except in the case of the oplog where you have to extract it from the optime [here](https://github.com/mongodb/mongo/blob/7ed5259ea72ad18e6b56450d7e23a269191b424a/src/mongo/db/storage/oplog_hack.cpp#L67) that you get to generate inside the `RecordStore`.
* [`KeyString'](https://github.com/mongodb/mongo/blob/master/src/mongo/db/storage/key_string.h): The serialized form of either a `RecordId` or a BSON key, optionally concatenated with a `RecordId`.  Once encoded, these can be compared with `memcmp`, which is a nice feature.  They can be decoded back into `RecordId`s and BSON keys, but to decode an index key you also need `TypeBits` which are usually stored next to the encoded `KeyString`.
* [`RecordData`](https://github.com/mongodb/mongo/blob/master/src/mongo/db/storage/record_data.h): just a chunk of bytes representing a record as stored on disk.  It's a serialized BSON object, but you don't need to know that, just store it and hand it back.

## `KVDictionary` Abstraction Layer

We decided that having separate `RecordStore` and `SortedDataInterface` classes was a bit complicated, and a better API would match the fractal tree API more closely as just a sorted key/value dictionary.  Ideally this API would also be suitable for RocksDB and WiredTiger, but it seems unlikely that they'll use this API at this point.  In any case, the code in the [`KVDictionary layer`](https://github.com/percona/percona-server-mongodb/tree/master/src/mongo/db/storage/kv/dictionary) implements most of the complicated operations in the `RecordStore` and `SortedDataInterface` (including logic around capped collections and tailable cursors, as well as persisting size and count statistics for engines which can't provide those simply themselves) in terms of a simpler API called `KVDictionary`.

We don't simplify the `RecoveryUnit` abstraction in this layer yet, but it wouldn't be a bad idea to try.

The `KVDictionary` layer requires the implementation of the following classes:
* [`KVDictionary`](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv/dictionary/kv_dictionary.h): this is the main sorted map data structure.  You need to be able to do inserts, gets, and deletes, and provide a `Cursor` which can seek to a key and go next in a given direction.  Optionally, you can implement optimized versions of updates and duplicate key checks for unique indexes.
* [`KVEngineImpl`](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv/dictionary/kv_engine_impl.h): just needs to create new `KVDictionary`s and `RecoveryUnit`s.  You still need to implement `RecoveryUnit` yourself.

The `KVDictionary` layer makes use of a class [`Slice`](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv/slice.h) which is just a contiguous range of bytes with some logic around memory management and borrowing.  These are used for keys and values, it's pretty straightforward but be careful about returning owned `Slice`s.

### Reference Implementation

A non-persistent reference implementation of the `KVDictionary` API using a `std::map` is available, called [`kv_heap`](https://github.com/percona/percona-server-mongodb/tree/master/src/mongo/db/storage/kv_heap).  It's a good place to start to see what it takes to make a basic engine, there's a bit of glue code in [kv_heap_init.cpp](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv_heap/kv_heap_init.cpp) and in the [SConscript](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv_heap/SConscript) that's worth checking, and you should see how the unit tests work.

### PerconaFT

The PerconaFT engine lives in [tokuft](https://github.com/percona/percona-server-mongodb/tree/master/src/mongo/db/storage/tokuft) and implements the `KVDictionary` API, including its optional parts (updates, capped delete optimization, duplicate key checking) and makes use of some optional parts of `KVDictionary` ([`KVSizeStorer`](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv/dictionary/kv_size_storer.h) to maintain persistent stats, and [`VisibleIdTracker`](https://github.com/percona/percona-server-mongodb/blob/master/src/mongo/db/storage/kv/dictionary/visible_id_tracker.h) to track document visibility in capped collections).

#### `RecoveryUnit`s

The `RecoveryUnit` is a bit weird.  The way we've done it is to not use child transactions, and to use a counter to track depth.  We commit when the outermost commit happens, and abort if the outermost transaction ends without being committed.  When we create a transaction, we peek at the lock state to see whether the client intends to write something; if they do we create a `DB_SERIALIZABLE` transaction so that we take read locks, if not, we create a `DB_TXN_SNAPSHOT | DB_TXN_READ_ONLY` transaction.  We also have a way to detect when we're a secondary, and in that case we pretend we're prelocked because we know there will be no conflicts ([[https://github.com/percona/percona-server-mongodb/blob/b84f79c259a7db416e1b01f673c20b7e35a2ca7d/src/mongo/db/storage/tokuft/tokuft_dictionary.cpp#L82-L100]]).

#### `ftcxx`

The PerconaFT engine uses a new API layer above the ydb called [`ftcxx`](https://github.com/percona/PerconaFT/tree/master/ftcxx), which provides a somewhat more modern, fairly opinionated C++ API for the fractal tree.  By far the most complicated thing here is the cursor API, which makes heavy use of templates to be able to inline things like comparison functions for bounds checking, and to do zero-copy but inlined callbacks for result handling, as well as automatic buffering for the bulk fetch API.  Unfortunately, the structure of the cursors in the mongo storage engine can't make great use of this because they need to copy out the data, but the goal was to have something useful for more than just TokuMXse in the future, and it doesn't slow down TokuMXse.  The templates are nasty, but the result is actually quite nice to work with, which you can see in the example in [cursor_test.cpp](https://github.com/percona/PerconaFT/blob/6c04086303833cc8e13f70cec26125a7b911c821/ftcxx/tests/cursor_test.cpp#L54-L66).