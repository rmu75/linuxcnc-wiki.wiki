## Overview
This page describes how to upgrade from <nowiki>LinuxCNC</nowiki> 2.5.x to <nowiki>LinuxCNC</nowiki> 2.6.x.  There is no one-step upgrade from EMC 2.4 or earlier to <nowiki>LinuxCNC</nowiki> 2.6.  To perform such an upgrade,  follow the instructions to upgrade to 2.5 first. (http://wiki.linuxcnc.org/cgi-bin/wiki.pl?UpdatingTo2.5) and then follow the steps on this page.

## Getting <nowiki>LinuxCNC</nowiki> 2.6

### Upgrading Ubuntu 10.04 (Lucid) from <nowiki>LinuxCNC</nowiki> 2.5 to 2.6

Do this if you have a running install of LinuxCNC on Ubuntu 10.04 Lucid, for example from one of the LinuxCNC Live CDs.
 
First you need to tell your computer where to find the new <nowiki>LinuxCNC</nowiki> software:

* Click on the <b>System</b> menu in the top panel and select <b>Administration</b>-><b>Software Sources</b>.
* Select the <b>Other Software</b> tab.
* Disable or delete all the old linuxcnc.org entries.
* Add a new Apt line that looks like this:
  <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) lucid base 2.6</tt>

![updating-lucid-to-2.6.png]({{ site.baseurl }}/images/updating-lucid-to-2.6.png)

When you add that line, <b>Software Sources</b> will pop up a window informing you that the information about available software is out-of-date.  Click the <b>Reload</b> button.

Now your computer knows about the new software, next we need to tell it to install it:

* Click on the <b>System</b> menu in the top panel and select <b>Administration</b>-><b>Synaptic Package Manager</b>
* In the Quick Search bar at the top, type <tt>linuxcnc</tt>.
* Click the check box to mark the new linuxcnc package for installation.
* Click the <b>Apply</b> button, and let your computer install the new package.  The old linuxcnc 2.5 package will be automatically upgraded to the new linuxcnc 2.6 package.

### Fresh install on Debian 7 (Wheezy)

The <nowiki>LinuxCNC</nowiki> Live+Install Debian Wheezy image is the preferred way to make fresh installs of <nowiki>LinuxCNC</nowiki> 2.6.  Full instructions and details here:

[http://article.gmane.org/gmane.linux.distributions.emc.user/52401](http://article.gmane.org/gmane.linux.distributions.emc.user/52401)

A couple of notes:

* Download the iso file and burn it to a DVD.
* To install pick graphical install at the first prompt.
* To enable auto login edit etc/lightdm/lightdm.conf and look for the <nowiki>[SeatDefaults]</nowiki> section snd uncomment autologin name and add your user name and autologin timeout.
* * mousepad is similar to gedit so open a terminal and:
* * sudo mousepad etc/lightdm/lightdm.conf

If you prefer gedit then you need to update apt-get

* sudo apt-get update
* sudo apt-get install gedit 

### Fresh install on Ubuntu 12.04 (Precise)

* Install Ubuntu Precise 12.04 x86 (32-bit).  Any flavor should work (regular Ubuntu, Xubuntu, Lubuntu, etc).  64-bit (AMD64) is currently <b>not</b> supported.  You can download the installer here: [http://releases.ubuntu.com/precise/](http://releases.ubuntu.com/precise/)
* Run <tt><b>sudo apt-get update</b></tt> followed by <tt><b>sudo apt-get dist-upgrade</b></tt> to bring the machine up to date with the latest packages in Ubuntu Precise.
* Add the <nowiki>LinuxCNC</nowiki> Archive Signing Key to your apt keyring by running <tt><b>sudo apt-key adv --keyserver hkp://keys.gnupg.net --recv-key 8f374fef</b></tt>
* Hit the "Windows" key on your keyboard to bring up the system search bar.  Search for "Software Center" and launch it.  Open the <b>Edit</b> menu and launch <b>Software Sources</b>.  Add a new Apt line that looks like this:
  <tt>deb [http://linuxcnc.org/](http://linuxcnc.org/) precise base 2.6</tt>

![linuxcnc-2.6-on-precise.png]({{ site.baseurl }}/images/linuxcnc-2.6-on-precise.png)

* Run <tt><b>sudo apt-get update</b></tt> again to fetch the package list from linuxcnc.org.
* Install the RTAI kernel and modules by running: <tt><b>sudo apt-get install  linux-image-3.4-9-rtai-686-pae rtai-modules-3.4-9-rtai-686-pae</b></tt>
* If you want to be able to build <nowiki>LinuxCNC</nowiki> from source using the git repo, also run <tt><b>sudo apt-get install linux-headers-3.4-9-rtai-686-pae</b></tt>
* Reboot, and make sure you boot into the rtai kernel.  When you log in, verify that <tt><b>uname -r</b></tt> says <tt><i>3.4-9-rtai-686-pae</i></tt>
* Run <tt><b>sudo apt-get install linuxcnc</b></tt>
* Machine away!

## Changes to your configuration

## Smart-serial MPG encoder changes
In 2.5 the MPG encoders on the 7i73 and 7i84, and also the simple encoders on 7i77 GPIO export a single integer counts pin. 
In 2.6 this channel becomes more like a full encoder, with scaling, reset, etc. 
so, for example, hm2_5i23.0.7i73.0.0.enc0 is replaced by 
hm2_5i23.0.7i73.0.0.enc0.count
hm2_5i23.0.7i73.0.0.enc0.rawcounts
hm2_5i23.0.7i73.0.0.enc0.position
hm2_5i23.0.7i73.0.0.enc0.index-enable
hm2_5i23.0.7i73.0.0.enc0.scale
hm2_5i23.0.7i73.0.0.enc0.reset
hm2_5i23.0.7i73.0.0.enc0.counts-per-rev

### Hostmot2 7i64 HAL pin changes

Hostmot2 7i64 digital input HAL pins changed names from <b><tt>hm2_5i23.0.7i64.0.0.digin.00.in</tt></b> and <b><tt>hm2_5i23.0.7i64.0.0.digin.00.in-not</tt></b> to <b><tt>hm2_5i23.0.7i64.0.0.input-00</tt></b> and <b><tt>hm2_5i23.0.7i64.0.0.input-00-not</tt></b>.

Hostmot2 7i64 digital output HAL pins changed names from <b><tt>hm2_5i23.0.7i64.0.0.digout.00.out</tt></b> and <b><tt>hm2_5i23.0.7i64.0.0.digout.00.invert</tt></b> to <b><tt>hm2_5i23.0.7i64.0.0.output-00</tt></b> and <b><tt>hm2_5i23.0.7i64.0.0.output-00-invert</tt></b>.


### Hostmot2 8i20 HAL pin changes

HAL pin <b><tt>hm2_5i23.0.8i20.0.0.amp-enable</tt></b> was removed.

HAL pin <b><tt>hm2_5i23.0.8i20.0.0.max_current</tt></b> was replaced by <b><tt>hm2_5i23.0.8i20.0.0.current.maxlim</tt></b> and <b><tt>hm2_5i23.0.8i20.0.0.current.minlim</tt></b>.
A very significant further change is that the current is now a value in amps, not the previous 0 - 1 scaling. 

Fault/Status registers are now individual pins:

* <b><tt>hm2_5i25.0.8i20.0.1.fault.U-current</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.U-current-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.V-current</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.V-current-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.W-current</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.W-current-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.bus-high</tt></b> and  <b><tt>hm2_5i25.0.8i20.0.1.fault.bus-high-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.bus-overv</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.bus-overv-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.bus-underv</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.bus-underv-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.framingr</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.framingr-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.module</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.module-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.no-enable</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.no-enable-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.overcurrent</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.overcurrent-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.overrun</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.overrun-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.overtemp</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.overtemp-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.fault.watchdog</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.fault.watchdog-not</tt></b>

* <b><tt>hm2_5i25.0.8i20.0.1.status.brake-old</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.brake-old-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.brake-on</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.brake-on-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.bus-underv</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.bus-underv-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.current-lim</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.current-lim-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.ext-reset</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.ext-reset-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.no-enable</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.no-enable-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.pid-on</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.pid-on-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.sw-reset</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.sw-reset-not</tt></b>
* <b><tt>hm2_5i25.0.8i20.0.1.status.wd-reset</tt></b> and <b><tt>hm2_5i25.0.8i20.0.1.status.wd-reset-not</tt></b>

The under volt and no-enable pins appear as both status and fault, this is because different firmware versions treat the situations differently. 
Typically in <nowiki>RevB</nowiki> boards both lack of enable and low bus voltage stop the card, whereas in the <nowiki>RevD</nowiki> boards the only stop the output and the board recovers when the condition is removed. 
Either board version may run either firmware version, however. 

## PID tuning change

The pid option <tt>error-previous-target</tt> now defaults to <tt>TRUE</tt>.  This makes PID work better when there is <tt>I</tt> gain, or in torque-mode loops.  You may need to retune.  If you want to keep your old tuning, just set all your <tt>pid.N.error-previous-target</tt> pins to <tt>FALSE</tt>.  If you want to use the new default, you probably only need to adjust your <tt>FF1</tt> setting.  In testing on a real machine, it was possible to get much better tuning with the new default of <tt>error-previous-target = TRUE</tt>.

## HAL syntax for connecting pins & signals is more strict

The halcmd manpage has always shown "<=", "=>", and "<=>", preceeded and followed by a space character, as the accepted arrows for connecting pins and signals.  However, before 2.6 halcmd would accept any number of "=" characters in the arrows.  As of 2.6, only the documented arrows are accepted.  If you have a "net" command in a .hal file that uses multiple "=" signs, you'll get a load-time error.  Simply change it to use the documented arrow styles to fix it.  
  
## Important Behaviour Changes
Feed override doesn't affect rapid moves anymore - use max-velocity override.
