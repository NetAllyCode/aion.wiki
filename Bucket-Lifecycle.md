The lifecycle of an Aion bucket is fairly complex, as the bucket, at different times, may be living in memory, or in storage, or may contain data but not even exist (due to a node crash before the bucket could be transferred from memory to persistent storage). One simple rule keeps the lifecycle in check. All bucket operations (both read *and* write), happen through the memory cached version of the bucket. If the bucket does not exist in memory when an operation is started for it, then it will be either read in to memory, or created.

# Memory Buckets

The life cycle of a memory bucket in its most basic form appears as follows:

1. Bucket is read in to to memory
   * Can be triggered by a read request for this bucket
   * Can be triggered by an insert request for this bucket
2. Bucket is transferred to persistent storage
   * Triggered by insert for a bucket on this series that *isn't* this one.
   * Triggered by timeout: if the bucket hasn't been accessed in a while, it will be written to disk
3. Bucket is deleted once it has been verifiably written to a persistent storage scheme

It is important to note the timing of the bucket deletion. It is important that once a bucket is read in to memory, the version of the bucket in the persistent store is no longer guaranteed to be the most up-to-date version. If the node were to crash, then re-load the bucket from persistent storage instead of loading from source data, the loaded bucket would not contain any changes made in memory since the bucket was written.

## Reading buckets in to memory

When a read or insert request arrives for a bucket that is currently not in memory, that bucket must be read in to memory from somewhere. There are two persistent places that the bucket could exist.

1. In persistent storage for that bucket's level
   * In this case, data for that level exists in an encoded state in some form of persistent storage. Aion refers to this storage as the **Repository**
2. In persistent storage as the bucket's source data
   * In some cases, the bucket may need to be-created from its source data. In this case, the bucket will be queried out of its source, and passed through a filter again.

The only time a bucket would have to be re-loaded from its source data is when a node dies before a bucket has been written to disk.

# Persistent Storage Buckets

Persistent storage buckets should persist as long as the data for that level might want to be queried. For instance, raw data might be kept for only a month, while hour granularity data might be kept for a year.

When a persistent storage bucket is first written, it is possible that, to avoid data loss, that persistent bucket may need to stay around FOREVER as the source data for a higher level. When the persistent bucket for the higher level is written, then, and only then, can an expiration date be set for its source data. If source data for an unwritten bucket were to expire, then the data in the unwritten bucket would be unable to be rebuilt upon node death.
