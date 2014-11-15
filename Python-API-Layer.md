## Layer Commands ##

Verse Python API contains following methods for working with layer.

### Create

```python
def cb_receive_layer_create(self, node_id, parent_layer_id, layer_id, data_type, count, custom_type) 
```
```python
def send_layer_create(self, prio, node_id, parent_layer_id, data_type, count, custom_type) 
```

### Destroy

```python
def cb_receive_layer_destroy(self, node_id, layer_id) 
```
```python
def send_layer_destroy(self, prio, node_id, layer_id) 
```

### Subscribe

```python
def cb_receive_layer_subscribe(self, node_id, layer_id, version, crc32) 
```
```python
def send_layer_subscribe(self, prio, node_id, layer_id, version, crc32)
```

### UnSubscribe

```python
def cb_receive_layer_unsubscribe(self, node_id, layer_id, version, crc32)
```
```python
def send_layer_unsubscribe(self, prio, node_id, layer_id, version, crc32) 
```

### Set Value

```python
def cb_receive_layer_set_value(self, node_id, layer_id, item_id, value) 
```
```python
def send_layer_set_value(self, prio, node_id, layer_id, item_id, value) 
```

### Unset Value (Delete Value)

```python
def cb_receive_layer_unset_value(self, node_id, layer_id, item_id) 
```
```python
def send_layer_unset_value(self, prio, node_id, layer_id, item_id)
```
