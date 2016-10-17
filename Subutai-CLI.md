### USAGE:

subutai [global options] command [command options] [arguments...]

### COMMANDS:
***
#### Attach
`attach [options] <container name>` - attach to container

Example: 

     subutai attach container1

Options:

    -c	attach with clear environment 
    -x	use x86 personality
    -r	connect as regular user

Description:

Allows user to use container's TTY. `<container name>` - should be available running Subutai container, otherwise command will return error message and non-zero exit code. 
This command is **not fully implemented**, please use `lxc-attach <container name>` command instead.
___  
#### Backup
`backup [options] <container name>` - backup Subutai container

Example:

    subutai backup container1

Options:

    --full	make full backup  
    --stop	stop container at the time of backup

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

Example:
  
    subutai clone master container1

Options:  

    -i "<IPv4>/<mask> <vlan tag>"	            set container IP address and VLAN
    -e <string id>	                            set environment id for container    
    -t <string token>	                        token to verify with MH  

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

!!! Link to page with SS <-> Agent communication document !!!
___


* daemon		start an agent
* demote		demote Subutai container
* destroy		destroy Subutai container
* export		export Subutai container
* import		import Subutai template
* hostname		Set hostname of container or host
* list		list Subutai container
* management_network	configure management network
* metrics		list Subutai container
* network		containerName set/remove/list network vlan id
* promote		promote Subutai container
* proxy		Subutai reverse proxy
* quota		set quotas for Subutai container
* register		register Subutai container
* rename		rename Subutai container
* restore		restore Subutai container
* stats		statistics from host
* start		start Subutai container
* stop		stop Subutai container
* tunnel		SSH tunnel management
* unregister		unregister Subutai container
* update		update Subutai management, container or Resource host
