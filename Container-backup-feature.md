Container backup feature uses for store backup of containers on local and external storages.

Backup feature have 3 components:
* Backup Plugin - plugin for Management console
* Scheduler
* CLI - Subutai command binding for backup/restore

![](https://cdn.subut.ai:8338/kurjun/rest/raw/get?name=backup-github-wiki.png)

## Backup Plugin:
Is plugin for Web Management.<br />
In plugin page, user can view list of available backups. Restore backups. Manage scheduled backups - backups start time, periodicity of full backups.<br />
Also user can view list of changed files (new/changed/deleted).<br />

## Scheduler:
Scheduler - it DataBase with data, like cron:<br />
`datetime : CLI_Command`<br />

# CLI:
Currently support:<br />
* Backup [Full | Incremental] container to local storage.<br />
* Restore container from local storage.<br />

**Backup:**<br />
`subutai backup <container_name> [-full]`<br /><br />
For make backup, we are creating snapshot of each container volumes. These snapshots are stored **infinitely**. Them stores on _/mnt/backups/container_name/datetime/_.<br />
Full backup - creating delta-file of each subvolume.<br />
Incremental backup - creating delta-file with diff of changes between current and last snapshots.<br />
All delta files packing to archives - _/mnt/backups/container_datetime.tar.gz_ (or container_datetime_Full.tar.gz, for full backups).<br />
With the same name, on _/mnt/backups_, have .changelog file (_container_datetime_Full_changelog.txt_) - That file contains a list of modified (new/modified/Deleted) files between two snapshots.<br /><br />

**Restore:**<br />
`subutai restore container_name UTCDate new_container_name`<br /><br />
Restore - it is serial unpacking of backuped deltas. (From Full to last Incremental backup).
