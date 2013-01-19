# Building a Xenomai Runtime Package From Tarball

The Xenomai runtime package is needed to build and run the Xenomai kernel, in turn needed by the Xenoma threads versions of LinuxCNC (<tt>xenomai-kernel</tt> and <tt>xenomai-user</tt>).  See this page for more info:  [XenomaiKernel](XenomaiKernel.html)

This recipe was developed on Ubuntu Precise, amd64 arch, but will probably work for other versions of Debian-like distros and other arches.

## Prerequisites

### Set variables needed for the build

Adjust the following values according to your needs. 

    # Version of xenomai release to use.  Stable versions listed here:
    # [http://download.gna.org/xenomai/stable/](http://download.gna.org/xenomai/stable/)
    XENO_VERSION=2.6.2.1

    # Xenomai package release; this should be bumped with each new package release,
    # and reset with each new upstream Xenomai version
    PKG_RELEASE=1.0

    # Your name and email for the changelog
    FULLNAME="John Doe"
    EMAIL="jdoe@example.com"

### Xenomai 2.6.2 is currently broken

There are fixes in the master branch.  To build a tarball:

    git clone git://git.xenomai.org/xenomai-2.6.git && cd xenomai-2.6.git
    git archive --prefix=xenomai-$XENO_VERSION/ master | bzip2 >  ../xenomai-$XENO_VERSION.tar.bz2

### install prerequisite packages

This list may be incomplete; git-buildpackage will print a list if more are needed.

    # package build prereqs
    sudo apt-get install devscripts debhelper dh-kpatches findutils
    # git build prereqs
    sudo apt-get install git-core git-buildpackage

## Build xenomai

    # unpack the archive
    tar xjf xenomai-$XENO_VERSION.tar.bz2 && cd xenomai-$XENO_VERSION

    # update changelog
    DEBEMAIL="$EMAIL" DEBFULLNAME="$FULLNAME" <nowiki>\</nowiki>
    debchange -v $XENO_VERSION-$PKG_RELEASE Build v$XENO_VERSION

    # build the package
    dpkg-buildpackage -uc -us

    # install resulting packages
    cd ..
    sudo dpkg -i *.deb

## Links

* Xenomai.org instructions for building these packages
* * [http://www.xenomai.org/index.php/Building_Debian_packages](http://www.xenomai.org/index.php/Building_Debian_packages)
