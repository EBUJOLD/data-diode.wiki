ARP

You need to set a static ARP:

`arp -s [IP ADDR] [MAC ADDR]`

To view an ARP rule for an IP address:

`arp -a [IP ADDR]`

It should read:

`? (192.168.1.100) at AB:01:CD:23:EF:45 [ether] PERM on eth0`