Drops a single stash. Deletes any snapshots of the stash as well. Returns `OK` if successful.

## CLI

### Usage
```
drop <name>
```
- `name`: The name of the stash to drop. Required.

### Example
Here, we simply drop a stash named `stash3`
```
> DROP stash3
OK
```

## TCP
For how to send commands directly through the TCP connection, see the [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) section.

### Format
```
DROP <name>
```
- `name`: The name of the stash to drop. Required.

### Example
`DROP stash3` would be encoded as:
```
4\r\nDROP6\r\nstash3
```