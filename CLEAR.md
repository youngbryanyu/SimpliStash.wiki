The CLEAR command clears all keys from a single stash.

## CLI

### Usage
```
clear [-name <name>]
```
- `name`: The specific stash we are operating on. Defaults to "default" if not specified. Optional. 

### Example
In the example below, we clear the default stash, then clear the pizzas stash.
```
> clear
OK
> clear -name pizzas
OK
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
CLEAR <num_opt_args> [NAME]
```
- `num_opt_args`: The number of optional args specified. Required.
- `NAME`: The name of the stash to operate on. Defaults to "default" if not specified. Optional.

### Example
`CLEAR 1 NAMES` would be encoded as:
```
5\r\nCLEAR1\r\n15\r\nNAMES
```