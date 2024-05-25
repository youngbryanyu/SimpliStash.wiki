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
In the example below, we set key `month` to `june` in the default stash. Only calling get on `month` from the default stash returns the value.
```
> info
- Number of keys: 	1
- Max keys allowed: 	1000000
- Off-heap: 		true
- Snapshots enabled: 	false
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
GET <key> <num_opt_args> [NAME]
```
- `key`: The key that we are getting from the stash. Required.
- `num_opt_args`: The number of optional args specified. Required.
- `NAME`: The name of the stash to operate on. Required.

### Example
`GET name 0` would be encoded as:
```
3\r\nGET4\r\nname1\r\n0
```