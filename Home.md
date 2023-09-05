# Welcome to the documentation
This page will walk you through the module files that have been used in the project which act as single sources of truth for different files/components of the system;\
before proceeding with the documentation, notice that it's structured in a sequential fashion, so if you don't already know anything about the system, consider going through the pages in the order they are presented in the table of contents,
with that being said, regard this page as the home page.

## Globals
the `globals.py` file provides constants that are used throughout the system, and the following is an explanation for each constant and its role:
```python
HEADER = 64
```
the header constant, it's used to define the length of the socket messages in bytes.
##
```python
PORT = 5050
```
the port constant, it's used to define the port number for the socket server.
##
```python
SERVER = socket.gethostbyname(socket.gethostname())
```
the server constant, it's used to get the private IP address dynamically to be used by the socket server.
##
```python
ADDR = (SERVER, PORT)
```
the address constant, it's used to merge the IP address along with the port number in a tuple.
##
```python
FORMAT = "utf-8"
```
the message format constant, it's used to define the format for the transmitted messages through the socket connection.
##
```python
DISCONNECT_MESSAGE = "!DISCONNECT"
```
the disconnect message constant, it's used to define a fixed message to be used to disconnect from the socket server.
***
## Sockets
the `sockets.py` file provides functions for handling various socket actions, and the following explains each function and its role:

```python
def recv(client):
    msg_length = client.recv(HEADER).decode(FORMAT)
    msg = ""
    if msg_length:
            msg_length = int(msg_length)
            msg = client.recv(HEADER).decode(FORMAT)
    return msg
```
the `recv` function is used to listen for messages, and it requires two messages to be sent, one is the length of the message, and other is the main message that will contain the actual information,\
it accepts one input parameter named `client` which is the socket object, in order to use its methods.
##
```python
def send(client, msg):
    message = msg.encode(FORMAT)
    msg_length = len(message)
    send_length = str(msg_length).encode(FORMAT)
    send_length += b' ' * (HEADER - len(send_length))
    client.send(send_length)
    client.send(message)
```
the `send` function is used to send a message to the connected server through the socket connection,\
it accepts two input parameters, the `client` parameter is the socket object, and the `msg` parameter is the actual message that needs to be sent,\
it takes the same approach as the `recv` function in that it sends two messages, one is the length and the other is the main message.
##
```python
def sendJson(client, data):
    try:
        strJson = json.dumps(data)
        send(client, strJson)
    except json.decoder.JSONDecodeError:
        raise Exception("[STRINGIFY_ERROR] Your json data is not valid")
```
the `sendJson` function is used to send JSON objects through the socket connection to the connected server,\
it accepts two input parameters that are similar to the ones in the `send` function, in fact, it uses the send function internally, the only difference is that it takes the `data` parameter which would be a list or a dictionary and convert it to a JSON object.