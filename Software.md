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

### On Highside Only
Create a folder HERE called inbox.

Launch on highside
`python dyode_in.py`

### On Lowside Only
Create a folder HERE called outbox.

Launch on lowside
`python dyode_out.py`

# To Make Compatible with Python 2.6

DYODE runs on Python 2.7

change {:123} to {0:123}

BEFORE

AFTER