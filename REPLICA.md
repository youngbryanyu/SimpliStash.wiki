Registers a node as a read replica (the sender of the command is the read replica, the receiving node is the master). Once successful, the master node begins forwarding all write commands to the read replica node.

## CLI
This command is not supported by the client-side CLI. It is automatically sent by a node to the master node when starting it up as a read-replica. See [replication](https://github.com/youngbryanyu/SimpliStash/wiki/Replication) for how to start up a node as a read-replica.

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
REPLICA <replica_ip> <replica_port>
```
- `replica_ip`: The read replica node's IP address. Required.
- `replica_port`: The read replica node's primary server port. Required.

### Example
`REPLICA localhost 3000` would be encoded as:
```
7\r\nREPLICA9\r\nlocalhost4\r\n3000
```