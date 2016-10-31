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

###SSH Tunnels

##HUB Helpers Nodes Location