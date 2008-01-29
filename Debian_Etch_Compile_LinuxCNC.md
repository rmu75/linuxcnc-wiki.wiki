## ''Contents''
<toc>
----

This page describes how to prepare Debian Etch to compile EMC2 and AXIS.<br>
<br>
To compile EMC2, you need a RTAI patched kernel and RTAI modules. Install them and boot with RTAI kernel.<br>
See [Debian_Etch_Compile_RTAI](Debian_Etch_Compile_RTAI.html) for more information.

## # Disabling parallel port module
Disable the kernel parallel port module, if you want to use the parallel port through EMC2.

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    su -
    echo install parport_pc /bin/true >/etc/modprobe.d/emc2
    rmmod parport_pc
</pre></div></td></table></html>

## # Installing Deb Packages
Install the packages as root

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get update
apt-get -u upgrade
apt-get install python \
                python-imaging \
                python-imaging-tk \
                python-numarray \
                python-dev \
                python-glade2 \
                tcl8.4-dev \
                tk8.4-dev \
                yapps2 \
                libgtk2.0-dev \
                libpth-dev \
                libreadline5-dev \
                libxmu-dev \
                libxaw7-dev \
                libglu1-mesa \
                libglu1-mesa-dev \
                libgl1-mesa-dev \
                pciutils-dev \
                bwidget \
                cvs \
                latex2html \
                preview-latex-style \
                libaiksaurus-1.2-0c2a \
                libgnomeprintui2.2-dev \
                imagemagick \
                lyx \
                dvipng
exit
</pre></div></td></table></html>

'''latex-xft-fonts''' package is removed from Debian Etch repository because of the license violation. Therefore, this package name is not in the list.

Because of dependencies the following packages will be installed too
    '''python'''			-> blt tk8.4
    '''python-dev'''		-> python2.4-dev
    '''tk8.4-dev'''		-> libice-dev libsm-dev libx11-dev libxau-dev libxdmcp-dev
			-> libxext-dev libxt-dev x-dev x11proto-core-dev x11proto-input-dev
			-> x11proto-kb-dev x11proto-xext-dev xtrans-dev
    '''yapps2'''			-> yapps2-runtime
    '''libgtk2.0-dev'''		-> libatk1.0-dev libcairo2-dev libexpat1-dev libfontconfig1-dev
			-> libfreetype6-dev libglib2.0-dev libpango1.0-dev libpng12-dev
			-> libxcursor-dev libxfixes-dev libxft-dev libxi-dev libxinerama-dev
			-> libxrandr-dev libxrender-dev pkg-config x11proto-fixes-dev
			-> x11proto-randr-dev x11proto-render-dev x11proto-xinerama-dev zliblg-dev
    '''libpth-dev'''		-> libpth20
    '''libxmu-dev'''		-> libxmu-headers
    '''libxaw7-dev'''		-> libxaw-headers libxpm-dev
    '''libgl1-mesa-dev'''	-> libgl1-mesa-dri mesa-common-dev
    '''latex2html'''		-> libnetpbm10 libt1-5 netpbm perl-doc tetex-base tetex-bin tetex-extra tex-common
    '''libaiksaurus-1.2-0c2a'''	-> libaiksaurus-1.2-data
    '''libgnomeprintui2.2-dev'''	-> libxml2-dev libart-2.0-dev libgnomecanvas2-dev libgnomeprint2.2-dev
    '''imagemagick'''		-> libmagick9 libjasper-1.701-1
    '''lyx'''			-> groff libqt3-mt libtiff-tools lyx-common lyx-qt xdg-utils


## # Compiling EMC2
You don't need to use root account to do the followings.
### # Getting source
## # Creating CVS directory
Create CVS directory only once. Don't repeat this step everytime you compile EMC2.

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    cd
    mkdir emc2
    cd emc2
    cvs -z5 -d:ext:anon@cvs.linuxcnc.org:/cvs co -dtrunk emc2
</pre></div></td></table></html>
<br>

<html><table border="0" bgcolor="#e3c3c3"><td align="left"><div class=wikitext>
<b>NOTE:</b> To get a particular version of EMC2, use <b>-rRELEASE_X_Y_Z  -drelease_X_Y_Z</b> instead of <b>-dtrunk</b><br>
For instance, to get released version 2.1.7, use:
<pre>cvs -z5 -d:ext:anon@cvs.linuxcnc.org:/cvs co -rRELEASE_2_1_7 -drelease_2_1_7 emc2</pre>
</div></td></table></html>

## # Updating CVS directory
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    cd ~/emc2/trunk
    cvs -z5 update -dP
</pre></div></td></table></html>

### # Compiling
Don't use CVS directory to compile EMC2 if you want to keep this directory clean. Use its copy.

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    export KDIR=/usr/src/linux-headers-`uname -r`
    cd ~/emc2
    cp trunk myplace -R
    cd myplace/src 
    ./configure --enable-run-in-place --enable-build-documentation
    make
    su -c "make setuid" 
</pre></div></td></table></html>

if you don't want to build documentation, remove ''--enable-build-documentation''

## # Running EMC2
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
    source ~/emc2/myplace/scripts/emc-environment
    emc
</pre></div></td></table></html>
