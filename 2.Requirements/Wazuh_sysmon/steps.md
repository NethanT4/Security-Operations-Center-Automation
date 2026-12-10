Setting up a home or security lab with VirtualBox (hypervisor), Sysmon (Windows event logging), and Wazuh (security monitoring / SIEM) typically follows this architecture:Install VirtualBox on your host machine.Create two virtual machines (VMs): a Linux VM for the Wazuh server (Indexer + Manager + Dashboard) and a Windows VM for the endpoint/agent.Install Sysmon on the Windows VM to capture detailed process, network, and file events.Install the Wazuh Agent on the Windows VM and configure it to forward Windows and Sysmon logs to the Wazuh server.
Part 1: Install VirtualBox1.Enable Virtualization in BIOS/UEFI:Prerequisite.Restart your computer, enter BIOS/UEFI settings, and make sure Intel VT-x or AMD-V is enabled.Verification: Open Task Manager (Windows) > Performance tab > CPU, and confirm Virtualization shows as Enabled.
2.Download and Run the Installer:5-10 min.Download the installer for your host OS from virtualbox.org. Run the .exe (Windows) or .dmg (macOS) installer, accept prompts (including network adapter prompts), and finish setup.Verification: Launch Oracle VirtualBox from your Start menu or Applications folder and confirm the main manager window opens cleanly.
3.Create Your Lab VMs:15-30 min.Create a Linux VM (such as Ubuntu Server) for Wazuh with at least 4 GB RAM (8 GB recommended for all-in-one Wazuh) and 20-40 GB disk, plus a Windows VM for testing. Use Bridged Adapter or Host-Only / NAT Network so the Windows VM can reach the Wazuh server's IP address.Verification: Both VMs boot to their OS login screen and can ping each other over the network.

Part 2: Install Sysmon on the Windows VMSysmon runs as a background service and driver on Windows to log granular activity into the Windows Event Log.  
 1.Download Sysmon and a Configuration File:5 min.Download Sysmon from Microsoft Sysinternals and extract the ZIP archive to a folder such as C:\Sysmon. Download a Sysmon XML configuration file (such as sysmonconfig-export.xml from SwiftOnSecurity's GitHub repository) and save it inside C:\Sysmon.Verification: Confirm both the Sysmon executable (Sysmon64.exe or sysmon.exe) and your .xml config file exist in C:\Sysmon.
 2.Install Sysmon as a Service:2 min.Open PowerShell or Command Prompt as Administrator, change to C:\Sysmon, and run:DOScd C:\Sysmon
sysmon64.exe -accepteula -i sysmonconfig-export.xml
Verification: Run Get-Service sysmon* in PowerShell and confirm the service status is Running.

3.Verify Sysmon Logs in Event Viewer:2 min.Open Event Viewer and navigate to Applications and Services Logs > Microsoft > Windows > Sysmon > Operational.Verification: You see recent Sysmon event IDs (such as Event ID 1 for Process Create or Event ID 3 for Network Connect) being recorded.

Part 3: Install Wazuh (Server + Windows Agent)A. Install the Wazuh Server (on the Linux VM)For a single-node lab on Linux, run Wazuh's official quick-start installation script as root or with sudo (check Wazuh's documentation for the latest wazuh-install.sh version):Bashcurl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
Verification: When the script finishes, it prints the Wazuh dashboard URL, admin username, and generated password. Open the URL in your browser and log in, or run sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard to verify all services are active.

B. Install the Wazuh Agent (on the Windows VM)In the Wazuh Dashboard, go to Agents > Deploy new agent (or download the Windows .msi installer from Wazuh's official packages page) and note your Wazuh server IP address.Install the Wazuh agent .msi on the Windows VM (or run the generated install command in an elevated PowerShell/CMD prompt, setting WAZUH_MANAGER to your Linux VM's IP).

Start the Wazuh service:DOSNET START WazuhSvc
Verification: In the Wazuh Dashboard under Agents, your Windows VM appears with an Active status.C. Forward Sysmon Events to WazuhOn the Windows VM, open C:\Program Files (x86)\ossec-agent\ossec.conf in a text editor as Administrator.Add a <localfile> block inside <ossec_config> for the Sysmon Operational log:XML<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
Restart the Wazuh agent so it picks up the change:DOSNET STOP WazuhSvc && NET START WazuhSvc
Verification: Open a command prompt or PowerShell window on the Windows VM, run a benign command like ping 8.8.8.8, and check Threat Hunting / Security Events in the Wazuh Dashboard for incoming Sysmon events.