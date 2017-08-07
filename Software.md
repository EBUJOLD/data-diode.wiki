# WireShark

This is optional, but we found that using [WireShark LINK]() helped us immensely with troubleshooting. 

Somethings that stood out when using WireShark: 
* We improperly configured our ARP initially and we could see those requests.
* We could see the difference between fully connected communication and unidirectional communication
* We could verify one-way communication between machines

# DYODE

I used the code and setup information provided on [https://github.com/wavestone-cdt/dyode](https://github.com/wavestone-cdt/dyode). 

**Most of the following information is taken directly from their github.**

### Install the following on both machines:

* udpcast, which is the tool used to transfer files through the diode
* Python 2

Then, the following modules:

* pymodbus
* pyinotify
* YAML
* asyncore

## Config File

### On Highside Only

Launch on highside
`python dyode_in.py`

### On Lowside Only

Launch on lowside
`python dyode_out.py`

# Code Changes Made

In `dyode.py` on lowside, make the following changes:
* On line 55: We changed the IP address to our highside address
* On line 55: We changed eth1 to our ethernet adapter ID (eth0)
* On line 107: We changed the IP address to our lowside IP address

To make compatible with Python 2.6 we also changed:
* On line 106: Change {:0.0F} to {0:0.0F}


In `dyode.py` on highside, make the following changes:

* On line X: Change {:123} to {0:123}
