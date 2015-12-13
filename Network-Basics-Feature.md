# IpAddr Enum
Works around the `std::net::IpAddr` `enum` being deprecated.

## Variants
* `V4(std::net::IpAddrV4)`
* `V6(std::net::IpAddrV6)`

## Traits
* `Display`
* `FromStr`

## Derived Traits
* `Ord`
* `PartialOrd`
* `Hash`
* `Debug`
* `PartialEq`
* `Eq`
* `Clone`
* `Copy`

# SocketAddr Enum
Works around the `std::net::IpAddr` `enum` being deprecated.

## Variants
* `V4(std::net::SocketAddrV4)`
* `V6(std::net::SocketAddrV6)`

## Methods
* `pub fn new (ip: IpAddr, port: u16) -> SocketAddr`
* `pub fn ip (&self) -> IpAddr`
* `pub fn port (&self) -> u16`

# Traits
* `Display`
* `ToSocketAddrs`
* `FromStr`

# Derived Traits
* `Debug`
* `Hash`
* `Eq`
* `PartialEq`
* `Clone`
* `Copy`