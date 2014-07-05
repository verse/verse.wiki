# Python Verse API

This Python API allows to communication with verse server using _verse_ module. Keep in mind that this module is coded in C and it available only for Linux platform now.

```python
import verse
```

This module contains one class called Session and some constants. When Python Verse client wants to create new connection with verse server, then new session object has to be created:

```python
import verse
import time

session = verse.Session("localhost", "12345", verse.DGRAM_SEC_DTLS)

while(True):
    session.callback_update()
    time.sleep(1)
```

The method _callback_update_ calls all callback functions. Callback function are not registered using special functions like [C API](C-API). The object _session_ contains predefined callback methods which do only basic debug print. If you want to define your own callback functions, then child class of _verse.session_ has to be created:

```python
import verse as vrs
import time

class MySession(vrs.Session):
    def _receive_user_authenticate(self, username, methods):
        """Callback function for user authenticate"""
        print("MY user_authenticate(): ",
              "username: ", username,
              ", methods: ", methods)
        if username=="":
            username = input('username: ')
            self.send_user_authenticate(username, \
                vrs.UA_METHOD_NONE, "")
        else:
            if methods.count(vrs.UA_METHOD_PASSWORD)>=1:
                password = input('password: ')
                self.send_user_authenticate(username, \
                    vrs.UA_METHOD_PASSWORD, password)
            else:
                print("Unsuported authenticate method")

    def _receive_connect_accept(self, user_id, avatar_id):
        """Custom callback function for connect accept"""
        # Subscribe to node that is root of node tree
        self.send_node_subscribe(prio=vrs.DEFAULT_PRIORITY, \
            node_id=0, version=0)

    def _receive_node_create(self, node_id, parent_id, user_id, custom_type):
        """Custom callback function that is called, when client received"""
        """command node_create"""
        self.send_node_subscribe(vrs.DEFAULT_PRIORITY, node_id, 0)

def main():
    session = MySession("localhost", "12345", vrs.DGRAM_SEC_DTLS)

    while(True):
        session.callback_update()
        time.sleep(1)

if __name__ == '__main__':
    main()

```

Python Verse client will subscribe to node 0 in previous example after full connection with server is established.

## Constants ##

Verse module has simple content. It contains several constants:

    CONN_TERM_AUTH_FAILED, CONN_TERM_CLIENT, CONN_TERM_ERROR, CONN_TERM_HOST_DOWN
    CONN_TERM_HOST_UNKNOWN, CONN_TERM_SERVER, CONN_TERM_SERVER_DOWN, CONN_TERM_TIMEOUT
    DEFAULT_PRIORITY, DGRAM_SEC_DTLS, DGRAM_SEC_NONE, PRINT_DEBUG_MSG, PRINT_ERROR,
    PRINT_INFO, PRINT_NONE, PRINT_WARNING, TIMEOUT, UA_METHOD_NONE, UA_METHOD_PASSWORD
    VALUE_TYPE_REAL16, VALUE_TYPE_REAL32, VALUE_TYPE_REAL64, VALUE_TYPE_STRING8
    VALUE_TYPE_UINT8, VALUE_TYPE_UINT16, VALUE_TYPE_UINT32, VALUE_TYPE_UINT64,
    VERSION, PERM_NODE_READ, PERM_NODE_WRITE, SUPER_USER_UID, OTHER_USERS_UID,
    ROOT_NODE_ID, AVATAR_PARENT_NODE_ID, USERS_PARENT_NODE_ID, SCENE_PARENT_NODE_ID,
    ROOT_NODE_CT, AVATAR_PARENT_NODE_CT, USERS_PARENT_NODE_CT, SCENE_PARENT_NODE_CT,
    AVATAR_NODE_CT, AVATAR_INFO_NODE_CT, USER_NODE_CT

## Functions ##

Module verse has only two functions: `set_debug_level`, `set_client_info` and one class `Session`.

Function `set_debug_level(debug_level)` is used for setting debug level. There is 5 debug levels:

 * PRINT_DEBUG_MSG
 * PRINT_ERROR
 * PRINT_INFO
 * PRINT_NONE
 * PRINT_WARNING

Function `set_client_info(name, version)` is used for setting information about client.

## Errors ##

When something in verse module goes wrong, then _verse.VerseError_ error is raised.

## Class Session ##

### Members ###

When client connects to Verse server, then hostname and port of Verse server is stored in two members of class:

 * hostname
 * service

### Methods ###

There are two types of methods: _send_ methods, _receive_ methods and _callback_update_ method. _Send_ methods are called directly from Verse client. _Receive_ methods should never be called directly from Verse client. _Receive_ methods are callback functions. Default _receive_ methods of Session class do only debug print, when appropriate command is received and _callback_update()_ method is called. _Receive_ methods should be overloaded to do something useful in child class as it is demonstrated in previous example. All methods of Session class could be split to several several "sections":

 * [Session methods](Python-API-Session)
 * [Node methods](Python-API-Nodes)
 * [TagGroup methods](Python-API-TagGroup)
 * [Tag methods](Python-API-Tag)
 * [Layer methods](Python-API-Layer)
