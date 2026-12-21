# Active Directory Cybersecurity Homelab
## Splunk SIEM Monitoring and Atomic Red Team Attack Simulations 
```markdown
## Table of Contents

1. #project-overview
2. #lab-environment
3. #project-goals
4. #network-architecture
5. #security-investigations
6. #screenshots
7. #lessons-learned
8. #skills-demonstrated
9. #future-plans
```
## Project Overview

This repository documents the design, deployment, configuration, and security investigation activities of an Active Directory cybersecurity homelab.

The lab is designed to simulate an enterprise network environment where security events can be generated, collected, monitored, and investigated.

The project focuses on integrating Windows Active Directory, Splunk SIEM, Sysmon, and Atomic Red Team to develop practical cybersecurity skills.

### Key Focus Areas
  - Active Directory administration and security
  - Windows endpoint monitoring
  - Security Information and Event Management (SIEM)
  - Windows Event Log analysis
  - Sysmon telemetry collection
  - MITRE ATT&CK framework
  - Atomic Red Team attack simulations
  - Threat detection and investigation
  - Incident response
  - Security documentation and reporting
    
### Project Purpose
The purpose of this homelab is to develop hands-on experience in identifying, investigating, and understanding security events within a controlled enterprise-style environment.

The project also serves as a technical portfolio demonstrating practical cybersecurity skills relevant to SOC Analyst, Blue Team, and Cybersecurity Analyst roles.

## Lab Environment

### Virtualization Platform

- Oracle VirtualBox

### Operating Systems

| Operating System | Lab Function |
|------------------|--------------|
| Windows Server 2025 | Active Directory Domain Controller |
| Windows 10 | Domain-joined workstation |
| Kali Linux | Security testing environment |
| Ubuntu | Linux lab environment |

### Security Technologies

| Technology | Purpose |
|------------|---------|
| Active Directory | Domain authentication and administration |
| Splunk | Security event collection and analysis |
| Sysmon | Windows endpoint telemetry |
| Atomic Red Team | MITRE ATT&CK technique simulations |
| Nmap | Network discovery and service enumeration |
| Windows Event Viewer | Windows event investigation |

### Lab Configuration

- Virtualization: VirtualBox
- Network configuration: [Add actual network type]
- Active Directory domain: [Add lab domain]
- Domain Controller hostname: [Add hostname]
- Splunk server: [Add hostname and operating system]
- Log collection method: [Specify your actual configuration]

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

## Security Investigations

This section documents security investigations
conducted within the cybersecurity homelab.

The investigations focus on understanding
MITRE ATT&CK techniques, analyzing Windows
security events, and developing practical
threat detection skills.

| MITRE ATT&CK ID | Technique | Investigation |
|----------------|-----------|---------------|
| T1136.001 | Create Account: Local Account | reports/investigation-t1136-001.md |
| T1134.001 | Access Token Manipulation: Token Impersonation/Theft | reports/investigation-t1134-001.md |

### Investigation Methodology

Each investigation follows a structured process:

1. Define the security investigation objective.
2. Prepare the controlled lab environment.
3. Execute the authorized security test.
4. Collect relevant Windows security events.
5. Investigate the generated telemetry using Splunk.
6. Document findings and supporting evidence.
7. Identify detection opportunities.
8. Recommend appropriate security controls.
9. Record lessons learned.

## Network Architecture

The following diagram illustrates the virtual network architecture used in this cybersecurity homelab.

<details>
  <summery>This is the diagram showing the whole network overview</summery>
  <img src="screenshots/Network-diagram.png" alt="Screenshot">
</details>

### Architecture Overview

The lab consist of virtual amchines configured to support Active Directory administration, security monitoring, and controlled attack simulations.

The environment provides opportunities to investigate Windows security events and analyze endpoint telemetry using Splunk and Sysmon.

## Screenshots

### Active Directory Domain Controller

<details>
  <summery>This is the general information of the DC</summery>
  <img src="screenshots/AD-DS.png" alt="Screenshot">
</details>


### Kali Linux Attack Machine

<details>
  <summery>The network information of the attacking machine (kali machine)</summery>
  <img src="screenshots/Kali-Network-config.png" alt="Screenshot">
</details>

### Windows Event Logs

<details>
  <summery>These are some of the events logged in splunk</summery>
  <img src="screenshots/EventCodes.png" alt="Screenshot">
</details>

### Splunk Dashboard

<details>
  <summery>This is the splunk dashboard</summery>
  <img src="screenshots/Splunk-Dashboard.png" alt="Screenshot">
</details>

## Lessons Learned

Building and maintaining this cybersecurity homelab
has strengthened my understanding of enterprise
security operations and defensive security practices.

### Active Directory and System Administration

- Understanding Active Directory domain architecture.
- Managing Windows authentication and user accounts.
- Configuring virtual machines for security testing.
- Understanding Windows system administration.
  
### Security Monitoring and Log Analysis

- Investigating Windows Security Event Logs.
- Understanding the importance of Sysmon telemetry.
- Using Splunk to investigate security events.
- Identifying authentication and account-related activity.
- Understanding centralized security monitoring.
  
### Threat Detection and Investigation

- Understanding MITRE ATT&CK techniques.
- Learning how security events relate to attacker behavior.
- Investigating potentially suspicious system activity.
- Understanding the importance of correlating multiple events.
- Recognizing the limitations of individual event IDs.
  
### Professional Development

- Improving technical documentation.
- Developing structured investigation procedures.
- Strengthening analytical and troubleshooting skills.
- Understanding the importance of evidence-based reporting.
  
### Key Takeaway

Effective cybersecurity monitoring requires more than
collecting logs. Security analysts must understand
the environment, investigate event context, correlate
available evidence, and distinguish normal system
activity from potentially malicious behavior.

This project reinforced the importance of visibility, logging, and continuous monitoring in securing enterprise environments.

## Skills Demonstrated

- Active Directory Administration.
- Windows Security.
- Splunk configuration and how to use it.
- Log Analysis (ie using event IDs to trackdown activities on hosts.
- Network setting up Security on virtual platforms.
- Vulnerability Assessment.

## Future Plans

- Deploy Wazuh
- Deploy Microsoft Defender
- Create More Attack Simulations
- Build Detection Rules
- Threat Hunting Exercises
- Creating group policies for users and computers added to the domain.
- Use a firewall
