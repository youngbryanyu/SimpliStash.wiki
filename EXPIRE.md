Sets a TTL for a key.

## CLI

### Usage
```
expire <key> <ttl>
```


### Example

```
> EXPIRE john 9000
OK
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
TODO
```
TODO

### Example
`TODO` would be encoded as:
```
TODO
```