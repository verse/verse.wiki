What is motivation for using TCP for data connection? It is not possible to use UDP connection in some cases. This could happen usually due to firewalls, routers and other network equipment.

##Basic Idea

How to achieve similar performance with TCP as with UDP at data connection? The biggest bottleneck of TCP protocol is it's reliability: delivery all data in right order. Why this is problem for real-time sharing? Despite receiver received some data, then TCP layer doesn't pass these data to application layer until all previous data has been received too.

When some packet is lost, then it is usual indication that congestion of link or receiver occurs. Congestion usually occurs, when sender sends lot of data. TCP layer can not pass this information about any congestion to application layer. To detect congestion it is recommended to have two connection. The first connection will be used only for data and the second connection will be used for acknowledgement. Every [[message|Specification-of-Structure-of-Packet-and-Message]] sent at data connection is acknowledged at acknowledgement connection.

```
sender                 receiver
 dat                     dat
  o  ack                  o  ack
  |   o                   |   o
  |   |   Msg, ID=X       |   |
  +---|------------------>+---|---+
  |   |                   |   |   |
  |   |        Ack=X      |   |   |
  |   +<------------------|---+<--+
  |   |                   |   |
```

This approach can estimate RTT at links between sender and receiver. When acknowledgement is not received during RTO, then congestion at data connection is cosidered.

When MAX-MIN fairness is considered, then probability of congestion at acknowledgement connection is much more lower then congestion at data connection, because acknowledgement connection does not generate so big traffic as data connection.

When congestion occurs, then passing data to TCP stack is useless. Passing data to TCP stack will be delayed until congestion pass. Thus obsolete data could be filtered out using queue in application layer.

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

##Negotiation

[[User authentication|Specification-of-User-Authentication]] is the same, when UDP is used for data connection. Difference is in [[negotiation|Specification-of-Negotiation]] of data connection, because data connection will be the existing TCP connection. It is necessary to negotiate connection for acknowledgement.

##References

1. [Jiang, H. Dovrolis, C. Passive Estimation of TCP Round-Trip Times](http://www.cc.gatech.edu/~dovrolis/Papers/rtt.pdf)