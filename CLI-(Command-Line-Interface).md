## Starting the CLI
Assuming you've already run the setup script, to start the CLI, run:
```
sstash-cli <ip> <port>
```

The `ip` and `port` arguments are required.

## Checking connection
The CLI secretly sends a PING request before each command sent to ensure the connection with the server is still there. Upon a losing connection to the server, the CLI automatically closes on the next command entered.

## Commands
See [Commands](https://github.com/youngbryanyu/SimpliStash/wiki/Commands) for command usage within the CLI.
