## Supported Platforms

LinuxCNC 2.7 supports the following platforms:

|| '''Distribution''' || '''Architecture''' || '''kernel''' || '''apt source line'''                                     || '''typical use''' ||
|| Ubuntu Lucid       || i386               || RTAI         || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) lucid base 2.7-rtai</tt>     || machine control   ||
|| Ubuntu Lucid       || i386 & amd64       || vanilla      || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) lucid base 2.7-uspace</tt>   || simulation        ||
|| Ubuntu Precise     || i386               || RTAI         || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) precise base 2.7-rtai</tt>   || machine control   ||
|| Ubuntu Precise     || i386 & amd64       || vanilla      || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) precise base 2.7-uspace</tt> || simulation        ||
|| Debian Wheezy      || i386               || RTAI         || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) wheezy base 2.7-rtai</tt>    || machine control   ||
|| Debian Wheezy      || i386 & amd64       || RT-Preempt   || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) wheezy base 2.7-uspace</tt>  || machine control   ||
|| Debian Wheezy      || i386 & amd64       || vanilla      || <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) wheezy base 2.7-uspace</tt>  || simulation        ||

The RTAI kernels are available in the linuxcnc.org debian archive.

The RT-Preempt kernels are available in the debian.org debian archive, as part of Debian Wheezy.


## INI changes required

To be determined...
