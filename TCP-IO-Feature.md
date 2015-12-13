# QueueExt Trait
This trait is implemented for the Queue struct.

## Methods
* `fn tcp_listen (&self, addr: SocketAddr) -> Option<TcpListener>`
* `fn tcp_connect (&self, addr: SocketAddr) -> Option<TcpStream>`

# TcpListener Struct
Binds to a local port and listens for incoming connections.

## Fields
* `handle: queue::Handle`
* `addr: SocketAddr`

## Methods
* `fn new (addr: SocketAddr, queue: &queue::Queue) -> Option<TcpListener>`
* `pub fn close (self)`

# TcpStream Struct
Represents a socket connection.

## Fields
* `handle: queue::Handle`
* `addr_local: SocketAddr`
* `addr_remote: SocketAddr`

## Methods
* `fn new (addr: SocketAddr, queue: &queue::Queue) -> Option<TcpStream>`
* `pub fn write (&self, buffer: Box[u8]) -> bool`
* `pub fn close (self)`