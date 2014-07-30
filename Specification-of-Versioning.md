When user want so subscribe to some data (node, tag group, etc.), then client sens corresponding command. For example for subscription to layer following function is called, when client is written in C language:

```c
int vrs_send_layer_subscribe(const uint8_t session_id,
    const uint8_t prio,
    const uint32_t node_id,
    const uint16_t layer_id,
    const uint32_t version)
```

When server supports versioning, then client can subscribe to specific version of layer, because it has saved local version of node. Parameter `version` has to be sent with corresponding checksum `crc32`. When required version is saved at server and `version` and `crc32` matches, then server can be sure that client has same version of layer that is stored in database of Verse server. Verse server will send in next step only diff between `version` and current state of layer. Thus it is not necessary to send whole layer to client, but Verse server will send only diff of layer.

## Simplified Example

Client has following version of cool house stored at local:

       +
      / \
     /   \
    +-----+
    |     | version: 20
    |     | crc32: 123456
    +-----+

User wants to continue to work on this house, then it sends _subscribe_ command with _version_ and _crc32_ to Verse server. Verse server has two version of this house in database (old 2D and shiny new 3D):

                               +
                              / \
       +                     +   \
      / \                   / \   +
     /   \                 /   \ /|
    +-----+               +-----+ |
    |     | version: 20   |     | + version: 25
    |     | crc32: 123456 |     |/  crc32: 234567
    +-----+               +-----+

After subscription Verse server will send to client only diff between versions 20 and 25 (25 is current version)