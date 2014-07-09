This is proposal of simple Javascript code using Verse library:

```javascript
var session = new verse.Session({
         url: 'ws://127.0.0.1:9000/',
         username: 'joe',
         password: 'secretpasswd'
      });

session.on_connect = function (session) {

    // Callback function called, when connection is accepted by Verse server
    function on_connect_accept(session_id, avatar_id) {
        session.session_id = session_id; // ?
        session.avatar_id = avatar_id;  // ?
        console.log('Connection accepted', session_id, avatar_id);
        var my_node_custom_type = 3333;
        var node = new session.Node(my_node_custom_type);
        session.my_node = node;
    }

    // Callback function called, when connection is terminated by Verse server
    function on_connect_terminate(error) {
        console.log('Session terminated: ', error);
    }

    // Callback function called, when new node was created at Verse server
    function on_node_create(node_id, parent_id, user_id, custom_type) {
        if(session.avatar_id == parent_id && custom_type == 3333) {
            var tag_group_custom_type = 4444;
            var tag_group = new session.TagGroup(node_id,
                tag_group_custom_type);
            session.my_node.id = node_id;
            session.my_tag_group = tag_group;
        }
        console.log('Node created: ', node_id, parent_id, user_id,
            custom_type);
    }

    // Callback function called, when new tag group was created at
    // Verse server
    function on_tag_group_create(node_id, tag_group_id, custom_type) {
        if(node_id == session.my_node.id) {
            var value_type = 'UINT32';
            var value_count = 1;
            var tag_custom_type = 5555;
            var tag = new session.Tag(node_id, tag_group_id, value_type,
                value_count, tag_custom_type);
            session.my_tag_group.id = tag_group_id;
            session.my_tag = tag;
        }
        console.log('Tag group created: ', node_id, tag_group_id,
            custom_type);
    }

    function on_tag_create(node_id, tag_group_id, tag_id, data_type, count,
        custom_type) {
        if(node_id == session.my_node.id &&
            tag_group_id == session.my_tag_group.id)
        {
            // Send value
            session.my_tag.set_value(10);
        }
        console.log('Tag created: ', node_id, tag_group_id, tag_id, data_type,
            count, custom_type);
    }
};

session.connect();

/*
var my_node_custom_type = 3333;
var node = new session.Node(my_node_custom_type);
*/
```

##References

1. http://dev.w3.org/html5/websockets/
2. http://www.w3schools.com/html/html5_webworkers.asp