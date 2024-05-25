## Starting the server
Assuming you've already run the setup script, to start a single instance of SimpliStash and have its server listen for commands, run:
```
sstash-cli <primary_port> <read_only_port> [master_ip] [master_port]
```
- `primary_port`: This is required and is the [primary port](#primary-port) used.
- `read_only_port`: This is required and is the [read-only port](#read-only-port) used for read-only clients.
- `master_ip`: This is optional and specifies the ip address of the master node.
- `master_port`: This is optional and specifies the port of the master node.

If `master_ip` and `master_port` are both set, the node is started as a [read replica](#read-replica)

### Default stash
All nodes by default has a stash named "default" which cannot be deleted (it can be cleared though). A **stash** is essentially a table of key-value pairs inside a single node. This stash has all the default settings enforced (this currently cannot be changed). Thus, it has periodic snapshots disabled and supports up to 1 million keys.

## Primary port
This is the primary port used for accepting commands and for connecting read-replicas. This port should be used for all write operations. An import consideration to make is that, like Redis, <u>all requests send to the primary port are handled on a single thread</u>. The thread handles all I/O using [Netty](https://netty.io/) NIO (non-blocking IO) to maximize performance. 

Ideally, to maximize performance, all read operations should be sent to the [read-only port](#read-only-port) and the primary port should be used just for write-operations.

## Read-only port
This is the read-only port used for accepting only read commands. All write commands send to this port will be rejected, and the client will receive an error message. An important consideration to make is that <u>requests send to the primary port are handled on multiple threads</u>. This means that read-requests sent to this port are highly optimized since they can be performed concurrently. Like the primary port, each thread handles all I/O using [Netty](https://netty.io/) NIO (non-blocking IO) to maximize performance. 

To maximize performance, all read operations should be sent to the read-only port.

## Read replica
When a node is configured as a read-replica, all write commands sent to the master node will be forwarded to the read-replica, with some potential delay due to network travel time. Within a read replica, clients can only connect to the node through the read-only port since the primary port becomes reserved for command forwarding from the master node.

## Runtime constants

### Max number of connections
The primary port and read-only port each can accept up to 1000 concurrent connections. However, if a node is configured as a read-replica, its primary port will only allow a single connection in which the master node will connect to forward commands.

### Default max key count
The default max number of keys allowed in a stash is 1,000,000. 