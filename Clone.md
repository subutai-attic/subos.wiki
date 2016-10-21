#### Clone
`clone [options] <template> <container>` - clone Subutai container

Options:  

    --ipaddr, -i "<IPv4>/<mask> <vlan tag>"	            set container IP address and VLAN
    --env, -e <string id>	                            set environment id for container    
    --token, -t <string token>	                        token to verify with MH  

Examples:
  
    subutai clone master container1
    subutai clone -i "192.168.0.200/24 10" zabbix z1

Description:

Clone command creates new `<container>` from Subutai `<template>`. If template is not deployed in system, Subutai first try to import it and if import succeed, then creates clone. By default, clone will have NAT-ed network interface with IP address received from Subutai DHCP server, but this behavior can be changed with command options described below.
  
If `-i` option is defined, separate bridge interface will be created in specified VLAN and new container will receive static IP address.  
Option `-e` writes identity string inside new container to match it with certain environment.  
Option `-t` is intended to check origin of new container creation request during environment build.

Available clone options are useless for manual usage without confidence in their purpose. Use default clone format without additional options to create new Subutai container. 
