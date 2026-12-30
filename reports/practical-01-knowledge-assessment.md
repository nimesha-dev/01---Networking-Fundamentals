# Knowledge Assessment — Network Interface Investigation

**Topic:** 01 — Networking Fundamentals / Practical 01
**Total questions:** 20
**Time allowed:** 30 minutes
**Pass mark:** 15/20 (75%)

Answer all questions. Select the single best answer unless otherwise stated.

---

## Section A — Commands (Q1–Q7)

**Q1.** Which command shows only interface names and operational states in a one-line-per-interface format?

- A. `ip link`
- B. `ip -br addr`
- C. `ip route`
- D. `ifconfig -a`

---

**Q2.** In `ip link` output, what does the `mode DORMANT` field represent?

- A. The interface cable is unplugged
- B. A link-policy setting separate from operational state
- C. The interface is administratively down
- D. IPv6 is disabled on the interface

---

**Q3.** Which command reveals the Layer-2 (MAC) address of an interface?

- A. `ip addr`
- B. `ip route`
- C. `ip -s link`
- D. Both A and C show `link/ether`

---

**Q4.** To find which process owns a TAP interface, the most direct command is:

- A. `ls /dev/tap*`
- B. `ps aux | grep qemu` (then inspect `-nic tap,ifname=...` arguments)
- C. `cat /proc/net/dev`
- D. `dmesg | grep tap`

---

**Q5.** Which command lists all Docker networks with their IDs and drivers?

- A. `docker ps`
- B. `docker network ls`
- C. `docker info`
- D. `docker inspect`

---

**Q6.** `virsh net-list --all` shows:

- A. Running QEMU processes
- B. Defined and active libvirt virtual networks
- C. Docker container networks
- D. Multipass availability zones

---

**Q7.** Which command displays the XML configuration of a libvirt network?

- A. `virsh net-info default`
- B. `virsh net-dumpxml default`
- C. `virsh net-list default`
- D. `virsh net-define default`

---

## Section B — Concepts (Q8–Q14)

**Q8.** A Linux bridge operates at which OSI layer?

- A. Layer 1 (Physical)
- B. Layer 2 (Data Link)
- C. Layer 3 (Network)
- D. Layer 4 (Transport)

---

**Q9.** What is the primary difference between a TAP and a TUN interface?

- A. TAP is Layer 3; TUN is Layer 2
- B. TAP carries Ethernet frames; TUN carries IP packets
- C. TAP is software-only; TUN requires hardware
- D. There is no difference

---

**Q10.** In the investigation, `mpqemubrzone1` had `stp_state 0`. This means:

- A. Spanning Tree Protocol is enabled and blocking ports
- B. Spanning Tree Protocol is disabled on the bridge
- C. The bridge is in a forwarding state
- D. The bridge has no attached ports

---

**Q11.** A Multipass VM with IP `10.97.0.187` uses `10.97.0.1` as its default gateway. What is `10.97.0.1`?

- A. The VM's own address
- B. The host-side bridge address for zone1
- C. The physical router address
- D. The Docker bridge address

---

**Q12.** Docker's default bridge `docker0` typically uses which subnet?

- A. 192.168.122.0/24
- B. 10.97.0.0/24
- C. 172.17.0.0/16
- D. 10.0.0.0/8

---

**Q13.** Why do Multipass, Docker, and libvirt each create separate bridges instead of sharing one?

- A. To save memory
- B. To isolate broadcast domains and address spaces per runtime
- C. Because Linux only allows one bridge
- D. To comply with IEEE standards

---

**Q14.** The `fe80::/64` address seen on an interface is:

- A. A public routable address
- B. A link-local IPv6 address valid only on the local link
- C. A multicast address
- D. A temporary privacy address

---

## Section C — Analysis (Q15–Q18)

**Q15.** You run `ip -br addr` and see:

```
wlp3s0 UP 10.x.x.x/24 fe80::abcd/64
```

Which statement is correct?

- A. The interface has no IPv6 connectivity
- B. The interface has both a global IPv4 and a link-local IPv6 address
- C. The interface is down
- D. The address is a public IP

---

**Q16.** `bridge link show` outputs:

```
7: tap-cec48815939: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master mpqemubrzone1 state forwarding
```

What does `master mpqemubrzone1` indicate?

- A. The TAP is the bridge master
- B. The TAP is a port of the bridge `mpqemubrzone1`
- C. The TAP has higher priority than the bridge
- D. The TAP is not connected to any bridge

---

**Q17.** A SOC alert shows traffic from `172.18.0.1` to an external IP. Which investigation step is MOST appropriate first?

- A. Block the IP immediately
- B. Identify which Docker network `172.18.0.1` belongs to and which container is using it
- C. Reboot the host
- D. Change the Wi-Fi password

---

**Q18.** `multipass exec linuxguard-vm -- ping -c 4 10.97.0.1` succeeds. What does this prove?

- A. The VM can reach the Internet
- B. The VM can reach its host-side bridge gateway
- C. The VM's DNS is working
- D. The VM is compromised

---

## Section D — Short Answer (Q19–Q20)

**Q19.** (3 marks) Explain why an interface can show `state UP` while `mode DORMANT`. Give one example.

---

**Q20.** (3 marks) Describe the full path a packet takes from `eth0` inside a Multipass VM to the physical Wi-Fi interface on the host. Name at least four hops.

---

## End of Assessment

Check your answers against `reports/practical-01-knowledge-assessment-answers.md`.
