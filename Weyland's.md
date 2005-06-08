Back on Friday, May 13th, 2005, I finished rebuilding my CNC conversion/retro-fit<br>
of a <b><i>VERY</b></i> old Rong-Fu RF31 (larger bench top mill/drill, basically a Grizzly G1005Z)<br>
[http://images.grizzly.com/grizzlycom/pics/jpeg288/G/G1005Z.jpg](http://images.grizzly.com/grizzlycom/pics/jpeg288/G/G1005Z.jpg)

I was forced to rebuild it after running it for about a year and a half,<br> 
due to an accidental (and freak) fire that destroyed my controller computer.

When I completed the new computer, I went to go grab a BDI CD image, and get back to making some parts.<br>
In the time that I'd been away, dealing with life, I'd found that people had been working very hard on EMC.

I discovered the "new" Sherline interface, and immediately loved it.<br>
Too, I found that some of the suggestions I'd (as well as others)<br>
made with regards to having an EMC system capable of performing other <br>
tasks had been taken to heart, and the BDI was now a very nice Debian system.

With all the bells and whistles, I was sure that I was going to have some fun with the "new" EMC.

Well, I did, if briefly...

While running some tests to set up my .ini file and tune the system<br>
(for speeds and backlash), I found my machine suddenly acting very strangely.<br>
I first noticed it when I tried to cut the "Chips" program included on the CD.

While running the dome test program that is included in the gcode folder of the <br>
BDI, I found it wasn't cutting a dome at all, but rather some sort of funky elipse.<br>
So, I started making notes on what settings resulted in what.<br>
[http://solutionsmachining.com/images/cnc_mill/backlash1a.jpg](http://solutionsmachining.com/images/cnc_mill/backlash1a.jpg)     
[http://solutionsmachining.com/images/cnc_mill/backlash2a.jpg](http://solutionsmachining.com/images/cnc_mill/backlash2a.jpg)

Having been away from the various lists and such during the time I'd been<br>
running EMC, I went looking for them again, and found the link to the IRC channel.<br>
I went there, and asked some questions about the behavior my machine was exhibiting.<br>
John Kasunich started working with me, asking questions & suggesting tests, <br>
and after a while, it began to look like I'd stumbled upon a bug in EMC.<br>

It seems that it only happens with stepper motors, only when you use backlash <br>
compensation, and only when your program is making a large number of moves that reverse direction.<br>
From what I gathered of John's explanation, the bug related to the motion control portion of EMC<br>
in that it would affect the backlash compensation at a speed that was basically too much for the steppers<br>
on my system, regardless of what I had told EMC (via the .ini file) was a suitable speed for my motors.<br>

After discussing it with John, he proposed that I should submit a bug report at sourceforge, so I did.<br>
It can be viewed here - [http://sourceforge.net/tracker/index.php?func=detail&aid=1202215&group_id=6744&atid=106744](http://sourceforge.net/tracker/index.php?func=detail&aid=1202215&group_id=6744&atid=106744) <br>

After a week of time, John got back to me, and informed me that<br> 
he had indeed figured the problem out, but that it was going to<br> 
be some trouble getting it implimented within the original EMC code.<br>
Also, it was pointed out to me (by some others), that the original<br>
EMC was pretty much depricated by now, in favor of moving on to EMC2.<br>

It'd been a while for me, and I hadn't realized <br>
that EMC, or even EMC2 had progressed that far.<br>
Right about that time, John got back to me, and asked if I wouldn't mind moving into <br>
EMC2, if only for the sake of testing it to see if I could reproduce the problems, there.<br>
I had no problem with trying it, so he sent me instructions on how to do the upgrade.<br>

I really don't think it could have been any easier.<br>
(Well, maybe if it was scripted for you, and all you hadda <br>
do was click an icon, but c'mon... how lazy d'ya wanna be...?)<br>

I went to the BDI install page at <br>
[http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?BDI-4_Install<br>](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?BDI-4_Install<br>)
and followed the instructions, with the exception of <br>
changing which version of EMC I was actually upgrading to.<br>
(John sent me a specific version to get)

It took about 20 minutes over a DSL connection.<br>

After, John sent me a temporary set of configuration files to test my new EMC2 with.<br>

Simply put, I was stunned.<br>
My little machine moved faster, smoother, and better than<br> 
it EVER had, even with the old controller I had been running.<br>
In fact, it made its former self look pitiful...<br>

In short, I (with John's help) had the mill up and <br>
running in what I consider to be exceptionally short time.<br>

It's running so well, that I put it to work within <i>*minutes*</i>.<br>

Here's some shots of it, almost completed.<br>
All that's really left for now is to connect a coolant return<br>
hose, and possibly make some covers for the motors and belts.<br>
(if I decide to go ahead and cover them)<br>
[http://solutionsmachining.com/images/cnc_mill/milly2.jpg](http://solutionsmachining.com/images/cnc_mill/milly2.jpg)    http://solutionsmachining.com/images/cnc_mill/milly3.jpg<br>
[http://solutionsmachining.com/images/cnc_mill/milly4.jpg](http://solutionsmachining.com/images/cnc_mill/milly4.jpg)     http://solutionsmachining.com/images/cnc_mill/milly1.jpg<br>

Plans for the future are to look into controlling the coolant with EMC, hanging a <br>
butterfly implact wrench over the drawbar as sort of bodged up power draw bar, possibly adding<br> 
limit switches, and maybe doing something with the spindle motor to make it controllable by EMC.<br>

<b><i>*ALL*</i></b> of the above are on the long list, as all I really wanna do right now is make parts... (:>)<br>

<b>UPDATE -</b>

It was asked if I could tell someone the steps that John gave<br>
me (and which branch) to upgrade my BDI-4.20 installation to EMC2.<br>

These are those steps.<br>

Use the exact procedure and steps given in this page - <br>
[http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?BDI-4_Install<br>](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?BDI-4_Install<br>)
until you get to the part where it says - <br>

"The build environment is now ready for the EMC source code.<br>
Due to the number of changes required to get EMC to compile with a 2.6 kernel,<br> 
it was decided to use a branch in the emc2 tree. To get the latest sources, do:<br>

cvs -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc login" <br>

Disregard that part, and everything that comes after it, replacing it with these instructions -<br>

In your terminal window (command line) -<br> 

cvs -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc login <br>

Press enter when asked for a password, and then: <br>

cvs -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/emc checkout emc2 <br>

Now you can configure and then compile:<br>

cd emc2<br>
cd src<br>
,/configure<br>
make<br>

Do <b>_not_</b> run "make install", we will run emc2 <br>
directly from the directory where you compile it.<br>
(Safer that way, and will have no effect on your existing installation.)<br>

Note that the above will do as it says.<br>
Namely, leave your original installation in tact.<br>
If you want to replace it, you would carry on and do the "make install" part.<br>

And that's it. You're done.<br>

You can run EMC2 by going into the directory and running one command -<br>

cd emc2<br>
sudo /scripts/emc.run<br>

Since I was in my home directory when I did this, it deposited everything there.<br>
To start EMC2, I simply created a BASH script to do <br>
it, so I wouldn't have to open a terminal all the time.<br>

Here's an example - (saved as an executable file on my desktop)<br>

----------------------------<br>
<nowiki>#!/bin/bash</nowiki><br>
cd /home/weyland/emc2<br>
sudo scripts/emc.run<br>
----------------------------<br>

Please note that you will still have to configure EMC2, just like you did with EMC1.<br>

I hope that helps.<br>

I'll make an update when I get time to install the AXIS interface...<br>

Best,<br>

Weyland<br>
