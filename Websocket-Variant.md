Verse can be used on top of WebSocket protocol defined in [RFC 6455](http://tools.ietf.org/html/rfc6455).

### Security ###
Verse server should use secured (TLS) variant of WebSocket. Unsecured variant should be used only for testing, because username and password are sent unsecured.

### HTTP Handshake ###
When HTTP handshake is performed, then Web client should propose following names of protocol **v1.verse.tul.cz**, **v2.verse.tul.cz** (only v1.verse.tul.cz is supported now).

### Framing ###
TODO

### Verse Handshake ###
TODO