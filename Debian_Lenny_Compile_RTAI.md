## ''Contents''
<toc>
----


This page describes how to prepare Debian Lenny to compile RTAI.

## # OS Configuration
### # Installing the deb packages
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
su -
aptitude update && aptitude safe-upgrade
aptitude install \
         kernel-package \
         build-essential \
         dh-make \
         module-assistant \
         libncurses5-dev \
         zlib1g-dev \
         dh-kpatches \
         fakeroot \
         autoconf \
         dctrl-tools
</pre></div></td></tr></table></html>
<br>

Because of dependencies the following packages will be installed too
    '''kernel-package'''		-> binutils build-essential dpkg-dev g++ g++-4.3 gcc gcc-4.3 gettext intltool-debian libc6-dev libcompress-raw-zlib-perl
			-> libcompress-zlib-perl libdigest-hmac-perl libdigest-sha1-perl libfile-remove-perl libgomp1 libio-compress-base-perl
			-> libio-compress-zlib-perl libio-stringy-perl libmail-box-perl libmail-sendmail-perl libmailtools-perl libmime-types-perl
			-> libobject-realize-later-perl libstdc++6-4.3-dev libsys-hostname-long-perl libtimedate-perl liburi-perl
			-> libuser-identity-perl linux-libc-dev make patch po-debconf
    '''dh-make'''		-> debhelper html2text
<br>

### # Udev
RTAI modules create '''rtai_shm''' and '''rtf*''' devices when they are loaded.
We need to create a Udev rule file for these devices.

<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
touch /etc/udev/rules.d/92-rtai.rules
</pre></div></td></tr></table></html>
<br>

Edit <nowiki>/etc/udev/rules.d/92-rtai.rules</nowiki> with your favorite editor.

<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
ACTION!="add|change", GOTO="rtai_end"

KERNEL=="rtf*",                 MODE="0666"
KERNEL=="rtai*",                MODE="0666"

LABEL="rtai_end"
</pre></div></td></tr></table></html>
<br>

### # Memlock Size
The default amount of the maximum locked-in-memory address space size is 32 KB in Debian Lenny.
But this is not enough for some applications. For example the ''memlock'' size has to be more 
than 2048 KB for EMC2. Therefore increase the ''memlock'' size if you get the segmentation fault
because of the inadequate memlock size.

Edit <nowiki>/etc/security/limits.conf</nowiki> with your favorite editor.<br>
Add the following line

<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>

*       hard    memlock 8192
</pre></div></td></tr></table></html>
<br>

### # Adding the user to the ''src'' group
Add your user account to the ''src'' group. This is needed to have the write access for ''/usr/src'' directory.

<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
adduser your_user_name src
</pre></div></td></tr></table></html>

Logout and re-login for the change to take effect.
<br><br>


## # Getting the source packages
Use your normal user account to do the followings

<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd
mkdir rtai
cd rtai
</pre></div></td></tr></table></html>
<br>

### # Getting the kernel source
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
wget ftp://ftp.kernel.org/pub/linux/kernel/v2.6/linux-2.6.30.5.tar.bz2
tar xjf linux-2.6.30.5.tar.bz2 -C /usr/src
ln -s linux-2.6.30.5/ /usr/src/linux
</pre></div></td></tr></table></html>
<br>

### # Getting the RTAI source
<html><table border="0" bgcolor="#e3c3c3"><tr><td align="left"><div class=wikitext>
<b>NOTE:</b> <i>rtai_3.7.1.orig.tar.gz</i> is the daily snapshot (07 Sep 2009) of the RTAI's Vulcano repository.<br>
The name of the source tarball must be as &lt;packagename&gt;_&lt;upstream_version&gt;.orig.tar.gz to Debianize
</div></td></tr></table></html>
<br>

<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
wget [http://linuxcnc.org/experimental/lenny/rtai_3.7.1.orig.tar.gz](http://linuxcnc.org/experimental/lenny/rtai_3.7.1.orig.tar.gz)
tar zxf rtai_3.7.1.orig.tar.gz
</pre></div></td></tr></table></html>
<br>

### # Getting the Debianization patch
The patch file contains all the changes to Debianize the original RTAI source.<br>
This patch is from [http://packages.debian.org/sid/rtai](http://packages.debian.org/sid/rtai) with some trivial changes.

<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
wget [http://linuxcnc.org/experimental/lenny/rtai_3.7.1-2.diff.gz](http://linuxcnc.org/experimental/lenny/rtai_3.7.1-2.diff.gz)
cd rtai-3.7.1/
gunzip -c ../rtai_3.7.1-2.diff.gz | patch -p1 --dry-run
gunzip -c ../rtai_3.7.1-2.diff.gz | patch -p1
chmod u+x debian/rules
</pre></div></td></tr></table></html>
<br><br>


## # Building the packages
### # The RTAI packages
## # Building the RTAI packages
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
dpkg-buildpackage -rfakeroot -uc
</pre></div></td></tr></table></html>
<br>

The following files will be built in the upper directory:
<html><ul>
<li>librtai1_3.7.1-2_i386.deb</li>
<li>librtai-dev_3.7.1-2_i386.deb</li>
<li>rtai_3.7.1-2.diff.gz</li>
<li>rtai_3.7.1-2.dsc</li>
<li>rtai_3.7.1-2_i386.changes</li>
<li>rtai_3.7.1-2_i386.deb</li>
<li>rtai-doc_3.7.1-2_all.deb</li>
<li>rtai-source_3.7.1-2_i386.deb</li>
</ul></html>
<br>

## # Installing the RTAI packages
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd ..
su
dpkg -i librtai1_3.7.1-2_i386.deb
dpkg -i librtai-dev_3.7.1-2_i386.deb
dpkg -i rtai-source_3.7.1-2_i386.deb
exit
</pre></div></td></tr></table></html>
<br>

### # The kernel packages
## # Building the kernel packages
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd /usr/src/linux
make-kpkg clean
time fakeroot make-kpkg --initrd \
         --append-to-version -rtai \
         --revision r1 \
         --added-patches rtai \
         --config menuconfig \
         kernel-image \
         kernel-headers \
         kernel-source
</pre></div></td></tr></table></html>
<br>

## # Configuring the kernel
Enable loadable module support ---> '''enabled [*]''' <br>
Processor type and features ---> HPET Timer Support ---> disabled <br>
Processor type and features ---> Interrupt pipeline ---> '''enabled [*]''' <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> '''enabled [*]''' <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Deprecated /proc/acpi files ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Deprecated power /proc/acpi directories ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Future power /sys interface ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Deprecated /proc/acpi/event support ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> AC Adapter ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Battery ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Button ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Video ---> '''module [M]''' <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Fan ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Dock ---> '''enabled [*]''' <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Processor ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Disable ACPI for systems before Jan 1st this year ---> 0 <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Debug Statements ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> PCI slot detection driver ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Container and Module Devices ---> disabled <br>
Power management and ACPI options ---> ACPI (Advanced Configuration and Power Interface) Support ---> Smart Battery System ---> disabled <br>
Power management and ACPI options ---> APM (Advanced Power Management) BIOS support ---> disabled <br>
Power management and ACPI options ---> CPU Frequency scaling ---> disabled <br>

Choose the most suitable processor family for your machine. For example, for a ''Pentium-III'' processor:<br>
Processor type and features ---> Processor family ---> Pentium-III / Celeron(Coppermine) / Pentium-III Xeon <br>

If you have a multi cores CPU or SMP system, don't choose a processor family which has no TSC (time stamp counter).<br>
This means that for example you can not choose ''586/K5/5x86/6x86/6x86MX'' as ''Processor family'' if you have a dual cores CPU.<br>
In conclusion, choose the most suitable processor family for your machine.<br>

<br>
<html><table border="0" bgcolor="#e3c3c3"><tr><td align="left"><div class=wikitext>
<b>NOTE:</b> No need to disable <b>Module Versioning Support</b> for RTAI 3.7.1 but it's needed to 
<a href="http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?Debian_Lenny_Compile_RTAI#Regenerate_the_kernel_module_dependencies">regenerate the kernel module dependencies.</a>
<br><br>
You can prefer to disable <b>Module Versioning Support</b>, if you don't want to deal with the kernel module dependencies.<br>
Loadable module support ---> Module versioning support ---> disabled
</div></td></tr></table></html>

<br>
<html><table border="0" bgcolor="#e3c3c3"><tr><td align="left"><div class=wikitext>
<b>NOTE:</b> No need to disable <b>High Memory Support</b> for RTAI 3.7.1 and newer
</div></td></tr></table></html>

<html><table border="0" bgcolor="#e3c3c3"><tr><td align="left"><div class=wikitext>
<b>NOTE:</b> No need to disable <b>Symmetric multi-processing support</b> for the uniproccesor machine for RTAI 3.7.1 and newer. <br>
But if you don't have a multi cores CPU or SMP system, you can prefer to disable it to improve the performance
</div></td></tr></table></html>
<br>

After to finish all changes, save and exit from menuconfig.

## # Installing the kernel packages
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd /usr/src
su
dpkg -i linux-image-2.6.30.5-rtai_r1_i386.deb
dpkg -i linux-headers-2.6.30.5-rtai_r1_i386.deb
rm linux
ln -s linux-headers-2.6.30.5-rtai linux
</pre></div></td></tr></table></html>
<br>

<html><table border="0" bgcolor="#e3c3c3"><tr><td align="left"><div class=wikitext>
<b>NOTE:</b> If you have a SMP system, dedicate the last core/CPU to the realtime tasks,
resulting in a significant increase in performance.<br><br>

Edit <b>/boot/grub/menu.lst</b> and add <b>isolcpus</b> parameter to the end of the kernel line of the RTAI kernel.<br>
The value of the <b>isolcpus</b> parameter will be the number of the last core/CPU. Start to count from #0.<br>
1 for dual core/CPU system, 3 for quad core/CPU etc...<br><br>

This is the kernel line for my dual core machine<br>

<i>kernel  /vmlinuz-2.6.30.5-rtai root=/dev/sda5 ro <b>isolcpus=1</b></i>
</div></td></tr></table></html>
<br>

<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
reboot
</pre></div></td></tr></table></html>
<br>
Boot with the new RTAI kernel.
<br>

### # The RTAI kernel modules package
## # Building the RTAI kernel modules package
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd /usr/src
tar jxf rtai-source.tar.bz2
cd /usr/src/linux
fakeroot make-kpkg --append-to-version -rtai --added-modules rtai --config menuconfig modules_image
</pre></div></td></tr></table></html>
<br>

## # Configuring the RTAI kernel modules
If the total number of CPUs/cores is more than 2, increase the value of CONFIG_RTAI_CPUS parameter. <br>
It's a good idea to set this value to 8 if you want to distribute your deb package. <br>
Machine (x86) ---> Number of CPUs (SMP-only) ---> 8 <br>

For EMC2 2.3 and newer, enable CONFIG_RTAI_MATH parameter. <br>
Base system ---> Other features ---> Mathfuns support in kernel ---> '''enabled''' <br>

Default values are OK for other parameters. Save and exit.
<br>

## # Installing the RTAI kernel modules package
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd /usr/src
su
dpkg -i rtai-modules-2.6.30.5-rtai_3.7.1-2+r1_i386.deb
</pre></div></td></tr></table></html>
<br>

## # Regenerate the kernel module dependencies
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd /usr/src/linux
cp Module.symvers Module.symvers.old
cat /usr/realtime/modules/Module.symvers >> Module.symvers
ln -s /usr/realtime/modules/ /lib/modules/2.6.30.5-rtai/rtai
depmod -a
</pre></div></td></tr></table></html>
<br>


## # Testing RTAI
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd /usr/realtime/testsuite/user/latency; time ./run
cd /usr/realtime/testsuite/user/preempt/; time ./run
cd /usr/realtime/testsuite/user/switches/; ./run
cd /usr/realtime/testsuite/kern/latency/; time ./run
cd /usr/realtime/testsuite/kern/preempt/; time ./run
cd /usr/realtime/testsuite/kern/switches/; ./run
</pre></div></td></tr></table></html>
<br>
If you have a problem with test results, see [RTAI Latency Test](http:/cgi-bin/emcinfo.pl?TroubleShooting#RTAI_Latency_test)
<br><br>
Your RTAI system is ready now. You can continue from [Debian Lenny Compile LinuxCNC](Debian_Lenny_Compile_LinuxCNC.html)
<br><br>


## # Readymade packages
The following packages are experimental and these are not supported by EMC Team. 
Please let [Acemi](Acemi.html) know on the [EMC developers mailing list](http://sourceforge.net/mail/?group_id=6744), if you encounter any problems.

### # Linux-2.6.30.5 with RTAI-3.7.1
These packages were built as described in this wiki page at <nowiki>07/September/2009</nowiki> 
using Linux-2.6.30.5 and the current RTAI's Vulcano repository (the daily snapshot after RTAI-3.7.1)<br>
The Linux kernel image was built for Pentium-Pro and compatible processors with the symmetric multi-processing support.

## # Packages
<html><ul>
<li><a href="http://linuxcnc.org/experimental/lenny/linux-image-2.6.30.5-rtai_r1_i386.deb">linux-image-2.6.30.5-rtai_r1_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/linux-headers-2.6.30.5-rtai_r1_i386.deb">linux-headers-2.6.30.5-rtai_r1_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/rtai-modules-2.6.30.5-rtai_3.7.1-2+r1_i386.deb">rtai-modules-2.6.30.5-rtai_3.7.1-2+r1_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/librtai1_3.7.1-2_i386.deb">librtai1_3.7.1-2_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/librtai-dev_3.7.1-2_i386.deb">librtai-dev_3.7.1-2_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/config-2.6.30.5-rtai">config-2.6.30.5-rtai</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/rtai_3.7.1.orig.tar.gz">rtai_3.7.1.orig.tar.gz</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/rtai_3.7.1-2.dsc">rtai_3.7.1-2.dsc</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/rtai_3.7.1-2.diff.gz">rtai_3.7.1-2.diff.gz</a></li>
</ul></html>


## # MD5 checksums
    739f635c2aecb6eadcf46fd5023a6efa  linux-image-2.6.30.5-rtai_r1_i386.deb
    f034cac05d7b293f79da927c243ea108  linux-headers-2.6.30.5-rtai_r1_i386.deb
    e5911a52b0321fe9340503d64cbf4d11  rtai-modules-2.6.30.5-rtai_3.7.1-2+r1_i386.deb
    04385cdc5c24a15b78bd9ab3859672a1  librtai1_3.7.1-2_i386.deb
    2cbbd4b4474f912ac09fee590e29ac0c  librtai-dev_3.7.1-2_i386.deb
    b01f1c4bac6f40c3820474050cba9595  config-2.6.30.5-rtai
    69efdf2a0b2a09c92d5e4e963ad11b0f  rtai_3.7.1.orig.tar.gz
    2925d5057f14dfd809d063f1e8df1d89  rtai_3.7.1-2.dsc
    fd204bbc8f6d2666c60906ba776319a3  rtai_3.7.1-2.diff.gz


## # Installing readymade packages
Download the readymade deb packages and follow the instructions

* Switch to ''root'' account
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
su -
</pre></div></td></tr></table></html>

* [Udev](http:#Udev)
* [Memlock Size](http:#Memlock_Size)
* Install the downloaded deb packages
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd your_download_folder
dpkg -i librtai1_3.7.1-2_i386.deb
dpkg -i librtai-dev_3.7.1-2_i386.deb
dpkg -i linux-image-2.6.30.5-rtai_r1_i386.deb
dpkg -i linux-headers-2.6.30.5-rtai_r1_i386.deb
dpkg -i rtai-modules-2.6.30.5-rtai_3.7.1-2+r1_i386.deb
cd /usr/src/
ln -s linux-headers-2.6.30.5-rtai/ linux
reboot
</pre></div></td></tr></table></html>
<br>
:See '''isolcpus''' note in [Installing the kernel packages](http:#Installing_the_kernel_packages), if you have a SMP system.
:Boot with the new RTAI kernel. 

* Switch to ''root'' account
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
su -
</pre></div></td></tr></table></html>

* [Regenerate the kernel module dependencies](http:#Regenerate_the_kernel_module_dependencies)
* [Test RTAI](http:#Testing_RTAI)
<br><br>

### # Linux-2.6.22 with RTAI-3.6-cv
These packages were built using Linux-2.6.22 kernel and RTAI-3.6-cv<br>
The Linux kernel image was built for Pentium-Pro and compatible processors without the symmetric multi-processing support.

## # Packages
<html><ul>
<li><a href="http://linuxcnc.org/experimental/lenny/old/linux-image-2.6.22-rtai_r2_i386.deb">linux-image-2.6.22-rtai_r2_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/old/linux-headers-2.6.22-rtai_r2_i386.deb">linux-headers-2.6.22-rtai_r2_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/old/linux-source-2.6.22-rtai_r2_all.deb">linux-source-2.6.22-rtai_r2_all.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/old/rtai-modules-2.6.22-rtai_3.6+r2_i386.deb">rtai-modules-2.6.22-rtai_3.6+r2_i386.deb</a></li>
<li><a href="http://linuxcnc.org/experimental/lenny/old/rtai-dev-2.6.22-rtai_3.6+r2_i386.deb">rtai-dev-2.6.22-rtai_3.6+r2_i386.deb</a></li>
</ul></html>


## # MD5 checksums
    c58bd4abd12fff7d319b7c7507e6c658  linux-image-2.6.22-rtai_r2_i386.deb
    ab04c24b3b561e3f3c5f86b939f6de33  linux-headers-2.6.22-rtai_r2_i386.deb
    e1613edaa36f14f77fbcd3cb5d113c64  linux-source-2.6.22-rtai_r2_all.deb
    4810e03a05ff991aadee283ccda605ff  rtai-modules-2.6.22-rtai_3.6+r2_i386.deb
    3a2c60ade0102f3f77c9533ce5160311  rtai-dev-2.6.22-rtai_3.6+r2_i386.deb
