Currently, values can either be stored on or off heap. Values stored on-heap are stored using java's collections class [ConcurrentHashMap](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html). For off-heap storage, we use [MapDB](https://mapdb.org/)'s [HTreeMap](https://mapdb.org/javadoc/latest/mapdb/org/mapdb/HTreeMap.html) implementation.

## Auxiliary data structures
All auxiliary data structures are stored on-heap in the JVM heap. These include data structures including but not limited to the following features:
- [Eviction](https://github.com/youngbryanyu/SimpliStash/wiki/Eviction)
- [TTL](https://github.com/youngbryanyu/SimpliStash/wiki/TTL)
- [The server](https://github.com/youngbryanyu/SimpliStash/wiki/Server)
