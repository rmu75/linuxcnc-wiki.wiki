## Use Debian Wheezy instead

Unless you have a good reason to choose Ubuntu, consider Debian Wheezy instead.  There is a live+install image customized with RTAI and LinuxCNC 2.6; announcement here:

[http://article.gmane.org/gmane.linux.distributions.emc.user/52401](http://article.gmane.org/gmane.linux.distributions.emc.user/52401)

## To run <nowiki>LinuxCNC</nowiki> on Ubuntu Precise 12.04 with RTAI

# Install Ubuntu Precise 12.04 x86 (32-bit).  Any flavor should work (regular Ubuntu, Xubuntu, Lubuntu, etc).  64-bit (AMD64) is currently <b>not</b> supported.  You can download the installer here: [http://releases.ubuntu.com/precise/](http://releases.ubuntu.com/precise/)
# Run <tt><b>sudo apt-get update</b></tt> followed by <tt><b>sudo apt-get dist-upgrade</b></tt> to bring the machine up to date with the latest packages in Ubuntu Precise.
# Create a file called <tt><i>/etc/apt/sources.list.d/linuxcnc.list</i></tt>, containing the line: <tt><b>deb [http://linuxcnc.org](http://linuxcnc.org) precise base</b></tt>
# Add the <nowiki>LinuxCNC</nowiki> Archive Signing Key to your apt keyring by running <tt><b>sudo apt-key adv --keyserver hkp://keys.gnupg.net --recv-key 8f374fef</b></tt>
# Run <tt><b>sudo apt-get update</b></tt> again to fetch the package list from linuxcnc.org.
# Install the RTAI kernel and modules by running: <tt><b>sudo apt-get install  linux-image-3.4-9-rtai-686-pae rtai-modules-3.4-9-rtai-686-pae</b></tt>
# If you want to be able to build <nowiki>LinuxCNC</nowiki> from source using the git repo, also run <tt><b>sudo apt-get install linux-headers-3.4-9-rtai-686-pae</b></tt>
# Reboot, and make sure you boot into the rtai kernel.  When you log in, verify that <tt><b>uname -r</b></tt> says <tt><i>3.4-9-rtai-686-pae</i></tt>
# Create a file called <tt><i>/etc/apt/sources.list.d/linuxcnc-buildbot.list</i></tt>, containing <b>one</b> of these lines (depending on which version of linuxcnc you want):
##<tt><b>deb [http://buildbot.linuxcnc.org](http://buildbot.linuxcnc.org) precise 2.6-rt</b></tt>
##<tt><b>deb [http://buildbot.linuxcnc.org](http://buildbot.linuxcnc.org) precise master-rt</b></tt>
##<tt><b>deb [http://buildbot.linuxcnc.org](http://buildbot.linuxcnc.org) precise v2.5_branch-rt</b></tt>
# Run <tt><b>sudo apt-get update</b></tt> again to fetch the package list from the buildbot.  This will complain as the buildbot does not sign its package archive.  I know, I know, it's on my todo-list....
# Run <tt><b>sudo apt-get install linuxcnc</b></tt>
# Machine away!


We're interested in feedback on this new, experimental RTAI kernel.  Let us know on the emc-users or emc-developers mailing lists if it works, or if it doesn't.
