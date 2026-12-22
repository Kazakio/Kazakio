<p align="center">
  <img src="assets/banner.svg" alt="Kazaki - Network Engineering and Cybersecurity" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3500&pause=900&color=1BA0D7&center=true&vCenter=true&width=640&lines=Cisco+Routing+%7C+Switching+%7C+Layer+2+%26+IOS+Hardening;Automated+Pre-Action+Security+Checks+%26+CI+Gates;SOC+%2F+Blue+Team+%2B+Red+Team+Fundamentals" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://github.com/Kazakio/network-security-labs"><img src="https://img.shields.io/badge/Repo-network--security--labs-24292F?style=flat-square&logo=github&logoColor=white" alt="network-security-labs" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit"><img src="https://img.shields.io/badge/Repo-security--preflight--kit-0E7C86?style=flat-square&logo=github&logoColor=white" alt="security-preflight-kit" /></a>
  <a href="https://www.linkedin.com/in/kacem-zaki/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/CCNA-in%20progress-1BA0D7?style=flat-square&logo=cisco&logoColor=white" alt="CCNA in progress" />
</p>

<p align="center">
  <a href="https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml"><img src="https://github.com/Kazakio/network-security-labs/actions/workflows/security-gate.yml/badge.svg" alt="network-security-labs Security Gate" /></a>
  <a href="https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml"><img src="https://github.com/Kazakio/security-preflight-kit/actions/workflows/security-ci.yml/badge.svg" alt="security-preflight-kit Security CI" /></a>
</p>

---

### What I build

Hands-on Cisco networking & hardening labs paired with **zero-dependency security verification scripts** enforced automatically via GitHub Actions CI. Every project is documented with architecture, configs, before/after audits, and automated tests.

---

### Featured security & automation tools

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/blob/main/docs/security-checks.md">
        <img src="assets/netsec-tools-card.svg" alt="Pre-Action Network Security Auditors" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/tools">Pre-Action Cisco &amp; Network Security Toolkit</a></b>
      <br/>
      <sub>Zero-dep Python auditors: <code>cisco_audit.py</code> (CIS/CCNA + SARIF), <code>acl_lint.py</code> (shadow/wildcard lint), <code>pcap_triage.py</code> (<code>tshark</code>), <code>net_preflight.py</code> (scope/SSH/TLS), and <code>vlsm.py</code>.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/security-preflight-kit">
        <img src="assets/preflight-kit-card.svg" alt="security-preflight-kit" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/security-preflight-kit">security-preflight-kit</a></b>
      <br/>
      <sub>Zero-dep DevSecOps &amp; AI security gates: IDPI + redacted secret sentinel, PowerShell pre-push GitHub gate, read-only Windows host/firewall auditor, and AI shell command guard.</sub>
    </td>
  </tr>
</table>

### Featured Cisco networking & hardening labs

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/03-switch-layer2-hardening">
        <img src="assets/lab03-card.svg" alt="Lab 03 Switch Layer 2 Hardening" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/03-switch-layer2-hardening">03 - Layer 2 switch security &amp; hardening</a></b>
      <br/>
      <sub>Port Security, DHCP Snooping, Dynamic ARP Inspection (DAI), BPDU Guard, DTP disabled, Native VLAN 99, blackhole VLAN 999, SSHv2 + VTY ACL (<b>0/100 F &rarr; 100/100 A in CI</b>).</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">
        <img src="assets/lab01-card.png" alt="Two-site OSPF topology" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/01-two-site-ospf">01 - Two-site OSPF + router hardening</a></b>
      <br/>
      <sub>VLSM addressing, OSPF area 0 with MD5 auth, SSHv2, management ACL, login protection. Verified with captured <code>show</code> output and CI audit (<b>0/100 F &rarr; 100/100 A</b>).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/02-vlan-router-on-a-stick">
        <img src="assets/lab02-card.png" alt="VLAN router-on-a-stick topology" width="100%" />
      </a>
      <br/>
      <b><a href="https://github.com/Kazakio/network-security-labs/tree/main/labs/02-vlan-router-on-a-stick">02 - VLANs + router-on-a-stick + DHCP</a></b>
      <br/>
      <sub>VLAN segmentation, 802.1Q trunking, inter-VLAN routing on one router, DHCP pool per VLAN.</sub>
    </td>
    <td width="50%" valign="middle" align="center">
      <b>Next labs on the roadmap</b>
      <br/><br/>
      <sub>Extended ACLs &amp; DMZ filtering &middot; NAT / PAT &middot; Multi-area OSPF &middot; GRE over IPsec VPN &middot; Wazuh / Sigma detection lab</sub>
      <br/><br/>
      <a href="https://github.com/Kazakio/network-security-labs"><b>Browse all labs &amp; tools &rarr;</b></a>
    </td>
  </tr>
</table>

---

### Tech stack

**Networking**
<br/>
<img src="https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS" />
<img src="https://img.shields.io/badge/Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white" alt="Packet Tracer" />
<img src="https://img.shields.io/badge/OSPF-0B1F3A?style=for-the-badge" alt="OSPF" />
<img src="https://img.shields.io/badge/VLANs%20%2F%20802.1Q-0B1F3A?style=for-the-badge" alt="VLANs" />
<img src="https://img.shields.io/badge/Subnetting%20%2F%20VLSM-0B1F3A?style=for-the-badge" alt="Subnetting" />
<img src="https://img.shields.io/badge/FortiGate-EE3124?style=for-the-badge&logo=fortinet&logoColor=white" alt="FortiGate" />

**Security & Auditing**
<br/>
<img src="https://img.shields.io/badge/Wireshark%20%2F%20tshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
<img src="https://img.shields.io/badge/Wazuh%20SIEM-00A9E0?style=for-the-badge" alt="Wazuh SIEM" />
<img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux" />
<img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap" />
<img src="https://img.shields.io/badge/Hardening%20%2F%20ACLs-8B0000?style=for-the-badge" alt="Hardening and ACLs" />
<img src="https://img.shields.io/badge/Gitleaks%20%2F%20Bandit-1F2937?style=for-the-badge" alt="Gitleaks and Bandit" />

**Systems, Scripting & CI**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
