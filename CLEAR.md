The CLEAR command clears all keys from a single stash. Responds with `OK` if successful.

## CLI

### Usage
```
clear [-name <name>]
```
- `name`: The name of the stash to use. Defaults to `default`. Optional. 

### Example
In the example below, we clear the pizzas stash.
```
> clear -name pizzas
OK
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
CLEAR <num_opt_args> [NAME=<name>]
```
- `num_opt_args`: The number of optional args specified. Required.
- `NAME`: The name of the stash to use. Defaults to `default`. Optional. 

### Example: no optional arguments
`CLEAR 0` would be encoded as:
```
5\r\nCLEAR1\r\n0
```

### Example: with optional arguments
`CLEAR 1 NAMES` would be encoded as:
```
5\r\nCLEAR1\r\n15\r\nNAMES
```