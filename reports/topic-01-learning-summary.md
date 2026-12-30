# Topic 01 — Learning Summary: Networking Fundamentals

**Area:** 01 — Networking Fundamentals
**Practical:** 01 — Linux Network Interface Investigation
**Status:** Complete

---

## What You Learned

### 1. Network Interface Fundamentals
- Physical interfaces (`wlp3s0`, `enp2s0`) vs virtual interfaces (`lo`, `docker0`, `br-*`, `virbr*`, `mpqemubr*`, `tap*`, `veth*`).
- **State** (`UP`/`DOWN`/`NO-CARRIER`) vs **Mode** (`DEFAULT`/`DORMANT`) — they can diverge (e.g., Wi-Fi enabled but not associated).
- MAC addresses: 48-bit, OUI prefix, locally-administered bit for virtual interfaces.
- MTU, flags, and `ip -d link` for Layer-2 details.

### 2. Addressing
- IPv4 private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- Subnet vs broadcast vs host range; default gateway role.
- IPv6 link-local `fe80::/64` — local-link only, not Internet routable.
- DHCP-assigned addresses and how to identify the lease source.

### 3. Routing & Default Gateways
- `ip route show default` → active interface + gateway.
- How a host decides where to send off-subnet traffic.

### 4. Virtual Networking Stacks (observed on this machine)
| Stack | Bridge | Subnet | Gateway |
|-------|--------|--------|---------|
| Multipass zone1 | `mpqemubrzone1` | `10.97.0.0/24` | `10.97.0.1` |
| Multipass zone2 | `mpqemubrzone2` | `10.97.1.0/24` | `10.97.1.1` |
| Multipass zone3 | `mpqemubrzone3` | `10.97.2.0/24` | `10.97.2.1` |
| Docker default | `docker0` | `172.17.0.0/16` | `172.17.0.1` |
| Docker user nets | `br-*` | `172.18–21.0.0/16` | varies |
| Libvirt default | `virbr0` | `192.168.122.0/24` | `192.168.122.1` |

- Linux bridge: Layer-2 forwarder; `stp_state 0` = STP disabled.
- TAP: Layer-2 endpoint connecting userspace (QEMU) to kernel bridge.
- Packet path: VM `eth0` → QEMU → TAP → bridge → host routing/NAT → physical NIC.

### 5. Tooling Fluency
- Enumeration: `ip -br link`, `ip -br addr`, `ip route`, `bridge link show`.
- Attribution: `ps aux | grep qemu` (TAP owner), `docker network ls/inspect`, `virsh net-list/-dumpxml`, `multipass list/info/exec`.
- Evidence handling: redaction rules (prompt black-out, MAC/fe80/UUID masking, 12-char Docker IDs).

### 6. SOC Relevance
- Classifying interfaces as expected vs unexpected.
- Tracing unknown interfaces to their creating software.
- Mapping unfamiliar subnets to runtimes (172.17 → Docker, 192.168.122 → libvirt, 10.97 → Multipass).
- Read-only investigation before containment decisions.

---

## Skills Demonstrated

- [x] Enumerate and interpret network interface state
- [x] Distinguish physical from virtual interfaces
- [x] Explain state vs mode divergence
- [x] Trace virtual interfaces to owning processes
- [x] Compare bridge subnets and isolation
- [x] Describe full VM-to-physical packet path
- [x] Handle evidence with privacy redaction
- [x] Connect technical findings to SOC workflows

---

## Key Commands Reference

```bash
ip -br link                    # interfaces + state
ip -br addr                    # interfaces + addresses
ip -d link show <iface>        # Layer-2 details
ip route show default          # active interface + gateway
bridge link show               # bridge port membership
ps aux | grep -E 'qemu|docker' # process attribution
docker network ls              # Docker networks
virsh net-list --all           # libvirt networks
multipass list                 # Multipass VMs
```

---

## Deliverables Produced

- Corrected practical with 18 redacted screenshots + 2 diagrams
- 10 independent exercises + answer key
- 20-question knowledge assessment + answers
- SOC interview preparation guide
- Technical audit + finalization report (K1–K10 pass)

---

*Topic 01 complete.*
