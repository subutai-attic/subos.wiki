#### Quota
`quota [options] <container> <resource> -s <quota>` - set resource quotas for Subutai container

Options:

    --threshold, -t <percent> alert threshold value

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
   