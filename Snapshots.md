Periodic snapshots to disk are supported.

## Snapshot delay
If enabled, snapshots to disk are taken with a 60 second delay between the end of the last snapshot operation and the start of the next one. If no write operations occurred over the 60 second delay, no new snapshot will be made and 

## Enabling snapshots
Snapshots can be enabled only when creating a new stash with the [CREATE](https://github.com/youngbryanyu/SimpliStash/wiki/CREATE) command.

Snapshots are disabled for the `default` stash.

## Caveats
> ⚠️ The WAL (write-ahead-log) feature is not yet supported, so all writes that happen in between the ongoing snapshot and the previous snapshot will be lost if a node goes down while a snapshot is being actively written to disk.