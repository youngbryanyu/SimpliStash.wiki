Drops a single stash. Deletes any snapshots of the stash as well. 

## CLI

### Usage
```
echo <value>
```
- `value`: The value that the server should echo back. Required.

### Example

```
> DROP stash
OK
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
DROP <name>
```
- `name`: The name of the stash to drop. Required.

### Example
`DROP stash` would be encoded as:
```
4\r\nDROP5\r\nstash
```