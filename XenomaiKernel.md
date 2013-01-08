# The Xenomai RT Kernel

Michael Haberler's new branch supports the Xenomai Realtime kernel.  Information on installing it can be found here: [NewRTInstall](NewRTInstall.html).

## Building a Debian or Ubuntu Xenomai runtime tools package

The [XenomaiRuntimePackage](XenomaiRuntimePackage.html) recipe is prerequisite to building the kernel itself.

## Building a Debian or Ubuntu kernel package with Xenomai patches

Tutorials for two ways of doing this:

### From vanilla kernel tarball

The [XenomaiKernelPackageFromTarball](XenomaiKernelPackageFromTarball.html) recipe is a quick way to build a one-off kernel package.

### From the Ubuntu kernel git repository

The [XenomaiKernelPackageFromUbuntuGit](XenomaiKernelPackageFromUbuntuGit.html) recipe is a start for a kernel package maintainer who wants to provide sustained, updated kernel packages.

The workflow for tracking the upstream Ubuntu kernel tree isn't worked out yet, but this will build a proper kernel package with a new <tt>xenomai</tt> "flavour".
