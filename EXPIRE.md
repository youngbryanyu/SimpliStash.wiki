Sets a TTL for a key so that it expires automatically after a period of time passes. Fails if the key doesn't exist.

## CLI

### Usage
```
expire <key> <ttl> [-name <name>]
```
- `key`: The key to apply the TTL to. Required.
- `ttl`: The time-to-live in milliseconds to apply to the key. Required.
- `-name`: The name of the stash to use. Defaults to `default`. Optional.

### Example
Here, we set the TTL of the key `john` to `9000 ms` (9 seconds) in the `employees` stash.
```
> EXPIRE john 9000 -name employees
OK
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
EXPIRE <key> <ttl> <num_opt_args> [NAME=<name>]
```
- `key`: The key to apply the TTL to. Required.
- `ttl`: The time-to-live in milliseconds to apply to the key. Required.
- `num_opt_args`: The number of optional arguments specified. Required.
- `-name`: The name of the stash to use. Defaults to `default`. Optional.

### Example
`EXPIRE john 9000 0 NAME=people` would be encoded as:
```
6\r\nEXPIRE4\r\njohn4\r\n90001\r\n011\r\nNAME=people
```