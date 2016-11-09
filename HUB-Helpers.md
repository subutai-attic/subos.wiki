#HUB Helpers Nodes 
Our current Content Distribution Network (**CDN**) called "HUB Helpers" and provides following services: 

 - Krujun service;
 - P2P control peer nodes;
 - P2P proxy nodes;
 - SSH tunnel nodes;
 - Docker converter;

###Kurjun Service
**Kurjun** is a public repository for the Subutai Social and the Subutai HUB. It's allow users to store Subutai templates, DEB packages and any other files.

It provides additional options for special types of files:

 - For templates it allows following:
   1. Upload Subutai templates to the public place; 
   2. Parse a build in template metadata;
   3. Search the artifact based on this metadata;
   4. Store a digital signature of the template; 
   5. Make the artifact private for the user;
   6. Share private artifacts with other users;
   7. Download Subutai templates via closest CDN node; 
 - For DEB packages it allow following:
   1. Upload any DEB-packages;
   2. Parse DEB-packages metadata; 
   2. Creating APT repository;
   3. Check hash sums of packages;
   4. Access to the APT repository;
 - For raw files it allow following;
   1. Upload any file to the repository;
   2. Store basic metadata information like `owner`, `size`, `id` and `name`;
   3. Download from closest CDN node;

Each HUB user can get a limited space to store personal artifacts in the Kurjun. Current default quota - 2GB. It can be changed by HUB administrator to any value.

All connections to the Kurjun service secured by SSL. 

The Subutai Agent always checks digital signature of the templates during import. It's prevent installing not trusted templates to the Subutai Resource Host. 

Whole Kurjun functionality accessible using REST API. Most of the `read` operation available without authorization. `Write` operation and access to the private data require user authorization and a token.  

User can manipulate scope of the templates using HUB web-interface or Kurjun REST API. Template can be `public`, `shared` or `private`. 

###Kurjun Proxy Nodes

Kurjun nodes spread around the world to optimize performance of downloading artifacts. 

Current Kurjun architecture have following nodes: 

 - Master node - `write`  server, that receive user data. It works for `read` operation as well.
 - Proxy nodes - several cache nodes that works only for `read` data. 

Proxy nodes allows to scale Kurjun horizontally. We can add simple server that will start to serve new users in several minutes. 

Proxy nodes uses the Nginx server to proxy requests and cache responses. It keeps big files in cache to prevent loading data from the master node. 

Special Nginx configuration allows to handle different types of caches separately. Files can be kept for a long time, but REST requests should be fresh enough all the time. 

Nginx allows to proxy files during it's downloading from master node. No need to wait until whole file will be downloaded. User starting getting requested file immediately.    

*Note: Single Master architecture have evident problems. We are planning to replace it with multi-master architecture.*

###P2P Nodes
P2P control peers and proxies located on the same nodes of the HUB Helpers. It allow to use closest node to the user to reduce latency. 

Proxy nodes allow user to be connected even through NAT or firewalls. Several such nodes adds load balancing capability and increasing redundancy. With growing number of users we can just add number of such nodes keeping system stable. 

Failure of single node does not break the whole system. Other nodes can keep working picking up users from broken node. 

###Docker Converter
Since we have converter that allows us to use Docker images in Subutai, we need to be able to process user's requests for conversion images and uploading it to Kurjun. 

Docker to Subutai converter download docker-image from the http://hub.docker.com, extracting rootfs with whole filesystem and creates Subutai container with this rootfs. The converter exports this container as Subutai template and uploads it to the Kurjun to allow users use it in their environments. 

###SSH tunnels

One of the Hub helper's function is to provide an easy way to bypass any network limitation for host direct access, such as NAT or firewalls. SSH tunnels is a standard system feature that implemented in Subutai architecture as universal way to open direct connection between two hosts - Subutai server and Hub helper node. Let's consider usual scenario: 

  ![pic_1](https://cloud.githubusercontent.com/assets/13515865/19797509/52826e98-9d0d-11e6-997f-59c9ecd8c124.png)

Picture above shows typical home network scheme where destination host located behind router/firewall what makes impossible to have an access from the outside Web to this host. Since Subutai is about sharing resources, having an easy access to any host is a key requirement, so SSH tunnels were adapted as a solution here.
Most common scenario for tunnels usage is a providing direct access to Subutai Web UI on host registered in Hub. Picture below describes tunneling algorithm:   

![pic_2](https://cloud.githubusercontent.com/assets/13515865/19917754/38af4ef0-a0f0-11e6-8ece-2fcb77f6cce6.png)

1 - User requests access to Subutai Web interface on host registered in Hub  
2 - Target host periodically retrieves data from Hub server and sees request for tunnel creation  
3 - Target host initializes tunnel connection to Hub helpers network with specified parameters (ttl, ports) and sends information about new tunnel back to Hub  
4 - User receives tunneled access to target host using information from Hub  

Besides described "Hub" scenario, tunnels may be used to organize SSH access to containers through Subutai host network interface and other cases when traditional network limitations could cause resources inaccessibility.

In the system, Subutai tunnel functionality exposed through CLI tunnel command which described [here](https://github.com/subutai-io/subos/wiki/Tunnel).
     
#### How Subutai tunnel works

Subutai tunnel mechanism consists of three components: SSH, CLI, Hub helpers

[SSH](https://en.wikipedia.org/wiki/Secure_Shell) is a most common protocol and utility for remote access in Linux world. Besides usual function to provide an access to remote server, SSH has an option to create [tunnels](https://en.wikipedia.org/wiki/Tunneling_protocol#SSH); Subutai tunnel functionality is fully based on this SSH feature with just some pre-configured and automated steps, such as authorization, tunnel state tracking, ttl, etc.

Subutai CLI [binding](https://github.com/subutai-io/subos/wiki/Tunnel) is intended to provide the control over following tunnel options:
 - destination which should be exposed through the tunnel
 - **global** tunnel will be created from on of the Hub helper nodes to the destination address, whereas **local** tunnel - from Subutai host to the destination address
 - **permanent** tunnel will exist until deletion command won't be called, **temporary** tunnel has its time-to-life and terminates after specified period of time

Hub helper is a part of Subutai CDN and one of the responsibility of it is to accept SSH tunnel connections. All helper nodes has special user account configured to have only one allowed operation - open tunnel connection; when "global" flag specified in tunnel creation command, CLI uses Hub helper user credentials to initialize tunnel connection.        

In conjunction, all these mechanisms intended to provide nice and easy way for Subutai users to access owned container, peer or host, ignoring network-specific difficulties and limitations

### Hub helper DNS configuration

Subutai CDN has a single domain name which is being used to access all its functions: **cdn.subut.ai** - it is crucially important to have this domain accessible and services on this domain responsive. 
To make Subutai services equally well-accessible for all users around the world, Hub helpers are distributed in different, geographical regions, including North America, Europe and Asia. CDN domain name is supported by Amazon Route53 and configured to resolve appropriate IP addresses according to the latency between request source and server locations, i.e. user in Germany will be forwarded to European Hub helper, whereas US user hits server in South America. Besides 24/7 CDN health monitoring, to ensure reliable and uninterrupted Subutai services access, Route53 tracks each node availability and, in case if service fails to response properly, all requests automatically being forwarded to other nodes in CDN.
 

