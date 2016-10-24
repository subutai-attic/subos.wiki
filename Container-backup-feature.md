The container backup feature is used to block level backup container filesystems to local storage.

The feature is designed to use the snapshotting capabilities of copy-on-write file systems. We had started by first supporting ZFS, however due to licensing issues we switched to using BTRFS. Subutai containers use BTRFS sub-volumes for their filesystem backing stores. We take snapshots off these file systems.

The backup process analyzes a list of container mount-points and creates separated snapshots for each of them. If the backup is to be incremental, a file will be generated with a list of changed files between the current and last backup snapshot. The backup process then calculates binary deltas representing changed blocks between the two snapshots. It dumps these changed blocks into an archive to be permanently stored.

The first step of the restoration process is to generate a list of backup archives to restore. For each archive, all the contained deltas will be restored to their associated sub-volumes in a temporary dir.  
When restoration is complete, the temporary dir is moved to container's directory.

(AOK: here do you mean that we swap out the file system? Or is there actually some kind of move operation taking place?  
A: Yeah, it is move operation - technically, it is like change  sub-volume mountpoint.
)


**Backup storage structure:**

Backup process uses _/mnt/backups_ to store own artifacts (subvolumes and files).  
Snapshots are stored under the following path: _/mnt/backups/container_name/datetime/_.  
All archives of binary deltas use the following naming format and placement on the filesystem - _/mnt/backups/container_datetime.tar.gz_ (or container_datetime_Full.tar.gz, for full backups).  
A changelog file is placed under _/mnt/backups_ with the same base filename but with suffix _changelog.txt (_container_datetime_Full_changelog.txt_).

```/mnt/backups/
/mnt/backups/
|-- container_name
|   |-- 1477297700_Full
|   |   |-- home
|   |   |-- opt
|   |   |-- rootfs
|   |   `-- var
|   `-- 1477298237
|       |-- home
|       |-- opt
|       |-- rootfs
|       `-- var
|-- container_name_1477297700_Full.tar.gz
|-- container_name_1477297700_Full_changelog.txt
|-- container_name_1477298237.tar.gz
`-- container_name_1477298237_changelog.txt
```

**Changelog file:**
Changelog generating only for incremental backups. It is contain list of modified files between last and current snapshot.
To generate changelog used _rsync_ tool.
Example of changelog file:
```
#cat container_name_1477298237_changelog.txt
modified /var/cache/
added /var/cache/apt/
added /var/cache/apt/pkgcache.bin
modified /var/lib/apt/
deleted /roor/somefile
```

(AOK: please clarify this: I guess you're trying to describe the format of the changelog?  
)



# CLI:

(AOK: Please (1) separate the CLI usage information here and put it into the wiki section with the rest of the Subutai CLI commands and use the same format that they use. (2) Use the material above as a developers guide but provide more information like where the files are put, the format, the archive format, file listings etc. Keep in mind as a short developer guide someone should be able to add for example ZFS in addition to BTRFS so give enough information so it can be handled without you holding anyone's hand)

The feature currently supports:

* Backup [Full | Incremental] container to local storage.
* Restore container from local storage.

**Backup:**
`subutai backup <container_name> [-full]`

Full backup - create full delta-file of each sub-volume.
Incremental backup - create delta-file with diff of changes between current and last snapshots.

Snapshots are stored under the following path: _/mnt/backups/container_name/datetime/_.
All delta archive files use the following naming format and placement on the filesystem - _/mnt/backups/container_datetime.tar.gz_ (or container_datetime_Full.tar.gz, for full backups).
A change log file is placed under _/mnt/backups_ with the same base filename but with extension .changelog (_container_datetime_Full_changelog.txt_) - list of modified (new/modified/Deleted) files between two snapshots. (AOK: please clarify this: I guess you're trying to describe the format of the changelog?)

**Restore:**
`subutai restore container_name UTCDate new_container_name` (AOK: again use the same format style that we use for the CLI commands and put this under a CLI page in the CLI section)
Restore - it is serial unpacking of backed deltas (AOK: do not understand - do you mean to say that the we serially unpack the blocks with the restore command from the archive?). (From Full to last Incremental backup).

container_name - the name of container to restore.
UTCDate - date of backup.
new_container_name - name of new container.

(AOK: General notes - again you need to break this page up into 2 pages: (a) developer's guide, (b) CLI documentation using format used for CLI command pages - no need for these <br/> tags at the end. )