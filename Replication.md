Trivial single-leader (or master-slave) replication is supported. 

## Creating a read-replica
In order to initialize a node as a read-replica, a node must be started with the `master_ip` and `master_port` arguments set. See the [server](https://github.com/youngbryanyu/SimpliStash/wiki/Server) page for more about starting a single node. When these arguments are set, the client will send the [REPLICA](https://github.com/youngbryanyu/SimpliStash/wiki/REPLICA) command to the server, which registers the current node as a read-replica with the master node and connects the master node to the current read-replica node's primary port. 

If the `master_ip` and `master_port` are invalid when initializing a read-replica node, the startup will fail and terminate.

## Command forwarding
Once a node is registered as a read-replica with a master node, the master node will forward all read commands to the read-replica to keep them in sync.

> ⚠️ A caveat with the current implementation is that all read-replica nodes must be spun up before the master-node starts processing write operations. This is because currently, the server does not sync its current state with a read-replica when the read-replica is initialized and only forwards commands to the read-replica after the read-replica has been registered and connected with the server. More robust read-replica synchronization is yet to be implemented.

