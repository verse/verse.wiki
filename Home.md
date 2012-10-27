# Verse 2.0

Verse 2.0 is network protocol for real-time sharing of 3D data. It is successor of old Verse protocol developed at KTH. Keep in mind that Verse 2.0 is still in alpha version.

## Features

Verse protocol has been designed keeping in mind that this protocol will be used only for real-time sharing of 3D data in applications of virtual reality. There is list of essential features:

* Client-server architecture
* Effective semi-reliable data transport
  * Low latency
  * UDP connection uses own Flow Control and Congestion Control (TODO)
  * It uses TLS to secure TCP connection and optionally DTLS to secure UDP connection
* Strong user authentication
* Access permissions for shared data
* Locking of shared data
* Support for versing (TODO)
* Generic data mode that could be used for 2D/3D graphics
* C/C++ API
* Python API