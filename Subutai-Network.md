The SubOS networking configuration is a key component of Subutai Social. It allows containers on peers around the world to connect, seeming like they're located on the same LAN.

Many different components combined together to make this system work.

##Resource Host Network
Each physical or virtual Resource Host (RH) should have a direct connection to the network. It should be connected to Internet to communicate with remote peers. 

RHs require a DHCP service on the network. The RH will use it to acquire an IP-Address, the gateway, and DNS-servers. 

###VirtualBox Network
Resource Hosts can be physical or virtual machines on any kind of hypervisor. We created an easy to use installer for all operating systems which defaults to using VirtualBox. These installers will create the virtual machine with a following network configuration:

![VirtualBox Resource host](https://cloud.githubusercontent.com/assets/8612618/19616841/52bba900-9840-11e6-8685-9eddd01a06be.png)

 - the Bridged interface is the main port for getting the RH connected to the LAN and the Internet. 
 - NAT and Host-only adapters are reserved to start working in case the Bridged interface can't be used for normal operation. 

###Roaming
If the system cannot use the Bridged interface, fails to get an address from the DHCP-server or has some other problem, it will automatically reconfigure the network to start working over the VirtualBox NAT network as a reserve.  

The resource host constantly checks network availability and changes network configuration to work with best options available at that moment. It allows us to migrate the RH between networks when users roam and automatically restoring normal operations. This is important if you create a peer on a laptop for example.

###Resource Host Networks
Resource host network organized in the following way:

 - **wan** - network interface used for primary access to the LAN, Internet and other peers and RHs. All traffic from the Resource host or container goes through this interface. 
 - **mng-net** - network interface used for isolated management traffic between Resource hosts, Management server and all participant withing single peer.
 - **nat** - network interface used for providing internet access to containers using NAT technology. 

##Open vSwitch
Open vSwitch on each Resource host is a core of the network. It's allow us to split network into separate virtual bridges with own uplinks and ports.

Fresh installed peer without any environment has following configuration:
```
Bridge wan
    Port mng-net
        tag: 2
        Interface mng-net
            type: internal
    Port wan
        Interface wan
            type: internal
    Port "eth0"
        Interface "eth0"
Bridge lxc-br
    Port nat
        Interface nat
            type: internal
    Port lxc-br
        Interface lxc-br
            type: internal
```

##VLAN
VLAN isolation used in Subutai to prevent accessing containers between independent environments. 

 - One VLAN is used for Management traffic; 
 - Other VLANs can be used for isolating environments;
 - Untagged traffic used for accessing Internet. Additional it used for *offline* containers without environments.

Containers located in a single VLAN called an environment. No communication between different environment allowed. If environment located on different Resource hosts they will be connected using VXLAN tunneling. 

##Management Traffic
Management network isolated in special VLAN. By default it's configured for using VLAN tag `2`. User can change it on all Resource hosts using dedicated configuration file: `/var/lib/apps/subutai/current/vlan`.

Subutai Agent is using this VLAN for communication with the Management server.

##VXLAN
We are using VXLAN tunneling for connecting containers in environment located on different Resource hosts.  
VXLAN tunnel ogranized by Open vSwitch and allows to connect containers in virtual switch like in LAN.

##P2P
P2P network is abstraction level that allows to interact with Resource hosts assuming that all of them connected to the same LAN. 

All problem related to NAT traversing, connecting remote peers without public IP is solved by this component. 

P2P traffic is always encrypted, keys changing implemented by independent system. Environments isolated by using different swarms with different keys for encryption.

If you need connect environment on several remote peers, Subutai will create single P2P swarm on each Resource host. Each Resource host will get new IP-address, that will be used for tunneling traffic between Resource hosts. 

##Containers Network
When containers interacting with each other, they know nothing about location of other container. Inside container all traffic goes like in LAN. Tunneling with VXLAN and P2P is lower level of implementation.  

Each container have only one network interface, connected to the port with environment VLAN in virtual switch. 

All containers in environment have static IP-address defined by the Management server. 

If container created locally, not in environment, it will receive IP-address from DHCP server configured in each Resource host. This container will get access to internet over NAT. This container can be later reconfigured to using defined VLAN. 
 
Network configuration of container implemented using LXC build in start/stop scripts. On starting containers system checks if virtual switch for this container configured and VLAN exists and connects container's port to the particular virtual switch.

##SSH To Container
User can get direct SSH access to any of his containers. This function implemented using following stack of systems: 

 - User creates the same P2P connection (as created for environment) on his computer;
 - Each Resource host forwarding traffic only from p2p interface to the each container based on special port;
 - SSH-server inside container processing this request

This is commonly used by Subuai Tray Application to be simple for user. User just need to choose which container he wants to reach by SSH and click on it in Tray. 