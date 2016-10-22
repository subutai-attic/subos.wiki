#### Info

`subutai info <options> <hostname>` - get information about host system

Options:

    ipaddr    shows host external IP address
    system     system common information
    quota    container's resource quota 

Example:

    subutai info system localhost

Description:

The info command's purposed is to display common system information, such as external IP address to access the container host, quotas, its CPU model, RAM size, etc. It's mainly used for internal SS needs. 
