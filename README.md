\# Network Traffic Analysis Lab



\## Overview

Captured and analyzed a 45-minute live traffic session comprising 

12 distinct network flows across simulated attack scenarios in an 

isolated Active Directory lab environment. Identified anomalous 

patterns including ARP spoofing, port scanning, and unencrypted 

credential transmission. Documented findings with severity ratings 

and hardening recommendations.



\## Lab Environment

| Host | Role | IP | OS |

|------|------|----|----|

| Kali-Attacker | Attacker / Monitor | 192.168.100.30 | Kali Linux |

| DC01 | Domain Controller | 192.168.100.10 | Windows Server 2019 |

| WIN11-01 | Victim Workstation | 192.168.100.20 | Windows 11 |



\*\*Network:\*\* VirtualBox Internal Network — intnet (fully isolated)



\## Tools Used

\- \*\*Wireshark\*\* — packet capture, protocol analysis, TCP stream follow

\- \*\*Nmap\*\* — host discovery, port scanning, service/version detection  

\- \*\*Tcpdump\*\* — command-line live capture

\- \*\*Arpspoof\*\* — ARP cache poisoning for MITM simulation



\## Findings Summary

| # | Finding | Severity |

|---|---------|----------|

| 1 | ARP Cache Poisoning — MITM Attack | Critical |

| 2 | Port Scanning / Network Reconnaissance | Medium |

| 3 | Unencrypted FTP Credential Transmission | High |



\## Key Evidence

\### ARP Cache Poisoned on WIN11-01

!\[ARP Verified](screenshots/Arp\_verified.png)



\### Plaintext Password Captured in Wireshark

!\[Password Sniffing](screenshots/password\_sniffing.png)



\### Nmap Port Scan Results — DC01

!\[Port Scanning](screenshots/port\_scanning\_DC01.png)



\## Full Report

\[View PDF Report](report/Network\_Traffic\_Analysis\_Report.pdf)



\## Skills Demonstrated

`Network Security` `Packet Analysis` `Penetration Testing`

`Active Directory` `Wireshark` `Nmap` `ARP Spoofing`

`MITM Attacks` `Vulnerability Assessment` `Security Reporting`

