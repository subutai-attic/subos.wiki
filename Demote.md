#### Demote
`demote [options] <template>` - demote a Subutai template

Options:

    --ipaddr, -i "<IPv4>/<mask>"	   IP address
    --vlan, -v <string id>	           VLAN tag

Examples:

    subutai demote master
    subutai demote -i "10.10.0.100/24" openjre8

Description:

A Subutai template is a "locked down" container only to be used for cloning purposes. It cannot be started, and its file system cannot be modified: it's read-only. Normal operational containers are promoted into templates, but sometimes you might want to demote them back to regular containers. This is what the demote sub command does: it reverts a template without children back into a normal container.

Demoted container will use NAT network interface and dynamic IP address if opposite options are not specified.

(AOK: have no clue why it does this, and why this explanation above is needed - can you clarify?)
Why it does what? Explanation about network? If yes, then I just wanted to clarify default behavior for demote operation and how network will be configured for new container. 