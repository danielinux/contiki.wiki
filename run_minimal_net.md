# Running the example applications

Examples are provided in this repository under the `examples/` directory.

To run the `ssl-server` example in an emulated environment within a process on your development machine, the `minimal-net` contiki target can be used. 

An application compiled for the `minimal-net` emulated target creates a virtual interface `tap0` when started, providing virtual network connectivity with the host system.

To compile an example using the `minimal-net` contiki target run:

`make TARGET=minimal-net`

This command will produce executables as output of the build, which can be launched from the command line:

`sudo ./ssl-server.minimal-net`

Root privileges are ofter required to create a tuntap device on the system.
The emulated node is now active and reachable through the tap0 interface.

## IP address configuration

