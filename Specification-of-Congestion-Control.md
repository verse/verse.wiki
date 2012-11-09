# Congestion Control

The congestion control can avoid congestion between two sides of communication. TCP and DCCP protocols have congestion control mechanisms. TCP and DCCP support [ECN](http://en.wikipedia.org/wiki/Explicit_Congestion_Notification) (Explicite Congestion Notification). ECN works in this way: when queue of some router starts to be full, then router marks outgoing packet with ECN flag. The receiver of marked packet have to inform sender about starting congestion on the route and sender should decrease rate of sending packets. There are many other problems: ECN have to be negotiated by both sides of communication, routers have to support ECN, etc.

Unfortunately network API doesn't support ECN flags (we don't have chance to get information about ECN flag in received packet, when we use UDP). On the other side marking packet with ECN flag by routers is only warning. When queue of the router is full, then packets are dropped and we don't receive "echo" packet (acknowledgement about receiving). We know about congestion and we can decrease the rate of sending packets too ("do it late" is better then "never do it").

WIP