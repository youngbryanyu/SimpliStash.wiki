## Starting the server
Assuming you've already run the setup script, to start a single instance of the server, run:
```
sstash-cli <primary_port> <read_only_port> [master_ip] [master_port]
```
- `primary_port`: This is required and is the [primary port](#primary-port) used.
- `read_only_port`: This is required and is the [read-only port](#read-only-port) used for read-only clients.
- `master_ip`: This is optional and specifies the ip address of the master node.
- `master_port`: This is optional and specifies the port of the master node.

If `master_ip` and `master_port` are both set, the node is started as a [read replica](#read-replica)

## Primary port

## Read-only port

## Read replica