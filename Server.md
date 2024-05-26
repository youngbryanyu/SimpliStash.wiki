## Starting the server
Assuming you've already done the necessary [setup](https://github.com/youngbryanyu/SimpliStash/wiki/Setup), to start a single instance of SimpliStash and have its server listen for commands, run:
```
sstash <primary_port> <read_only_port> [master_ip] [master_port]
```
- `primary_port`: The [primary port](#primary-port) used. Required.
- `read_only_port`: The [read-only port](#read-only-port) used for read-only clients. Required.
- `master_ip`: The ip address of the master node. This should be set when starting a node as a read-replica. Optional.
- `master_port`: The port of the master node. This should be set when starting a node as a read-replica. Optional.

If `master_ip` and `master_port` are both set, the node is started as a [read replica](#read-replica).

### Example: starting a master node
To start a master node with primary port 3000 and read only port 3001, we can run
```
sstash 3000 3001
```

### Example: starting a read-replica node
To start a read-replica node with primary port 400 and read only port 4001, which connects to the master node in the [previous example](#Example:-starting-master) we can run
```
sstash 4000 4001 <master_ip> 3000
```
The master node's IP address can vary so I left it generic.

### Default stash
All nodes by default have a stash named "default" which cannot be dropped (it can be cleared though using the [CLEAR](https://github.com/youngbryanyu/SimpliStash/wiki/CLEAR) command). A **stash** is essentially a table of key-value pairs. This stash has all the default settings enforced (this currently cannot be changed). Thus, it has periodic snapshots disabled, supports up to 1 million keys, and stores values off-heap.

## Primary port
This is the primary port used for accepting commands and for connecting read-replicas. This port should be used for all write operations. An import consideration to make is that, like Redis, <u>all requests send to the primary port are handled on a single thread</u>. The thread handles all I/O using [Netty](https://netty.io/) NIO (non-blocking IO) to maximize performance. 

Ideally, to maximize performance, all read operations should be sent to the [read-only port](#read-only-port) and the primary port should be used just for write-operations.

## Read-only port
This is the read-only port that only allows read commands to be processed. All write commands send to this port will be rejected, and the client will receive an error message. An important consideration to make is that <u>requests send to the read-only port are handled on multiple threads</u>. This means that read-requests sent to this port are highly optimized since they can be performed concurrently. Like the primary port, each thread handles all I/O using [Netty](https://netty.io/) NIO (non-blocking IO) to maximize performance. 

To maximize performance, all read operations should be sent to the read-only port.

## Read replica
When a node is configured as a read-replica, all write commands sent to the master node will be forwarded to the read-replica, with some potential delay due to network travel time. Within a read replica, clients can only connect to the node through the read-only port since the primary port becomes reserved for command forwarding from the master node. See [replication](https://github.com/youngbryanyu/SimpliStash/wiki/Replication) for more details.

## Runtime constants

### Max number of connections
The primary port and read-only port each can accept up to 1000 concurrent connections. However, if a node is configured as a read-replica, its primary port will only allow a single connection which is used by the master node to forward write commands.

### Default max key count
The default max number of keys allowed in a stash is 1,000,000. This can be changed for newly created stashes when using the [CREATE](https://github.com/youngbryanyu/SimpliStash/wiki/CREATE) command.