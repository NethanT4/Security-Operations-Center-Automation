Download the Ubuntu Server 22.04 or 24.04 ISO from Ubuntu's website.

In VirtualBox, power off your old Wazuh OVA (so both VMs don't eat all your RAM).
Click New in VirtualBox and create a fresh VM:
Name: Wazuh
ISO Image: your downloaded Ubuntu Server ISO
RAM: 8 GB (4 GB minimum if your laptop is low on RAM)
CPUs: 2–4
Disk: 40–50 GB
Network: Bridged Adapter (or NAT Network / Host-Only so your Windows VM can reach it)
Boot it, finish installing Ubuntu Server, and log in.

Run these commands:
bash
sudo -i
apt update && apt install -y curl
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
bash ./wazuh-install.sh -a


When it finishes, copy the printed admin password and run ls — you'll see the exact same:
snap  wazuh-install-files.tar  wazuh-install.sh