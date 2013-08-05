# Draft of Verse Protocol

This page contains new concept of verse resend mechanism, handshake, teardown etc. Keep in mind, that following text is work in progress. Copyright 2008-2013 Jiří Hnídek.

## Principles of Verse

The Verse protocol uses client-server architecture. The server holds data and distributes changes of data between connected clients. For example, when a client sends a message containing new position of the object to the server, then server would retransmit this information to other clients interested in this object. From this point of view the Verse protocol looks like a network protocol used in gaming applications, but the Verse protocol allows much more. Applications can share not only the object transformations but also geometry and topology of objects, materials, textures, UV coordinates etc. On the other side, the Verse protocol does not allow to use multicast connections because each client requires a different set of data. Each client can support a different types of data (for example: only geometry and object transformations) as well as each client is usually subscribed to different nodes.

The specification of Verse protocol is split into several parts:

* [[Data Types|Specification-of-Data-Types]]
* [[Transport Layer|Specification-of-Transport-Layer]]
* [[Security|Specification-of-Security]]
* [[Structure of Packet and Message|Specification-of-Structure-of-Packet-and-Message]]
* [[User Authentication|Specification-of-User-Authentication]]
* [[Negotiation|Specification-of-Negotiation]]
* [[Handshake of Datagrame Connection|Specification-of-Handshake]]
* [[Teardown of Datagrame Connection|Specification-of-Teardown]]
* [[Resend Mechanism|Specification-of-Resend-Mechanism]]
* [[Congestion Control|Specification-of-Congestion-Control]]
* [[Flow Control|Specification-of-Flow-Control]]

Proposal of WebSocket and TCP variant

* [[TCP Variant|TCP-Variant]] **(WIP)**
* [[Websocket Variant|WebSocket-Variant]] **(WIP)**

Following sections contains specification of commands:

* [[Node Commands|Specification-of-Node-Commands]]
* [[Tag Group Commands|Specification-of-Tag-Group-Commands]]
 * [[Tag Commands|Specification-of-Tag-Commands]]
* [[Layer Commands|Specification-of-Layer-Commands]]

## Data Model
Verse uses generic data model. All data are stored in Nodes organized to tree data structure. Each node could be identified by unique ID. Each node has also its parent node except root node. Nodes can contain tag groups and layers. Tag groups can contain tags used for sharing scalar or vector values. Layers are intended for sharing dictionaries or arrays of scalar or vector values.

## Special Nodes
Verse server automatically creates several nodes during start. It is **root node** with _ID=0_, **parent node of avatar nodes** with _ID=1_, **parent node of user nodes** with _ID=2_, **parent node of scene nodes** with _ID=3_ and **user nodes**. These special nodes are read-only except _parent node of scene nodes_. On the contrary everybody can write to this parent of scene nodes. It means that everybody can make child node there and create own scene.

    Node:0.................Root Node
     |
     +->Node:1.............Parent of Avatar Nodes
     |   |
     |   +->Node:65537.....Example og Avatar Node
     |
     +->Node:2.............Parent of User Node
     |   |
     |   +->Node:100.......User Node of Fake User (Server)
     |   |
     |   +->Node:1000......Example of User Node
     |   |
     |   +->Node:65535.....User Node of Fake User (Other Users)
     |
     +->Node:3.............Parent of Scene Nodes
         |
         +->Node:65540.....Example of Scene Node

### User Nodes
ID of user node is equal to ID of user. Such node includes special tag group holding other information about user (e.g. name)