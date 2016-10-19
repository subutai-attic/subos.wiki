### USAGE:

subutai [global options] command [command options] [arguments...]

### COMMANDS:
***
#### Attach
`attach [options] <container name>` - attach to container

Options:

    -c	attach with clear environment 
    -x	use x86 personality
    -r	connect as regular user

Example: 

     subutai attach container1

Description:

Allows user to use container's TTY. `<container name>` - should be available running Subutai container, otherwise command will return error message and non-zero exit code. 
This command is **not fully implemented**, please use `lxc-attach <container name>` command instead.

___  
#### Backup
`backup [options] <container name>` - backup Subutai container

Options:

    --full	make full backup  
    --stop	stop container at the time of backup

Example:

    subutai backup container1

Description:

Subutai backup is a snapshots of each container's volume which are stored in `/mnt/backups/container_name/datetime/` directory.  
Full backup creates delta-file of each BTRFS subvolume.  
Incremental backup (default) creates delta-file with diff of changes between current and last snapshots.  
All deltas are compressed to archives in `/mnt/backups/` directory (container_datetime.tar.gz or `container_datetime_Full.tar.gz` for full backup).  
Besides, changelog file can be found next to backups archives (container_datetime_changelog.txt or container_datetime_Full_changelog.txt) which contains a list of changes between two backups.

___
#### Batch
`batch -json <json command>` - batch commands execution

Example: 

    subutai batch -json '[{"action": "clone", "args": ["master", "container1"]}, {"action": "clone", "args": ["master", "container2"]}]'

Description:

Batch binding provides a way to perform multiple Subutai commands passed in one JSON message. Initially, purpose of this command is internal SS <-> Agent communication, but still it may be performed manually. Response from batch command returns in JSON  with array elements separated for each command from request.  

___
#### Clone
`clone [options] <template> <container>` - clone Subutai container

Options:  

    -i "<IPv4>/<mask> <vlan tag>"	            set container IP address and VLAN
    -e <string id>	                            set environment id for container    
    -t <string token>	                        token to verify with MH  

Examples:
  
    subutai clone master container1
    subutai clone -i "192.168.0.200/24 10" zabbix z1

Description:

Clone command creates new `<container>` from Subutai `<template>`. If template is not deployed in system, Subutai first try to import it and if import succeed, then creates clone. By default, clone will have NAT-ed network interface with IP address received from Subutai DHCP server, but this behavior can be changed with command options described below.
  
If `-i` option is defined, separate bridge interface will be created in specified VLAN and new container will receive static IP address.  
Option `-e` writes identity string inside new container to match it with certain environment.  
Option `-t` is intended to check origin of new container creation request during environment build.

Available clone options are useless for manual usage without confidence in their purpose. Use default clone format without additional options to create new Subutai container. 

___
#### Cleanup

`cleanup <vlan tag>` - complete cleanup from any signs of Subutai environment

Example:
  
    subutai cleanup 101

Description:

Cleanup command takes environment VLAN tag as only argument and perform different operations for all related to this tag components, such as containers and network interface deletion, proxy server reconfiguration, statistics cleanup, etc.   

___
#### Config DEPRECATED
should be removed
___
#### Daemon
`subutai daemon` - start Subutai agent

Description:

Daemon command starts Subutai agent process which intends to establish connection with SS Management server.

!!! Link to page with Agent documentation !!!

___
#### Demote
`demote [options] <template>` - demote Subutai template

Options:

    -i "<IPv4>/<mask>"	   IP address
    -v <string id>	       VLAN tag

Examples:

    subutai demote master
    subutai demote -i "10.10.0.100/24" openjre8

Description:

Subutai template is a container with several specific differences, such as read-only filesystem, standard configuration file, absent network component, etc. Obviously, template can not be started and run without "converting" it to regular container - this is exact "demote" command purpose.  
Demoted container will use NAT network interface and dynamic IP address if opposite options are not specified.

___
#### Destroy
`destroy <instance>` - destroy Subutai container or template

Example:

    subutai destroy container1

Description:

Simply destroys everything related to certain Subutai instance (container or template): data, network, configs, etc.  
Destroy command always run each step in "force" mode to provide reliable deletion result; even if some instance components were already removed, destroy command will perform all operations again ignoring possible underlying errors.   

___
#### Export
`export [options] <container>` - export Subutai container

Options:

    -v <string version>	    template version
    -s <string size>	template preferred size ("tiny", "small", "medium", "large", "huge")

Examples:

    subutai export container1
    subutai export -v 1.0.1-beta -s medium container2

Description:

Export prepares template archive located at `/mnt/lib/lxc/tmpdir/` path which can be moved to another Subutai peer and deployed as ready-to-use template or uploaded to Subutai template global repository to make it widely available.  
Export consist of two steps: container promotion to template (see "promote" command) and template packing to archive.  
Options which possibly may be passed to export operation, intends to write custom config values to template metadata to provide additional information about template: preferred size will be used by SS Management to build environment from this template, version may be specified in import command to use certain version of template

___
#### Import
`import	[options] <template>` - import Subutai template

Options:

    --torrent	         use BitTorrent for downloading (experimental)
    -v <string version>	 template version
    -t <string token>	 token to access private templates in global repository

Examples:

    subutai import master
    subutai import -v 4.0.2-dev management

Description:

Import command deploys Subutai template on server. Import algorithm works with both: global template repository and local directory to provide more flexibility in work with official and custom templates. Official templates in global repository has higher priority for import operation than custom artifacts.  
If Subutai server working without Internet access or it is not possible to upload custom template to repository, filesystem path `/mnt/lib/lxc/tmpdir/` should be used as local repository; import checks this directory if requested template or repository itself is not available.  
Also, import binding is responsible for security matters of underlying operations. Besides using strict SSL connection check between Subutai and server, each template in global repository has it's own MD5 hash sum signed with author's GPG key. Import executes different integrity and authenticity checks of template transparent to the user to protect system from all possible risks related to data transfer over the network.  
Template version may be specified as option `-v` to import command. By default import retrieves latest available template from repository.  
Repository supports public, shared and private type of files. Import without specifying repository secure token has access only to public templates.  

`subutai import management` is a special operation which differs from import of another templates. Besides usual template deployment, "import management" demotes template, starts container, transforms host network, forwards few host ports, etc.

!!! Link to doc with detailed import explanation !!!   

___
#### Hostname
`hostname <old name> <new name>` - Set hostname of container or host

Example:

    subutai hostname container1 c1

Description:

Hostname command changes container or host configs to apply new name for host. Used for internal SS purposes.

___

#### List
`list [options]` - list Subutai instances

Options:

    -c	containers only
    -t	templates only
    -i	detailed container info
    -a	with ancestors
    -p	with parent

Examples:

    subutai list -i
    subutai list -t -p

Description:

List command shows Subutai instances with different information, such as IP address, parent template, etc.

___
#### Management_network
`management_network <detect|tunnel|p2p> [options]` - configure Subutai management network

Options:

    --listtunnel|-l DEPRECETAD
    --createtunnel|-c DEPRECETAD
    --listvnimap|-v DEPRECETAD
    --createvnimap|-m DEPRECETAD

    detect:
        find and print external IP which should be used to access the host

    tunnel:
        --create <string name> --remoteip <IP address> --vlan <VLAN tag> --vni <value>  
                                  create VXLAN tunnel
        --delete <string name>	  delete tunnel
        --list		              list of tunnels
        	  
    p2p:
        -c <iface name> <swarm hash> <swarm key> <key ttl> <local IP> <port range>  
                                           create p2p instance
        -d <swarm hash>                    delete p2p instance
        -u <swarm hash> <new key> <ttl>    update p2p instance encryption key
        -l                                 list of p2p instances
        -p <swarm hash>	                   list of p2p swarm participants
        -v	                               print p2p version

Examples:

    subutai management_network detect
    subutai management_network tunnel --create vxlan1 --remoteip 10.220.22.2 --vlan 100 --vni 12345
    subutai management_network p2p -c p2p-net1 swarm-12345678-abcd-1234-efgh-123456789012 0123456789qwertyu0123456789zxcvbn 1476870551 10.220.22.1 0-65535 

Description:

Management_network binding purpose is to configure and manage network infrastructure for containers environment. Main two components of such network are p2p swarm and vxlan tunnel; first, p2p swarm is being created where all hosts of target environment is included as peer-to-peer node and then vxlan tunnels unite all containers so they can access each other just like they are working in same LAN.  
Management_network binding is not designed to be manually used, careless use of this command may disrupt existing networks.

___
#### Metrics
` metrics -s <start date> -e <end date> <instance>` - get instance metrics

Examples:

    subutai metrics localhost -s "2016-10-18 09:00:00" -e "2016-10-18 10:30:00"
    subutai metrics container1 -s "2016-10-12 04:30:00" -e "2016-10-18 22:40:00" 

Description:

Metrics command retrieves monitoring data from time-series database deployed in SS Management container. Statistics is being collected by Subutai daemon and includes such common information as CPU utilization, network load, RAM and disk usage for both containers and hosts. Since database is located on SS Management, hosts which are not a part of Subutai peer has no this information.  
Data aggregation in time-series database has following configuration:
- last hour statistic is stored "as is"
- last day data aggregates to 1 minute interval
- last week is in 5 minute intervals
  
After 7 days all statistics is being overwritten by new incoming data

___
#### Network
DEPRECATED(?)

___
#### Promote
`promote <container>` - promote Subutai container to template

Example:

    subutai promote container1

Description:
Promote command turns Subutai container into template which may be cloned with "clone" command. Promote includes several simple steps, such as dropping container configuration to default values, writing down list of installed packages (this step requires target container to be running), setting container filesystem to read-only mode.     

___
#### Proxy
`proxy <add|check|del> <vlan tag> <options>` - Subutai reverse proxy configuration

Options:

    Add:
    --domain|-d <string domain>	    add domain to VLAN
    --host|-h <string IP>	        add host to domain on VLAN
    --policy|-p <string policy>	    set load balance policy (rr|lb|hash)
    --file|-f <path to .pem file>	pem certificate file
   
    Del:
    --domain|-d			    delete domain from VLAN
    --host|-h <string IP>	delete host from domain on VLAN

    Check:
    --domain|-d			    check domain on VLAN
    --host|-h <string IP>	check hosts in domain on vlan

Examples:

    subutai proxy add 100 -d example.com
    subutai proxy check 100 -d
    subutai proxy add 100 -h 10.10.0.20
    subutai proxy check 100 -h 10.10.0.20
    subutai proxy del 100 -d

Description:

Proxy binding is intended to provide configuration interface of Subutai reverse proxy to SS Management. Each proxy subcommand works with config patterns: adding, removing or checking certain lines, reloads proxy daemon if needed, etc.  
Reverse proxy functionality supports three common load balancing strategy - round-robin, load based and "sticky" sessions. Besides it can accept SSL certificate in .pem file and install it on domain.  

___
#### Quota
`quota [options] <container> <resource> -s <quota>` - set resource quotas for Subutai container

Options:

    -t <percent> alert threshold value

Examples:

    subutai quota container1 ram
    subutai quota container1 cpuset -s 0-1
    subutai quota container1 rootfs -s 3 -t 80

Description:

Quota command controls container's quotas and thresholds. Available resources:  
- cpu, %
- cpuset, available cores
- ram, Mb
- network, Kbps
- rootfs/home/var/opt, Gb  

Threshold is a number of percents for each resource which triggers alert mechanism when being exceeded.  
Clone operation, sets no quotas and thresholds for new containers; it should be additionally configured with quota command.
   
___
#### Register
DEPRECATED

___ 
#### Rename
`rename <old name> <new name>` - rename Subutai container

Example:

    subutai rename container1 c1

Description:

Rename Subutai container including filesystem paths, configuration values, etc.

___
#### Restore
`restore <container> -d <UTC date> -c <new container>` - restore Subutai container from backup

Example:

    subutai restore container1 UTCDate new_container_name

Description:

___
#### Stats
`stats` - statistics from host

DEPRECATED

___
#### Start
`start <container>` - start Subutai container

Example:

    subutai start container1

Description:

Starts Subutai container and checks if container state changed to "running" or "starting". If state is not changing for 60 seconds, then "start" operation considered as failed 

___
#### Stop
`stop <container>` - stop Subutai container

Example:

    subutai stop container1

Description:

Stops Subutai container with resulting state check

___
#### Tunnel
`tunnel <add|del|list> [options]` - SSH tunnel management

Options:

    add <dst IP>:[port] [ttl] [-g]      add ssh tunnel
    del <dst socket>                    delete ssh tunnel
    list                                list alive ssh tunnels 


Examples:

    subutai tunnel add 10.10.0.20
    subutai tunnel add 10.10.0.30:8080 300 -g
    subutai tunnel del 10.10.0.30:8080

Description:

Tunnel feature is based on SSH tunnels in combination with Subutai CDN and may be useful as easy solution for NAT bypassing. In Subutai, tunnels are being used to access SS web UI from Hub, open direct connection to containers, etc. There are two types of channels - local (default), which is created from destination address to host and global (`-g` flag), from destination to nearest CDN node. Besides, tunnel may be permanent (default) and temporary (`ttl` in seconds). Default destination port is 22.  
Subutai tunnels has continuous state check mechanism which keeps opened tunnels alive and closes outdated tunnels to keep system network connections clean. This mechanism may re-create tunnel if it was dropped unintentionally (system reboot, network interruption, etc.), but newly created tunnel will have different "entrance" socket.             

___
#### Unregister
DEPRECATED

___
#### Update
`update <rh|container> [options]` - update Subutai container or host

Options:

    -c check if update is available but do not install 

Examples:

    subutai update container1
    subutai update rh -c

Description:

Update operation can be divided into two different types: container update and host update.  
Container update simply performs apt-get `update` and `upgrade` inside target container without any extra commands. Since SS Management is just another container, Subutai update command works fine with management too.  
Second type of update, host update, checks Subutai repository and compares available snap packages with currently installed in system and, if newer version found, downloads and installs it. Please note, system security policy requires that such commands should be performed by superuser manually, otherwise application's attempt to update itself will be blocked.       
___