# 01 – Introduction to Computer Networking

## 1. Introduction

Computer networking is one of the most important foundations of cybersecurity.

Before learning about network attacks, intrusion detection, firewalls, packet analysis, or Security Operations Centre (SOC) operations, it is necessary to understand how computers communicate with each other.

A computer network allows two or more devices to communicate and exchange information.

These devices may include:

- Desktop computers
- Laptops
- Smartphones
- Servers
- Printers
- Routers
- Switches
- Internet of Things (IoT) devices

For example, when a laptop accesses a website, it communicates with a web server through a network. Information travels between the laptop and the server using different networking technologies and protocols.

Understanding this communication process helps security professionals identify suspicious traffic, investigate network problems, and detect potential attacks.

### 1.1 What Is a Computer Network?

A computer network is a group of interconnected devices that communicate and share information or resources.

A network allows devices to:

- Exchange data.
- Share files and documents.
- Access websites and online services.
- Share printers and other resources.
- Communicate with servers.
- Access shared applications and databases.

**Example:**

Imagine a university computer laboratory containing 30 computers connected to a network.

Students can access shared files, use network printers, and connect to university servers.

Instead of operating independently, the computers communicate through the university network.

### 1.2 Why Do We Need Computer Networks?

Computer networks are important because they provide:

| Purpose | Explanation |
|---|---|
| Communication | Devices can exchange information. |
| Resource sharing | Multiple devices can use shared printers, storage, and other resources. |
| Data sharing | Users can transfer files between devices. |
| Internet access | Devices can access websites and online services. |
| Centralized management | Administrators can manage users, devices, and resources centrally. |
| Collaboration | Multiple users can work with shared applications and information. |

### 1.3 Real-World Example: Accessing a Website

Consider opening a website using a browser.

For example:

1. You enter a website address in your browser.
2. Your laptop needs to identify the IP address associated with that website.
3. It uses DNS to resolve the domain name.
4. Your laptop communicates with the destination server through the network.
5. The server processes the request.
6. The server sends a response.
7. Your browser displays the website.

This process involves several networking concepts, including:

- Client and server communication.
- IP addressing.
- DNS.
- Network routing.
- TCP or UDP.
- Application-layer protocols such as HTTP and HTTPS.

We will study these topics in more detail in later sections.

---

## 2. Types of Computer Networks

Networks can be classified according to their geographical coverage and purpose.

The most common network types are LAN, WAN, WLAN, and MAN.

### 2.1 LAN – Local Area Network

A Local Area Network (LAN) connects devices within a relatively small geographical area.

Examples include:

- A home network.
- A university computer laboratory.
- An office network.
- A school network.

Characteristics:

- Covers a limited geographical area.
- Usually managed by one organization or individual.
- Commonly uses Ethernet or Wi-Fi.
- Allows devices to communicate and share resources.

**Example:**

A university computer laboratory may contain 30 computers connected to a network switch.

All computers can communicate with each other and access shared university resources.

### 2.2 WAN – Wide Area Network

A Wide Area Network (WAN) connects networks over large geographical areas.

It may connect:

- Different office locations.
- Universities in different cities.
- Branches of an organization.
- Networks across different countries.

Characteristics:

- Covers large geographical areas.
- Connects multiple smaller networks.
- May use service-provider infrastructure.
- Often requires routers and other networking equipment.

**Example:**

A bank may have branches in Colombo, Kandy, and Galle.

Each branch may have its own LAN, while a WAN connects the branches to centralized banking services.

### 2.3 WLAN – Wireless Local Area Network

A Wireless Local Area Network (WLAN) connects devices using wireless communication.

Wi-Fi is a common technology used to implement WLANs.

Examples:

- Home Wi-Fi.
- University Wi-Fi.
- Office wireless networks.
- Public Wi-Fi hotspots.

Characteristics:

- Uses wireless radio communication.
- Allows devices to connect without physical network cables.
- Commonly uses wireless access points.
- Devices communicate through Wi-Fi networking standards.

**Example:**

When a laptop connects to university Wi-Fi, it becomes part of the university's WLAN.

### 2.4 MAN – Metropolitan Area Network

A Metropolitan Area Network (MAN) connects devices across a city or a large campus.

It is larger than a LAN but smaller than a WAN.

Examples:

- A city-wide government network.
- A university spanning multiple campuses in the same city.
- A cable TV network serving a metropolitan area.

Characteristics:

- Covers a city or large campus area.
- Often owned by a single organization or service provider.
- May combine wired and wireless links.
- Commonly uses high-speed fiber or leased lines between sites.

**Example:**

A bank with several branches across Colombo may use a MAN to connect those sites within the city, while a WAN links Colombo to branches in other cities.

### 2.5 Comparison of LAN, WAN, WLAN, and MAN

| Feature | LAN | WAN | WLAN | MAN |
|---|---|---|---|---|
| Full form | Local Area Network | Wide Area Network | Wireless Local Area Network | Metropolitan Area Network |
| Coverage | Small geographical area | Large geographical area | Small wireless coverage area | City or large campus |
| Connection | Commonly wired | Wired or wireless infrastructure | Wireless | Wired or wireless |
| Example | Office network | Bank connecting branches | University Wi-Fi | City-wide government network |
| Main purpose | Local communication | Connecting separate networks | Wireless local connectivity | Connecting sites within a city |

**Important:**

LAN and WLAN describe network scope and connectivity.

WLAN is essentially a wireless form of local networking. A LAN can contain both wired and wireless devices.

MAN sits between LAN and WAN in size: it links multiple LANs across a metropolitan area but does not span countries the way a WAN does.

---

## 3. Network Communication Architecture

Network communication architecture describes how devices communicate and how responsibilities are distributed between them.

Two important concepts are:

1. Client-server architecture.
2. Peer-to-peer architecture.

### 3.1 Client-Server Architecture

In client-server architecture, one device or application requests a service, while another device provides that service.

The requesting device is called the **client**.

The device providing the service is called the **server**.

A server may provide:

- Websites.
- Files.
- Databases.
- Authentication services.
- Email services.
- Applications.

**Example: Accessing a website**

Suppose you open a website using your laptop.

- Your laptop and browser act as the client.
- The web server hosts the website.
- The client sends a request.
- The server processes the request.
- The server returns the requested information.

Simplified communication:

```text
+------------------+          Request          +------------------+
|                  | ------------------------> |                  |
|  Client Laptop   |                           |    Web Server    |
|                  | <------------------------ |                  |
+------------------+          Response         +------------------+
```

**Advantages:**

- Centralized data management.
- Easier access control.
- Centralized authentication.
- Easier maintenance.
- Multiple clients can use the same service.

**Disadvantages:**

- Server failure may affect many clients.
- Servers require maintenance.
- Centralized servers can become performance bottlenecks.
- Servers are attractive targets for attackers.

### 3.2 Peer-to-Peer Architecture

In a Peer-to-Peer (P2P) network, devices can communicate and share resources directly without depending on one central server for every interaction.

Each participating device can act as both a client and a server.

Examples include:

- Direct file sharing between computers.
- Some distributed file-sharing systems.
- Certain decentralized communication applications.

**Advantages:**

- No single central server is always required.
- Devices can share resources directly.
- Can be relatively simple to establish.

**Disadvantages:**

- Security management can be difficult.
- Resource management is distributed.
- Data availability depends on participating devices.
- Access control may be less centralized.

### 3.3 Client-Server vs Peer-to-Peer

| Feature | Client-Server | Peer-to-Peer |
|---|---|---|
| Architecture | Centralized service provider | Distributed communication |
| Main devices | Clients and servers | Peers |
| Management | Usually centralized | Usually distributed |
| Security management | Centralized controls are possible | Can be more difficult to coordinate |
| Example | Website access | Direct file sharing |

---

## 4. Network Topologies

Network topology describes how devices are physically or logically connected within a network.

A physical topology describes the actual physical arrangement of devices and cables.

A logical topology describes how data moves through the network.

Common topologies include:

1. Bus topology.
2. Star topology.
3. Ring topology.
4. Mesh topology.

### 4.1 Bus Topology

In a bus topology, all devices connect to a shared communication cable called the backbone.

```text
[PC 1]       [PC 2]       [PC 3]       [PC 4]
   |            |            |            |
================================================
                 Shared Cable
```

**Advantages:**

- Simple design.
- Requires less cabling than some other topologies.
- Can be inexpensive for small networks.

**Disadvantages:**

- Failure of the main backbone can affect the entire network.
- Network performance may decrease as traffic increases.
- Troubleshooting can be difficult.

### 4.2 Star Topology

In a star topology, all devices connect to a central device, usually a network switch.

```text
              [PC 1]
                 |
                 |
[PC 2] ---- [Switch] ---- [PC 3]
                 |
                 |
              [PC 4]
```

**Advantages:**

- Easy to install and manage.
- Failure of one endpoint cable usually does not affect other devices.
- Easier to troubleshoot.
- Common in modern Ethernet LANs.

**Disadvantages:**

- Failure of the central switch can affect connected devices.
- Requires more cabling than a basic bus topology.

**Real-world example:**

A typical office Ethernet network uses switches to connect computers, printers, and servers.

### 4.3 Ring Topology

In a ring topology, devices connect to form a closed loop.

Each device has connections to neighbouring devices.

```text
       [PC 1] ------ [PC 2]
          |              |
          |              |
       [PC 4] ------ [PC 3]
```

**Advantages:**

- Data follows an organized communication path.
- Some ring technologies provide predictable access to the communication medium.

**Disadvantages:**

- A failure can disrupt communication in a basic ring.
- Changes and troubleshooting can be difficult.

### 4.4 Mesh Topology

In a mesh topology, devices have multiple connections to other devices.

A full mesh connects every device directly to every other device.

```text
       [A] -------- [B]
        |\          /|
        | \        / |
        |  \      /  |
        |   \    /   |
        |    \  /    |
       [C] -------- [D]
```

**Advantages:**

- Multiple communication paths.
- Better redundancy.
- Can improve network resilience.

**Disadvantages:**

- Requires more connections.
- Can be expensive.
- More complex to manage.

### 4.5 Topology Comparison

| Topology | Main Structure | Main Advantage | Main Disadvantage |
|---|---|---|---|
| Bus | Shared backbone | Simple design | Backbone failure affects network |
| Star | Central switch or hub | Easy management | Central device is a critical point |
| Ring | Closed loop | Organized communication path | A failure can disrupt a basic ring |
| Mesh | Multiple connections | Redundancy | Expensive and complex |

**Important:**

Modern networks may use combinations of different topologies rather than following only one topology.

---

## 5. Important Network Devices

Different networking devices perform different responsibilities.

Understanding these devices is important when investigating network communication and security incidents.

### 5.1 Network Interface Card (NIC)

A Network Interface Card (NIC) is a hardware or virtual networking component that allows a device to connect to a network.

A NIC provides the interface through which a device sends and receives network data.

Examples:

- Ethernet network adapter.
- Wireless network adapter.
- Virtual network interface.

Each network interface normally has a MAC address.

A computer can have multiple network interfaces.

For example:

- One Ethernet interface.
- One Wi-Fi interface.
- Several virtual interfaces.

On Linux, network interfaces can be investigated using:

```bash
ip link
```

This command displays information about network interfaces.

### 5.2 Switch

A network switch connects multiple devices within a LAN.

It normally forwards Ethernet frames using MAC addresses.

A switch learns which MAC addresses are reachable through its ports and uses this information to forward frames.

**Example:**

A university laboratory may use a switch to connect multiple computers.

When one computer communicates with another computer on the same LAN, the switch forwards the Ethernet frame towards the appropriate destination port.

**Important:**

A traditional Layer 2 switch primarily operates using MAC addresses.

More advanced Layer 3 switches can also perform IP routing.

### 5.3 Router

A router connects different IP networks and forwards packets between them.

Routers use IP addresses and routing tables to determine where packets should go.

**Example:**

A home router connects:

- The home LAN.
- The Internet service provider's network.

When a laptop communicates with a server outside its local network, the router normally acts as the next-hop gateway.

**Important:**

A router and a switch perform different primary functions:

- A switch connects devices within a local network.
- A router forwards packets between different IP networks.

A home networking device may combine router, switch, wireless access point, and firewall functionality.

### 5.4 Hub

A hub connects multiple devices in a network.

Unlike a switch, a traditional hub does not intelligently forward frames based on learned MAC addresses.

It repeats incoming signals to its other ports.

**Disadvantages:**

- Sends traffic to all connected ports.
- Can create unnecessary network traffic.
- Shared bandwidth.
- Less efficient than modern switches.

Hubs are largely obsolete in modern Ethernet networks.

### 5.5 Wireless Access Point (AP)

A wireless access point allows wireless devices to connect to a network.

It provides Wi-Fi connectivity and connects wireless clients to the underlying network infrastructure.

**Example:**

When a laptop connects to office Wi-Fi, it communicates wirelessly with an access point.

The access point provides connectivity to the wider network.

### 5.6 Firewall

A firewall monitors and controls network traffic according to security rules.

It can allow or block traffic based on conditions such as:

- Source IP address.
- Destination IP address.
- Protocol.
- Source or destination port.
- Connection state.
- Other security policies.

Firewalls help protect networks from unauthorized communication.

### 5.7 Network Device Summary

| Device | Main Responsibility |
|---|---|
| NIC | Connects a device to a network |
| Switch | Connects devices within a LAN |
| Router | Connects different IP networks |
| Hub | Repeats incoming signals to connected ports |
| Wireless AP | Provides wireless network connectivity |
| Firewall | Controls network traffic according to security rules |

---

## 6. MAC Addresses

A Media Access Control (MAC) address is a link-layer identifier associated with a network interface.

It is commonly used for communication within a local network.

A typical Ethernet MAC address contains 48 bits and is represented using six hexadecimal pairs.

Example:

```text
00:1A:2B:3C:4D:5E
```

Each pair represents 8 bits.

Therefore:

```text
6 pairs × 8 bits = 48 bits
```

### 6.1 Purpose of a MAC Address

MAC addresses help identify network interfaces during local link-layer communication.

For example, when one device sends an Ethernet frame to another device on the same LAN, the frame contains:

- Source MAC address.
- Destination MAC address.

A switch uses MAC address information to forward Ethernet frames.

### 6.2 MAC Address Structure

A traditional MAC address contains two main parts:

1. Organizationally Unique Identifier (OUI).
2. Network Interface Controller-specific portion.

The OUI identifies an address block assigned to an organization.

The remaining portion identifies an interface within that assigned block.

**Important:**

A MAC address is not guaranteed to be a permanent or globally unique hardware identity in every situation.

Modern operating systems and wireless devices may use randomized or locally administered MAC addresses.

Virtual interfaces also have MAC addresses.

### 6.3 Finding MAC Addresses in Linux

Use:

```bash
ip link
```

Or:

```bash
ip link show
```

Example:

```text
3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    link/ether xx:xx:xx:xx:xx:xx
```

The value after `link/ether` is the Ethernet-style MAC address associated with the interface.

### 6.4 MAC Address in Cybersecurity

MAC addresses can help security professionals:

- Identify devices on a local network.
- Investigate suspicious devices.
- Examine ARP-related activity.
- Understand local network communication.
- Investigate unauthorized network connections.

However, MAC addresses can be changed or spoofed.

Therefore, a MAC address alone should not be treated as reliable proof of a device's identity.

---

## 7. IP Addresses

An Internet Protocol (IP) address is a logical address assigned to a network interface.

IP addresses allow devices to identify communication endpoints and exchange packets across IP networks.

Unlike MAC addresses, IP addresses are used for communication across different networks through routers.

### 7.1 Why Are IP Addresses Important?

Imagine sending a letter to someone.

The letter needs a destination address so that it can reach the correct location.

Similarly, an IP packet contains:

- Source IP address.
- Destination IP address.

These addresses help network devices forward packets towards their destinations.

**Example:**

```text
Source IP:      192.168.1.10
Destination IP: 8.8.8.8
```

The source address identifies the sending endpoint, while the destination address identifies the intended receiving endpoint.

### 7.2 IPv4

IPv4 is the fourth version of the Internet Protocol.

An IPv4 address contains 32 bits.

It is commonly represented using four decimal numbers separated by dots.

Example:

```text
192.168.1.10
```

Each number represents 8 bits and ranges from 0 to 255.

Therefore:

```text
4 × 8 bits = 32 bits
```

### 7.3 IPv6

IPv6 is a newer version of the Internet Protocol designed to provide a much larger address space.

An IPv6 address contains 128 bits.

It is commonly represented using hexadecimal groups separated by colons.

Example:

```text
2001:db8::1
```

IPv6 supports a significantly larger number of addresses than IPv4.

### 7.4 Private IPv4 Addresses

Private IPv4 addresses are reserved for use within private networks.

The three private IPv4 ranges are:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

These addresses are commonly used in:

- Home networks.
- Office networks.
- University networks.
- Virtual machines.
- Container networks.

Private IPv4 addresses are not directly routable across the public Internet.

Network Address Translation (NAT) is commonly used to allow devices with private addresses to access external networks through a public-facing address.

### 7.5 Public IPv4 Addresses

Public IPv4 addresses are globally routable on the Internet, subject to routing and network policies.

They are used to identify Internet-facing network endpoints.

Examples include public addresses assigned to:

- Web servers.
- Cloud infrastructure.
- Internet service providers.
- Public-facing network services.

### 7.6 Loopback Address

The IPv4 loopback address is:

```text
127.0.0.1
```

It refers to the local computer itself.

The loopback interface is normally named:

```text
lo
```

Applications can communicate locally without sending traffic through a physical network interface.

The IPv6 loopback address is:

```text
::1
```

### 7.7 IPv6 Link-Local Addresses

IPv6 link-local addresses commonly begin with:

```text
fe80::
```

They are used for communication within the local network link.

They are not normally routed beyond that link.

An interface can have both an IPv4 address and an IPv6 link-local address.

### 7.8 IP Address and MAC Address Comparison

| Feature | MAC Address | IP Address |
|---|---|---|
| Main purpose | Link-layer identification | Logical network addressing |
| OSI layer | Layer 2 | Layer 3 |
| Common use | Local Ethernet communication | Communication across IP networks |
| Format | Hexadecimal pairs | IPv4 decimal or IPv6 hexadecimal |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |
| Used by | Ethernet switches and network interfaces | Routers and IP networking |

**Remember:**

- MAC addresses are associated with link-layer communication.
- IP addresses provide logical addressing for network communication.
- A device can have multiple IP addresses and MAC addresses because it can have multiple interfaces.

---

## 8. Network Interfaces in Linux

A network interface is a software-visible interface through which a Linux system communicates with a network.

Linux represents physical and virtual network interfaces using names such as:

```text
lo
enp2s0
wlp3s0
docker0
virbr0
```

A single Linux system can have several network interfaces.

### 8.1 Common Linux Interface Names

| Interface Name | Typical Meaning |
|---|---|
| lo | Loopback interface |
| enp2s0 | Ethernet interface |
| eth0 | Ethernet interface, commonly used in VMs and containers |
| wlp3s0 | Wireless interface |
| docker0 | Docker default bridge |
| virbr0 | Common libvirt virtual bridge |
| br-* | Common Linux bridge interface |
| tap-* | TAP virtual network interface |

Interface names are naming conventions, not guaranteed proof of a device's purpose. Their actual role should be investigated.

### 8.2 Physical and Virtual Interfaces

A physical network interface is associated with a physical network adapter.

Examples:

- Ethernet adapter.
- Wireless adapter.

A virtual network interface is created or managed by software.

Examples:

- Virtual machine networking.
- Docker networking.
- Linux bridges.
- TAP interfaces.

Virtual interfaces are important because they allow software systems to communicate through virtual networks without requiring a separate physical network adapter for every connection.

### 8.3 Important Interface Flags and States

When inspecting Linux interfaces, you may see values such as:

| Field | Meaning |
|---|---|
| UP | Interface is administratively enabled |
| DOWN | Interface is operationally down |
| LOWER_UP | Lower-layer connection is available |
| NO-CARRIER | No physical or lower-layer carrier is detected |
| BROADCAST | Interface supports broadcast |
| MULTICAST | Interface supports multicast |
| LOOPBACK | Interface is a loopback interface |
| MTU | Maximum Transmission Unit |
| qdisc | Queueing discipline used for packet transmission |

**Important distinction:**

`UP` and `DOWN` can describe administrative or operational state depending on the output format and field.

An interface can be administratively enabled but have no active carrier.

For example, an Ethernet interface may be enabled while no cable is connected.

The `mode` field is also separate from the operational `state` field. Do not treat `mode DORMANT` as equivalent to `state DORMANT`.

### 8.4 MTU – Maximum Transmission Unit

MTU means Maximum Transmission Unit.

It represents the maximum size of a network-layer packet that an interface can carry in one piece at that link layer.

A common Ethernet MTU is:

```text
1500 bytes
```

If a packet is larger than the supported MTU, fragmentation or other handling may be required depending on the protocol and network configuration.

MTU settings can affect:

- Network performance.
- Packet transmission.
- Fragmentation.
- Troubleshooting.
- VPN and tunnel connectivity.

### 8.5 Linux Network Interface Investigation Commands

Display all network interfaces:

```bash
ip link
```

Display IP addresses:

```bash
ip addr
```

Display a short interface summary:

```bash
ip -br addr
```

Display detailed information about one interface:

```bash
ip link show wlp3s0
```

Display detailed information about a virtual interface:

```bash
ip -d link show
```

These commands are useful for understanding the network configuration of a Linux system.

---

## 9. Understanding the Actual Ubuntu Network Environment

During this practical investigation, we examined the network interfaces available on the Ubuntu laptop.

The investigation identified 13 network interfaces.

The system contained:

- A loopback interface.
- A physical Ethernet interface.
- A physical wireless interface.
- Multipass virtual networking interfaces.
- A TAP interface.
- A libvirt bridge.
- Docker network bridges.

This demonstrated that a Linux computer can contain many physical and virtual interfaces at the same time.

### 9.1 Important Interfaces Observed

| Interface | Identified Role | Observation |
|---|---|---|
| lo | Loopback | Local communication |
| enp2s0 | Ethernet | No active carrier during investigation |
| wlp3s0 | Wi-Fi | Main wireless interface |
| mpqemubrzone1 | Multipass bridge | Virtual machine networking |
| mpqemubrzone2 | Multipass bridge | Virtual network interface |
| mpqemubrzone3 | Multipass bridge | Virtual network interface |
| tap-cec48815939 | TAP interface | Connected to Multipass bridge |
| virbr0 | Libvirt bridge | Default virtual network |
| docker0 | Docker bridge | Default Docker bridge |
| br-* | Docker bridges | User-defined Docker networks |

### 9.2 Main Wi-Fi Interface

The main wireless interface was:

```text
wlp3s0
```

It was active and had an IPv4 address assigned.

The interface also had an IPv6 link-local address.

This interface provided the laptop's wireless network connectivity during the investigation.

### 9.3 Ethernet Interface

The Ethernet interface was:

```text
enp2s0
```

It was administratively enabled but showed no active carrier and an operational state of DOWN.

This is consistent with an Ethernet interface that does not currently have an active physical connection.

An interface being DOWN does not necessarily mean that it has been deleted or that it cannot be enabled later.

### 9.4 Loopback Interface

The loopback interface was:

```text
lo
```

It had:

```text
127.0.0.1/8
::1/128
```

These addresses are used for communication within the local system.

The loopback interface does not require an external network connection.

### 9.5 Virtual Machine Networking

The investigation identified Multipass-related interfaces:

```text
mpqemubrzone1
mpqemubrzone2
mpqemubrzone3
```

A TAP interface was also present:

```text
tap-cec48815939
```

Further investigation confirmed that the TAP interface was connected to the first Multipass bridge.

The running Ubuntu virtual machine used an interface named `eth0`.

Its communication path included:

```text
Ubuntu VM
   |
  eth0
   |
Multipass virtual networking
   |
TAP interface
   |
mpqemubrzone1
   |
Host networking
```

The virtual machine had an IP address in the `10.97.0.0/24` network.

The bridge used the gateway address `10.97.0.1`.

The virtual machine successfully communicated with that gateway during the practical test.

This confirmed that the virtual machine could reach its virtual network gateway at the time of testing.

### 9.6 Libvirt Networking

The interface:

```text
virbr0
```

was identified as a libvirt virtual bridge.

Further investigation confirmed that the default libvirt network used:

- A Linux bridge named `virbr0`.
- The `192.168.122.0/24` network.
- NAT forwarding.
- DHCP address assignment.

This is a common configuration for virtual machine networking.

### 9.7 Docker Networking

The system also contained Docker network bridges.

Examples included:

```text
docker0
br-4257fd254482
br-78dae32e8e86
br-7964ed1a03ab
br-9b54e7a6379d
```

The `docker0` interface represents the default Docker bridge.

The `br-*` interfaces were associated with user-defined Docker bridge networks.

These bridges allow containers connected to the same Docker network to communicate.

Docker can create separate virtual networks for different applications.

This provides a degree of network separation between application environments.

**Important:**

The presence of a virtual interface does not automatically indicate suspicious activity.

Virtual machines, containers, and other networking software can legitimately create these interfaces.

Their purpose should be verified using relevant system and application evidence.

---

## 10. How Network Communication Works

Understanding how data moves between devices is essential for network security.

Consider a laptop communicating with a web server outside its local network.

A simplified communication process is:

1. The application creates a request.
2. The operating system prepares the data for network transmission.
3. The destination IP address is identified.
4. The system determines whether the destination is on the local network.
5. If the destination is outside the local network, the packet is normally sent to the default gateway.
6. The router forwards the packet towards the destination.
7. The destination server receives and processes the request.
8. The server sends a response.

### 10.1 Source and Destination Addresses

Network packets contain addressing information.

For example:

```text
Source IP:      192.168.1.10
Destination IP: 93.184.216.34
```

The source IP identifies the sending endpoint.

The destination IP identifies the intended receiving endpoint.

Routers use destination IP information when forwarding packets.

### 10.2 Local and Remote Communication

If two devices are on the same IP network, they can normally communicate directly at the local link layer.

If the destination is on another IP network, the sending device normally forwards the packet to a router.

The router then forwards the packet towards the destination network.

### 10.3 Default Gateway

A default gateway is the next-hop device used when a system needs to send traffic to a destination for which it does not have a more specific route.

In many home and office networks, the default gateway is the local router.

A Linux routing table can be examined using:

```bash
ip route
```

A common default route looks like:

```text
default via 192.168.1.1 dev eth0
```

This indicates that traffic without a more specific matching route is sent through the gateway `192.168.1.1` using `eth0`.

---

## 11. Basic Networking Concepts

Several additional concepts are important for understanding how networks operate.

### 11.1 Bandwidth

Bandwidth refers to the maximum data-transfer capacity of a network connection.

It is commonly measured in:

- bits per second (bps).
- kilobits per second (Kbps).
- megabits per second (Mbps).
- gigabits per second (Gbps).

Higher bandwidth allows more data to be transferred per unit of time.

However, actual performance also depends on latency, congestion, packet loss, and other factors.

### 11.2 Latency

Latency is the time required for data to travel from one point to another.

It is commonly measured in milliseconds (ms).

High latency can cause:

- Slow application responses.
- Delays in online communication.
- Poor real-time application performance.

### 11.3 Packet Loss

Packet loss occurs when packets fail to reach their intended destination.

Possible causes include:

- Network congestion.
- Hardware problems.
- Wireless interference.
- Routing problems.
- Faulty network configurations.

Packet loss can affect network performance and application reliability.

### 11.4 Throughput

Throughput is the actual amount of data successfully transferred over a network during a period of time.

It may be lower than the theoretical bandwidth because of congestion, protocol overhead, and other limitations.

### 11.5 Protocol

A network protocol is a set of rules that defines how devices communicate.

Protocols specify how data is formatted, transmitted, received, and interpreted.

Examples include:

- IP.
- TCP.
- UDP.
- DNS.
- HTTP.
- HTTPS.
- ARP.

These protocols will be studied in more detail in the dedicated networking protocols section.

---

## 12. Networking and Cybersecurity

Networking knowledge is essential for cybersecurity because most modern attacks involve communication between systems.

Security professionals need to understand normal network behaviour before they can identify suspicious behaviour.

### 12.1 Why Networking Matters in Cybersecurity

Networking knowledge helps security professionals:

- Understand how devices communicate.
- Identify suspicious network connections.
- Investigate unauthorized access.
- Analyse network traffic.
- Understand firewall logs.
- Detect possible network scanning.
- Investigate command-and-control communication.
- Monitor communication between internal and external systems.

### 12.2 Networking in a SOC Environment

A Security Operations Centre (SOC) monitors systems and networks to identify and respond to security incidents.

SOC analysts frequently investigate network-related alerts.

For example, a security monitoring system may generate an alert containing:

```text
Alert: Suspicious Network Connection

Source IP:      192.168.1.20
Destination IP: 203.0.113.50
Protocol:       TCP
Destination Port: 4444
Severity:       High
```

An analyst should not immediately conclude that an attack has occurred.

Instead, the analyst investigates:

1. Which device owns the source IP?
2. Is the source device expected to communicate with the destination?
3. What service is running on the destination port?
4. Is the destination address known or suspicious?
5. Is the connection part of normal application behaviour?
6. Are there related alerts or events?
7. Is there evidence of malicious activity?

The analyst may use:

- Firewall logs.
- Network traffic captures.
- Endpoint logs.
- DNS logs.
- Intrusion detection alerts.
- Threat intelligence.
- Network monitoring tools.

### 12.3 Important Information in Network Security Logs

Common fields include:

| Field | Purpose |
|---|---|
| Timestamp | When the event occurred |
| Source IP | Originating IP address |
| Destination IP | Receiving IP address |
| Source Port | Port used by the source |
| Destination Port | Port used by the destination |
| Protocol | Communication protocol |
| Action | Whether traffic was allowed, blocked, or otherwise handled |
| Interface | Network interface involved |
| Direction | Direction of network traffic |
| Severity | Importance assigned to the event |

Understanding these fields is essential for analysing security alerts.

### 12.4 Why Network Interfaces Matter in Security Investigations

Unexpected network interfaces may indicate:

- New virtual machines.
- Container deployments.
- VPN connections.
- Network tunnels.
- Additional network adapters.
- Unusual system configurations.

However, an unfamiliar interface is not automatically malicious.

A security analyst should identify:

- Which application created it.
- Whether it is connected to a physical or virtual network.
- Whether it has an IP address.
- Whether it is actively transmitting traffic.
- Whether its configuration is expected.

For example, a `docker0` interface may be completely normal on a system running Docker.

An unexpected virtual interface on a production server, however, may require further investigation.

### 12.5 Security Importance of Network Segmentation

Network segmentation divides a network into smaller sections.

This can help:

- Limit unauthorized access.
- Separate critical systems.
- Reduce the impact of compromised devices.
- Control communication between departments.
- Improve monitoring and security enforcement.

For example, a company may separate:

- Employee devices.
- Guest Wi-Fi.
- Servers.
- Database systems.
- Security management systems.

If one section becomes compromised, segmentation can help restrict the attacker's movement into other areas.

---

## 13. Important Commands Learned

The following Linux commands are useful for basic network investigation.

| Command | Purpose |
|---|---|
| `ip link` | Display network interfaces and link information |
| `ip addr` | Display network interfaces and IP addresses |
| `ip -br addr` | Display a brief interface and address summary |
| `ip link show <interface>` | Display information about a specific interface |
| `ip -d link show` | Display detailed interface information |
| `ip route` | Display the IP routing table |
| `ping <destination>` | Test basic network reachability using ICMP |
| `hostname` | Display the system hostname |
| `nmcli device status` | Show NetworkManager devices and their connection state |
| `nmcli connection show` | List NetworkManager connection profiles |
| `ss -tuln` | Display listening TCP and UDP sockets |

Examples:

Display interfaces:

```bash
ip link
```

Display IP addresses:

```bash
ip addr
```

Display a simplified summary:

```bash
ip -br addr
```

Display routing information:

```bash
ip route
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Display listening network sockets:

```bash
ss -tuln
```

Display the system hostname:

```bash
hostname
```

Show network devices managed by NetworkManager:

```bash
nmcli device status
```

List NetworkManager connection profiles:

```bash
nmcli connection show
```

**Important:**

A successful ping indicates that ICMP communication succeeded at the time of the test.

A failed ping does not necessarily mean that a device is unreachable. ICMP traffic may be blocked by a firewall or network policy.

---

## 14. Key Takeaways

After completing this topic, the following concepts should be understood:

1. A computer network connects devices and allows them to communicate.
2. LAN, WAN, WLAN, and MAN describe different types of network connectivity and coverage.
3. Client-server architecture uses clients to request services from servers.
4. Peer-to-peer architecture allows devices to communicate and share resources directly.
5. Network topology describes the physical or logical arrangement of network devices.
6. Switches connect devices within a LAN.
7. Routers forward packets between IP networks.
8. Wireless access points provide Wi-Fi connectivity.
9. A NIC allows a device to connect to a network.
10. MAC addresses are used for link-layer communication.
11. IP addresses provide logical addressing for network communication.
12. IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.
13. Linux can contain both physical and virtual network interfaces.
14. Virtual machines and containers can create their own virtual network interfaces and bridges.
15. Network knowledge is essential for understanding security alerts and investigating suspicious communication.

---

## 15. Assessment – Key Differences

### Router and switch

A **switch** operates at Layer 2 (Data Link). It forwards Ethernet frames inside one LAN using MAC addresses and learns which device sits on which port.

A **router** operates at Layer 3 (Network). It forwards IP packets between different networks (subnets), chooses paths using routing tables, and is the default gateway that lets a LAN reach other networks such as the Internet.

In short: a switch connects devices *within* a network; a router connects *different* networks together.

### IP address and MAC address

A **MAC address** is a permanent 48-bit hardware identifier burned into a NIC. It is used for local delivery on the same link (same LAN segment) and is not routable across networks.

An **IP address** is a logical address assigned by configuration or DHCP. It identifies a host across networks and is used by routers to deliver packets end-to-end. The same device can have different IP addresses on different networks, but its MAC address stays the same.

In short: MAC = who you are on the local wire; IP = where you are on the network(s).

### LAN and WAN

A **LAN** (Local Area Network) covers a small area — a home, office, or campus — is usually privately managed, and uses fast local links (Ethernet/Wi-Fi).

A **WAN** (Wide Area Network) covers a large area — cities or countries — connects multiple LANs, and often uses service-provider infrastructure with routers between sites.

In short: LAN = local scale; WAN = wide scale linking many LANs.

### Client and server

A **client** requests a service or resource (browser, mail app, API consumer).

A **server** provides that service and waits for incoming requests (web server, file server, DNS server).

The relationship is asymmetric: the client initiates, the server responds. The same machine can act as both client and server depending on the application.

---

## 16. Self-Check Questions

Try to answer these questions without looking at the notes.

1. What is a computer network?
2. What is the difference between LAN, WAN, and WLAN?
3. What is the difference between a client and a server?
4. What is the difference between client-server and peer-to-peer architecture?
5. What is network topology?
6. Explain bus, star, ring, and mesh topologies.
7. What is the difference between a switch and a router?
8. What is the purpose of a network interface card?
9. What is a MAC address?
10. What is an IP address?
11. What is the difference between IPv4 and IPv6?
12. What is the purpose of a default gateway?
13. What is the difference between a physical and virtual network interface?
14. Why might a Linux system contain multiple network interfaces?
15. Why is networking knowledge important for a SOC analyst?

---

## 17. What Comes Next?

This topic introduced the basic concepts of computer networking.

The next topics will build on this foundation.

| Next Topic | What Will Be Learned |
|---|---|
| OSI and TCP/IP Models | How network communication is organized into layers |
| IP Addressing and Subnetting | How IP addresses and network ranges work |
| Network Protocols | How TCP, UDP, DNS, HTTP, HTTPS, and other protocols communicate |
| Network Communication | How packets travel between devices and networks |

These concepts will later support practical work involving:

- Wireshark traffic analysis.
- Network monitoring.
- Firewall investigation.
- Suricata intrusion detection.
- Network security monitoring.
- SOC alert investigation.

---

## Learning Approach

The learning process for this programme follows:

**Understand → Experiment → Observe → Analyse → Document → Explain**

The objective is not simply to memorize networking definitions or execute Linux commands.

The objective is to understand what happens inside a network, investigate real system behaviour, interpret the evidence, and explain the findings clearly.

This foundation will be used throughout the Network Security Internship Preparation Programme.