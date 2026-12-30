# Knowledge Assessment — Answer Key

**Topic:** 01 — Networking Fundamentals / Practical 01

---

## Section A — Commands

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | **B** | `ip -br addr` gives the brief one-line-per-interface format with state and addresses. |
| 2 | **B** | `mode` is the link-policy field (kernel wiphy/power management), independent of carrier state. |
| 3 | **D** | Both `ip addr` and `ip -s link` display the `link/ether` (MAC) line. |
| 4 | **B** | `ps aux | grep qemu` reveals the QEMU command line containing `-nic tap,ifname=...`, directly linking process to TAP. |
| 5 | **B** | `docker network ls` lists all networks with ID, name, driver, and scope. |
| 6 | **B** | `virsh net-list --all` shows libvirt virtual networks (active and inactive). |
| 7 | **B** | `virsh net-dumpxml default` prints the full XML definition of the named network. |

## Section B — Concepts

| Q | Answer | Explanation |
|---|--------|-------------|
| 8 | **B** | A Linux bridge forwards Ethernet frames based on MAC addresses — Layer 2. |
| 9 | **B** | TAP = Layer 2 (Ethernet frames); TUN = Layer 3 (raw IP packets). |
| 10 | **B** | `stp_state 0` means STP is disabled — the bridge forwards freely without loop prevention. |
| 11 | **B** | `10.97.0.1` is the host-side address of `mpqemubrzone1`, serving as the VM's default gateway. |
| 12 | **C** | Docker's default bridge uses `172.17.0.0/16`. |
| 13 | **B** | Separate bridges isolate broadcast domains, address spaces, and firewall policy per runtime. |
| 14 | **B** | `fe80::/64` is the IPv6 link-local prefix — valid only on the local link, not routable. |

## Section C — Analysis

| Q | Answer | Explanation |
|---|--------|-------------|
| 15 | **B** | `10.x.x.x/24` = global IPv4; `fe80::abcd/64` = link-local IPv6. Both coexist on an UP interface. |
| 16 | **B** | `master <name>` means the device is a port enslaved to that bridge. |
| 17 | **B** | First identify what `172.18.0.1` is (Docker user network gateway) and which container owns the traffic, before any containment action. |
| 18 | **B** | Ping to `10.97.0.1` (the bridge gateway) proves Layer-3 reachability from VM to host bridge — not Internet, not DNS. |

## Section D — Short Answer

### Q19 (3 marks)

**State** reflects operational carrier status (is the link up administratively and is carrier detected). **Mode** reflects the kernel's link-policy / power-management setting for the device.

They diverge when the interface is enabled but not yet associated or negotiated. Example: a Wi-Fi adapter that is administratively enabled (`state UP`) but not connected to an access point reports `mode DORMANT` because the supplicant has not completed association.

*(1 mark for defining state, 1 mark for defining mode, 1 mark for valid example.)*

### Q20 (3 marks)

1. Application in VM writes to `eth0` (virtio-net-pci device).
2. QEMU copies the frame from the virtio queue to the TAP character device.
3. TAP (`tap-cec48815939`) injects the Ethernet frame into the host kernel.
4. Bridge (`mpqemubrzone1`) forwards the frame (or delivers it to the host stack).
5. Host kernel routes the packet via the default route (through `wlp3s0`), applying NAT/MASQUERADE if configured.
6. Physical Wi-Fi NIC transmits the frame over the air.

*(Full mark for naming at least four correct hops in sequence; 2 marks for three hops; 1 mark for two.)*

---

## Scoring

| Score | Grade |
|-------|-------|
| 18–20 | Excellent |
| 15–17 | Pass (75%+) |
| 12–14 | Borderline — review Sections B and C |
| < 12 | Re-read the practical and retake |

---

*End of answer key.*
