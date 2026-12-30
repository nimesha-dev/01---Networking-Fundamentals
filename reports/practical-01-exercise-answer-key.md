# Exercise Answer Key — Network Interface Investigation

Companion to `practical/independent-exercises.md`.

---

## Exercise 1 — Enumerate Interfaces

```bash
ip -br link
```

Or for both link and address info:

```bash
ip -br addr
```

**Expected:** One line per interface showing name, state (`UP`/`DOWN`/`UNKNOWN`), and (for `addr`) IP addresses.

---

## Exercise 2 — Identify the Active Interface

```bash
ip route show default
```

**Expected:** A line like `default via 10.x.x.1 dev wlp3s0 proto dhcp ...`. The interface name after `dev` is the active interface; the address after `via` is the gateway.

---

## Exercise 3 — Distinguish State from Mode

- **State** (`UP`/`DOWN`/`DORMANT`/`NO-CARRIER`) = operational status of the link — is the carrier detected and the interface administratively enabled?
- **Mode** (`DEFAULT`/`DORMANT`/`PASSIVE`) = link-policy field controlled by the kernel's `wiphy`/power-management settings, independent of carrier.

They diverge when, for example, a Wi-Fi interface is administratively enabled (state `UP`) but not associated with an access point yet (mode `DORMANT`). Or an Ethernet port with cable unplugged reports state `NO-CARRIER` while mode remains `DEFAULT`.

---

## Exercise 4 — Locate the MAC Address

```bash
ip link show <interface>
# or
cat /sys/class/net/<interface>/address
```

Look for the `link/ether` line. The first three octets form the OUI (manufacturer prefix). Note: the OUI (first three octets) identifies the NIC vendor; it is masked in published screenshots.

---

## Exercise 5 — Trace a Virtual Interface to Its Creator

1. **`ip -d link show tap-cec48815939`** — reveals link type (`tap`), owner info, and which bridge it is a port of (`master mpqemubrzone1`).
2. **`bridge link show`** — confirms the TAP's attachment to the bridge and its state.
3. **`ps aux | grep -Ei 'qemu|multipass|libvirt|docker'`** — finds the process holding the TAP (QEMU with `-nic tap,ifname=...`).
4. **`multipass list` / `virsh net-list --all` / `docker network ls`** — identifies the orchestrator (Multipass, libvirt, or Docker) that owns the network.

**Conclusion chain:** TAP name pattern + `master <bridge>` in `ip -d` → QEMU `-nic tap` in `ps aux` → Multipass zone bridge → created by Multipass for `linuxguard-vm`.

---

## Exercise 6 — Compare Bridge Subnets

Each bridge is a separate Layer-2 broadcast domain. If two bridges shared a subnet, hosts on different bridges could ARP for each other and the kernel would not know which port to forward frames to — causing broadcast storms or silent drops. Giving each bridge its own `/24` keeps broadcast domains isolated and lets the host route between them only if explicitly configured (it is not, by default).

---

## Exercise 7 — Interpret `ip -br addr`

Sample approach:

```bash
ip -br addr | awk '{print $1, $2, $3}'
```

Classification heuristics:
- **Physical:** names like `wlp*`, `enp*`, `eth*`, `lo`.
- **Virtual:** names like `docker*`, `br-*`, `virbr*`, `mpqemubr*`, `tap*`, `veth*`, `vmnet*`.

Interfaces with `UP` state and an `inet` entry are actively carrying traffic.

---

## Exercise 8 — Detect Unexpected Interfaces

(a) **Creator:** `ip -d link show br-9b54e7a6379d` shows it is a bridge; the `br-<12-hex>` naming convention is Docker's. Confirm with `docker network ls` — the ID `9b54e7a6379d` will match a user-defined network.

(b) **Attached containers:** `docker network inspect 9b54e7a6379d` lists `Containers`. Also `brctl showmaddr` or `bridge fdb show dev br-9b54e7a6379d` shows MAC entries.

(c) **Internet routing:** `iptables -t nat -L POSTROUTING -n` (look for MASQUERADE/SNAT on `172.18.0.0/16`), and `sysctl net.ipv4.ip_forward` (must be `1` for routing). Note: `ip route` alone does not show Docker's internal routing — Docker manages it via iptables rules.

---

## Exercise 9 — Explain the TAP–Bridge–VM Path

```
1. Application in VM writes packet to eth0 (virtio-net-pci device)
2. QEMU copies frame from virtio queue to TAP character device
3. TAP (tap-cec48815939) injects frame into kernel as if from a NIC
4. Bridge (mpqemubrzone1) forwards frame to other ports / host stack
5. Host kernel routes packet (if destined off-subnet) via default route
6. NAT/MASQUERADE (if configured) rewrites source IP to host's IP
7. Physical NIC (wlp3s0) transmits frame over Wi-Fi
```

Return path mirrors these hops in reverse.

---

## Exercise 10 — Security Implications

**Risk 1 — Expanded attack surface:** Three stacks mean three DHCP servers, three NAT configurations, and multiple virtual bridges. A misconfigured Docker `--privileged` container or a compromised Multipass VM can reach other virtual networks if `ip_forward` is enabled.

* Mitigation:* Audit `iptables`/`nftables` rules regularly; disable `ip_forward` when not needed; use `internal: true` Docker networks for sensitive workloads.

**Risk 2 — Hard-to-attributable traffic:** Traffic from VMs and containers shares the host's physical NIC after NAT. In a SOC alert, source IPs like `172.18.x.x` or `10.97.x.x` cannot be traced to a user without correlating to bridge/port mappings.

*Mitigation:* Maintain an inventory mapping virtual subnets to owners (as done in this investigation); enable per-bridge logging; use network namespaces with distinct VLAN tags where feasible.

---

*End of answer key.*
