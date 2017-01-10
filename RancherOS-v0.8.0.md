## Schedule

* rc3 - 2017-1-12 - major change: https://github.com/rancher/os/pull/1456 merged for testing.
* GA  - 2017-1-21 - https://github.com/rancher/os/milestones/19

## Release goals
* early cloud-init
* Mainline Linux kernel (hopefully 4.9.x, if that causes issues 4.8.x)
* Re-written installer - uses Alpine as a base
* replace grub with Syslinux, and use a-b style cfg files
* ISO contains the installer, so users can install without network access DOCS
* Simplified process to ship images in a custom ISO NEEDSCODE AND DOCS
* Mainline ZFS service decoupled from Ubuntu console BUILDIT
* Alpine console
* Installer custom partition layout #552 DOCS NEEDED