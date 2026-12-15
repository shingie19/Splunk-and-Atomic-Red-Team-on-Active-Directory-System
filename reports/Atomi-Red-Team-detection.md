<img width="1454" height="972" alt="ART-results-Newuser" src="https://github.com/user-attachments/assets/ecae6168-256c-4760-bfa9-ad368e5141ac" /># Atomic Red Team

## Scenario

Ran MITRE ATT&CK techniques T1136.001 to create local account.
Ran MITRE ATT&CK techniques T1134.001 to create a Token Impersonation or Theft.

## Tools Used 

- Sysmon
- Splunk
- Atomic Red Team

## Investigation Steps

1. Generated failed logins
2. Collected logs
3. Searched for NewLocalUser
4. Find a service testSVC

## Findings

A newly created user account.
A service called testSVC is created.
Special privileges assigned.

## Evidence

### New user created
<details>
  <summery>This screenshot shows an event captured in Plunk where a new local user was created</summery>
  <br>
  
  <img src= "../screenshots/ART-results-Newuser.png" alt = "Screenshot" >
</details>

### Event IDs showing logon and privilege assignment 
<details>
  <summery>This screenshot shows Event IDs which shows logon and privilege assignment </summery>
  <br>
  <div>
    <img src= "../screenshots/ART-results.png" alt = "Screenshot" style = "width 50%" >
    <img src= "../screenshots/ART-results-nu.png" alt = "Screenshot" style = "width 50%" >
  </div>
  
</details>

### Event IDs showing logon and privilege assignment 
<details>
  <summery>This screenshot shows Event IDs which shows logon and privilege assignment </summery>
  <br>
  
  <img src= "../screenshots/ART-results.png" alt = "Screenshot" >
</details>

## Lessons Learned 

Windows Event ID 4625 is useful for detecting authentication failures and an event id 4624 shows a successful login.
A large number of failed authentication within a very short period of time shows a brute force attack.
Windows Sysmon and Splunk can give us a detailed report including the source of a brute force. 
