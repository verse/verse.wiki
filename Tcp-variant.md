What is motivation for using TCP for data connection? It is not possible to use UDP connection in some cases. This could happen usually due to firewalls, routers and other network equipment.

##Basic Idea

How to achieve similar performance with TCP as with UDP at data connection? The biggest bottleneck of TCP protocol is it's reliability: delivery all data in right order. Why this is problem for real-time sharing? Despite receiver received some data, then TCP layer doesn't pass these data to application layer until all previous data has been received too.

When some packet is lost, then it is usual indication that congestion of link or receiver occurs. Congestion usually occurs, when sender sends lot of data. TCP layer can not pass this information about any congestion to application layer. To find out congestion it is necessary to have two connection. The first connection will be used data and the second connection will be used for acknowledgement. Acknowledgement connection will try to find congestion. When congestion occurs, then passing data to TCP will be delayed until congestion pass. Thus duplicity of data could be filtered out using queue in application layer.

```
                  Application queue             TCP stack
                 --+---+---+---+---+        +---+---+---+---+
Data connection -->|   |   |   |   |---X--->|   |   |   |   |------> send 
                 --+---+---+---+---+   ^    +---+---+---+---+
                                       |
                                       |  +---+---+--
            Acknowledgement connection +--|   |   |<----- receive
                                          +---+---+--
```