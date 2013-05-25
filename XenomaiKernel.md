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

John Morris has put up an experimental Ubuntu package repository containing Xenomai packages.  See [XenomaiKernelPackages](XenomaiKernelPackages.html) for more information.

## Running Xenomai regression tests

To be sure your Xenomai kernel is behaving as expected, run the regression tests whenever you install a new kernel or new hardware.  All tests, with the exception of <tt>clocktest -C 42 -T 30</tt>, should always pass.  The test script will stop upon failure of any test.

If a test fails, please make a bug report to the Xenomai mailing list:  [http://www.xenomai.org/mailman/listinfo/xenomai](http://www.xenomai.org/mailman/listinfo/xenomai)  Be sure to put the output of the regression test (incl. command line), kernel config (<tt>/boot/config-*</tt>) and output of <tt>dmesg</tt> on e.g. pastebin and provide links to them in your bug report.

Note:  In the following regression test commands, be sure the path to <tt>dohell</tt> is correct for your system.  In the xenomai Debian packages available from [XenomaiKernelPackages](XenomaiKernelPackages.html) and Debian packages built directly from upstream sources, the path is <tt>/usr/lib/xenomai/testsuite/dohell</tt>.  The path may vary depending on the <tt>--with-testdir</tt> configure script option.  If none is given, the path will be <tt>/usr/bin/dohell</tt>.  <tt>dohell</tt> has been seen in <tt>/usr/lib/xenomai/dohell</tt> (mhaberler's beaglebone distribution), <tt>/usr/lib64/xenomai/dohell</tt> (zultron's RPM packages), and <tt>/usr/xenomai/bin/dohell</tt> (mhaberler's older x86 binary distribution).

### Debian or Ubuntu

Light load:

  sudo xeno-regression-test -l "/usr/lib/xenomai/testsuite/dohell -m /tmp 100" -t 2

Heavy load, using <tt>ltp</tt>:

  sudo apt-get install ltp
  sudo xeno-regression-test -l "dohell -m /tmp -l /usr/lib/ltp/tools" -t 2

### Debian wheezy

Wheezy seems not to stock <tt>ltp</tt>. To build and run from source:

  wget -O /tmp/ltp-full-20130503.tar.xz  [http://sourceforge.net/projects/ltp/files/LTP%20Source/ltp-20130503/ltp-full-20130503.tar.xz/download](http://sourceforge.net/projects/ltp/files/LTP%20Source/ltp-20130503/ltp-full-20130503.tar.xz/download) 
  tar Jxvf /tmp/ltp-full-20130503.tar.xz
  cd ltp-full-20130503/
  ./configure 
  sudo make install

which installs ltp in /opt/ltp ; then run like so:

  cd /usr/xenomai/bin
  sudo ./xeno-regression-test -l "dohell -m /tmp -l /opt/ltp/testcases/bin" -t 2

### <nowiki>RedHat-like distros</nowiki>

There is no <tt>ltp</tt> package for EL6, so only light load testing is available.

64-bit:

  sudo xeno-regression-test -l "/usr/lib64/xenomai/dohell -m /tmp 100" -t 2

32-bit:

  sudo xeno-regression-test -l "/usr/lib/xenomai/dohell -m /tmp 100" -t 2

## Testing notes

A page for recording data about initial testing [XenomaiKernelTesting](XenomaiKernelTesting.html)
