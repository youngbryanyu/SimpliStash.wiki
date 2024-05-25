Creates a new stash. Fails if the stash name is already taken, or if the stash name is too long. A stash's name is limited to 64 bytes in length (so 64 characters).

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
CREATE <name> <num_opt_args> [OFF_HEAP] [MAX_KEYS] [SNAPSHOTS]
```
- `name`: The name of the stash to create. Required.
- `num_opt_args`: The number of optional arguments specified. Required.
- `OFF_HEAP`: Whether to store values off-heap. Defaults to true. Optional.
- `MAX_KEYS`: The max number of keys allowed in the stash before [eviction](https://github.com/youngbryanyu/SimpliStash/wiki/Eviction). Defaults to 1,000,000. Optional.
- `SNAPSHOTS`: Whether to take periodic [snapshots](https://github.com/youngbryanyu/SimpliStash/wiki/Snapshots) to disk. Defaults to false. Optional.

### Example
`CREATE pizzas 1 OFF_HEAP=false` would be encoded as:
```
6\r\nCREATE6\r\npizzas1\r\n114\r\nOFF_HEAP=false
```