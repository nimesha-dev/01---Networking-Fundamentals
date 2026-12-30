# SOC Interview Preparation — Network Interface Investigation

**Topic:** Networking fundamentals for SOC / Network Security Analyst roles
**Based on:** Practical 01 — Network Interface Investigation

---

## 1. Core Concepts You Must Be Able to Explain

### Physical vs Virtual Interfaces
- **Physical:** `wlp3s0` (Wi-Fi), `enp2s0` (Ethernet) — backed by real NIC hardware.
- **Virtual:** `lo`, `docker0`, `br-*`, `virbr*`, `mpqemubr*`, `tap*`, `veth*` — created by software (kernel, Docker, libvirt, Multipass).

**Interview prompt:** *"How would you tell if an interface is virtual?"*
**Answer:** Name pattern, `ip -d link` link-type field, absence of a physical device in `lspci`/`lsusb`, and cross-referencing with `docker network ls` / `virsh net-list` / `multipass list`.

### State vs Mode
- `state UP/DOWN/NO-CARRIER` = operational carrier status.
- `mode DEFAULT/DORMANT/PASSIVE` = link-policy / power-management setting.

**Interview prompt:** *"An interface shows state UP but mode DORMANT. Is that a problem?"*
**Answer:** Not necessarily — common on Wi-Fi before association. Investigate further only if unexpected for the host's role.

### MAC Addresses
- 48-bit, first 3 octets = OUI (manufacturer).
- Locally administered addresses have the U/L bit set (second octet odd) — common in virtual interfaces (`docker0`, `virbr0`).

### IPv4 Address Classes (private ranges)
- `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` — not routable on the public Internet.
- Seeing `172.17.x.x`, `172.18.x.x` → almost certainly Docker.
- Seeing `192.168.122.x` → almost certainly libvirt default network.
- Seeing `10.97.x.x` → Multipass zone bridges (in this lab).

### IPv6 Link-Local (`fe80::/64`)
- Auto-configured on every IPv6 interface.
- Only valid on the local link — not routable.
- Presence does not indicate Internet IPv6 connectivity.

---

## 2. Command Fluency (expect to be asked "show me")

| Task | Command |
|------|---------|
| List interfaces + state | `ip -br link` |
| List interfaces + addresses | `ip -br addr` |
| Full link details (MTU, MAC, flags) | `ip link show <iface>` |
| Layer-2 details (bridge, TAP type) | `ip -d link show <iface>` |
| Routing table | `ip route show` |
| Default route / active iface | `ip route show default` |
| Bridge port membership | `bridge link show` |
| Find process owning a TAP | `ps aux \| grep -E 'qemu\|docker\|multipass'` |
| List Docker networks | `docker network ls` |
| Docker network details | `docker network inspect <id>` |
| List libvirt networks | `virsh net-list --all` |
| Libvirt network XML | `virsh net-dumpxml <name>` |
| List Multipass VMs | `multipass list` |
| VM details | `multipass info <name>` |
| Run command inside VM | `multipass exec <name> -- <cmd>` |

---

## 3. Scenario-Based Questions

### Scenario A — Unknown Interface
**Q:** *"You see `tap-cec48815939` on a server. What do you do?"*

**Answer framework:**
1. `ip -d link show tap-cec48815939` → type is `tap`, find `master` bridge.
2. `bridge link show` → confirm bridge attachment and state.
3. `ps aux | grep qemu` → find the QEMU process with `-nic tap,ifname=tap-cec48815939`.
4. `multipass list` / `virsh net-list` → identify the orchestrator.
5. Conclusion: expected VM networking vs rogue process.

### Scenario B — Unexpected Subnet
**Q:** *"A host has `br-9b54e7a6379d` with `172.18.0.1/16`. Should you be concerned?"*

**Answer framework:**
1. `docker network inspect 9b54e7a6379d` → which project owns it, which containers attach.
2. Check `docker ps` for unexpected containers.
3. `iptables -t nat -L` → is there MASQUERADE allowing egress?
4. Compare against baseline/allowlist of expected Docker networks.
5. Concern level depends on whether the network and containers are expected.

### Scenario C — VM Reaching Out
**Q:** *"A Multipass VM at `10.97.0.187` is making outbound connections. Is this suspicious?"*

**Answer framework:**
1. Identify the VM: `multipass list` → `linuxguard-vm`.
2. Determine expected role of the VM (lab? production?).
3. From host: `conntrack -L` or `tcpdump -i mpqemubrzone1` to see destinations.
4. Correlate with VM purpose — lab VMs making C2 connections = high severity.

### Scenario D — Container Escapes
**Q:** *"You suspect a container is probing the host network. How do you verify?"*

**Answer framework:**
1. `docker exec <container> ip addr` → what addresses does it see?
2. Check if container is on `host` network mode (`docker inspect` → `NetworkMode`).
3. From host: `iptables -L DOCKER-USER` and bridge `fdb` entries.
4. `docker logs` + `docker stats` for anomalous activity.

---

## 4. Common Interview Questions (with model answers)

**Q: What is a bridge and why do we use it?**
A: A Layer-2 device that forwards Ethernet frames between ports based on MAC addresses. Used to connect VMs/containers to a shared logical network without physical switches.

**Q: Difference between a bridge and a router?**
A: Bridge = Layer 2, forwards frames within same subnet, transparent. Router = Layer 3, forwards packets between different subnets, rewrites L2 headers, applies ACLs.

**Q: What does NAT do?**
A: Network Address Translation rewrites private source IPs to a public (or host) IP when traffic leaves the local network, allowing multiple hosts to share one public address.

**Q: Why does Docker use `172.17.0.0/16` by default?**
A: It falls within the RFC 1918 private range `172.16.0.0/12`, chosen to avoid conflicts with common corporate subnets. Configurable via `/etc/docker/daemon.json`.

**Q: How do you detect a rogue DHCP server?**
A: `tcpdump -i <iface> port 67 or port 68` to see DHCP offers; compare source MAC/IP against known legitimate servers; check `nmap --script broadcast-dhcp-discover`.

**Q: What is the risk of `ip_forward=1` on a host?**
A: The host will route packets between interfaces/networks. If unintentional, it can bridge isolated networks (e.g., Docker to corporate LAN), enabling lateral movement.

---

## 5. Quick Self-Test

1. Can you list all interfaces with state in one command? → `ip -br link`
2. Can you find the default gateway interface? → `ip route show default`
3. Can you identify which process owns a TAP? → `ps aux | grep qemu` + `-nic tap` args
4. Can you map `172.18.0.1` to a Docker network? → `docker network ls` + `inspect`
5. Can you explain state UP + mode DORMANT? → carrier up, link-policy dormant (e.g., Wi-Fi not associated)
6. Can you trace VM → TAP → bridge → host → Internet? → 5-hop path in Exercise 9

---

*End of interview preparation guide.*
