<p align="center">
  <img src="assets/banner.svg" alt="Kazaki — Network Engineering, Cybersecurity and Pre-Action Security Automation" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Kazakio/network-security-labs"><img src="https://img.shields.io/badge/Repo-network--security--labs-0B1F3A?style=for-the-badge&logo=github&logoColor=white" alt="network-security-labs" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit"><img src="https://img.shields.io/badge/Repo-security--preflight--kit-0E7C86?style=for-the-badge&logo=github&logoColor=white" alt="security-preflight-kit" /></a>
  <a href="https://www.linkedin.com/in/kacem-zaki/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<p align="center">
  <a href="https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml"><img src="https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml/badge.svg" alt="network-security-labs Security Gate" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml"><img src="https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml/badge.svg" alt="security-preflight-kit Security CI" /></a>
  <img src="https://img.shields.io/badge/Zero--Dep%20Tools-13-1BA0D7?style=flat-square" alt="13 Zero-Dep Tools" />
  <img src="https://img.shields.io/badge/Cisco%20Labs-3%20Verified-34D399?style=flat-square" alt="3 Cisco Labs Verified" />
  <img src="https://img.shields.io/badge/Unit%20Tests-24%20Passing-34D399?style=flat-square" alt="24 Unit Tests Passing" />
</p>

<p align="center">
  <img src="assets/architecture-strip.svg" alt="4-Stage Check Before You Act Engineering Workflow" width="100%" />
</p>

---

### Flagship Repositories & Hardening Labs

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/blob/main/docs/security-checks.md">
        <img src="assets/netsec-tools-card.svg" alt="Cisco and Network Security Toolkit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/tools">Cisco &amp; Network Pre-Action Security Toolkit</a></b>
      <br/>
      <sub>8 zero-dependency Python 3 CLIs for everyday troubleshooting and CIS/CCNA config auditing — covered by 17 unit tests, Bandit SAST, and Gitleaks CI.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/security-preflight-kit">
        <img src="assets/preflight-kit-card.svg" alt="security-preflight-kit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/security-preflight-kit">security-preflight-kit</a></b>
      <br/>
      <sub>Zero-dep DevSecOps &amp; Windows triage suite: AI skill/IDPI + secret sentinel, automated GitHub pre-push gate, read-only Windows host/triage scripts, and AI shell firewall.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/03-switch-layer2-hardening">
        <img src="assets/lab03-card.svg" alt="Lab 03 Switch Layer 2 Hardening" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/03-switch-layer2-hardening">Lab 03 — Layer 2 Switch Security &amp; Hardening</a></b>
      <br/>
      <sub>Port Security, DHCP Snooping, Dynamic ARP Inspection (DAI), BPDU Guard, DTP off, Native VLAN 99, blackhole VLAN 999, SSHv2 + VTY ACL — audited <b>0/100 F &rarr; 100/100 A</b> in CI.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">
        <img src="assets/lab01-card.png" alt="Lab 01 Two-site OSPF + Hardening" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">Lab 01 — Two-Site OSPF + Hardening</a> &amp; <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/02-vlan-router-on-a-stick">Lab 02 — VLANs</a></b>
      <br/>
      <sub>VLSM addressing, OSPF area 0 with MD5 auth, SSHv2, management ACL, <code>login block-for</code> (<b>0/100 F &rarr; 100/100 A</b>), plus 802.1Q inter-VLAN routing &amp; DHCP.</sub>
    </td>
  </tr>
</table>

---

### Live Tool & Script Catalog

| Category | Tool | Stack | Purpose |
| :--- | :--- | :---: | :--- |
| **Troubleshooting** | [`net_diag.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/net_diag.py) | `Python` | First-60-seconds OSI layer-by-layer diagnostics & root-cause verdict |
| **Troubleshooting** | [`dns_probe.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/dns_probe.py) | `Python` | Raw RFC 1035 UDP multi-resolver DNS consistency & hijack checker |
| **Troubleshooting** | [`win-quick-triage.ps1`](https://github.com/Kazakio/security-preflight-kit/blob/main/scripts/win-quick-triage.ps1) | `PowerShell` | Read-only Windows NIC/APIPA, proxy hijack, `hosts` & System log triage |
| **Addressing** | [`cidr_check.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/cidr_check.py) · [`vlsm.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/vlsm.py) | `Python` | VLSM planner + VLAN/CIDR overlap, gateway & capacity validator |
| **Cisco Auditing** | [`cisco_audit.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/cisco_audit.py) · [`acl_lint.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/acl_lint.py) | `Python` | Offline CIS/CCNA IOS & L2 switch auditor (SARIF + `--fix`) & ACL linter |
| **Traffic & Crypto** | [`pcap_triage.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/pcap_triage.py) · [`net_preflight.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/net_preflight.py) | `Python` | `tshark` PCAP pre-triage & scope-guarded SSHv2 / TLS / port pre-flight |
| **DevSecOps Gates** | [`sentinel`](https://github.com/Kazakio/security-preflight-kit/blob/main/sentinel/src/cli.js) · [`pre-push-gate.ps1`](https://github.com/Kazakio/security-preflight-kit/blob/main/scripts/pre-push-gate.ps1) | `Node` / `PS` | IDPI & redacted secret scanner + gated GitHub sync before every push |
| **Host & Agent Guard** | [`win-net-audit.ps1`](https://github.com/Kazakio/security-preflight-kit/blob/main/scripts/win-net-audit.ps1) · [`safety-guard.cjs`](https://github.com/Kazakio/security-preflight-kit/blob/main/hooks/safety-guard.cjs) | `PS` / `Node` | Read-only Windows Firewall/port/SMBv1 check & AI shell command firewall |

---

### Progressive Build Track

<p align="center">
  <img src="assets/roadmap-bar.svg" alt="6-Month Progressive Build Track — Month 1 Complete" width="100%" />
</p>

---

### Core Stack

<p align="center">
  <img src="https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS" />
  <img src="https://img.shields.io/badge/FortiGate-EE3124?style=for-the-badge&logo=fortinet&logoColor=white" alt="FortiGate" />
  <img src="https://img.shields.io/badge/Wazuh%20SIEM-00A9E0?style=for-the-badge" alt="Wazuh SIEM" />
  <img src="https://img.shields.io/badge/Wireshark%20%2F%20tshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap" />
  <br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>
