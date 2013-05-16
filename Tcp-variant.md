What is motivation for using TCP for data connection? It is not possible to use UDP connection in some cases. This could happen usually due to firewalls, routers and other network equipment.

##Basic Idea

How to achieve similar performance with TCP as with UDP at data connection? The biggest bottleneck of TCP protocol is it's reliability: delivery all data in right order. Why this is problem for real-time sharing? Despite receiver received some data, then TCP layer doesn't pass these data to application layer until all previous data has been received too.

When some packet is lost, then it is usual indication that congestion of link or receiver occurs. Congestion usually occurs, when sender sends lot of data. TCP layer can not pass this information about any congestion to application layer.

### Size of Outgoing TCP Queue

When TCP socket is in non-blocking mode, then it is recommended to periodically check size of outgoing TCP queue. It is platform dependent; e.g. Linux uses:

```c
#include <sys/ioctl.h> /* ioctl() */
#include <linux/sockios.h> /* SIOCOUTQ */

int tcp_socket_fd;
int error, queue_size;
error = ioctl(tcp_socket_fd, SIOCOUTQ, &queue_size);
```

The `queue_size` should be low. When the `queue_size` is increasing faster then size of data pushed to TCP stack with `send()`, then it denotes congestion on link or congestion of receiver.

It is also useful to know the maximal size of socket buffer for outgoing data:

```c
#include <sys/types.h>
#include <sys/socket.h>

int tcp_socket_fd;
int buffer_size, int_size;
int_size = sizeof(int_size);
getsockopt(tcp_socket_fd, SOL_SOCKET, SO_RCVBUF, (void *)&buffer_size, &int_size);
```

When congestion is detected, then passing more data to TCP stack is useless. Passing data to TCP stack will be delayed until congestion pass (the `queue_size` is decreased under limit). Thus obsolete data could be filtered out using queue in application layer (Command queue).

### Sending of Data
Verse library should try to push data from _Command queue_ periodically each frame. The period is influenced by FPS of client application. All commands pushed from _Command queue_ in one "push" should be encapsulated into the [Message](https://github.com/verse/verse/wiki/Specification-of-Structure-of-Packet-and-Message#structure-of-message)

                                                pushed offset   poped offset
                                                |               |
                       Command queue            |   TCP stack   |
                     --+---+---+---+---+        +---+---+---+---+
    Data connection -->|   |   |   |   |---+--->|   |   |   |   |------> send 
                     --+---+---+---+---+   |    +---+---+---+---+
                                           |
                                           |    +---+---+---+---+
                                           +--->|   |   |   |   | History of commands
                                                +---+---+---+---+

The _poped offset_ and _pushed offset_ are equal to zero before communication starts. When first command is pushed to TCP stack, then _pushed offset_ is increased of the command size. The command is added to the history of commands. This history of commands needn't include full command, but it has to include command address and current comman offset. The command offset is computed using:

    command offset = poped offset + command size.

_Presumption: commands are pushed periodically to TCP stack influenced by negotiated FPS. Thus it is enough to check current TCP queue size using `ioctl()` before pushing commands to TCP._

When current TCP queue size is different from previous TCP queue size, then it means that some commands were sent. This difference is used for computation of current _poped offset_:

    poped offset = poped offset + last queue size - current queue size

Then it is also possible to remove commands with smaller command offset then current _poped offset_ from history of commands.

### TODO
* Estimate congestions
* Fragmentation of messages and commands

##Negotiation

[[User authentication|Specification-of-User-Authentication]] is the same, when UDP is used for data connection. Difference is in [[negotiation|Specification-of-Negotiation]] of data connection, because data connection will be the existing TCP connection.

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
           ₊----+<--------Change_R(COOKIE(Rt5#i0^f@&z2))-----------+ NEGOTIATE
           |    |  Change_L(DED(http://khronos.org/collada.ded))   | cookie,ded
           |    |                                                  |
           V    |   Change_R(HOST(verse-tcp-tls://5.6.7.8:*))      |
      NEGOTIATE +---------Confirm_R(COOKIE(Rt5#i0^f@&z2))--------->+-NEGOTIATE--+
      cookie,ded|         Change_R(COOKIE(^DD31*$cZ6#t))           | newhost    |
                | Confirm_L(DED(http://khronos.org/collada.ded))   |            |
                |                                                  |            |
                |                  Confirm_R(HOST())               |            |
    STREAM_OPEN +<---Change_L(HOST(verse-tcp-tls://5.6.7.8:B))-----+<-----------+
           |    |         Confirm_R(COOKIE(^DD31*$cZ6#t))          |
           |    |                                                  |
           |    |    Confirm_L(HOST(verse-tcp-tls://5.6.7.8:B))    |
           +--->+------------------------------------------------->+ STREAM_OPEN
                |                                                  |
                .                                                  .
                .                                                  .

##References

1. [Jiang, H. Dovrolis, C. Passive Estimation of TCP Round-Trip Times](http://www.cc.gatech.edu/~dovrolis/Papers/rtt.pdf)