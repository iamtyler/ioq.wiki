# Functions

* `associate (queue: &Queue, handle: Handle) -> bool`

# Queue Struct
The central structure of the crate. All events flow through this object.

## Fields
* `handle: Handle`

## Methods
* `new () -> Result<(), Queue>`
* `dequeue (&self) -> Event`
* `enqueue (&self, event: CustomEvent)`

## Traits
* `Drop`

# Handle Struct
Represents a handle to an OS-level resource.

## Fields
* `handle: sys::HANDLE`

## Methods
* `from_raw (handle: sys::HANDLE) -> Handle`
* `to_raw (&self) -> sys::HANDLE`
* `into_raw (self) -> sys::HANDLE`
* `close (self) -> bool`