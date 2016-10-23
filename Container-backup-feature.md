Container backup feature uses for store backup of containers on local storages.<br />

Backup/restore functionality based on BTRFS sub-volume snapshot feature. 
Backup process analyzing list of container's mount-points and create separated snapshots for each of them. If backup is incremental, will be generated file with list of changed files between current and last backup snapshots. After, backup process is calculating deltas of changes and archive it. These snapshots are stored **infinitely**.<br /> 
As first step restore process generating list of backup archives to restore. For each archive, all contained deltas will be restored to related sub-volumes in temporary dir. After, temporary dir will be moved to container's directory.<br />


# CLI:
Currently support:<br />
* Backup [Full | Incremental] container to local storage.<br />
* Restore container from local storage.<br />

**Backup:**<br />
`subutai backup <container_name> [-full]`<br /><br />

Full backup - create full delta-file of each subvolume.<br />
Incremental backup - create delta-file with diff of changes between current and last snapshots.<br />

Snapshots stores in _/mnt/backups/container_name/datetime/_ path.<br />
All delta files packing to archives - _/mnt/backups/container_datetime.tar.gz_ (or container_datetime_Full.tar.gz, for full backups).<br />
With the same name, on _/mnt/backups_, have .changelog file (_container_datetime_Full_changelog.txt_) - list of modified (new/modified/Deleted) files between two snapshots.<br /><br />

**Restore:**<br />
`subutai restore container_name UTCDate new_container_name`<br /><br />
Restore - it is serial unpacking of backuped deltas. (From Full to last Incremental backup).<br />
container_name - name of container to restore.<br />
UTCDate - date of backup.<br />
new_container_name - name of new container.<br />