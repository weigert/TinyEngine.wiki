# TinyEngine - Networking

The networking is based on a server-client model using UDP sockets. Arbitrary data can be encoded and decoded into a raw data buffer (see `include/network/buffer`) and sent between programs over a network, using sockets.

## How it Works

The networking interface opens a socket and starts a listener in a separate thread that waits for incoming data. A "message" is a data buffer associated with a "key" (and data on who sent the data packet), which indicates the purpose of the data packet. Received messages are placed into a queue for handling. When handled, a user-defined function is called based on the key.

TinyEngine will not maintain a connection for you (UDP sockets). It only lets you send raw data packets. Any continuity handling needs to be implemented yourself (although I might do an example in the future) Use with caution.

It is very valuable to read the very brief classes to see what they do so you understand what is and isn't possible.

### Usage

Start a host-listener:

	Tiny::net.host(port);

Start a client-listener:

	Tiny::net.client(address, port);
	
The net interface is now listening for messages and placing them in the queue for handling.

Create a data buffer:

        //...
        Buffer* buf = new Buffer();

Send a message:

        Tiny::net.sock.send(buf, Tiny::net.server);     //To connected server
        Tiny::net.sock.send(buf, Tiny::net.clients[i]); //To connected client

Define a key-based event handler:

	Tiny::net.handler["KEY"] = [](Message m){
		//Do something
	};

### Encoding / Decoding Buffer Data
Buffer data is encoded using the buffer namespace:

        buffer::encode(buf, "ANYTHING", 1, 3.1415f, "string"); 

It is decoded again in the same manner:

        int a;
        float b;
        string c;
        buffer::decode(buf, a, b, c);

When sending a buffer as a message, it is only interpreted correctly if the first element in the buffer is a string containing a key. When a buffer is received as message, the key at the beginning of the buffer is sliced out, leaving only the remaining data.

Note that the buffer system currently only supports fixed-size data types (with the exception of strings).

An example networking implementation can be found in example 7 (console chat).
