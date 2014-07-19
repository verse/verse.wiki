# Negotiation #

Both sides of communication should be capable to negotiate feature values of connection. Feature values of connection are negotiated with four types of command: *Change L*, *Confirm L*, *Change R* and *Confirm R*. These commands can be sent only with system commands (ACK commands, NAK commands) and can not be sent with node commands.

* *Change L* initiates a negotiation of local feature value
* *Change R* initiates a negotiation of remote feature value
* *Confirm L* completes the negotiation of local feature value
* *Confirm R* completes the negotiation of remote feature value

All these commands have the same format:


      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2
     +---------------+---------------+---------------+---------------+--------
     |     OpCode    |    Length     |    Feature    |     Value(s) ...
     +---------------+---------------+---------------+---------------+--------

The first byte of command is command *OpCode*. *Length* specifies how many length of this command in octets (bytes). Minimal length of command is 3. The exact format of the feature value are depends on the *Feature* type. When unknown type of feature is received, then this command could be ignored, because length of command is specified in _Length_ item.

## Change commands ##

*Change L* and *Change R* commands initiate feature negotiation. The command to use depends on the relevant feature's location: To start a negotiation for a feature at client, the client will send to the server a *Change L* command; to start a negotiation for a feature at the server, the client will send a *Change R* command to the server. Change commands are retransmitted until some response (corresponding Confirm command) is received. They contain at least one Value, and thus have a *Lenght* of at least 3.

*Change L* command has following structure:


    
      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2
     +---------------+---------------+---------------+---------------+--------
     |   OpCode=3    |    Length     |    Feature    |     Value(s) ...
     +---------------+---------------+---------------+---------------+--------

*Change R* command has following structure:


      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2
     +---------------+---------------+---------------+---------------+--------
     |   OpCode=4    |    Length     |    Feature    |     Value(s) ...
     +---------------+---------------+---------------+---------------+--------

## Confirm commands ##

*Confirm L* and *Confirm R* commands complete feature negotiation and are sent in response to *Change R* and *Change L* commands, respectively. Confirm command must not be sent except in response to Change command. Confirm commands need not be retransmitted, since Change commands are retransmitted as necessary.

*Confirm L* command has following structure:


      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2
     +---------------+---------------+---------------+---------------+--------
     |   OpCode=5    |    Length     |    Feature    |     Value(s) ...
     +---------------+---------------+---------------+---------------+--------

*Confirm R* command has following structure:


      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2
     +---------------+---------------+---------------+---------------+--------
     |   OpCode=6    |    Length     |    Feature    |     Value(s) ...
     +---------------+---------------+---------------+---------------+--------

If an endpoint receives an invalid Change command with an unknown feature number, or an invalid value(s) - it will respond with an empty Confirm command containing the problematic feature number, but no value. Such command have *Length* 3.

Example of empty *Confirm L* command:


      0                   1         1         2     2
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3
     +---------------+---------------+---------------+
     |   OpCode=5    |   Length=3    |   Feature=1   |
     +---------------+---------------+---------------+

Example of *Confirm L* command containing one uint8 value.

      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
     +---------------+---------------+---------------+---------------+
     |   OpCode=5    |   Length=4    |   Feature=1   |    Value=1    |
     +---------------+---------------+---------------+---------------+

Example of *Confirm L* command containing one ([string8](/verse/verse/wiki/Specification-of-Data-Types#strings)) value (client name).

      0                   1         1         2     2             3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
     +---------------+---------------+---------------+---------------+
     |   OpCode=5    |   Length=4    |   Feature=9   |   StrLen=4    |
     +---------------+---------------+---------------+---------------+
     |      'T'      |      'r'      |      'o'      |      'n'      |
     +---------------+---------------+---------------+---------------+

## Feature Numbers ##

Following feature numbers are defined:

* *0*: Reserved
 * Value size: _0_ octet (0 bytes)
* *1*: Flow Control ID (FCID)
 * Default value: _1_ (None Control)
 * Value size: _1_ octet (1 byte)
 * Value range: _0_ - _255_
* *2*: Congestion Control ID (CCID)
 * Default value: _1_ (None Control)
 * Value size: _1_ octet (1 byte)
 * Value range: _0_ - _255_
* *3*: URL of host defined in [RFC 1738](http://tools.ietf.org/html/rfc1738)
 * Value size: variable ([string8](/verse/verse/wiki/Specification-of-Data-Types#strings))
* *4*: Token
 * Value size: variable ([string8](/verse/verse/wiki/Specification-of-Data-Types#strings))
* *5*: Data Exchange Definition (DED)
 * Value size: variable ([string8](/verse/verse/wiki/Specification-of-Data-Types#strings))
* *6*: Scale factor of RWIN used in Flow Control
 * Default value: _1_
 * Value size: _1_
 * Value range: _1_ - _255_
* *7*: Frames per Seconds 
 * Default value: 60.0
 * Value size: _4_ octets (4 bytes)
 * Value range: _Float min_ - _Float max_
* *8*: Command Compression
 * Default value: _1_ (None Compression)
 * Value size: _1_ octet (1 byte)
 * Value range: _0_ - _255_
* *9*: Client Name
 * Value size: variable ([string8](/verse/verse/wiki/Specification-of-Data-Types#strings))
* *10*: Client Version
 * Value size: variable ([string8](/verse/verse/wiki/Specification-of-Data-Types#strings))

## Reconcilation Rule ##

The feature value is a fixed-length byte string (length determined by the feature number). Each Change command contains a list of values ordered by preference, with the most preferred value coming first. Each Confirm command contains the confirmed value, followed by the confirmer's preference list. Thus, the feature's current value will generally appear twice in Confirm command' data, once as the current value and once in the confirmer's preference list.

To reconcile the preference lists, select the first entry in the server's list that also occurs in the client's list. If there is no shared entry, the  feature's value must not change, and the Confirm command will confirm the feature's previous value (default value or previously negotiated value).

## Retransmission ##

When negotiation is used at datagram connection, then only Change commands are retransmitted. The loss of packet is detected with timeout during handshake and bad Payload ID during OPEN state. Confirm commands are never retransmitted.

## Examples of Negotiation ##

The client requests change of server's congestion control mechanism with *Change R* command in following example. The preference list of client has two values: _2_ and  _1_. The server response on this request with *Confirm L* command containing confirmed value: _2_ and preference list: _3_, _2_, _1_.


     client                                       server
       o                                            o
       |                                            |
       |       pay_id=0 Change_R(CCID(2)2,1)        |
       +------------------------------------------->+
       |                                            |
       |                                            |
       |   ack_id=0 ack=0 Confirm_L(CCID(2)3,2,1)   |
       +<-------------------------------------------+
       |                                            |
       |                                            |
       .                                            .
       .                                            .

Following example is similar to previous example, but client requests change of congestion control used by client:


     client                                       server
       o                                            o
       |                                            |
       |       pay_id=0 Change_L(CCID(2)2,1)        |
       +------------------------------------------->+
       |                                            |
       |                                            |
       |   ack_id=0 ack=0 Confirm_R(CCID(2)3,2,1)   |
       +<-------------------------------------------+
       |                                            |
       |                                            |
       .                                            .
       .                                            .

*Notes:*
* Design of the negotiation was inspired by negotiation of [DCCP protocol](http://tools.ietf.org/html/rfc4340#section-6)
* Number of values in preference list should be limited somehow. It is proposed to limit length of negotiate command to 48 bytes.

## Complete Negotiation of New UDP Connection ##

When client has to do real-time data exchange with server on UDP connection and this properties of this UDP connection has to be negotiated at TCP connection. This approach has some benefits, but it could be the cause of many problems. These problems are associated mostly with firewall politic. Negotiation of port number will be described first and then several approaches in firewall politics will be discussed.

The client and the server can start negotiation of new UDP connection with following system commands:

* *Change_R(HOST(url))*
* *Change_L(HOST(url))*
* *Confirm_R(HOST(url))*
* *Confirm_L(HOST(url))*

where *url* has several important parts:

* *scheme*: _verse_-_dgram protocol_-_security_
 * *verse*: it is mandatory
 * *dgram protocol*: it could be _udp_
 * *security*: it could be _none_ or _dtls_
* *//* separator between scheme and hostname
* *hostaname*: this could be IPv4, IPv6 in [] brackets or name
* *:* separator between hostname and port number
* *port number*: this could be _*_, number or string from _/etc/services_
 * client can use * in its request, then server has to pick some free port

### Negotiation of New UDP Connection and Statefull Firewalls ###

There is example of negotiation of new UDP connection using DTLS using punch holing in statefull firewall. Disadvantage of this solution is that it doesn't work for clients behind NATs. It can be used only for client with public IP addresses.


           (1.2.3.4)                                          (5.6.7.8)
         TCP:[client]:A                                     TCP:[server]:B
               o                                                  o
               |                                                  |
        CLOSED +                                                  + LISTEN
               |                                                  |
           TLS O----------------OPEN TLS Connection-------------->O TLS
               |                                                  |
               +                                                  + RESPOND
               |                                                  | methods
               | USER_AUTH_REQUEST user_name=joe auth_method=NONE |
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
          |    |    UDP:[client]:1234                             |
          |    |          o                                       |
          |    |          |                                       |
          |    |          .                                       |
          |    |  Change_L(HOST(verse-udp-dtls://1.2.3.4:1234))   |
          V    |   Change_R(HOST(verse-udp-dtls://5.6.7.8:*))     |
     NEGOTIATE +---------Confirm_R(TOKEN(Rt5#i0^f@&z2))---------->+-NEGOTIATE--+
     token,ded |          Change_R(TOKEN(^DD31*$cZ6#t))           | newhost    |
               | Confirm_L(DED(http://khronos.org/collada.ded))   |            |
               |          .                                       |            |
               |          .                                       |            |
               |  Confirm_L(HOST(verse-udp-dtls://1.2.3.4:1234))  |            |
               |          .       Confirm_R(HOST())               |            |
          +----+<-Change_L(HOST(verse-udp-dtls://5.6.7.8:5678))---+<-----------|--+
          |    |         Confirm_R(TOKEN(^DD31*$cZ6#t))           |            |  |
          |    |          .                                       |            |  |
          V    .          |                                       .            |  |
     NEGOTIATE----------->+                               UDP:[5.6.7.8]:5678<--+  |
     newhost   .          |                                       .  o            |
               .          |                                       .  |            |
               .          |              PACKET WITHOUT COMMANDS  .  |            |
               .          |       X<---------------------------------O            |
               .          |    Firewall                           .  |            |
               .   CLOSED +                                       .  + LISTEN-----+
               .          |                                       .  |
               .     DTLS O-----------OPEN DTLS Connection---------->O DTLS
               .          |                                       .  |
               .          |             PAY SYN pay_id=0          .  |
               .  REQUEST +------Change_L(TOKEN(Rt5#i0^f@&z2))------>+----+
               .          |                                       .  |    |
               .          |     PAY SYN pay_id=0 ack_id=0 ack=0   .  |    v
               .     +----+<-----Confirm_L(TOKEN(Rt5#i0^f@&z2))------+ RESPOND
               .     |    |      Change_L(TOKEN(^DD31*$cZ6#t))    .  |
               .     |    |                                       .  |
               .     V    |     PAY ACK pay_id=1 ack_id=0 ack=0   .  |
               . PARTOPEN +------Confirm_L(TOKEN(^DD31*$cZ6#t))----->+----+
               .          |                                       .  |    |
               .          |     PAY ACK pay_id=1 ack_id=1 ack=1   .  |    V
          +----------+----+<-----------------------------------------+ OPEN
          |    .     |    |                                       .  |
          |    .     V    |     ACK ANK ack_id=1 ank_id=1 ack=1   .  |
          |    .     OPEN +----------------------------------------->+
          |    .          |                                       .  |
          |    .          .                                       .  .
          |    .                                                  .  
          |    |  Confirm_L(HOST(verse-udp-dtls://5.6.7.8:1234))  |
          +--->+------------------------------------------------->+ CLOSING
               |                                                  |    |
               |                                                  |    |
               O<-------------CLOSE TLS Connection----------------O<---+
               |                                                  |
        CLOSED +                                                  + CLOSED
               |                                                  |
               .                                                  .


New port could be random number from range 1000-65536, but this approach could bring some problems to firewall configuration. To avoid problems with firewall it is used property of statefull firewalls. When client sends new UDP packet, then client's statefull firewall remembers this UDP packet. It remembers following items: source address, source port, destination address and destination port. Server leaked in the UDP packet, because it's firewall configuration allow this. When response UDP packet is received from server, then statefull firewall will look to the table of UDP outgoing packets and it will find corresponding packet sent to the server. Thus this packet will be leaked in.


      UDP client                                          UDP server
    (1.2.3.4:1234)                                      (5.6.7.8:5678)
          o                                                   o
          |                                                   |
          |             src_addr: 1.2.3.4 src_port:1234       |
          O-+------------------------------------------------>+----+
          | |           dst_addr: 5.6.7.8 dst_port:5678       |    |
          | |                                                 |    |
          | |  +-------------------------------------------+  |    |
          | |  |      Statefull Firewall Table (UDP)       |  |    |
          | |  +----------+----------+----------+----------+  |    |
          | |  | src_addr | src_port | dst_addr | dst_port |  |    |
          | |  +----------+----------+----------+----------+  |    |
          | +->|  1.2.3.4 |   1234   |  5.6.7.8 |   5678   |  |    |
          |    +----------+----------+----------+----------+  |    |
          |      |    ^                                       |    |
          |      v    |   src_addr: 5.6.7.8 src_port:5678     |    |
          +<-----+    +---------------------------------------O<---+
          |               dst_addr: 1.2.3.4 dst_port:1234     |
          |                                                   |
          .                                                   .


How to use this property to open random UDP port at server? When we don't use only UDP, but TCP connection is used for user authentication and negotiation as Verse protocol do, then UDP ports used by client and server can be negotiated at TCP connection. When server sends first UDP packet with negotiated destination and source port, then firewall at client will drop this packet, but statefull firewall of server will add this packet to it's table. Thus "response" from client will be leaked in and UDP communication can start.


      UDP client                                          UDP server
    (1.2.3.4:1234)                                      (5.6.7.8:5678)
          o                                                   o
          |                                                   |
          | Drop       src_addr: 5.6.7.8 src_port:5678        |
          | by X<-----------------------------------------+---+
          | Firewall   dst_addr: 1.2.3.4 dst_port:1234    |   |
          |                                               |   |
          |    src_addr: 1.2.3.4 src_port:1234            V   |
          +-----------------------------------------------+-->+----+
          |    dst_addr: 5.6.7.8 dst_port:5678                |    |
          |                                                   |    |
          |            src_addr: 5.6.7.8 src_port:5678        |    |
          +<--------------------------------------------------+<---+
          |            dst_addr: 1.2.3.4 dst_port:1234        |
          |                                                   |
          .                                                   .


What is benefit of previous solution? It is possible to have hundreds of UDP connection at server and each connection could use it's own socket. There can not be usually more then 1000 opened sockets, because operating system has limits for maximal number of opened files/sockets. This limitation could be tweaked at Linux using `ulimit -n <max_number_of_opened_sockets>`.

Some implementation notes: for every new connection server has to generate random port number using following code:

```c
int socketfd;
struct sockaddr_in sock_addr;
socklen_t addr_len;
unsigned short port;

socketfd = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);

sock_addr.sin_family = AF_INET;
sock_addr.sin_addr.s_addr = htonl(INADDR_ANY);
sock_addr.sin_port = 0;

bind(socketfd, (struct sockaddr *)&sock_addr, sizeof(sock_addr));

addr_len = sizeof(sock_addr);
getsockname(socketfd, (struct sockaddr *)&sock_addr, &addr_len);
port = ntohs(sock_addr.sin_port);
```

When client is behind NAT and it is not possible to punch hole statefull firewall, because NAT changes source port of UDP packets, then Verse server should fallback for this client to solution described in following section about stateless firewalls. How to detect that client is behind NAT? The client should send it's own IP address in proposed ChangeL command. When this IP address is different from source IP address in TCP header, then it is clear that client is behind NAT. Client can get it's own IP address used for communication with Verse server after TCP handshake is performed (system call connect() was called) using following code:

```c
struct sockaddr_in server_tcp_sock_addr4;
struct sockaddr_in client_tcp_sock_addr4;
int tcp_socketdf;
socklen_t addr_len;
unsigned short port;
char str_addr[INET_ADDRSTRLEN];

tcp_socketfd = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP)

memset(&server_tcp_sock_addr4, 0, sizeof(struct sockaddr_in));
server_tcp_sock_addr4.sin_family = AF_INET;
server_tcp_sock_addr4.sin_addr.s_addr = inet_addr("127.0.0.1");
server_tcp_sock_addr4.sin_port = 12345;

connect(tcp_socketfd, (struct sockaddr*)&server_tcp_sock_addr4, sizeof(client_tcp_sock_addr4));

memset(&client_tcp_sock_addr4, 0, sizeof(client_tcp_sock_addr4));
client_tcp_sock_addr4.sin_family = AF_INET;
client_tcp_sock_addr4.sin_addr.s_addr = htonl(INADDR_ANY);;
client_tcp_sock_addr4.sin_port = 0;

bind(tcp_socketfd, (struct sockaddr *)&client_tcp_sock_addr4, sizeof(client_tcp_sock_addr4));

addr_len = sizeof(client_tcp_sock_addr4);
getsockname(socketfd, (struct sockaddr *)&client_tcp_sock_addr4, &addr_len);
inet_ntop(AF_INET, &(client_tcp_sock_addr4.sin_addr), str_addr, sizeof(str_addr));
port = ntohs(client_tcp_sock_addr4.sin_port);
```

Server gets client's IP address, when TCP handshake is performed and system call accept() is called:

```c
struct sockaddr_in client_tcp_sock_addr4;
int tcp_socketdf, client_sockfd;
socklen_t addr_len;

tcp_socketfd = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);

memset(&server_tcp_sock_addr4, 0, sizeof(struct sockaddr_in));
server_tcp_sock_addr4.sin_family = AF_INET;
server_tcp_sock_addr4.sin_addr.s_addr = htonl(INADDR_ANY);
server_tcp_sock_addr4.sin_port = htons(PORT);

bind(tcp_socketfd, (struct sockaddr*)&server_tcp_sock_addr4, sizeof(server_tcp_sock_addr4));

listen(tcp_socketfd, 10);

client_socketfd = accept(tcp_socketfd, (struct sockaddr*)&client_tcp_sock_addr4, &addr_len);
```

> Note: Previsou examples was simplified and uses only IPv4. Comparing addresses could be more complicated too, because server can use IPv6 and dualstack does address conversation when client uses onlu IPv4 e.g.: 127.0.0.1 is transformed to ::ffff:127.0.0.1.

### Negotiation of New UDP Connection and Stateless Firewalls ###

When Verse server is behind stateless firewall, then previous solution could not be used. In this situation it is possible to use simple and reliable solution. Port number for new connection could be random number from smaller range (e.g.: 20000-20019). Then there could be only 20 UDP sockets, that has to be shared between connections.

### Negotiation of New UDP Connection and Dynamic Firewalls ###

The most solid solution would incorporate communication of Verse server and dynamic firewall (e.g.: [FirewallD](https://fedorahosted.org/firewalld/)). This solution could use range number of ports and thus UDP socket per connection and it could be also used for clients behind NATs.