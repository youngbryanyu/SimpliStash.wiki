Eviction is supported to evict keys when the number of keys exceeds the max number of keys allowed in a specific stash. Currently, the only supported eviction strategy is LRU (least recently used).

## LRU eviction
LRU eviction is enabled by default for all stashes created, and when the number of keys in a stash exceeds the limit, the least recently used key will be evicted.

In order to supported LRU eviction, an on-heap [tree set](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html) data structure is used to key track of the LRU ordering of keys.

> ⚠️ Memory-based eviction is not currently supported. It is much more expensive and harder to estimate the memory usage incurred for each extra entry added to the database, especially for on-heap objects in the JVM. Memory-based eviction is yet to be implemented.