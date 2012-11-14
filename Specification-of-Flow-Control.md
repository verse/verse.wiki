# Flow Control #

[Flow control](http://en.wikipedia.org/wiki/Flow_Control) is mechanism avoiding congestion of receiver.

## Flow Control Types ##

Type of flow control is negotiated between client and server during handshake at datagram connection. There are three types of flow control:
* FC_RESERVED = 0 (this value should never be used)
* FC_NONE = 1 (it means that no flow control is used and sender can congest receiver)
* FC_TCP_LIKE = 2

## Windows Size ##

_Windows Size_ from Verse packet header is used for flow control, but there is only 16 bits reserved for this purpose. Thus, _Window Size_ could be only 2**16 Bytes. It is not enough for high speed network that are used in these days. For these reason Verse server and client could negotiate shifting _FTR_RWIN_SCALE_ of _Window Size_ at datagram connection.

> More details about negotiation of flow control type and _Window Size_ shifting could be found in [[Negotiation|Specification-of-Negotiation]] section.

## Rules ##

Every receiver should set maximal size of each incoming queue. Receiver should send actual amount of free space in incoming queue to sender in every packet (item _Window size_). Sender should not send more unacknowledged data, than received _Window size_ << _FTR_RWIN_SCALE_.

## Benefits of Flow Control ##
* Many clients will not be able to congest server.
* Fast server will not be able to congest slow client.
* Client connected to many servers could not be congested by servers.
