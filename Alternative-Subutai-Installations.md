Installing on Physical Machines
--------

This HowTo steps you through a peer installation with two physical machines acting as resources hosts:

1. physical machine resource host running the management server container host  
2. another physical machine resource host to add additional resources to your peer

Physical machine requirements:
* CPU: Core i3 or higher  
* HDD: 8GB or more  
* HDD2: 8GB or more  
* MEMORY: 2GB or more  
* NICS: 1

First we install Snappy Ubuntu OS on both physical machines:  

**Step No** | **Description** | **Commands**
--- | --- | ---
1|Prepare USB flash with Ubuntu Desktop (for live boot - not installation)||
2|Boot physical machine with Ubuntu Desktop (live boot)||
3|Get snappy image|`wget http://releases.ubuntu.com/15.04/ubuntu-15.04-snappy-amd64-generic.img.xz`|
4|Burn HDD with Snappy image|unxz -c ubuntu-15.04-snappy-amd64-generic.img.xz<br />sudo dd of=/dev/sdX bs=32M<br />where `sdX` - you first HDD
5|Sync to apply all changes with HDD|`sync`<br />`reboot`.

**NOTE** If you can dd and setup the boot into Snappy without using a surrogate live CD then all the power to you. 

### Next we install snappy packages.  

Snappy package for management looks like:  
`subutai_4.0.6_amd64-dev.snap`  

**Step No**|**Description**|**Command**
--- | --- | ---
1|get snappy package|`wget https://eu0.cdn.subut.ai:8338/kurjun/rest/file/get?name=subutai_4.0.6_amd64-dev.snap -P /tmp` |
2|install snappy package|`sudo snappy install --allow-unauthenticated /tmp/subutai_4.0.6_amd64-dev.snap`
3|create btrfs file system for DATA<br />(for example we second HDD is /dev/sdc)|`sudo btrfsinit /dev/sdc`
4|Optional:<br />if we don't need Snappy auto-upgrade we can turn it off|`systemctl stop snappy-autopilot.service`<br />`systemctl disable snappy-autopilot.service`<br />`systemctl stop snappy-autopilot.timer`<br />`systemctl disable snappy-autopilot.timer`<br />`mount -o remount,rw /`<br />`rm -rf /lib/systemd/system/snappy-autopilot.timer`<br />|
5|Import Management|`subutai import management`

On `import` the command will show you the address of the Subutai Social Web Console and default login credentials.
```
root@rh1474266321:~# subutai import management
INFO[2016-11-07 04:48:44] [Importing management]
INFO[2016-11-07 04:48:44] [Version: 4.0.6, branch: dev]
INFO[2016-11-07 04:48:44] [Template's owner signature verified]
INFO[2016-11-07 04:48:44] [Unpacking template management]
INFO[2016-11-07 04:48:46] [Installing template management]
INFO[2016-11-07 04:48:52] [********************]
INFO[2016-11-07 04:48:52] [Subutai Management UI will be shortly available at https://172.31.2.211:8443]
INFO[2016-11-07 04:48:52] [login: admin]
INFO[2016-11-07 04:48:52] [password: secret]
INFO[2016-11-07 04:48:52] [********************]
```   

**Network configuration:**
Agent process tries to get address from DHCP server on your network.

Your installation is complete.  
Visit [Quick start page](https://subutai.io/getting-started.html) to learn more about Subutai Social Web Console.


Installing on Other Hypervisors
--------

The only difference with installing on other hypervisors and bare metal machines is just the Snappy installation and adding the extra disk through mechanisms offered by the hypervisor.

You can use OVA based Snappy image to create the VM on the target hypervisor. More information you can find [Here](https://insights.ubuntu.com/2015/01/15/snappy-ubuntu-core-now-on-the-hypervisor-of-your-choice-with-ova/).

1. Create a new virtual machine on the Hypervisor using this [OVA file](https://insights.ubuntu.com/2015/01/15/snappy-ubuntu-core-now-on-the-hypervisor-of-your-choice-with-ova/)
2. Add an extra hard drive to the new virtual machine
3. Start up the virtual machine, setup a btrfs partition and install the snap just as you would above for a physical machine installation:

**Step No**|**Description**|**Command**
--- | --- | ---
1|get snappy package|`wget https://eu0.cdn.subut.ai:8338/kurjun/rest/file/get?name=subutai_4.0.6_amd64-dev.snap -P /tmp` |
2|install snappy package|`sudo snappy install --allow-unauthenticated /tmp/subutai_4.0.6_amd64-dev.snap`
3|create btrfs file system for DATA<br />(for example we second HDD is /dev/sdc)|`sudo btrfsinit /dev/sdc`
4|Optional:<br />if we don't need Snappy auto-upgrade we can turn it off|`systemctl stop snappy-autopilot.service`<br />`systemctl disable snappy-autopilot.service`<br />`systemctl stop snappy-autopilot.timer`<br />`systemctl disable snappy-autopilot.timer`<br />`mount -o remount,rw /`<br />`rm -rf /lib/systemd/system/snappy-autopilot.timer`<br />|
5|Import Management|`subutai import management`
On `import` the command will show you the address of the Subutai Social Web Console and default login credentials.

```
root@rh1474266321:~# subutai import management
INFO[2016-11-07 04:48:44] [Importing management]
INFO[2016-11-07 04:48:44] [Version: 4.0.6, branch: dev]
INFO[2016-11-07 04:48:44] [Template's owner signature verified]
INFO[2016-11-07 04:48:44] [Unpacking template management]
INFO[2016-11-07 04:48:46] [Installing template management]
INFO[2016-11-07 04:48:52] [********************]
INFO[2016-11-07 04:48:52] [Subutai Management UI will be shortly available at https://172.31.2.211:8443]
INFO[2016-11-07 04:48:52] [login: admin]
INFO[2016-11-07 04:48:52] [password: secret]
INFO[2016-11-07 04:48:52] [********************]
```

**Network configuration:**
Agent process tries to get address from DHCP server on your network.

Your installation is complete.  
Visit [Quick start page](https://subutai.io/getting-started.html) to learn more about Subutai Social Web Console.
