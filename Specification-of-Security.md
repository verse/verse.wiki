# Communication Securing #

TCP connection uses communication securing in every case and it requires [TLS](http://en.wikipedia.org/wiki/TLS) protocol. The securing is required in this case, because TCP connection is used for user authentication.

A communication securing of datagram connection is optional feature in new Verse specification, because it is useless in many cases. For example, when you have computers connected only in local network (server and clients are on the same computer, synchronization of cluster computers for CAVE, computers in small animation studio, etc). When communication is secured at lower layer with [IPsec](http://en.wikipedia.org/wiki/IPsec), then using any other securing of Verse protocol is useless too.

What is required from communication securing for Verse protocol?

* Mutual authentication
* Negotiation of cryptographic keys
* Asymmetric and symmetric encryption for securing data
* Hash functions for data integrity
* Datagram protocol at Transport layer

All these requirements best fits [DTLS](http://en.wikipedia.org/wiki/DTLS) protocol.