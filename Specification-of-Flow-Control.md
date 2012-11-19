# Flow Control #

[Flow control](http://en.wikipedia.org/wiki/Flow_Control) is mechanism avoiding congestion of receiver.

## Flow Control Types ##

Type of flow control is negotiated between client and server during handshake at datagram connection. There are three types of flow control:
* FC_RESERVED = 0 (this value should never be used)
* FC_NONE = 1 (it means that no flow control is used and sender can congest receiver)
* FC_TCP_LIKE = 2

## Windows Size ##

_Windows Size_ from Verse packet header is used for flow control, but there is only 16 bits reserved for this purpose. Thus, _Window Size_ could be only 2**16 Bytes. It is not enough for high speed network that are used in these days. For these reason Verse server and client could negotiate shifting _RWIN_SCALE_ of _Window Size_ at datagram connection.

> _Note:_ More details about negotiation of flow control type and _Window Size_ shifting could be found in [[Negotiation|Specification-of-Negotiation]] section.

## Rules ##

Every receiver should set maximal size of each incoming queue. Receiver should send actual amount of free space in incoming queue to sender in every packet (item _Window size_). Sender should not send more unacknowledged data, than received _Window Size_ << _RWIN_SCALE_. How much data can sender send? It is not so simple task as for TCP protocol, because data are not send and stored as stream.

Data are transfered and store as commands. Each command has address and one command could rewrite another command in queue, when these commands have same address. For these reason sender could only estimate how many space will packet occupy in incoming queue of receiver. The worst case should be considered. It means that every command will have unique address in incoming queue of receiver and thus no command will not rewrite existing command in incoming queue of receiver. Length of each command should be considered as is. It means that length is expressed without any padding or additional structures which could be used for storing commands in queue.

When receiver receives packet with more data, than it is possible to store in incoming queue, then it should drop this packet. When there is no free space in incoming queue, then receiver should send _Window Size_ equal to zero. If sender receive packet with _Window Size_ == 0, then it doesn't mean that sender should not send any packet to receiver. Sender has to send at least empty keep alive packets. Thus it is possible to recovery from situation, when receiver has full incoming queue. When incoming queue became not full, then sender will be informed about it in response on keep alive packet.

## Benefits of Flow Control ##
* Many clients will not be able to congest server.
* Fast server will not be able to congest slow client.
* Client connected to many servers could not be congested by servers.
