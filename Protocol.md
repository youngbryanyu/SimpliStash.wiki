The TCP-based protocol used by the server to process input is very simple, and simply encodes and decodes tokens into and from a length-prefixed manner. This means each token sent by the client should be prefixed by its length followed by the delimiter which is CRLF (carriage return line feed), or `\r\n`.

## Tokens


## Response prefixes

## Command processing

