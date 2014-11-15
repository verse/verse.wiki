## Node Commands ##

### Create ###

```python
def send_node_create(self, custom_type)
```
```python
def cb_receive_node_create(self, node_id, parent_id, user_id, custom_type) 
```
### Destroy ###
```python
def send_node_destroy(self, prio, node_id) 
```
```python
def cb_receive_node_destroy(self, node_id) 
```
### Change Parent Node ###
```python
def send_node_link(self, prio, parent_node_id, child_node_id) 
```
```python
def cb_receive_node_link(self, parent_node_id, child_node_id)
```
### Lock ###
```python
def send_node_lock(self, prio, node_id) 
```
```python
def cb_receive_node_lock(self, node_id, avatar_id) 
```
### Unlock ###
```python
def send_node_unlock(self, prio, node_id) 
```
```python
def cb_receive_node_unlock(self, node_id, avatar_id)
```
### Change Owner ###
```python
def send_node_owner(self, prio, node_id, user_id) 
```
```python
def cb_receive_node_owner(self, node_id, user_id)
```
### Node Permissions ###
```python
def send_node_perm(self, prio, node_id, user_id, perm) 
```
```python
def cb_receive_node_perm(self, node_id, user_id, perm)
```
### Node Priority ###
```python
def send_node_priority(self, prio, node_id, priority)
```
### Subscribe ###
```python
def send_node_subscribe(self, prio, node_id, version, crc32)
```
```python
def cb_receive_node_subscribe(self, node_id, version, crc32)
```
### Unsubscribe ###
```python
def send_node_unsubscribe(self, prio, node_id, versioning) 
```
```python
def cb_receive_node_unsubscribe(self, node_id, version, crc32)
```