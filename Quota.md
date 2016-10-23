#### Quota
`quota [options] <container> <resource> -s <quota>` - sets resource quotas for Subutai containers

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

The threshold value represents a percentage for each resource. Once resource consumption exceeds this threshold it triggers an alert.

The clone operation, sets no quotas and thresholds for new containers; quotas need to be configured with quota command after a clone operation.
   