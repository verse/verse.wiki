Current implementation of Verse serve does not save any data on disk. Everything is stored in memory and all data are lost, when Verse server is closed or it crashes. Another nasty side effect is necessity to store nodes in memory despite no Verse client use these nodes.

From previous reasons we plan to use NoSQL database called [MongoDB](http://www.mongodb.org/).

## Proposed Document Structure ##
All Verse entities like node, tag groups, tags and layers will be stored in following structure.

```json
{
  "server_id": "verse.tul.cz:12345",
  "nodes": [
    {
      "node_id": 4294967296,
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

## Versioning ##

Following structures are designed with versioning in mind, but it could be also used for storing current state of data shared at Verse server. Structure of generic entity looks like this:

```json
{
  "entity_id": 54273,
  "versions": [
    {
      "version": 4294967296,
      "data": "Current data ..."
    },
    {
      "version": 0,
      "data": "First version of data ..."
    },
  ]
}
```

Every entity could have 4294967296 (2^32) versions. Thus `version` equal 4294967296 will be the current version.

### Node Data ###

Own node data will be stored in following structure:

```json
{
  "version": 6,
  "crc32": 587412,
  "owner_id": 1001,
  "custom_type": 54784,
  "permissions": [
    {
      "user_id": 1002,
      "perm": 3
    },
    {
      "user_id": 65535,
      "perm": 0
    }
  ],
  "parent_node_id": 3,
  "child_node_ids": [547514, 547515, 547516],
  "tag_groups": [0, 1, 4],
  "layers": [0, 1]
}
```
> **Note:** items `parent_node_id` and `child_node_ids` contains duplicity of information and could lead to inconsistency of data, when server crashes.

### Tag Group and Tag Data ###

Tag groups and tags will be stored in following structure:

```json
{
  "version": 0,
  "crc32": 1384277,
  "custom_type": 46972,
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
```

### Layer Data ###

Layers and items of layers could be stored in following structure:

```json
{
  "layer_id": 0,
  "versions": [
    {
      "version": 4294967296,
      "crc32": 0,
      "parent_layer_id": null,
      "child_layers": [],
      "data_type": "Float32",
      "vec_size": 3,
      "custom_type": 372819,
      "values": [
        {
          "id": 3,
          "value": [8271.1910, 30283,001, -0,010121]
        },
        {
          "id": 5,
          "value": [0.0, 0.0, 1.0]
        }
      ]
    }
  ]
}
```

Versioning of layers would be done in different way. Each version of layer will not include all values, but it will include only changes. It is good to repeat that layers are like sparse vectors and you can indexed items with integer values.

       0     1     2     3     4     5     6     7
    +-----+-----+     +-----+           +-----+-----+
    | 0.1 | 0.0 |     | 1.0 |           | 2.1 | 9.4 | ... version: 0
    +-----+-----+-----+-----+-----+     +-----+-----+
          | 0.3 | 2.6 | nil | 5.3 |           | 9.3 | ... version: 1
          +-----+-----+-----+-----+           +-----+

Previous visualization means that first version of layer includes values at indexes: {0: 0.1}, {1: 0.0}, {3: 1.0}, {6: 2.1}, {7: 9.4}. The second version has changed value at index {1: 0.3} and {7: 9.3}. The second version of layer has also new items at indexes: {2: 2.6} and {4: 5.3}. Finally second version of layer doesn't have value at index {3: _nil_}. These two versions will produce following current state of layer:

       0     1     2     3     4     5     6     7
    +-----+-----+-----+     +-----+     +-----+-----+
    | 0.1 | 0.3 | 2.6 |     | 5.3 |     | 2.1 | 9.3 | ... current version
    +-----+-----+-----+     +-----+     +-----+-----+

## Example ##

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
          "tag_groups": [0]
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