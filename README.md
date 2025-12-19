# Cybersecurity Career Roadmaps  

Cybersecurity offers diverse specializations. Below are separate sequential learning roadmaps for three popular paths: **SOC Analyst** (defensive, monitoring-focused), **Penetration Tester** (offensive, ethical hacking-focused), and **Cybersecurity Engineer** (design and implementation-focused).

All paths start with shared foundations. Estimated time assumes 10–20 hours/week. Focus on **70% hands-on practice** (labs like TryHackMe, HackTheBox, LetsDefend).

**Common Foundations (Complete first for any path, 3–6 months)**
### 1. IT Basics (2–4 weeks)
- Operating Systems: Windows & Linux basics (commands, file systems)
- Computer hardware & troubleshooting
- **Practice**: Set up virtual machines (VirtualBox/VMware)

### 2. Networking Fundamentals (4–6 weeks)
- TCP/IP, OSI model, subnets, DNS, DHCP
- Protocols: HTTP, HTTPS, FTP, SMTP
- Wireshark for packet analysis
- **Practice**: Build home lab network

### 3. Cybersecurity Basics (4 weeks)
- Threats, vulnerabilities, exploits
- CIA triad, risk management
- Basic cryptography
- **Cert**: CompTIA Security+ (entry-level must-have)

### 4. Programming Basics (4–6 weeks)
- Python (recommended) or Bash/PowerShell
- Scripting for automation
- **Practice**: Simple scripts for log parsing or scanning

## Roadmap 1: SOC Analyst (Security Operations Center)
Focus: Monitoring, detection, incident response. Entry-level blue team role.

**Total time**: 6–12 months

### 5. Security Tools & Logging (4 weeks)
- Firewalls, IDS/IPS, antivirus
- Log analysis basics
- **Practice**: Analyze sample logs

### 6. SIEM Tools (6–8 weeks)
- Splunk, ELK Stack (Elasticsearch, Logstash, Kibana), QRadar
- Querying, dashboards, alerts
- **Practice**: Build home SIEM lab

### 7. Threat Detection & MITRE ATT&CK (4 weeks)
- Indicators of Compromise (IoCs)
- MITRE ATT&CK framework
- Threat hunting basics

### 8. Incident Response (4–6 weeks)
- NIST incident response lifecycle
- Tools: Volatility basics for memory forensics
- **Practice**: Simulate incidents in labs (LetsDefend, TryHackMe SOC paths)

### 9. Advanced Topics (Ongoing)
- Endpoint Detection & Response (EDR)
- Threat intelligence
- **Certs**: CompTIA CySA+, GIAC GSEC, Certified SOC Analyst (CSA)

### 10. Job Prep
- Build portfolio: Detection rules, incident reports
- Platforms: TryHackMe SOC Level 1/2, Rangeforce
- Roles: Tier 1 → Tier 2 Analyst → Threat Hunter

## Roadmap 2: Penetration Tester (Ethical Hacker)
Focus: Offensive security, finding/exploiting vulnerabilities.

**Total time**: 9–18 months (more hands-on intensive)

### 5. Reconnaissance & Scanning (4–6 weeks)
- OSINT, Google dorking
- Nmap, Masscan
- **Practice**: Scan vulnerable machines (TryHackMe)

### 6. Vulnerability Assessment (4 weeks)
- Nessus, OpenVAS
- Web vulns: OWASP Top 10 (SQLi, XSS, etc.)

### 7. Exploitation Tools (6–8 weeks)
- Metasploit, Burp Suite
- Exploit-DB, manual exploitation
- **Practice**: HackTheBox starting boxes, PortSwigger Web Academy

### 8. Web & Network Pentesting (6–8 weeks)
- Burp Suite advanced (intruder, repeater)
- Wireless testing basics
- **Practice**: HTB machines, VulnHub

### 9. Post-Exploitation & Reporting (4 weeks)
- Privilege escalation (Linux/Windows)
- Professional report writing
- **Practice**: Full pentest simulations

### 10. Advanced/Red Team (Ongoing)
- Active Directory attacks
- Cloud pentesting (AWS/Azure)
- **Certs**: CEH → CompTIA PenTest+ → OSCP (gold standard) → OSWE/OSEP

### 11. Job Prep
- Portfolio: GitHub with scripts, detailed reports
- Bug bounty (HackerOne/Bugcrowd) for experience
- Roles: Junior Pentester → Red Teamer

## Roadmap 3: Cybersecurity Engineer
Focus: Building/securing systems, architecture, implementation.

**Total time**: 8–15 months

### 5. Secure System Design (4 weeks)
- Secure SDLC
- Identity & Access Management (IAM)

### 6. Cloud Security (6–8 weeks)
- AWS/Azure/GCP security basics
- Containers (Docker), Kubernetes security
- **Practice**: Free tier labs

### 7. Network Security Engineering (4–6 weeks)
- Firewalls (Palo Alto, Cisco), VPNs
- Zero Trust architecture

### 8. Application Security (4 weeks)
- Secure coding practices
- DevSecOps tools (SAST/DAST)

### 9. Advanced Engineering (Ongoing)
- Encryption implementation
- Security automation/scripting
- **Certs**: CompTIA Security+ → CCSP (cloud) → CISSP (advanced) → AWS/Azure Security Specialty

### 10. Job Prep
- Projects: Secure infrastructure builds on cloud
- Roles: Security Engineer → Architect → Cloud Security Engineer

## General Tips for All Paths
- **Labs/Platforms**: TryHackMe, HackTheBox, LetsDefend, Rangeforce, OverTheWire
- **Certifications Priority**: Security+ (entry) → Specialized (CySA+/PenTest+/CEH) → Advanced (CISSP/OSCP)
- **Portfolio**: Essential—GitHub with labs, reports, home labs
- **Communities**: Reddit (r/netsec, r/cybersecurity), Discord groups, Ministry of Testing equivalent for cyber
- **Job Search**: Entry roles often require certs + labs; internships/bug bounties help
- Stay updated: Threats evolve—follow Krebs on Security, Dark Reading

Choose based on interest: Defensive (SOC), Offensive (Pentesting), or Building (Engineering). Many overlap—start with foundations! Good luck 🚀
