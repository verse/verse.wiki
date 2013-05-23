## Tag Commands ##

```python
def send_tag_create(self, prio, node_id, taggroup_id, data_type, count, custom_type)
```
```python
def _receive_tag_create(self, node_id, taggroup_id, tag_id, data_type, count, custom_type)
```
```python
def send_tag_destroy(self, prio, node_id, taggroup_id, tag_id)
```
```python
def _receive_tag_destroy(self, node_id, taggroup_id, tag_id)
```
```python
def send_tag_set_value(self, prio, node_id, taggroup_id, tag_id, data_type, values)
```
```python
def _receive_tag_set_value(self, node_id, taggroup_id, tag_id, values)
```