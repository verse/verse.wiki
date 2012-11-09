# Flow Control #

[Flow control](http://en.wikipedia.org/wiki/Flow_Control) is mechanism avoiding congestion of receiver. Receiver set how many data can sender send and sender has to follow it. Receiver send this information to sender in every packet (item _Window size_). I'm not sure about exact meaning of _Window size_. Should it represent number of packets or size of data? There are many other things to discuss: for example, receiver set window size to zero ... how could we recovery from this situation? When should receiver decrease size of window and how much? etc.

Benefits of flow control:
* Many clients will not be able to congest server.
* Fast server will not be able to congest slow client.
* Client connected to many servers could not be congested by servers.

WIP