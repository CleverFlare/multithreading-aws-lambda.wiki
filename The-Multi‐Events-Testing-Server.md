# The Mock Server
the `client.py` file is a testing server that streams a dummy event data sending it every 1 second, this dummy event is not auto-generated but rather hard-coded for testing purposes;\
in this page I'll walk you through the file and what it does.
##
```python
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```
the `client` variable is the socket server, the first argument is the `AF_INET` which is a constant that indicates the type Internet Protocol V4 Address Family, and the other argument is the `SOCK_STREAM` which tells the socket server that we want to use TCP/IP Protocol.
##
```python
client.connect(ADDR)
```
now we need to connect the socket server we've just instantiated with our system's socket server, the `connect` method connects to it using the `ADDR` constant which is a tuple of the private IP and the port number which make up the address to the system's socket server.
##
```python
event = {
    "name": "Muhammad"
}
```
that's the hard-coded event dictionary that will be sent through the socket connection.
##
```python
def send(msg):
    sockets.send(client, msg)
    recv_msg = sockets.recv(client)
    print(recv_msg)
```
the `send` function uses the other `send` function in the `sockets.py` file to send a message to the system's socket server and then waits to receive and print the returned message.
> **NOTE:** this function is not in use currently.
##
```python
while True:
    sockets.send(client, json.dumps(event))
    time.sleep(1)
```
this is an infinite loop that is responsible for sending the event JSON object to the system's socket server every second, it utilizes the `send` function in the `sockets.py` file.