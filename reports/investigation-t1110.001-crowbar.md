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
| Target Machine | Target-PC |
| Target Operating System | Windows 10 |
| Target Service | RDP |
| Target IP Address | 192.168.10.6 |
| Attack Machine IP Address | 192.168.10.250 |
| Target Account | jdoe |
| Active Directory Domain | BlueStone  |
| SIEM Platform | Splunk |
| Log Collection | Windows Event Logs |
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
| Target Machine | Target-PC |
| Target Service | RDP |
| Target Account | jdoe |
| Test Date | [Enter date] |
| Test Start Time | [Enter time and timezone] |
| Test End Time | [Enter time and timezone] |
| Password List | password.txt |
| Password List Size | 20 |
| Test Result | Successful  |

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
crowbar -b rdp -s 192.168.10.6/32 -u jdoe -C password.txt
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

This investigation focuses on identifying
authentication-related security events generated
during the Crowbar password-guessing simulation.

The objective is to determine whether repeated
authentication failures and any successful
authentication attempts can be identified
through system logs and Splunk SIEM.

### 4.1 Expected Windows Security Events

The following events are relevant if the
Crowbar test targeted Windows RDP authentication.

| Event ID | Description | Investigation Purpose |
|---|---|---|
| 4625 | Failed logon | Identify failed authentication attempts |
| 4624 | Successful logon | Identify successful authentication |
| 4740 | User account locked out | Identify account lockout activity |
| 4771 | Kerberos pre-authentication failed | Investigate Kerberos authentication failures |
| 4776 | Credential validation attempted | Investigate NTLM authentication activity |

### 4.2 Expected Linux Authentication Events

If the Crowbar test targeted SSH on Linux,
the investigation examines SSH authentication
logs rather than Windows Security Event IDs.

Relevant observations include:

- Failed password authentication attempts.
- Successful SSH authentication.
- Source IP addresses.
- Target usernames.
- Authentication timestamps.
- Account lockout or access restriction events,
  if configured.
  
### 4.3 Investigation Considerations

Repeated authentication failures may indicate
password-guessing activity.

However, failed authentication events alone
do not prove malicious activity.

The investigation requires correlation of:

- Authentication timestamps.
- Source IP addresses.
- Target usernames.
- Number and frequency of failed attempts.
- Successful authentication following failures.
- Account lockout activity.
  
Event availability depends on the target
operating system, authentication service,
audit configuration, and log collection settings.

### 4.4 Expected Investigation Outcome

The investigation aims to determine whether
Crowbar-generated authentication attempts
were recorded by the target system and
collected by Splunk.

The expected results include identifying
repeated authentication failures and
determining whether any authentication
attempts succeeded.

Actual findings will be documented in
Section 6: Investigation Findings.

## 5. Splunk Investigation

### Investigation Objective

The Splunk investigation focused on identifying
authentication events generated during a controlled
RDP password-guessing simulation using Crowbar.

The test targeted the Windows 10 machine Target-PC.

The investigation aimed to identify:

- Repeated failed RDP authentication attempts.
- Source IP addresses associated with failed logons.
- User accounts targeted during authentication.
- Authentication timestamps and frequency.
- Successful authentication following failed attempts.
- Potential account lockout activity.
  
### 5.1 Splunk Search Queries

#### Search 1: Failed Authentication Attempts

```spl
index=* host="Target-PC" EventCode=4625
| table _time host EventCode TargetUserName IpAddress LogonType Status SubStatus
| sort _time
```

#### Search 2: Count Failed Authentication Attempts

```spl
index=* host="Target-PC" EventCode=4625
| stats count by TargetUserName IpAddress
| sort -count
```

#### Search 3: Failed Authentication Attempts Over Time

```spl
index=* host="Target-PC" EventCode=4625
| timechart span=1m count
```

#### Search 4: Successful Authentication

```spl
index=* host="Target-PC" EventCode=4624
| table _time TargetUserName IpAddress LogonType
| sort _time
```

#### Search 5: Account Lockout Events

```spl
index=* EventCode=4740
| table _time host TargetUserName CallerComputerName
| sort _time
```

### 5.2 Investigation Results

| Field | Observation |
|---|---|
| Investigation Date | [Enter actual date] |
| Attack Machine | Kali Linux |
| Target Machine | Target-PC |
| Target Service | RDP |
| Source IP Address | [Enter Kali IP] |
| Target IP Address | [Enter Target-PC IP] |
| Target Account | [Enter username] |
| Search Time Range | [Enter actual time range] |
| Failed Authentication Events | [Enter count] |
| Successful Authentication Events | [Enter count] |
| Account Lockout Events | [Observed / Not observed] |
| Splunk Log Collection | [Confirmed / Not confirmed] |
| Investigation Outcome | [Enter actual findings] |

### 5.3 Investigation Analysis

The investigation examined authentication-related
security events associated with the Crowbar
RDP password-guessing simulation.

Windows Security Event ID 4625 was investigated
to identify failed authentication attempts.

Event ID 4624 was examined to determine whether
successful authentication occurred during
the testing period.

Event ID 4740 was investigated to identify
potential account lockout activity.

The investigation also examined authentication
timestamps, targeted usernames, and source
IP addresses to determine whether repeated
authentication attempts could be correlated
with the Crowbar execution.

### Preliminary Conclusion

[Summarize the actual results after completing
the Splunk searches.]

The presence of multiple failed authentication
events may indicate password-guessing activity,
but further correlation is required to establish
their relationship to the controlled Crowbar test.

## 6. Investigation Findings

### 6.1 Investigation Summary

This investigation examined authentication
activity generated during a controlled
Crowbar RDP password-guessing simulation.
The test was conducted against the Windows 10
machine Target-PC.

Splunk was used to investigate authentication
events and identify potentially suspicious
login activity.

### 6.2 Investigation Details

| Field | Observation |
|---|---|
| MITRE ATT&CK Technique | T1110.001 - Password Guessing |
| Attack Tool | Crowbar |
| Attack Machine | Kali Linux |
| Target Machine | Target-PC |
| Target Service | RDP |
| Investigation Date | [Enter actual date] |
| Test Start Time | [Enter actual time] |
| Test End Time | [Enter actual time] |
| Source IP Address | [Enter Kali IP] |
| Target IP Address | [Enter Target-PC IP] |
| Target Account | [Enter username] |
| Splunk Log Collection | [Confirmed / Not confirmed] |

### 6.3 Windows Security Event Analysis

The following Windows Security Events
were investigated:

- Event ID 4625: Failed logon.
- Event ID 4624: Successful logon.
- Event ID 4740: User account locked out.
  
#### Observations

| Event ID | Description | Observation |
|---|---|---|
| 4625 | Failed authentication | [Observed / Not observed] |
| 4624 | Successful authentication | [Observed / Not observed] |
| 4740 | Account lockout | [Observed / Not observed] |

#### Analysis

[Explain the actual Windows Security Events
observed during the investigation.]

Include:

- Number of failed authentication attempts.
- Accounts targeted.
- Source IP addresses.
- Relevant timestamps.
- Whether any authentication attempts succeeded.
- Whether an account lockout occurred.
  
### 6.4 Splunk Investigation Results

#### Failed Authentication Analysis

[Document the number of failed logon events
identified in Splunk.]

#### Source IP Analysis

[Document the source IP addresses associated
with the authentication attempts.]

#### Target Account Analysis

[Document the accounts targeted during
the password-guessing simulation.]

#### Authentication Timeline

[Explain when authentication attempts occurred
and whether repeated failures were observed
within a short period.]

#### Successful Authentication Analysis

[Document whether successful authentication
was observed following failed attempts.]

### 6.5 Findings Conclusion

The investigation examined authentication activity
associated with MITRE ATT&CK technique T1110.001
(Brute Force: Password Guessing).

The Crowbar simulation targeted the RDP service
on the Windows 10 machine Target-PC.

#### Confirmed Observations

- Windows Event ID 4625: Observed
- Windows Event ID 4624: Observed
- Windows Event ID 4740: Observed
- Source IP address: Kali Linux IP identified
- Target service: RDP
- Target machine: Target-PC
  
#### Investigation Analysis

The investigation identified failed authentication
attempts, successful logon activity, and account
lockout events.

The presence of the Kali Linux source IP address
provides additional information for correlating
the authentication activity with the Crowbar test.
However, further correlation of timestamps,
account names, and logon details is necessary
to establish which events were directly
associated with the simulation.

#### Preliminary Conclusion
The investigation demonstrated that relevant
Windows authentication events were available
for analysis during the controlled password-
guessing simulation.
The observed events provide a foundation for
developing brute-force detection rules in Splunk.

## 7. Evidence

This section presents supporting evidence
collected during the Crowbar RDP password-
guessing investigation.

### 7.1 Crowbar Test Execution

![Crowbar Execution](../screenshots/crowbar-execution.png)

**Observation:**

The screenshot documents the Crowbar test
execution against the RDP service on Target-PC.

### 7.2 Failed Authentication Events

![Failed Authentication](../screenshots/crowbar-event-4625.png)

**Observation:**

Windows Security Event ID 4625 was observed
during the investigation.

The event records failed authentication activity.

### 7.3 Successful Authentication Events

![Successful Authentication](../screenshots/crowbar-event-4624.png)

**Observation:**

Windows Security Event ID 4624 was observed,
indicating successful authentication activity.
Further correlation is required to determine
whether the successful logon resulted from
the Crowbar test.

### 7.4 Account Lockout Events

![Account Lockout](../screenshots/crowbar-event-4740.png)

**Observation:**

Windows Security Event ID 4740 was observed,
indicating that a user account was locked out.

### 7.5 Splunk Investigation Results

![Splunk Investigation](../screenshots/crowbar-splunk.png)

**Observation:**

Splunk investigation results showed
authentication-related security events
associated with the testing period.

The Kali Linux source IP address was
identified in the relevant authentication logs.

### 7.6 Evidence Summary

| Evidence | Observation |
|---|---|
| Crowbar execution | [Enter actual result] |
| Event ID 4625 | Observed |
| Event ID 4624 | Observed |
| Event ID 4740 | Observed |
| Kali Linux source IP | Identified |
| Failed authentication count | [Enter actual count] |
| Targeted account | [Enter username] |
| Event correlation | Pending final verification |

## 8. Detection Recommendations

Based on the Crowbar RDP password-guessing
investigation, the following security monitoring
and defensive measures are recommended.

### 8.1 Windows Security Monitoring

- Monitor Windows Security Event ID 4625 to
  identify repeated failed authentication attempts.
- Monitor Event ID 4624 to identify successful
  authentication following multiple failed attempts.
- Monitor Event ID 4740 to identify user account
  lockout activity.
- Investigate authentication attempts originating
  from unexpected or unauthorized IP addresses.
- Correlate authentication timestamps, usernames,
  source IP addresses, and logon types.
  
### 8.2 Splunk Detection and Alerting

- Configure Splunk searches to identify repeated
  authentication failures within a short period.
- Develop alerts for unusually high numbers of
  failed authentication attempts.
- Correlate failed authentication attempts with
  subsequent successful logons.
- Monitor account lockout events to identify
  potential password-guessing activity.
- Create dashboards showing authentication
  failures, successful logons, and account lockouts.
  
### 8.3 Active Directory Security

- Implement appropriate account lockout policies
  using Group Policy where applicable.
- Enforce strong password policies.
- Review privileged account access and permissions.
- Apply the principle of least privilege.
- Monitor authentication activity involving
  administrative and sensitive accounts.
  
### 8.4 RDP Security Recommendations

- Restrict RDP access to authorized users.
- Use network-level access controls to limit
  exposure of RDP services.
- Enable Network Level Authentication (NLA).
- Require multi-factor authentication where
  supported by the access architecture.
- Avoid exposing RDP directly to the internet.
  
### 8.5 Detection Limitations

Repeated failed authentication events may result
from legitimate user errors, outdated credentials,
or misconfigured applications.

Therefore, Event ID 4625 alone does not
conclusively indicate a brute-force attack.

Detection should consider authentication frequency,
source IP addresses, targeted accounts, and
subsequent successful authentication.

The investigation also highlights the importance
of correlating Windows security telemetry with
known testing activity to distinguish controlled
simulations from unauthorized access attempts.

## 9. Lessons Learned

The Crowbar RDP password-guessing investigation
provided practical experience in simulating,
monitoring, and analyzing authentication-related
security activity within a controlled
cybersecurity homelab.

The investigation strengthened my understanding
of how repeated authentication attempts can
be identified and investigated using Windows
Security Event Logs and Splunk SIEM.

### 9.1 Windows Authentication and Security Events

- Learned how Windows Security Event ID 4625
  records failed authentication attempts.
- Understood how Event ID 4624 provides
  information about successful authentication.
- Investigated Event ID 4740 to understand
  account lockout activity.
- Recognized the importance of examining
  usernames, source IP addresses, timestamps,
  and logon types during authentication investigations.
  
### 9.2 Splunk Log Analysis

- Gained practical experience searching and
  analyzing Windows authentication events
  using Splunk.
- Learned how to identify repeated failed
  authentication attempts within a specific
  time range.
- Understood how to correlate authentication
  events with source IP addresses and
  targeted user accounts.
- Recognized the value of centralized logging
  for investigating suspicious login activity.
  
### 9.3 Brute-Force Attack Detection

- Developed a better understanding of
  password-guessing techniques and their
  potential impact on Windows RDP security.
- Learned that multiple failed authentication
  attempts may indicate password-guessing
  activity but do not independently prove
  malicious intent.
- Understood the importance of correlating
  failed logons, successful logons, and
  account lockout events.
- Recognized the role of account lockout
  policies in limiting repeated authentication attempts.
  
### 9.4 Security Monitoring and Defensive Controls

- Recognized the importance of restricting
  RDP access to authorized users.
- Understood the value of strong password
  policies and appropriate account lockout settings.
- Learned why monitoring privileged accounts
  and unusual authentication patterns is important.
- Recognized how Splunk detection rules
  and alerts can improve security visibility.
  
### 9.5 Investigation and Documentation Skills

- Improved my ability to document security
  investigations using a structured approach.
- Gained experience collecting screenshots
  and supporting evidence.
- Learned the importance of recording
  accurate timestamps, source IP addresses,
  and authentication details.
- Understood why investigation conclusions
  must be supported by observable evidence.
  
### Key Takeaway

This investigation demonstrated the importance
of combining Windows Security Event Logs,
centralized monitoring, and event correlation
to investigate potential brute-force activity.

Effective detection requires analyzing
authentication patterns rather than relying
on individual security events.

The experience strengthened my understanding
of practical SOC Analyst responsibilities,
including log analysis, threat detection,
security investigation, and reporting.

## 10. Investigation Conclusion

### Investigation Overview

This investigation examined password-guessing
activity associated with MITRE ATT&CK technique
T1110.001 (Brute Force: Password Guessing).

The investigation was conducted within a
controlled Active Directory cybersecurity
homelab using Crowbar on Kali Linux.

The test targeted the Remote Desktop Protocol
(RDP) service running on the Windows 10
machine Target-PC.

The objective was to investigate authentication
activity generated during the test and determine
whether relevant security events could be
identified and analyzed using Splunk SIEM.

### Investigation Results

The investigation identified the following
Windows Security Events:

- Event ID 4625: Failed authentication attempts.
- Event ID 4624: Successful authentication activity.
- Event ID 4740: User account lockout activity.
  
The Kali Linux source IP address was also
identified in the relevant authentication logs.

These findings provided visibility into
authentication activity occurring during
the investigation period.

The presence of failed authentication attempts,
successful logons, and account lockout events
provided useful evidence for investigating
potential password-guessing behavior.

However, event timestamps, targeted accounts,
and source IP addresses must be correlated
with the Crowbar execution to establish
which events were directly associated
with the controlled simulation.

### Security Implications

The investigation highlighted several
important security considerations:

- RDP authentication services may be targeted
  through repeated password-guessing attempts.
- Repeated failed logons can indicate
  suspicious authentication activity.
- Successful authentication following repeated
  failures requires further investigation.
- Account lockout events can provide
  evidence of authentication abuse or
  repeated unsuccessful login attempts.
- Centralized security monitoring improves
  visibility into authentication-related activity.
  
### Final Outcome

| Investigation Element | Outcome |
|---|---|
| MITRE ATT&CK Technique | T1110.001 |
| Testing Tool | Crowbar |
| Attack Machine | Kali Linux |
| Target Machine | Target-PC |
| Target Service | RDP |
| Event ID 4625 | Observed |
| Event ID 4624 | Observed |
| Event ID 4740 | Observed |
| Kali Linux Source IP | Identified |
| Splunk Investigation | Conducted |
| Authentication Event Correlation | [Completed / Pending] |
| Investigation Documentation | [Completed / In progress] |

### Final Conclusion

The Crowbar RDP password-guessing investigation
provided practical experience in examining
Windows authentication events within a
controlled cybersecurity environment.

The investigation demonstrated how Windows
Security Event Logs and Splunk can support
the identification and analysis of
authentication failures, successful logons,
and account lockout activity.

The findings reinforced the importance
of centralized logging, event correlation,
appropriate account lockout policies,
and secure RDP configurations.

This investigation contributed to the
development of practical skills in security
monitoring, threat detection, incident
investigation, and cybersecurity reporting.
