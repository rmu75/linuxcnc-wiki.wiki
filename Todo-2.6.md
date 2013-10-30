This is the 2.6 Release Manager's list of things to do for LinuxCNC 2.6 release.  The list is not prioritized.

# Finalize RTAI support
## We will keep supporting RTAI on Hardy & Lucid, like we did for 2.5
## Add support for RTAI on Precise
### Document seb's build of the Shabby/memleak RTAI branch/fork for Linux 3.4
### Put the new Linux 3.4/RTAI kernel in the linuxcnc.org debian archive
### Update the buildbot to build precise-rtai debs
### Verify the RTL 8168 NIC works
### integrate rtai build with zultron's kernel builder?
### make a non-lapic, non-smp capable kernel for use on older hardware to make is less painful to drop hardy (memleak offered to produce the kernel config)
### As of 2013-10-30, building on precise-rtai-i386 produces many of this warning:  <tt>/usr/src/linux-headers-3.4.55-rtai-1/include/linux/types.h:13:2: warning: #warning "Attempt to use kernel headers from user space, see [http://kernelnewbies.org/KernelHeaders"](http://kernelnewbies.org/KernelHeaders") [-Wcpp]</tt>
### make a new Ubuntu Precise i386 RTAI Live CD
# review & merge new RTOS branch
## review all the commits again
## verify that parallel builds work
## this branch does not build on hardy, so teach the buildbot not to build it on hardy
### add a file to the tree telling the buildbot what (distro, kernel) combinations to build on
## this branch changes how debs are made (and named), figure out how to deal with that and teach the buildbot
# new realtime kernels (RTAI, Xenomai, & RT-Preempt)
## figure out what kernels we want to ship
### RTAI: Lucid & Precise, i386
### Xenomai: Lucid & Precise, i386, amd64, arm?
### RT-Preempt: Lucid & Precise, i386, amd64, arm?
## use zultron's kernel builder to build the kernels
### it currently builds xenomai & rt-preempt kernel debs, teach it to build rtai too?
## Build & test all these kernels
## Put the kernels in the debian archive at linuxcnc.org
## Build Live CDs
# finish integrating the buildbot docs build with the www.linuxcnc.org/docs
## the buildbot puts its stuff in stage-docs on w.l.o, need to update the index page to make the pointers work right
## teach the docs builder to put official release docs in special places (like we do with debs)
# jthornton's thcud component

More to come...
