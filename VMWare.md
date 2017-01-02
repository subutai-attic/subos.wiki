**NOTE** This section is not just finished.

* Started working with VMWare Workstation 12 on Linux
* Downloaded and converted ubuntu snappy image using `qemu-img convert -O vmdk ubuntu-15.04-snappy-amd64-generic.img ubuntu-15.04-snappy-amd64-generic.vmdk`
* Created a new light VM as a template and start to see if all works well. Then stop it and use it to clone a new VM with all the needed parameters and an extra disk for btrfs.
* Now install the snap and then import the management template if it will be a peer. I'm just using this as a RH so I did not bother.