# Ethical Hacking Techniques to Exploit a Vulnerable Workstation

## Overview
This project demonstrates a full ethical hacking lifecycle against a vulnerable workstation in a controlled lab environment. The lab involved reconnaissance, port scanning, vulnerability assessment, exploitation, and post-exploitation validation using industry-standard tools.

## Tools Used
- Nmap / Zenmap  
- Nessus  
- Metasploit Framework  
- Kali Linux  

## Objective
The goal of this lab was to identify vulnerabilities on a target system, exploit a known weakness, and validate system compromise to better understand how attackers operate and how systems can be secured.

## Lab Environment
- **Attacker Machine:** Kali Linux  
- **Target System:** Metasploitable / Vulnerable workstation (172.30.0.55)  
- **Supporting Systems:** vWorkstation, TargetWindows02  
- **Network:** 172.30.0.0/24  

## What I Did
- Performed a subnet-wide ping scan using Nmap to identify live hosts  
- Conducted an intense Nmap scan to enumerate open ports and services on the target system  
- Ran a Nessus vulnerability scan to identify known security weaknesses  
- Analyzed vulnerability results, focusing on high and critical findings  
- Used Metasploit to identify and execute a working exploit (`vsftpd 2.3.4 backdoor`)  
- Established a remote shell session on the target system  
- Verified successful compromise using system commands (`whoami`, `ifconfig`)  

## Key Findings
- The target system exposed multiple open ports and vulnerable services  
- Nessus identified critical vulnerabilities due to outdated software  
- The `vsftpd 2.3.4` vulnerability allowed unauthenticated remote access  
- Successful exploitation resulted in root-level access to the system  
- Unpatched services significantly increase the risk of full system compromise  

## Screenshots

### Nmap Port Scan
![Nmap Scan](images/nmap-intense-scan.png)

### Nessus Vulnerability Summary
![Nessus Summary](images/nessus-scan-summary.png)

### Critical Vulnerability Identified
![Bind Shell](images/nessus-bind-shell-critical.png)

### VSFTPD Vulnerability Detection
![VSFTPD](images/nessus-vsftpd-detection.png)

### Metasploit Exploit Search
![Search](images/metasploit-exploit-search.png)

### Exploit Execution
![Exploit](images/metasploit-exploit-execution.png)

### Post-Exploitation System Info
![Post Exploit](images/post-exploitation-network-info.png)