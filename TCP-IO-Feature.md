# QueueExt Trait
This trait is implemented for the Queue struct.

## Methods
* `tcp_listen (&self, addr: SocketAddr) -> Option<TcpListener>`
* `tcp_connect (&self, addr: SocketAddr) -> Option<TcpStream>`

# TcpListener Struct
Binds to a local port and listens for incoming connections.

## Fields
* `handle: queue::Handle`
* `addr: SocketAddr`

## Methods
* `new (addr: SocketAddr, queue: &queue::Queue) -> Option<TcpListener>`
* `close (self)`