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

### Test Information

| Field | Details |
|---|---|
| MITRE ATT&CK Technique | T1136.001 |
| Testing Framework | Atomic Red Team |
| Target Machine | Target-PC |
| Operating System | Windows 10 |
| Test Date | 10/12/26 |
| Test Account | NewLocalUser |
| Test Name | Create a new user in powershell |
| Test Identifier | bc8be0ac-475c-4fbf-9b1d-9fffd77afbde |
| Test Result | Local account creation observed; Event ID 4720 identified |

### Execution Procedure

1. Prepared the Windows 10 virtual machine(Target-PC)for security testing.
2. Executed the Atomic Red Team test "Create a new user in PowerShell" to simulate the creation of a local Windows user account named NewLocalUser.
3. Investigated the creation of the local user account named NewLocalUser.
4. Opened Windows Event Viewer and examined Windows Security Logs for Event ID 4720.
5. Identified Event ID 4720 associated with the creation of NewLocalUser.
6. Examined additional security events, including Events IDs 4624 and 4672.
7. Accessed Splunk and searched for Windows Security Event ID 4720.
8. Confirmed that relevant account creation telemetry was available in Splunk.
9. Record the investigation findings and supporting evidence for documentation and further analysis.

### Test Outcome

The investigation identified local account
creation activity on the Windows 10 machine
(Target-PC).

Windows Security Event ID 4720 was observed
and associated with the account NewLocalUser.
The corresponding security telemetry was
also identified within Splunk.

Additional security events, including
Event IDs 4624 and 4672, were observed
during the investigation.

Further event correlation is required
to determine their relationship to the
account creation activity.

The findings demonstrate that the lab
environment provided visibility into
local account creation activity through
Windows Security Logs and Splunk.

## 4. Expected Security Events

Windows Security Event ID 4720 indicates
that a user account was created.

The investigation examines whether this event
was generated and collected during testing.

1. The investigation also searched for the account name.
2. NewLocalUser to correlate account creation activity.
3. With the corresponding Windows Security Events.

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
| Investigation Date | 10 December 2026 |
| Hostname | Target-PC |
| Operating System | Windows 10  |
| MITRE ATT&CK Technique | T1136.001 |
| Test Framework | Atomic Red Team |
| Event Timestamp | 12:33 (UTC+02:00) |
| Security Event ID | 4720 |
| Account Created | NewLocalUser |
| Account Responsible | Administrator |
| Splunk Log Collection | Confirmed |
| Investigation Outcome | Local account creation activity was observed through Windows Security Event ID 4720, with corresponding telemetry reported in splunk |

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

Windows Security Event ID 4720 was observed
during the investigation of local account
creation activity on Target-PC.

The event was associated with the creation
of the local account NewLocalUser.

Additional security events, including
Event IDs 4624 and 4672, were also observed.

These events provide authentication and
privilege-related context. However, their
relationship to the account creation activity
requires correlation using timestamps,
account details, and logon identifiers.

### 6.4 Splunk Investigation Results

#### Search Query

```
index=* EventCode=4720
```

#### Findings

- Search time range: 12:14 to 12:15
- Events returned: 4
- Source hostname: Target-PC
- Account identified: NewLocalUser
- Log collection status: Confirmed 
  
### 6.5 Findings Conclusion

The investigation examined Windows account creation
activity associated with MITRE ATT&CK T1136.001.

The investigation findings were:

- Account creation activity: Confirmed 
- Windows Security Event 4720: Observed
- Splunk event collection: Confirmed 
- Security monitoring gaps: No specific monitoring gaps have been confirmed during this investigation. Further validation is required to assess alerting and event correlation capabilities.
  
These findings provide insight into the visibility
of account creation activity within the homelab
and highlight opportunities for improving security monitoring.

## 7. Evidence

The following screenshots provide supporting
evidence collected during the investigation.

### 7.1 Windows Security Event ID 4720

![Windows Event Viewer showing Event ID 4720](../screenshots/event-4720.png)

**Observation:**

Windows Security Event ID 4720 was observed
during the investigation of the local account
creation activity.

### 7.2 Splunk Investigation Results

![Windows Event Viewer showing Event ID 4720](../screenshots/splunk-4720.png)

**Observation:**

The investigation identified account creation
telemetry within the Splunk environment.

The presence of the event demonstrates that
relevant Windows security logs were available
for centralized analysis.


## 8. Detection Recommendations

Based on the investigation, the following
security monitoring recommendations are proposed:

- Monitor Windows Security Event ID 4720 for
  unexpected local account creation.

- Investigate account creation activities
  performed outside approved administrative procedures.

- Correlate account creation events with
  authentication and privilege-related events.

- Review the permissions and privileges
  assigned to newly created accounts.

- Configure Splunk alerts for potentially
  suspicious account creation activities.

- Establish appropriate account creation
  auditing and monitoring procedures.

  
## 9. Lessons Learned 

This investigation provided practical experience
in analyzing Windows account creation activity
within a controlled cybersecurity homelab.

Key lessons included:

- Understanding how Windows Security Event ID 4720
  records user account creation activity.

- Learning how account creation events can be
  investigated using Windows Event Viewer.

- Understanding the role of Splunk in centralized
  security event monitoring.

- Recognizing the importance of correlating
  account creation events with authentication
  and privilege-related events.

- Understanding that individual Windows security
  events do not necessarily indicate malicious activity.

- Recognizing the importance of collecting
  accurate timestamps, account information,
  and supporting evidence during investigations.

### Key Takeaway

Effective detection of suspicious account creation
requires appropriate auditing, centralized logging,
and contextual analysis.

Security analysts must distinguish legitimate
administrative activity from potentially
unauthorized account creation.

## 10. Investigation Conclusion

The investigation examined local account creation
activity associated with MITRE ATT&CK technique
T1136.001 within a Windows 10 cybersecurity homelab.

Windows Security Event ID 4720 was observed
during the investigation and was associated
with the creation of the account NewLocalUser
on Target-PC.

The investigation also identified relevant
security telemetry within Splunk, demonstrating
the availability of centralized event monitoring.

Additional authentication and privilege-related
events were observed, although further correlation
is required to establish their relationship
to the account creation activity.

The investigation highlighted the importance
of Windows security auditing, centralized log
collection, event correlation, and evidence-based
security analysis.

### Final Outcome

- Account creation activity: Confirmed
- Windows Event ID 4720: Observed
- Splunk log collection: Confirmed
- Additional security events: Observed
- Event correlation: Requires further validation
- Investigation documentation: In progress (pending final verification and Splunk search deatils). 




