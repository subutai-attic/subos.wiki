#### Demote
`demote [options] <template>` - demote Subutai template

Options:

    --ipaddr, -i "<IPv4>/<mask>"	   IP address
    --vlan, -v <string id>	           VLAN tag

Examples:

    subutai demote master
    subutai demote -i "10.10.0.100/24" openjre8

Description:

Subutai template is a container with several specific differences, such as read-only filesystem, standard configuration file, absent network component, etc. Obviously, template can not be started and run without "converting" it to regular container - this is exact "demote" command purpose.  
Demoted container will use NAT network interface and dynamic IP address if opposite options are not specified.