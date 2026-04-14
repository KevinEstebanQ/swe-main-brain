[[DevSecOps]]

![[Pasted image 20260330165344.png]]


## Physical
1. Transmit bits of raw data, consistent coms channel to transfer data
## Data Link
1. transforms raw data into a line free of errors using data frames
2. transmitter sequentially transmit data, receiver send back an acknowledgement frame
## Network layer
1. handle data transmission and control of the subnet, packers are routed to a destination from a source, net admins manage network routes in static tables to route data
## Transport layer
Receives data from fifth layer (session) and ensures a correct end to end arrival of units, provides an error free point to point channel
## Session
stablish multiple sessions from machines, has dialog control and token management to eliminate simultaneous attempts of the same operation

## Presentation
Focus on syntax   and semantics of transmission data, serialization and deserialization process to rebuild the original data

## Application
used by devs to build and deploy apps