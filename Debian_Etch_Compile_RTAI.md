## ''Contents''
<toc>
----


This page describes how to prepare Debian Etch to compile RTAI


## # Udev configuration
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
cd /etc/init.d
touch rtai-dev
chmod 755 rtai-dev
update-rc.d rtai-dev start 30 2 3 4 5 .
</pre></div></td></table></html>
<br>

Edit ''<nowiki>/etc/init.d/rtai-dev</nowiki>'' with your favorite editor.<br>
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
#!/bin/sh -e

if [ ! -e /dev/rtai_shm ] ; then
 	mknod -m 666 /dev/rtai_shm c 10 254
fi

for n in `seq 0 9`; do
	f="/dev/rtf$n"
	if [ ! -c $f ] ; then
		mknod -m 666 $f c 150 $n
	fi
done
</pre></div></td></table></html>
<br>

To test the script, run it:
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
/etc/init.d/rtai-dev
</pre></div></td></table></html>
<br>


## # Disabling PC speaker module
PC speaker module causes some problems for RTAI in some machines. Therefore, it's a good idea to disable it.<br>
As root, do the followings:
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
echo install pcspkr /bin/true >/etc/modprobe.d/rtai
</pre></div></td></table></html>
<br>


## # Compiling RTAI kernel
### # Installing deb packages
<html><table border="0" bgcolor="#e3c3c3"><td align="left"><div class=wikitext>
<b>FIX:</b> Debian team decided to release Debian Etch with 2.6.18 kernel. Therefore, linux-source-2.6.17
and linux-patch-debian-2.6.17 packages are removed from repository. But there is no RTAI hal patch for 2.6.18 
kernel. So, we need to use 2.6.17 packages.<br>
<br>
Firstly, download <a href="http://www.esnips.com/doc/1aaa1793-ddcf-4da3-acca-2033c26ef06b/linux-source-2.6.17_2.6.17-9_all">linux-source-2.6.17_2.6.17-9_all.deb</a>
and <a href="http://www.esnips.com/doc/e40cb336-b453-4a66-b975-e83d6996040a/linux-patch-debian-2.6.17_2.6.17-9_all">linux-patch-debian-2.6.17_2.6.17-9_all.deb</a>
packages. Then install them.
<br>
<br>
    dpkg -i linux-source-2.6.17_2.6.17-9_all.deb<br>
    dpkg -i linux-patch-debian-2.6.17_2.6.17-9_all.deb<br>
<br>
<br>
<b>MD5</b><pre>
d0c0ab8ef2dfe5213abe21782b1574b9  linux-source-2.6.17_2.6.17-9_all.deb
67bd1cd4e6bb4fb9b1656b1dd7478053  linux-patch-debian-2.6.17_2.6.17-9_all.deb
</pre>
</div></td></table></html>

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get update
apt-get -u upgrade
apt-get install linux-source-2.6.17 \
	linux-patch-debian-2.6.17 \
	kernel-package \
	build-essential \
	dh-make \
	module-assistant \
	intltool-debian \
	debhelper \
	po-debconf \
	sharutils \
	gettext \
	html2text \
	libncurses5-dev \
	wget
</pre></div></td></table></html>
<br>

### # Getting RTAI source
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd
wget --no-check-certif [https://www.rtai.org/RTAI/rtai-3.5-cv.tar.bz2](https://www.rtai.org/RTAI/rtai-3.5-cv.tar.bz2)
mkdir /usr/src/modules
tar xjf rtai-3.5-cv.tar.bz2 -C /usr/src
chown root:src /usr/src/rtai-3.5-cv/ -R
cd /usr/src/modules
ln -s ../rtai-3.5-cv rtai
</pre></div></td></table></html>
<br>

### # Preparing Linux kernel source
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src
tar xjf linux-source-2.6.17.tar.bz2
ln -s linux-source-2.6.17 linux
</pre></div></td></table></html>
<br>

### # Removing Debian kernel patches
RTAI patch is preparing for vanilla kernel. Therefore we must remove Debian patches from the kernel source. 

<html><table border="0" bgcolor="#e3c3c3"><td align="left"><div class=wikitext>
<b>FIX:</b> there is a small bug in kernel-patches package. To fix it, do the followings:<br>
    <br>
    cd /usr/src/kernel-patches/all/<br>
    mkdir 2.6.17<br>
    mv apply/ 2.6.17/<br>
    mv debian/ 2.6.17/<br>
    mv unpatch/ 2.6.17/<br>
</div></td></table></html>

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src/linux
../kernel-patches/all/2.6.17/unpatch/debian
</pre></div></td></table></html>
<br>

### # Applying RTAI patches
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src/linux
patch -p1 < ../modules/rtai/base/arch/i386/patches/hal-linux-2.6.17-i386-1.5-02.patch
</pre></div></td></table></html>
<br>

### # Configuring kernel
For the second command, breeze through any questions `make` might raise by hitting [ENTER]
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cp /boot/config-2.6.18-5-486 .config
make oldconfig
make menuconfig
</pre></div></td></table></html>
<br>

Loadable module support ---> Enable loadable module support ---> '''enabled''' <br>
Loadable module support ---> Module versioning support ---> disabled <br>
Processor type and features ---> Preemption Model ---> Preemptible Kernel (Low-Latency Desktop) <br>
Processor type and features ---> Interrupt pipeline ---> '''enabled''' <br>
Processor type and features ---> High Memory Support ---> off <br>
Power management options (ACPI, APM) ---> Legacy Power Management API ---> disabled <br>
Power management options (ACPI, APM) ---> Software Suspend ---> disabled <br>
Power management options (ACPI, APM) ---> ACPI (Advanced Configuration and Power Interface) Support ---> ACPI Support ---> disabled <br>
Power management options (ACPI, APM) ---> APM (Advanced Power Management) BIOS Support ---> APM BIOS Support ---> disabled <br>
Power management options (ACPI, APM) ---> CPU Frequency scaling ---> CPU Frequency scaling ---> disabled <br>
Power management options (ACPI, APM) ---> Power Management support ---> disabled <br>

For non-SMP systems, disable symmetric multi-processing support:<br>
Processor type and features ---> Symmetric multi-processing support ---> disabled <br>

Choose the most suitable processor family for your machine. For example, for a ''Pentium-III'' processor:<br>
Processor type and features ---> Processor family ---> Pentium-III / Celeron(Coppermine) / Pentium-III Xeon <br>

If you have a dual cores CPU or SMP system, don't choose a processor family which has no TSC (time stamp counter).<br>
This means that for example you can not choose ''586/K5/5x86/6x86/6x86MX'' as ''Processor family'' if you have a dual cores CPU.<br>
In conclusion, choose the most suitable processor family for your machine.<br>

### # Compiling kernel
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
make-kpkg clean
make-kpkg --append-to-version -rtai \
	--revision r1 \
	--initrd \
	--config menuconfig \
	kernel_image \
	kernel_headers \
	kernel_source
</pre></div></td></table></html>
<br>

### # Installing kernel
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src
dpkg -i linux-image-2.6.17-rtai_r1_i386.deb
dpkg -i linux-headers-2.6.17-rtai_r1_i386.deb
reboot
</pre></div></td></table></html>
<br>

Boot with the new RTAI kernel.


## # Compiling Mesa and eFLTK libraries
If you want to install RTAI with RTAI-Lab support, you need Mesa and eFLTK libraries. The RTAI-Lab provides a tool chain to develop block diagrams that can be compiled and executed on the RTAI real-time Linux operating system. But you don't need RTAI-Lab to run EMC2. 

If you only want to run EMC2, skip this step and continue from [Compiling RTAI modules](http:#Compiling_RTAI_modules)


### # Mesa Library
## # Installing Debian Mesa packages
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
apt-get install libglu1-mesa \
	libglu1-mesa-dev \
	libgl1-mesa-dev \
	libxt-dev
exit
</pre></div></td></table></html>
<br>

Because of dependencies the following packages will be installed too
    '''libglu1-mesa-dev'''	-> libx11-dev libxau-dev libxdmcp-dev libxext-dev mesa-common-dev x11proto-core-dev
			-> x11proto-input-dev x11proto-kb-dev x11proto-xext-dev xtrans-dev
    '''libxt-dev'''              -> libice-dev libsm-dev


## # Getting Mesa Source
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd
wget [http://superb-west.dl.sourceforge.net/sourceforge/mesa3d/MesaLib-7.0.1.tar.gz](http://superb-west.dl.sourceforge.net/sourceforge/mesa3d/MesaLib-7.0.1.tar.gz)
tar zxf [MesaLib-7.0.1.tar.gz](MesaLib-7.0.1.tar.gz.html)
</pre></div></td></table></html>
<br>

## # Compiling Mesa
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd Mesa-7.0.1
make realclean
make linux-x86
su
make install
exit
</pre></div></td></table></html>
<br>

See [http://www.mesa3d.org/install.html](http://www.mesa3d.org/install.html) for more details.


### # eFLTK library
## # Getting eFLTK source
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd
wget [http://ovh.dl.sourceforge.net/sourceforge/ede/efltk-2.0.6.tar.bz2](http://ovh.dl.sourceforge.net/sourceforge/ede/efltk-2.0.6.tar.bz2)
tar xjf efltk-2.0.6.tar.bz2
</pre></div></td></table></html>
<br>

## # Editing some source files
To compile eFLTK with gcc-4.1 (which is default in Debian Etch), you must change some lines in the source files.
<br><br>


At line 81 in ''<nowiki>~/efltk/efltk/Fl_Text_Buffer.h</nowiki>'', change this line
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
char *Fl_Text_Buffer::static_buffer();
</pre>
</div></td></table></html>
as 
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
char *static_buffer();
</pre>
</div></td></table></html>


<br><br>
At line 26 in ''<nowiki>~/efltk/efltk/Fl_Combo_Box.h</nowiki>'', change these two lines
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
static void Fl_Combo_Box::cb_browse(Fl_Widget *w, void *data);
static void Fl_Combo_Box::cb_button(Fl_Widget *w, void *data);
</pre>
</div></td></table></html>
as 
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
static void cb_browse(Fl_Widget *w, void *data);
static void cb_button(Fl_Widget *w, void *data);
</pre>
</div></td></table></html>


## # Compiling eFLTK
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd ~/efltk
./configure
./emake
</pre></div></td></table></html>
<br>

## # Installing eFLTK
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su
./emake install
echo "/usr/local/lib" >> /etc/ld.so.conf
ldconfig
exit
</pre></div></td></table></html>
<br>

### # Before compiling RTAI modules
If you want to compile RTAI with RTAI-Lab support, don't forget to check "''RTAI Lab  --->  RTAI Lab''" when you configure RTAI using "''make menuconfig''" command.


## # Compiling RTAI modules
Use only one method, not both.

### # Method 1: Classic way
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
cd /usr/src/modules/rtai
make menuconfig
</pre></div></td></table></html>
<br>

If you only want to run EMC2, default values are OK. Save and exit.

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
make
make install
reboot
</pre></div></td></table></html>
<br>

Boot with the new RTAI kernel.


### # Method 2: Debian way
## # Configuring
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
cd /usr/src/modules/rtai
make menuconfig
</pre></div></td></table></html>
<br>

If you only want to run EMC2, default values are OK. Save and exit.


## # Preparing Debian's files
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
mkdir debian
cd debian
touch changelog
touch compat
touch control.modules.in
touch copyright
touch rules
chmod 755 rules
</pre></div></td></table></html>
<br>

Edit /usr/src/modules/rtai/debian/changelog with your favorite editor. See [http:#usr_src_modules_rtai_debian_changelog]<br>
Edit /usr/src/modules/rtai/debian/compat with your favorite editor. See [http:#usr_src_modules_rtai_debian_compat]<br>
Edit /usr/src/modules/rtai/debian/control.modules.in with your favorite editor. See [http:#usr_src_modules_rtai_debian_control_modules_in]<br>
Edit /usr/src/modules/rtai/debian/copyright with your favorite editor. See [http:#usr_src_modules_rtai_debian_copyright]<br>
Edit /usr/src/modules/rtai/debian/rules with your favorite editor. See [http:#usr_src_modules_rtai_debian_rules]<br>



## # Compiling
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src/linux
make-kpkg --append-to-version -rtai --added-modules rtai modules_clean
make-kpkg --append-to-version -rtai --added-modules rtai modules_image
</pre></div></td></table></html>
<br>

## # Installing RTAI modules
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src
dpkg -i rtai-modules-2.6.17-rtai_3.5+r1_i386.deb
dpkg -i rtai-dev-2.6.17-rtai_3.5+r1_i386.deb
reboot
</pre></div></td></table></html>
<br>

Boot with the new RTAI kernel.


## # Testing RTAI
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
cd /usr/realtime/testsuite/user/latency; ./run
cd /usr/realtime/testsuite/user/preempt/; ./run
cd /usr/realtime/testsuite/user/switches/; ./run
cd /usr/realtime/testsuite/kern/latency/; ./run
cd /usr/realtime/testsuite/kern/preempt/; ./run
cd /usr/realtime/testsuite/kern/switches/; ./run
exit
</pre></div></td></table></html>
<br>
If you have a problem with test results, see [RTAI Latency Test](http:/cgi-bin/emcinfo.pl?TroubleShooting#RTAI_Latency_test)
<br><br>
If you only want to run EMC2, your RTAI system is ready now. You don't need to read the following steps.<br>
You can continue from [Debian Etch Compile LinuxCNC](Debian_Etch_Compile_LinuxCNC.html)



## # Installing Scilab and Scicos
Scilab is an open source software which has been developed for system control and signal processing applications. Scicos (Scilab Connected Object Simulator) is a Scilab package for modeling and simulation of dynamical systems including both continuous and discrete sub-systems. Scicos includes a graphical editor for constructing models by interconnecting blocks (representing predefined basic functions or user defined functions). You can develop realtime systems using RTAI-Lab's Scilab macros in Scilab

But you don't need Scilab to run EMC2. If you only want to run EMC2, skip this step.

<html><table border="0" bgcolor="#e3c3c3"><td align="left"><div class=wikitext>
<b>NOTE:</b> The instructions in this document are for Scilab-4.1.1 because Scilab-4.1.2 has some problem with RTAI-3.5. If you want to install Scilab-4.1.2, see <a href="https://mail.rtai.org/pipermail/rtai/2008-January/018627.html">Roberto Bucher's e-mail message</a>
</div></td></table></html>

### # Getting Scilab's source
Scilab which is in Debian Etch's repository, is problematic. Therefore, download Scilab's source files from Scilab's repository.

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
cd /usr/local/
wget [http://www.scilab.org/download/4.1.1/scilab-4.1.1-src.tar.gz](http://www.scilab.org/download/4.1.1/scilab-4.1.1-src.tar.gz)
tar zxf scilab-4.1.1-src.tar.gz
</pre></div></td></table></html>
<br>

### # Installing build dependencies for Scilab
You need some packages to build Scilab. Before running the following commands, check your ''/etc/apt/sources.list''. If the "''deb-src''" and "''non-free''" repositories are not there, add them. Your sources.list file looks like as
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
deb     [http://ftp.de.debian.org/debian/](http://ftp.de.debian.org/debian/)          etch            main contrib non-free
deb-src [http://ftp.de.debian.org/debian/](http://ftp.de.debian.org/debian/)          etch            main contrib non-free
deb     [http://ftp.de.debian.org/debian-security/](http://ftp.de.debian.org/debian-security/) etch/updates    main contrib non-free
deb-src [http://ftp.de.debian.org/debian-security/](http://ftp.de.debian.org/debian-security/) etch/updates    main contrib non-free
</pre>
</div></td></table></html>

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get update
apt-get build-dep scilab
</pre></div></td></table></html>
<br>

Because of build dependencies, the following packages will be installed:
    autoconf cdbs cpp-3.4 diffstat g77 g77-3.4 gawk gcc-3.4 libg2c0-dev libice-dev libpvm3 
    libreadline5-dev libsm-dev libxmu-dev libxmu-headers libxpm-dev libxt-dev ocaml-base-nox 
    ocaml-interp ocaml-nox pvm pvm-dev quilt tcl8.4-dev tk8.4-dev x-dev xaw3dg-dev


### # Compiling Scilab
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/local/scilab-4.1.1
./configure --without-java --with-tcl-library=/usr/lib --with-tcl-include=/usr/include/tcl8.4
make all
ln -s /usr/local/scilab-4.1.1/bin/scilab /usr/local/bin/scilab
</pre></div></td></table></html>
<br>

Don't use "''make install''" to install Scilab.


### # Editing Scilab's PATH
<nowiki>Scilab/Scicos</nowiki> need to know the path of the realtime binary files to work with RTAI.<br>

At line 51 in <nowiki>/usr/local/scilab-4.1.1/bin/scilab</nowiki>, change this line
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
PATH=$PATH:$SCI:$SCI/util
</pre>
</div></td></table></html>
as
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
PATH=$PATH:$SCI:$SCI/util:/usr/realtime/bin
</pre>
</div></td></table></html>


At line 63 in <nowiki>/usr/local/scilab-4.1.1/bin/scilab</nowiki>, change this line
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
PATH=$PATH:$SCI:$SCI/util
</pre>
</div></td></table></html>
as
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
PATH=$PATH:$SCI:$SCI/util:/usr/realtime/bin
</pre>
</div></td></table></html>


### # Installing RTAI-Lab's Scilab macros
If you install RTAI with classic way, to install macros
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src/modules/rtai/rtai-lab/scilab/macros/
make
</pre></div></td></table></html>
<br>

If you install RTAI with Debian way, to install macros
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/realtime/rtai-lab/scilab/macros/
make
</pre></div></td></table></html>
<br>


### # Adding Scilab link to X window's menu
If you want to see Scilab link in your X window's menu:
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install scilab-doc
touch /usr/share/menu/scilab
</pre></div></td></table></html>
<br>

Edit ''/usr/share/menu/scilab'' with your favorite editor.
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
?package(scilab-doc):\
  needs="x11"\
  section="Apps/Math"\
  title="Scilab 4.1.1"\
  command="/usr/local/bin/scilab"

?package(scilab-doc):\
  needs="text"\
  section="Apps/Math"\
  title="Scilab 4.1.1"\
  command="/usr/local/bin/scilab -nw"

</pre>
</div></td></table></html>

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
update-menus
exit
</pre></div></td></table></html>
<br>

### # Scilab user's config
If you install RTAI with classic way, as normal user
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/src/modules/rtai/rtai-lab/scilab/macros/
make user
</pre></div></td></table></html>
<br>

If you install RTAI with Debian way, as normal user
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /usr/realtime/rtai-lab/scilab/macros/
make user
</pre></div></td></table></html>
<br>


## # Comedi support for RTAI
The Comedi project develops open-source drivers, tools, and libraries for data acquisition. You don't need to install Comedi, Comedilib and Comedi kernel module to run EMC2. If you only want to run EMC2, skip this step.

Firstly, finish to install and to test RTAI. If everything is OK, you can start to install Comedi.


### # Installing Comedilib
As normal user
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd
wget [http://www.comedi.org/download/comedilib-0.8.0.tar.gz](http://www.comedi.org/download/comedilib-0.8.0.tar.gz)
tar zxf comedilib-0.8.0.tar.gz
cd comedilib-0.8.0
./configure
make
su 
make install
exit
</pre></div></td></table></html>
<br>

### # Installing Comedi
As normal user, do the followings:
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd
wget [http://www.comedi.org/download/comedi-0.7.74.tar.gz](http://www.comedi.org/download/comedi-0.7.74.tar.gz)
tar zxf comedi-0.7.74.tar.gz
cd comedi-0.7.74/
./configure --disable-pcmcia
make
su 
make install
depmod -a
make dev
cp include/linux/comedi.h /usr/local/include/
cp include/linux/comedilib.h /usr/local/include/
</pre></div></td></table></html>
<br>

<html><table border="0" bgcolor="#e3c3c3"><td align="left"><div class=wikitext>
<b>FIX:</b> Sometimes "<i>make install</i>" don't install the comedi kernel modules to the right place.<br>
I couldn't find what causes this. If there is nothing in <i>/lib/modules/2.6.17-rtai/comedi/</i>, use the following commands to solve the problem.
<br>
<pre>
cp -R /lib/modules/2.6.17/comedi/* /lib/modules/2.6.17-rtai/comedi/
depmod -a
</pre>
</div></td></table></html>
<br>

Create a startup script to create Comedi devices at boot time.
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /etc/init.d
touch comedi-dev
chmod 755 comedi-dev
update-rc.d comedi-dev start 30 2 3 4 5 .
</pre></div></td></table></html>
<br>

Edit /etc/init.d/comedi-dev with your favorite editor.<br>
''/etc/init.d/comedi-dev''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
#!/bin/sh -e

for n in `seq 0 15`; do
        f="/dev/comedi$n"
        if [ ! -c $f ] ; then
                mknod -m 666 $f c 98 $n
        fi
done
</pre>
</div></td></table></html>
<br>

We need the following symbolic links 
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
mkdir /usr/local/include/linux
cd /usr/local/include/linux/
ln -s /usr/local/include/comedi.h comedi.h
ln -s /usr/local/include/comedilib.h comedilib.h
cd /usr/include/
ln -s /usr/local/include/comedi.h comedi.h
ln -s /usr/local/include/comedilib.h comedilib.h
cd /usr/include/linux/
ln -s /usr/local/include/comedi.h comedi.h
ln -s /usr/local/include/comedilib.h comedilib.h
</pre></div></td></table></html>
<br>

### # Compiling RTAI with Comedi support
Repeat [Compiling RTAI modules](http:#Compiling_RTAI_modules) step. Before installing the new RTAI, remove old one. <br>
At "''make menuconfig''" step, don't forget to check "''Comedi support over LXRT''" and "''RTAI-Lab''"<br>
    Add-ons  ---> Comedi support over LXRT --> enable
    Add-ons  ---> COMEDI installation directory ---> /usr/local
    RTAI Lab ---> RTAI Lab


## # Files' contents
### # /etc/init.d/rtai-dev
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
#!/bin/sh -e

if [ ! -e /dev/rtai_shm ] ; then
 	mknod -m 666 /dev/rtai_shm c 10 254
fi

for n in `seq 0 9`; do
	f="/dev/rtf$n"
	if [ ! -c $f ] ; then
		mknod -m 666 $f c 150 $n
	fi
done
</pre></div></td></table></html>


### # /usr/src/modules/rtai/debian/changelog
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
rtai (3.5) unstable; urgency=low

  * Initial Release.

    -- maintainer &lt;maintainer@domain.com&gt;  Sat, 23 Sep 2006 00:39:32 +0300
</pre></div></td></table></html>


### # /usr/src/modules/rtai/debian/compat
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
5
</pre></div></td></table></html>


### # /usr/src/modules/rtai/debian/control.modules.in
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
Source: rtai
Section: devel
Priority: optional
Maintainer: maintainer &lt;maintainer@domain.com&gt;
Build-Depends: debhelper (>= 5)
Standards-Version: 3.7.2

Package: rtai-modules-_KVERS_
Architecture: any
Provides: rtai-modules
Depends: linux-image-_KVERS_
Description: rtai modules for Linux (kernel _KVERS_).
    This package contains the set of loadable kernel modules for the RTAI realtime
    extension.
    .
    This package contains the compiled kernel modules for _KVERS_
    .
    If you have compiled your own kernel, you will most likely need to build your
    own rtai-modules.  The rtai-source package has been provided for use with the
    Debian kernel-package utility to produce a version of rtai-module for your
    kernel.

Package: rtai-dev-_KVERS_
Architecture: any
Provides: rtai-headers
Depends: linux-headers-_KVERS_, _GCC_
Description: rtai headers for compiling realtime modules.
    This package contains the set of headers and helper scripts for the RTAI realtime
    extension.
</pre></div></td></table></html>


### # /usr/src/modules/rtai/debian/copyright
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
This package was debianized by maintainer &lt;maintainer@domain.com&gt;
on Sat, 16 Sep 2006 00:39:32 +0300.

It was downloaded from [http://www.rtai.org/](http://www.rtai.org/)

Upstream Authors: See RTAI Team at [http://www.rtai.org/](http://www.rtai.org/)

Copyright: see AUTHORS

License:

  This program is free software; you can redistribute it and/or modify
  it under the terms of the GNU General Public License as published by
  the Free Software Foundation; either version 2 of the License, or
  (at your option) any later version.

  This program is distributed in the hope that it will be useful,
  but WITHOUT ANY WARRANTY; without even the implied warranty of
  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  GNU General Public License for more details.

  You should have received a copy of the GNU General Public License
  along with this package; if not, write to the Free Software
  Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA  02110-1301 USA

The Debian packaging is (C) 2007, maintainer &lt;maintainer@domain.com&gt; and
is licensed under the GPL, see `/usr/share/common-licenses/GPL'.
</pre></div></td></table></html>


### # /usr/src/modules/rtai/debian/rules
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
#!/usr/bin/make -f

PACKAGE := rtai-modules
MA_DIR ?= /usr/share/modass
-include $(MA_DIR)/include/generic.make
-include $(MA_DIR)/include/common-rules.make

# architecture we're building for
DEB_HOST_ARCH ?= $(shell dpkg-architecture -qDEB_HOST_ARCH)

ARCH_TARGET := $(DEB_HOST_ARCH)-elf

ifeq ($(DEB_HOST_ARCH),amd64)
	ARCH_TARGET := x86_64-elf
endif

ifeq ($(DEB_HOST_ARCH),powerpc)
	ARCH_TARGET := powerpc-be-eabi
endif

ifeq ($(DEB_HOST_ARCH),mips)
	ARCH_TARGET := mipsisa32-be-elf
endif

ifeq ($(DEB_HOST_ARCH),mipsel)
	ARCH_TARGET := mipsisa32-be-elf
endif

ifeq ($(DEB_HOST_ARCH),arm)
	ARCH_TARGET := arm9-le-thumb-elf
endif

.PHONY: kdist_config fix_cdeps
fix_cdeps:
	cd debian ; cp control.modules.in control.modules.tmp 2>/dev/null ; \
		sed -e 's/_GCC_/$(CC)/g' < control.modules.tmp > control.modules.in ; \
		rm control.modules.tmp

kdist_config: fix_cdeps prep-deb-files

.PHONY: binary_modules binary-modules
binary-modules: binary_modules
binary-modules: kdist_config
	dh_testdir
	dh_testroot
	dh_clean -k

	# Build and install the module
	$(MAKE) install DESTDIR=$(CURDIR)/debian/rtai-dev-$(KVERS)

	# Move the kernel modules to the correct location
	mkdir -p $(CURDIR)/debian/rtai-modules-$(KVERS)/usr/realtime/modules
	mv -f $(CURDIR)/debian/rtai-dev-$(KVERS)/usr/realtime/modules/* $(CURDIR)/debian/rtai-modules-$(KVERS)/usr/realtime/modules/

	# copy the Scilab macros in deb
	mkdir -p $(CURDIR)/debian/rtai-modules-$(KVERS)/usr/realtime/rtai-lab/scilab/macros
	cp -fr $(CURDIR)/rtai-lab/scilab/macros/* $(CURDIR)/debian/rtai-modules-$(KVERS)/usr/realtime/rtai-lab/scilab/macros/

	dh_installdebconf
	dh_installdocs
	dh_compress
	dh_installdeb
	dh_makeshlibs -prtai-dev-$(KVERS)
	dh_shlibdeps -prtai-dev-$(KVERS)
	dh_gencontrol -- -v$(VERSION)
	dh_md5sums
	dh_builddeb --destdir=$(DEB_DESTDIR)

.PHONY: kdist_clean
kdist_clean:
#	dh_testdir
#	dh_testroot
#	dh_clean
#	rm -f install.log
#	$(MAKE) -C $(CURDIR) distclean
</pre></div></td></table></html>

### # /etc/init.d/comedi-dev
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
#!/bin/sh -e

for n in `seq 0 15`; do
        f="/dev/comedi$n"
        if [ ! -c $f ] ; then
                mknod -m 666 $f c 98 $n
        fi
done
</pre></div></td></table></html>


## # Additional info
### # Kernel 2.6.17 and RTAI 3.4
RTAI 3.4 works fine with kernel 2.6.17 in Debian Etch. But there is a small problem in its patch file ''hal-linux-2.6.17-i386-1.3-08.patch'' 

To fix the problem, delete the following part from the patch file.<br>
8 lines after the line 2934
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
@@ -765,7 +767,6 @@ config HOTPLUG_CPU

    endmenu

-
    menu "Power management options (ACPI, APM)"
        depends on !X86_VOYAGER
</pre>
</div></td></table></html>


### # Kernel 2.6.19-7 and RTAI 3.5
I tried to compile RTAI 3.5 with kernel 2.6.19-7 in Debian Etch. Everything is OK until the [Testing RTAI](http:#Testing_RTAI) step but I couldn't start the RTAI's latency test. Maybe there is a problem in my hardware.


### # Scilab 4.1.2
Scilab-4.1.2 has some problem with RTAI 3.6 and olders. If you want to install Scilab-4.1.2, see <html><a href="https://mail.rtai.org/pipermail/rtai/2008-January/018627.html">Roberto Bucher's e-mail message</a></html>

