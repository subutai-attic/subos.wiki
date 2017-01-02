**NOTE** This section is in progress.

* Start with a system that has libvirt-bin, QEMU, and virt-manager setup on it.
* Install the ubuntu snappy image (link to page) uncompressed into /var/lib/libvirt/images. You can use this disk image in a simple template VM to boot directly into snappy. I create the peer's primary disk, attach it to this VM as a second disk, and dd the first disk to the second using `dd if=/dev/vda of=/dev/vdb bs=32M; sync`. I then detach the disk and reuse it in the final VM as the peer's primary disk.
