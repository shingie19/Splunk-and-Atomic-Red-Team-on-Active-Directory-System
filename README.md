# Cybersecurity Active-Directory Homelab

## Overview

This repository documents the design, implementation, and security testing of my cybersecurity homelab.

The goal of this lab is to develop hands-on experience with:

- Active Directory
- Network Security
- Vulnerability Assessment
- Threat Detection
- Log Analysis
- Incident Response

## Lab Environment

### Virtualization
- VirtualBox
  
### Operating Systems

- Windows Server 2025
- Windows 10
- Kali Linux
- Ubuntu
  
### Security Tools

- Nmap
- Sysmon
- Splunk

## Project Goals
The primary objective of this project is to build and maintain a realistic cybersecurity homelab that simulates enterprise environments and supports hands-on learning in security operations, system administration, and threat detection.
The goals of this project are to:
- Design and deploy a secure virtualized lab environment.
- Develop practical experience with Windows Server and Active Directory administration.
- Understand network architecture, segmentation, and security principles.
- Practice network reconnaissance, vulnerability assessment, and security auditing.
- Generate and analyze security events in a controlled environment using Atomic Red Team and MITRE ATT&CK Framework .
- Collect, monitor, and investigate logs using security monitoring tools.
- Simulate real-world attack scenarios to better understand attacker techniques and defender responses.
- Build a portfolio of practical cybersecurity projects that demonstrate hands-on experience and continuous learning.
- This homelab serves as a personal learning platform for exploring both offensive and defensive cybersecurity concepts while developing skills relevant to Security Operations Center (SOC), Blue Team, System                 Administration, and Cybersecurity Analyst roles.

## Network Diagram

<details>
  <summery>Click to view screenshot</summery>
  <img src="screenshots/Network-diagram.png" alt="Screenshot">
</details>

## Screenshots

### Active Directory Domain Controller

<details>
  <summery>Click to view screenshot</summery>
  <img src="screenshots/AD-DS.png" alt="Screenshot">
</details>


### Kali Linux Attack Machine

<details>
  <summery>Click to view screenshot</summery>
  <img src="screenshots/Kali-Network-config.png" alt="Screenshot">
</details>

### Nmap Network Discovery

<details>
  <summery>Click to view screenshot</summery>
  <img src="screenshots/nmap-scan.png" alt="Screenshot">
</details>

### Windows Events Logs

<details>
  <summery>Click to view screenshot</summery>
  <img src="screenshots/EventCodes.png" alt="Screenshot">
</details>

### SIEM Dashboard

<details>
  <summery>Click to view screenshot</summery>
  <img src="screenshots/Splunk-Dashboard.png" alt="Screenshot">
</details>

## Lessons Learned

Through building and maintaining this homelab, I gained valuable hands-on experience in:

- Designing and configuring virtualized cybersecurity environments.
- Understanding Active Directory Structure, Users, Groups, and authentication process.
- Performing network reconnaissance using tools like Nmap.
- Monitoring and analyzing Windows event logs.
- Collecting, monitoring, and investigating Windows Event Logs and Sysmon telemetry.
- Investigating security events and identifying suspicious activity.
- Identifying failed, successful authentication attempts, and suspicious PowerShell activities.
- Understanding of log management and centralized monitoring in enterprise security.

This project reinforced the importance of visibility, logging, and contineous monitoring in securing enterprise environments.

## Skills Demonstrated

- Active Directory Administration
- Windows Security
- SIEM Engineering
- Log Analysis (ie using event IDs to trackdown activities on hosts.
- Network setting up Security on virtual platforms
- Vulnerability Assessment

## Future Plans

- Deploy Wazuh
- Deploy Microsoft Defender
- Create More Attack Simulations
- Build Detection Rules
- Threat Hunting Exercises
- Creating group policies for users and computers added to the domain.
- Use a firewall
