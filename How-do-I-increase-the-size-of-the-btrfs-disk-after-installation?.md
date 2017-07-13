By default system creates BTRFS filesystem on a second block disk - sdb.

You can add additional space to your filesystem using standard BTRFS-tools: 

```
# df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb         10G   17M  8.0G   1% /var/snap/subutai-dev/common/lxc

# /snap/subutai-dev/current/bin/btrfs device add /dev/sdb /var/snap/subutai-dev/common/lxc

# df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb         30G   17M   28G   1% /var/snap/subutai-dev/common/lxc
```

The same way you can delete block device from existing filesystem: 

`# /snap/subutai-dev/current/bin/btrfs device delete /dev/sdc /var/snap/subutai-dev/common/lxc`
