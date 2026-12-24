<p align="center">
  <img src="assets/banner.svg" alt="Kazaki — Network Engineering, Post-Quantum Security and Hardened SOC Automation" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Kazakio/pqc-cbom-netaudit"><img src="https://img.shields.io/badge/PQC%20%2B%20CBOM-pqc--cbom--netaudit-143760?style=for-the-badge&logo=github&logoColor=white" alt="pqc-cbom-netaudit" /></a>
  <a href="https://github.com/Kazakio/soc-shield-triage"><img src="https://img.shields.io/badge/SOC%20Defense-soc--shield--triage-0E7C86?style=for-the-badge&logo=github&logoColor=white" alt="soc-shield-triage" /></a>
  <a href="https://github.com/Kazakio/network-security-labs"><img src="https://img.shields.io/badge/Cisco%20Labs-network--security--labs-0B1F3A?style=for-the-badge&logo=github&logoColor=white" alt="network-security-labs" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit"><img src="https://img.shields.io/badge/DevSecOps-security--preflight--kit-1F2937?style=for-the-badge&logo=github&logoColor=white" alt="security-preflight-kit" /></a>
</p>

<p align="center">
  <a href="https://github.com/Kazakio/pqc-cbom-netaudit/actions/workflows/pqc-ci.yml"><img src="https://github.com/Kazakio/pqc-cbom-netaudit/actions/workflows/pqc-ci.yml/badge.svg" alt="pqc-cbom-netaudit CI" /></a>
  <a href="https://github.com/Kazakio/soc-shield-triage/actions/workflows/soc-ci.yml"><img src="https://github.com/Kazakio/soc-shield-triage/actions/workflows/soc-ci.yml/badge.svg" alt="soc-shield-triage CI" /></a>
  <a href="https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml"><img src="https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml/badge.svg" alt="network-security-labs CI" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml"><img src="https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml/badge.svg" alt="security-preflight-kit CI" /></a>
</p>

<p align="center">
  <img src="assets/architecture-strip.svg" alt="4-Stage Check Before You Act Engineering Workflow" width="100%" />
</p>

---

### 2026 Frontier Projects (Original · Zero Dependencies · Live CI)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/pqc-cbom-netaudit">
        <img src="assets/pqc-cbom-card.svg" alt="pqc-cbom-netaudit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/pqc-cbom-netaudit">pqc-cbom-netaudit</a></b>
      <br/>
      <sub>Pure-Python RFC 4253 binary <code>SSH_MSG_KEXINIT</code> parser checking <b>NIST FIPS 203 ML-KEM</b> (<code>mlkem768x25519-sha256</code>), TLS 1.3 CNSA 2.0 256-bit margin, and Cisco IKEv2/VPN crypto — exporting <b>CycloneDX 1.6 CBOM JSON</b>.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/soc-shield-triage">
        <img src="assets/soc-shield-card.svg" alt="soc-shield-triage" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/soc-shield-triage">soc-shield-triage</a></b>
      <br/>
      <sub>Log-injection-hardened SOC kill-chain correlator neutralizing <b>OWASP Agentic ASI01</b> prompt injection in telemetry, mapping multi-stage alerts to <b>MITRE ATT&amp;CK</b>, and enforcing <b>ASI02</b> protected-asset containment guardrails.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs">
        <img src="assets/netsec-tools-card.svg" alt="Cisco and Network Security Toolkit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs">network-security-labs</a></b>
      <br/>
      <sub>3 Cisco hardening labs (<a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">OSPF+MD5</a>, <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/02-vlan-router-on-a-stick">VLANs</a>, <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/03-switch-layer2-hardening">L2 Switch Security</a> audited <b>0/100 F &rarr; 100/100 A</b>) + 8 zero-dep Python troubleshooting &amp; CIS/ACL/PCAP/RFC-1035 DNS tools.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/security-preflight-kit">
        <img src="assets/preflight-kit-card.svg" alt="security-preflight-kit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/security-preflight-kit">security-preflight-kit</a></b>
      <br/>
      <sub>Zero-dep DevSecOps &amp; Windows pre-action gates: AI skill/IDPI + redacted secret sentinel, automated GitHub pre-push gate, read-only Windows host/triage scripts, and AI shell command firewall.</sub>
    </td>
  </tr>
</table>

---

### Live Tool & Engineering Catalog

| Domain | Project / Script | Stack | What It Solves |
| :--- | :--- | :---: | :--- |
| **Post-Quantum (PQC)** | [`pqc-cbom-netaudit`](https://github.com/Kazakio/pqc-cbom-netaudit) | `Python` | Raw RFC 4253 SSH ML-KEM-768 check, TLS CNSA 2.0, Cisco VPN crypto & CycloneDX 1.6 CBOM |
| **Hardened AI SOC** | [`soc-shield-triage`](https://github.com/Kazakio/soc-shield-triage) | `Python` | OWASP ASI01 log prompt-injection firewall, MITRE ATT&CK kill-chain correlator & ASI02 guard |
| **Cisco Auditing** | [`cisco_audit.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/cisco_audit.py) · [`acl_lint.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/acl_lint.py) | `Python` | Offline CIS/CCNA IOS & L2 switch auditor (SARIF + `--fix`) & ACL shadow/wildcard linter |
| **Troubleshooting** | [`net_diag.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/net_diag.py) · [`dns_probe.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/dns_probe.py) | `Python` | 60-second OSI layer-by-layer diagnoser & raw RFC 1035 UDP multi-resolver DNS hijack probe |
| **Addressing & Traffic** | [`cidr_check.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/cidr_check.py) · [`pcap_triage.py`](https://github.com/Kazakio/network-security-labs/blob/main/tools/pcap_triage.py) | `Python` | VLAN/CIDR overlap & gateway validator + `tshark` PCAP security pre-triage |
| **Windows & DevSecOps** | [`win-quick-triage.ps1`](https://github.com/Kazakio/security-preflight-kit/blob/main/scripts/win-quick-triage.ps1) · [`sentinel`](https://github.com/Kazakio/security-preflight-kit/blob/main/sentinel/src/cli.js) | `PS` / `Node` | Read-only Windows NIC/proxy/Event Log triage, IDPI & secret sentinel, pre-push gate & shell guard |

---

### Progressive Build Track

<p align="center">
  <img src="assets/roadmap-bar.svg" alt="6-Month Progressive Build Track" width="100%" />
</p>

---

### Core Stack

<p align="center">
  <img src="https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS" />
  <img src="https://img.shields.io/badge/FortiGate-EE3124?style=for-the-badge&logo=fortinet&logoColor=white" alt="FortiGate" />
  <img src="https://img.shields.io/badge/Wazuh%20SIEM-00A9E0?style=for-the-badge" alt="Wazuh SIEM" />
  <img src="https://img.shields.io/badge/NIST%20PQC%20%2F%20CBOM-143760?style=for-the-badge" alt="NIST PQC CBOM" />
  <img src="https://img.shields.io/badge/OWASP%20Agentic%20AI-8B0000?style=for-the-badge" alt="OWASP Agentic AI" />
  <img src="https://img.shields.io/badge/Wireshark%20%2F%20tshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
  <br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <a href="https://www.linkedin.com/in/kacem-zaki/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>
