# The System's Socket Server
`server.py`, this is the main file which will run our system's socket server, let's take a look at how we set it up.
##
```python
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```
the `server` variable sets up the socket server using `AF_INET` which is the "Internet Protocol V4 Family Address" [or IPv4 as an acronym] for the connection, along with the `SOCK_STREAM` which is the TCP/IP Protocol constant in the socket module.
##
```python
server.bind(ADDR)
```
here we are using the `ADDR` constant located in `globals.py` to assign the address which is a tuple of the IP and the port number to the socket server to listen for connections on.
##
```python
def start():
    server.listen()
    print(f"[LISTENING] Server is listening on {SERVER}")
    while True:
        conn, addr = server.accept()
        thread = threading.Thread(target=handle_client, args=(conn, addr))
        thread.start()
        print(f"[ACTIVE CONNECTIONS] {threading.active_count() - 1}")
```
the `start` function is responsible for running the server, it uses the `listen` method from the socket module to start listening for connections and then prints a message saying that the server is listening for new connections,\
then it starts an infinite loop to accept an indefinite amount of connections, the `accept` method here blocks the loop until a client attempts to connect,\
it returns the connection object and the address of the client that is trying to connect, we store them in the variables `conn` and `addr`, then we create a thread and pass it the `handle_client` method, which we'll address later in the [Connections Handler](./Connections-Handler) page, and takes a tuple of the connection object and the address of the client as input parameters, and then we start the thread using the `start` method,\
after that we print the number of the currently running threads to indicate the current amount of connections, we use `active_count` method for that which will give us all of the currently running threads including the main thread, which is why we are subtracting whatever the returned value with 1.
##
```python
print("[STARTING] server is starting...")
start()
```
we then print a message indicating that the server is starting, before we invoke the `start` function.