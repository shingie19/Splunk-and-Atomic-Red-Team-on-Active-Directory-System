#Splunk Server on Ubuntu

## Machine Details

Hostname: Ubuntu

Operating System:
Ubuntu
Sofwares Installed:
- Splunk Server

## Configuration Steps

1. Install Ubuntu
2. Configure static IP and change name to the desired one 
3. Install and configure Splunk Server



## Step by Step of the configurations

### 1. Install Ubuntu
<ul>
  <li>Download the Ubuntu iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>

### 2. Configure static IP 
<ul>
  <li>Check the current IP address assigned to the server by the DHCP server using the "ifconfig" command </li>
  <li>Find and choose the interface to edit</li>
  <li>Using nano edit the /etc/netplan/installer-config.yaml add the appropriate configurations then save and exit nano</li>
  <li>Test connectivity to the internet and other devices using the ping </li>
</ul>
<details>
  <summery>These are the screenshots of nano being used on editing network configuration of an interface.</summery>
  <br>
  <img src= "../screenshots/Ubuntu-network-IP.png" alt = "Screenshot" >
  
  <details>
    <summery>Check IP configuration of the Ubuntu machine using 'ifconfig'</summery>
    <br>
    <img src= "../screenshots/Ubuntu-Network-Config.png" alt = "Screenshot" >
  </details>
</details>

  
### 3. Install Splunk and Sysmon  
1. Log in to Splunk Free Trials and Downloads on any browser, select Splunk Enterprise > Linux, and click Download Now next to the .deb option.
2. Cancel the browser download, copy the Command Line (wget) link provided on the confirmation page, and run it in your Ubuntu terminal:
   <br>
   bash
   <br>
   <i>wget -O splunk-enterprise.deb "PASTE_YOUR_COPIED_SPLUNK_WGET_URL_HERE"</i>
   <br>
   
   Use code with caution.

2. <b>Install the Package</b>

   Run dpkg to unpack and install Splunk into the default /opt/splunk directory:
   <br>
   bash
   <br>
   <i>sudo dpkg -i splunk-enterprise.deb</i>
   <br>

   Use code with caution.

4. <b>Start Splunk and Create Admin Credentials</b>

   Start Splunk for the first time while accepting the license agreement:
   <br>
   bash
   <br>
   <i>sudo /opt/splunk/bin/splunk start --accept-license</i>
   <br>
   
   Use code with caution.
   <br>
   • When prompted, enter your desired administrator username and password.

4. <b>Enable Boot-Start (Recommended)</b>

   Configure Splunk to start automatically whenever your Ubuntu server reboots:
   <br>
   bash
   <br>
   <i>sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1</i>
   <br>
   
   Use code with caution.
   <i>(Note: If you run Splunk as a dedicated non-root splunk user, append -user splunk to the command above and ensure sudo chown -R splunk:splunk /opt/splunk is set first.)</i>

6. <b>Configure Firewall & Access Web UI</b>

   If Ubuntu's UFW firewall is enabled, allow traffic on the web interface port (8000) and receiving port (9997) if you plan to ingest logs from Universal Forwarders:
   <br>
   bash
   <br>
   <i>sudo ufw allow 8000/tcp
   <br>
   sudo ufw allow 9997/tcp
   </i>
   <br>

   Use code with caution.

<details>
  <summery>Splunk configuration</summery>
  <br>
  
  <img src= "../screenshots/setup.png" alt = "Screenshot" >
</details>

### 5. Install Atomic Red Team.
<ul>
  <li>Open windows poershel as <b>Administrator</b></li>
  <li>Copy and Paste the following code:
    <br>
    <i>
      Install-Module -Name invoke-atomicredteam,powershell-yaml -Scope CurrentUser
      <br>
      Import-Module invoke-atomicredteam
      <br>
      Set-Location $HOME
      <br>
      Invoke-WebRequest -Uri "https://github.com/redcanaryco/atomic-red-team/archive/refs/heads/master.zip" -OutFile "atomic-red-team.zip"
      <br>
      Expand-Archive -Path "atomic-red-team.zip" -DestinationPath "$HOME" -Force
      <br>
      $PSDefaultParameterValues["Invoke-AtomicTest:PathToAtomicsFolder"] = "$HOME\atomic-red-team-master\atomics" 
    </i>
  </li>
  <li>When prompted to install or trust PSGallery, enter <b>Y</b></li>
</ul>
<details>
  <summery>The screenshot shows part of the installation of Atomic Red Team on Windows 10</summery>
  <br>
  <img src= "../screenshots/ART.png" alt = "Screenshot" >
</details>

## Lessons Learned
<ul>
  <li>For a successful installation of the Atomic Red Team, I had to disable the Windows defender </li>
</ul>


