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

Search 

NewLocalUser
