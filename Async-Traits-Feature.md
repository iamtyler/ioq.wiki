# AsyncWrite Trait
This trait allows client code to depend on a generic asynchronous writer instead of a specific type, like TcpStream or File.

## Methods
* `fn write (&self, buffer: Box<[u8]>) -> Result<(), SOME_ERROR>`