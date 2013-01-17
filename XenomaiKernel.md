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

## Running Xenomai regression tests

To be sure your Xenomai kernel is behaving as expected, run the regression tests whenever you install a new kernel or new hardware.  All tests, with the exception of <tt>clocktest -C 42 -T 30</tt>, should always pass.  The test script will stop upon failure of any test.

On Debian or Ubuntu:

  sudo xeno-regression-test -l "/usr/lib/xenomai/testsuite/dohell -m /tmp 100" -t 2

On <nowiki>RedHat-like distros</nowiki>:

  sudo xeno-regression-test -l "/usr/lib64/xenomai/dohell -m /tmp 100" -t 2

If a test fails, please make a bug report to the Xenomai mailing list:  [http://www.xenomai.org/mailman/listinfo/xenomai](http://www.xenomai.org/mailman/listinfo/xenomai)  Be sure to put the output of the regression test (incl. command line), kernel config (<tt>/boot/config-*</tt>) and output of <tt>dmesg</tt> on e.g. pastebin and provide links to them in your bug report.

If all tests run successfully, you can be fairly sure that Xenomai is running correctly.
