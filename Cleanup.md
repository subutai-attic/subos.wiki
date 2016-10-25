#### Cleanup

`cleanup <vlan tag>` - completely destroys a Subutai environment along with all assets associated with it

Example:
  
    subutai cleanup 101

Description:

The cleanup command takes the environment's VLAN tag as its only argument. It performs a number of operations on the system to remove all resources associated with the environment and its tag components: containers, network interfaces, proxy service configurations, environment statistics, etc.