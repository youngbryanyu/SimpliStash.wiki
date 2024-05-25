The INFO command returns information about a single stash. The information returned includes:
- Number of keys
- Max number of keys allowed before eviction
- Whether the values are stored off-heap
- Whether snapshots to disk are enabled

## CLI

### Usage
```
info [-name <name>]
```
- `name`: The specific stash we are operating on. Uses the default stash if not specified. Optional. 

### Example
In the example below, we request info about the default stash. Then we request info about the default stash but it doesn't exist.
```
> info
- Number of keys: 	0
- Max keys allowed: 	1000000
- Off-heap: 		true
- Snapshots enabled: 	false

> info -name burgers
INFO failed: Stash doesn't exist
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
INFO <num_opt_args> [NAME]
```
- `num_opt_args`: The number of optional args specified. Required.
- `NAME`: The name of the stash to operate on. Defaults to the default stash if not specified. Required.

### Example
`INFO 1 NAMES` would be encoded as:
```
4\r\nINFO1\r\n15\r\nNAMES
```