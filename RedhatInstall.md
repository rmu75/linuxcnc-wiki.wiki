Currently there are no RPMs to simplify installing realtime or EMC on Redhat. Please see the [RtaiSteps](RtaiSteps.html) page for instructions on patching your kernel, or [RtaiInstall](RtaiInstall.html) for a brief overview. It's not that hard, really!

At least one developer (cradek) is using [ftp://ftp.redhat.com/pub/redhat/linux/9/ Redhat 9] with [RTLinux 3.2pre2](http://www.fsmlabs.com/products/openrtlinux/).  

Since Redhat 9 is based on a 2.4 kernel, it is a good choice for using or developing EMC1.

In order to install RTLinux you need to download [unmodified 2.4.20 kernel source](http://www.kernel.org/pub/linux/kernel/v2.4/linux-2.4.20.tar.bz2) and apply RTLinux's kernel patch to that.  Then build and install the kernel as usual, build and install RTLinux following its documentation, then build EMC according to the [RtLinux](RtLinux.html) build instructions.  

For the EMC build, your nonrealtime PLAT will be linux_2_4_20 and your realtime PLAT will be rtlinux_3_2
