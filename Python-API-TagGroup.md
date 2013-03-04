## TagGroup Commands ##

```python
def send_taggroup_create(self, prio, node_id, taggroup_id, custom_type)
```
```python
def _receive_taggroup_create(self, node_id, taggroup_id, custom_type)
```
```python
def send_taggroup_destroy(self, prio, node_id, taggroup_id)
```
```python
def _receive_taggroup_destroy(self, node_id, taggroup_id)
```
```python
def send_taggroup_subscribe(self, prio, node_id, taggroup_id, version, crc32)
```
```python
def _receive_taggroup_subscribe(self, node_id, taggroup_id, version, crc32)
```
```python
def send_taggroup_unsubscribe(self, prio, node_id, taggroup_id, version, crc32)
```
```python
def _receive_taggroup_unsubscribe(self, node_id, taggroup_id, version, crc32)
```