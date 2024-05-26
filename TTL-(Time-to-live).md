TTL is supported to allow keys to auto-expire.

## Setting TTL
There are two ways to set a TTL for a key:
1. Specify the TTL as an optional argument in the [SET](https://github.com/youngbryanyu/SimpliStash/wiki/SET)
2. Use the [EXPIRE](https://github.com/youngbryanyu/SimpliStash/wiki/EXPIRE/) command.

## Active expiration
Up to 100 keys are actively expired at a time in each batch of active expirations. There is a 1 second delay between the end of one active expiration operation to the start of the next active expiration operation.

## Lazy expiration
If performing read commands through the primary port, lazy expiration of keys is performed if a key being read has already expired but has not yet been cleaned up and removed.

## TTL data structures
The expirations for each key are stored in 2 in memory data structures:
1. A map of key to expiration time. This is for O(1) access to the expiration time of a key during lazy expiration.
2. A wheel of 1440 buckets where each bucket stores keys and their expiration times. Each bucket holds a window of keys, and the bucket index for an expiration time is determined by `(expiration_time / window_size) % num_buckets`, which is `(expiration_time / 60,000 ms) % 1440`. Each bucket is sorted in ascending order using a red-black tree ([tree set](https://docs.oracle.com/javase/8/docs/api/java/util/TreeSet.html)) for O(log(n)) insertion, removal, and access to the key with the smallest expiration timestamp during active expiration. 

## Largest supported TTL
The max supported TTL value is 157,784,630,000 which is 50,000 years. Attempting to set a larger TTL value will fail and cause an error message to be returned from the server

## Caveats
> ⚠️ Removing the TTL from a key is not currently supported. This is yet to be implemented. Once a key is TTLed, it will always have a TTL associated with it and will expire eventually.