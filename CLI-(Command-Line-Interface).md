## Starting the CLI
Assuming you've already done the necessary [setup](https://github.com/youngbryanyu/SimpliStash/wiki/Setup), to start the client-side CLI, run:
```
sstash-cli <ip> <port>
```

The `ip` and `port` arguments are required.

### Example
To start the CLI and connect to a server listening on `localhost:3000`, one would run
```
sstash-cli localhost 3000
```

## CLI history
Just like a regular terminal, you can use the `up` and `down` arrows to scroll through your previous command history.

## Exiting the CLI
To exit the CLI, you must use type `exit` or send an EOF signal using `^d`. Sending an interrupt with `^c` will only cause a new line of prompt to be printed and discard the current text entered.

## Checking connection
The CLI quietly sends a PING request before each command sent to ensure the connection with the server is still there. Upon a losing connection to the server, the CLI automatically closes on the next command entered.

## Input validation
Like mentioned above, input validation is performed when using the CLI, and if not using a command properly, the CLI will print the usage of the command. If a command is not recognized an error message will be displayed.

## Using ""
Since tokens are separated by white space in the CLI, if a value contains a space, you will need to surround the value with quotations like `"hello world"`.

## Commands
See [Commands](https://github.com/youngbryanyu/SimpliStash/wiki/Commands) for command usage within the CLI.
