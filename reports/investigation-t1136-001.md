# Security Investigation: T1136.001

## MITRE ATT&CK Technique

- Technique ID: T1136.001
- Technique Name: Create Account: Local Account
- Tactic: Persistence
- Framework: MITRE ATT&CK

## 1. Investigation Objective

Investigate local account creation activity
within the Windows lab environment.

The objective is to understand how account
creation events appear in Windows security logs
and how they can be investigated using Splunk.

## 2. Lab Environment

- Operating System: Windows 10 machine
- SIEM: Splunk
- Monitoring: Windows Security Event Logs
- Testing Framework: Atomic Red Team

## 3. Test Execution

Document the Atomic Red Team test executed.

Include:

- Test name
- Test identifier
- Execution date
- Target machine
- Execution procedure
- Test result

## 4. Expected Security Events

Windows Security Event ID 4720 indicates
that a user account was created.

The investigation examines whether this event
was generated and collected during testing.

Also search for the account name which is NewLocalUser.

## 5. Splunk Investigation

Example search:

```spl
index=* EventCode=4720

```
## 6. Investigation Findings

### 6.1 Investigation Summary

This investigation focused on identifying local account creation activity associated with MITRE ATT&CK technique T1136.001.

Windows Security Event Logs were examined to determine whether account creation activity was recorded.

Splunk was used to investigate whether the relevant security events were successfully collected and indexed.

### 6.2 Investigation Details

| Field | Observation |
|-------|-------------|
| Investigation Date | 10/12/26 |
| Hostname | Target-PC |
| Operating System | Windows 10  |
| MITRE ATT&CK Technique | T1136.001 |
| Test Framework | Atomic Red Team |
| Event Timestamp | 12:33 (UTC+02:00) |
| Security Event ID | 4720 |
| Account Created | NewLocalUser |
| Account Responsible | Kali |
| Splunk Log Collection | Confirmed |
| Investigation Outcome | [Enter actual findings] |

### 6.3 Windows Security Event Analysis

The following security events were investigated:

- Event ID 4720: Indicates that a user account was created.
- Event ID 4624: Indicates a successful logon.
- Event ID 4672: Indicates that special privileges were assigned to a new logon.
  
### Observations

- Event ID 4720: Observed
- Event ID 4624: Observed
- Event ID 4672: Observed
  
### Analysis

[Explain which events occurred, their timestamps,
and how they relate to the account creation test.]

### 6.4 Splunk Investigation Results

#### Search Query

```spl
index=* EventCode=4720
```

#### Findings

- Search time range: [Enter time range]
- Events returned: [Enter number]
- Source hostname: [Enter hostname]
- Account identified: [Enter account]
- Log collection status: Confirmed 
  
#### Analysis

[Explain what appeared in Splunk and whether
the results matched the Windows Event Viewer findings.]

### 6.5 Supporting Evidence

#### Evidence 1: Windows Event Viewer 

![Windows Event Viewer showing account creation](../screenshots/event-4720.png)

#### Evidence 2: Splunk Investigation

![Splunk search results](.../screenshots/splunk-4720.png)

### 6.6 Findings Conclusion

The investigation examined Windows account creation
activity associated with MITRE ATT&CK T1136.001.

The investigation findings were:

- Account creation activity: Confirmed 
- Windows Security Event 4720: Observed
- Splunk event collection: Confirmed 
- Security monitoring gaps: [Describe any identified gaps]
  
These findings provide insight into the visibility
of account creation activity within the homelab
and highlight opportunities for improving security monitoring.

## 7. Evidence

[insert actual investigation screenshots]

## 8. Detection Recommendations

<ul>
  <li>Monitor unexpected local account creation.</li>
  <li>Investigate account creation outside approved procedures.</li>
  <li>Correlate account creation with other suspicious activity.</li>
  <li>Review account privileges and athorization.</li>
</ul>

## 9. Lessons Learned 
[explain what you observed and learned.]

## 10. Investigation Conclusion






