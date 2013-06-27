# Xenomai kernel and runtime Debian package automatic build scripts

John Morris (Zultron) has written a Makefile and pbuilderrc to automatically compile Xenomai kernel and runtime packages for several <nowiki>Debian/Ubuntu</nowiki> distros.  This page is about building those packages; for information about the packages themselves, see [XenomaiKernelPackages](XenomaiKernelPackages.html).

With a single 'make' command, the scripts download/checkout all upstream sources and build Debian packages in a pbuilder chroot environment for precise+lucid+wheezy+squeeze and i386+amd64 arches.

The r8168 driver build is conspicuously missing, but recent changes provide the infrastructure for adding this and a future RTnet package.

Sebastian Kuzminsky plans to use these scripts to build Xenomai kernel packages distributed from the linuxcnc.org Debian archives.  The packages currently on machinekit.net were built with these scripts, and serve as unofficial x86-arch packages of the Xenomai community.

## Obtaining the source

The Xenomai autobuild git repo is here (needs a rename; originally meant to build LinuxCNC packages too):

[https://github.com/zultron/debian-linuxcnc-autobuild](https://github.com/zultron/debian-linuxcnc-autobuild)

The Makefile pulls in these other git repos.  If starting from a fresh git clone, this will happen automatically in the <tt>make</tt> run.  This author (John) doesn't fully grasp git submodules, so if updating an existing clone, check that submodules are also updated.

Xenomai kernel debianization (this also needs a rename to include 'Xenomai'):
  [https://github.com/zultron/kernel-rt-deb](https://github.com/zultron/kernel-rt-deb)

Xenomai runtime (small packaging fixes added to upstream):
  [https://github.com/zultron/xenomai-src](https://github.com/zultron/xenomai-src)

r8168 driver (not yet integrated):
  [https://github.com/zultron/kernel-modules-deb](https://github.com/zultron/kernel-modules-deb)

## Building

To build all packages for all arches, the build host must be running a 64-bit kernel and a Debian-derivative operating system.  Please see the <tt>README</tt> file for more information about how to run <tt>make</tt>.
