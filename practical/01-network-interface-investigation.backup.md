# Practical 01 – Linux Network Interface Investigation

## 1. Practical Overview

### Objective

The objective of this practical is to investigate the network interfaces configured on my Ubuntu laptop using Linux networking commands.

In cybersecurity, understanding a computer's network configuration is important because security analysts need to identify how a system connects to networks, which interfaces are active, what IP addresses are assigned, and whether unexpected network interfaces exist.

In this experiment, I used three Linux commands:

- `ip link`
- `ip addr`
- `ip -br addr`

I analysed the output to identify physical and virtual interfaces, interface states, MAC addresses, IP addresses, and other network configuration details.

### System Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu Linux |
| Device | Laptop |
| Command-line tool | Linux `ip` command |
| Network connection | Wi-Fi |
| Main network interface | `wlp3s0` |
| Number of identified interfaces | 13 |

---

## 2. Commands Used in This Investigation

### 2.1 `ip link`

**Command:**

```bash
ip link
```

**Purpose:**

This command displays the network interfaces available on the Linux system.

It mainly provides information about the link-layer configuration of each interface.

For example, it displays:

- Interface name
- Interface index
- Interface flags and status
- MTU
- Queueing discipline
- MAC address
- Whether a network carrier is detected

**Why is this useful?**

When investigating a computer, we first need to understand which network interfaces are available and their current link status.

For example, this command helps identify whether the laptop has Wi-Fi and Ethernet interfaces and whether those interfaces are operational.

### 2.2 `ip addr`

**Command:**

```bash
ip addr
```

**Purpose:**

This command displays network interfaces together with their assigned IP addresses.

Unlike `ip link`, which mainly focuses on link-layer information, `ip addr` also provides network-layer addressing information.

It displays:

- IPv4 addresses
- IPv6 addresses
- MAC addresses
- Network prefixes
- Broadcast addresses
- Address scopes
- Interface states
- Address lifetime information

**Why is this useful?**

An IP address is essential for communication using the Internet Protocol.

When investigating suspicious network activity, an analyst may need to identify the IP addresses assigned to the affected system.

### 2.3 `ip -br addr`

**Command:**

```bash
ip -br addr
```

**Purpose:**

The `-br` option means brief output.

It displays a simplified summary of network interfaces and their addresses.

Example from my system:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp2s0           DOWN
wlp3s0           UP             10.134.142.xxx/24
mpqemubrzone1    UP             10.97.0.1/24
mpqemubrzone2    DOWN           10.97.1.1/24
mpqemubrzone3    DOWN           10.97.2.1/24
tap-cec48815939  UP
virbr0           DOWN           192.168.122.1/24
docker0          DOWN           172.17.0.1/16
```

*Note: The Wi-Fi IP address is partially masked for public GitHub documentation.*

**Why is this useful?**

When a system contains many network interfaces, the full output of `ip addr` can be lengthy.

The brief output makes it easier to quickly identify:

- Available interfaces
- Active and inactive interfaces
- Assigned IP addresses

---

## 3. Understanding Important Fields in the Command Output

Before analysing the individual interfaces, it is important to understand some fields displayed by the commands.

### 3.1 Interface Name

Each network interface has a name that identifies it within the Linux operating system.

Examples from my laptop:

| Interface | General purpose |
|---|---|
| `lo` | Loopback |
| `wlp3s0` | Wi-Fi |
| `enp2s0` | Ethernet |
| `docker0` | Docker network bridge |
| `virbr0` | Virtual network bridge |
| `tap-*` | Virtual TAP interface |

### 3.2 Interface Flags

Example:

```text
<BROADCAST,MULTICAST,UP,LOWER_UP>
```

These flags describe the capabilities and state of an interface.

| Flag | Meaning |
|---|---|
| `BROADCAST` | Supports broadcast communication. |
| `MULTICAST` | Supports multicast communication. |
| `UP` | The interface is administratively enabled. |
| `LOWER_UP` | The underlying link is operational. |
| `LOOPBACK` | Identifies a loopback interface. |
| `NO-CARRIER` | No link carrier is detected. |

**Important difference: `UP` vs `LOWER_UP`**

These two flags do not mean exactly the same thing.

- `UP` means the interface has been enabled through software configuration.
- `LOWER_UP` means the underlying link is operational.

For example, my Ethernet interface has:

```text
<NO-CARRIER,BROADCAST,MULTICAST,UP>
```

Although it is administratively enabled, it does not have a detected network carrier.

Therefore, its operational state is `DOWN`.

### 3.3 MTU

Example:

```text
mtu 1500
```

MTU stands for Maximum Transmission Unit.

It represents the maximum size of a network-layer packet that can be transmitted through an interface without fragmentation at that layer.

My Wi-Fi and Ethernet interfaces show an MTU of 1500 bytes.

The loopback interface has an MTU of 65536 bytes.

### 3.4 MAC Address

Example:

```text
link/ether xx:xx:xx:xx:xx:xx
```

A MAC address is a link-layer address associated with a network interface.

It is used for communication within a local network at the data-link layer.

In my original output, each Ethernet-type interface has its own MAC address.

I have masked these addresses in this public documentation.

### 3.5 qdisc

Example:

```text
qdisc fq_codel
```

`qdisc` means Queueing Discipline.

It determines how outgoing network packets are queued and scheduled before transmission.

Examples from my output:

- `fq_codel`
- `noqueue`

These are different Linux packet-queueing configurations.

### 3.6 Network Interface State

Examples:

```text
state UP
state DOWN
state UNKNOWN
```

| State | Explanation |
|---|---|
| `UP` | The interface is operational. |
| `DOWN` | The interface is not operational. |
| `UNKNOWN` | The kernel cannot provide a conventional operational state for the interface. |

For example, the loopback interface displays `UNKNOWN`. This is normal for a loopback interface and does not mean that localhost communication is broken.

---

## 4. Analysis of My Actual Network Interfaces

After executing the commands, I identified 13 network interfaces on my Ubuntu laptop.

These include:

- One loopback interface
- One Ethernet interface
- One Wi-Fi interface
- Several virtual network interfaces

### 4.1 Interface 1 – Loopback (`lo`)

**Observed output:**

```text
1: lo: <LOOPBACK,UP,LOWER_UP>
    mtu 65536
    state UNKNOWN

    inet 127.0.0.1/8 scope host lo
    inet6 ::1/128 scope host
```

**Analysis:**

The `lo` interface is the loopback interface.

It allows a computer to communicate with itself without sending traffic through a physical network adapter.

Important observations:

| Field | Observed value | Explanation |
|---|---|---|
| Interface name | `lo` | Loopback interface |
| Interface type | `LOOPBACK` | Local communication |
| MTU | 65536 | Maximum transmission unit |
| IPv4 | `127.0.0.1/8` | Localhost IPv4 address |
| IPv6 | `::1/128` | Localhost IPv6 address |
| State | `UNKNOWN` | Normal loopback operational state |

**What does `127.0.0.1` mean?**

`127.0.0.1` is the IPv4 loopback address.

When an application communicates with this address, it communicates with a service running on the same computer.

For example, if a web application is running locally, we may access it through:

```text
http://127.0.0.1
```

This does not require communication with an external computer.

**Cybersecurity relevance:**

An analyst may investigate services listening on localhost to understand which applications are running locally.

For example, a service listening only on `127.0.0.1` is generally not directly accessible through the computer's external network interfaces.

---

### 4.2 Interface 2 – Ethernet (`enp2s0`)

**Observed output:**

```text
2: enp2s0: <NO-CARRIER,BROADCAST,MULTICAST,UP>
    mtu 1500
    qdisc fq_codel
    state DOWN
```

**Analysis:**

The `enp2s0` interface represents the laptop's Ethernet network interface.

Important observations:

| Field | Observed value | Explanation |
|---|---|---|
| Interface name | `enp2s0` | Ethernet interface |
| `BROADCAST` | Present | Supports broadcast |
| `MULTICAST` | Present | Supports multicast |
| `UP` | Present | Administratively enabled |
| `NO-CARRIER` | Present | No network carrier detected |
| MTU | 1500 | Maximum transmission unit |
| State | `DOWN` | Not operational |

**Why does it show `UP` and `DOWN` together?**

This is an important observation.

The `UP` flag indicates that the interface is administratively enabled.

However, `NO-CARRIER` indicates that the interface does not detect an active physical network link.

Therefore, the operational state is `DOWN`.

A likely explanation is that no Ethernet cable is connected to the laptop or no active Ethernet link is available.

**Cybersecurity relevance:**

An analyst can check whether an Ethernet interface is enabled and whether it has an active physical connection.

Unexpected changes in network interface status may be useful when investigating connectivity problems or suspicious system configuration changes.

---

### 4.3 Interface 3 – Wi-Fi (`wlp3s0`)

**Observed output:**

```text
3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    state DORMANT

    link/ether xx:xx:xx:xx:xx:xx

    inet 10.134.142.xxx/24
        brd 10.x.x.x
        scope global dynamic

    inet6 fe80::.../64 scope link
```

**Analysis:**

The `wlp3s0` interface is the wireless network interface used by my laptop.

This is the main interface through which my laptop connects to the network using Wi-Fi.

Important observations:

| Field | Observed value | Explanation |
|---|---|---|
| Interface name | `wlp3s0` | Wi-Fi interface |
| `UP` | Present | Administratively enabled |
| `LOWER_UP` | Present | Underlying link is operational |
| MTU | 1500 | Maximum transmission unit |
| IPv4 | `10.134.142.xxx/24` | Assigned private IPv4 address (masked) |
| Broadcast | `10.x.x.x` | Broadcast address |
| IPv6 | `fe80::.../64` | Link-local IPv6 address |
| Address type | `dynamic` | Dynamically assigned address |

**What is the IPv4 address?**

My Wi-Fi interface received an IPv4 address beginning with:

```text
10.134.142.
```

This belongs to the private IPv4 address range `10.0.0.0/8`.

Private IP addresses are used inside private networks and are not directly routable across the public internet.

**What does `/24` mean?**

The `/24` is the network prefix length.

It means that the first 24 bits of the IPv4 address identify the network portion.

The corresponding subnet mask is:

```text
255.255.255.0
```

**What is a broadcast address?**

My Wi-Fi interface shows:

```text
brd 10.x.x.x
```

A broadcast address is used to send packets to all applicable devices on the local IPv4 subnet.

**What does `dynamic` mean?**

The address is marked as dynamic.

This indicates that the address was assigned dynamically rather than being configured as a manually assigned static address.

A common way this happens is through DHCP.

**What is the IPv6 address beginning with `fe80`?**

The Wi-Fi interface also has an IPv6 address beginning with:

```text
fe80::
```

This is an IPv6 link-local address.

Link-local addresses are used for communication within the local network link and are not used for normal routing across the internet.

**Cybersecurity relevance:**

This interface is particularly important because it is the laptop's active network connection.

During a network investigation, an analyst may examine:

- The assigned IP address.
- The MAC address.
- The active network interface.
- The network prefix.
- The network traffic associated with the interface.

---

### 4.4 Interfaces 4–6 – Virtual Network Bridges (`mpqemubrzone*`)

My system contains three interfaces with names beginning with `mpqemubrzone`.

Their observed configurations are:

| Interface | IPv4 address | State |
|---|---|---|
| `mpqemubrzone1` | `10.97.0.1/24` | UP |
| `mpqemubrzone2` | `10.97.1.1/24` | DOWN |
| `mpqemubrzone3` | `10.97.2.1/24` | DOWN |

**Analysis:**

These are virtual network bridge interfaces.

Unlike a physical Ethernet or Wi-Fi adapter, a virtual bridge is created and managed by software.

A bridge can connect virtual network interfaces and allow virtual machines or other virtual networking components to communicate.

The interface `mpqemubrzone1` is operational and has the address:

```text
10.97.0.1/24
```

The other two interfaces have addresses configured but show `DOWN` because their operational link state is down.

The interface names suggest a QEMU-related virtual networking environment, but the exact software that created them should be confirmed separately.

**Cybersecurity relevance:**

Virtual bridges are important when investigating systems that use virtual machines.

They may provide communication paths between virtual machines and other network interfaces.

An analyst should understand which virtual networks exist and whether they are expected.

---

### 4.5 Interface 7 – TAP Interface (`tap-cec48815939`)

**Observed output:**

```text
7: tap-cec48815939:
    <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    qdisc fq_codel
    master mpqemubrzone1
    state UP
```

**Analysis:**

The `tap-cec48815939` interface is a virtual TAP network interface.

TAP interfaces operate at the Ethernet frame level and can be used by virtual machines to connect to virtual networks.

One important field in this output is:

```text
master mpqemubrzone1
```

This indicates that the TAP interface is attached to the bridge named `mpqemubrzone1`.

Therefore, this TAP interface is connected to that virtual bridge.

Important observations:

- The interface is administratively enabled.
- It has an operational link.
- Its state is `UP`.
- It is attached to `mpqemubrzone1`.
- It has an IPv6 link-local address but no IPv4 address in the observed output.

**Cybersecurity relevance:**

TAP interfaces can provide network connectivity to virtual machines.

When investigating virtualized environments, analysts should identify these interfaces and understand which bridges they are attached to.

---

### 4.6 Interface 8 – Libvirt Virtual Bridge (`virbr0`)

**Observed output:**

```text
8: virbr0:
    <NO-CARRIER,BROADCAST,MULTICAST,UP>
    mtu 1500
    state DOWN

    inet 192.168.122.1/24
```

**Analysis:**

The `virbr0` interface is a virtual network bridge commonly associated with libvirt-based virtualization.

It can be used to provide networking for virtual machines.

Important observations:

| Field | Observed value |
|---|---|
| Interface name | `virbr0` |
| IPv4 address | `192.168.122.1/24` |
| MTU | 1500 |
| Administrative state | UP |
| Carrier | NO-CARRIER |
| Operational state | DOWN |

The address `192.168.122.1/24` belongs to a private IPv4 address range.

Although the interface has an IP address configured, it is not currently operational according to the displayed state.

**Cybersecurity relevance:**

Virtual machine networks can create additional communication paths within a computer.

An analyst should understand whether virtual bridges are expected and which virtual machines or services use them.

---

### 4.7 Interface 9 – Docker Default Bridge (`docker0`)

**Observed output:**

```text
9: docker0:
    <NO-CARRIER,BROADCAST,MULTICAST,UP>
    mtu 1500
    state DOWN

    inet 172.17.0.1/16
```

**Analysis:**

The `docker0` interface is the default Docker bridge interface.

Docker uses virtual networking to allow containers to communicate with each other and, depending on configuration, with external networks.

Important observations:

| Field | Observed value |
|---|---|
| Interface name | `docker0` |
| IPv4 address | `172.17.0.1/16` |
| MTU | 1500 |
| Administrative state | UP |
| Carrier | NO-CARRIER |
| Operational state | DOWN |

The address `172.17.0.1/16` belongs to the private IPv4 range `172.16.0.0/12`.

The `/16` prefix represents a larger IPv4 subnet than a `/24` prefix.

The `DOWN` state and `NO-CARRIER` flag indicate that this bridge currently has no active carrier.

This can occur when no connected container is using the bridge.

**Cybersecurity relevance:**

Containers can run applications and services with their own network configurations.

Security analysts need to understand container networking because suspicious activity may originate from a container rather than directly from the host operating system.

---

### 4.8 Interfaces 10–13 – Additional Docker Bridges (`br-*`)

My laptop contains four additional bridge interfaces:

| Interface | IPv4 address | State |
|---|---|---|
| `br-4257fd254482` | `172.20.0.1/16` | DOWN |
| `br-78dae32e8e86` | `172.21.0.1/16` | DOWN |
| `br-7964ed1a03ab` | `172.19.0.1/16` | DOWN |
| `br-9b54e7a6379d` | `172.18.0.1/16` | DOWN |

**Analysis:**

These interfaces are Docker-style virtual bridge interfaces.

Docker can create additional bridge networks when users or applications create custom container networks.

Each bridge can have its own private IP subnet.

For example:

```text
172.20.0.1/16
172.21.0.1/16
172.19.0.1/16
172.18.0.1/16
```

These addresses show that the bridges are configured with different private IPv4 networks.

All four interfaces show:

```text
NO-CARRIER
state DOWN
```

This means that they do not currently have an operational link.

Their existence alone does not indicate malicious activity. They may simply be networks created by Docker.

**Cybersecurity relevance:**

An analyst investigating a Linux system should understand the difference between physical network interfaces and container networking interfaces.

Unexpected or unexplained virtual networks may deserve further investigation, but their presence alone is not evidence of compromise.

---

## 5. Overall Network Interface Summary

Based on the three command outputs, I identified 13 interfaces.

| No. | Interface | Category | IPv4 Address | Operational State |
|---:|---|---|---|---|
| 1 | `lo` | Loopback | `127.0.0.1/8` | UNKNOWN |
| 2 | `enp2s0` | Ethernet | Not assigned | DOWN |
| 3 | `wlp3s0` | Wi-Fi | `10.134.142.xxx/24` | UP |
| 4 | `mpqemubrzone1` | Virtual bridge | `10.97.0.1/24` | UP |
| 5 | `mpqemubrzone2` | Virtual bridge | `10.97.1.1/24` | DOWN |
| 6 | `mpqemubrzone3` | Virtual bridge | `10.97.2.1/24` | DOWN |
| 7 | `tap-cec48815939` | Virtual TAP | Not assigned | UP |
| 8 | `virbr0` | Libvirt bridge | `192.168.122.1/24` | DOWN |
| 9 | `docker0` | Docker bridge | `172.17.0.1/16` | DOWN |
| 10 | `br-4257fd254482` | Docker bridge | `172.20.0.1/16` | DOWN |
| 11 | `br-78dae32e8e86` | Docker bridge | `172.21.0.1/16` | DOWN |
| 12 | `br-7964ed1a03ab` | Docker bridge | `172.19.0.1/16` | DOWN |
| 13 | `br-9b54e7a6379d` | Docker bridge | `172.18.0.1/16` | DOWN |

*Note: The `UNKNOWN` state of the loopback interface is normal. The table reports the operational states shown by the brief output.*

### Key Findings

1. My laptop has 13 network interfaces.
2. `wlp3s0` is the active Wi-Fi interface and has an assigned IPv4 address.
3. `enp2s0` is administratively enabled but has no detected Ethernet carrier.
4. `lo` provides local communication within the computer.
5. The system contains several virtual network bridges.
6. `tap-cec48815939` is attached to `mpqemubrzone1`.
7. Docker and virtualization networking create additional network interfaces.
8. Several virtual interfaces have IP addresses configured even though their operational state is `DOWN`.

---

## 6. Important Networking Concepts Learned

### 6.1 Physical and Virtual Network Interfaces

A physical network interface connects a computer to a physical network.

Examples:

- Wi-Fi adapter
- Ethernet adapter

A virtual network interface is created by software.

Examples:

- Docker bridges
- Libvirt bridges
- TAP interfaces

A Linux computer can have many virtual interfaces even when it has only a small number of physical network adapters.

### 6.2 Private IPv4 Address Ranges

I observed several private IPv4 addresses in my system.

The three private IPv4 ranges are:

| Private range | CIDR |
|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

Examples from my system:

- `10.134.142.xxx` – Wi-Fi network
- `10.97.0.1` – Virtual bridge
- `192.168.122.1` – Libvirt bridge
- `172.17.0.1` – Docker bridge

These addresses are used within private networks.

### 6.3 Address Prefix Length

The `/24` and `/16` values represent the network prefix length.

For example:

| Address | Prefix | Subnet mask |
|---|---|---|
| `10.134.142.xxx/24` | 24 bits | `255.255.255.0` |
| `172.17.0.1/16` | 16 bits | `255.255.0.0` |

A `/16` network has a larger address range than a `/24` network.

### 6.4 IPv4 and IPv6

My Wi-Fi interface has both IPv4 and IPv6 addresses.

Example:

```text
IPv4: 10.134.142.xxx/24
IPv6: fe80::.../64
```

IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses.

The IPv6 address beginning with `fe80` is a link-local address.

### 6.5 Dynamic Address and Address Lifetime

My Wi-Fi interface displayed:

```text
scope global dynamic

valid_lft 3377sec
preferred_lft 3377sec
```

- `dynamic` indicates that the address was dynamically assigned.
- `valid_lft` indicates how long the address remains valid according to its current configuration.
- `preferred_lft` indicates how long the address remains preferred for normal use.

These lifetime values are temporary and can change as the network configuration is renewed.

---

## 7. Cybersecurity Relevance

Network interface investigation is an important first step when analysing a Linux system.

A SOC analyst or network security analyst may use this information to understand the system's network environment.

### Example Investigation Scenarios

**Scenario 1: Unexpected Network Interface**

An analyst notices an unfamiliar network interface.

They need to investigate:

- Why was the interface created?
- Which software created it?
- Is it connected to a virtual machine or container?
- Is it expected in the system configuration?

**Scenario 2: Unexpected IP Address**

An analyst identifies an unfamiliar IP address assigned to a network interface.

They may investigate:

- Which interface owns the address?
- Is the address private or public?
- Was it dynamically assigned?
- Which network is it associated with?

**Scenario 3: Network Connectivity Problem**

A user reports that their computer cannot access the network.

The analyst can check:

- Whether the Wi-Fi interface is UP.
- Whether an IP address has been assigned.
- Whether the Ethernet interface has a carrier.
- Whether the expected network interface is operational.

**Important:** These commands show the current network interface configuration. They do not independently prove that an interface or IP address is malicious. Further investigation is required to establish whether something is suspicious.

---

## 8. Practical Limitations and Further Investigation

This experiment provides an overview of the current network interface configuration.

However, these three commands do not explain everything about the network environment.

Further investigation would be required to identify:

- The default gateway.
- DNS server configuration.
- Active network connections.
- Which processes are using network connections.
- Which services are listening on network ports.
- The software responsible for creating individual virtual interfaces.

These can be investigated in later practical exercises.

---

## 9. Conclusion

In this practical, I investigated the network interfaces configured on my Ubuntu laptop using `ip link`, `ip addr`, and `ip -br addr`.

I identified 13 interfaces, including loopback, Ethernet, Wi-Fi, Docker bridges, virtualization bridges, and a TAP interface.

I also learned how to interpret interface flags, operational states, MAC addresses, IPv4 and IPv6 addresses, network prefixes, and private IP address ranges.

One important finding was that an interface can be administratively enabled but operationally DOWN, as observed with my Ethernet interface.

I also discovered that virtual networking technologies such as Docker and virtualization software can create additional network interfaces on a Linux system.

This practical helped me understand how to inspect and interpret a real Linux network configuration, which is an important skill for network security monitoring and SOC investigations.

---

## 10. Commands Reference

The following commands were used in this practical:

```bash
# Display network interfaces and link-layer information
ip link

# Display network interfaces and assigned IP addresses
ip addr

# Display a brief summary of interfaces and IP addresses
ip -br addr
```

## 11. Evidence

Screenshots of the command outputs can be added to the following directory:

```text
screenshots/01-network-interfaces/
```

Suggested screenshots:

- `01-ip-link-output.png`
- `02-ip-addr-output.png`
- `03-ip-brief-addr-output.png`

Before publishing screenshots, mask MAC addresses, assigned IP addresses, and other identifying network details.






---

# 12. Advanced Investigation – Understanding Virtual Network Interfaces

## 12.1 Introduction

In the previous investigation, I identified 13 network interfaces on my Ubuntu laptop.

Initially, I knew that my laptop had Wi-Fi and Ethernet interfaces. However, I also discovered several unfamiliar interfaces, such as:

- `mpqemubrzone1`
- `tap-cec48815939`
- `virbr0`
- `docker0`
- `br-*`

These are not all physical network interfaces. Most of them are created by software to support virtual machines and Docker containers.

To understand why these interfaces exist, I investigated the virtualization and container networking software installed on my laptop.

The main technologies investigated were:

1. Multipass
2. QEMU
3. Linux bridges
4. TAP interfaces
5. Docker networking
6. Libvirt

The following sections explain what each technology does and how it relates to my actual laptop.

---

## 12.2 What is Virtualization?

Virtualization is a technology that allows us to create virtual computers inside a physical computer.

For example, my physical laptop runs Ubuntu. Using virtualization software, I can also run another Ubuntu operating system inside my laptop.

The virtual computer is called a **Virtual Machine (VM)**.

A virtual machine behaves like a separate computer. It can have its own:

- Operating system
- CPU resources
- Memory
- Storage
- Network interface
- IP address

### Example from my laptop

My physical laptop runs Ubuntu, but I also have a virtual machine named:

`linuxguard-vm`

This VM runs Ubuntu 24.04 LTS.

Therefore, I have two operating environments:

- Physical computer: My Ubuntu laptop.
- Virtual computer: `linuxguard-vm`.

Although the VM runs inside my laptop, it has its own network configuration.

**Important:** A virtual machine is not a separate physical laptop. It is a computer created and managed using software.

---

## 12.3 Investigating Multipass

### What is Multipass?

Multipass is a tool that makes it easy to create and manage Ubuntu virtual machines.

Instead of manually installing an operating system on a separate computer, I can use Multipass to create an Ubuntu VM on my existing laptop.

For example, I created a virtual machine for my LinuxGuard project.

### Command 1 – List Virtual Machines

**Command:**

```bash
multipass list
```

**Purpose:**

This command displays the virtual machines managed by Multipass.

**My actual output:**

```text
Name          State      IPv4          Image       Zone
linuxguard-vm Running    10.97.0.187   24.04 LTS   zone1
```

### Understanding the output

| Field | Meaning | My result |
|---|---|---|
| Name | Virtual machine name | linuxguard-vm |
| State | Current VM status | Running |
| IPv4 | VM's IP address | 10.97.0.187 |
| Image | Operating system image | Ubuntu 24.04 LTS |
| Zone | Multipass networking zone | zone1 |

**Important observation:**

My virtual machine has its own IP address.

This IP address is different from the IP address assigned to my laptop's Wi-Fi interface.

This is because the virtual machine has its own virtual network interface.

### Command 2 – Get Detailed VM Information

**Command:**

```bash
multipass info linuxguard-vm
```

**Purpose:**

This command displays detailed information about a particular virtual machine.

**My actual observations:**

| Field | Observed value | Simple explanation |
|---|---|---|
| Name | linuxguard-vm | Name of the VM |
| State | Running | VM is currently running |
| Zone | zone1 | Multipass networking zone |
| Snapshots | 3 | Three saved VM snapshots |
| IPv4 | 10.97.0.187 | VM's IP address |
| Release | Ubuntu 24.04.5 LTS | Installed operating system |
| CPU(s) | 2 | Two virtual CPUs allocated |
| Disk usage | 3.1 GiB / 19.3 GiB | Current disk usage |
| Memory usage | 406.5 MiB / 3.8 GiB | Current memory usage |
| Mounts | -- | No host-directory mounts listed |

**What is a snapshot?**

A snapshot is a saved state of a virtual machine.

It can help us return to an earlier VM state when needed.

**What is a virtual CPU?**

A virtual CPU (vCPU) is a portion of the physical computer's processing capacity allocated to a virtual machine.

My LinuxGuard VM has two vCPUs.

**Conclusion:**

My laptop is running an Ubuntu virtual machine through Multipass.

---

## 12.4 Understanding QEMU

### What is QEMU?

QEMU is software that can run virtual machines.

In simple words:

- Multipass helps manage virtual machines.
- QEMU provides the virtualization environment that runs the virtual machine.

To understand which software was running on my laptop, I used:

```bash
ps aux | grep -Ei 'qemu|multipass|libvirt|virt' | grep -v grep
```

### What does this command do?

- `ps aux` displays running processes.
- `grep` searches for matching text.
- `-E` allows multiple search patterns.
- `-i` ignores uppercase and lowercase differences.
- `-v` excludes matching lines.

I searched for processes containing names related to QEMU, Multipass, libvirt and virtualization.

### My investigation results

I identified these important processes:

| Process | What it does |
|---|---|
| `multipassd` | Multipass background service |
| `qemu-system-x86_64` | Runs the virtual machine |
| `dnsmasq` | Provides network services such as DHCP |
| `libvirtd` | Manages libvirt virtualization resources |

The QEMU process also showed:

```text
qemu-system-x86_64
```

It contained the virtual machine disk location:

```text
.../instances/linuxguard-vm/ubuntu-24.04-server-cloudimg-amd64.img
```

This provides evidence that QEMU is running the `linuxguard-vm` virtual machine.

The same process also showed:

```text
-nic tap,ifname=tap-cec48815939
```

This is particularly important.

It shows that QEMU is using the TAP interface named `tap-cec48815939` for the virtual machine's network connection.

**Conclusion:**

My investigation confirmed that Multipass manages the VM and QEMU runs it.

---

## 12.5 Understanding Linux Bridges

### What is a Linux Bridge?

A Linux bridge is a software-based network connection point.

It connects multiple network interfaces and allows them to communicate within the same Layer 2 network.

Think of it like a small virtual network switch.

For example, a physical network switch connects multiple computers. Similarly, a Linux bridge can connect virtual network interfaces.

### Why do we need a bridge?

A virtual machine needs a network connection.

However, it does not have a physical Ethernet cable connected directly to the laptop's motherboard.

Instead, virtualization software can use virtual interfaces and a Linux bridge to provide network connectivity.

### My investigation

I used:

```bash
ip -d link show mpqemubrzone1
```

The output identified:

```text
mpqemubrzone1
```

as a Linux bridge.

Important observations included:

| Field | Meaning |
|---|---|
| `bridge` | Confirms that this is a bridge interface |
| `stp_state 0` | Spanning Tree Protocol is disabled |
| `vlan_filtering 0` | VLAN filtering is disabled |
| `mcast_snooping 1` | Multicast snooping is enabled |
| `ageing_time 30000` | Bridge forwarding database ageing time is 300 seconds |

**What is STP?**

STP stands for Spanning Tree Protocol.

It helps prevent network loops when multiple bridges and network paths are connected.

My bridge output showed `stp_state 0`, meaning STP is disabled on this bridge.

**What is VLAN filtering?**

VLAN filtering allows a bridge to handle traffic based on VLAN membership.

My output showed `vlan_filtering 0`, meaning VLAN filtering is disabled.

These are configuration details of the bridge. Their presence does not indicate a security problem.

### Cybersecurity relevance

A security analyst should understand virtual bridges because they can connect virtual machines and create additional communication paths inside a computer.

---

## 12.6 Understanding TAP Interfaces

### What is a TAP Interface?

A TAP interface is a virtual network interface that works with Ethernet frames.

It allows virtual machines to send and receive network traffic through the host computer.

In simple words, it acts like a virtual Ethernet connection for a virtual machine.

### My investigation

I used:

```bash
ip -d link show tap-cec48815939
```

My output contained:

```text
tun type tap
```

This confirms that the interface is a TAP device.

Another important field was:

```text
master mpqemubrzone1
```

This means that the TAP interface is connected to the Linux bridge named `mpqemubrzone1`.

The output also showed:

```text
bridge_slave state forwarding
```

This indicates that the bridge port is in the forwarding state.

**What does forwarding mean?**

A bridge port in the forwarding state can forward network frames through the bridge, subject to the bridge's other rules and configuration.

### Additional observations

My TAP interface also showed:

| Field | Meaning |
|---|---|
| `promiscuity 1` | Promiscuous mode is enabled |
| `allmulti 1` | All multicast traffic is accepted by the interface |
| `vnet_hdr on` | Virtual network header support is enabled |
| `persist on` | TAP device persistence is enabled |

Promiscuous mode means that the interface can receive frames beyond those normally addressed specifically to it, subject to the interface and network configuration.

This setting can be normal in virtual networking environments. It is not automatically evidence of malicious activity.

### Checking bridge connections

I also used:

```bash
bridge link show
```

My output showed:

```text
tap-cec48815939:
master mpqemubrzone1
state forwarding
```

This confirms the relationship between the TAP interface and the Multipass bridge.

**Conclusion:**

The TAP interface connects the QEMU virtual machine to the Multipass virtual network through the Linux bridge.

---

## 12.7 Understanding the Complete Multipass Network

After investigating Multipass, QEMU, the TAP interface and the Linux bridge, I identified how these components are connected.

### Simplified network architecture

```text
              PHYSICAL LAPTOP
               Ubuntu Host
                    |
                    |
                Multipass
              (VM Manager)
                    |
                    |
                  QEMU
             (Runs the VM)
                    |
                    |
              linuxguard-vm
               Ubuntu 24.04
                    |
                    |
                eth0
            10.97.0.187
                    |
                    |
             TAP Interface
          tap-cec48815939
                    |
                    |
              Linux Bridge
             mpqemubrzone1
              10.97.0.1
                    |
                    |
          Multipass Virtual Network
               10.97.0.0/24
```

This is a simplified logical diagram of the networking arrangement.

**How does it work?**

1. Multipass manages the virtual machine.
2. QEMU runs the virtual machine.
3. The VM has its own network interface named `eth0`.
4. The TAP interface provides the virtual Ethernet connection.
5. The TAP interface is connected to `mpqemubrzone1`.
6. The bridge connects the virtual machine to the Multipass virtual network.

The VM can therefore communicate through this virtual network without requiring its own physical Ethernet adapter.

---

## 12.8 Investigating the VM from Inside

Until this point, most of the investigation was performed from the physical laptop.

Next, I investigated the network configuration from inside the virtual machine.

This is useful because the host and the virtual machine have separate network configurations.

### Command 1 – Check VM Network Interfaces

```bash
multipass exec linuxguard-vm -- ip -br addr
```

**What does this command do?**

- `multipass exec` executes a command inside a virtual machine.
- `linuxguard-vm` identifies the VM.
- `--` separates the Multipass options from the command to execute.
- `ip -br addr` displays the VM's network interfaces and addresses.

**My actual output:**

```text
lo     UNKNOWN    127.0.0.1/8 ::1/128
eth0   UP         10.97.0.187/24
```

### Analysis

The VM contains two network interfaces:

| Interface | Purpose | Address |
|---|---|---|
| `lo` | Loopback | 127.0.0.1/8 |
| `eth0` | VM network connection | 10.97.0.187/24 |

The important observation is that the VM uses `eth0` for its network connection.

Its IPv4 address is `10.97.0.187`.

### Command 2 – Check the VM Routing Table

```bash
multipass exec linuxguard-vm -- ip route
```

**What is a routing table?**

A routing table is a list of rules that tells a computer where to send network traffic.

For example, when a computer wants to communicate with a device outside its local network, it needs to know where to send that traffic.

The routing table provides this information.

**My actual output:**

```text
default via 10.97.0.1 dev eth0 proto dhcp src 10.97.0.187 metric 100

10.97.0.0/24 dev eth0 proto kernel scope link src 10.97.0.187 metric 100

10.97.0.1 dev eth0 proto dhcp scope link src 10.97.0.187 metric 100
```

### Understanding the most important line

```text
default via 10.97.0.1 dev eth0
```

Let's understand it:

| Part | Meaning |
|---|---|
| `default` | Default route for destinations without a more specific route |
| `via 10.97.0.1` | Send traffic through this gateway |
| `dev eth0` | Use the eth0 interface |

This tells us that the VM uses `10.97.0.1` as its default gateway.

### What is a default gateway?

A default gateway is the device or interface that forwards traffic from a local network towards other networks.

In my investigation:

- VM IP address: `10.97.0.187`
- Gateway IP address: `10.97.0.1`

Both belong to the `10.97.0.0/24` network.

### Understanding the other routes

```text
10.97.0.0/24 dev eth0
```

This indicates that the VM has a directly connected route to the `10.97.0.0/24` network.

```text
10.97.0.1 dev eth0
```

This indicates that the gateway is reachable through the `eth0` interface.

**Conclusion:**

The VM uses its `eth0` interface to communicate with its local virtual network and uses `10.97.0.1` as its default gateway.

---

## 12.9 Testing Network Connectivity with Ping

After identifying the VM's gateway, I tested whether the VM could communicate with it.

### What is Ping?

`ping` is a network troubleshooting command.

It sends messages to another device and checks whether replies are received.

It uses a protocol called ICMP (Internet Control Message Protocol).

### Command used

```bash
multipass exec linuxguard-vm -- ping -c 4 10.97.0.1
```

### Understanding the command

| Part | Meaning |
|---|---|
| `multipass exec` | Execute a command inside the VM |
| `linuxguard-vm` | Target virtual machine |
| `ping` | Test network connectivity |
| `-c 4` | Send four requests |
| `10.97.0.1` | Destination gateway |

### My actual result

```text
4 packets transmitted, 4 received, 0% packet loss
```

### Understanding the result

| Result | Meaning |
|---|---|
| 4 packets transmitted | Four requests were sent |
| 4 received | Four replies were received |
| 0% packet loss | No packets were lost in this test |

The average round-trip time was approximately:

```text
0.416 ms
```

This means the average time for a request to reach the gateway and its reply to return was approximately 0.416 milliseconds.

### Conclusion

The virtual machine successfully communicated with its virtual gateway.

This confirms that the VM had working connectivity to the gateway during the test.

However, a successful gateway ping does not automatically prove that internet access or every other network service is working.

---

## 12.10 Understanding Docker Networking

### What is Docker?

Docker is a platform that allows applications to run inside containers.

A container is an isolated environment that contains an application and the components it needs to run.

For example, a cybersecurity project might use:

- Python API
- PostgreSQL database
- Streamlit dashboard

Each component can run inside its own container.

These containers need a way to communicate with each other.

Docker networking provides this communication.

### What is a Docker Bridge?

A Docker bridge is a virtual network that connects containers.

Think of it as a small virtual network switch.

It allows containers connected to the same bridge network to communicate with each other.

### Command 1 – List Docker Networks

```bash
docker network ls
```

**Purpose:**

This command displays the Docker networks available on the system.

My investigation identified:

| Docker network | Driver | Purpose |
|---|---|---|
| `bridge` | bridge | Default Docker network |
| `final-nids-presentation_default` | bridge | Network for final NIDS presentation |
| `linuxguard_default` | bridge | Network for LinuxGuard |
| `ml-nids-system_default` | bridge | Network for ML-NIDS system |
| `nids-lab_default` | bridge | Network for NIDS lab |
| `host` | host | Uses the host network |
| `none` | null | No normal container network connectivity |

### What is a network driver?

A network driver determines how Docker provides networking to containers.

For example, the `bridge` driver creates a virtual bridge network.

The `host` driver allows a container to use the host's network namespace rather than its own separate bridge network.

The `null` driver provides no normal external container networking.

### What is `docker0`?

`docker0` is the default Docker bridge interface on a Linux system.

It provides networking for containers connected to Docker's default bridge network.

My laptop had:

```text
docker0
172.17.0.1/16
```

### What are `br-*` interfaces?

Docker creates additional Linux bridge interfaces for user-defined bridge networks.

My laptop contains:

| Linux interface | Docker network | Gateway |
|---|---|---|
| `br-4257fd254482` | `final-nids-presentation_default` | 172.20.0.1 |
| `br-78dae32e8e86` | `linuxguard_default` | 172.21.0.1 |
| `br-7964ed1a03ab` | `nids-lab_default` | 172.19.0.1 |
| `br-9b54e7a6379d` | `ml-nids-system_default` | 172.18.0.1 |

The Linux bridge names contain the first 12 characters of the corresponding Docker network IDs.

This helped me identify which Docker network created each bridge.

### Command 2 – Inspect Docker Networks

```bash
docker network inspect final-nids-presentation_default linuxguard_default ml-nids-system_default nids-lab_default
```

**Purpose:**

This command displays detailed information about selected Docker networks.

It can show:

- Network ID
- Network driver
- Subnet
- Gateway
- Connected containers
- Network configuration

### What is a subnet?

A subnet is a smaller network within a larger IP address space.

For example:

```text
172.21.0.0/16
```

represents the network used by `linuxguard_default`.

The gateway is:

```text
172.21.0.1
```

### Important observations

My investigation confirmed:

- All four networks use the Docker `bridge` driver.
- Each network has its own private IPv4 subnet.
- Each network has its own gateway address.
- Their IDs match the suffixes of the corresponding Linux bridge names.

### Command 3 – Check Docker Containers

```bash
docker ps -a
```

**Purpose:**

This command lists all Docker containers, including running and stopped containers.

My output showed that the LinuxGuard containers were stopped.

Examples included:

- `linuxguard-api-1`
- `linuxguard-dashboard-1`
- `linuxguard-db-1`

The output also showed other stopped containers from previous projects.

### What is the difference between a container and a network?

A container runs an application.

A Docker network provides a way for containers to communicate.

These are two different things.

For example:

- PostgreSQL container → Runs the database.
- Docker bridge → Provides network connectivity to that container.

My Docker network inspection showed empty `Containers` sections for the four inspected networks at the time of investigation.

This means no containers were listed as currently attached to those networks.

**Important:** A Docker network can continue to exist even when its containers are stopped.

### Cybersecurity relevance

Docker containers can run applications and services with their own network configurations.

A security analyst should understand container networking because suspicious traffic may originate from a container rather than directly from the host operating system.

---

## 12.11 Understanding Libvirt Networking

### What is Libvirt?

Libvirt is a virtualization management system.

It provides tools for managing virtual machines and virtual networks.

My laptop contains an interface named:

```text
virbr0
```

This interface is commonly associated with the default libvirt virtual network.

To confirm its purpose, I investigated the libvirt network configuration.

### Command 1 – List Libvirt Networks

```bash
virsh net-list --all
```

**Purpose:**

This command lists the virtual networks managed by libvirt.

My output showed:

```text
Name      State    Autostart   Persistent
default   active   yes         yes
```

### Understanding the output

| Field | Meaning | My result |
|---|---|---|
| Name | Network name | default |
| State | Current status | active |
| Autostart | Starts automatically | yes |
| Persistent | Saved network configuration | yes |

### Command 2 – Inspect Libvirt Network Configuration

```bash
virsh net-dumpxml default
```

**Purpose:**

This command displays the configuration of the selected libvirt network.

My output contained:

```xml
<forward mode='nat'>
```

This means that the network uses NAT.

It also contained:

```xml
<bridge name='virbr0'/>
```

This confirms that the virtual network uses the bridge named `virbr0`.

The configuration also showed:

```xml
<ip address='192.168.122.1' netmask='255.255.255.0'>
```

This identifies the gateway address of the virtual network.

The DHCP configuration showed:

```xml
<range start='192.168.122.2'
       end='192.168.122.254'/>
```

This is the range of IP addresses that can be assigned to devices connected to the network.

### What is NAT?

NAT stands for Network Address Translation.

It allows devices using private IP addresses to communicate with external networks through address translation.

For example:

A virtual machine can use a private IP address and access external networks through the host's network connection.

### What is DHCP?

DHCP stands for Dynamic Host Configuration Protocol.

It automatically provides network configuration to devices.

For example, a virtual machine connected to the libvirt network can receive an IP address from the configured DHCP range.

### Command 3 – Check Libvirt Virtual Machines

```bash
virsh list --all
```

My output showed no virtual machines registered with the libvirt connection.

However, this does not mean that my Multipass VM is not running.

Multipass manages its own virtual machines, while `virsh` lists virtual machines managed by the libvirt connection being queried.

### Conclusion

My investigation confirmed that:

- `virbr0` belongs to the libvirt default network.
- The network is active.
- It uses NAT.
- Its gateway is `192.168.122.1`.
- DHCP addresses are provided from the configured range.

---

## 12.12 Understanding the Different Virtual Networking Technologies

During this investigation, I discovered that several different technologies can create virtual network interfaces on one Linux computer.

Let's compare them.

| Technology | Main purpose | Example from my laptop |
|---|---|---|
| Multipass | Manages Ubuntu virtual machines | `linuxguard-vm` |
| QEMU | Runs virtual machines | `qemu-system-x86_64` |
| TAP | Provides virtual Ethernet connectivity | `tap-cec48815939` |
| Linux bridge | Connects network interfaces | `mpqemubrzone1` |
| Docker | Runs applications in containers | LinuxGuard containers |
| Docker bridge | Connects Docker containers | `br-78dae32e8e86` |
| Libvirt | Manages virtual machines and networks | `virbr0` |

### Important difference: Virtual Machine vs Container

A virtual machine and a container are not the same thing.

**Virtual machine:**

A virtual machine runs its own operating system.

Example:

`linuxguard-vm` runs Ubuntu 24.04.

**Container:**

A container runs an application in an isolated environment while sharing the host's operating system kernel.

Example:

`linuxguard-api-1` runs the LinuxGuard API application.

Both technologies use virtual networking, but they are different types of environments.

---

## 12.13 Overall Findings from the Advanced Investigation

After completing the investigation, I identified the following relationships.

| Network interface or component | Identified purpose |
|---|---|
| `lo` | Local communication within the host |
| `wlp3s0` | Physical laptop Wi-Fi connection |
| `enp2s0` | Physical laptop Ethernet connection |
| `mpqemubrzone1` | Multipass virtual network bridge |
| `mpqemubrzone2` | Additional Multipass virtual network bridge |
| `mpqemubrzone3` | Additional Multipass virtual network bridge |
| `tap-cec48815939` | TAP interface used by the QEMU VM |
| `virbr0` | Libvirt default virtual network bridge |
| `docker0` | Docker default bridge |
| `br-*` | Docker user-defined bridge networks |

### Important findings

1. My laptop runs a Multipass virtual machine named `linuxguard-vm`.
2. The VM runs Ubuntu 24.04.5 LTS.
3. QEMU runs the virtual machine.
4. The VM uses the `eth0` network interface.
5. The VM has an IPv4 address in the `10.97.0.0/24` network.
6. The TAP interface connects to the Multipass Linux bridge.
7. The VM uses `10.97.0.1` as its default gateway.
8. The VM successfully communicated with its gateway during the ping test.
9. Docker has created separate bridge networks for different projects.
10. Libvirt manages an active default virtual network using NAT.

---

## 12.14 Cybersecurity Relevance of Virtual Network Investigation

Understanding virtual networking is important for Network Security and SOC Analysts.

Modern computers can run several virtual machines and containers at the same time.

These environments can create additional network interfaces and communication paths.

A security analyst should be able to answer questions such as:

- Which network interfaces exist?
- Which interfaces are physical?
- Which interfaces are virtual?
- Which software created an unfamiliar interface?
- Which virtual machine or container uses it?
- What IP address is assigned?
- Which gateway does it use?
- Is the network connection working?
- Is the observed configuration expected?

### Example security investigation

Imagine that an analyst notices an unfamiliar interface named `br-123456789abc`.

The analyst should not immediately assume that it is malicious.

Instead, the analyst can investigate:

1. Check the interface using `ip link`.
2. Check its IP address using `ip addr`.
3. Check detailed information using `ip -d link show`.
4. List Docker networks using `docker network ls`.
5. Inspect the matching Docker network.
6. Identify which application or project created it.

This is a better approach because security decisions should be based on evidence rather than assumptions.

---

## 12.15 Commands Reference – Advanced Investigation

The following commands were used during the advanced investigation.

```bash
# List Multipass virtual machines
multipass list

# Display detailed information about a VM
multipass info linuxguard-vm

# Investigate virtualization-related processes
ps aux | grep -Ei 'qemu|multipass|libvirt|virt' | grep -v grep

# Display detailed Linux bridge information
ip -d link show mpqemubrzone1

# Display detailed TAP interface information
ip -d link show tap-cec48815939

# Display bridge ports
bridge link show

# List Docker networks
docker network ls

# Inspect Docker networks
docker network inspect NETWORK_NAME

# List all Docker containers
docker ps -a

# List libvirt networks
virsh net-list --all

# Display libvirt network configuration
virsh net-dumpxml default

# List libvirt-managed virtual machines
virsh list --all

# Check VM network interfaces
multipass exec linuxguard-vm -- ip -br addr

# Check VM routing table
multipass exec linuxguard-vm -- ip route

# Test connectivity to VM gateway
multipass exec linuxguard-vm -- ping -c 4 10.97.0.1
```

---

## 12.16 Final Conclusion

In this advanced investigation, I explored the virtual networking environment of my Ubuntu laptop.

Initially, I identified several unfamiliar network interfaces. Through additional investigation, I discovered that these interfaces were created by different virtualization and container networking technologies.

I learned that Multipass manages virtual machines, QEMU runs them, TAP interfaces provide virtual Ethernet connectivity, and Linux bridges connect virtual network interfaces.

I also investigated Docker networking and identified the separate bridge networks created for my cybersecurity projects.

Furthermore, I explored the libvirt default network and learned how NAT and DHCP are used in virtual networking.

Finally, I investigated the network configuration from inside my Multipass virtual machine, identified its default gateway and successfully tested connectivity using `ping`.

The most important lesson from this practical is that a Linux computer can contain many physical and virtual network interfaces. Understanding their purpose and relationships is important for network troubleshooting, system administration and cybersecurity investigations.
