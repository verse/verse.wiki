# Python Verse API

Keep in mind that this page is only proposal of new Python API

This Python API allows to communication with verse server using _verse_ module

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

The method _callback_update_ calls all callback objects. Callback function are not registered using special functions. The object _session_ contains predefined callback functions that do only basic debug print. If you want to define your own callback functions, then child class of _verse.session_ has to be created:

```python
import verse as vrs

class MySession(vrs.Session):
    def receive_user_authenticate(self, username, methods):
        """Callback function for user authenticate"""
        print("MY user_authenticate(): ",
              "username: ", username,
              ", methods: ", methods)
        if username=="":
            username = input('username: ')
            self.send_user_authenticate(username, vrs.UA_METHOD_NONE, "")
        else:
            if methods.count(vrs.UA_METHOD_PASSWORD)>=1:
                password = input('password: ')
                self.send_user_authenticate(username, vrs.UA_METHOD_PASSWORD, password)
            else:
                print("Unsuported authenticate method")

    def receive_connect_accept(self, user_id, avatar_id):
        """Custom callback function for connect accept"""
        # Subscribe to node that is root of node tree
        self.send_node_subscribe(prion=vrs.DEFAULT_PRIORITY, node_id=0, version=0)

    def receive_node_create(self, node_id, parent_id, user_id, type):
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