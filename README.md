# RootMe Penetration Test

A penetration test of the RootMe machine from the TryHackMe lab, covering reconnaissance, enumeration, initial access, and privilege escalation.

## Summary
The file upload form accepted a .phtml file that the server executed as PHP, giving a shell as www-data. A SUID bit on /usr/bin/python2.7 then allowed escalation to root.

## Findings
| ID | Finding | CVSS | Severity |
|----|---------|------|----------|
| F-01 | Insecure file upload (.phtml executed as PHP) | 9.8 | Critical |
| F-02 | SUID bit on /usr/bin/python2.7 | 7.8 | High |
| F-03 | Additional unnecessary SUID binaries | Not scored | Medium |

## Tools
Nmap, Gobuster, Netcat, Python, Kali Linux

## Report
[View the full report](RootMe-Capstone-Report.pdf)
