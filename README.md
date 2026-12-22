<p align="center">
  <img src="assets/banner.svg" alt="Kazaki - Network Engineering and Cybersecurity" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3500&pause=900&color=1BA0D7&center=true&vCenter=true&width=640&lines=CCNA+candidate+%7C+Network+%26+Security+Automation;Routing+%7C+Switching+%7C+Cisco+Hardening+%7C+Pre-Flight+Audits;Blue+team+%2B+red+team+fundamentals" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kacem-zaki/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Kazakio/network-security-labs"><img src="https://img.shields.io/badge/Labs-network--security--labs-24292F?style=flat-square&logo=github&logoColor=white" alt="network-security-labs" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit"><img src="https://img.shields.io/badge/Tools-security--preflight--kit-0E7C86?style=flat-square&logo=github&logoColor=white" alt="security-preflight-kit" /></a>
  <img src="https://img.shields.io/badge/CCNA-in%20progress-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="CCNA in progress" />
</p>

---

### About me

Networking and cybersecurity student building production-style Cisco topologies and **automated pre-action security checks**. Every lab and tool is documented and verified the way it would be handed over on a real network/security team: topology, VLSM addressing, configs, before/after hardening audits, unit tests, and GitHub Actions security gates.

- Working toward **Cisco CCNA 200-301**
- Focused on **network security & NetDevOps**: Cisco IOS hardening, switch security, ACL verification, PCAP triage, and CI-enforced pre-flight checks
- Interested in both **defensive (SOC / blue team / SecOps)** and **offensive (pentest / red team)** paths

### Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">
        <img src="assets/lab01-card.png" alt="Two-site OSPF topology" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">Two-site OSPF + router hardening</a></b>
      <br/>
      <sub>VLSM addressing, OSPF area 0 with MD5 auth, SSHv2, management ACL, login protection. Verified with captured <code>show</code> output and automated audit (<b>0/100 F &rarr; 100/100 A</b>).</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/02-vlan-router-on-a-stick">
        <img src="assets/lab02-card.png" alt="VLAN router-on-a-stick topology" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/02-vlan-router-on-a-stick">VLANs + router-on-a-stick + DHCP</a></b>
      <br/>
      <sub>VLAN segmentation, 802.1Q trunking, inter-VLAN routing on one router, DHCP pool per VLAN.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/blob/main/docs/security-checks.md">
        <img src="assets/netsec-tools-card.svg" alt="Pre-Action Network Security Auditors" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/tools">Pre-Action Cisco &amp; Network Security Toolkit</a></b>
      <br/>
      <sub>Zero-dep Python auditors: <code>cisco_audit.py</code> (CIS/CCNA + SARIF), <code>acl_lint.py</code> (shadow/mask lint), <code>pcap_triage.py</code> (<code>tshark</code>), and <code>net_preflight.py</code> (scope/SSH/TLS). CI-enforced.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/security-preflight-kit">
        <img src="assets/preflight-kit-card.svg" alt="security-preflight-kit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/security-preflight-kit">security-preflight-kit</a></b>
      <br/>
      <sub>Zero-dep DevSecOps &amp; AI security gates: IDPI + redacted secret sentinel, PowerShell pre-push GitHub gate, read-only Windows host/firewall auditor, and AI shell command firewall.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/Kazakio/network-security-labs"><b>Browse network-security-labs &rarr;</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/Kazakio/security-preflight-kit"><b>Browse security-preflight-kit &rarr;</b></a>
</p>

### Tech stack

**Networking & Verification**
<br/>
<img src="https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS" />
<img src="https://img.shields.io/badge/Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white" alt="Packet Tracer" />
<img src="https://img.shields.io/badge/OSPF-0B1F3A?style=for-the-badge" alt="OSPF" />
<img src="https://img.shields.io/badge/VLANs%20%2F%20802.1Q-0B1F3A?style=for-the-badge" alt="VLANs" />
<img src="https://img.shields.io/badge/Subnetting%20%2F%20VLSM-0B1F3A?style=for-the-badge" alt="Subnetting" />
<img src="https://img.shields.io/badge/CIS%20Config%20Auditing-0E3B5C?style=for-the-badge" alt="CIS Config Auditing" />

**Security & Blue/Red Tooling**
<br/>
<img src="https://img.shields.io/badge/Wireshark%20%2F%20tshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark and tshark" />
<img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux" />
<img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap" />
<img src="https://img.shields.io/badge/Hardening%20%2F%20ACLs-8B0000?style=for-the-badge" alt="Hardening and ACLs" />
<img src="https://img.shields.io/badge/DevSecOps%20%2F%20Gitleaks-1F2937?style=for-the-badge" alt="DevSecOps" />

**Systems, Automation & CI**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />

### Certification roadmap

| Status | Certification |
|:------:|---------------|
| In progress | Cisco CCNA 200-301 |
| Planned | CompTIA Security+ |
| Planned | eJPT / CompTIA PenTest+ |

### Currently building & learning

Switch security (port security, DHCP snooping, DAI, BPDU guard) &middot; NetDevOps pre-change verification (`Batfish`, `ciscoconfparse2`, `pyATS`) &middot; Extended ACLs &middot; NAT/PAT &middot; Wireshark / `tshark` traffic analysis

---

<p align="center">
  <sub>Open to internships and junior roles in networking, network security, and SecOps.</sub>
</p>
