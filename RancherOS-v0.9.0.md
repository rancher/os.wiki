## Schedule

2017-3-31 - https://github.com/rancher/os/milestone/20


## Release goals
* Decouple kernel files from the OS files, so we can update them independently (kernel modules/headers/extras extracted into their own initrd, so we can mix&match)
* SELinux - with Docker 1.13 #45
* Rancher server service #82
* Migrate to multi-arch images
* Raid installer and update?
* Airgap project?