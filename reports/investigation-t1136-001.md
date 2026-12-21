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
| Investigation Date | [Enter date] |
| Hostname | [Enter Windows hostname] |
| Operating System | [Windows 10 / Windows Server 2025] |
| MITRE ATT&CK Technique | T1136.001 |
| Test Framework | Atomic Red Team |
| Event Timestamp | [Enter exact timestamp and timezone] |
| Security Event ID | [Enter observed event ID] |
| Account Created | [Enter test account name] |
| Account Responsible | [Enter account that performed the action] |
| Splunk Log Collection | [Confirmed / Not confirmed] |
| Investigation Outcome | [Enter actual findings] |








