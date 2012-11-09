# Resend Mechanism #

The basic requirement for resend mechanism of datagram connection is delivery of the actual data with low latency. Many protocols guarantee delivery of packet in right order, like TCP does. This feature will be shown as useless and even unwanted.

## Example of Resend Mechanism ##

Basic principles of resend mechanism will be described on the following example. It is assumed, that the payload packet with ID=33 contained information an about object position. This packet was sent from a client to the server. The server received this packet and sent the acknowledgement packet back to the client.

A while after the client sent new payload packet. This packet had ID=34 and contained new position of the object. This packet was lost. The server detected this loss, when the payload packet with ID=35 was received because the server expected the packet with ID=34. After this, the server sent acknowledgement packet containing information about reception of packet 35 and loss of the packet 34.

Lets assume, that this acknowledgement packet was received by the client. How the client processed this acknowledgement packet? If the client resent content of the lost packet 34, then the server would receive obsolete position of the object and it would lead to inconsistence of shared data. On the other side the lost packet could contain some useful and still valid informations (for example, information about position of some other object, command to delete some object etc.). The client consequently had to pick non-obsolete data from lost packet and pack them to a new packet.

If TCP was used on transport layer, then the packet loss would be solved very ineffectively from our point of view. If the packet 34 was lost, then processing of all following packets would be suspended until content of the packet 34 would be delivered (SACK is considered). Such behaviour would have negative effect on fluency of the object movement.

How to deal with case, when the packet 34 is not lost but it is only delayed? This is an open question and will be discussed later.

## Description of Resend Mechanism ##

The basic principle of the resend mechanism is acknowledgement of a payload packet with an acknowledgement packet. A positive acknowledgement will be described first and then will be described a negative acknowledgement.

Each payload packet has unique ID (Payload ID). A host increments the counter of sent packets every time it sends a payload packet. When the counter reaches value 2^32, then value is reset to zero.

### Positive Acknowledgment ###

Upon receiving a receives payload packet, then host immediately sends an acknowledgement packet to the peer. This acknowledgement packet has unique ID (ACK NAK ID) and it contains at least one message with the acknowledgement of the received payload packet. This packet could contain more acknowledgement messages (will be described later). The uniqueness of  ACK NAK ID is guaranteed by the same mechanism as in the case of Payload ID.

Delivery of acknowledgment packet is uncertain, because an unreliable datagram protocol on the transport layer is used. Therefore, possibility of delivery of an acknowledge packet to other side is maximized. All the ACK and NAK messages from previous acknowledgment packets are added to further packets, including a payload packet. It is clear, that adding the ACK and NAK messages to packets have to be somehow limited. The ACK and NAK messages could not be added to the packet infinitely long, because the ACK and NAK messages would fill the whole packet in a short time. It is obvious, that traffic with low a packet loss could produce sequence of ACK messages. A method of compression of ACK and NAK messages will be described later.

To avoid infinite increase of the ACK and NAK messages, acknowledgment of acknowledgment has to be added to the Verse resend mechanism. The ID of the last received acknowledgment packet is added to the packet sent to the peer. This ID is called ANK ID. When the peer receives such packet, then it  knows that it is not necessary to send ACK and NAK messages included in the confirmed acknowledgement packet. Of course, this ANK ID is sent in further outgoing packets too until a newer acknowledgement packet is received. Then the acknowledged value of the ANK ID is updated. When a packet containing the valid ANK ID is lost, then this or updated value of the ANK ID will be sent in some further packet. Following picture includes example of communication:

     client                                       server
       o                                            o
       |                                            |
       |                 pay_id=31                  |
       +------------------------------------------->+
       |                                            |
       |                                            |
       |             ack_id=17  ack=31              |
       +<-------------------------------------------+
       |                                            |
       |        pay_id=52  ack_id=17  ack=31        |
       +<-------------------------------------------+
       |                                            |
       |                                            |
       |       ack_id=26  ank_id=31  ack=52         |
       +------------------------------------------->+
       |                                            |
       |    pay_id=32 ack_id=26 ank_id=31 ack=52    |
       +------------------------------------------->+
       |                                            |
       |                                            |
       |       ack_id=18   ank_id=52   ack=32       |
       +<-------------------------------------------+
       |                                            |
       |    pay_id=53 ack_id=18 ank_id=52 ack=32    |
       +<-------------------------------------------+
       |                                            |
       |                                            |
       .                                            .
       .                                            .

### Negative Acknowledgment ###

Negative acknowledgment informs the peer, that one ore more packets were lost. The host detects packet loss, when a packet with Payload ID=N is not received, but packet with Payload _ID=N+i_ is received, for _i={2, 3, 4, ...}_. The host then send an acknowledgment packet containing ACK(N+i) message, set of NAK messages: _NAK(N), NAK(N+1), ..., NAK(N+i-1)_ plus all the ACK and NAK messages from the previous acknowledgment packets, which were not acknowledged. When delayed packets are (considered as lost) received, then it is possible to process non-obsolete data from these packets, but it is easier to drop the delayed packets.

For properly working resend mechanism it is necessary to send regularly an empty payload packet to peer, when there is not any payload data to send. It helps to detect lost packets and an empty payload packets also work as a keep alive packets. When the host does not receive any packet from its peer during 30 seconds, then this connection is considered as closed. The following picture demonstrate loss of payload packet:

     client                                        server
       o                                             o
       |                                             |
       |                 pay_id=31                   |
       +-------------------------------------------->+
       |                                             |
       |                                             |
       |             ack_id=17  ack=31               |
       +<--------------------------------------------+
       |                                             |
       |        pay_id=52  ack_id=17  ack=31         |
       +<--------------------------------------------+
       |                                             |
       |                                             |
       |        ack_id=26  ank_id=31  ack=52         |
       +-------------------------------------------->+
       |                                             |
       | pay_id=32 ack_id=26 ank_id=31 ack=52        |
       +-------------------------------------->X     |
       |                                             |
       |    pay_id=33 ack_id=26 ank_id=31 ack=52     |
       +-------------------------------------------->+
       |                                             |
       |                                             |
       |     ack_id=18 ank_id=52 nak=32 ack=33       |
       +<--------------------------------------------+
       |                                             |
       | pay_id=53 ack_id=18 ank_id=52 nak=32 ack=33 |
       +<--------------------------------------------+
       |                                             |
       |                                             |
       .                                             .
       .                                             .

When the host receives an acknowledgement packet containing the NAK message, then the appropriate payload packet is loaded from history of sent packets. The host chooses non-obsolete data from lost packet, adds them to a new packet and this packet is sent to the peer with new ID (the packet may contain additional new data). The lost packet can be removed from history of sent packets and a new one has to be added to this history.

### Immediate Acknowledgment ###

If Verse client or server has data to send, when some payload packet from the peer arrives, then it is not necessary to send the acknowledgment packet first and then payload packet. It is possible to add the acknowledgment packet to the payload packet and send them both immediately to the peer.


     client                                       server
       o                                            o
       |                                            |
       |                 pay_id=79                  |
       +------------------------------------------->+
       |                                            |
       |      pay_id=51  ack_id=62  ack=79          |
       +<-------------------------------------------+
       |                                            |
       .                                            .
       .                                            .

If server or client sent acknowledgment packet and then payload packet, then nothing wrong would happen, but it would be little bit inefficient:


     client                                       server
       o                                            o
       |                                            |
       |                 pay_id=79                  |
       +------------------------------------------->+
       |                                            |
       |           ack_id=62    ack=79              |
       +<-------------------------------------------+
       |                                            |
       |      pay_id=51  ack_id=62  ack=79          |
       +<-------------------------------------------+
       |                                            |
       .                                            .
       .                                            .

## Compression of ACK and NAK messages ##

This could be a sequence of the ACK and NAK messages from an acknowledgement packet:


          ack=31, ack=32, nak=33, ack=34, ack=35, ack=36, nak=37, nak=38, nak=39, nak=40, ack=41

and small visualization:


     ack: +---------------+       +-----------------------+              +--------------------+
     id:  |31     32      |33     |34     35      36      |37     38     |39     40     41    |
     nak: +               +-------+                       +--------------+                    +

There is a large number of the ACK and NAK messages, because the packet containing valid ANK ID is not delivered immediately. This sequence could be split into the several subsequences containing only ACK messages:


     AckSeq_i = ( ack_1(N_i), ack_2(N_i), ..., ack_n(N_i + k) )

and NAK messages:


     NakSeq_{j} = ( nak_{1}(N_{j}), nak_{2}(N_{j}), ..., nak_{m}(N_j + p) )

Original sequence could be denoted as:


     AckSeq_{1}, NakSeq_{2}, ..., AckSeq_{q}

If the last message of sequence and all first messages from each subsequence are kept and other messages from subsequence are dropped, then original sequence could be compressed to following one:


          ack=31, nak=33, ack=34, nak=37, ack=39, ack=41
    
     ack: +-------+       +-------+       +----------------+
     id:  |31     |33     |34     |37     |39      41      |
     nak: +       +-------+       +-------+                +

in general:


     AckSeq_1(ack_1(N_1)), NakSeq_2(nak_1(N_2)), ..., AckSeq_q(ack_1(N_q)), AckSeq_q(ack_n(N_q))

> *Note:*
> 
> * Congestion and flow control will decrease number of NAK messages in packets.
>* It is possible to delay sending of the acknowledgment packet, when it is not necessary to send NAK message or payload packet to the peer and there is congestion on the way to the peer (more details in section Congestion Control).