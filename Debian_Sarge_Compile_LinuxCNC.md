## ''Contents''
<toc>
----

This page describes how to prepare Debian Sarge to compile EMC2 and AXIS.


## # Installing Deb Packages
### # Apt Configuration Files
'''/etc/sources.list (sample)'''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
deb      [http://ftp.de.debian.org/debian](http://ftp.de.debian.org/debian)           sarge            main contrib non-free
deb-src  [http://ftp.de.debian.org/debian](http://ftp.de.debian.org/debian)           sarge            main contrib non-free
deb      [http://ftp.de.debian.org/debian-security](http://ftp.de.debian.org/debian-security)  sarge/updates    main contrib non-free
deb-src  [http://ftp.de.debian.org/debian-security](http://ftp.de.debian.org/debian-security)  sarge/updates    main contrib non-free
deb      [http://ftp.de.debian.org/debian-non-US](http://ftp.de.debian.org/debian-non-US)    sarge/non-US     main contrib non-free
deb-src  [http://ftp.de.debian.org/debian-non-US](http://ftp.de.debian.org/debian-non-US)    sarge/non-US     main contrib non-free
deb      [http://bdi4emc.ourproject.org/debian](http://bdi4emc.ourproject.org/debian)      sarge            non-free extras
deb      [http://www.backports.org/debian](http://www.backports.org/debian)           sarge-backports  main contrib non-free
deb-src  [http://www.backports.org/debian](http://www.backports.org/debian)           sarge-backports  main contrib non-free
</pre>
</div></td></table></html>


'''/etc/apt/preferences'''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
Package: *
Pin: release a=sarge-backports
Pin-Priority: 200
</pre>
</div></td></table></html>


'''/etc/apt/apt.conf'''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext>
<pre>
APT::Default-Release "stable";
APT::Cache-Limit "134217728";
</pre>
</div></td></table></html>



### # Installing Kernel and RTAI modules
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    su -
    apt-get update
    apt-get -u upgrade
    apt-get install linux-image-2.6.12.6-rtai rtai-modules-2.6.12.6-rtai
    reboot
</pre></div></td></table></html>



### # Installing Other Packages
After booting with the new kernel

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    su -
    apt-get install linux-headers-2.6.12.6-rtai \
                 rtai-dev-2.6.12.6-rtai \
                 python2.4 \
                 python2.4-tk \
                 python2.4-dev \
                 python2.4-numarray \
                 yapps2 \
                 tcl8.4-dev \
                 tk8.4-dev \
                 libgtk2.0-dev \
                 libncurses5-dev \
                 libreadline5-dev \
                 libxmu-dev \
                 libxaw7-dev \
                 xlibmesa-dev \
                 pciutils-dev \
                 bwidget \
                 cvs \
                 sudo 
    apt-get install -t sarge-backports \
                    python2.4-imaging \
                    python2.4-imaging-tk 

    #you will need these to build the documentation
    apt-get install latex2html \
                 preview-latex-style \
                 latex-xft-fonts \
                 libaiksaurus0c102 \
                 libgnomeprintui2.2-dev \
                 imagemagick 
    apt-get install -t sarge-backports \
                    lyx

    exit
</pre></div></td></table></html>

Because of dependencies the following packages will be installed too
    '''rtai-dev-2.6.12.6-rtai'''   -> gcc-2.95 cpp-2.95
    '''yapps2'''                   -> yapps2-runtime
    '''tk8.4-dev'''                -> libice-dev libsm-dev libx11-dev libxext-dev libxt-dev 
                          -> libxv-dev x-dev xlibs-static-dev zlib1g-dev
    '''libgtk2.0-dev'''            -> libatk1.0-dev libexpat1-dev libfontconfig1-dev 
                          -> libfreetype6-dev libglib2.0-dev libpango1.0-dev 
                          -> libxft-dev libxrender-dev render-dev
    '''xlibmesa-dev'''             -> xlibmesa-gl-dev xlibmesa-glu-dev
    '''latex2html'''               -> tetex-base tetex-bin tetex-extra libkpathsea3 libwww0
    '''libaiksaurus0c102'''        -> libaiksaurus-data
    '''imagemagick'''              -> libmagick6
    '''lyx'''                      -> lyx-common lyx-qt
    '''libgnomeprintui2.2-dev'''   -> libart-2.0-dev libgnomecanvas2-dev libgnomeprint2.2-dev



<br><br>
## # Compiling EMC2
### # Getting source
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    export CVS_RSH=ssh
    cvs -z5 -d:ext:anon@cvs.linuxcnc.org:/cvs co -demc2-head emc2
</pre></div></td></table></html>


### # Compiling
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    cd emc2-head/src
    export KDIR=/usr/src/linux-headers-2.6.12.6-rtai
    ./configure --with-python=python2.4 --enable-run-in-place --enable-build-documentation
    make
    su -c "make setuid"
    cd ..
</pre></div></td></table></html>

if you don't want to build documentation, remove ''--enable-build-documentation''



<br><br>
## # Udev Configuration
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    su -
    echo "KERNEL=\"RTAI_SHM\",      SYMLINK=\"rtai_shm\",     MODE=\"0666\"" >/etc/udev/emc2.rules
    cd /etc/udev/rules.d
    ln -s ../emc2.rules 010_emc2.rules
    /etc/init.d/udev restart
    exit
</pre></div></td></table></html>



<br><br>
## # Running EMC2
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    scripts/emc
</pre></div></td></table></html>
