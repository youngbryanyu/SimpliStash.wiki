Sets the value for a key. The maximum allowed size for a key is `256 bytes` and the maximum allowed size for a value is `65536 bytes`. Fails if these limits are exceeded.

## CLI

### Usage
```
set <key> <value> [-name <name>] [-ttl <ttl>]
```
- `key`: The key to store in the stash. Required.
- `value`: The value to set the key to. Required.
- `-name`: The name of the stash to use. Defaults to `default`. Optional.
- `-ttl`: The time-to-live in milliseconds to associate with the key. Optional.

### Example: no optional arguments
Here we set the key `name` to `john` in the `default` stash.
```
> SET name john
OK
```

### Example: all optional arguments
Here we set the key `name` to `john` in the `friends` stash with ttl `99000`.
```
> SET name john -name friends -ttl 99000
OK
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
SET <key> <value> <num_opt_args> [NAME=<name>] [TTL=<ttl>]
```
- `key`: The key to store in the stash. Required.
- `value`: The value to set the key to. Required.
- `num_opt_args`: The number of optional arguments specified. Required.
- `NAME`: The name of the stash to use. Defaults to `default`. Optional.
- `TTL`: The time-to-live in milliseconds to associate with the key. Optional.

### Example
`SET name suki 2 NAME=cats TTL=300666` would be encoded as:
```
3\r\nSET4\r\nname4\r\nsuki1\r\n29\r\nNAME=cats10\r\nTTL=300666
```