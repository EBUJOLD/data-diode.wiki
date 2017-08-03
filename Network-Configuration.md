## Static IP address

Set static IP addresses for each of your machines.

A computer that can only transmit or only receive cannot resolve domain names. It becomes necessary to use IP addresses instead of hostnames, or provide appropriate configuration such as entries in /etc/hosts

## Static ARP

Network routing maps IP addresses to MAC addresses, in a normal network switches send out an Address Resolution Protocol (ARP) to determine this endpoint mapping. If this isn't manually set, the machines will attempt to 'find' each other until they timeout.

Set a static ARP on both machines:

`arp -s [IP ADDR] [MAC ADDR]`

To view an ARP rule for an IP address:

`arp -a [IP ADDR]`

It should read something like:

`? (192.168.1.100) at AB:01:CD:23:EF:45 [ether] PERM on eth0`