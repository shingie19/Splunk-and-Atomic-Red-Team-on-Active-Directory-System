# Domain Controller Setup

## Machine Details

Hostname: AD-DC01

Operating System:
Windows Server 2025

Roles Installed:
- Active Directory
- DNS

## Configuration Steps

1. Install Windows Server
2. Configure static IP and change name to the desired one 
4. Install Active Directory
5. Promote server to Domain Controller
6. Create users and groups
7. Install Splunk universal forwarder and configure sysmon


## Step by Step of the configurations

### 1. Install Windows Server
<ul>
  <li>Download the Windows server iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>

### 2. Configure static IP and rename the server
<ul>
  <li>Check the current IP address assigned to the server by the DHCP server using the "ipconfig" command </li>
  <li>Now configure the preferred static IP using the server manager, change from dynamic DHCP to static IP configuration settings </li>
  <li>Also use the Server Manager interface to change the computer name</li>
  <li>Restart the server to effect the changes</li>
</ul>
<details>
  <summery>These are the screenshots of configuration of IP and renaming</summery>
  <br>
  <img src= "../screenshots/Screenshot2.png" alt = "Screenshot" >
  
  <details>
    <summery>Editing the IP address </summery>
    <br>
    <img src= "../screenshots/AD-Network-Config-Edit.png" alt = "Screenshot" >
  </details>
  
  <details>
    <summery>Editing the Server Name</summery>
    <br>
    <img src= "../screenshots/rename.png" alt = "Screenshot" >
  </details>
  
  <details>
    <summery>After restart find out if the changes have effected</summery>
    <br>
    <img src= "../screenshots/AD-DS.png" alt = "Screenshot" >
    <img src= "../screenshots/AD-Network-Conf.png" alt = "Screenshot" >
  </details>
  
  
</details>

### 3. Install Active Directory
<ul>
  <li>Download the Windows server iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>
<details>
  <summery>This screenshot shows Event of TestSVC service after running T1134.001 </summery>
  <br>
  
  <img src= "../screenshots/ART1.png" alt = "Screenshot" >
</details>

### 4. Promote server to Domain Controller
<ul>
  <li>Download the Windows server iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>
<details>
  <summery>This screenshot shows Event of TestSVC service after running T1134.001 </summery>
  <br>
  
  <img src= "../screenshots/ART1.png" alt = "Screenshot" >
</details>

### 5. Create users and groups
<ul>
  <li>Download the Windows server iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>
<details>
  <summery>This screenshot shows Event of TestSVC service after running T1134.001 </summery>
  <br>
  
  <img src= "../screenshots/ART1.png" alt = "Screenshot" >
</details>

### 6. Install Splunk universal forwarder and configure sysmon
<ul>
  <li>Download the Windows server iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>
<details>
  <summery>This screenshot shows Event of TestSVC service after running T1134.001 </summery>
  <br>
  
  <img src= "../screenshots/ART1.png" alt = "Screenshot" >
</details>


## Lessons Learned

Understanding how Domain Controllers manage authentication and authorization.
