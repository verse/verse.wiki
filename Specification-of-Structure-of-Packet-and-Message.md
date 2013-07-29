## Structure of Packet and Message ##

Verse protocol uses UDP and TCP transport protocol. When UDP protocol is used, then commands are transmited in packets. When TCP is used, then commands are transmited in messages. Packets and messages has following structure.

## Structure of Message ##

When TCP is used during authentication and data exchange, then each message in the stream has following format:

        0             0 0   1         1         2                   3
        0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
       +-------+-------+---------------+---------------+---------------+
     0 |Version|      Reservation      |          Message Size         |
       +-------+-------+---------------+---------------+---------------+
     1 |                            Commands                           |
       .                                                               .
       
       .                                                               .
       |                                                               |
       +---------------------------------------------------------------+

Items have following meaning:

* *Version* version of protocol.
* *Reservation* reservation
* *Message Size* message size including header in bytes. Minimal size of message is 4 bytes.
* *Commands* system or node commands.

## Structure of Packet ##

The structure of a packet was designed with respect to the resend mechanism described below. The packet should have following structure:


        0             0 0   1         1         2                   3
        0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
       +-------+-------+-+-+-+-+-+-----+---------------+---------------+
       |       |       |P|A|A|S|F|     |                               |
     0 |Version|  RES  |A|C|N|Y|I| RES |            Window Size        |
       |       |       |Y|K|K|N|N|     |                               |
       +-------+-------+-+-+-+-+-+-----+---------------+---------------+
     1 |                           Payload ID                          |
       +---------------+---------------+---------------+---------------+
     2 |                           ACK_NAK ID                          |
       +---------------+---------------+---------------+---------------+
     3 |                             ANK ID                            |
       +---------------+---------------+---------------+---------------+
     4 |                        ACK & NAK Commands                     |
       .                                                               .
       .                                                               .
       +---------------+---------------+---------------+---------------+
       |                       Next System Commands                    |
       .                                                               .
       .                                                               .
       |                                                               |
       +---------------+---------------+---------------+---------------+
       |                         Node Commands                         |
       .                                                               .
       .                                                               .
       |                                                               |
       +---------------+---------------+---------------+---------------+

Each item has following meaning:

* *Version* version of protocol.
* *RES* reserves for major version number or other bit flags. Sender must set this field to all zeroes on generated packet, and receivers must ignore its value.
* *PAY* if this flag is switched on, then this packet is payload packet and item Payload ID contains valid value. If this flag is switched off, then Payload ID is ignored.
* *ACK* if this flag is switched on, then this packet contains acknowledgement messages and ACK ID contains valid value. If this flag is switched off, then ACK ID is ignored.
* *ANK* if this flag is switched on, then this ANK ID contains valid value. If this flag is switched of, then ANK ID is ignored.
* *SYN* this flags is used during handshake.
* *FIN* this flag is used during teardown.
* *RES* next reservation for other bit flags. Sender must set this field to all zeroes on generated packet, and receivers must ignore its value.
* *Window Size* _(uint16)_ Number of packet, that could be sent to the peer.
* *Payload ID* _(uint32)_ ID of payload packet.
* *ACK_NAK ID* _(uint32)_ ID of ACK_NAK packet (packet containing ACK  and NAK messages).
* *ANK ID* _(uint32)_ ID of last acknowledged Payload ID.
* *ACK & NAK Commands* commands with positive (ACK) and negative (NAK) acknowledgement messages.
* *Next System Commands* commands changing connection (negotiation commands, etc.).
* *Node Commands* commands changing data nodes.

### Commands ###

ACK commands, NAK commands commands are messages with fixed structure:

      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 8 0 1 2 3 4 5 6 7 8 9
     +---------------+---------------+---------------+---------------+---------------+
     |    ID=1       |              Acknowledged Payload Packet ID                   |
     +---------------+---------------+---------------+---------------+---------------+

and NAK command has the following structure:


      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 8 0 1 2 3 4 5 6 7 8 9
     +---------------+---------------+---------------+---------------+---------------+
     |    ID=2       |              Acknowledged Payload Packet ID                   |
     +---------------+---------------+---------------+---------------+---------------+

Other system commands and node commands have different structure. When we want to use command with maximal length 254B, then command has following structure:


      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 8 0 1
     +---------------+---------------+---------------+---------------+
     |      ID       |  Length<255   |    Data...                    |
     +---------------+---------------+                               |
     |                                                               |
     .                                                               .
     |                                                               |
     +---------------+---------------+---------------+---------------+

When 254 bytes is not enough, then we can use command with following structure:


      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 8 0 1
     +---------------+-+-+-+-+-+-+-+-+---------------+---------------+
     |      ID       |1|1|1|1|1|1|1|1|             Length            |
     +---------------+-+-+-+-+-+-+-+-+---------------+---------------+
     |                             Data...                           |
     .                                                               .
     .                                                               .
     |                                                               |
     +---------------+---------------+---------------+---------------+

In general 9'th bit of the command indicates if the Length item will be 7bits or 31bits long.

The ID of each command exactly determines inner structure of the command and  of items. Thanks to this description, it is not necessary to store the size of transferred data in the packet. Commands are not aligned to 4 octets but are sequentially lined up.

No padding is used and commands are packed to the packet as a data stream. Example of packing ACK and NAK commands to the packet is shown on the following figure:


      0                   1                   2                   3
      0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 8 0 1
     +---------------+---------------+---------------+---------------+
     |    ID=1       |                                               |
     +---------------+---------------+---------------+---------------+
     |               |    ID=2       |                               |
     +---------------+---------------+---------------+---------------+
     |                               |    ID=1       |               |
     +---------------+---------------+---------------+---------------+
     |                                               |    ID=2       |
     +---------------+---------------+---------------+---------------+
     |                                                               |
     +---------------+---------------+---------------+---------------+
     |    ID=1       |                                               |
     +---------------+---------------+---------------+---------------+
     |               |
     +---------------+