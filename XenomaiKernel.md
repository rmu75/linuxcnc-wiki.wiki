# The Xenomai RT Kernel

Michael Haberler's new branch supports the Xenomai Realtime kernel.  Information on installing it can be found here: [NewRTInstall](NewRTInstall.html).

## Links

* Xenomai wiki for building deb packages
* * [http://www.xenomai.org/index.php/Building_Debian_packages](http://www.xenomai.org/index.php/Building_Debian_packages)
* Xenomai stable downloads
* * [http://download.gna.org/xenomai/stable/](http://download.gna.org/xenomai/stable/)
* Xenomai git webpage
* * [http://git.xenomai.org/](http://git.xenomai.org/)
* Xenomai mailing list
* * [http://www.xenomai.org/mailman/listinfo/xenomai](http://www.xenomai.org/mailman/listinfo/xenomai)
* Linux kernels
* * ftp://ftp.kernel.org/pub/linux/kernel/v3.x/linux-3.5.7.tar.bz2

## Building a Debian or Ubuntu Xenomai runtime tools package

The [XenomaiRuntimePackage](XenomaiRuntimePackage.html) recipe is prerequisite to building the kernel itself.

## Building a Debian or Ubuntu kernel package with Xenomai patches

The [XenomaiKernelPackageFromTarball](XenomaiKernelPackageFromTarball.html) recipe is a quick way to build a one-off kernel package.

## Experimental Ubuntu Xenomai kernel package repository

John Morris has put up a temporary Ubuntu package repository containing Xenomai packages.  The package sources are in this github repo:  [https://github.com/zultron/kernel-rt-deb](https://github.com/zultron/kernel-rt-deb)

Here is how to enable it and install the packages; these must be run as superuser:

    # Add the repository to /etc/apt/sources.list
    echo "deb [http://distro.zultron.com/zultron/cadcam/debian](http://distro.zultron.com/zultron/cadcam/debian) precise main" >> /etc/apt/sources.list
    # update the package list
    apt-get update
    # Install the package containing the signing keys; answer 'y' to install despite missing keys
    apt-get install zultron-keyring
    # Install the xenomai run-time tools and headers (for building LCNC)
    apt-get install xenomai-runtime libxenomai-dev
    # Install the xenomai-patched kernel
    apt-get install linux-image-3.5.7-xenomai-2.6.2.1

I'm creating a new page here with more info:  [XenomaiKernelPackages](XenomaiKernelPackages.html)

## Running Xenomai regression tests

To be sure your Xenomai kernel is behaving as expected, run the regression tests whenever you install a new kernel or new hardware.  All tests, with the exception of <tt>clocktest -C 42 -T 30</tt>, should always pass.  The test script will stop upon failure of any test.

On Debian or Ubuntu:

  sudo xeno-regression-test -l "/usr/lib/xenomai/testsuite/dohell -m /tmp 100" -t 2

On <nowiki>RedHat-like distros</nowiki>, 64-bit:

  sudo xeno-regression-test -l "/usr/lib64/xenomai/dohell -m /tmp 100" -t 2

On <nowiki>RedHat-like distros</nowiki>, 32-bit:

  sudo xeno-regression-test -l "/usr/lib/xenomai/dohell -m /tmp 100" -t 2

If a test fails, please make a bug report to the Xenomai mailing list:  [http://www.xenomai.org/mailman/listinfo/xenomai](http://www.xenomai.org/mailman/listinfo/xenomai)  Be sure to put the output of the regression test (incl. command line), kernel config (<tt>/boot/config-*</tt>) and output of <tt>dmesg</tt> on e.g. pastebin and provide links to them in your bug report.

If all tests run successfully, you can be fairly sure that Xenomai is running correctly.
