Verse uses generic data model. All data are stored in Nodes organized to tree data structure. Each node could be identified by unique ID. Each node has also its parent node except root node. Nodes can contain tag groups and layers. Tag groups can contain tags used for sharing scalar or vector values. Layers are intended for sharing dictionaries or arrays of scalar or vector values.

## Special Nodes
Verse server automatically creates several nodes during start. It is **root node** with _ID=0_, **parent node of avatar nodes** with _ID=1_, **parent node of user nodes** with _ID=2_, **parent node of scene nodes** with _ID=3_ and **user nodes**. These special nodes are read-only except _parent node of scene nodes_. On the contrary everybody can write to this parent of scene nodes. It means that everybody can make child node there and create own scene.

    Node:0.................Root Node
     |
     +->Node:1.............Parent of Avatar Nodes
     |   |
     |   +->Node:65537.....Example of Avatar Node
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
ID of user node is equal to ID of user. Such node includes special tag group holding other information about user. Current implementation shares only real name of user.

    Node:0
     |
     +->Node:2.............Parent of User Node
     |   |
     |   +->Node:1000......Example of User Node
     .       |
     .       +->TagGroup:0...Tag Group with User Info
                 |
                 +->Tag:0.....Real User Name (e.g.: "Rachel Green")

### Avatar Nodes
ID of avatar is the same as avatar node. This ID is generated, when client is successfully authenticated at Verse server. Owner of avatar node is not user itself but owner is server. User can write to this node. Access permissions are set in this way, because this avatar node is essential for creating new nodes by client. Avatar node is parent node of new nodes created by client.

Avatar nodes has one special child node owned by server. User does not have write permission to this node. Other users can read this node containing simple description of client application. Current implementation creates tags with information of client hostname, time of login (Unix time in seconds shared with long unsigned int), client name and version.

    Node:0.......................Root Node
     |
     +->Node:1...................Parent of Avatar Nodes
     |   |
     |   +->Node:65537...........Example of Avatar Node
     |       |
     .       +->Node:65572.......Example of Client Info Node
     .           |
     .           +->TagGroup:0...Tag Group with Client Info
                    |
                    +->Tag:0.....(custom_type:0) Client Hostname (e.g.: "127.0.0.1")
                    |
                    +->Tag:1.....(custom_type:1) Login Time (e.g.: 1375733906)
                    |
                    +->Tag:2.....(custom_type:2) Client Name (e.g.: "Blender")
                    |
                    +->Tag:3.....(custom_type:3) Client Version (e.g.: "2.68a")