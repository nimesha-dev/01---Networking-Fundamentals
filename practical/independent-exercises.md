# Independent Exercises — Network Interface Investigation

These exercises test your understanding of the commands and concepts from `01-network-interface-investigation.md`. Attempt each exercise on your own Linux system before consulting the answer key.

**Difficulty:** ★ Easy · ★★ Medium · ★★★ Hard

---

## Exercise 1 — Enumerate Interfaces ★

List all network interfaces on your system with their states using a single command.

**Goal:** Produce output showing every interface name and its operational state.

---

## Exercise 2 — Identify the Active Interface ★

Determine which interface currently carries your default IPv4 route.

**Goal:** Name the interface and the gateway address.

---

## Exercise 3 — Distinguish State from Mode ★★

An interface reports `state UP mode DORMANT`. Explain in your own words what each field means and why they can differ.

**Goal:** Write 2–3 sentences covering both fields and a real-world example of divergence.

---

## Exercise 4 — Locate the MAC Address ★

Find the hardware (MAC) address of your primary network interface.

**Goal:** Command used + the address (note which OUI prefix it starts with).

---

## Exercise 5 — Trace a Virtual Interface to Its Creator ★★

You see an interface named `tap-cec48815939` on a colleague's machine. Describe the steps you would take to determine which software created it and what it is connected to.

**Goal:** List at least three commands and what each reveals.

---

## Exercise 6 — Compare Bridge Subnets ★

Given bridges `mpqemubrzone1` (10.97.0.0/24), `mpqemubrzone2` (10.97.1.0/24), and `mpqemubrzone3` (10.97.2.0/24), explain why each bridge needs its own subnet.

**Goal:** 2–3 sentences covering Layer-2 separation and routing implications.

---

## Exercise 7 — Interpret `ip -br addr` ★

Run `ip -br addr` and identify:
(a) which interfaces are UP,
(b) which have an IPv4 address assigned,
(c) which appear to be virtual (no physical counterpart).

**Goal:** A short table with interface name, state, IPv4, and physical/virtual classification.

---

## Exercise 8 — Detect Unexpected Interfaces ★★

A SOC alert flags a new interface `br-9b54e7a6379d` with address `172.18.0.1/16`. Using only read-only commands, determine:
(a) which software likely created it,
(b) whether any containers are attached,
(c) whether it routes traffic to the Internet.

**Goal:** Commands + conclusions for each sub-question.

---

## Exercise 9 — Explain the TAP–Bridge–VM Path ★★★

Draw (ASCII or description) the full path a packet takes from `eth0` inside a Multipass VM to the physical Wi-Fi interface on the host. Label each hop.

**Goal:** At least five hops: VM NIC → TAP → bridge → host routing/NAT → physical NIC.

---

## Exercise 10 — Security Implications ★★★

A machine has three virtualization stacks active (Multipass, Docker, libvirt). Explain two security risks that arise from this configuration and one mitigation for each.

**Goal:** Two risk–mitigation pairs with concrete examples.

---

*End of exercises. Check your work against `reports/practical-01-exercise-answer-key.md`.*
