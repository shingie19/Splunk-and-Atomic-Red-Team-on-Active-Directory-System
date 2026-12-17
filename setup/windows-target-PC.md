# Windows 10 Target-PC

## Machine Details

Hostname: Target-PC

Operating System:
Windows 10

Sofwares Installed:
- Splunk Universal Forwarder
- Sysmon
- Atomic Red Team

## Configuration Steps

1. Install Windows 10
2. Configure static IP and change name to the desired one 
3. Add the windows 10 machine to the domain
4. Install Splunk Universal Forwarder and configure Sysmon
5. Allow remote assistance and access
6. Install Atomic Red Team and perform the simulation.


## Step by Step of the configurations

### 1. Install Windows 10
<ul>
  <li>Download the Windows 10 iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>

### 2. Configure static IP and rename the server
<ul>
  <li>Check the current IP address assigned to the server by the DHCP server using the "ipconfig" command </li>
  <li>Now configure the preferred static IP using the networksettings manager, change from dynamic DHCP to static IP configuration settings </li>
  <li>Use the advanced system settings to change the computer name</li>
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
  </details>
  
</details>

### 3. Add the windows 10 machine to the domain
<ul>
  <li>Confirm Windows 10 can reach the domain controller on the same network/subnet</li>
  <li>Set the Windows 10 adapter's Preferred DNS server to the Domain Controller's IP address</li>
  <li>Test connectivity in the Command Prompt using: ipconfig /all; ping (DC-ip); nslookup (domain) </li>
  <li>After all this, Press <b>Win+R</b>, type sysdm.cpl, and press <b>Enter</b></li>
  <li>On the <b>Computer Name</b> tab, click <b>Change</b></li>
  <li>Under <b>Member of</b>, choose <b>Domain</b> and enter the domain name you want to join</li>
  <li>Click <b>Ok</b>, enter the domain credentials when prompted, and click <b>Ok</b> on the welcome message</li>
  <li>Restart the PC</li>
</ul>
<details>
    <summery>Configuring a static IP on the Windows 10 machine</summery>
    <br>
    <img src= "../screenshots/Setting-Static-IP.png" alt = "Screenshot" >
    <details>
    <summery>After domain joining with a successful message</summery>
    <br>
    <img src= "../screenshots/Join-Domain.png" alt = "Screenshot" >
    </details>
  </details>


### 4. Install Splunk and Sysmon  
<ul>
  <li>Download the Splunk universal forwarder installer package from the official website</li>
  <li>Double click and install it, check the box to accept the License Agreement, and select On-premises Splunk Enterprise instance, then click Next</li>
  <li>Create admin credentials, then click Next</li>
  <li>Configure Deployment Server (optional)</li>
  <li>Configure Receiving Indexer. Enter the Splunk Enterprise server's IP address or hostname and port 9997, then Click Next.</li>
  <li>Finish. Click Install, wait until finished installing and it will start automatically, and click Finish.</li>
  <li>Download the Sysmon file and the sysmonconfig.xml file, then install using the command line.</li>
  <li>Visit the Splunk /system/local and create the inputs.conf file and restart the Splunk service </li>
</ul>

### 5. Create users and groups
<ul>
  <b> Creating User Account</b>
  
  Before Adding accounts, create folders (OUs) Organizational Units so you can apply Group Policies Cleanly later instead of dumping everything in the default Users container.
  <li>Open Server Manager, click Tools in the top-right corner, and select Active Directory Users and Computers.</li>
  <li>Expand your domain in the left pane.</li>
  <li>Right click your domain name, hover over New, and select Organizational Unit.</li>
  <li>Name it and click Ok</li>
  <br>
  </br>
  Now that the Organizational unit is there, now create the User.
  <li>Right-Click the OU you have created above, hover over New, and click User</li>
  <li>Fill in the First name, Last name, and User logon name, then click Next</li>
  <li>Enter the password that meets the complexity rules and choose your password flags</li>
  <ul>
    <li>Check User must change password at next logon for real employees</li>
    <li>Or check Password never expires. </li>
  </ul>
  <li>Click Next, then Finish</li>
</ul>
<details>
  <summery>The screenshots for OU and user creation</summery>
  <br>
  
  <img src= "../screenshots/AD-add.png" alt = "Screenshot" >

  <details>
  <summery>The screenshots of the created user john doe</summery>
  <br>
  
  <img src= "../screenshots/createduser-jd.png" alt = "Screenshot" >
  </details>

  <details>
  <summery>The screenshots of the added PC, the target-PC</summery>
  <br>
  
  <img src= "../screenshots/AD-added-comp.png" alt = "Screenshot" >
  </details>
</details>


### 6. Install Splunk universal forwarder and configure sysmon
<ul>
  <li>Download the Splunk universal forwarder installer package from the official website</li>
  <li>Double click and install it, check the box to accept the License Agreement, and select On-premises Splunk Enterprise instance, then click Next</li>
  <li>Create admin credentials, then click Next</li>
  <li>Configure Deployment Server (optional)</li>
  <li>Configure Receiving Indexer. Enter the Splunk Enterprise server's IP address or hostname and port 9997, then Click Next.</li>
  <li>Finish. Click Install, wait until finished installing and it will start automatically, and click Finish.</li>
  <li>Download the Sysmon file and the sysmonconfig.xml file, then install using the command line.</li>
  <li>Visit the Splunk /system/local and create the inputs.conf file and restart the Splunk service </li>
</ul>

Splunk Installation on server
<details>
  <summery>Screenshot</summery>
  <br>
  
  <img src= "../screenshots/AD-Splunk-Install1.png" alt = "Screenshot" >
</details>

Splunk setting up on server
<details>
  <summery>Screenshot</summery>
  <br>
  
  <img src= "../screenshots/setup.png" alt = "Screenshot" >
</details>

Check if Splunk and Sysmon are running
<details>
  <summery>Screenshot</summery>
  <br>
  
  <img src= "../screenshots/AD-Sysmon-Service.png" alt = "Screenshot" >
</details>


## Lessons Learned
<ul>
  <li>Understanding how Domain Controllers manage authentication and authorization.</li>
  <li>Pre-Flight Configuration Matters: Setting a static IP, proper DNS settings, and the final server hostname before promoting a server to a Domain Controller prevents messy DNS mismatches and domain trust errors later.   </li>
  <li>DNS is the Backbone of AD: Active Directory relies heavily on DNS for service discovery (SRV records). When AD DS is promoted, it automatically integrates DNS to let client machines locate the domain controller.</li>
  <li>Structured Hierarchy (OUs vs. Groups): Organizational Units (OUs) act as containers for organization and applying Group Policy Objects (GPOs), while Security Groups are built specifically for assigning permissions to shared resources and applications.</li>
</ul>

