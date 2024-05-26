For how to use a command and its details (either through the CLI or TCP protocol), see one of the pages below. Commands are split into 3 categories: read, write, and replica.

## Read commands
- [ECHO](https://github.com/youngbryanyu/SimpliStash/wiki/ECHO)
- [GET](https://github.com/youngbryanyu/SimpliStash/wiki/GET)
- [INFO](https://github.com/youngbryanyu/SimpliStash/wiki/INFO)
- [PING](https://github.com/youngbryanyu/SimpliStash/wiki/PING)
- [STATS](https://github.com/youngbryanyu/SimpliStash/wiki/STATS)

## Write commands
- [CLEAR](https://github.com/youngbryanyu/SimpliStash/wiki/CLEAR)
- [CREATE](https://github.com/youngbryanyu/SimpliStash/wiki/CREATE)
- [DELETE](https://github.com/youngbryanyu/SimpliStash/wiki/DELETE)
- [DROP](https://github.com/youngbryanyu/SimpliStash/wiki/DROP)
- [EXPIRE](https://github.com/youngbryanyu/SimpliStash/wiki/EXPIRE)
- [SET](https://github.com/youngbryanyu/SimpliStash/wiki/SET)

## Replica commands
- [REPLICA](https://github.com/youngbryanyu/SimpliStash/wiki/REPLICA)

## Case sensitivity
Commands sent directly to the server using the TCP-based [protocol](https://github.com/youngbryanyu/SimpliStash/wiki/Protocol) are case sensitive, and must be in upper case (along with the optional arguments). However, the CLI handles this case conversion, and commands sent through the CLI are case-insensitive (however, the name of all optional arguments should be typed lower-case). 

## Input validation
Like mentioned above, input validation is performed when using the CLI, and if not using a command properly, the CLI will print the usage of the command. If a command is not recognized an error message will be displayed.