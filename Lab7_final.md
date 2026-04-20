# Lab 7 – IP Addressing (IPv4 and IPv6)

## A. Answer the following questions about TCP/IP

### 1. What is NAT? How is it used?

NAT stands for Network Address Translation. It is a process used by routers and firewalls to translate one set of IP addresses into another. In most home and business networks, NAT allows multiple devices using private IP addresses, such as `192.168.x.x`, to share a single public IPv4 address.

### 2. What is a socket? What is a port? What is port 21 used for? What about port 53?

A socket is a communication endpoint that an application uses to send and/or receive data over a network. It is usually identified by an IP address, a port number, and a protocol.

A port is a number that helps identify a specific service or application running on a device.

Port 21 is used for the control connection in FTP.

Port 53 is used for DNS and it can use both UDP and TCP.

### 3. How does DNS work? What would happen if we didn’t have DNS?

DNS means Domain Name System, which translates human-readable domain names like IP addresses that computers can understand.

steps:

A client sends a request to its configured DNS resolver.

If the resolver already has the answer cached, it returns it right away.

If not, it contacts other DNS servers, such as root servers, top-level domain servers, and authoritative servers.

Once the correct IP address is found, it is returned to the client.

Without DNS, people would have to remember and type numerical IP addresses instead of readable domain names.

### 4. What is BootP used for?

It's used to help a device get the network information it needs when starting up. BOOTP was mainly used with diskless workstations and network booting.

### 5. What is DHCP? How does it make the network admin’s life easier?

DHCP stands for Dynamic Host Configuration Protocol. It automatically gives devices the IP configuration they need to communicate on a network.

It makes administration easier because it centralizes address management, reduces the need for manual setup, and helps prevent configuration mistakes.

### 6. What is a “lease” of a DHCP-derived address?

A lease is the amount of time a device is allowed to keep an IP address assigned by DHCP before it has to renew that address.

### 7. What is WINS? How does it differ from DNS?

WINS stands for Windows Internet Name Service It resolves NetBIOS names to IP addresses.

The difference between WINS and DNS is that:

WINS is an older Microsoft-based naming system used mainly for legacy Windows networking.

DNS is the modern, hierarchical naming system used for host and domain name resolution on TCP/IP networks.

### 8. What tools or commands can be used to troubleshoot TCP/IP?

Some common TCP/IP troubleshooting tools include:

`ping`
`tracert` or `traceroute`
`ipconfig` or `ifconfig`
`netstat`
`nslookup` or `dig`
`arp`
`route`
`pathping`

### 9. How does FTP differ from TFTP?

FTP means File Transfer Protocol. It uses TCP supports authentication, allows interactive file management, and normally uses ports 20 and 21

TFTP stands for Trivial File Transfer Protocol. It uses UDP does not include built-in authentication, is much simpler, and typically uses port 69 It is often used for transferring boot images or simple device configuration files.

### 10. How many nodes or hosts would the following IPv4 addresses support?

a. `207.30.155.0` = 254 hosts  
b. `123.56.0.0` = 16,777,214 hosts  
c. `56.0.0.0` = 16,777,214 hosts

### 11. Based on the following IPv4 addresses, list the default subnet mask, network address, and node/host address

a. `201.210.59.87`  

Class: C  
Default subnet mask: `255.255.255.0`  
Network address: `201.210.59.0`  
Host portion: `87`

b. `56.112.87.191`  

Class: A  
Default subnet mask: `255.0.0.0`  
Network address: `56.0.0.0`  
Host portion: `112.87.191`

c. `112.158.2.104`  

Class: A  
Default subnet mask: `255.0.0.0`  
Network address: `112.0.0.0`  
Host portion: `158.2.104`

d. `192.158.75.89`  

Class: C  
Default subnet mask: `255.255.255.0`  
Network address: `192.158.75.0`  
Host portion: `89`

e. `228.195.128.241`  

Class: D  
Use: multicast  
Default subnet mask: N/A  
Network/host split: not used in normal classful host addressing

### 12. What are the following IPv4 addresses used for?

`127.0.0.1` = Loopback / localhost  
`255.255.255.255` = Limited broadcast address  
`244.122.89.3` = Class E / experimental-reserved  
`127.255.255.255` = Part of the loopback block (`127.0.0.0/8`) and not used as a normal routable host address

### 13. Convert the following IPv4 addresses to binary

a. `89.112.45.3`  
`01011001.01110000.00101101.00000011`

b. `158.89.112.101`  
`10011110.01011001.01110000.01100101`

c. `189.56.147.125`  
`10111101.00111000.10010011.01111101`

d. `10.251.178.238`  
`00001010.11111011.10110010.11101110`

---

## B. Network Design Using IPv4 Addressing

### 1. Given `190.152.0.0` and a need for at least 7 network addresses

The address `190.152.0.0` is a Class B network, so its default subnet mask is `/16`, or `255.255.0.0`.

To create at least 7 subnets, we need to borrow 3 bits:

- `2^3 = 8` subnets
- New prefix: `/19`
- New subnet mask: `255.255.224.0`

This gives the following subnet network addresses:

`190.152.0.0/19`

`190.152.32.0/19`

`190.152.64.0/19`

`190.152.96.0/19`

`190.152.128.0/19`

`190.152.160.0/19`

`190.152.192.0/19`

`190.152.224.0/19`

Pensacola: `190.152.0.0/19`  
Usable host range: `190.152.0.1 – 190.152.31.254`  
Broadcast: `190.152.31.255`

Tallahassee: `190.152.32.0/19`  
Usable host range: `190.152.32.1 – 190.152.63.254`  
Broadcast: `190.152.63.255`

Jacksonville: `190.152.64.0/19`  
Usable host range: `190.152.64.1 – 190.152.95.254`  
Broadcast: `190.152.95.255`

Daytona Beach: `190.152.96.0/19`  
Usable host range: `190.152.96.1 – 190.152.127.254`  
Broadcast: `190.152.127.255`

Orlando: `190.152.128.0/19`  
Usable host range: `190.152.128.1 – 190.152.159.254`  
Broadcast: `190.152.159.255`

Tampa: `190.152.160.0/19`  
Usable host range: `190.152.160.1 – 190.152.191.254`  
Broadcast: `190.152.191.255`

Miami: `190.152.192.0/19`  
Usable host range: `190.152.192.1 – 190.152.223.254`  
Broadcast: `190.152.223.255`

unused spare subnet: `190.152.224.0/19`.

Each subnet supports 8190 usable hosts

---

## C. IPv6 Addressing Problems

### 1. Convert the following IPv6 addresses into their full length

a. `1522:8765:21::/48`  
`1522:8765:0021:0000:0000:0000:0000:0000/48`

b. `1789:1011:0::/64`  
`1789:1011:0000:0000:0000:0000:0000:0000/64`

c. `FE80::0202:B3FF:FE1E:8329/56`  
`FE80:0000:0000:0000:0202:B3FF:FE1E:8329/56`

d. `::/128`  
`0000:0000:0000:0000:0000:0000:0000:0000/128`

e. `2002:64C8:64C8::/64`  
`2002:64C8:64C8:0000:0000:0000:0000:0000/64`

f. `2001:cdba::3257:9652`  
`2001:cdba:0000:0000:0000:0000:3257:9652`

### 2. Convert the following IPv6 addresses into their compressed format

a. `FE80:0000:0000:0000:0202:B3FF:FE1E:8329`  
`FE80::202:B3FF:FE1E:8329`

b. `2001:0db8:85a3:0000:0000:8a2e:0370:7334`  
`2001:db8:85a3::8a2e:370:7334`

c. `2041:0000:130F:0000:0000:07C0:853A:140B`  
`2041:0:130F::7C0:853A:140B`

d. `2001:cdba:0000:0000:0000:0000:3257:9652`  
`2001:cdba::3257:9652`

e. `fe80:0:0:0:200:f8ff:fe21:67cf`  
`fe80::200:f8ff:fe21:67cf`

f. `2001:0000:3238:DFE1:0063:0000:0000:FEFB`  
`2001:0:3238:DFE1:63::FEFB`
