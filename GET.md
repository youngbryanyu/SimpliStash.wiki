Gets the value corresponding to a key. Returns the null string `*NULL` if the value doesn't exist or has expired.

## CLI

### Usage
```
get <key> [-name <name>]
```
- `key`: The key to get. Required
- `-name`: The name of the stash to use. Defaults to "default" if not specified. Optional.

### Example: key exists
In the example below, we get the value associated with the key `month` in the stash `months`. The value `june` is returned.
```
> get month -name months
june
```

### Example: key doesn't exist
In the example below, we get the value associated with the key `month` in the stash `default`. The value `*NULL` is returned since the value doesn't exist.
```
> get month
*NULL
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
GET <key> <num_opt_args> [NAME=<name>]
```
- `key`: `key`: The key to get. Required
- `num_opt_args`: The number of optional arguments specified. Required.
- `NAME`: The name of the stash to use. Defaults to "default" if not specified. Optional.

### Example: no optional arguments
`GET name 0` would be encoded as:
```
3\r\nGET4\r\nname1\r\n0
```

### Example: with optional arguments
`GET name 1 NAME=names` would be encoded as:
```
3\r\nGET4\r\nname1\r\n110\r\nNAME=names
```
