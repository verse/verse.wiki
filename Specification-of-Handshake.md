# Handshake #

This handshake is used at datagram (UDP) connection. The handshake is required, because client and server have to allocate system resources for queues, packet history for datagram connection. The design of handshake is inspired by the [DCCP](http://tools.ietf.org/html/rfc4340) protocol. The handshake is shown on following picture:


            client                                       server
              o                                            o
              |                                            |
       CLOSED +                                            + LISTEN
              |                                            |
              |             PAY SYN pay_id=0               |
      REQUEST +------------------------------------------->+----+
              |                                            |    |
              |      PAY SYN pay_id=0 ack_id=0 ack=0       |    V
         +----+<-------------------------------------------+ RESPOND
         |    |                                            |
         V    |  PAY ACK ANK pay_id=1 ack_id=0 ank=0 ack=0 |
     PARTOPEN +------------------------------------------->+----+
              |                                            |    |
              |  PAY ACK ANK pay_id=1 ack_id=1 ank=0 ack=1 |    V
         +----+<-------------------------------------------+ OPEN
         |    |                                            |
         V    |        ACK ANK ack_id=1 ank=1 ack=1        |
         OPEN +------------------------------------------->+
              |                                            |
              .                                            .
              .                                            .

Both sites of communication are in several states during communication. The client is progressively switched from state *CLOSED* to state *REQUEST* then *PARTOPEN* and finaly *OPEN*. The server is switched from state *LISTEN* to state *RESPOND* and then *OPEN*. The server can switch in special cases from *LISTEN* state to *RESPOND* state, *PARTOPEN* state and then to the *OPEN* state (it will be described in negotiation section). The server can switch to state *PARTOPEN* and *WAIT* in special cases of new port number negotiation. The client can switch to *WAIT* state too (will be described later).

## Closed->Request, Listen->Respond ##

Only the client can begin communication. The client begins communication with payload packet containing PAY ID=0 and flag SYN switched on. The client sends this packet repeatedly until it receives acknowledgment of this packet from the server. The client has to stop sending SYN packet when timeout expires. The server responses on SYN packet with payload packet. This packet has *SYN* and *ACK* flag switched on. It means that this packet is acknowledgment packet containing ACK message. The Server responses on all SYN packets with the same SYN-ACK packet. Repeated sending of SYN packet increases probability of communication initiation.

Following picture contains all possible scenarios during the first phase of handshake:


            client                                       server
              o                                            o
              |                                            |
       CLOSED +                                            + LISTEN
              |                                            |
              |             PAY SYN pay_id=0               |
      REQUEST +------------------------------------->X     |
              |                                            |
              |                                            |
              |                                            |
              |                                            |
              |             PAY SYN pay_id=0               |
      timeout +------------------------------------------->+ RESPOND
              |                                            |    |
              |        PAY ACK SYN pay_id=0 ack_id=0 ack=0 |    |
              |     X<-------------------------------------+<---+
              |                                            |
              |             PAY SYN pay_id=0               |
      timeout +------------------------------------------->+----+
              |                                            |    |
              |                                            |    |
              |                                            |    |
              |             PAY SYN pay_id=0               |    |
      timeout +------------------------------------------->+----+----+
              |                                            |    |    |
              |    PAY ACK SYN pay_id=0 ack_id=0 ack=0     |    |    |
     PARTOPEN +<-------------------------------------------+<---+    |
              |                                            |         |
              |    PAY ACK SYN pay_id=0 ack_id=0 ack=0     |         |
         drop +<-------------------------------------------+<--------+
              |                                            |
              .                                            .
              .                                            .

Picture contains following cases:

* First case shows packet loss of SYN packet.
* Second case shows packet loss of acknowledgment packet SYN-ACK.
* Third case shows successful sending and acknowledgment of SYN packet.
* Last case shows successful sending and acknowledgment of SYN packet, but client is already switched to PARTOPEN state and this packet will be dropped.

## Request->Partopen, Respond->Open ##

When client receives acknowledgment SYN-ACK, then client is switched to state *PARTOPEN* and client starts to send payload packeta with pay_id=1 and ack message ack=1. Next received SYN-ACK packets will be dropped. Client sends this second payload packet pay_id=1 repeatedly to solve problem with packet loss.

Server acknowledges payload packets pay_id=1 with payload packet pay_id=1 containing ack message (ack=1). Server acknowledges all payload packets with pay_id=1 with the same packet described previously. This mechanism again preserve problems  with packet loss. Server is switched to state OPEN, when payload packet pay_id=1 is received, but it still has to response for payload packets with pay_id=1. Server has to be able to work in normal state (verse resend mechanism described prevously), when it is in OPEN state.

Following picture shows all possible scenarios during second state of handshake:


            client                                       server
              o                                            o
              |                                            |
              .                                            .
              .                                            .
              |                                         -->+ RESPOND
              |                                            |    |
              |        SYN pay_id=0 ack_id=0 ack=0         |    |
     PARTOPEN +<-------------------------------------------+<---+
         |    |                                            |
         |    |          pay_id=1 ack_id=0 ack=0           |
         +--->+------------------------------------->X     |
              |                                            |
              |                                            |
              |                                            |
              |                                            |
              |          pay_id=1 ack_id=0 ack=0           |
      timeout +------------------------------------------->+ OPEN
              |                                            |    |
              |          pay_id=1 ack_id=1 ack=1           |    |
              |     X<-------------------------------------+<---+
              |                                            |
              |          pay_id=1 ack_id=0 ack=0           |
      timeout +------------------------------------------->+----+
              |                                            |    |
              |                                            |    |
              |                                            |    |
              |                                            |    |
              |          pay_id=1 ack_id=0 ack=0           |    |
      timeout +------------------------------------------->+----+----+
              |                                            |    |    |
              |          pay_id=1 ack_id=1 ack=1           |    |    |
         OPEN +<-------------------------------------------+<---+    |
              |                                            |         |
              |          pay_id=1 ack_id=1 ack=1           |         |
         drop +<-------------------------------------------+<--------+
              |                                            |
              .                                            .
              .                                            .

*Notes:*
* There are two phases of handshake, because server should allocate system resources for resend mechanism, when it is clear, that packets can travel from client to server and from server to client. It means server could allocate system resources, when server is switched to state OPEN. Client can allocate system resources for resend mechanism, when client is switched to state PARTOPEN.
* It could be better, when both client and server would choose first pay_ids randomly (not zero values).
* All packet of handshake are also payload packet. Therefore these packet can contain other useful messages. For example: negotiation about encryption, port redirect, window size etc.
* The client should use exponential-backoff timer to send repeated packet during REQUEST and PARTOPEN states. The first retransmission should occur after approximately one second, backing off to not less than one packet every 16 seconds.
* Client should not send packet infinitively long, when there is no response from server. There should be some timeout solving situation, when server die (server or client is disconnected from net, server craches etc.). It holds for both parts of handshake.
* Both client and server can send only one ACK command in each packet during handshake and this ACK command have to be next to header (it has to be the first system command). Packets can not contain any NAK command during handshake. Each packet can not contain more then one ACK command during handshake.