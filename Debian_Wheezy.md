## Installing a Serial <nowiki>TouchScreen</nowiki> in Debian Wheezy

### Install the package " inputattach"
    Open a terminal or command line and type -
<pre>sudo apt-get install inputattach</pre>

    You will be prompted for the password and only you know what it is

### Install the Elographics driver package
    From that same command line, type - 
<pre>sudo modprobe elo</pre> 

    It should install and return you right back to the prompt 

### Installing the package " xinput-calibrator "

    Add the " sid " repository to /etc/apt/sources.list so that you can install the " xinput-calibrator " package.
    If you don't do this, it will not find the package and will not be able to install it. 
    I typed these lines exactly as you see here -

<pre>#USE STRICTLY FOR INSTALLING OR UPDATING XINPUT-CALIBRATOR
deb http.debian.net/debian sid main contrib non-free</pre>

    Update apt so that it can "see" the new repository 
    Again, from the command line, type -
<pre>sudo apt-get update</pre>

    Once it has completed, install the package " xinput-calibrator " 
    From the command line, type -
<pre>sudo apt-get install xinput-calibrator</pre>

    Comment the sid repository back out and leave it commented out so that it does not get used in the future!
    If you do not, you run the risk of causing yourself many problems in the future! 
<pre>#deb http.debian.net/debian sid main contrib non-free</pre>

    Now update apt again, so that it removes that repository from normal use
    From the command line, type - 
<pre>sudo apt-get update</pre>


### Determining what port your touchscreen is connected to

    Now, you want to get some information about your touchscreen 
    From the command line, type - 
<pre>cat /proc/bus/input/devices</pre>

    The result of this is that some information will be returned to the screen. 

    Look for your touchscreen's section and make note of the serial port being used.

Example output -
<pre>
I: Bus=0013 Vendor=0029 Product=0000 Version=0107
N: Name="Elo Serial [TouchScreen"](TouchScreen".html)
P: Phys=ttyS0/serio0/input0
S: Sysfs=/devices/pnp0/00:07/tty/ttyS0/serio2/input/input4
U: Uniq=
H: Handlers=mouse1 event4
B: PROP=0
B: EV=b
B: KEY=400 0 0 0 0 0 0 0 0 0 0
B: ABS=1000003
</pre>

    In my case, you can see on the "P" line that it is using ttyS0. ( /dev/ttyS0 )

### Edit /lib/udev/60-inputattach.rules to add

<pre>
# Attach Elo Serial [TouchScreen](TouchScreen.html)
ACTION=="add|change", SUBSYSTEM=="tty", KERNEL=="ttyS0", <nowiki>\</nowiki>
RUN+="/sbin/modprobe elo", <nowiki>\</nowiki>
RUN+="/lib/udev/inputattach --daemon -elo /dev/%k "
ENV{ID_INPUT}="1", ENV{ID_INPUT_TOUCHSCREEN}="1"
Section "InputClass"
Identifier "elographics config"
[MatchProduct](MatchProduct.html) "Elo Serial [TouchScreen"](TouchScreen".html)
Option "EmulateThirdButton" "on"
[EndSection](EndSection.html)
</pre>

    Replace "ttyS0" with your own appropriate value.

### Create and then edit the file /usr/share/X11/Xorg.conf.d/99-elographics.conf

<pre>
# Elo Serial [TouchScreen](TouchScreen.html) calibration values from xinput-calibrator
# Note - these are my values. You can place them in here, but they will get changed when you run xinput-calibrator

Section "InputClass"
Identifier "calibration"
[MatchProduct](MatchProduct.html) "Elo Serial [TouchScreen"](TouchScreen".html)
Option "Calibration" "4074 5 4032 44"
Option "SwapAxes" "0"
Option "EmulateThirdButton" "on"
[EndSection](EndSection.html)
</pre>

### Run xinput-calibrator & follow the prompts.

<pre>When it is done, it _should_ update the 99-elographics.conf file. 
However, due to variances in some distributions, it may not work as intended and you may have to edit the values foryourself. 
When it has completed running, it will pop up a window with your resultant calibration values. 
Write these down and then edit the 99-elographics.conf file to reflect them in the " Option"Calibration" " field.</pre>

### Restart X or reboot and the touchscreen should work.

<pre>I want to thank everyone that help me get through this on the Linuxcnc discussion forum. In no particular order - [ArcEye,](ArcEye,.html) cncbasher, [BigJohnT,](BigJohnT,.html) DaBit, EW57. 
If I've forgotten someone, I apologize.

There you have it. I hope this helps someone retain the amount of hair I myself lost and avoid 
the long term effects of the conclusions by avoiding slamming one's head into the wall repeatedly.</pre>


### Thank you very much Gentlemen!


## Installing other <nowiki>TouchScreens</nowiki> in Debian Wheezy

### Acer FT200FQL.  USB vendor:model id 222a:0037

This screen appears to work (partially, right button context unresolved as yet) with the generic hid_multitouch driver

Increasingly in later kernels the vendor / model specific drivers seem to be being dropped, so the first port of call for a usb touchscreen is probably
to try this driver

Run <pre>sudo modprobe hid_multitouch</pre> in a terminal, then see what appears in the kernel messages having loaded it  <pre>tail -f /var/log/messages</pre>
and see if you can get response from it.


There is also a Ubuntu wiki page found by @dracozny which offers some strategies for various popular touchscreens.
[https://wiki.ubuntu.com/Touchscreen](https://wiki.ubuntu.com/Touchscreen)


Not all the advice will be relevant, but the solutions for 12.04 should not be too far from those required for Wheezy.


If you find a solution for a particular touchscreen under Wheezy, please don't keep it to yourself, advise the larger community.


