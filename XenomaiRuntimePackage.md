# Building a Xenomai Runtime Package

This howto describes building the <tt>xenomai-runtime</tt> package from git.

The Xenomai runtime package is needed by the Xenomai threads versions of LinuxCNC (<tt>xenomai-kernel</tt> and <tt>xenomai-user</tt>).  See this page for more info:  [XenomaiKernel](XenomaiKernel.html)

This recipe was developed on Ubuntu Precise, amd64 arch, but will probably work for other versions of Debian-like distros and other arches.

This builds either the master branch or a release.  As of this writing, debian package building is broken in v2.6.2, but fixed in master.

## Prerequisites

### Set variables needed for the build

Adjust the following values according to your needs. 

    # Version of xenomai release to use.  Stable versions listed here:
    # [http://download.gna.org/xenomai/stable/](http://download.gna.org/xenomai/stable/)
    #XENO_VERSION=2.6.2  # broken, so...
    # ** Building from master, so bump minor version and add 'pre'
    XENO_VERSION=2.6.3pre

    # If building from master, set these variables:
    MASTER_OPTS="--git-upstream-branch=master --git-upstream-tree=branch"

    # Your name and email for the commit
    FULLNAME="John Doe"
    EMAIL="jdoe@example.com"

### install prerequisite packages

This list may be incomplete; git-buildpackage will print a list if more are needed.

    # package build prereqs
    sudo apt-get install devscripts debhelper dh-kpatches findutils
    # git build prereqs
    sudo apt-get install git-core git-buildpackage

## Build xenomai

    # clone repo
    git clone git://git.xenomai.org/xenomai-2.6.git
    cd xenomai-2.6

    # check out tagged version or master into new branch
    test -z "$MASTER_OPTS" && BRANCH=v$XENO_VERSION || BRANCH=master
    git checkout -b v$XENO_VERSION-deb $BRANCH

    # update changelog
    DEBEMAIL="$EMAIL" DEBFULLNAME="$FULLNAME" <nowiki>\</nowiki>
     debchange -v $XENO_VERSION Build v$XENO_VERSION

    # remove the 'configure' script; this shouldn't be in git,
    # and git-buildpackage chokes when it removes configure and
    # there are resulting uncommitted changes in the repo
    git rm configure

    # commit changes
    git commit -am "Build deb packages for v$XENO_VERSION" --author="$FULLNAME <$EMAIL>"

    # build the package
    git-buildpackage <nowiki>\</nowiki>
     --git-debian-branch=v$XENO_VERSION-deb <nowiki>\</nowiki>
     --git-export-dir=.. <nowiki>\</nowiki>
     --git-ignore-new <nowiki>\</nowiki>
     $MASTER_OPTS <nowiki>\</nowiki>
     -uc -us

    # install resulting packages
    cd ..
    sudo dpkg -i *.deb

## Links

* Xenomai.org instructions for building these packages
* * [http://www.xenomai.org/index.php/Building_Debian_packages](http://www.xenomai.org/index.php/Building_Debian_packages)
