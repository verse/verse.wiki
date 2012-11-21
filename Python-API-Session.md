## Session commands ##

### User authentication ###

```python
def send_user_authenticate(self, username, methods)
```

```python
def _receive_user_authenticate(self, username, methods)
```

### Connect Accept ###

```python
def _receive_connect_accept(self, user_id, avatar_id)
```

### Connect Terminate ###

```python
def send_connect_terminate(self, error)
```

```python
def _receive_connect_terminate(self, error)
```

### Frames per Seconds ###

```python
def send_fps(self, fps)
```