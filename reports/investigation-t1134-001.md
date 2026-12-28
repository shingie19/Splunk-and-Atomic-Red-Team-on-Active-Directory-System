# Security Investigation: T1134.001

## MITRE ATT&CK Technique

- Technique ID: T1134.001
- Technique Name: Access Token Manipulation: Token Impersonation/Theft
- Tactic: Defense Evasion and Privilege Escalation
- Framework: MITRE ATT&CK

## 1. Investigation Objective

Investigate access token manipulation
techniques within a controlled Windows environment.

The objective is to understand how access
token impersonation may affect security
and what telemetry is available for investigation.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Target Machine | Target-PC |
| Operating System | Windows 10 |
| Domain Membership | BlueStone |
| SIEM Platform | Splunk |
| Endpoint Monitoring | Windows Event Logs and Sysmon |
| Testing Framework | Atomic Red Team |
| Test Execution Date | 28 December 2026 |
| MITRE ATT&CK Technique | T1134.001 |

## 3. Test Execution

### Test Information

| Field | Details |
|---|---|
| Technique ID | T1134.001 |
| Technique Name | Access Token Manipulation: Token Impersonation/Theft T1134.001 |
| Testing Framework | Atomic Red Team |
| Test Name | Juicy Potato |
| Test GUID | f095e373-b936-4eb4-8d22-f47ccbfbe64a |
| Test Number | 5 |
| Target Machine | Target-PC |
| Execution Date | 28 December 2026 |
| Execution Result | Successful |

### Execution Procedure

1. Prepared the Windows test environment.
2. Identified the Atomic Red Team test associated with T1134.001.
3. Executed the selected test in the controlled homelab.
4. Examined Windows Security Event Logs.
5. Investigated relevant security events using Splunk.
6. Collected supporting evidence.
7. Documented the investigation findings.

### Test Outcome

The Atomic Red Team test named Juicy Potato
was executed successfully on the Windows 10
machine Target-PC.

The test was performed within the controlled
BlueStone Active Directory homelab environment.
The successful execution was recorded as part
of the investigation into MITRE ATT&CK
technique T1134.001.

Windows Security Event IDs 4624 and 4672
were subsequently observed during log analysis.
However, further correlation is required
to determine whether these events were directly
associated with the test execution.

The available evidence does not yet establish
whether token impersonation was independently
confirmed through endpoint telemetry.
  
## 4. Expected Security Events

The investigation examines Windows security
telemetry potentially associated with access
token manipulation and impersonation activity.

### Relevant Windows Security Events

| Event ID | Description | Investigation Purpose |
|---|---|---|
| 4624 | Successful logon | Identify authentication activity |
| 4672 | Special privileges assigned to a new logon | Identify privileged logon sessions |
| 4688 | New process created | Investigate process execution |
| 4673 | Privileged service called | Investigate sensitive privilege use |
| 4674 | Operation attempted on a privileged object | Investigate privileged operations |

### Investigation Considerations

These events may provide useful supporting
context but do not independently confirm
token impersonation or theft.

The investigation requires correlation
between process activity, authentication
events, privilege use, and the observed
behavior of the Atomic Red Team test.

Event availability depends on the Windows
auditing configuration and monitoring tools
deployed in the lab.

## 5. Splunk Investigation

### Investigation Objective

Identify security events potentially associated
with access token manipulation during the
Atomic Red Team T1134.001 test.

### Splunk Search Queries

#### Search 1: Successful Logons

```spl
index=* EventCode=4624
```

#### Search 2: Privileged Logons

```spl
index=* EventCode=4672
```

#### Search 3: Process Creation

```spl
index=* EventCode=4688
```

#### Search 4: Privileged Service Activity

```spl
index=* EventCode=4673
```

### Search Results

| Field | Observation |
|---|---|
| Search Time Range | 02:23 - 03:00 UTC+02:00 |
| Hostname | Target-PC |
| Events Identified | 4624 , 4672 |
| Relevant Processes | Powershell.exe  |
| Relevant Accounts | Domain\Username, Target-PC\Username |
| Investigation Outcome | The Atomic Red Team Juicy Potato Test executed successfully on Target-PC. Windows Security Event IDs 4624 and 4672 were observed during the investigation , while Events 4688, 4673 and 4674 were not observed in the reviewed telemetry. Splunnk log collection was confirmed; however, further events correlation is required to determine whether the observed activitydirectly relates to token impersonation. |

### Analysis

The Splunk investigation focused on identifying
Windows Security Events potentially associated
with MITRE ATT&CK technique T1134.001
(Access Token Manipulation: Token Impersonation/Theft).

The Atomic Red Team Juicy Potato test was
successfully executed on the Windows 10
machine Target-PC.

During the investigation, Windows Security
Event IDs 4624 and 4672 were observed.

Event ID 4624 indicates successful logon
activity, while Event ID 4672 indicates
that special privileges were assigned
to a new logon session.

These events provide useful information
about authentication and privileged access
activity within the Windows environment.

However, Windows Security Event IDs 4688,
4673, and 4674 were not observed in the
reviewed telemetry.

The absence of these events may be related
to Windows audit policy configuration,
log collection settings, or the specific
behavior of the executed test.

Although the Atomic Red Team test executed
successfully, the observed security events
do not independently confirm token impersonation.

Further investigation is required to correlate
event timestamps, account names, logon identifiers,
and process execution activity with the test.

### Analysis Conclusion

The investigation identified authentication
and privilege-related security telemetry
that may provide supporting context for
the T1134.001 test.

However, additional endpoint telemetry
and event correlation are required to establish
whether token impersonation activity was
observable through the configured monitoring tools.

## 6. Investigation Findings

### 6.1 Investigation Summary

This investigation examined Windows security
telemetry associated with MITRE ATT&CK
technique T1134.001.
The objective was to investigate access token
impersonation activity and determine whether
relevant security events were collected
and available for analysis in Splunk.

### 6.2 Investigation Details

| Field | Observation |
|---|---|
| Investigation Date | 28 December 2026 |
| Target Hostname | Target-PC |
| Operating System | Windows 10 |
| MITRE ATT&CK Technique | T1134.001 |
| Testing Framework | Atomic Red Team |
| Test Name | Juicy Potato |
| Test GUID | f095e373-b936-4eb4-8d22-f47ccbfbe64a |
| Test Execution Result | Successful |
| Event Timestamp | 02:23 UTC+02:00 |
| Account Investigated | NT Authority\SYSTEM; Domain\username  |
| Splunk Log Collection | Confirmed  |
| Token Impersonation Evidence | Pending verification |

### 6.3 Windows Security Event Analysis

The following Windows Security Events were
considered during the investigation:
- Event ID 4624: Successful logon.
- Event ID 4672: Special privileges assigned to a new logon.
- Event ID 4688: Process creation.
- Event ID 4673: Privileged service called.
- Event ID 4674: Privileged object operation attempted.
  
### Observations

- Event ID 4624: Observed 
- Event ID 4672: Observed 
- Event ID 4688: Not observed
- Event ID 4673: Not observed
- Event ID 4674: Not observed
  
### Analysis

During the investigation, Windows Security
Event IDs 4624 and 4672 were observed.

Event ID 4624 indicates successful logon
activity, while Event ID 4672 indicates
that special privileges were assigned
to a new logon session.

Events 4688, 4673, and 4674 were not
observed in the reviewed telemetry.

The absence of these events does not
necessarily indicate that the associated
activities did not occur.

Event availability may depend on Windows
audit policy configuration, event collection,
and the monitoring tools deployed.

Further investigation is required to
correlate the observed authentication
events with the Atomic Red Team execution.

The observed events alone do not
independently confirm token impersonation.

### 6.4 Splunk Investigation Results

#### Search Query

```spl
index=* (EventCode=4624 OR EventCode=4672 OR EventCode=4688 OR EventCode=4673 OR EventCode=4674)
```

### 6.5 Findings Conclusion

The Atomic Red Team test associated with MITRE
ATT&CK technique T1134.001 was successfully
executed on the Windows 10 machine Target-PC.

The test simulated access token manipulation
behavior within a controlled cybersecurity
homelab environment.

### Confirmed Findings

- Atomic Red Team test execution: Successful
- Target machine: Target-PC
- Operating system: Windows 10
- Windows Event ID 4624: Observed
- Windows Event ID 4672: Observed
- Splunk log collection: Reported as confirmed
  
### Events Not Observed 

- Windows Event ID 4688
- Windows Event ID 4673
- Windows Event ID 4674

### Further Investigation Required 

- Correlate authentication events with test execution.
- Identify relevant process activity
- Examine available Sysmon telemetry.
- Determine whether token impersonation was demonstrated.
- Asses security monitoring gaps.

## 7. Evidence

This section contains supporting evidence
collected during the Atomic Red Team
T1134.001 investigation.

### 7.1 Atomic Red Team Test Execution

![Atomic Red Team Execution](../screenshots/t1134-001-execution.png)

**Description:**

Screenshot showing the execution of the Atomic
Red Team test associated with MITRE ATT&CK
technique T1134.001 on Target-PC.

**Observation:**

The Atomic Red Team test completed successfully.

### 7.2 Windows Security Event Logs

![Windows Security Events](../screenshots/t1134-001-windows-events.png)

**Description:**

Screenshot showing Windows Security Events
examined during the investigation.

**Observation:**

1. Windows Security Event IDs 4624 and 4672 were observed during the investigation. 

### 7.3 Splunk Investigation Results

#### Evidence Description

This evidence presents the Splunk investigation
conducted following the execution of the
Atomic Red Team Juicy Potato test associated
with MITRE ATT&CK technique T1134.001.

The investigation focused on identifying
authentication and privilege-related security
events collected from the Windows 10 machine,
Target-PC.

#### Splunk Search Query

```spl
index=* host="Target-PC" (EventCode=4624 OR EventCode=4672)
| table _time host EventCode TargetUserName TargetDomainName TargetLogonId
| sort _time
```

#### Screenshot

![Splunk Investigation Results](../screenshots/t1134-001-splunk.png)

#### Observations

The following Windows Security Events were
reported during the investigation:

- Event ID 4624: Successful logon.
- Event ID 4672: Special privileges assigned
  to a new logon.
  
These events provide information about
authentication and privileged logon activity
within the Windows environment.

#### Evidence Analysis

The Splunk results provide supporting
authentication and privilege-related telemetry
for the investigation of MITRE ATT&CK
technique T1134.001.

However, the presence of Event IDs 4624
and 4672 does not independently establish
that token impersonation occurred.

Further correlation of event timestamps,
account names, logon identifiers, and
process execution activity is required.

#### Evidence Conclusion

The investigation identified Windows
authentication and privilege-related
security events.

These findings demonstrate the availability
of relevant security telemetry for analysis
but do not independently confirm token
impersonation or theft.

## 8. Detection Recommendations

Based on the investigation objectives and
the security risks associated with access
token manipulation, the following detection
and monitoring improvements are recommended:

### 8.1 Windows Security Monitoring

- Monitor privileged logon activity using
  Windows Security Event ID 4672.

- Investigate relevant successful logons
  using Windows Security Event ID 4624.

- Enable process creation auditing to
  improve visibility into suspicious
  process execution.

- Monitor sensitive privilege use where
  appropriate auditing is enabled.

### 8.2 Splunk Monitoring

- Collect relevant Windows Security Events
  from domain-joined workstations and servers.

- Correlate authentication events with
  process execution and privilege activity.

- Investigate unusual privileged processes
  and unexpected account activity.

- Develop alerts based on suspicious
  combinations of events rather than
  individual event IDs alone.

### 8.3 Endpoint Security

- Apply the principle of least privilege.

- Restrict unnecessary administrative access.

- Monitor processes operating with
  elevated privileges.

- Review endpoint security configurations
  and audit policies.

### 8.4 Detection Limitations

Windows Security Events 4624 and 4672
provide useful authentication and privilege
context but do not independently confirm
token impersonation.

Additional endpoint telemetry and process
correlation may be required.

## 9. Lessons Learned

The successful execution of Atomic Red Team
technique T1134.001 provided practical
experience with controlled security testing
within a Windows environment.

### Key Lessons

- Understanding how Atomic Red Team can
  simulate MITRE ATT&CK techniques.

- Recognizing the security implications
  of access token manipulation.

- Understanding the importance of monitoring
  privileged authentication activity.

- Recognizing that successful test execution
  does not necessarily confirm successful
  security detection.

- Understanding the need to correlate
  authentication, process, and privilege events.

- Recognizing the importance of collecting
  supporting evidence before drawing
  investigation conclusions.

### Key Takeaway

Effective investigation of access token
manipulation requires more than identifying
privileged logon events.

Security analysts must correlate relevant
telemetry with observed process behavior
to determine whether suspicious token
manipulation occurred.

## 10. Investigation Conclusion

This investigation focused on MITRE ATT&CK
technique T1134.001: Access Token Manipulation,
Token Impersonation/Theft.

The Atomic Red Team test was successfully
executed on a Windows 10 virtual machine
named Target-PC.

The test provided an opportunity to examine
access token manipulation techniques within
a controlled cybersecurity homelab.

Further analysis of Windows Security Events
and Splunk telemetry is required to determine
the extent to which the simulated activity
was observable through security monitoring.

### Final Outcome

- Atomic Red Team execution: Successful
- Target machine: Target-PC
- Operating system: Windows 10
- Windows event analysis: Pending verification
- Splunk event collection: Pending verification
- Token impersonation evidence: Pending verification
- Investigation documentation: In progress
