The PING command sends a "PING" message to the server, and if received, the server sends "PONG" back.

## CLI

### Usage
```
ping
```

### Example
In the example below, we request info about the default stash. Then we request info about the default stash but it doesn't exist.
```
> ping
PONG
```

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
PING
```

### Example
`PING` would be encoded as:
```
4\r\nPING
```