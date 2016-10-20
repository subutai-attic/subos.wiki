* [**Btrfs**](https://btrfs.wiki.kernel.org/index.php/Main_Page) is being used as SubOS' container fs - Subutai actively utilize Btrfs' snapshots and subvolumes for it's key concepts and different features.

* [**Lxc**](https://linuxcontainers.org/lxc/introduction/), [**LxcFS**](https://linuxcontainers.org/lxcfs/introduction/), [**CgManager**](https://linuxcontainers.org/cgmanager/introduction/) provides Linux container virtualization interfaces to allow Subutai components manipulate such kernel mechanisms as control groups, namespaces, etc.  

* [**Nginx**](https://nginx.org/en/), [**Curl**](https://curl.haxx.se/), [**Dnsmasq**](http://www.thekelleys.org.uk/dnsmasq/doc.html) these well-known system components serves Subutai networking needs. For example, nginx provides reverse proxy functionality to access web-servers deployed in users' environments, dnsmasq is responsible for DNS service for containers and DHCP service for Subutai resource hosts. 

* [**InfluxDB**](https://influxdata.com/) is being used as Subutai's time-series database to store and manage monitoring data from both physical and virtual hosts.

* [**OpenvSwitch**](http://openvswitch.org/), [**p2p**](https://github.com/subutai-io/p2p) these two components are Subutai's networking core; first one is being used for inter-container communication whereas second one is responsible for networking between remote resource hosts. To provide reliable connection for all Subutai components, networking model is based on such key concepts as full-mesh, peer-to-peer communication, ssl encryption, gre-tunnels, etc.   

* [**Subutai Agent**](https://github.com/subutai-io/base/tree/master/agent) is a daemon written in Golang whose main task is receive commands from Subutai Social management container and execute it on resource hosts, but, behind such simple task hidden lots of complex procedures like bidirectional ssl communication, gpg message encryption, different health and security checks, etc.   

* [**Subutai CLI**](https://github.com/subutai-io/subos/wiki/CLI) is a set of commands which meant to provide control interface for different system components such as LXC, BTRFS, OVS, etc. CLI mainly purposed to be an abstraction layer between system and SS Management application, but also may be helpful for manual usage   