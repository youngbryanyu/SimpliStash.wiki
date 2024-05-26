Periodic snapshots to disk are supported.

## Delay between snapshots
If enabled, snapshots to disk are taken with a 60 second delay between the end of the last snapshot operation and the start of the next one. If no write operations occurred over the 60 second delay, no new snapshot will be made.

This means that after a snapshot is taken, a 60 second time window will elapse before the next attempted snapshot is taken (assuming a write happened).

## Enabling snapshots
Snapshots can be enabled only when creating a new stash with the [CREATE](https://github.com/youngbryanyu/SimpliStash/wiki/CREATE) command by specifying the corresponding optional argument. All snapshots are written to the `snapshot_files` directory relative to the current working directory, and if it doesn't exist it will be created.

Snapshots are disabled for the `default` stash.

## Initializing from a snapshot
When spinning up a node, the new node will be populated with all stashes backed up to disk in the `snapshot_files` directory. The snapshot will restore:
1. All node configurations (e.g. name, max keys, off-heap, etc)
2. All keys and values
3. Expiration times of all TTLed keys

## Serialization
Similar to the network [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), everything is serialized to disk in a length-prefixed way. The metadata associated with a stash (e.g. name, max keys, off-heap, etc) is serialized first followed by all keys, values, and expiration times.

When a new snapshot file is created, the current state of the database will be written to a file named `<stash_name>_temp.snapshot`. Once the new snapshot is committed, it will replace the old snapshot located at `<stash_name>.snapshot`.

## Caveats
> ⚠️ The WAL (write-ahead-log) feature is not yet supported, so all writes that happen in between the ongoing snapshot and the previous snapshot will be lost if a node goes down while a snapshot is being actively written to disk.

> ⚠️ The [eviction](https://github.com/youngbryanyu/SimpliStash/wiki/Eviction) ordering is not maintained inside a snapshot. Serializing the in-memory data structure to maintain the eviction ordering is yet to be implemented.

> ⚠️ Running two nodes on the same machine can cause conflicts with snapshot files if there is a naming conflict. Currently, there is no feature to allow a custom directory for the snapshot files, but it will be implemented in the future. 