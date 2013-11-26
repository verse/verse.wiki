Current implementation of Verse serve does not save any data on disk. Everything is stored in memory and all data are lost, when Verse server is closed or it crashes. Another nasty side effect is necessity to store nodes in memory despite no Verse client use these nodes.

From previous reasons we plan to use NoSQL database called [MongoDB](http://www.mongodb.org/).

## Proposed Document Structure ##
All Verse entities like node, tag groups, tags and layers will be stored in following structure.

```json
{
  "server_id": "verse.tul.cz:12345",
  "nodes": [
    {
      "node_id": 70345,
      "versions": [],
      "tag_groups": [],
      "layers": []
    },
    {
      "node_id": 67374,
      "versions": [],
      "tag_groups": [],
      "layers": []
    },
  ]
}
```

It means that all nodes will be stored in collection. Own data of node (owner, permissions, parent nodes, etc.) will be stored in collection called `versions`. Thus database will store last **N** versions of node due to Verse server configuration. Items `tag_groups` and `layers` will store collection of versioned tag groups and layers.

Simple example of complete configuration could look like this:

```json
{
  "server_id": "verse.tul.cz:12345",
  "nodes": [
    {
      "node_id": 70345,
      "versions": [
        {
          "version": 3,
          "crc32": 564892,
          "tag_group": 0,
        }
      ],
      "tag_groups": [
        {
          "tg_id": 0,
          "versions": [
            {
              "version": 0,
              "tags": [
                {
                  "tag_id": 0,
                  "data_type": "Uint8",
                  "count": 1,
                  "custom_type": 8752,
                  "data": [56]
                },
                {
                  "tag_id": 1,
                  "data_type": "Float32",
                  "count": 3,
                  "custom_type": 45127,
                  "data": [43.01, -23.34, 0.01]
                }
              ]
            }
          ]
        }
      ],
      "layers": [
      ]
    }
  ]
}
```