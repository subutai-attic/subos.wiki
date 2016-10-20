#### Restore
`restore <container> -d <Unix timestamp> -c <new container>` - restore Subutai container from backup

Example:

    subutai restore container1 -d 1476938900 -c container1-restored

Description:

Restore Subutai container to snapshot with specified timestamp if such backup archive is available 