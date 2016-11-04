Subutai peer consist of 2 physical machine:  
1. physical machine for management server  
2. physical machine for resource host  

Physical machine for management server requirements:  
* CPU: corei3 or higher  
* HDD: 8GB or more  
* HDD2: 8GB or more  
* MEMORY: 2GB or more  
* NICS: 2

Physical machine for resource host requirements:  
* CPU: corei3 or higher  
* HDD: 8GB or more  
* HDD2: 8Gb or more (for DATA)  
* MEMORY: 2GB or more  
* NICS: 1  

So first we install snappy ubuntu OS on physical machines. Below steps applied for both management and resource host machines:  

**Step No** | **Description** | **Commands**
--- | --- | ---
1|Prepare USB flash with Ubuntu Desktop||
2|Boot physical machine with ubuntu desktop||
3|Get snappy image|wget http://releases.ubuntu.com/15.04/ubuntu-15.04-snappy-amd64-generic.img.xz|
4|burn HDD with snappy image|unxz -c ubuntu-15.04-snappy-amd64-generic.img.xz | sudo dd of=/dev/sdX bs=32M
5|Sync to apply all changes with HDD|sync


Next we install snappy packages.  
Snappy package for management looks like:  
`subutai-mng_4.0.0_amd64.snap`  
management package  configures eth0 as external NIC for web management and eth1 as internal LAN NIC with IP 10.10.10.1, so that Resource hosts witl get IPs from 10.10.10.10 to 10.10.10.255

Snappy package for  resource host  looks like:  
`subutai_4.0.0_amd64.snap`

### So steps for management:
**Step No**|**Description**|**Command**
--- | --- | ---
1|get snappy package for MGMT||
2|install snappy package|`sudo snappy install --allow-unauthenticated subutai-mng_4.0.0_amd64.snap`
3|set environment variables|`sudo bash -c "echo 'Defaults secure_path="/apps/subutai/current/bin:/apps/subutai-mng/current/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"' > /etc/sudoers.d/subutai"`
4|create btrfs file system for DATA<br />(for example we second HDD is /dev/sdc)|`sudo btrfsinit /dev/sdc`
5|Optional:<br />if we don't need Snappy auto-upgrade we can turn it off|`systemctl stop snappy-autopilot.service`<br />`systemctl disable snappy-autopilot.service`<br />`systemctl stop snappy-autopilot.timer`<br />`systemctl disable snappy-autopilot.timer`<br />`mount -o remount,rw /`<br />`rm -rf /lib/systemd/system/snappy-autopilot.timer`<br />|
6|reboot to apply changes|`reboot`

Next, connect machines like below:  
![connection](https://cloud.githubusercontent.com/assets/1177402/20005649/a2f3ab48-a2bd-11e6-85a4-9087bdd11ac6.png)  
As a result we have subutai peer on physical machines.


To register agents with Subutai Console, go to Resource Nodes section:
![Approve](https://cloud.githubusercontent.com/assets/1177402/20005683/c626863a-a2bd-11e6-8b8b-365218d2a6c4.png)  
Click the Approve button, and the agent should connect to the Subutai Console shortly after that.


You can check that the agent has connected by going to Console and unfolding the Select Peer dropdown combobox in the top right corner:
![HostCheck](https://cloud.githubusercontent.com/assets/1177402/20005712/eb5c4dfe-a2bd-11e6-8045-cd6044439e57.png)