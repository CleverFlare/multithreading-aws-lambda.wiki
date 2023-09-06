# The Clients Handler
This page explains the code you'll find in `client_handler.py`, this file is responsible for processing the event object and sending it to the AWS Lambda function, let's see how.
##
```python
def handle_thread(json_data):
    res = requests.post("https://ewbpmfu54b.execute-api.eu-north-1.amazonaws.com/test/multithreadEventsHandler", data=json_data)
    print(res.json())
```
the `handle_thread` function is the function that will send the event JSON object to the AWS Lambda function and print the output, it utilizes the `requests` package which we need to install, but we'll discuss this further in the [How to Run The System](./How-to-Run-The-System) page.
##
```python
def handle_client(conn, addr):
    print(f"[NEW CONNECTION] {addr} connected.")
    q = queue.Queue()
    executor = concurrent.futures.ThreadPoolExecutor(max_workers=3)

    connected = True
    while connected:
        msg = sockets.recv(conn)
        if msg == DISCONNECT_MESSAGE:
            connected = False
        try:
            recv_json = json.loads(msg)
            q.put(recv_json)
        except json.decoder.JSONDecodeError:
            sockets.send(conn,"You haven't sent a valid JSON object")

        while not q.empty():
            queued_msg = q.get()
            executor.submit(handle_thread, queued_msg)
            
    conn.close()
```
the `handle_client` function is the one we've passed to the thread earlier in [the socket server](./The-Socket-Server) page, and it does the following:
1. prints a message indicating a new connection with the address.
1. creates a Queue data structure which is a thread-safe data structure.
1. creates a thread pool with a maximum of 3 concurrently working threads.
1. defines a boolean variable `connected` indicating when the connection needs to be closed.
1. starts a while loop that runs until the `connected` variable equals to false.
1. in the while loop it defines the `msg` variable which utilizes the `recv` method located in the `sockets.py` to receive messages from the client.
1. if the message equals to `DISCONNECT_MESSAGE` constant located in `globals.py`, the `connection` variable equals to false, and thus breaks the loop.
1. if it's not a disconnect message, the function defines the `recv_json` variable, which will store the JSON object received from the client after it's been converted to python's built-in data structures such as lists and dictionaries.
1. and the it puts the JSON object in the Queue.
1. notice that we're using the try...except block here to check if the client sends a message that is not a valid JSON object, if so, we send back a message tell it that the message is not a valid JSON.
1. now we loop through the queue until it gets empty, in each iteration we pop the first event object in the queue and store it in the `queued_msg` variable.
1. and then we submit this object to a thread to process it using the `handle_thread` function.
1. once we pop out all the event objects, the loop breaks.
1. after the connection ends, we invoke the `close` method on the `conn` object to close the connection.

and that's it, this is how the clients handler works.