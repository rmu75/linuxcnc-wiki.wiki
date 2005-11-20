EMC2 is under active development and currently is in the "beta test" stage. Nightly tarballs of EMC2 are available: <br>http://solaris.cs.utt.ro/~emc/
<br>http://fenn.dyndns.org/pub/emc/
<br>EMC2 is also available by [CVS](CVS.html) checkout from Sourceforge.

You need to have a working realtime OS installed, either RT-Linux or RTAI. Generic instructions for patching a realtime kernel can be found on the [RtaiSteps](RtaiSteps.html) page. The realtime kernel is already installed on a [BDI](BDI.html) or [Puppy](Puppy.html) distribution. There are .deb's of the patched kernel available [here](http://homepage.ntlworld.com/bdi-emc/debian) or [here](http://solaris.cs.utt.ro/~emc/debian/pool/extras/k/).  There are no realtime kernel .rpm's available yet.


Once you have the source code, you should be able to compile it using the "standard" Linux method (note that you configure and compile from within the src/ directory, not from the top level emc2 directory):

    cd emc2/src
    ./configure
    make

The configure script attempts to locate all the dependencies, such as your realtime OS installation, libraries, and so on. If your system has things in non-standard places, configure may not find them. There are command line options for configure that allow you to tell it where to look. To see the list of command line options, type:

    ./configure --help

(Note: If you have a BDI-4 system, go to the [BDI-4_Compile_EMC2](BDI-4_Compile_EMC2.html) page for a more specific set of instructions.)

Additional information that may prove helpful is in docs/README and docs/INSTALL

Note that EMC2 currently does NOT have a "make install". Since it is still in beta test, we recommend that you do not install it on your system, simply run it from the directory in which you compiled it. To run EMC2, switch to the top level emc2 directory (one level up from the src/ directory where you compiled it) and type:

    scripts/emc.run configs/emc.ini

If you wish to change the configuration, make a copy of configs/emc.ini, edit it as needed, and specify it instead of the original emc.ini when you start EMC2. 

# Pitfalls

To be able to compile the kernel-modules, you should use the same compiler which was used to compile the kernel you are using.
In my case the compiler was updatet by "apt-get update; apt-get upgrade" from gcc-3.3 to gcc-4.0.
EMC2 is guessing the compiler by querying "/usr/realtime/bin/rtai-config" for the used compiler, which results to gcc, the default compiler in the system, which changed by update.

If you already are running on the realtime kernel, you will get the used compiler by

    cat  /proc/version

which in this case was "gcc-Version 3.3.5".

After changing 

    RTAI_CC="gcc"
    RTAI_CXX="g++"

to

    RTAI_CC="gcc-3.3"
    RTAI_CXX="g++-3.3"

the kernel modules where loadable.







