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
The failed authentications were from Kali Machine which was the attacker machine.
These failed authentications had the same time stamps.
## Evidence
### Failed authentications
<details>
  <summery>This screenshot shows the event codes logged into splunk, though our event id of interest is 4625</summery>
  <br>
  
  <img src= "../screenshots/failedlogins.png" alt = "Screenshot" >
</details>

## Lessons Learned 

Windows Event ID 4625 is useful for detecting authentication failures.

