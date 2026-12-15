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

### Source of failed authentication 
<details>
  <summery>This screenshot shows an event selected of the failed authentication showing the source and its IP address  </summery>
  <br>
  
  <img src= "../screenshots/source.png" alt = "Screenshot" >
</details>

## Lessons Learned 

Windows Event ID 4625 is useful for detecting authentication failures and an event id 4624 shows a successful login.
A large number of failed authentication within a very short period of time shows a brute force attack.
Windows Sysmon and Splunk can give us a detailed report including the source of a brute force. 


