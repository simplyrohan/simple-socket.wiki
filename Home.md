# Basic Usage


## Server Side
```python
import simple_socket


# Initilize Socket. This will do many things at once:
#  - Initilize low-level socket
#  - Automaticly connect as server or client (unless type is specified already)
#  - Defines threads and other socket dependencies
sock = simple_socket.Socket("localhost", 5000)

# Set handler for incoming connections. Is not neccesary if you only need to listen to sockets as connections will automatically be handled
@sock.set_on_connect
def on_connect(conn):
    print("Connected!")
    conn.send("Hello!")

# Set handler for incoming data, which is also not necessary if you only need to send data to sockets
@sock.set_on_recv
def on_recv(data):
    print(data)

# Program loop has different contents depending on whether or not the script is server-side or client-side.
# Server-side programs call the method to accept incoming connections and create a thread for them
while True:
    sock.accept()

# Close main socket and all other connections when program loop is interrupted
sock.close()

```



## Client Side
```python
import simple_socket


# Initilize Socket. This will do many things at once:
#  - Initilize low-level socket
#  - Automaticly connect as server or client (unless the type is specified already)
#  - Defines threads and other socket dependencies
sock = simple_socket.Socket("localhost", 5000)


# Set handler for incoming data, which is also not necessary if you only need to send data to the server
@sock.set_on_recv
def on_recv(data):
    print(data)
    sock.socket.send("Hi!")

# Client needs to call method run(). If defining a recv handler, this should be called after handler has been set
sock.run()


# Program loop has different contents depending on whether or not the script is server-side or client-side.
# Client-side programs don't need anything in the program loop as they don't handle incoming connections to the server
while True:
    pass

# Close main socket and all other connections when program loop is an interrupted
sock.close()

```

# Variables
```Socket.host```: host address from initialisation (Socket will not change address if this variable is modified.  
```Socket.port```: port number from initialisation (Socket will not change port if this variable is modified.  
```Socket.type```: type of socket (server|client) from initialisation (Socket will not change type if this variable is modified.  
```Socket.connections```: list of server connections (Connection will not be handled if you change this variable, and it may cause errors).  
```Socket.on_recv```: method to be called when connection sends data (This variable may be changed, however using 'set_on_recv' decorator is recommended).  
```Socket.on_connect```: method to be called when new connection is opened (This variable may be changed, however using 'set_on_connect' decorator is recommended).  



# Contributes
As this repository grows, feel free to document features and syntax in this wiki!