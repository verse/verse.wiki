# Tag Group Commands #

Tag groups is data structure that is stored inside node and client can subscribe to inner content of tag group in similar way as it is subscribed to node.

Tag group encapsulates group of tags. Tag could be simple scalar value or vector of values (maximal length of such vector can be 4). Thus tag group is like a C structure or Object in Python/Javascript. Typical example of using tag group is transformation of 3D object. Transformation of 3D object could be assembled from vector of _position_, vector of _scale_ and quaternion of _rotation_. It is recommended to have previous vectors in one tag group, because clients can subscribe to this tag group and other tag groups (e.g. tag group with meta informations) can be ignored.

## Tag Group Create ##

Following command is used for creating new tag group. Client sends this command, when it wants to create new tag group at Verse server. Tag group is then created at Verse server, when client has permissions to write to the node. Verse server send this command in two cases:

1. New tag group is created at Verse server and client is subscribed in the node, where tag group was created.
2. Client was subscribed to node containing tag group.

Command for creating new tag group has following structure:

      0   1   2   3   4   5   6   7   8   9   10
    +---+---+---+---+---+---+---+---+---+---+---+
    | O | L | S |    Node ID    | Tg ID |   CT  |
    +---+---+---+---+---+---+---+---+---+---+---+

More detail description of structure:

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=64   |
    +---------------+
    |   Length=11   |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |*
    +---------------+---------------+---------------+---------------+
    |          TagGroup ID          |
    +---------------+---------------+
    |          Custom Type          |
    +---------------+---------------+

Items of command have following purpose:

* _OpCode_: identifier of this command
* _Length_: minimal length of this command
* _Share_: the length of address in bytes that is shared between commands with same OpCode.
* _Node ID_: the ID of node, where was created new tag group
* _TagGroup ID_: the ID of new tag group (it is unique inside of node). When client sends this command, then this value has to be -1 (0xFFFF).
* _Custom Type_: user defined type of this node.

## Tag Group Destroy ##

Following command is sent, when client wants to destroy some tag group and it is also sent by Verse server, when tag group was destroyed at Verse server and client was subscribed to the node, where tag group was destroyed.

Command for destroying tag group has following structure:

      0   1   2   3   4   5   6   7   8
    +---+---+---+---+---+---+---+---+---+
    | O | L | S |    Node ID    | Tg ID |
    +---+---+---+---+---+---+---+---+---+ 

More detail description of structure:

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 
    +---------------+
    |   OpCode=65   |
    +---------------+
    |   Length=9    |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |*
    +---------------+---------------+---------------+---------------+
    |          TagGroup ID          |
    +---------------+---------------+

Items of command have following purpose:

* _OpCode_: identifier of this command.
* _Length_: minimal length of this command.
* _Share_: the length of address in bytes that is shared between commands with same OpCode.
* _Node ID_: the ID of node, where was destroyed existing tag group.
* _TagGroup ID_: the ID of destroyed tag group.

## Tag Group Subscribe ##

When client wants to subscribe to tag group, then it has to send following command to the Verse server. When client has at least read access right to node containing tag group, then Verse server will send to the client [Tag Create](/verse/verse/wiki/Specification-of-Tag-Commands#tag-create) and [Tag Set](/verse/verse/wiki/Specification-of-Tag-Commands#tag-set-value) commands corresponding to tags stored in the tag group. Client will also receive any change of tags until client is unsubscribed from the tag group or tag group/node is destroyed.

      0   1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16
    +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    | O | L | S |    Node ID    | Tg ID |    Version    |     CRC32     |
    +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+

More detail description of structure:

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=66   |
    +---------------+
    |   Length=17   |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |*
    +---------------+---------------+---------------+---------------+
    |          TagGroup ID          |
    +---------------+---------------+---------------+---------------+
    |                            Version                            |
    +---------------+---------------+---------------+---------------+
    |                             CRC32                             |
    +---------------+---------------+---------------+---------------+

Items of command have following purpose:

* _OpCode_: identifier of this command.
* _Length_: minimal length of this command.
* _Share_: the length of address in bytes that is shared between commands with same OpCode.
* _Node ID_: the ID of node, where client wants to subscribe to tag group
* _TagGroup ID_: the ID of tag group client wants to subscribe.
* _Version_: Version of tag group (not supported yet and should be 0).
* _CRC32_: CRC32 of tag group (not supported yet and should be 0).

## Tag Group Unsubscribe ##

When client is not interested in tag group any more, then it has to send following command to the Verse server.

      0   1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16
    +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    | O | L | S |    Node ID    | Tg ID |    Version    |     CRC32     |
    +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+

More detail description of structure:

     0                   1         1         2     2             3
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    +---------------+
    |   OpCode=67   |
    +---------------+
    |   Length=17   |
    +---------------+
    |   Share=0/4   |
    +---------------+---------------+---------------+---------------+
    |                           Node ID                             |*
    +---------------+---------------+---------------+---------------+
    |          TagGroup ID          |
    +---------------+---------------+---------------+---------------+
    |                            Version                            |
    +---------------+---------------+---------------+---------------+
    |                             CRC32                             |
    +---------------+---------------+---------------+---------------+

Items of command have following purpose:

* _OpCode_: identifier of this command.
* _Length_: minimal length of this command.
* _Share_: the length of address in bytes that is shared between commands with same OpCode.
* _Node ID_: the ID of node, where client wants to unsubscribe from tag group
* _TagGroup ID_: the ID of tag group client wants unsubscribe.
* _Version_: Version of tag group (not supported yet and should be 0).
* _CRC32_: CRC32 of tag group (not supported yet and should be 0).