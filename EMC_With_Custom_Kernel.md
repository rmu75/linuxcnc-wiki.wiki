## ''Contents''
<toc>
----

## # Overview

This tutorial will describe how to build a custom rtai enabled kernel, compile EMC2 to work with that kernel, and finally generate binary packages both for that kernel and EMC. The environment used is a standard install of Ubuntu 8.04 desktop. This tutorial is based on getting EMC to utilize Symetric Multi-Processing (SMP) on processors such as the Intel Atom 330.

If you are just looking for the smp pre-compiled packages, they can be found here:<br>
[http://linuxcnc.org/experimental/hardy/smp/](http://linuxcnc.org/experimental/hardy/smp/)

## # Getting Started

It is important to have a machine set up for the desired task. A high capacity drive such as the now relatively inexpensive ones in the 500MB to 1.5 TB capacity will come in handy. The environment used for this tutorial consistend of three bootable partitions as follows:<br><br>
Partition 1:  Partition for building the original kernel to be applied to EMC. <br>
Partition 2:  Partition for building the kernel, rtai and EMC. <br>
Partition 3:  Partition for binary installation of the built kernel and EMC. <br>

While it is not the purpose of this turorial to show how to modify a kernel for a specific purpose, a kernel must be built with the desired attributes. One good example can be found here: <br>
[Debian_Lenny_Compile_RTAI](Debian_Lenny_Compile_RTAI.html)

Use partition #1 to build the custom kernel. Once the kernel is built, save the ".config" file created from building the kernel, it will be required later. To prevent package conflicts, using a fresh install of Ubuntu 8.04 on the second partition is highly recommended. Once Ubuntu is installed, ignore any prompts to install updates at least until after successfully completing the steps described here.

### # Download the kernel and rtai source code

Boot to the second partition to build the kernel and header packages, the rtai package, and EMC2 itself. Once running from the second partition, download the kernel, rtai and EMC2 source code into the home folder. Please note, the download locations change with each release. The version for this tutorial is 2.3 which can be downloaded as follows:<br>
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>wget [http://www.linuxcnc.org/hardy/dists/hardy/emc2.3/source/emc2_2.3.0.tar.gz](http://www.linuxcnc.org/hardy/dists/hardy/emc2.3/source/emc2_2.3.0.tar.gz)
wget [http://www.linuxcnc.org/hardy/dists/hardy/base/source/linux_2.6.24-16.30-linuxcnc.4.tar.gz](http://www.linuxcnc.org/hardy/dists/hardy/base/source/linux_2.6.24-16.30-linuxcnc.4.tar.gz)
wget [http://www.linuxcnc.org/hardy/dists/hardy/base/source/rtai_3.6.1-linuxcnc.4.tar.gz](http://www.linuxcnc.org/hardy/dists/hardy/base/source/rtai_3.6.1-linuxcnc.4.tar.gz)
</pre></div></td></tr></table></html>
Now extract all three files. The easiest way is from "Places | Home Folder", right click on the files and select "Extract Here". This will create three folders, "emc2-<current version>" i.e. "emc2-2.3.0", "ubuntu-hardy", and "rtai".

Also you can find kernel source here: [http://www.linuxcnc.org/dists/lucid/base/source/](http://www.linuxcnc.org/dists/lucid/base/source/)

### # Install required packages

Open a terminal session, or use synaptic to install the following packages. Command line install is shown below.<br><br>
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install fakeroot debhelper libpth-dev libgtk2.0-dev kernel-wedge
sudo apt-get install tcl8.4-dev tk8.4-dev bwidget python2.5-dev python-tk python-dev
sudo apt-get install mesa-common-dev libglu1-mesa-dev libgtk2.0-dev libgnomeprintui2.2-dev
sudo apt-get install libncurses5-dev libxaw7-dev gettext libreadline5-dev
sudo apt-get install lyx texlive-extra-utils imagemagick tetex-bin tetex-extra groff

sudo apt-get build-dep linux-image-2.6.24-23-generic
</pre></div></td></tr></table></html>

## # Build the Kernel
### # Modify files for compiling the kernel

Navigate to the folder ~/ubuntu-hardy/debian/binary-custom.d/<br>
Make a copy of the rtai folder, and rename it to something meaningful such as 'rtaismp'. For the remainder of this tutorial the custom name used will be rtaismp. Substitute whatever name is chosen for your custom kernel where ever rtaismp is used.<br>
Navigate to the just created folder (rtaismp).<br>
Here is where the ".config" file mentioned at the beginning comes in. Copy the ".config" file into this folder. Rename the existing "config.i386" to something else, such as "config-old.i386". Then rename ".config" to config.i386. <br>
Note: If using the file browser, ".config" will be a hidden file. Be sure to turn on "View | Show Hidden Files".

Navigate back to the debian folder, then to rules.d. <br>
Edit the file i386.mk, adding the name of the new rtai folder as follows: <br>
<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
custom_flavours = rt xen openvz rtai <br>
                <strong>To</strong> <br>
custom_flavours = rt xen openvz rtai rtaismp
</pre></div></td></tr></table></html><br>

Then edit 0-common-vars.mk, again adding the name of the copied rtai folder (rtaismp). <br>
<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
all_custom_flavours = lpia rt lpiacompat xen openvz rtai <br>
                <strong>To</strong> <br>
all_custom_flavours = lpia rt lpiacompat xen openvz rtai rtaismp
</pre></div></td></tr></table></html><br>

While this should not be necessary, it is suggested to delete the files debian/control.stub and debian/control relative to the top directory (ubuntu-hardy), before doing the next step. Then in the terminal session, and again from the top directory run: <br>
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
debian/rules debian/control.stub
debian/rules debian/control
</pre></div></td></tr></table></html>

Edit build.sh from the base ubuntu-hardy folder, and change the part of the first line as follows. <br>
<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
custom-binary-rtai
         <strong>To</strong>
custom-binary-rtaismp
</pre></div></td></tr></table></html><br>

Now build the kernel as follows:
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
./build.sh
</pre></div></td></tr></table></html>

Accept all of the defaults and sit back and wait. This can take a while, especially on slower processors.

## # Install the New Kernel

Assuming the processor is compatible with the kernel just built, the packages can be installed to the local machine. Otherwise they need to be copied to the target machine. The package files will be found in the root folder. The instructions below assume installing to the local machine.

Install the kernel and kernel headers as follows:
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd ~/
sudo dpkg -i linux-image-2.6.24-16-rtaismp_2.6.24-16.30.linuxcnc.4_i386.deb
sudo dpkg -i linux-headers-2.6.24-16-rtaismp_2.6.24-16.30.linuxcnc.4_i386.deb
</pre></div></td></tr></table></html>

Reboot and select the rtaismp kernel from the grub boot loader if it is not already the default kernel.

## # Build and Install the RTAI package

### # Build the RTAI package

From the rtai folder, open the file debian/rules and change the first line as follows:
<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
KERNEL_VER=2.6.24-16-rtai
         <strong>To</strong>
KERNEL_VER=2.6.24-16-rtaismp
</pre></div></td></tr></table></html><br>

Next, in the same folder, edit the file "control" and change as follows:

<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
Build-Depends: linux-headers-2.6.24-16-rtai
Package: rtai-modules-2.6.24-16-rtai
Depends: linux-image-2.6.24-16-rtai
         <strong>To</strong>
Build-Depends: linux-headers-2.6.24-16-rtaismp
Package: rtai-modules-2.6.24-16-rtaismp
Depends: linux-image-2.6.24-16-rtaismp
</pre></div></td></tr></table></html><br>

Build RTAI as follows from the base rtai folder:
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
./build
</pre></div></td></tr></table></html>

### # Install the RTAI package

Install the rtai package as follows:
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd ~/
sudo dpkg -i rtai-modules-2.6.24-16-rtaismp_3.6.1-linuxcnc.4_i386.deb
</pre></div></td></tr></table></html>

And finally do a reboot.

## # Build and Install EMC packages

### # Build the EMC packages

From a terminal session goto the root emc folder and enter the following commands:
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
cd ~/emc2-2.3.0
debian/configure -r
debuild
</pre></div></td></tr></table></html>

The last command will take a while.

### # Copy packages to the intended target

While the EMC packages can be installed to the current partition, this tutorial will do a binary only install to the third partition. After performing a standard install of Ubuntu 8.04 desktop, copy the following packages to the instance on the third partition.
<html><table border="0" bgcolor="#ece7cb"><tr><td align="left"><div class=wikitext><pre>
linux-image-2.6.24-16-rtaismp_2.6.24-16.30.linuxcnc.4_i386.deb
linux-headers-2.6.24-16-rtaismp_2.6.24-16.30.linuxcnc.4_i386.deb
rtai-modules-2.6.24-16-rtaismp_3.6.1-linuxcnc.4_i386.deb
emc2_2.3.0_i386.deb
</pre></div></td></tr></table></html><br>

Optionally copy the packages starting emc2-firmware... as needed if any of the Mesa Hostmot2 drivers are required by the intended configuration.

### # Install the Packages

Install the packages in the following order on the target partition.
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
sudo dpkg -i linux-image-2.6.24-16-rtaismp_2.6.24-16.30.linuxcnc.4_i386.deb
sudo dpkg -i rtai-modules-2.6.24-16-rtaismp_3.6.1-linuxcnc.4_i386.deb
</pre></div></td></tr></table></html>

Reboot to the installed (rtaismp) kernel. Then install the EMC packages.
<html><table border="0" bgcolor="#eeeeee"><tr><td align="left"><div class=wikitext><pre>
sudo dpkg -i emc2_2.3.0_i386.deb
</pre></div></td></tr></table></html>

Install any firmware packages required by the intended configurations and do one final reboot. Once it has rebooted you should be able to run EMC, particularly any of the configurations under "sim". 

## # Notes

### # Modify menu.lst
If the intent is to install an smp kernel as per these instructions, edit /boot/grub/menu.lst and add "isolcpus=1" to the end of the kernel line of the rtaismp kernel. This will dedicate the second CPU to the real time tasks, resulting in a significant increase in performance.

### # System Monitor
The system monitor (System | Administration | System Monitor) can be used to show that 2 CPUs are recognized, however if menu.lst is modified as above, CPU 2 will always show a load of 0%. This is not an indication of a problem other than system monitor does not report properly on a CPU dedicated to real time tasks.

