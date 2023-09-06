# The Mock Server
the `client.py` file is a testing server that streams a dummy event data with an interval of 1 second for each, this dummy event is not auto-generated, but rather hard-coded for testing purposes;\
in this page I'll walk you through the file and what it does.
##
```python
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```
the `client` variable here is the same as the `server` variable in [the socket server](./The-Socket-Server) page, for more details about this line, check out [the socket server](./The-Socket-Server) page.
##
```python
client.connect(ADDR)
```
now we need to connect our client with the system's socket server, the `connect` method connects them using the `ADDR` constant located in `globals.py`, for more information about why to use the `ADDR` constant, refer back to [the socket server](./The-Socket-Server) page.
##
```python
event = {
    "name": "Muhammad"
}
```
that's the hard-coded event object that will be sent through the socket connection.
##
```python
while True:
    sockets.send(client, json.dumps(event))
    time.sleep(1)
```
this is an infinite loop that is responsible for sending the event object to the system's socket server every second after converting it to a JSON object, it utilizes the `send` function in the `sockets.py` file.