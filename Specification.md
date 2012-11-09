# Proposal of New Verse Protocol

This page contains new concept of verse resend mechanism, handshake, teardown etc. Keep in mind, that following text is work in progress. Copyright 2008-2012 Jiří Hnídek.

## Principles of Verse

The Verse protocol uses client-server architecture. The server holds data and distributes changes of data between connected clients. For example, when a client sends a message containing new position of the object to the server, then server would retransmit this information to other clients interested in this object. From this point of view the Verse protocol looks like a network protocol used in gaming applications, but the Verse protocol allows much more. Applications can share not only the object transformations but also geometry and topology of objects, materials, textures, uv coordinates etc. On the other side, the Verse protocol does not allow to use multicast connections because each client requires a different set of data. Each client can support a different types of data (for example: only geometry and object transformations) as well as each client is usually subscribed to different objects.

The specification of Verse protocol is split into several parts:

* [[Data Types|Specification/Data_Types]]
* [[Transport Layer|Specification/Transport_Layer]]
* [[Security|Specification/Security]]
* [[Structure of Packet and Message|Specification/Structure_of_Packet_and_Message]]
* [[User Authentication|Specification/User_Authentication]]
* [[Negotiation|Specification/Negotiation]]
* [[Handshake of Datagrame Connection|Specification/Handshake]]
* [[Teardown of Datagrame Connection|Specification/Teardown]]
* [[Resend Mechanism|Specification/Resend_Mechanism]]
* [[Congestion Control|Specification/Congestion_Control]]
* [[Flow Control|Specification/Flow_Control]]

Following sections contains specification of commands:

* [[Node Commands|Specification/Node_Commands]]
* [[Tag Group Commands|Specification/Tag_Group_Commands]]
 * [[Tag Commands|Specification/Tag_Commands]]
* [[Layer Commands|Specification/Layer_Commands]]