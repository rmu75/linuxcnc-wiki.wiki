The following is copied from an email I sent to the emc-users
list on Jan 31 2005 14:43 UTC. These instructions are specifically
for someone running Linux kernel version 2.2.18 and using the RTLinux 3.0 
realtime system.  I believe this is a BDI-2.xx install.  
If your system is different you will have different values for PLAT
but this is exactly the procedure you use. <br><br> If you get an error
about <tt>&lt;pci/pci.h&gt;</tt>, install the <tt>pciutils-devel</tt> package.  
This was not installed by default on BDI-2.xx.<br>
&nbsp;-- cradek

<pre>

Let's build emc1/cvs in a new directory:
                                                                                
mkdir emc-build
cd emc-build
                                                                                
[follow the directions on [http://sourceforge.net/cvs/?group_id=6744]](http://sourceforge.net/cvs/?group_id=6744])
                                                                                
cvs -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc login
[hit return at the password prompt]
cvs -z3 -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc co -P rcslib emc
                                                                                
[build rcslib]
                                                                                
cd rcslib
./buildrcs linux_2_2_18
./buildrcs rtlinux_3_0
                                                                                
[build emc]
                                                                                
cd ../emc/src
make PLAT=linux_2_2_18
make PLAT=rtlinux_3_0
                                                                                
[try it out!]
                                                                                
cd ..
./sim.run
                                                                                
</pre>
