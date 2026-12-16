# Kali Linux Attacker Setup

## Machine Details

Hostname: kali 

Operating System:
Kali Linux
Softwares Installed:
- Crowbar

## Configuration Steps

1. Install Kali Linux
2. Configure static IP and test connectivity to the internet 
4. Install Crowbar

   

## Step by Step of the configurations

### 1. Install Kali Linux
<ul>
  <li>Download the KaliLinux iso file from the official website</li>
  <li>Prepare the virtual and allocate the required requirements for the Operating System, Check the system requirements from the official website</li>
  <li>Boot the virtual machine and install the desired operating system</li>
</ul>

### 2. Configure static IP and rename the server
<ul>
  <li>Check the current IP address assigned to the Kali machine by the DHCP server using the "ifconfig" command </li>
  <li>Now configure the preferred static IP from the ethernet interface, change from dynamic DHCP to static IP configuration settings </li>
  <li>Restart the server to effect the changes</li>
</ul>
<details>
  <summery>These are the screenshots of configuration of IP </summery>
  <br>
  <img src= "../screenshots/Kalinet-set.png" alt = "Screenshot" >
  
  <details>
    <summery>Checking the IP settings for the Kali machine </summery>
    <br>
    <img src= "../screenshots/ifconfig.png" alt = "Screenshot" >
  </details>

  <details>
    <summery>Testing Internet connectivityand connection with other machines on the same network with the Kali machine </summery>
    <br>
    <img src= "../screenshots/Kali-test-connectivity.png" alt = "Screenshot" >
  </details>
  
</details>

### 3. Install Crowbar
<ul>
  <li>Update package list using "sudo apt update"</li>
  <li>Then install crowbar using "sudo apt install -y crowbar"</li>
  <li>Verify the installation, by opening the help menu using "crowbar -h"</li>
</ul>


## Lessons Learned
<ul>
  <li>Systems Dependencies Must Come First.Installing Crowbar before ensuring these underlying system tools are present will result in immediate runtime failures</li>
  <li>FreeRDP Version Conflicts (V2 and V3): Modern Linux distributions frequently update to freerdp3-x11, while Crowbar's underlying command structure expects xfreerdp(V2) flags and thus if only freerdp v3 is installed ,  RDP brute-force scans can fail or throw flag-recognition errors.</li>
 
</ul>

