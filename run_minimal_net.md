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

By default, the emulated node gets a link-local IPv6 address with prefix `fe80::/64`. Once the node is up it is possible to reach it through the newly created tap0 device.

```ping -I tap0 fe80::206:98ff:fe00:232                                                                                                                        
PING fe80::206:98ff:fe00:232(fe80::206:98ff:fe00:232) from fe80::1c4f:6ff:fe0b:8c67%tap0 tap0: 56 data bytes
64 bytes from fe80::206:98ff:fe00:232%tap0: icmp_seq=1 ttl=64 time=0.073 ms
64 bytes from fe80::206:98ff:fe00:232%tap0: icmp_seq=2 ttl=64 time=0.139 ms
64 bytes from fe80::206:98ff:fe00:232%tap0: icmp_seq=3 ttl=64 time=0.362 ms
64 bytes from fe80::206:98ff:fe00:232%tap0: icmp_seq=4 ttl=64 time=0.140 ms
64 bytes from fe80::206:98ff:fe00:232%tap0: icmp_seq=5 ttl=64 time=0.140 ms
^C
--- fe80::206:98ff:fe00:232 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4074ms
rtt min/avg/max/mdev = 0.073/0.170/0.362/0.100 ms
```

A second site-local address is assigned to the node, with prefix `fd00::/64` and the same privacy extension suffix. To be able to reach the network through tap0 device, it is sufficient to assign an IP address in the site range on the host side:
`sudo ip -6 addr add dev tap0 fd00::1/64`

At this point specifying the interface is no longer required, as all packets towards the site-local address with prefix `fd00:0000:0000:0000` are routed through `tap0`.

If the configuration is correct, it should be possible to reach the node using its site-local address:
```ping fd00::206:98ff:fe00:232                                                                                                                               
PING fd00::206:98ff:fe00:232(fd00::206:98ff:fe00:232) 56 data bytes
64 bytes from fd00::206:98ff:fe00:232: icmp_seq=1 ttl=64 time=0.092 ms
64 bytes from fd00::206:98ff:fe00:232: icmp_seq=2 ttl=64 time=0.170 ms
64 bytes from fd00::206:98ff:fe00:232: icmp_seq=3 ttl=64 time=0.129 ms
64 bytes from fd00::206:98ff:fe00:232: icmp_seq=4 ttl=64 time=0.098 ms
64 bytes from fd00::206:98ff:fe00:232: icmp_seq=5 ttl=64 time=0.167 ms
^C
--- fd00::206:98ff:fe00:232 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4085ms
rtt min/avg/max/mdev = 0.092/0.131/0.170/0.033 ms
````
To test the HTTPS server, point your browser to the node's site-local address:

`https://[fd00::206:98ff:fe00:232]/`
