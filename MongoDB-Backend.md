Current implementation of Verse serve does not save any data on disk. Everything is stored in memory and all data are lost, when Verse server is closed or it crashes. Another nasty side effect is necessity to store nodes in memory despite no Verse client use these nodes.

From previous reasons we plan to use NoSQL database called [MongoDB](http://www.mongodb.org/).

## Proposed Document Structure ##

All Verse entities like node, tag groups, tags and layers will be stored in collections. There will be collection for nodes, collection for tag groups and collection for layers. This is example of node collection:

```json
{
  "_id": "ObjectId(534833910feb4b0700000001)",
  "node_id": 67373,
  "custom_type": 54784,
  "versions": [],
  "tag_groups": [],
  "layers": []
},
{
  "_id": "ObjectId(534833910feb4b07000000543)",
  "node_id": 67374,
  "custom_type": 54785,
  "versions": [],
  "tag_groups": [],
  "layers": []
}
```

It means that all nodes will be stored in collection. Own data of node (owner, permissions, parent nodes, etc.) will be stored in collection called `versions`. Thus database will store last **N** versions of node due to Verse server configuration. Items `tag_groups` and `layers` will store collection of versioned tag groups and layers.

## Versioning ##

Following structures are designed with [versioning](Specification-of-Versioning) in mind, but it could be also used for storing current state of data shared at Verse server. Structure of generic entity looks like this:

```json
{
  "_id": "ObjectId(534833910feb4b07000000543)",
  "entity_id": 54273,
  "current_version": 5,
  "versions": {
      "4294967296": {
        "data": "The latest saved version of data ..."
      },
      "3": {
        "data": "Saving this version of data was requested by some client ..."
      },
    }
  }
}
```

Every entity could have 4294967296 (2^32) versions. Thus `version` equal 4294967296 will be the current version.

### Node Data ###

Own node data will be stored in following structure:

```json
{
  "_id": "ObjectId(534833910feb4b07000000543)",
  "node_id": 65545,
  "current_version": 6,
  "owner_id": 1001,
  "versions": {
    "4294967296": {
      "crc32": 587412,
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
      "child_node_ids": [547514, 547515, 547516],
      "tag_groups": ["ObjectId(534833910feb4b07000000621)"],
      "layers": ["ObjectId(534833910feb4b07000001111)"]
    }
  }
}
```

### Tag Group and Tag Data ###

Tag groups and tags will be stored in following structure:

```json
{
  "_id": "ObjectId(534833910feb4b07000000621)",
  "taggroup_id": 65540,
  "current_version": 0,
  "custom_type": 46972,
  "versions": {
    "crc32": 1384277,
    "tags": {
      "0": {
        "tag_id": 0,
        "data_type": "Uint8",
        "count": 1,
        "custom_type": 8752,
        "data": [56]
      },
      "1": {
        "tag_id": 1,
        "data_type": "Float32",
        "count": 3,
        "custom_type": 45127,
        "data": [43.01, -23.34, 0.01]
      }
    }
  }
}
```

### Layer Data ###

Layers and items of layers could be stored in following structure:

```json
{
  "_id": "ObjectId(534833910feb4b07000001111)",
  "layer_id": 2,
  "parent_layer_id": 0,
  "data_type": "Float32",
  "custom_type": 372819,
  "vec_size": 3,
  "versions": {
    "4294967296": {
      "crc32": 0,
      "values": {
        "3": [8271.1910, 30283,001, -0,010121],
        "5": [0.0, 0.0, 1.0],
        "8": [1.0, 0.001, -2.1],
      }
    }
  }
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

    > db.nodes.find()

```json
{
  "node_id": 70345,
  "versions": [
    {
      "version": 3,
      "crc32": 564892,
      "tag_groups": [0]
    }
  ]
}
```

    > db.tag_groups.find()

```json
{
  "_id": "ObjectId(534833910feb4b07000001111)",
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
```

### User Authentication ###

It is recommended to protect database with username and password. It is possible
to do this using command Mongo console `mongo`:

    $ mongo
    use verse_server_localhost;
    db.addUser( { user: "verse", pwd: "super_secret_pass", roles: [ "readWrite" ] } );

On new version of MongoDB method `addUsers` is deprecated and it is recommended to use

    db.createUser( { user: "verse", pwd: "super_secret_pass", roles: [ "readWrite" ] } );

For more information look at http://docs.mongodb.org/manual/reference/method/db.createUser/

### Important Links ###

* http://docs.mongodb.org/manual/tutorial/add-user-administrator/
* http://docs.mongodb.org/manual/tutorial/add-user-to-database/