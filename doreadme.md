## Index

* <a href=#build>Build Instructions</a>
* <a href=#arch>Architectural Details</a>
* <a href=#instr>Running Instructions</a>

<a name=build></a>
## Build Instructions

Two simple go executables are provided:

* packageIndexServer:

    The main executable
    
* packageIndexTestClient

    An executable that runs a simple set of end-to-end tests against
    packageIndexServer

With the current path included in your GOPATH
variable, you should just be able to type 'make' to install then in ./bin

A minimal set of unit tests can be run by typing 'make test'

A minimal set of end-to-end tests can be run by starting the server
(./bin/packageIndexServer), then running the test client against it
(./bin/packageIndexTestClient)

<a name=arch></a>
## Architectural Details

The server sets up to listen on port 8080, and allocates a single
channel on which to listen for messages received from clients. On
success, it spawns one thread that accepts client requests, and one
manager thread that listens on the allocated channel.

Whenever a client connects, the acceptor thread spawns a separate
thread to manage that client's network connection.  Any messages
received over the network are parsed by the client thread and if
valid, forwarded to the manager thread.

The manager thread asynchronously processes requests received from any
of these spawned client connections, and forwards responses back to
the relevant thread to be sent over the network.

<a name=instr></a>
## Running Instructions

* ./bin/packageIndexServer     starts up the server, which loops forever processing client commands
* ./bin/packageIndexTestClient connects to the server and runs a series of functional end-to-end tests


