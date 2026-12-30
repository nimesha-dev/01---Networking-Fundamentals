# Technical Audit Report – Practical 01: Linux Network Interface Investigation

**Audited document:** `practical/01-network-interface-investigation.md` (2,039 lines)
**Audit date:** 29 December 2026
**Audit type:** Read-only technical, evidence, documentation, cybersecurity and privacy review
**Auditor role:** Senior Network Security Engineer / Linux Network Administrator / SOC Analyst / Technical Documentation Reviewer

---

## Audit Method and Scope

1. The entire document was read before any conclusion was reached.
2. The original document was **not modified**. No files other than this report were created or changed.
3. All verification commands used were **read-only** (`ip`, `ps`, `multipass list/info/zones`, `docker network inspect`, `docker ps -a`, `virsh net-list`, `bridge link show`, `ping`). No network configuration, firewall rule or service was changed.
4. **Important context:** this audit was performed **on the same laptop that produced the investigation** (hostname verified as `<hostname>`). This allowed direct cross-checking of the document's claims against the live system and against the document's own captured screenshots in `screenshots/01-network-interfaces/`.
5. **14 of the 18 screenshots** in `screenshots/01-network-interfaces/` were visually inspected as evidence and for privacy exposure.
6. Where the document's evidence was insufficient, the claim is marked **UNVERIFIED** rather than guessed.
7. No commands were executed that would change network state.

### Verification summary (headline results)

| Claim group | Result |
|---|---|
| 13 network interfaces exist, names and IPv4 addresses | **VERIFIED** (live `ip -br addr`, 13 interfaces, all addresses match Section 5 table) |
| `wlp3s0` state | **CONTRADICTED** — document says `state DORMANT` (line 380); screenshots and live system show `state UP mode DORMANT` / `state UP` |
| TAP attached to `mpqemubrzone1` | **VERIFIED** three ways (`master` field, `ip -d link show`, `bridge link show`) |
| TAP has IPv6 link-local address (line 553) | **VERIFIED** (screenshot + live `ip -br addr`), but not shown in the document's own excerpt |
| QEMU runs `linuxguard-vm` and uses `tap-cec48815939` | **VERIFIED** (live QEMU command line: `-nic tap,ifname=tap-cec48815939` and `/var/snap/multipass/.../instances/linuxguard-vm/....img`) |
| `mpqemubrzone1/2/3` are Linux bridges | **VERIFIED** (`ip -d link show` shows `bridge` keyword for all three) |
| `mpqemubrzone*` belong to Multipass zones | **VERIFIED** (`multipass zones`: zone1/2/3 = `10.97.0.0/24`, `10.97.1.0/24`, `10.97.2.0/24`, matching bridge IPs; Multipass `dnsmasq` binds `--interface=mpqemubrzoneN`) |
| Docker `br-*` ↔ network ID ↔ gateway mapping | **VERIFIED** (live `docker network ls` / `docker network inspect`: IDs and gateways match Section 12.10 exactly) |
| Empty `Containers` sections / stopped containers | **VERIFIED** (screenshot + live inspection) |
| `virsh` NAT/DHCP configuration of `virbr0` | **VERIFIED** (screenshot of `virsh net-dumpxml default` matches; `virsh list --all` empty) |
| VM routing table and default gateway | **VERIFIED** (screenshot matches Section 12.8 exactly) |
| Ping result 4/4, 0.416 ms average | **VERIFIED** (screenshot matches Section 12.9 exactly) |
| `multipass list` / `multipass info` fields including `Zone` column | **VERIFIED** (live output matches document tables; Zone = Multipass *availability zone*) |
| MTU, qdisc, flags, private ranges, CIDR/masks, IPv6 link-local theory | **VERIFIED** as technically correct |

---

# A. Overall Assessment

## Score: 81 / 100

| Dimension | Score | Summary |
|---|---:|---|
| Technical accuracy | 84 | Concepts are overwhelmingly correct; one significant mis-transcription of command output (`state DORMANT`) and one imprecise route interpretation. |
| Evidence reliability | 86 | Screenshot evidence exists and corroborates nearly every factual claim; deductions for unlabelled abridged excerpts and a placeholder evidence section. |
| Beginner friendliness | 85 | Clear Q&A structure, good tables, plain English; gaps around `state` vs `mode`, address `scope`, and why a DHCP host route exists. |
| Professional documentation quality | 76 | Clean prose and consistent tables; heading hierarchy breaks at Section 12, placeholder Section 11, filename mismatches, some repetition. |
| Cybersecurity relevance | 78 | Realistic scenarios with correct "not proof of compromise" cautions; needs baseline comparison, IR evidence-capture and process-correlation depth. |
| GitHub publication readiness | 68 | Blocked mainly by **unmasked screenshots** (username, hostname, full IPs, full MACs). Nothing has been committed yet, so this is fixable before first push. |

**Narrative:** This is a genuinely strong, evidence-based investigation report rather than copied tutorial notes. The investigation follows the intended learning cycle (Understand → Experiment → Observe → Analyse → Document → Explain) across both Section 1–11 and Section 12, and the author consistently separates observation from interpretation and explicitly warns that interface presence alone is not evidence of compromise (lines 696, 865, 1296, 1957–1968) — exactly the right SOC mindset. Independent verification confirmed the great majority of factual claims, including non-trivial ones (QEMU command line, Docker network IDs, VM routing table, ping statistics). The single genuine technical error is localised (line 380) and easy to fix. The main publication blockers are the unmasked screenshots and the placeholder evidence section.

---

# B. Critical Technical Errors

### B1. `state DORMANT` is a mis-transcription of the Wi-Fi interface state (CRITICAL)

- **Section and line number:** Section 4.3, line 380 (also interacts with lines 114, 401–408, 708 and Section 3.6 lines 243–259).
- **Original statement (lines 377–389):**

  ```text
  3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
      mtu 1500
      state DORMANT
      ...
  ```

- **Why it is incorrect:**
  1. The document's own screenshot of `ip link` shows the real line as:
     `3: wlp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DORMANT group default qlen 1000`
     — i.e. **`state UP`** and a *separate* field **`mode DORMANT`**.
  2. The document's own screenshot of `ip addr` shows `state UP` for `wlp3s0` (no `mode` field printed by that command).
  3. The brief output in Section 2.3 (line 114) and the summary table (line 708) both say **`UP`**, so the document contradicts itself.
  4. Live re-check during this audit: `ip link show wlp3s0` → `state UP mode DORMANT`. The operational state is stably `UP`; `DORMANT` is the *link mode*, not the state.
  5. Section 3.6 lists only `UP`, `DOWN`, `UNKNOWN` and never defines `DORMANT`, leaving the reader with an undefined and wrong "state".

- **Correct technical explanation:**
  - `state` comes from `IFLA_OPERSTATE` — the interface's **operational state** (RFC 2863). For `wlp3s0` it is `UP`: the interface can pass traffic.
  - `mode` comes from `IFLA_LINKMODE` — a **link policy**. When set to `DORMANT`, userspace (typically `wpa_supplicant`) asks the kernel to keep the interface in the `DORMANT` operstate until authentication finishes; after authentication, userspace sets the operstate to `UP` while the `DORMANT` link mode remains set. Seeing `state UP mode DORMANT` together on a Wi-Fi interface is completely normal (confirmed by Linux kernel documentation *Operational States* and by this laptop).
  - A real `state DORMANT` would mean "link layer is up but waiting for an external event (e.g. 802.1X)". That is **not** what the evidence shows here.

- **Recommended correction:**
  1. Change line 380 to `state UP mode DORMANT` (or, if the excerpt is taken from the `ip addr` output, `state UP`).
  2. Add a `State | UP | Operational state shown by the output` row to the Section 4.3 table (lines 399–408), which currently omits state entirely.
  3. Add a short note in Section 3.6: "The `mode` field (for example `mode DORMANT` on my Wi-Fi interface) is a separate link policy field, not the operational state — do not confuse it with `state`."
  4. Optionally mention `DORMANT` as a *possible* state value (with the "waiting for an external event" meaning) while stating it did not occur on this system.

**No other critical technical errors were found.** All other checked statements (flags, MTU, qdisc, private ranges, CIDR/masks, IPv4/IPv6 sizes, link-local semantics, bridge/TAP/Docker/libvirt/NAT/DHCP concepts, routing interpretation of the default route, ping caveats, VM-vs-container distinction) are technically correct.

---

# C. Evidence and Reliability Issues

### C1. Section 2.3 brief example is edited but presented as raw output (line 111–121)
- The real `ip -br addr` output (screenshot and live) includes IPv6 addresses on `wlp3s0`, `mpqemubrzone1` and `tap-cec48815939`. The document's example silently drops them (and shows only 10 of 13 interfaces) while the note at line 123 mentions only Wi-Fi IPv4 masking.
- **Impact:** creates the *apparent* contradiction with line 553 ("TAP … has an IPv6 link-local address") even though line 118 shows the TAP with no address.
- **Fix:** label the block "*Example from my system (abridged — IPv6 addresses omitted, one interface row set elided)*", or include the masked `fe80::.../64` values.

### C2. Section 4.5 TAP IPv6 claim is true but unsupported by the excerpt shown (line 553 vs lines 522–529)
- The excerpt shows no `inet6` line, yet the text asserts an IPv6 link-local address.
- **Verified true** during this audit (screenshot of the second `ip addr` page shows `inet6 fe80::…/64 scope link proto kernel_ll`; live output confirms).
- **Fix:** add `inet6 fe80::.../64 scope link` to the excerpt so the evidence supports the claim.

### C3. Section 11 "Evidence" is a placeholder (lines 919–933)
- "Screenshots … **can be added**" is future tense, yet 18 screenshots already exist in `screenshots/01-network-interfaces/`.
- The suggested filenames (`01-ip-link-output.png`, …) do **not** match the actual filenames (`output1 - ip link.png`, …).
- No screenshot is embedded or linked anywhere in the document, so a GitHub reader sees claims without click-through evidence.
- **Fix:** reference/embed the real (masked) files after renaming them; remove the "can be added" wording.

### C4. Section 12.10 mapping table lacks in-document evidence (lines 1628–1637, 1676–1683)
- The claim "Their IDs match the suffixes of the corresponding Linux bridge names" is **correct** (verified: `4257fd254482…` → `br-4257fd254482`, etc., and gateways 172.18–172.21.0.1 all match), and a screenshot does show `docker network inspect` JSON with `"Containers": {}`.
- But the document text never quotes a network ID or a subnet line, so a reader must take the mapping on trust.
- **Fix:** embed a 3–4 line excerpt, e.g. `docker network inspect linuxguard_default --format '{{.Id}} {{.IPAM.Config}}'`.

### C5. Section 12.13 asserts zone2/zone3 are Multipass bridges without showing the confirming evidence (lines 1911–1912)
- Section 4.4 correctly hedges ("the exact software … should be confirmed separately", line 506), but Section 12.13 states it as fact.
- The claim is **true** (verified: `multipass zones` shows zone1/2/3 subnets `10.97.0.0/24`, `10.97.1.0/24`, `10.97.2.0/24` matching the three bridge IPs; `ip -d link show` confirms all three are bridges; Multipass's own `dnsmasq` process binds `--interface=mpqemubrzone1/2/3`).
- **Fix:** add the `multipass zones` output (4 lines) as the confirming evidence — this also explains *why* three identical bridges exist (one per availability zone).

### C6. Section 12.4 QEMU evidence is truncated at the most important point (lines 1147–1149)
- `.../instances/linuxguard-vm/ubuntu-24.04-server-cloudimg-amd64.img` hides the path prefix that proves *Multipass* owns the instance.
- Verified full path: `/var/snap/multipass/common/data/multipassd/vault/instances/linuxguard-vm/…` (no personal username in this path).
- **Fix:** quote the path from `/var/snap/…` onward so the evidence is self-contained.

### C7. Section 12.8 interpretation of the DHCP host route (line 1481) — imprecise
- Original: for `10.97.0.1 dev eth0 proto dhcp scope link src 10.97.0.187 metric 100` → "This indicates that the gateway is reachable through the `eth0` interface."
- This is not false, but it mischaracterises the route: this is a **single-address (host) route created by the DHCP client (`proto dhcp`)** to the DHCP server address. Its significance is that the DHCP server and the default gateway are the *same* address (`10.97.0.1`) and that the client recorded a direct path to it — not a general statement about gateway reachability (that is already covered by the `default` and `10.97.0.0/24` routes).
- **Fix (suggested wording):** "This is a host route (a route to one single address) to the DHCP server, added by the DHCP client — note `proto dhcp`. Because the DHCP server is `10.97.0.1`, the same address as the default gateway, it confirms the VM received its gateway setting from this device over `eth0`."

### C8. Line 220 — MAC uniqueness claim not shown as evidence
- "In my original output, each Ethernet-type interface has its own MAC address." This is **true on this system** (verified: all interfaces carry distinct MACs), but the document shows only one MAC (masked), so the reader cannot see it.
- **Fix:** either soften to "the interfaces shown in my output each had a distinct MAC address" or add a masked list.

### C9. Time-stamped evidence vs live state (not an error, noted for clarity)
- Between the screenshots (28–29 Dec) and this audit, some *virtual* interface MACs changed (e.g. `docker0`, `br-*`, `mpqemubrzone1`) because Docker/Multipass restarted — all IPv4 addresses, interface names and states are unchanged. The document does not publish virtual MACs, so nothing in the document is invalidated. Screenshots are correctly treated as point-in-time evidence.

### UNVERIFIED items
- Whether a capture with a genuine `state DORMANT` ever existed: **UNVERIFIED** — every piece of available evidence (two screenshots + live check) shows `state UP`.
- Contents of the 4 screenshots not opened during this audit (`output3 - 4.3.png` … `output3 - 4.6.png`): **UNVERIFIED** — presumed to be further `docker network inspect` pages; recommended for your own review before publishing.
- Exact reason Multipass selected the `10.97.0.0/16`-style private range on this host: **UNVERIFIED** and not required by the document (Multipass documents that zone subnets are chosen automatically from free ranges).

---

# D. Beginner Explanation Improvements

1. **MTU definition (line 202).** Current wording ("maximum size of a network-layer packet that can be transmitted … without fragmentation at that layer") is awkward.
   *Suggested:* "MTU (Maximum Transmission Unit) is the largest IP packet an interface can carry in one piece. If a packet is bigger than the MTU, it must be split (fragmented) before transmission. My Wi-Fi and Ethernet use 1500 bytes — the usual value for Ethernet — while loopback uses 65536 because traffic never leaves the computer."

2. **`state` vs `mode` (Section 3.6).** Add the explanation given in B1 — this is the single most confusing point in the document for a beginner.

3. **Address `scope` (listed at line 85, never explained).** Add: "`scope host` = only this computer (loopback); `scope link` = only the local network link (e.g. `fe80::` addresses); `scope global` = usable beyond the local link."

4. **Two `dnsmasq` processes (line 1136).** Your own screenshot shows Multipass's `dnsmasq` with `--interface=mpqemubrzone1 --listen-address=10.97.0.1` (and zone2/zone3 equivalents) *and* libvirt's `dnsmasq` with `--conf-file=/var/lib/libvirt/dnsmasq/default.conf`. Explaining this teaches a valuable lesson: **each DHCP server is bound to a specific bridge**. It is also the strongest proof that the `mpqemubrzone*` bridges belong to Multipass.

5. **`mcast_snooping 1` (line 1212).** One-line meaning: "multicast snooping lets the bridge learn which ports actually want multicast traffic instead of flooding it to every port."

6. **STP disabled ↔ port immediately forwarding (connect Section 12.5 with 12.6).** Add: "Because `stp_state 0` (STP disabled) on my bridge, the TAP port goes straight to `state forwarding` without the usual 30-second listening/learning delay."

7. **Why a bridge port shows `promiscuity 1` (line 1294).** Current text says it is "normal" without saying why. *Suggested:* "A bridge must inspect the destination MAC address of every frame passing through it, so its ports run in promiscuous mode by design — that is why `promiscuity 1` is expected here and is not, by itself, suspicious."

8. **DHCP host route (line 1481).** Use the wording in C7.

9. **Ping and ICMP (lines 1493–1545).** Name the messages ("ping sends ICMP *echo request* and waits for *echo reply*") and add the symmetric caveat: "A failed ping does not prove the host is unreachable — firewalls may drop ICMP. A successful ping proves only that path worked at that moment."

10. **Multipass "Zone" (line 1046).** Use Canonical's official term: "availability zone — a logical grouping with its own isolated subnet; my laptop has zone1/zone2/zone3, which is exactly why three bridges exist."

11. **Diagram (lines 1328–1360).** Add a dashed line separating "inside linuxguard-vm" (`eth0`, 10.97.0.187) from "on the host" (TAP, bridge) — beginners often think `eth0` and the TAP are the same device.

12. **Link-local IPv6 (line 462).** Add one sentence: "`fe80::` addresses are automatically created for every interface, are unique only on the local link, and are what devices use to talk to their neighbours (and to obtain addresses via DHCPv6)."

13. **Line 220 (MAC uniqueness).** See C8.

14. **Minor repetition.** The "small virtual network switch" analogy appears twice (lines 1177, 1573) and a "Cybersecurity relevance" paragraph appears in nearly every interface subsection plus Sections 7 and 12.14. Keep the per-interface paragraphs to 1–2 sentences and let Sections 7/12.14 carry the detail.

---

# E. Documentation Improvements

1. **Heading hierarchy (line 942).** `# 12. Advanced Investigation …` is a second H1 while Sections 1–11 are H2, and its subsections are H2 (`## 12.1`) while Sections 1–11 use H3 (`### 2.1`). GitHub's table of contents will render two top-level entries. Fix: `# 12.` → `## 12.`, `## 12.x` → `### 12.x`, `### What is …` → `#### What is …`.
2. **Lines 936–939:** four consecutive blank lines before Section 12 — remove.
3. **Section 11 (lines 919–933):** replace the placeholder with real references. Actual files exist (18 PNGs). Rename files without spaces (`output1 - ip link.png` → `01-ip-link.png`) — spaces in URLs are fragile in Markdown — and make names content-accurate; then embed 2–3 key screenshots with relative links.
4. **Label abridged excerpts consistently.** Several blocks titled "**Observed output**" are condensed (Section 4.1 omits `qdisc`; Section 12.8 omits `metric`/`fe80`; the `bridge link show` block at lines 1308–1312 reformats a single-line real output into three lines). Use "**Output excerpt (abridged):**" so beginners do not think real output is line-wrapped that way.
5. **Section 8 vs Section 12 (line 877).** Section 8 promises the default gateway "in later practical exercises", but Section 12.8 already documents the *VM's* default gateway. Clarify: "the **host's** default gateway (via `wlp3s0`) remains to be investigated" — or move the item.
6. **Structure.** For a 2,000+ line document, add a short table of contents after Section 1. Consider moving Section 11 (Evidence) next to Section 4/5 where observations appear, or converting it into an appendix.
7. **Screenshot organisation.** Filenames are inconsistent (`output1 - ip link.png`, `output1 -2 1ip addr.png`, `output4.png`, `output5.png`) and at least the numbering scheme does not follow the document's section order. Adopt `NN-<section>-<command>.png`.
8. **Table ordering (lines 1589–1597).** The `docker network ls` summary is grouped differently from the real output — fine, but label it "summarised".
9. **Repetition of conclusions** (Key Findings §5, Conclusion §9, §12.13, §12.16) is acceptable as progressive summaries; trim overlapping sentences where possible.
10. **Grammar and tone:** no significant spelling or grammar errors found; the tone is consistently that of a personal technical investigation report. Markdown tables, code fences and `---` separators are all well formed.

---

# F. Cybersecurity Relevance Improvements

The document already does three things very well and should keep them:
- states that interface/IP presence is **not** proof of malice (lines 696, 865, 1296);
- uses an evidence-based workflow instead of assumptions (lines 1955–1968);
- connects containers to "traffic may originate from a container, not the host" (lines 647, 1728).

Recommended additions (realistic SOC content, no exotic technology):

1. **Baseline comparison (highest value).** Explain that analysts compare `ip -br addr` / `ip link` against a known-good baseline (golden image or CMDB record). Example: a hardened server that suddenly shows `docker0` or `br-*` indicates an unapproved container runtime — that is a finding worth escalating, not because the interface is malicious, but because it violates the expected configuration.
2. **Evidence capture at the start of incident response.** Time-stamped `ip addr`, `ip -br addr` and `ip route` output preserves the network state *before* remediation — this is standard "collect volatile evidence first" practice.
3. **Unusual TAP/TUN devices.** `ip tuntap list` lists TAP/TUN devices directly. On a normal workstation a TAP interface should be attributable to a known VM manager (as yours is, to QEMU/Multipass). A TAP with no known owner is a legitimate investigation trigger (TAP/TUN can be used for traffic interception or pivoting).
4. **Interface → owning process correlation.** Show the next investigative step: `ss -tulnp` (which process listens on which port) or `docker ps` / `multipass list` to answer "who owns this network path?" — this links Section 4 to the connection-monitoring practical.
5. **Container isolation checks.** `docker network inspect` reveals `Internal: true/false` and whether the `host` driver is in use. Containers using host networking, or networks with `Internal: false` plus published ports (`0.0.0.0:8000->8000/tcp` appears in your own `docker ps -a` screenshot for a *stopped* container — if it is restarted, that service is exposed on all host interfaces) are realistic misconfiguration findings.
6. **Virtualization stack on unexpected hosts.** Briefly note that `virbr0`, `libvirtd` or `multipassd` on a server where no virtualization is approved = unexpected installed software / expanded attack surface (useful for reconnaissance-style enumeration).
7. **Optional timeline step:** `journalctl -u docker` or Multipass logs can show *when* an interface appeared — turning a snapshot into a timeline.

Avoid overclaiming (e.g., do not suggest that promiscuous mode or `br-*` interfaces indicate an active attacker — the document correctly does not).

---

# G. Privacy Review (before public GitHub publication)

**Context:** the repository currently has **no commits** (`main` has no history), so nothing has been pushed yet — this is the ideal moment to fix privacy issues.

### Should not be published (must fix before first push)

| # | Item | Where | Why |
|---|---|---|---|
| G1 | Terminal prompt **`<user>@<hostname>`** (real username + device hostname) | **All 14 sampled screenshots** (14 of 18 inspected) | Directly identifies the person and the specific device; hostname also reveals the laptop model. |
| G2 | **Full Wi-Fi IP `10.x.x.x/24`** and broadcast | Screenshots (`ip addr`, `ip -br addr`, `identify software`) | The Markdown document masks this; the screenshots do not — inconsistent and defeats the masking. |
| G3 | **All full MAC addresses** (Wi-Fi `xx:xx:xx:xx:xx:xx`, Ethernet, bridges, TAP, Docker, VM `52:54:00:e0:e5:64`) | Screenshots | Permanent hardware/virtual identifiers; Wi-Fi MAC in particular is a device fingerprint. |
| G4 | **Full IPv6 link-locals** (`fe80::eeff:…`, `fe80::103f:…`) | Screenshots | IPv6 link-locals can encode/derive the MAC address — defeats MAC masking. |
| G5 | Libvirt network **UUID** (`d90bb528-…`), Docker full network IDs, container IDs | Screenshots | Internal infrastructure identifiers with no analytical value to readers. |
| G6 | Terminal tab title showing the repository path (`~/cybersecurity-internship-roadmap/…`) | Screenshots | Combined with G1, fully identifies the account + project. |

**Recommended approach for screenshots:** crop the top prompt bar and the command line showing the prompt, or blur just the `user@host` portion; mask IPs/MACs exactly as the Markdown already does. Alternatively, embed only text transcripts (also better for accessibility and searchability) and keep screenshots private.

### Better to anonymize (in the Markdown document)

| # | Item | Lines | Issue |
|---|---|---|---|
| G7 | `brd 10.x.x.255` | 385, 406, 439 | The host octet is masked (`xxx`) but the broadcast address **reveals the whole `10.x.x.0/24` network** — the masking is inconsistent. |
| G8 | `10.x.x.` prefix | 114, 405, 415, 708, 770, 785, 797 | Same issue: third octet exposed. Decide one policy (see below). |
| G9 | MAC OUI `xx:xx:xx:xx:xx:xx` | 213, 382 | The first three octets still identify the NIC manufacturer and contribute to device fingerprinting. Either mask them too (`xx:xx:xx:xx:xx:xx`) or keep them deliberately and add a one-line note that an OUI only reveals the vendor. |

### Safe to publish (as-is)

- Standard private/default addresses: `127.0.0.1`, `192.168.122.1` (libvirt default), `172.17.0.1` (Docker default), `172.18–21.0.1`, `10.97.0.0/24` zone ranges, `10.97.0.187` (VM).
- Project/network names (`linuxguard-vm`, `linuxguard_default`, `nids-lab_default`, …) — these are your own project names and add authenticity to the portfolio. Optional: genericise if you prefer.
- The truncated QEMU image path (line 1148) as shown — no username is visible; keep it truncated only at `/var/snap/…` if you want full evidence (see C6).
- Snapshot count, CPU, disk, memory figures; all commands and outputs already masked in the Markdown (`fe80::...`, `xx:xx:xx`).

### Recommended consistent anonymization scheme (preserves technical usefulness)

1. Choose **one** rule and apply it everywhere, including screenshots: e.g. "all octets of the Wi-Fi address after the first are masked: `10.x.x.x/24`, `brd 10.x.x.255`" — the `/24` → `255.255.255.0` teaching point still works perfectly.
2. Mask MACs fully, or keep the OUI with an explicit explanatory note.
3. Keep `fe80::.../64` masking (already correct).
4. Never publish the terminal prompt; crop or blur it in every screenshot.
5. Add one sentence to Section 11 stating the masking policy you applied, so reviewers see it is deliberate.

---

# H. Recommended Additional Investigations (read-only)

Only commands that resolve a remaining evidence gap are listed. **Everything else in the document is already supported by sufficient evidence** (verified during this audit) and does not need re-running.

| # | Command | What it checks | Why useful | What to look for |
|---|---|---|---|---|
| H1 | `ip link show wlp3s0` | Current Wi-Fi link line | Replace the incorrect line 380 excerpt with the real one | `state UP mode DORMANT` (state = UP; DORMANT is the mode) |
| H2 | `multipass zones` | Availability-zone subnets | Adds the missing proof that the three `mpqemubrzone*` bridges are Multipass zone networks (C5) | `zone1 10.97.0.0/24`, `zone2 10.97.1.0/24`, `zone3 10.97.2.0/24` — exactly matching bridge IPs `10.97.0.1`, `10.97.1.1`, `10.97.2.1` |
| H3 | `ip -d link show mpqemubrzone2` (and zone3) | Detailed bridge attributes | Section 5/12.13 classify zone2/3 as bridges; only zone1 was shown in the document | The word `bridge` and `stp_state 0` in the third line |
| H4 | `docker network inspect linuxguard_default --format '{{.Id}} {{range .IPAM.Config}}{{.Subnet}} gw {{.Gateway}}{{end}} containers={{len .Containers}}'` | Network ID, subnet, gateway, attached containers in one line | Embeddable evidence for the Section 12.10 mapping table (C4) | ID starting `78dae32e8e86`, `172.21.0.0/16 gw 172.21.0.1`, `containers=0` |
| H5 | `tr '\0' ' ' < /proc/$(pgrep -f qemu-system-x86_64 \| head -1)/cmdline \| grep -oE '(-nic tap,ifname=[^ ]+\|/var/snap[^ ]+\.img)'` | Full QEMU arguments without `...` truncation | Makes the Multipass↔QEMU↔TAP evidence chain self-contained (C6) | `-nic tap,ifname=tap-cec48815939` and `/var/snap/multipass/common/data/multipassd/vault/instances/linuxguard-vm/….img` |
| H6 | `ps aux \| grep dnsmasq \| grep -v grep` | The two DHCP servers on this host | Strong, beginner-friendly evidence that Multipass owns the zone bridges (D4) | One line with `--interface=mpqemubrzone1 --listen-address=10.97.0.1` (Multipass snap) and one with `--conf-file=/var/lib/libvirt/dnsmasq/default.conf` (libvirt) |
| H7 *(optional)* | `ip route show default` | The **host's** default gateway | Closes the open item in Section 8 if you choose to document it now | `default via <gateway> dev wlp3s0 proto dhcp` |
| H8 *(optional)* | `multipass exec linuxguard-vm -- ping -c 4 1.1.1.1` | Whether the VM can reach the Internet through the host (NAT) | Only needed if you want to extend Section 12 beyond gateway reachability; your current conservative wording is already correct | Replies = outbound NAT works (verified during this audit: 3/3 replies, ~60 ms). If you add this, keep the caveat that it proves Internet connectivity *only at that moment* |

**Not recommended for this document:** packet captures, port scans, `iptables`/`nft` inspection or any reconfiguration — the existing evidence already supports every claim the document makes.

---

# I. Prioritized Correction Plan

### 1. Critical — must fix before publication
1. **Fix line 380:** `state DORMANT` → `state UP mode DORMANT`; add the State row to the Section 4.3 table; add a `state` vs `mode` note to Section 3.6 (B1).
2. **Mask all screenshots before the first commit:** terminal prompt (`user@host`), full IPv4/IPv6 addresses, all MAC addresses, UUIDs/IDs (G1–G6). Nothing is committed yet — do this first.
3. **Replace the Section 11 placeholder** with real, masked evidence references and align the filenames with what is actually in `screenshots/01-network-interfaces/` (C3).

### 2. Important — should fix before publication
4. Label abridged excerpts; add the TAP `inet6 fe80::.../64` line to the Section 4.5 excerpt (C1, C2).
5. Make anonymization consistent: mask `brd 10.x.x.255` and the MAC OUI, or consciously document the policy (G7–G9).
6. Correct the DHCP host-route explanation at line 1481 (C7).
7. Fix the heading hierarchy at line 942 and remove the four blank lines at 936–939 (E1, E2).
8. Reconcile Section 8's "default gateway later" with Section 12.8 (host vs VM) (E5).
9. Add the missing evidence: `multipass zones` output (C5) and a short `docker network inspect` excerpt (C4); quote the full `/var/snap/…` instance path (C6).

### 3. Improvements — good to have
10. Beginner explanations: MTU wording, `scope`, `state` vs `mode`, `mcast_snooping`, promiscuity rationale, STP↔forwarding link, ICMP caveats, diagram boundary, dual `dnsmasq`, "availability zone" terminology (Section D).
11. Cybersecurity depth: baseline comparison, IR evidence capture, `ip tuntap list`, interface↔process correlation, container isolation checks (Section F).
12. Screenshot renaming (no spaces, content-accurate), embedding key images, table of contents, trimming repeated cybersecurity paragraphs (Section E).
13. Soften or evidence the MAC-uniqueness claim at line 220 (C8).

---

# J. Final Publication Decision

## CONDITIONALLY READY

**Explanation:**

The document's core is technically sound and genuinely evidence-based. During this audit the large majority of factual claims were independently confirmed against the author's own screenshots and against the live system — including non-trivial ones (QEMU command line proving the Multipass↔VM↔TAP chain, Docker network IDs matching bridge names, the VM routing table, ping statistics, `virsh` NAT/DHCP configuration, and all 13 interface addresses/states). The explanations are unusually careful for a beginner document: interface presence is repeatedly and correctly *not* treated as evidence of compromise, and the ping conclusion correctly limits itself to gateway reachability (line 1545).

It is not "READY" yet because of one genuine technical error and one publication blocker:

1. **Line 380 `state DORMANT` mis-transcribes the actual output** (`state UP mode DORMANT`) and contradicts lines 114 and 708 — a network engineer would spot this immediately (B1).
2. **The screenshots are unmasked** — they expose the real username, hostname, full IP and all MAC addresses, which the Markdown deliberately masks (G1–G6). Publishing as-is would be an avoidable privacy failure.

Both problems are localised and quick to fix, and the repository has no commits yet, so nothing incorrect has been pushed. After the Critical items in Section I are completed (and ideally the Important ones), the document will be technically reliable, well-evidenced, beginner-friendly and suitable for a professional Network Security / SOC Analyst GitHub portfolio.

---

*End of audit report. The original document `practical/01-network-interface-investigation.md` was not modified by this audit.*

---

## Phase L — Resolution Status (2026-12-30)

| Finding | Status |
|---------|--------|
| A1–A4 | FIXED |
| B1–B8 | FIXED |
| C1–C14 | FIXED |
| D1–D3 | FIXED |
| D4 (Section 11 embeds) | FIXED |
| D5 (screenshot renames) | FIXED |
| D6 (diagrams) | FIXED |
| §12.8/§12.9/C2 attribution | NOT APPLICABLE (audit misread embeds; verified by K6) |

**Validation:** K1–K10 = 10/10 PASS.
**Report:** `reports/practical-01-finalization-report.md`.
