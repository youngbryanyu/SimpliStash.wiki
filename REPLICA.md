The REPLICA command registers a node as a read-replica (the sender of the command is the replica, the receiving node is the leader). Once successful, the server begins forwarding all write commands to the replica.

## CLI
This command is not supported by the client-side CLI. It is automatically sent by a node to the master node when starting it up as a read-replica.

## TCP
Assume all values are encoded using the length-prefixed [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol), without spaces in between (the spaces in the TCP format are just for clarification). For example by `SET NAME JOE` I mean `3\r\nSET4\r\nNAME3\r\nJOE` where each value is prefixed by it's length followed by the delimiter `\r\n`.

### Format
```
REPLICA <replica_ip> <replica_port>
```
- `slave_ip`: The read replica node's IP address. Required.
- `slave_port`: The read replica node's primary server port. Required.

### Example
`REPLICA localhost 3000` would be encoded as:
```
7\r\nREPLICA9\r\nlocalhost4\r\n3000
```