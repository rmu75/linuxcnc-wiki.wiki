The <b>R</b>eal-<b>T</b>ime <b>A</b>pplication <b>I</b>nterface is a hard real-time extension to the Linux kernel, contributed in accordance with the Free Software guidelines. It provides the features of an industrial-grade RTOS, seamlessly accessible from the powerful and sophisticated GNU/Linux environment.<br><br>
It is best to read the documentation from RTAI.org, but here are a few directions to get the job done.<br><br>
There are a few steps you need to follow in order to install RTAI on your linux: (for some real handholding see [RtaiSteps)](RtaiSteps).html)

1. Get a kernel source from [http://www.kernel.org](http://www.kernel.org) . For example 2.4.21(http://www.kernel.org/pub/linux/kernel/v2.4/linux-2.4.21.tar.bz2)<br><br>

2. Get a RTAI-package from [http://www.rtai.org](http://www.rtai.org) . For example RTAI-3.1 (http://download.gna.org/rtai/stable/v3/rtai-3.1.tar.bz2)<br><br>

3. Unpack the kernel source:<br><br>
&nbsp; &nbsp; # cd /usr/src<br>
&nbsp; &nbsp; # tar xvjf linux-2.4.21.tar.bz2<br>
&nbsp; &nbsp; # ln -s linux-2.4.21 linux<br><br>

4. Unpack RTAI to /usr/src/rtai-3.1:<br><br>
&nbsp; &nbsp; # tar xvjf rtai-3.1.tar.bz2<br>
&nbsp; &nbsp; # ln -s rtai-3.1 rtai<br><br>

5. Patch the kernel (this will modify the kernel source to contain the RTAI-extensions): <br><br>
&nbsp; &nbsp; # cd /usr/src/linux<br>
&nbsp; &nbsp; # patch -p1 < ../rtai/rtai-core/arch/i386/patches/hal12-2.4.21.patch<br><br>

6. Configure the kernel: <br><br>
&nbsp; &nbsp; # make menuconfig<br><br>
&nbsp; &nbsp; Make sure that <br>
&nbsp; &nbsp; - "Adeos" is selected<br>
&nbsp; &nbsp; - "Loadable module support -> Set version information on all module symbols" is disabled <br>
&nbsp; &nbsp; - Disable all Power Management options.<br><br>

7. Compile the kernel: <br>
<br>
&nbsp; &nbsp; # make dep<br>
&nbsp; &nbsp; # make bzImage<br>
&nbsp; &nbsp; # make modules<br>
&nbsp; &nbsp; # make modules_install<br><br>

8. Install the kernel: <br>
<br>
&nbsp; &nbsp; # cd /usr/src/linux<br>
&nbsp; &nbsp; # cp arch/i386/boot/bzImage /boot/vmlinuz-2.4.21-adeos<br>
&nbsp; &nbsp; # cp System.map /boot/System.map-2.4.21-adeos<br><br>

9. Modify LILO or GRUB for the new kernel

10. After the kernel is compiled and installed successfully, compile RTAI: <br>
<br>
&nbsp; &nbsp; # cd /usr/src/rtai<br>
&nbsp; &nbsp; # make menuconfig<br>
&nbsp; &nbsp; # make<br>
&nbsp; &nbsp; # make install<br><br>

11. If no errors occured, reboot now, select the new kernel from the GRUB/LILO menu.<br>

12. To test RTAI: <br>
<br>
&nbsp; &nbsp; # cd /usr/realtime/testsuite/kern/latency/<br>
&nbsp; &nbsp; # ./run
