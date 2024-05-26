Deletes a key from a stash.

## CLI

### Usage
```
delete <key> [-name <name>]
```
- `key`: The key to delete. Required.
- `-name`: The name of the stash to use. Defaults to `default`. Optional.

### Example
In the example below, we delete the key `john` from the `default` stash.
```
> delete john
OK
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
DELETE <key> <num_opt_args> [NAME=<name>]
```
- `key`: The key to delete. Required.
- `num_opt_args`: The number of optional arguments specified. Required.
- `NAME`: The name of the stash to use. Defaults to `default`. Optional.

### Example: no optional arguments
`DELETE cat 0` would be encoded as:
```
6\r\nDELETE3\r\ncat1\r\n0
```

### Example: with optional arguments
`DELETE cat 1 NAME=animals` would be encoded as:
```
6\r\nDELETE3\r\ncat1\r\n112\r\nNAME=animals
```