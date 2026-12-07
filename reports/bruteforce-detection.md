# Brute Force Investigation 

## Scenario

Simulated multiple failed login attempts against a Windows workstation.

## Tools Used 

- Sysmon
- Splunk

## Investigation Steps

1. Generated failed logins
2. Collected logs
3. Searched Event ID 4625
4. Identified source machine

## Findings

Multiple failed authentication attempts detected.

## Evidence

![Multiple Failed Logins](../screenshots/failedlogins.png)

## Lessons Learned 

Windows Event ID 4625 is useful for detecting authentication failures.

