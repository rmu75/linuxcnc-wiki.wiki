This is for kernel version 2.2.18.  If you have a 2.4 kernel, substitue the appropriate kernel number below.  For instance Redhat 9 shipped with kernel 2.4.20, so you would use linux_2_4_20 for building on Redhat 9.<br>&nbsp;--cradek

<pre>
mkdir emc-build
cd emc-build
                                                                                
cvs -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc login
[hit return at the password prompt]
cvs -z3 -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc co -P rcslib
cvs -z3 -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc co -P -r cradek_stable emc
                                                                                
[build rcslib]
                                                                                
cd rcslib
./buildrcs linux_2_2_18
                                                                                
[build emc]
                                                                                
cd ../emc/src
make PLAT=linux_2_2_18
                                                                                
[try it out!]
                                                                                
cd ..
./sim.run
</pre>
