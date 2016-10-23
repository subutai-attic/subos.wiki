#### Restore
`restore <container> -d <Unix timestamp> -c <new container>` - restore a Subutai container from a backup

Example:

    subutai restore container1 -d 1476938900 -c container1-restored

Description:

Restores a Subutai container to a snapshot at a specified timestamp if such a backup archive is available. 