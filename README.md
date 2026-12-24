<p align="center">
  <img src="assets/banner.svg" alt="Kazaki — Network Engineering and Security Tooling" width="100%" />
</p>

Hey, I'm **Kazaki**. I build small, zero-dependency Python, PowerShell, and Node.js tools for networking, protocol inspection, firewall auditing, and defensive security. Most of what's here started as something I needed to verify in a lab or on my own machine without spinning up a heavy enterprise stack.

---

### Featured Projects

| Repo | What it does | CI |
| :--- | :--- | :---: |
| **[`netpath-diff`](https://github.com/Kazakio/netpath-diff)** | Offline multi-hop reachability tracer and before/after diff for Cisco IOS and FortiGate configs. Catches newly exposed lateral paths before you apply a firewall change. | [![CI](https://github.com/Kazakio/netpath-diff/actions/workflows/ci.yml/badge.svg)](https://github.com/Kazakio/netpath-diff/actions/workflows/ci.yml) |
| **[`ja4-beacon`](https://github.com/Kazakio/ja4-beacon)** | Pure-Python binary `.pcap` parser (no scapy/tshark) that extracts raw TLS ClientHello bytes, computes FoxIO JA4 fingerprints, and scores periodic encrypted C2 beacons. | [![CI](https://github.com/Kazakio/ja4-beacon/actions/workflows/ci.yml/badge.svg)](https://github.com/Kazakio/ja4-beacon/actions/workflows/ci.yml) |
| **[`mcp-guard`](https://github.com/Kazakio/mcp-guard)** | Local stdio JSON-RPC firewall proxy for MCP servers. Pins tool schemas against silent rug-pulls, blocks leaked tokens/paths in tool calls, and strips prompt injection from responses. | [![CI](https://github.com/Kazakio/mcp-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Kazakio/mcp-guard/actions/workflows/ci.yml) |
| **[`tunnel-audit`](https://github.com/Kazakio/tunnel-audit)** | Read-only Windows & Linux VPN split-tunnel verifier using live LPM routing and DNS tables to catch IPv6 bypasses, DNS leaks, and tunnel MTU issues. | [![CI](https://github.com/Kazakio/tunnel-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Kazakio/tunnel-audit/actions/workflows/ci.yml) |
| **[`pqc-cbom-netaudit`](https://github.com/Kazakio/pqc-cbom-netaudit)** | Raw RFC 4253 `SSH_MSG_KEXINIT` parser checking ML-KEM post-quantum KEX (`mlkem768x25519-sha256`), TLS 1.3 cipher margin, and Cisco VPN configs with CycloneDX 1.6 CBOM export. | [![CI](https://github.com/Kazakio/pqc-cbom-netaudit/actions/workflows/pqc-ci.yml/badge.svg)](https://github.com/Kazakio/pqc-cbom-netaudit/actions/workflows/pqc-ci.yml) |
| **[`soc-shield-triage`](https://github.com/Kazakio/soc-shield-triage)** | Correlates noisy firewall/SIEM JSONL alerts into MITRE ATT&CK chains while stripping log-based prompt injection and blocking auto-ban rules from touching core gateways or the SIEM. | [![CI](https://github.com/Kazakio/soc-shield-triage/actions/workflows/soc-ci.yml/badge.svg)](https://github.com/Kazakio/soc-shield-triage/actions/workflows/soc-ci.yml) |
| **[`network-security-labs`](https://github.com/Kazakio/network-security-labs)** | Cisco Packet Tracer routing/switching hardening labs (OSPF, VLANs, L2 switch security) + 8 Python pre-change scripts (`cisco_audit.py`, `acl_lint.py`, `cidr_check.py`, `dns_probe.py`, `net_diag.py`, `pcap_triage.py`). | [![CI](https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml/badge.svg)](https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml) |
| **[`security-preflight-kit`](https://github.com/Kazakio/security-preflight-kit)** | Pre-push secret & markdown IDPI scanner, read-only Windows host triage scripts, and a local shell command guard hook. | [![CI](https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml/badge.svg)](https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml) |

---

### What I usually work with

- **Networking & Firewalls:** Cisco IOS, FortiGate, OSPF, VLANs/802.1Q, ACLs, Wireshark / raw `.pcap`, DNS (RFC 1035), IPv4/IPv6 routing
- **Security:** TLS/SSH wire protocols (JA4, RFC 4253, PQC/CBOM), SIEM/SOC correlation (Wazuh, MITRE ATT&CK), MCP/agent security, pre-commit secret & SAST gates
- **Languages & OS:** Python (mostly stdlib), PowerShell, Node.js, Linux, Windows, GitHub Actions

<p>
  <a href="https://www.linkedin.com/in/kacem-zaki/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>
