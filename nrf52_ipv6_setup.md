# 6LoWPAN over BLE: Network setup

In order to communicate with a nRF52 mote running contiki, a Linux system must be configured to connect to the BLE infrastructure, and correctly configured to route traffic towards the node.

A simple approach consists in creating a link using the 6LoWPAN support available in linux 4.x.

The prerequisite for the host is to have an hci device compatible with BLE.

### Locate the node

To locate the device in the network, hcitool can be used. The command:

```
hcitool lescan
```
should show, among others, the contiki device exposing a PAN service over bluetooth. The device should be easily recognizable by its name:

```
$ hcitool lescan
00:11:22:33:44:55 Contiki nRF52dk
```

### Establishing PAN connectivity

Using the device's mac address, linux can attempt to connect to it, using `bluetooth_6lowpan` kernel module:

```
$ modprobe bluetooth_6lowpan

# disable/reset the 6lowpan module
$ echo "0" > /sys/kernel/debug/bluetooth/6lowpan_enable
$ sleep 1
$ echo "1" > /sys/kernel/debug/bluetooth/6lowpan_enable

$ echo "connect 00:11:22:33:44:55 1" > /sys/kernel/debug/bluetooth/6lowpan_control

```

If the `connect` command is successful, a new network interface `bt0` is created on the GNU/Linux host. A device similar to the following should be visible from `ifconfig`:

```
$ ifconfig bt0
bt0: flags=4177<UP,POINTOPOINT,RUNNING,MULTICAST>  mtu 1280
        inet6 fe80::21a:7dff:feda:7105  prefixlen 64  scopeid 0x20<link>
        unspec 00-1A-7D-FF-FE-DA-71-05-00-00-00-00-00-00-00-00  txqueuelen 1  (UNSPEC)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 8  bytes 437 (437.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

This is the endpoint linked to the remote node. To verify that the node is reachable, we can ping its link-local address:

```
$ ping6 -i bt0 fe80::11:22ff:fe33:4455
64 bytes from fe80::11:22ff:fe33:4455%bt0: icmp_seq=1 ttl=64 time=207 ms
64 bytes from fe80::11:22ff:fe33:4455%bt0: icmp_seq=2 ttl=64 time=185 ms
64 bytes from fe80::11:22ff:fe33:4455%bt0: icmp_seq=3 ttl=64 time=170 ms
^C
```

The round trip time at a reasonable distance should be within the 150-250ms range

## Routing

For the device to be able to reach the internet, or other hosts in the same network, the connected host should act as IPv6 gateway. The easiest way to reach the node from other machines in the LAN is to use a site-local address. Alternatively, the mechanism described can be used to assign public addresses to the nodes, whenever the infrastructure allows routing of public traffic to the nodes.

### Assigning a site-local address

Using [radvd](https://github.com/reubenhwk/radvd), it is possible to assign a site-local address, and use router advertisements so that the node will automatically assign itself an address in the /64 subnetwork specified.

The `radvd` configuration, to create a site-local network with prefix fd00:a::/64 on the interface `bt0` looks like the following:

```
interface bt0
{    
    AdvSendAdvert on;    
    prefix fd00:a::/64
    {        
        AdvOnLink off;        
        AdvAutonomous on;       
        AdvRouterAddr on;     
    };
};

```

### Enable IPv6 routing on the gateway machine

IPv6 routing capabilities may require manual activation before the gateway is allowed to forward any traffic. This is done via:
```
$ echo "1" > /proc/sys/net/ipv6/conf/all/forwarding
```

### Assign site-local address to the `bt0` interface

IPv6 addresses can be added to the host interface, so we add a well-known address in the selected site-local range using the following command:

```
$ ifconfig bt0 add fd00:a::1/64
```

Once the new address is added to the `bt0` interface, `radvd` must be restarted:

```
$ service radvd restart
```

From now on, the nRF52 device should be accessible through its site-local address, which does not require to specify the interface, as it's being correctly routed towards the `bt0` interface.

```
$ ping6 fd00:a::11:22ff:fe33:4455
```

## Reaching the node from another host using the 6LoWPAN gateway

Another machine connected to the same LAN as the gateway can communicate with the 6LoWPAN node, as long as the routes to reach the node are correctly configured. Assume that the gateway has public address 2001::f00:ba2, the other node can use the gateway to reach the site-local addresses configured in the previous step. This is enforced by adding the following manual route:

```
$ route -6 add fd00:a::/64 gw 2001::f00:ba2
```

More instructions available in the file [README-BLE-6LoWPAN.md](https://github.com/danielinux/contiki/tree/wolfssl/platform/nrf52dk/README-BLE-6LoWPAN.md)