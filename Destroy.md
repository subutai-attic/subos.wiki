#### Destroy
`destroy <instance>` - destroy Subutai container or template

Example:

    subutai destroy container1

Description:

Simply destroys everything related to certain Subutai instance (container or template): data, network, configs, etc.  
Destroy command always run each step in "force" mode to provide reliable deletion result; even if some instance components were already removed, destroy command will perform all operations again ignoring possible underlying errors.   