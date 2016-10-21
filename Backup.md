#### Backup
`backup [options] <container name>` - backup Subutai container

Options:

    --full, -f	make full backup  
    --stop, -s	stop container at the time of backup

Example:

    subutai backup container1

Description:

Subutai backup is a snapshots of each container's volume which are stored in `/mnt/backups/container_name/datetime/` directory.  
Full backup creates delta-file of each BTRFS subvolume.  
Incremental backup (default) creates delta-file with diff of changes between current and last snapshots.  
All deltas are compressed to archives in `/mnt/backups/` directory (container_datetime.tar.gz or `container_datetime_Full.tar.gz` for full backup).  
Besides, changelog file can be found next to backups archives (container_datetime_changelog.txt or container_datetime_Full_changelog.txt) which contains a list of changes between two backups.
