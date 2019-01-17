17jan2019 got all 3 axis running at 1200mm/min no errors for 4 reps of 3Dchips so far <br>
I saw the on board DRV8825 pololu drivers getting very hot ( losened the glue on heat sinks!) <br>
So i have a fan on them now.<br>
I also saw that X was cooler than Y&Z by a lot.<br>
But thats due to X being used very little in 3Dchips <br>
So I added G10 L2 P0 X0 Y0 Z10 R45 to the program to load X more<br>
Now with fan all drives run cool to touch<br>
I continue repeats of 3Dchips45deg looking for longevity<br>
NB: the DRV8825 has a current limiting pot that needs setting BEFORE hooking up motors for first time<br>
Hahaha the typical very important thing found too late<br>
This current adjustment makes a BIG difference in running<br>
I may have lost a few lives on these cats by not knowing that earlier<br>
14jan2019<br>
got 3 axis cfg running at 5meters per minute :-) 80mm/sec <br>
dunno how fast my drives and machine can handle but this hdwr stepgen works!<br>
got scope shots at 4800mm/min, 12uS pulses at 10Khz (0.0075mm stepsize) CLEAN! <br>
see gallery at bottom pf page<br>
12jan2019<br>
Milestone! I got the picnc board running with SPI comms!<br>
only a simple test so far<br>
but I was able to command 1000 mm move on X axis at 100 scale<br>
I only got the picnc.axis.0.position-fb to respond ( no real hardware yet)<br>
It was hell getting this far but looks like I can get real motion now<br>
A lot of wiring and programming errors were fixed, <br>
mostly due to 'toodamnsmall-and-imgoingblind-itis'<br>
Next, cleanup code and wiring <br>
Dang these SCLK pulses are in the nanoseconds<br>
no wonder the cables have to be as short as possible )<br>
Afterwards, hookup real motors to see if I get faster speeds and higher resolution<br>
( I can get > 2meters/min at full step (.0075mm each) already just bitbanging gpio pins<br>
but I hope for smaller, smoother stepping )<br><br>
07dec2018<br>
pcbs for PICnc stepgen all built,<br>
but fear set in and i decided to try out some cheap SPI hdwr before using them.<br>
I built dual MCP23S17 boards on ETT protoboards<br>
and they work sweet using a python lib for SPI comms<br>
now i need to write a C driver for them, <br>
then learn about SPI with Linuxcnc, thats all :-)<br>
<br>
27 nov 2018 got pcbs from OSHpark and parts from Singapore<br>
couldnt wait for new soldering station so used tiny cheapo gun<br>
its Hakko but still cheapo<br>
update got new Hakko clone, nice to have temp regulation.<br>
pcb looks ok, ohms out ok so far with all SMT on it<br>
see pix at bottom of page<br>
TODONEXT more sockets then testing of SPI link<br>
<br>
12 nov 2018 tjtr33<br>
sorry,  putting out fires and travelling<br>
repaired tek scope delaminated polarizing filters, and 3ph bridge on ebike bldc controller<br>
but, got in pcbs for PICnc stepgen v3.1 from OSHPark(nice boards) <br>
waiting parts order from rsonline, es.co.th, and thaieasyelec<br>
added complication of mcp23s17(s) to study simple(?) SPI communication<br>
it seems to me that the rpi3b has 2 SPI channels and lots of cheap i/o if a suitable driver existed<br>
also need to solder smt devices to pcbs ( dan small stuff!)<br>
<br>
07 oct sep 2018 tjtr33 <br>
( '' programmed pic32mx150f128 tonight using openocd on rpi3B '' )<br>
( '' image was picnc.hex for spi controlled hardware stepgen '')<br>
( '' programming reported success but no test till OSHpark pcbs arrive '' )<br>
<br>
( '' add 84uS latency record, I think its _mostly harmless_ as i've not gotten lcnc rt errs '' )<br>
( '' ..... tried different drives to increase velocity ..... '' )<br>
( '' ..... G540's 10x microstepping is 10x slower than cheap TB6560 Fullstep mode given same step rate ..... '' )<br>
( '' Gecko 540 works well but 10x microstepping severly reduces top velocity '' )<br>
( '' TB6560 drives were terrible at velocity > 750mm/min, lost steps even with suggested mods '' ) <br>
( '' Now, waiting DRV8825 step[sticks in effort to use 1x microstepping to keep velocity high as possible '' ) <br>
( '' Better, more commercial style drives will be used afterwards with some hardware step generator. '' )<br>
<br>
( '' Later, a final rerun of all on a new card before marking these notes final '' ) <br>
( '' Use at your own risk, "be careful out there" '') <br>
[#top]
----
# '''How to build a Raspberry Pi CNC control'''
# '''with Raspbian Debian Jessie RP3B RT Preempt LinuxCNC hal_gpio<br>'''
----
<br>
|| running on workbench || [http://wiki.linuxcnc.org/uploads/RPi3B-forLCNC-overall.png](http://wiki.linuxcnc.org/uploads/RPi3B-forLCNC-overall.png) || 16 September 2018 ||
|| || [https://youtu.be/rR3eeQyH5zY](https://youtu.be/rR3eeQyH5zY) || ||
<br>
jump to   Outline of Steps [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]
<br>

'''The result of these instructions:'''

*  a very small , cheap cnc controller.
*  featuring stability, free from Realtime errors, low f-error, high uptime
*  but, having a maximum 5000 steps / Second
* * I hope to get more with future changes

'''The result will have:'''

*  Raspbian Debian Jessie OS
* *     you can use debian repositories
*  RT-Preempt kernel
* *     it's deterministic, you get responses on time
*  LinuxcCNC
* *     you get a world of control system and a community of users and most importantly, developers
*  hal_gpio module to control hardware using Raspberry Pi gpio lines
* *     you get lots of i/o, individually programmable direction, with very low cost interfacing
   
'''The hardware used:'''

* Raspberry PI 3B with official power supply
* SD card ( 10x rated )
* Host computer capable of 'ssh -x' into the RPi3B ( I run 'headless')
* Ethernet cable connection to LAN.
* external 5V power Supply for I/O
* 3.3V to 5V bidirectional modules
* breakout cable and breadboard ( beware of bad connections ! )

* for initial bootups only:
* *   HDMI monitor and cable
* *   usb keyboard and mouse ( I used logitech wireless dongle in single usb port )

    [http://wiki.linuxcnc.org/uploads/RPi3B-forLCNC.png](http://wiki.linuxcnc.org/uploads/RPi3B-forLCNC.png)

* My own system added these components:
* * Gecko G540 4 axis stepper driver
* * Sable 2015 minI mill
* * Palm router for spindle
* * hockey puck SSR for Spindle power
possible sources [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#bom]<br>
<br>
'''The good:'''

* It's cheap ( in context of cnc controls )
* It's realtime
* It's extensible
* It's tiny

'''The bad:'''

* It has a low step rate, 
* *   My particular system has a teeny stepsize of 0.00075mm due to several contstraints.
* **   ( a 1/5mm pitch screw and a 10x microstepping Gecko G540 )
* *   The PI, as configured here, has a maximum 10000 _changes_ per second
* *   One _change _ is used to turn a 'step command on, and another _change_ to turn it off
* *     since a step needs one on and one off, I got a step rate of 5000 steps per second
     
* *   5000 stepspersecond * 0.00075mm / Step = 3.75mm per second 
* *   3.75 * 60seconds = 225mm/minute
* *   SLOW!  but this effort is a practice run before trying speedups ( dbl step and PICnc )
* *   BUT
* *   If I remove the G540 from the equation, and use my old TB6560 drivers with Full Step,
* *   Then I can get 37.5 mm / sec   or   2250 mm / min , not too bad .

* ** one more bad thing:
* **   I run headless, and if the 'main' computer turns off, I dont know how to reconnect to the still running RPi
* **   (that happened twice in 3 weeks, the Pi kept running though! maybe it has a big cap? )
   
'''Implementation notes:'''
    All software compilation done on the Pi
   
'''CAVEAT:'''<br>
This is a long boring recipe,<br>
with LOTS of time to get distracted and you may go watching videos or surfing the net<br>
'''beware''' , and pay attention.<br>
one missed step will yield a wasted day!
<br>
<br>
[#outline]
---- 
# '''                        Outline of steps:'''
----
# '''Get Base Linux operating system''' [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#getbaseimage]
## I used a pre-built desktop image of Raspbian 
# '''Build Realtime kernel''' [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#buildrealtimekernel]
## I built RT-Preempt on top of the Raspbian 
# '''Build LinuxCNC''' [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#beginbuildlcnc]
## I built a Run In Place installation on top of the above 
# '''Build hal_gpio software module''' [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#buildhalgpio]
## I built the module with a revised Makefile, 2 header files , and one C source file 
# '''Create .ini and .hal files ''' [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#iniandhal]
## Get to know your hardware and tell LinuxCNC about using it 
back to top [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#top]


[#getbaseimage]

----
# ''' 1) Get Base Linux operating system: '''
----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]

I used a Raspbian Debian Jessie Full Desktop image, 
:This avoids building Xwindows et al.
:some web rumors say stretch has mem leaks.
    
:I did not try stretch or 'pure' debian for arm.
:This is a "maze of twisty little passages" 
:I do not know all the routes to success.
:I offer you this one route :-)


create a directory for this project. <br>
cd into it
    
Issue this command on the HOST system ( you dont have a useable RPI yet )<br>
<tt> ''' wget [https://downloads.raspberrypi.org/raspbian/images/raspbian-2017-07-05/2017-07-05-raspbian-jessie.zip](https://downloads.raspberrypi.org/raspbian/images/raspbian-2017-07-05/2017-07-05-raspbian-jessie.zip) ''' </tt><br>
<br>
check the downloaded file<br>
<tt> ''' sha256sum 2017-07-05-raspbian-jessie.zip ''' </tt><br>
<br>
you should see<br>
'''455cb85fb54c73bad07bd3a44db67755912579cd84ecbd42e2ab49565206b65e  2017-07-05-raspbian-jessie.zip'''<br>
<br>
:::     it _has_ to match, else repeat download and checking until you succeed 
<br>
decompress the file<br>
<tt> ''' 7z e 2017-07-05-raspbian-jessie.zip ''' </tt>
   you want to see  <br>
<pre>
	 Everything is Ok

	 Size:       4661483821
	 Compressed: 1656816607
</pre>
<br>
now use dd to copy the extracted .img file to an sd card
    
----
'''The command used next is very powerful and can wipe your main drive if miss-used'''
'''it WILL wipe everything off the SD card as it writes the new information'''
----

    the _exact_ command I use is _NOT_ the command you need to use.
    
    you need to know how to use dd or you can wipe your main harddrive.
----
''' If you do not understand, then DO NOT PROCEED '''
----
     
    my command was
    
  <tt> ''' dd if=2017-07-05-raspbian-jessie.img of=/dev/sdc bs=1M ''' </tt>

    This command takes a _long_ time and has _NO_ visual feedback
    It wil be nerve racking for the newbies, it will be coffee time for the wizards.


----
# ''' milestone NOW YOU HAVE A BOOTABLE SD CARD '''
----
    
Next, do a initial booting of the SD card and do some minor configurations.

* Unplug everything connected to the Pi.
* Plug in the usb keyboard and mouse.
* Plug in both HDMI cable ends.
* Plug in ETH cable to local Lan.
* Plug the SD card into the Pi

Boot the Pi by turning on the power, <br>
Turn on the monitor likewise.<br>
Log in _on_ the PI.<br>
( using  the connected keyboard (usb) mouse (usb)  and monitor (hdmi) )<br>
It takes almost a full minute ( seems very long )

I do the initial bootup right on the Pi,<br>
    I think it is simple and it works.<br>

You will be automatically logged in as user 'pi' 

    you will be able to use sudo if neccesary
    your password ( unneeded ) is 'raspberry'

---- ''' CONFIGURE SOME BASIC SETTINGS ''' ----

Run the raspi-config program. <br>
<tt> ''' raspi-config''' </tt>

This program is an easy way to configure your Pi.<br>
Please use your own informations and preferences<br>

Using raspi-config, I change these informations<br>
<tt> ''' user password ''' </tt>
      use whatever you like, but remember it, you wont get back in without it
      the username will remain 'pi'
      
<tt> '''  boot options  | desktop/clI | text console require login ''' </tt>
      this removes the automatic entry to the desktop guI , I wont be using it later
      
<tt> ''' boot options | splash screen | NO 					 ''' </tt>
      else messy screen from graphic getting text written over it
      
<tt> ''' localisation | locale | remove mark on en_GB add en_US UTF-8 UTF-8 ''' </tt>
      I chose en_US.UTF-8, you choose what you need

<tt> '''  localisation | time zone | asia bangkok ''' </tt>
     I doubt this is your choice
     
<tt> '''  localisation | keyboard layout | generic 105key intl ''' </tt>
     other
     English (US)
     Englishv(US)	yes twice
     No ALtGR key
     No compose key
     use ^AltBS to kill X?  No

<tt> '''  interface options | SSH enable ''' </tt>
     YES

<tt> '''  Advanced options | Expand filesystem ''' </tt>
     YES 
     you get a message "Root partition has been resized, will be enlarged on next reboot'

<tt> '''  <FINISH> ''' </tt><br>

you get one more message "reboot now?"<br>
<tt> '''  <yes> ''' </tt>

  The system will reboot,
  The screen will be all text
  The change for 'no splash' seems to fail for me, 
    so I just repeat that step and it works

<tt> ''' login: pi ''' </tt><br>
<tt> ''' Password: whatyousaid ''' </tt><br>
<tt> ''' pi@raspberrypi: $  ''' </tt><br>


---- ''' Get used to doing clean shutdowns to protect the Pi and SD card ''' ----

  OK, that was just a test boot, now get a clean shutdown before try using ssh

<tt> ''' sudo halt -n ''' </tt>

  NB: __ALWAYS__ shutdown clean, dont pull the power cord or kill the outlet

now '''wait''', this is practice on how to shutdown the PI and not harm it or the SD card.   
  the screen will blank.
  '''wait''' longer for no green led flashes.
  '''wait''' for another green led hiccup
  then '''wait some more''', at least 30 seconds after last green led flash.
  the red led will stay on, that just means the power supply is on and plugged in.
  '''NOW turn off the power supply''' and wait another 30 seconds after the red led is off.

----
''' First remote login after clean shutdown, '''
''' Pi is powered off and is already prepared for remote use ''' 
----

Plug in an ethernet cable from your router to the pi

Power the PI back on ( it still has monitor keyboard and mouse )
and wait  
When you get login on the terminal screen, just let it sit there

SSH into the Pi from another computer (the HOST) connected to your lan.

Find the IP address of the HOST (not Pi) computer ( I use 'sudo ifconfig')<br>
Find the IP addess of the PI ( I use 'ping' )

Now SSH into the Pi from the HOST.<br>

example <tt> ''' sudo ssh pi@192.168.1.2''' </tt>

if you get<br>
<br>
''' @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ ''' <br> 
''' @    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @ ''' <br>
''' @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ ''' <br>
''' IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY! ''' <br>
<br>
    this means that the pi is at an address that _was_ known to belong to a different computer
    and we need to tell the system that its ok.
    (these are not the droids you seek)
    so, just delete the file   /root/.ssh/known_hosts

    then you should get the following message
OR 
    you had no problem and already got the following message.<br>

    (a sort of 'virgin found' message)<br>

'''  The authenticity of host '192.168.1.2 (192.168.1.2)' can't be established. '''
'''  ... '''
'''  Are you sure you want to continue connecting (yes/no)? '''<br>

say <tt> ''' yes''' </tt>

the the system will add the new address to its allowed list after challenging you for the password of user 'pi'<br>

'''  ... '''
'''  Warning: Permanently added '192.168.1.2' (ECDSA) to the list of known hosts. '''
'''  pi@192.168.1.2's password: '''

enter PI's password here

'''  pi@raspberrypi:~ $ <pi's_password> '''

----'''ok you're now ssh'd into the pi''' ----

  lets check what the PI is running,
<tt> ''' uname -a''' </tt><br>
'''<nowiki>Linux raspberrypI 4.9.35-v7+ #1014 SMP FrI Jun 30 14:47:43 BST 2017 armv7l GNU/Linux</nowiki>'''
  later, after we add the RT PREEMPT kernel, you'll see it change  
  so its good to see a before & after report
  later, you'll also see these words 'PREEMPT RT'

                
---- 
# ''' milestone   YOU NOW HAVE A HEADLESS PI AND CAN WORK FROM YOUR BIG COMFY COMPUTER AND SCREEN '''
----

After a proper shutdown,<br>
you can remove from the Pi:<br>

* monitor, 
* hdmi cable,
* keyboard
* mouse
<br> 
You can remov ethat stuff because we will SSH into the Pi from now on.<br>
If you wish, leave them attached ( I needed the desk space, and am comfortable runnning the Pi 'headless' ) <br>
[#buildrealtimekernel]

----
# '''2 ) Build Realtime Kernel '''
----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]

there are images that you can use <br>
BUT  <br>
unless you BUILD it you dont have the tools or the sources for other , later purposes <br>
so get dirty, build it <br>

<tt> ''' sudo apt-get update''' </tt> <br>
<tt> ''' sudo apt-get install git bc mc libncurses5-dev ''' </tt><br>
<tt> ''' git clone --depth=1 [https://github.com/raspberrypi/linux](https://github.com/raspberrypi/linux) -b rpi-4.14.y-rt''' </tt> <br>

here i'm getting a specific branch, the ONLY realtime branch available on Raspbian (so far)


<tt> ''' cd linux ''' </tt><br>
<tt> ''' KERNEL=kernel7 ''' </tt><br>
<tt> ''' make bcm2709_defconfig ''' </tt> <br>
<tt> ''' make menuconfig ''' </tt><br>

during the 'make menuconfig' you'll get an old school text gui ( a tui ) <br>
navigate to  <br>
<tt> '''Kernel features | Preemption Model | mark   FULLY PREEMPTABLE KERNEL RT '''</tt> <br>
<tt> '''	 <exit> ''' </tt> <br>
<tt> '''	 <exit> ''' </tt> <br>
this step makes sure Fully Preemptble Kernel(RT) is chosen  <br>
(mine was ALREADY set, but its good to check ) <br>
			
<tt> ''' make -j4 zImage modules dtbs ''' </tt>
this takes under 2 hrs (it all being done ON the Pi)

<tt> ''' sudo make modules_install ''' </tt> <br>
I wasted DAYS here because it failed with my typo 'sudo make modules install'  I had no underscore! <br>
when you get HERE you have built the new RT Prempt Kernel, YAY! <br>

---- ''' Install the RT PREEMPT Kernel ''' ----
<tt> ''' sudo cp arch/arm/boot/dts/*.dtb /boot/  ''' </tt> <br>
<tt> ''' sudo cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/  ''' </tt>  <br>
<tt> ''' sudo cp arch/arm/boot/dts/overlays/README /boot/overlays/  ''' </tt>  <br>
<tt> ''' sudo cp arch/arm/boot/zImage /boot/$KERNEL.img  ''' </tt>  <br>
<br>
<tt> ''' sudo reboot -n  ''' </tt>  <br>

ssh in 
then check that youhave an RT kernel running with <br>
''' $ uname -a '''<br> 
''' Linux raspberrypI 4.14.66-rt40-v7+ #1 SMP PREEMPT RT Sat Sep 1 16:17:01 +07 2018 armv7l <nowiki>GNU/Linux</nowiki> ''' <br>
    YAY It says PREEMPT RT (your version numbers may vary )

----
# '''  milestone YOU NOW HAVE RASPIAN DEBIAN JESSIE WITH RT-PREEMPT KERNEL '''
----

[#beginbuildlcnc]

---- 
# ''' 3) Build <nowiki>LinuxCNC</nowiki> '''
----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]

<tt> '''   cd ''' </tt>  <br>
<tt> '''   git clone git://github.com/linuxcnc/linuxcnc.git linuxcnc-dev ''' </tt>  <br>
<tt> '''   sudo apt-get install dpkg-dev ''' </tt>  <br>

now find the dependancies ( most of them, ) <br>
<tt> '''   cd linuxcnc-dev/debian ''' </tt>  <br>
<tt> '''   ./configure uspace ''' </tt>  <br>
<tt> '''   cd .. ''' </tt>  <br>
<br>
<tt> '''   dpkg-checkbuilddeps ''' </tt>  <br>

the next cmd will report MOST ofthe missing dependancies for linuxcnc, we'll get the remaining few later<br>
You need to build a shopping list from the result of the command, <br>

the command returns something like this:<br>
pi@raspberrypi:~/linuxcnc-dev $ <tt>'''dpkg-checkbuilddeps'''</tt><br>
<tt> ''' dpkg-checkbuilddeps: Unmet build dependencies: debhelper (>= 6) tcl8.6-dev tk8.6-dev libreadline-gplv2-dev asciidoc (>= 8.5) dblatex (>= 0.2.12) \ '''</tt><br>
<tt> '''    docbook-xsl dvipng ghostscript graphviz groff imagemagick inkscape python-lxml source-highlight texlive-extra-utils texlive-font-utils texlive-fonts-recommended \ ''' </tt><br>
<tt> '''    texlive-lang-cyrillic texlive-lang-french texlive-lang-german texlive-lang-polish texlive-lang-spanish texlive-latex-recommended w3c-linkchecker xsltproc python-dev \ ''' </tt><br>
<tt> '''    libxmu-dev libglu1-mesa-dev libgl1-mesa-dev | libgl1-mesa-swx11-dev libgtk2.0-dev gettext intltool libboost-python-dev yapps2 ''' </tt> <br>

then get these deps ( from the report, remove the versions, and pick one mesa )<br>
I copied the output of dpkg-checkbuilddeps and turned it into an apt-get command _like_ this:<br>

<tt> '''  sudo apt-get install debhelper tcl8.6-dev tk8.6-dev libreadline-gplv2-dev asciidoc dblatex docbook-xsl dvipng ghostscript graphviz groff \ ''' </tt><br>
<tt> '''  imagemagick inkscape python-lxml source-highlight texlive-extra-utils texlive-font-utils texlive-fonts-recommended texlive-lang-cyrillic \ ''' </tt> <br>
<tt> '''  texlive-lang-french texlive-lang-german texlive-lang-polish texlive-lang-spanish texlive-latex-recommended w3c-linkchecker xsltproc \ ''' </tt><br>
<tt> '''  python-dev libxmu-dev libglu1-mesa-dev libgl1-mesa-dev libgtk2.0-dev gettext intltool libboost-python-dev yapps2 ''' </tt> <br>

some sites may fail, its a LONG list and the interweb can be flaky<br>
If your attempt fails, just doggedly keep trying till it succeeds,<br> 
use the same command, so its in your history, available using the UP arrow key <br>
<br>
I had to run it up to 3 times to succeed<br>

these files may take a long time to get ( depends on interweb )<br>
and will take a VERY long time to install ( maybe 1 1/2 hours )<br>
<br>
if its quick, then its wrong !<br>
<br>
after a VERY long time you will get an annoying error<br>
<br>
<tt> ''' Errors were encountered while processing: ''' </tt><br>
<tt> '''  w3c-markup-validator ''' </tt> <br>
<tt> ''' E: Sub-process /usr/bin/dpkg returned an error code (1) ''' </tt><br>
<br>
I dont know how to avoid this error,<br> 
I do know how to fix it.<br>
<br>
The problem is that there is a file in the apr-get download, that refers to a bad path<br>
That file needs editing and you dont have the file until midway thru the install!<br>
( bite bullet here )<br>
so,<br>
Here's how to edit it<br>
the offending file is <tt>'''/var/lib/dpkg/info/w3c-markup-validator.postinst'''</tt><br>
change the stanza that MOSTLY looks like this to EXACTLY THIS <br>
<tt> ''' if [ ! -s /etc/$server/conf.d/w3c-markup-validator.conf ]; then ''' </tt><br>
<tt> '''    ln -s /etc/w3c/httpd.conf   \ ''' </tt><br>
<tt> '''    /etc/$server/conf-enabled/w3c-markup-validator.conf ''' </tt> <br>
<tt> ''' fi ''' </tt> <br>
<br>
( you are changing the 3rd line of this stanza FROM "conf.d" TO "conf-enabled" )<br>
<br>
run the apt-get command AGAIN...<br>
<br>
now you will get ANOTHER message that requires some attention, its simple though...<br>
<tt> ''' Enabling module include. '''</tt><br>
<tt> ''' To activate the new configuration, you need to run: ''' </tt> <br>
<tt> '''  service apache2 restart ''' </tt><br>
<tt> ''' Enabling module rewrite. ''' </tt><br>
<tt> ''' To activate the new configuration, you need to run: ''' </tt> <br>
<tt> '''  service apache2 restart ''' </tt><br>
<br>
ok, you type:<br>
<tt> '''  sudo  service apache2 restart ''' </tt><br>
<br>

next, you need a few more missed deps ( yes STILL missing some )<br>
<tt> ''' sudo apt-get install bwidget libtk-img tclx autoconf ''' </tt><br>
<br>
NOW you finally have all the deps (afaict)<br>
---- 
''' Build <nowiki>LinuxCNC </nowiki>''' 
----

<tt> '''  cd ''' </tt><br>
<tt> '''  cd linuxcnc-dev/src ''' </tt><br>
<tt> '''  ./autogen.sh ''' </tt><br>
<tt> '''  ./configure --with-realtime=uspace ''' </tt><br>
<tt> '''  make ''' </tt><br>
<br>
for me, the 'make' took just over 1/2 hour<br>
<br>
<tt> '''  sudo make setuid ''' </tt><br>
<br>
OK, LinuxCNC is built, and set up for user permissions, now we can test it.<br>

NOTE: We built this as a RIP ( run-in-place ),<br>
Get used to this litany of commands.<br>
Open a new terminal and say the following everytime you use LinuxCNC or Hal etc<br>
<br>
<tt> '''  cd ''' </tt><br>
<tt> '''  cd linuxcnc-dev/ ''' </tt><br>
<tt> '''  . scripts/rip-environment ''' </tt><br>

* HEY there's a DOT there , by itself, at the beginning of this command
* ( its geekish shorthand for 'source' )
<br>  
---- ''' Test what you have built ''' ----
<tt> ''' scripts/runstests ''' </tt> <br>
<br> 
during the tests you will see what APPEARS to be a fail<br>
its NOT A FAIL.<br>
its a test that makes sure something fails and you get a message saying that fail happened<br>
( oh the terrors of negative logic )<br>
<br>
''by golly I think we have it ollie''

---- 
# '''  milestone YOU NOW HAVE A RASPBIAN JESSIE RTPREEMPT LINUXCNC SYSTEM '''
----

---- ''' Improve the latency and Test the latency ''' ----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]

do a clean shutdown <br>
then bring it all back up and from the HOST <br>
''' sudo ssh -X pi@192.168.1.'''whatever  <br>
This will enable X forwarding and we can see the program window from the PI on the HOST screen.<br>
You will still see just a text terminal output UNTIL we open an xwindows app on the PI.

Now to improve latency before testing latency: <br>
Add to cmdline.txt <br>
It _was_ this: <br>  
''' dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=PARTUUID=0358fc90-02 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait ''' <br>
I added to end of the line :  <br> 
'''  quiet splash lapic noxsave acpi_osi= isolcpus=2,3 idle=poll acpi_irq_nobalance noirqbalance vmalloc=32MB clocksource=acpi_pm ''' <br>
( this 'improve latency'  is from notes at [https://groups.google.com/forum/#!msg/machinekit/t2eCs09EvrU/r4Ta5GtGDgAJ](https://groups.google.com/forum/#!msg/machinekit/t2eCs09EvrU/r4Ta5GtGDgAJ)  a discussion of rpI rtpreempt and machinekit)


For testing the realtimey-ness of your new system, you need more.<br>
''' sudo apt-get install mesa-utils ''' <br>
This is for glxgears , used in latency testing to load the cpu.<br>
run <br>
'''  latency-histogram --base 100000 --servo 1000000 ''' <br>
<br>
A base thread is important for parport type stepping systems using 'double-step'.<br>
We may NOT need it but I plan on implementing double step for hal_gpio . <br>

Once it is running, you can open 4 glxgears ( theres a button )<br>
Let this run overnight or a day or so, I did :-) <br>
I expect you will see the largest reported latency to be near 70 uSec.<br>
typical screenshot<br>
[http://wiki.linuxcnc.org/uploads/card2-lathist-new1-final-85735secs-%2009042018%20-%2008:12:53%20AM.png<br>](http://wiki.linuxcnc.org/uploads/card2-lathist-new1-final-85735secs-%2009042018%20-%2008:12:53%20AM.png<br>)
<br>
update 24sep2018 I saw one latency of 83uS during a 36hr test<br>
[https://youtu.be/rLDXlPgqF6A<br>](https://youtu.be/rLDXlPgqF6A<br>)
I have not seen any realtime errors in use of linuxcnc, <br>
so one occurred when it didnt get detected( linuxcnc was not running )
<br><br>
---- 
''' Clean up , its a mess in here!''' 
----
take out the garbage, put out the cat ( yakety yak, dont talk back)! <br>
'''  sudo apt-get clean '''<br>
This gets rid of .deb files in your apt cache, they are un-needed now.<br>
<br>
You can clean the 'linux' dir also,  <br>
it was used to build the RT PREEMP kernel,  <br>
but the goodies have been put away already. <br>
<br>
DONT clear the linuxcnc-dev dir. <br>
You need that to run linuxcnc ( and remember the litany! )
[#buildhalgpio]
---- 
# ''' 4) ADD THE MAGIC hal_gpio module TO DRIVE REAL MOTORS, READ LIMITS, AND RULE THE WORLD PINKY '''
----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline] <br>
<br> 
get these 4 files: please backup your versions before copying<br>
upload:bcm2835.h<br>
upload:cpuinfo.h<br>
upload:hal_gpio.c<br>
upload:Makefile<br>
<br>

copy bcm2835.h , cpuinfo.h and hal_gpio.c files to linuxcnc-dev/src/hal/drivers
set owner pi:pi
set permissions  rwxr-wr-w

copy new Makefile to linuxcnc-dev/src/
The new Makefile has rules to compile and link hal_gpio.c.

execute:
'''  make modules'''

done building stuff, begin using stuff :-) !
---- 
# '''  milestone YOU NOW HAVE A RASPBIAN JESSIE RTPREEMPT LINUXCNC SYSTEM WITH hal_gpio '''
----

[#iniandhal]

---- 
# ''' 5) Create your .ini and .hal files '''
----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]

You can edit your .inI file similar to what I did to get similar results

[EMC_MOT]
...
BASE_PERIOD = 100000
SERVO_PERIOD = 1000000

Your .inI file BASE_PERIOD value should be slightly larger than...
    the largest number seen 
    PLUS 
    your .hal file step timing values for  stepgen.<chan>.steplen + stepgen.<chan>.stepspace
 
Be a little generous here, a few additional microseconds is good ( unscientific fudge factor, but good practice ) 

You will NOT be able to use any step wizardy tools here, you will need to hand edit a file from the wiz or some supplied example.
Because the wizards wont work with latencies as large as yours ( if you can get less than 50uS, go for it )

My BASE_PERIOD is 100000 and my RPI runs for weeks now with no Unexpected Reatime Delays. 
My resultant step rate is 5000


You can ease up the load that AXIS places on the system by increasing the CYCLE_TIME
[TASK]
...
CYCLE_TIME = 0.010

After this step, and the RPi's strength, Axis is a bit choppy, but there are no 'latency excursions' ( non-rt, TASK related delays ).

Axis is very useable, 
I can rotate 3D, zoom and pan without pain, 
it aint fast 
but 
it dont crash neither.

Just as examples, here are my .ini and .hal files.<br>
[http://wiki.linuxcnc.org/uploads/Geck0-540B3-5-rpi3b-225vel.ini<br>](http://wiki.linuxcnc.org/uploads/Geck0-540B3-5-rpi3b-225vel.ini<br>)
[http://wiki.linuxcnc.org/uploads/Gecko_540B3-4-rpi3b-2250vel.hal<br>](http://wiki.linuxcnc.org/uploads/Gecko_540B3-4-rpi3b-2250vel.hal<br>)
<br>
I Almost forgot, but making the masks up for hal_gpio is tough!<br>
I need to write up how to do that or get permissions to use a spreadsheet I saw.<br>
There are some notes in the above .hal file.<br>
You can have uo to 26 i/o pins, or 22 with SPI or less with serial ports or ( theres a lot of ways to use pins on the Pi )<br>

---- 
# ''' milestone All done, you have a realtime cnc control, you are now officially dangerous '''
----
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]


here is some more info
[https://groups.google.com/forum/#!msg/machinekit/t2eCs09EvrU/r4Ta5GtGDgAJ](https://groups.google.com/forum/#!msg/machinekit/t2eCs09EvrU/r4Ta5GtGDgAJ)



TODO:

    Hardware Step Generator:
   see:  [https://github.com/kinsamanka/PICnc-V2/wiki](https://github.com/kinsamanka/PICnc-V2/wiki)
   Kinsa Manka's PICnc is a hardware step generator that is suited to the RPi
   Its hardware and a software module, allowing up to 40kHz pukse rates
   
    Double Step for hal_gpio:
   see:  [https://emergent.unpythonic.net/01188134101](https://emergent.unpythonic.net/01188134101)
   There's a trick that Jepler created back in the day, so that a single servo cycle
   could produce a high AND a low ( the stepgen module has a kind of soft one-shot timer )
   Without this, your step rate is halfed! so it is a _very_ good thing to have

    Test TB6560 with [FullStep](FullStep.html) to get 10x faster than G540 ( and 10x coarser ).

    Get rid of breadboard and make circuit board. Breadboards have terrible connections!

 
back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]

|| || Sable 2015|| ||
|| fairly stiff || [http://wiki.linuxcnc.org/uploads/sableFront.png](http://wiki.linuxcnc.org/uploads/sableFront.png) || comparitively cheap ||
|| [http://wiki.linuxcnc.org/uploads/SableIsometric.png](http://wiki.linuxcnc.org/uploads/SableIsometric.png) || 1.5mm pitch screw || [http://wiki.linuxcnc.org/uploads/SableRear.png](http://wiki.linuxcnc.org/uploads/SableRear.png) ||
|| tiny workvolume || [http://wiki.linuxcnc.org/uploads/SableSide.png](http://wiki.linuxcnc.org/uploads/SableSide.png) || fun for me ||
|| G540, AC entry  || [http://wiki.linuxcnc.org/uploads/GeckoRear.png](http://wiki.linuxcnc.org/uploads/GeckoRear.png) || 48V Kelling||
|| PICnc v2.1 top  || || ![picnc-v21-top.jpg]({{ site.baseurl }}/images/picnc-v21-top.jpg) ||
|| ![picnc-v21-bot.jpg]({{ site.baseurl }}/images/picnc-v21-bot.jpg) || || PICnc v2.1 bot ||
|| too dang small! || ![picnc-v21-detail.jpg]({{ site.baseurl }}/images/picnc-v21-detail.jpg) || too dang small! ||
|| openocdprogrammer || ![OpenOCDpicProgrammer.jpg]({{ site.baseurl }}/images/OpenOCDpicProgrammer.jpg) || openocdprogrammer ||
|| dual MCP23S17 || ![DIY-MCP23S17-RPi-SPI.jpg]({{ site.baseurl }}/images/DIY-MCP23S17-RPi-SPI.jpg) || extra 32 io over SPI ||
|| 12uS step pulses || ![12uSstep-100usPeriod-10khzFreq-14jan2019.jpg]({{ site.baseurl }}/images/12uSstep-100usPeriod-10khzFreq-14jan2019.jpg) || 10kHz pulse rate ||


[http://wiki.linuxcnc.org/uploads/BreadboardedControl.png](http://wiki.linuxcnc.org/uploads/BreadboardedControl.png)

[http://wiki.linuxcnc.org/uploads/RPi-Bob-DB25onCardboard.png](http://wiki.linuxcnc.org/uploads/RPi-Bob-DB25onCardboard.png)

[#bom] parts suppliers ( not an endorsement )<br>
<br>
Raspberry PI 3B with official power supply [https://www.raspberrypi.org/products/raspberry-pi-3-model-b/<br>](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/<br>)
SD card ( 10x rated ) similar to [https://www.sparkfun.com/products/14832<br>](https://www.sparkfun.com/products/14832<br>)
3.3V to 5V bidirectional i/o modules similar to [https://www.sparkfun.com/products/12009<br>](https://www.sparkfun.com/products/12009<br>)
Gecko G540 4 axis stepper driver  [https://www.geckodrive.com/g540.html<br>](https://www.geckodrive.com/g540.html<br>)
    great drive, but the 10x microstepping is problematic in that it requires 10x higher Step rates<br>
Sable 2015 minI mill  [http://www.cnc-sable.nl/sable-2015-tafelfrees-p-21.html?language=en<br>](http://www.cnc-sable.nl/sable-2015-tafelfrees-p-21.html?language=en<br>)
    I bought mine direct from mfctr when I was working in Taiwan, great little desktop machine<br>
    The 10mm dia 1.5mm pitych screws and round linear rails are ok<br>
    The  stroke is short but the machine is pretty stiff.<br>
Palm router for spindle  similar to Makita cheap line [http://makitathailand.com/mt370trimmer<br>](http://makitathailand.com/mt370trimmer<br>)
    As cheap as you can get, i got one for about 14USD on sale<br>
    The single oddball collet gives me .0053" tir,<br>
    I will replace as soon as possible with an older German Overarm router with better collets and runout.<br>
hockey puck SSR for Spindle power  similar to [http://www.crydom.com/en/products/panel-mount/<br>](http://www.crydom.com/en/products/panel-mount/<br>)
back to top [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#top]

back to outline [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?RPi3BPreemptRT#outline]
