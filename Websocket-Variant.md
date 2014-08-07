Verse can be used on top of WebSocket protocol defined in [RFC 6455](http://tools.ietf.org/html/rfc6455). Basic principles of data exchange are similar to data exchange over [TCP](https://github.com/verse/verse/wiki/Tcp-variant).

### Security ###
Verse server should use secured (TLS) variant of WebSocket. Unsecured variant should be used only for testing, because username and password are sent unsecured.

### HTTP Handshake ###
When HTTP handshake is performed, then Web client should propose following names of protocol **v1.verse.tul.cz**, **v2.verse.tul.cz** (only v1.verse.tul.cz is supported now).

Handshake from client looks like this:

    GET / HTTP/1.1
    Host: verse.tul.cz
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
    Origin: http://verse.tul.cz
    Sec-WebSocket-Protocol: v1.verse.tul.cz
    Sec-WebSocket-Version: 13

The handshake from the server looks as follows:

    HTTP/1.1 101 Switching Protocols
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
    Sec-WebSocket-Protocol: v1.verse.tul.cz

### Messages ###
Data are sent over WebSocket in [message](https://github.com/verse/verse/wiki/Specification-of-Structure-of-Packet-and-Message#structure-of-message). Each message send from client (Web browser) to Verse server and vice versa has to have following structure:

        0             0 0   1         1         2                   3
        0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
       +-------+-------+---------------+---------------+---------------+
     0 |Version|      Reservation      |          Message Size         |
       +-------+-------+---------------+---------------+---------------+
     1 |                            Commands                           |
       .                                                               .
       
       .                                                               .
       |                                                               |
       +---------------------------------------------------------------+

### Verse Handshake ###

Verse handshake over WebSocket is similar to handshake, when [TCP protocol](https://github.com/verse/verse/wiki/Tcp-variant#negotiation) is used for data exchange. This handshake includes [user authentication](https://github.com/verse/verse/wiki/Specification-of-User-Authentication) and [negotiation](https://github.com/verse/verse/wiki/Specification-of-Negotiation) of some features. Verse handshake contains negotiation of URI for two reason. Original Verse protocol uses TCP connection for user authentication and UDP for data exchange. Thus UDP connection has to be negotiated. The second reason is ability to delegate data connection to different server (it is not implemented now).

Scheme of proposed URI has to be **ws** or **wss** (e.g. wss://verse.tul.cz:23456).


            (1.2.3.4)                                          (5.6.7.8)
          TCP:[client]:A                                     TCP:[server]:B
                o                                                  o
                |                                                  |
         CLOSED +                                                  + LISTEN
                |                                                  |
            TLS O----------------OPEN TLS Connection-------------->O TLS
                |                                                  |
                |          GET / HTTP/1.1                          |
           HTTP +----------Host: 5.6.7.8-------------------------->+----+
      handshake |          ...                                     |    |
                |                                                  |    |
                |          HTTP/1.1 101 Switching Protocols        |    V
           +----+<---------Upgrade: websocket----------------------+ HTTP
           |    |          ...                                     | handshake
           |    |                                                  |
           |    |                                                  + RESPOND
           |    |                                                  | methods
           V    | USER_AUTH_REQUEST user_name=joe auth_method=NONE |
        USRAUTH +------------------------------------------------->+----+
        none    |                                                  |    |
                |  USER_AUTH_FAILURE count=1 auth_method=PASSWORD  |    V
           +----+<-------------------------------------------------+ RESPOND
           |    |                                                  | usrauth
           V    |        USER_AUTH_REQUEST user_name=joe           |
        USRAUTH +------auth_method=PASSWORD password=QX9#amD1----->+----+
        data    |                                                  |    |
                |                USER_AUTH_SUCCESS                 |    V 
           ₊----+<---------Change_R(TOKEN(Rt5#i0^f@&z2))-----------+ NEGOTIATE
           |    |  Change_L(DED(http://khronos.org/collada.ded))   | token,ded
           |    |                                                  |
           V    |         Change_R(HOST(wss://5.6.7.8:B))          |
      NEGOTIATE +---------Confirm_R(TOKEN(Rt5#i0^f@&z2))---------->+-STREAM_OPEN-+
      token,ded |          Change_R(TOKEN(^DD31*$cZ6#t))           |             |
                | Confirm_L(DED(http://khronos.org/collada.ded))   |             |
                |                                                  |             |
                |                                                  |             |
    STREAM_OPEN +<---------Change_L(HOST(wss://5.6.7.8:B))---------+<------------+
                |          Confirm_R(TOKEN(^DD31*$cZ6#t))          |
                |                                                  |
                .                                                  .
                .                                                  .

When Verse server wants to delegate data connection to some other port or host, then following command exchange is considered, but it is not implemented yet.

            (1.2.3.4)                                          (5.6.7.8)
          TCP:[client]:A                                     TCP:[server]:B
                o                                                  o
                |                                                  |
         CLOSED +                                                  + LISTEN
                |                                                  |
            TLS O----------------OPEN TLS Connection-------------->O TLS
                |                                                  |
                |          GET / HTTP/1.1                          |
           HTTP +----------Host: 5.6.7.8-------------------------->+----+
      handshake |          ...                                     |    |
                |                                                  |    |
                |          HTTP/1.1 101 Switching Protocols        |    V
           +----+<---------Upgrade: websocket----------------------+ HTTP
           |    |          ...                                     | handshake
           |    |                                                  |
           |    |                                                  + RESPOND
           |    |                                                  | methods
           V    | USER_AUTH_REQUEST user_name=joe auth_method=NONE |
        USRAUTH +------------------------------------------------->+----+
        none    |                                                  |    |
                |  USER_AUTH_FAILURE count=1 auth_method=PASSWORD  |    V
           +----+<-------------------------------------------------+ RESPOND
           |    |                                                  | usrauth
           V    |        USER_AUTH_REQUEST user_name=joe           |
        USRAUTH +------auth_method=PASSWORD password=QX9#amD1----->+----+
        data    |                                                  |    |
                |                USER_AUTH_SUCCESS                 |    V 
           ₊----+<---------Change_R(TOKEN(Rt5#i0^f@&z2))-----------+ NEGOTIATE
           |    |  Change_L(DED(http://khronos.org/collada.ded))   | token,ded
           |    |                                                  |
           V    |         Change_R(HOST(wss://5.6.7.8:*))          |
      NEGOTIATE +---------Confirm_R(TOKEN(Rt5#i0^f@&z2))---------->+-NEGOTIATE--+     (6.7.8.9)
      token,ded |          Change_R(TOKEN(^DD31*$cZ6#t))           | newhost    |   TCP:[server]:C
                | Confirm_L(DED(http://khronos.org/collada.ded))   |            |         O
                |                                                  |            |         |
                |                  Confirm_R(HOST())               |            |     STREAM_OPEN
    STREAM_OPEN +<---------Change_L(HOST(wss://6.7.8.9:C))---------+<-----------+         |
           |    |          Confirm_R(TOKEN(^DD31*$cZ6#t))          |                      |
           |    |                                                  |                      |
           |    |          Confirm_L(HOST(wss://5.6.7.8:B))        |                      .
           +--->+------------------------------------------------->+                      .
                |                                                  |
                .                                                  .
                .                                                  .

### State Machine ###

To simplify implementation of Verse WebSocket client library the state machine is described in following diagram:

![WebSocket State Machine](https://dl.dropboxusercontent.com/u/369894/client_state_machine.png)