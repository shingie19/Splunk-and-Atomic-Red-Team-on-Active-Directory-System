# Splunk Server on Ubuntu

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
1. <b>Log in</b> to Splunk Free Trials and <b>Downloads</b> on any browser, select Splunk Enterprise > Linux, and click Download Now next to the .deb option.
2. <b>Cancel</b> the browser <b>download, copy</b> the Command Line (wget) link provided on the confirmation page, and run it in your Ubuntu terminal:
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

## Lessons Learned
<ul>
  <li>Static addressing prevents moving targets: If forwarders or syslog sources point to the server, DHCP drift breaks ingestion—locking down a static IP (and checking for conflicting network configs) keeps endpoints       connected.</li>
  <li>RAM and disk sizing matter early: Splunk’s indexing and web UI can quickly expose tight VM allocations, so sizing storage for /opt/splunk and planning headroom for memory pressure pays off before you start ingesting   logs.</li>
  <li>Headless/server installs save overhead: A minimal Ubuntu Server setup (with SSH enabled) avoids GUI bloat and keeps resources focused on indexing and search.</li>
  <li>Non-root and boot-start habits: Running/managing services cleanly and enabling boot-start (splunk enable boot-start) avoids surprises after reboots or permission mismatches.</li>
  <li>Verify before moving on: Checking package state, splunk status/process lists, and index=_internal confirms the daemon is actually healthy rather than just "installed".</li>
  <li>Firewall rules are part of the install: Opening management/UI access (commonly 8000) and any listener ports you choose—and verifying ufw state—prevents "why won't the page load?" detours.</li>
  <li>Receiving is explicit, not automatic: Forwarders won't populate indexes until the server has a receiving port enabled (commonly 9997) and matching inputs/indexes are in place.</li>
</ul>


