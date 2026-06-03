# NetworkScanner
Discover the IP address and hostname of the devices connected in the network.
---

**NetworkScanner** is CLI program whose purpose is to discover devices connected in the network by a given range of IP addresses. The program returns on screen the IP of the device and also the hostname. It works on both Linux and Windows systems.


*Run **NetworkScanner** on supported systems:*


***Windows systems:*** use the Python interpreter:

`PS > python netscan.py <ip-range>`


***Linux systems:***

\* make the *netscan.py* file executable:

`$ chmod +x netscan.py`

and run it:

`$ ./netscan.py <ip-range>`


\* use the Python interpreter:

`$ python3 netscan.py <ip-range>`


** `<ip-range>` should be in format **192.168.1.0-255**
