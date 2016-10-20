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
