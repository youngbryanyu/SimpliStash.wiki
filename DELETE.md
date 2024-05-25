Deletes a key from a stash.

## CLI

### Usage
```
create <name> [-off-heap <true/false>] [-max-keys <max_keys>] [-snapshots <true/false>]
```
- `name`: The name of the stash to create. Required.
- `-off-heap`: Whether to store values off-heap. Defaults to true. Optional.
- `-max-keys`: The max number of keys allowed in the stash before [eviction](https://github.com/youngbryanyu/SimpliStash/wiki/Eviction). Defaults to 1,000,000. Optional.
- `-snapshots`: Whether to take periodic [snapshots](https://github.com/youngbryanyu/SimpliStash/wiki/Snapshots) to disk. Defaults to false. Optional.

### Example
In the example below, we create a stash named "people".
```
> create people
OK
```

In this second example below, we create a stash named "pizzas" with snapshots enabled, storing values off-heap, and with a limit of 100 keys before eviction kicks in.
```
> create pizzas -snapshots true -off-heap false -max-keys 100
INFO failed: Stash doesn't exist
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
DELETE <key> <num_opt_args> [NAME]
```
- `key`: The key to delete. Required.
- `num_opt_args`: The number of optional arguments specified. Required.
- `NAME`: The name of the stash to use. Defaults to "default". Optional.

### Example
`DELETE cat 0` would be encoded as:
```
6\r\nDELETE3\r\ncat1\r\n0
```