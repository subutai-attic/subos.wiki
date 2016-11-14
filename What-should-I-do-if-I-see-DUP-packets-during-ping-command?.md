### What should I do if I see DUP packets during ping command? 
If you are using VirtualBox for Subutai Peer with wireless bridged adapter (WiFi), you would see duplicate (DUP) responses in ping command from Subutai Resource Host or Container Host, because of specific [wireless network work in VirtualBox] (https://www.virtualbox.org/manual/ch06.html#network_bridged). 
Duplicate packets generated if on host system allowed packets forwarding. You can check if forwarding enabled by following command, where value 1 mean that forwarding enabled: 
```
ubuntu@subutai:~$ sysctl -a | grep net.ipv4.ip_forward
net.ipv4.ip_forward = 1
```
To disable forwarding you can use following command:
```
ubuntu@subutai:~$ sudo sysctl net.ipv4.ip_forward=0
net.ipv4.ip_forward = 0
```
This command will work until the next reboot.

You can add permanent disabling of packet forwarding to your system adding following line to the file in `/etc/sysctl.d/` directory, like this:

`root@subutai:~# echo "net.ipv4.ip_forward=0" >> /etc/sysctl.d/99-sysctl.conf`

***

> Be aware that forwarding can be required on your system for some other tasks. 

> Disabling this forwarding could break some services. 