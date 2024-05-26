Sends a `PING` message to the server, and if received, the server sends `PONG` back.

## CLI

### Usage
```
ping
```

### Example
In the example below, we send `PING` to the server which then responds with `PONG`.
```
> ping
PONG
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
PING
```

### Example
`PING` would be encoded as:
```
4\r\nPING
```