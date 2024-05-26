Returns information about a single stash. The information returned includes:
- Number of keys
- Max number of keys allowed before eviction
- Whether the values are stored off-heap
- Whether snapshots to disk are enabled

## CLI

### Usage
```
info [-name <name>]
```
- `-name`: The name of the stash to use. Defaults to `default`. Optional. 

### Example
In the example below, we request info about the `default` stash.
```
> info
- Number of keys: 	0
- Max keys allowed: 	1000000
- Off-heap: 		true
- Snapshots enabled: 	false
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
INFO <num_opt_args> [NAME=<name>]
```
- `num_opt_args`: The number of optional arguments specified. Required.
- `NAME`: The name of the stash to use. Defaults to "default". Optional. 

### Example: no optional arguments
`INFO 0` would be encoded as:
```
4\r\nINFO1\r\n0
```

### Example: with optional arguments
`INFO 1 NAMES` would be encoded as:
```
4\r\nINFO1\r\n15\r\nNAMES
```