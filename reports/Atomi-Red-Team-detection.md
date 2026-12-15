# Atomic Red Team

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
  <img src= "../screenshots/ART-results-nu.png" alt = "Screenshot" style = "width 50%" >
</details>

### Event IDs showing logon and privilege assignment 
<details>
  <summery>This screenshot shows Event IDs (4672 and 4624) which shows logon and privilege assignment </summery>
  <br>
  <div>
    <img src= "../screenshots/ART-results.png" alt = "Screenshot" style = "width 50%" >
  </div>
  
</details>

### TestSVC service created 
<details>
  <summery>This screenshot shows Event of TestSVC service after running T1134.001 </summery>
  <br>
  
  <img src= "../screenshots/ART-service.png" alt = "Screenshot" >
</details>

## Lessons Learned 

Account creation is highly detectable via logs
Privileged accounts increase the risk to the system, hence administrative privileges should be granted only when necessary and reviewed regularly. 
Successful logons leave evidence and can be discovered through monitoring authentication events.
Token manipulation can lead to rapid privilege escalation and this can be as dangerous as having the credentials themselves.
Log Correlation is very important because no single event tells the entire story thus security monitoring should focus on sequences of related events than individual events in isolation. 


