What is motivation for using TCP for data connection? It is not possible to use UDP connection in some cases. This could happen usually due to firewalls, routers and other network equipment.

##Basic Idea

How to achieve similar performance with TCP as with UDP at data connection? The biggest bottleneck of TCP protocol is it's reliability: delivery all data in right order. Why this is problem for real-time sharing? Despite receiver received some data, then TCP layer doesn't pass these data to application layer until all previous data has been received too.

When some packet is lost, then it is usual indication that congestion of link or receiver occurs. Congestion usually occurs, when sender sends lot of data. TCP layer can not pass this information about any congestion to application layer.

When TCP socket is in non-blocking mode, then it is recommended to periodically check size of outgoing queue. It is platform dependent; e.g. Linux uses:

```c
#include <sys/ioctl.h> /* ioctl() */
#include <linux/sockios.h> /* SIOCOUTQ */

int tcp_socket_fd;
int error, value;
error = ioctl(tcp_socket_fd, SIOCOUTQ, &value);
```

The value should be low. When the value is increasing faster then size of data pushed to TCP stack with send(), then it denotes congestion on link or congestion of receiver.

When congestion is detected, then passing more data to TCP stack is useless. Passing data to TCP stack will be delayed until congestion pass (the value is decreased under limit). Thus obsolete data could be filtered out using queue in application layer.

```
                  Application queue             TCP stack
                 --+---+---+---+---+        +---+---+---+---+
Data connection -->|   |   |   |   |---X--->|   |   |   |   |------> send 
                 --+---+---+---+---+   ^    +---+---+---+---+
                                       |
                       ioctl(tcp_socket, SIOCOUTQ, &value);
```

##Negotiation

[[User authentication|Specification-of-User-Authentication]] is the same, when UDP is used for data connection. Difference is in [[negotiation|Specification-of-Negotiation]] of data connection, because data connection will be the existing TCP connection.

##References

1. [Jiang, H. Dovrolis, C. Passive Estimation of TCP Round-Trip Times](http://www.cc.gatech.edu/~dovrolis/Papers/rtt.pdf)