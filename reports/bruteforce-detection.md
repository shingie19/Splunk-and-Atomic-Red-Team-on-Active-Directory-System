# Security Investigation: T1110.001

## MITRE ATT&CK Technique

- Technique ID: T1110.001
- Technique Name: Brute Force: Password Guessing
- Testing Tool: Crowbar
- Framework: MITRE ATT&CK
  
## 1. Investigation Objective

Investigate password-guessing activity generated
using Crowbar within a controlled cybersecurity
homelab environment.

The investigation aims to determine whether
repeated authentication attempts can be
identified through security logs and Splunk.

## 2. Lab Environment

The investigation was conducted within a controlled
cybersecurity homelab environment to examine
password-guessing activity generated using Crowbar.

### Lab Configuration

| Component | Configuration |
|---|---|
| Virtualization Platform | VirtualBox |
| Attack Machine | Kali Linux |
| Attack Tool | Crowbar |
| Target Machine | [Enter target hostname] |
| Target Operating System | [Enter operating system] |
| Target Service | [RDP / SSH / Other] |
| Target IP Address | [Enter lab IP] |
| Attack Machine IP Address | [Enter Kali IP] |
| Target Account | [Enter test username] |
| Active Directory Domain | BlueStone (if applicable) |
| SIEM Platform | Splunk |
| Log Collection | [Windows Event Logs / Linux authentication logs] |
| Test Date | [Enter actual date] |

### Environment Description

The lab consists of a Kali Linux machine used
to generate controlled password-guessing attempts
against an authorized target system.

The target system is monitored using Splunk
to investigate authentication activity and
identify repeated failed login attempts.

The investigation aims to determine whether
authentication failures, source information,
and potential successful logins can be
identified through collected security telemetry.
  
## 3. Test Execution

### 3.1 Test Information

| Field | Details |
|---|---|
| MITRE ATT&CK Technique | T1110.001 - Brute Force: Password Guessing |
| Testing Tool | Crowbar |
| Attack Machine | Kali Linux |
| Target Machine | [Enter target hostname] |
| Target Service | [RDP / SSH / Other] |
| Target Account | [Enter test username] |
| Test Date | [Enter date] |
| Test Start Time | [Enter time and timezone] |
| Test End Time | [Enter time and timezone] |
| Password List | [Enter filename only] |
| Password List Size | [Enter number of entries] |
| Test Result | [Successful / Failed / Partial] |

### 3.2 Execution Procedure

1. Prepared the Kali Linux attack machine.
2. Confirmed that the authorized target service
   was available within the homelab.
3. Prepared a controlled password list for testing.
4. Executed Crowbar against the designated test account.
5. Monitored the authentication attempts generated
   during the test.
6. Recorded the Crowbar execution results.
7. Examined authentication logs on the target machine.
8. Investigated relevant security events using Splunk.
9. Collected screenshots and supporting evidence.
    
### 3.3 Crowbar Execution Command
Record the exact command used during testing.

```bash
[Enter the Crowbar command you actually executed]
```

### 3.4 Test Outcome

[Describe what actually happened during execution.]

Record:
- Whether Crowbar completed successfully.
- Whether authentication attempts reached the target.
- Whether failed authentication events were generated.
- Whether any authentication attempt succeeded.
- Whether Splunk collected the relevant events.
- Any errors or limitations encountered.
  
## 4. Expected Security Events

[Document events relevant to the targeted service.]

## 5. Splunk Investigation

[Add actual searches and findings.]

## 6. Investigation Findings

[Document actual observations.]

## 7. Evidence

[Add screenshots.]

## 8. Detection Recommendations

## 9. Lessons Learned

## 10. Investigation Conclusion
