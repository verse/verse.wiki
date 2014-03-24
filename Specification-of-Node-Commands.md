# Node Commands #

Node commands are commands used for creating/destroying of nodes. This group of commands also includes commands used for changing properties nodes and relations between nodes and users.

## Node Create ##

Following command is used for creating new node. Client sends this command, when creating of new node at Verse server is requested. Creating of new node is guaranteed, when resource limit at Verse server are not exceeded. Verse server sends this command in two cases.

1. New node is created at Verse server
2. Client was subscribed to node including child nodes

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
    +---------------+
    |   OpCode=32   |
    +---------------+
    |   Length=15   |
    +---------------+
    |  Share=0/4/6  |
    +---------------+---------------+
    |           User ID             |*
    +---------------+---------------+---------------+---------------+
    |                          Parent ID                            |*
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |
    +---------------+---------------+---------------+---------------+
    |         Custom Type           |
    +---------------+---------------+

Items of this command has following purpose:

* *OpCode:* identifier of this command type.
* *Length:* minimal length of this command.
* *Share:* the length of address in bytes that is shared between commands with same OpCode.
* *User ID:* the unique identifier of owner of this node. When verse client sends this command to the server, then this ID has to be same as ID of client user.
* *Parent ID:* the unique identifier of node that is parent of this node. When verse client sends this command to the server, then this ID has to be same as ID of client avatar node.
* *Node ID:* the unique identifier of node. When verse client sends this command to the server, then this item has to have value -1 (0xFFFFFFFF).
* *Custom Type:* user defined type of this node. Nodes created by client can have *Custom Type* in range 32-65535. Lower values are reserved for special nodes created by server (User Nodes, Avatar Nodes, etc.).

## Node Destroy ##

Following command is used for destroying existing node. Clients sends this command, when destroying of existing node is requested. Server send this command, when node was destroyed.

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
    +---------------+
    |   OpCode=33   |
    +---------------+
    |   Length=6    |
    +---------------+---------------+---------------+---------------+
    |                            Node ID                            |
    +---------------+---------------+---------------+---------------+

* *OpCode:* identifier of this command type.
* *Length:* minimal length of this command.
* *Node ID:* the unique identifier of node that will be deleted or was deleted.

## Node Subscribe ##

Only client sends following command, when it wants to subscribe to data stored in node.

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
    +---------------+
    |   OpCode=34   |
    +---------------+
    |   Length=14   |
    +---------------+---------------+---------------+---------------+
    |                            Node ID                            |
    +---------------+---------------+---------------+---------------+
    |                            Version                            |
    +---------------+---------------+---------------+---------------+
    |                             CRC32                             |
    +---------------+---------------+---------------+---------------+

* *OpCode:* identifier of this command type.
* *Length:* minimal length of this command.
* *Node ID:* the unique identifier of node
* *Version:* the version of node (not supported yet, should be 0)
* *CRC32:* CRC32 sum of data stored in node (not supported yet, should be 0)

## Node Unsubscribe ##

Client sends following code, when client is no more interested in data stored in node.

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
    +---------------+
    |   OpCode=35   |
    +---------------+
    |   Length=14   |
    +---------------+---------------+---------------+---------------+
    |                            Node ID                            |
    +---------------+---------------+---------------+---------------+
    |                            Version                            |
    +---------------+---------------+---------------+---------------+
    |                             CRC32                             |
    +---------------+---------------+---------------+---------------+

* *OpCode:* identifier of this command type.
* *Length:* minimal length of this command.
* *Node ID:* the unique identifier of node
* *Version:* the version of node (not supported yet, should be 0)
* *CRC32:* CRC32 sum of data stored in node (not supported yet, should be 0)

## Node Link ##

This command is sent, when node changes it's own parent node. This command can be sent by client and server.

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=37   |
    +---------------+
    |   Length=11   |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                         Parent Node ID                        |*
    +---------------+---------------+---------------+---------------+
    |                          Child Node ID                        |
    +---------------+---------------+---------------+---------------+

* *OpCode:* identifier of this command type.
* *Length:* minimal length of this command.
* *Share:* the length of address in bytes that is shared between commands with same OpCode.
* *Parent Node ID:* ID of new parent node
* *Child Node ID:* ID of node changing it's own node

## Node Permissions ##

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=38   |
    +---------------+
    |   Length=10   |
    +---------------+
    |  Share=0/4/6  |
    +---------------+---------------+
    |           User ID             |*
    +---------------+---------------+
    |  Permissions  |*
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |
    +---------------+---------------+---------------+---------------+

## Node Umask ##

     0 1 2 3 4 5 6 7
    +---------------+
    |   OpCode=39   |
    +---------------+
    |   Length=3    |
    +---------------+
    |  Permissions  |
    +---------------+

## Node Owner ##

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
    +---------------+
    |   OpCode=40   |
    +---------------+
    |   Length=9    |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+
    |           User ID             |*
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |
    +---------------+---------------+---------------+---------------+

## Node Lock ##

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=41   |
    +---------------+
    |   Length=11   |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                          Avatar ID                            |*
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |
    +---------------+---------------+---------------+---------------+

## Node Unlock ##

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=42   |
    +---------------+
    |   Length=11   |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                          Avatar ID                            |*
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |
    +---------------+---------------+---------------+---------------+

## Node Priority ##

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=43   |
    +---------------+
    |   Length=8    |
    +---------------+
    |   Share=0/1   |
    +---------------+
    |   Priority    |*
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |
    +---------------+---------------+---------------+---------------+
