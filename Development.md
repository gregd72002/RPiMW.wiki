### Main program loop
The key activity of the loop is to act as a communication proxy between clients and MW.
* reads data from MW, translates it and pass it to connected clients
* reads data from connected client, translate, and pass it over to MW

Interfaces:
SOCKET (RW)
UART (RW)
FILE/FIFO/BUFFER (R)
UDP (possible extension)

Message types (from local client):
- broadcast (to local and mw)
- local (to local only)
- normal (to mw only)

Message types (from MW):
- to all clients

Client types:
- writer only (does not read anything - i.e. gps or cli).. but needs to read disconnect message
- normal (capable of reading and writing)


Example of clients:
* GPS process - reads data from attached GPS device and passes it over
* Wifi link quality - 
* cmd line
* udp?
A client can be a GPS process that can only 

Reads any data that is available on UART (from MW) and on UNIX Socket (from any connected clients).


A client can be of type R, W or RW - what means

Verbosity Framework

UART communication
The protocol is defined by MW: http://www.multiwii.com/wiki/index.php?title=Multiwii_Serial_Protocol

UNIX Socket



