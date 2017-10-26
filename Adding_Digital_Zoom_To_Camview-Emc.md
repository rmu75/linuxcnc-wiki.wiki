The purpose of this tutorial is to show how a digital zoom capability can be added to camview-emc.

The following image shows how the modified camview-emc looks like (HD5000 webcam, distance 100mm from the metric ruler)
<br>
HD5000 fixture described here: [http://blog.f1oat.org/tag/hd5000/](http://blog.f1oat.org/tag/hd5000/.html)

![linuxcnc20%20_2013-11-08_21-23-35.jpg]({{ site.baseurl }}/images/linuxcnc20%20_2013-11-08_21-23-35.jpg)

The control panel has been modified to provide direct zoom and focus control.

camviuew-emc material can be found here [Axis Embed Video](Axis_Embed_Video.html)

# Step #1: compile camunits to add util.crop capability
<br>
TODO

# Step #2: install the modified camview-emc

* Add the following files to your <nowiki>LinuxCNC</nowiki> configuration directory
* * upload:cam.ui
* * upload:camview-emc-f1oat.py 
* * upload:camview.cfg

# Step #3: integrate with your <nowiki>LinuxCNC</nowiki> GUI

* Gmoccapy integration
:Add the following lines in your .ini file
<pre>
[DISPLAY]
..
EMBED_TAB_NAME = Camera
EMBED_TAB_LOCATION = ntb_user_tabs
EMBED_TAB_COMMAND = ./camview-emc-f1oat.py -v 1280x720 -C camview.cfg -g cam.ui -H campins.hal  -w {XID} 
</pre>

* Axis integration
:TODO

<br>
# FAQ

* How to have a black background for the DRO ?
:Use this version of halio.c: upload:halio.c





