# TinyEngine - Networking

Note: Networking has been temporarily removed until it can be fit in nicely and modularly. It was a little too intrusive last time.

The networking is based on a server-client model using UDP sockets. Arbitrary data can be encoded and decoded into a raw data buffer and sent between programs over a network using sockets. A messaging system allows for triggering callbacks based on keys associated with the raw data buffers.

## How it Works

The networking interface opens a socket and starts a listener in a separate thread that waits for incoming data. A "message" is a data buffer associated with a "key" (and data on who sent the data packet), which indicates the purpose of the data packet. Received messages are placed into a queue for handling. When handled, a user-defined function is called based on the key.

TinyEngine will not maintain a connection for you (UDP sockets). It only lets you send raw data packets. Any continuity handling needs to be implemented yourself (although I might do an example in the future). Use with caution.

It is very valuable to read the very brief classes to see what they do so you understand what is and isn't possible.

### Usage

Start a host-listener:

	Tiny::net.host(port);

Start a client-listener:

	Tiny::net.connect(address, port);
	
The net interface is now listening for messages and placing them in the queue for handling.

Create a data buffer:

        //...
        Buffer* buf = new Buffer();

Send a message:

        Tiny::net.sock.send(buf, Tiny::net.server);     //To server
        Tiny::net.sock.send(buf, Tiny::net.clients[i]); //To client

When starting the net interface as a client, `Tiny::net.server` is defined as where you connected to. When starting as a host, it does not keep track of clients because it uses UDP sockets. To respond to a message, you can use the `from` property of the message (see below). Tiny::net.clients[i] needs to be populated manually.

Define a key-based event handler (key is "PING"):

	Tiny::net.handler["PING"] = [](Message m){
                Buffer* buf = new Buffer();
                buffer::encode(buf, "PONG");
                Tiny::net.sock.send(buf, m.from); //Respond to who sent the message
	};

Note that the event handler should be defined before starting the host / connection.

### Encoding / Decoding Buffer Data
Buffer data is encoded using the buffer namespace:

        buffer::encode(buf, "ANYTHING", 1, 3.1415f, "string"); 

It is decoded again in the same manner:

        int a;
        float b;
        string c;
        buffer::decode(buf, a, b, c);

When sending a buffer as a message, it is only interpreted correctly if the first element in the buffer is a string containing a key. When a buffer is received as message, the key at the beginning of the buffer is sliced out, leaving only the remaining data.

Buffers have a check to make sure you don't read / write past the limit. They contain RAW DATA, so make sure that your encode and decode calls match (including encoding floats with the `f` at the end!!!!!) or you will get garbled results.

Note that the buffer system currently only supports fixed-size data types (with the exception of strings). It is easy to define your own encoding / decoding template for an arbitrary data-type in `buffer.cpp` if you wish.

An example networking implementation can be found in example 7 (console chat).
