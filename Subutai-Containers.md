**Document is still in development**




### Subutai containers

#### Introduction  
Container is a main component of whole Subutai architecture; based on Linux containers, Subutai have several own wrapper layers built around LXC which will be described in this article.  

Here are a few words which better to be described before we start:  
 
* **Resource Host**, **RH** - host with installed Subutai snap package (package includes Agent, LXC, OVS, BTRFS, etc.) which can run containers
* **Management** - Java application deployed inside Subutai container which main purpose is to control Resource host, Peer, Environment, etc. Single Management container can control multiple Resource hosts. Management has web-interface which is accessible on `https://<Resource Host IP>:8338`  
* **Peer** - logical unit which necessarily includes one Management container and at least one Resource host connected to this Management. All Resource hosts in the same LAN automatically connects to Management if it exists in this network and forms Peer. Each new Resource host connected to Management (except Resource Host, where Management located itself) should be manually approved in Management Web UI.   
* **Environment** - logical structure formed by a set of common characteristics, such as single environment ID, P2P swarm and VLAN. Environment can be distributed to multiple resource hosts in single peer as well as to multiple peers and all containers inside this environment will have direct network access to each other; doesn't matter how "far" they are actually located.

#### Filesystem
Subutai container uses Btrfs copy-on-write filesystem as backend because of such abilities as creating snapshots, subvolumes, flexible quota mechanism, etc. Snapshoting is a base feature for Subutai templates and backups, it allows us to have containers with almost zero size on disk and create tens of continers copy in a seconds. Subvolumes provides more flexibility and reliability in user data storing - each container has its own separate partition and, moreover, each container's main mountpoints are separated into subvolumes. Finally, quota mechanism provides us a way to comfortably tune allowed size for each of those subvolumes. All these functions and mechanism leads Subutai to reliable and effecient way of resource sharing and data management.

//Not finished yet    

     
#### Network
Subutai Network is a big topic and it deserves a separate [page](https://github.com/subutai-io/subos/wiki/Subutai_Network)

#### Templates  
Template is one of the basic element of Subutai architecture around which other functions are built. Name "template" clearly enough describes the role of this element - any product, doesn't matter how complex it is, may be presented as Subutai template file which can be quickly distributed and deployed within minutes on any Subutai host all over the Earth.  
Template installation possible through Subutai CLI and executes with a single command - [import](https://github.com/subutai-io/subos/wiki/Import). All other underlying operations, consistency and security checks, hierarchy preparation will be performed automatically and as a result, after a few minutes (or seconds, depends on Internet connection bandwidth) template will be deployed in system. After message about successful finish, template is ready to be [cloned](https://github.com/subutai-io/subos/wiki/Clone): `subutai clone ceph c1`.    
New Subutai template can be built on top of existing one; they will be called child and parent accordingly. This hierarchy allows anyone easily create its own template without doubts about properly configured base system. Besides, it gives big advantage in disc space usage: deployment of 10 containers with Hadoop requires only one root template, whereas 10 running instances will be just copy-on-write "clones" of this template.  
Currently, Subutai has three root templates ("master" - Ubuntu 14.04, "ubuntu16" - Ubuntu 16.04 and "debian" - Debian 16.04) and many different commonly used products based on those parents. 

//Here need to show the difference between promote and export

Technically, template file is an archive with following content:
- Btrfs "deltas" is a set of binary files which are just difference between parent and child filesystems, result of `btrfs send` command.
- Configuration file with standard LXC and additional Subutai values related to network configuration, pre-start hooks, custom mountpoint, etc.
- "Packages" file which includes list of additionally installed debs comparing with parent's system. This information may be useful if user want to know how certain template was prepared.  

This archive may be easily prepare using Subutai [export](https://github.com/subutai-io/subos/wiki/Export) command. The algorithm is following:  

1. Create new container using certain parent template, for example: `subutai clone openjre8 j1`
2. Attach to new, `lxc-attach j1` and make required changes
3. Quit container and run `subutai export j1`. That's it, template archive will be ready in a moment. 
 
Export command will do all filesystem, networking and other operations transparently.   

// Few sentences about template archive distribution 


#### Security
- (Un)privileges   
- System level security
- Closed ports and SSH pass  
  
#### Monitoring
What monitored?  
How monitored?

#### Quotas
What can be quoted?  
How it works? 
