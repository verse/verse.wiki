## System commands ##

### User authentication ###

```python
send_user_authenticate(self, username, methods)
```

```python
receive_user_authenticate(self, username, methods)
```

### Connect Accept ###

```python
def receive_connect_accept(self, user_id, avatar_id)
```

### Connect Terminate ###

```python
def send_connect_terminate(self, error)
```

```python
def receive_connect_terminate(self, error)
```