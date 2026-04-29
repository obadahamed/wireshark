# Wireshark — Personal Reference Notes

> **by XENOS** | [GitHub](https://github.com/obadahamed) | [Portfolio](https://obadahamed.github.io)  
> Last updated: 2025

---

## Table of Contents

- [What is Wireshark?](#what-is-wireshark)
- [GUI Overview](#gui-overview)
- [Packet Structure & Dissection](#packet-structure--dissection)
- [Key Features](#key-features)
- [Display Filters](#display-filters)
- [Packet Analysis Techniques](#packet-analysis-techniques)
- [HTTP vs HTTPS in Wireshark](#http-vs-https-in-wireshark)
- [Expert Info](#expert-info)
- [Quick Reference](#quick-reference)

---

## What is Wireshark?

Wireshark is a **network protocol analyzer** — it captures and dissects packets passing through a network interface in real-time, or reads them from a saved `.pcap` / `.pcapng` file.

**Common use cases:**
- Troubleshooting network issues (congestion, failures)
- Detecting security anomalies (rogue hosts, suspicious traffic, plaintext credentials)
- Learning and investigating protocol behavior

> ⚠️ **Critical distinction:** Wireshark is **NOT** an IDS (Intrusion Detection System).  
> It reads and displays packets — it does NOT modify them or alert automatically.  
> All detection relies entirely on the analyst's knowledge.

**File formats:**
| Format | Description |
|--------|-------------|
| `.pcap` | Classic Packet Capture format |
| `.pcapng` | Next Generation — supports metadata, comments, interface info |

---

## GUI Overview

```
┌─────────────────────────────────────────────────────────┐
│  Toolbar (sniff start/stop/restart)                     │
├─────────────────────────────────────────────────────────┤
│  Display Filter Bar  ← write filter queries here        │
├─────────────────────────────────────────────────────────┤
│  Packet List Pane                                       │
│  No. | Time | Source | Destination | Protocol | Info    │
├─────────────────────────────────────────────────────────┤
│  Packet Details Pane  ← OSI layers, expandable          │
├─────────────────────────────────────────────────────────┤
│  Packet Bytes Pane  ← Hex + ASCII raw representation   │
├─────────────────────────────────────────────────────────┤
│  Status Bar  ← interface, total packets, displayed      │
└─────────────────────────────────────────────────────────┘
```

**Packet colouring:**
- Wireshark colour-codes packets by protocol/condition for quick visual triage
- Two types: **temporary** (session only) and **permanent** (saved to profile)
- `View → Coloring Rules` to manage permanent rules
- `View → Conversation Filter` for temporary highlighting

---

## Packet Structure & Dissection

Every packet maps to the OSI model. Wireshark exposes 5–7 layers per packet:

```
▼ Frame                    ← Layer 1: Physical
                              arrival time, frame number, size in bytes

▼ Ethernet II              ← Layer 2: Data Link
                              source MAC, destination MAC

▼ Internet Protocol (IP)   ← Layer 3: Network
                              source IP, destination IP, TTL

▼ TCP / UDP                ← Layer 4: Transport
                              source port, destination port, flags, payload size

  ▼ [Reassembled segments] ← Protocol Errors (TCP reassembly info)

▼ Application Protocol     ← Layer 5: Application
                              HTTP, DNS, FTP, SMTP... with full field breakdown

▼ Application Data         ← Layer 5 extension
                              raw application payload
```

### TTL Fingerprinting

TTL (Time to Live) = max number of hops a packet survives before being dropped.  
Beyond routing, it's useful for **OS fingerprinting**:

| TTL Value | Likely OS |
|-----------|-----------|
| 128 | Windows |
| 64 | Linux / macOS |
| 255 | Router / Network device |

> Note: TTL decrements by 1 at each hop — observed TTL may be slightly lower than the original.

---

## Key Features

### Go to Packet
`Ctrl+G` — jump directly to a packet by number. Useful in large captures.

### Find Packets
`Ctrl+F` — search inside packets by:

| Input Type | Use Case |
|------------|----------|
| Display Filter | When you know filter syntax |
| Hex | Searching for specific byte sequences |
| **String** | Most common — plain text search |
| Regex | Pattern matching |

> ⚠️ **Must select the correct pane:**  
> Searching in **Packet List** won't find data that only exists in **Packet Details** — and vice versa.

### Mark Packets
Right-click → Mark/Unmark. Marked packets turn **black** in the list.  
Useful for flagging events of interest — but **marks are lost when the file is closed**.

### Packet Comments
Unlike marks, comments **persist inside the `.pcapng` file** until manually removed.  
Useful for leaving investigation notes for other analysts.

### Export Packets
`File → Export Specified Packets` — extract a subset of packets into a new capture file.  
Useful for scoping and sharing only the relevant traffic.

### Export Objects (Files)
`File → Export Objects` — reconstruct and extract files transferred over the network.

Supported protocols: **HTTP, SMB, FTP, DICOM, TFTP, IMF**

> This is extremely valuable in forensics — you can recover documents, images, scripts, and executables that were transferred in plaintext.

### Merge Files
`File → Merge` — combine two capture files into one for unified analysis.

### Capture File Properties
`Statistics → Capture File Properties` — shows:
- File hash (MD5, SHA256)
- Capture start/end time
- Capture file comments
- Interface information
- Packet statistics

### Time Display Format
Default: *Seconds Since Beginning of Capture*  
Change via `View → Time Display Format` — switch to UTC or absolute time for clarity.

---

## Display Filters

Display filters narrow what you **see** from the already-captured data without deleting anything.

### Filter vs Capture Filter

| | Capture Filter | Display Filter |
|---|---|---|
| Applied | Before/during capture | After capture |
| Effect | Packets not matching are NOT saved | Packets not matching are hidden |
| Modifiable | Only before starting | Any time |
| Syntax | BPF (Berkeley Packet Filter) | Wireshark-specific |

### Common Display Filters

```wireshark
# Protocol filters
http
dns
tcp
udp
ftp
smtp

# IP filters
ip.addr == 192.168.1.1          # source OR destination
ip.src == 192.168.1.1           # source only
ip.dst == 192.168.1.1           # destination only

# Port filters
tcp.port == 80
udp.port == 53
tcp.port == 443

# TCP flags
tcp.flags.syn == 1
tcp.flags.rst == 1

# Search content
frame contains "password"
http contains "login"
```

### Combining Filters

```wireshark
http and ip.src == 192.168.1.5
tcp.port == 80 or tcp.port == 443
!(arp or dns)                    # exclude ARP and DNS noise
```

---

## Packet Analysis Techniques

### Apply as Filter
Right-click any value in any pane → `Apply as Filter` → instant filter applied.

> **Golden Rule:** *"If you can click on it, you can filter it."*

### Prepare as Filter
Same as Apply as Filter but **does not execute immediately** — adds the query to the filter bar for manual editing or combining with AND/OR before applying.

### Conversation Filter
Right-click → `Conversation Filter` → shows **all packets in the same conversation** (same IP pair + port pair). Hides everything else.

### Colourise Conversation
Similar to Conversation Filter but **highlights without hiding** other packets. Uses the existing colouring rule system.

### Apply as Column
Right-click any field in Packet Details → `Apply as Column` — adds that field as a visible column in the Packet List.  
Example: add TTL as a column to compare values across all packets at a glance.

### Follow Stream
Right-click → `Follow → TCP/HTTP/UDP Stream` — **reconstructs the full conversation** at application level in a readable dialogue box.

```
Red  = Client → Server
Blue = Server → Client
```

This is where you find plaintext credentials, HTTP responses, transferred data.  
Wireshark automatically applies a filter to show only that stream — click **X** in the filter bar to return to full view.

---

## HTTP vs HTTPS in Wireshark

This distinction is fundamental for understanding what you can and cannot read in a capture.

**HTTP (unencrypted):**
```
POST /login HTTP/1.1
Host: target.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=hunter2   ← fully readable
```

**HTTPS (TLS encrypted):**
```
TLSv1.3 Application Data
Encrypted Data: 8a3f2b19c04e...   ← unreadable without the private key
```

> As a Penetration Tester: a `.pcap` with HTTP traffic is a potential goldmine.  
> HTTPS traffic requires either the server's private key or a pre-session key log (`SSLKEYLOGFILE`) to decrypt in Wireshark.

---

## Expert Info

`Analyse → Expert Information` (or click the dot in the lower-left status bar)

Wireshark automatically flags protocol-level anomalies:

| Severity | Colour | Meaning |
|----------|--------|---------|
| Chat | 🔵 Blue | Normal workflow events |
| Note | 🩵 Cyan | Application-level error codes |
| Warn | 🟡 Yellow | Unusual error codes, potential issues |
| Error | 🔴 Red | Malformed packets, serious problems |

Common groups: **Checksum errors, Deprecated protocols, Malformed packets, Packet comments**

> Expert Info provides suggestions only — always expect false positives and false negatives.  
> It's a starting point, not a verdict.

---

## Quick Reference

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+F` | Find packet |
| `Ctrl+G` | Go to packet number |
| `Ctrl+M` | Mark/unmark packet |
| `Ctrl+Shift+N` | Next marked packet |
| `Ctrl+E` | Expert Information |

### Useful Statistics Menus

| Menu Path | Purpose |
|-----------|---------|
| `Statistics → Protocol Hierarchy` | See breakdown of all protocols in the capture |
| `Statistics → Conversations` | All IP/TCP/UDP conversations with byte counts |
| `Statistics → Capture File Properties` | File hash, comments, timing |
| `Analyse → Expert Information` | Anomaly summary |

### File Hashing (Terminal)

```bash
md5sum file.pcapng
sha256sum file.pcapng
```

---

*Notes compiled from TryHackMe — Wireshark series*  
*XENOS | [github.com/obadahamed](https://github.com/obadahamed) | [obadahamed.github.io](https://obadahamed.github.io)*
