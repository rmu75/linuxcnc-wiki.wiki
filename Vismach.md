# Vismach

Vismach is a simulator to show 3D previews of a physical machine. The function an screenshots are presented below, for a tutorial, look at the bottom of the page.

Vismach.py is a python library to draw objects in a simulation window. It is located in /usr/lib/pymodules/python2.6/vismach.py (or, for Run-in-place systems, src/lib/python). The simultion itself is a script, based on vismach.py. The scripts are located in /usr/bin  (Hal components). The .hal file of your machine in your /home/user/linuxcnc/config/yourmachine loads this script with "loadusr" al a HAL component and connects the axis.  Following important things are described in the script:

* geometry is defined or loaded from a .stl or .obj file
* placement of geometry
* joints are defined an and connected to a HAL PIN
* colour is defined

At the moment, these simulations are available:

* 5axisgui
* hbmgui
* hexagui
* maho600gui
* max5gui
* puma560gui
* pumagui
* scaragui


## Classes defined in vismach.py
Details about functions can be found from vismach.py itself and the already existing examples. For first experiments one might just have a look at 5axisgui, where geometry is generated with simple boxes. Scaragui shows how to load .obj files. A short summary of the classes follows:


### Transform/place Objects:

* Translate()
* Scale()
* Rotate()
* Track()

Example for object "ram":

ram = Translate([ram], 0,0,150)

### Create Geometry

* <nowiki>TriangleXY()</nowiki>
* <nowiki>TriangleXZ()</nowiki>
* <nowiki>TriangleYZ()</nowiki>
* <nowiki>ArcX()</nowiki>

* Box()
* <nowiki>BoxCentred</nowiki>(x width,y width,z width); Box is centred on the origin
* <nowiki>BoxCentredXY</nowiki>(x width,y width,z width); Box is centred in x and y an is extruded from z = 0.
* <nowiki>CylinderX()</nowiki>
* <nowiki>CylinderY()</nowiki>
* <nowiki>CylinderZ()</nowiki>
* Sphere()
* <nowiki>AsciiSTL</nowiki>
* <nowiki>AsciiOBJ</nowiki>

* Collection(objects); sum up geometry objects for one axis of the machine. Example of Syntax:

table = Collection([
	crotary,    # relation to previous object
	Box(-150,-50, 81, 150, 50, 100),
	Box(-150,-40, 75, 150, 40, 81),
	])
### Define joints as rotating/translating axis

* <nowiki>HalTranslate()</nowiki>
* <nowiki>HalRotate()</nowiki>

### further classes

* Color(); apply colour for the specified part 
* <nowiki>CordsBase()</nowiki>
* Capture()
* Hud(); head up display
* 0


### Screenshots
![puma_vismach.png]({{ site.baseurl }}/images/puma_vismach.png)
![hbm-vismach-ss1.png]({{ site.baseurl }}/images/hbm-vismach-ss1.png)
![hbm-vismach-ss2.png]({{ site.baseurl }}/images/hbm-vismach-ss2.png)

Note: You can navigate in the simulation window by moving your mouse and holding one button:

* hold mouse M to rotate
* hold mouse right to zoom
* hold mouse left to translate geometry

By the way - does anyone know how to scale these images in the wiki?

![scara_vismach.png]({{ site.baseurl }}/images/scara_vismach.png)
![hexapod_sim3.png]({{ site.baseurl }}/images/hexapod_sim3.png)


Vismach can be used to verify motions that don't show up in AXIS preview, such as custom kinematics or m-codes. This screenshot shows a "virtual rotary table" using the C-axis. 
![rotatekins.png]({{ site.baseurl }}/images/rotatekins.png)
Another example on what one can do with <nowiki>LinuxCNC</nowiki> (ex Enhanced Machine Controller) and Vismach help. 
![Dab_Tetrapod.png]({{ site.baseurl }}/images/Dab_Tetrapod.png)

## Set up your own Simulation

Setting up a Simulation is basically done in following steps. To get familiar how it is done, you should start below to see how the scripting an d debugging works.

#Use a CAD and export .obj or .stl files for each axis consisting the geometry. The files can be produced using [FreeCAD](http://www.freecadweb.org): Model the solid for each axis, create a mesh and [export](http://www.youtube.com/watch?v=9-6npcoG-C0) it as .obj or .stl.
#Create a *gui file for your machine in /usr/bin an make it executable
#Read the geometry files with your script using the class <nowiki>AsciiOBJ</nowiki> or <nowiki>AsciiSTL</nowiki>. Define the axis (geometry, position, color, hal connection)
#Connect the script to your machine in .hal file with "loadusr" and the needed connections.

### get familiar with HAL

The Simulator is loaded as Hal Component. Open a terminal and type:
<pre>
$ halrun
</pre>
Then you will get the command interface for HAL. Type:
<pre>
loadusr 5axisgui
</pre>
A Window with the 5 axis simulation should appear (it is not connectetd to AXIS, so you can't do anything with it now, than view it). To test the connection with Hal you might try following commands:
<pre>
halcmd: show pin
halcmd: show param
halcmd: show sig
</pre>
When you are ready you can unload the module again using and return to the normal shell:
<pre>
halcmd: unloadusr 5axisgui
halcmd: exit
</pre>
Now go to your /home/usr/linuxcnc/config/your_machine folder and edit the .hal file. Add at the bottom the line:
<pre>
loadusr -W  5axisgui
</pre>
The -W option tells Axis to wait for the simulator. Now start AXIS with your machine configuration. This time the 5axisgui window will appear with it (again it is not connectetd to a controller, so you can't do anything with it now, than view it).

### set up own script
Type in a Terminal (where "my_machine stands" for your deserved name):
<pre>
sudo su
cp /usr/bin/5axisgui /usr/bin/my_machine_gui
chmod +x /usr/bin/my_machine_gui
</pre>
This will copy the 5axisgui script to a new file an makes it executable. Go to your /home/usr/linuxcnc/config/your_machine folder and edit the .hal file. Go to the bottom.
Remove the line:
<pre>
loadusr -W  5axisgui
</pre>
Add the lines:
<pre>
loadusr -W  my_machine_gui

net j0 axis.0.joint-pos-fb => my_machine_gui.joint0
net j1 axis.1.joint-pos-fb => my_machine_gui.joint1
net j2 axis.2.joint-pos-fb => my_machine_gui.joint2
</pre>

This will load your script. Using the "net" command, it will connect the Feedback Signal of your machines joints 0,1 and 2 to the script 5axisgui for every joint. Save it and open Axis with your machine config - the window should pop up again. This time, you should be able to move something in the simulator, when controlling the machine with the key arrows. Of course - that's not your machine, and it might move anything.  Close <nowiki>LinuxCNC</nowiki>. 

### edit the script file
Type in a Terminal:
<pre>
sudo gedit /usr/bin/my_machine_gui
</pre>
The following shows a script with the basics:

<pre>
#!/usr/bin/python

#import needed python libs
from vismach import *
import hal
import math
import sys

#define HAL pins that can be connected in the .hal file of the machine
#to work propper, 7 pins have to be defined and connected to a geometry
#this file is for demonstration only
#enter the name of your file in the line below, where your_machine_gui stands; don't remove the " "
c = hal.component("your_machine_gui")
c.newpin("joint0", hal.HAL_FLOAT, hal.HAL_IN)
c.ready()

# geometry, placement, joints, colour
tooltip = Capture()

part = Collection([tooltip,Box(-100,-100,200, 100,100,900)])
part = [HalRotate([part],c,"joint0",1,0,0,1)](HalRotate([part],c,"joint0",1,0,0,1).html)

work = Capture()
table = Collection([work,Box(-500,-500,-400, 500,500,-450)])

#model() and main() have a certain structure you always have to use 
model = Collection([part, table])
main(model, tooltip, work, 1500)
</pre>

You might copy it in your editor, save it and test it from the terminal with:
<pre>
halrun
loadusr my_machine_gui
</pre>
There seem to be further issues I don't understand right now: Although this works from terminal using halcmnd, I can't load this script from AXIS without crashing. Seems to be some details which might be found out from vismach.py. It has nothing to do with the connection from Axis to the script made in the . hal file of your machine. Feel free to improve our knowledge and document it here :)  
The good thing is that it works with following script, where 7 joints are defined (seem to be always 7 in the other scripts - I just don't know why):

<pre>
#!/usr/bin/python

#this file works for me and can be loaded with axis
#all pins are connected, the part ram ist connected to 3 degrees of freedom respectively to 4 joints as dummy

from vismach import *
import hal
import math
import sys

c = hal.component("5axisgui")
c.newpin("joint0", hal.HAL_FLOAT, hal.HAL_IN)
c.newpin("joint1", hal.HAL_FLOAT, hal.HAL_IN)
c.newpin("joint2", hal.HAL_FLOAT, hal.HAL_IN)
c.newpin("joint3", hal.HAL_FLOAT, hal.HAL_IN)
c.newpin("joint4", hal.HAL_FLOAT, hal.HAL_IN)
c.newpin("joint5", hal.HAL_FLOAT, hal.HAL_IN)
c.newpin("tool_length", hal.HAL_FLOAT, hal.HAL_IN)
c.ready()

tooltip = Capture()
tool = Collection([HalTranslate([tooltip], c, "tool_length", 0,0,-1)])

tool = Collection([tool, CylinderY(-100,75, -10,75)])
tool = [HalRotate([tool],c,"joint4",1,0,-1,0)](HalRotate([tool],c,"joint4",1,0,-1,0).html)

wrist = Collection([tool, Box(-50,-100,0, 50,-25,100)])
wrist = [HalRotate([wrist],c,"joint5",1,0,0,1)](HalRotate([wrist],c,"joint5",1,0,0,1).html)

ram = Collection([wrist,Box(-100,-100,200, 100,100,900)])
ram = [HalTranslate([ram],c,"joint2",0,0,1)](HalTranslate([ram],c,"joint2",0,0,1).html)
ram = Collection([ram,Box(-100,100,350, 100,200,550)])
ram = [HalTranslate([ram],c,"joint0",1,0,0)](HalTranslate([ram],c,"joint0",1,0,0).html)
ram = Collection([ram,Box(-800,200,350, 800,400,550)])
ram = [HalTranslate([ram],c,"joint1",0,1,0)](HalTranslate([ram],c,"joint1",0,1,0).html)
ram = Collection([ram, Box(800,1000,-1000, 1000,-1000,-900)])

work = Capture()
table = Collection([work,Box(-500,-500,-400, 500,500,-450)])

model = Collection([ram, table])
main(model, tooltip, work, 1500)
</pre>

Beeing this far, you might change the geometry in the script (use .stl or .obj import), the placement of the parts and the type of joint (translation/roatation and their direction/axis). You can connect tool parameters like the length to the simulation. Look into the other example simulations in /usr/bin and in the config files of the examples to see how it is done. The puma560gui is a good start point, because well commented and not to complexe.

btw: the original 5axis gui has some errors. if you add small blocks onto the parts to be rotated, you'll discover the wrong bits rotate. since its round you dont notice. so, adding markers is a good thing! 
## .stl or .obj import

Note that the <nowiki>AsciiOBJ</nowiki> class searches for the last # (which means comment) to start reading the file. Files generated with freecad don't include comment at the beginning, so you manually have to add a #. 

The functions are used this way:
<pre>
part = AsciiOBJ(filename="path/to/OBJ_file.obj")
 
</pre>

## To do

* improve documentation on the script
* explain how tool can be added
* explain how tool path can be shown in simulation
* erase old tool path rather than exit linuxcnc and rerun

## Ideas

* a gui function to import further .stl or .obj files while running the script => change tool, vise or working piece when running the software
* machine simualtion of cutting: function to remove material from defined geometry 

## Quick links to vismach movies
<pre>
[https://videobin.org/+87f/b08.html](https://videobin.org/+87f/b08.html)  9 axis gantry
[https://videobin.org/+87g/b09.html](https://videobin.org/+87g/b09.html)  circular interpolation tilted
[https://videobin.org/+87i/b0b.html](https://videobin.org/+87i/b0b.html)  DMG style AB axis, like a knucklehead mill but for workpiece tilting under std cartesian machine
[https://videobin.org/+87j/b0c.html](https://videobin.org/+87j/b0c.html)  7axis hole drill edm, shows use of STL objects ( the turbine blades ) and resuse of object by instancing them
[https://videobin.org/+87k/b0d.html](https://videobin.org/+87k/b0d.html)  shuttle style rack ATC  ( rack moves in &out of work area) with tool in chuck morphing to whats in pod

example 9 axis code with notes explaining some call, some limitations
enough joints where you can see a coding pattern of how to add another
upload:5axis3bgui
</pre>
