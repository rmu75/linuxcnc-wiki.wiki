# Vismach

Vismach is a simulator to show 3D previews of a physical machine. Vismach.py is a python library to draw objects in the simulation window. It is located in /usr/share/pyshare (can't find it on git - was it removed?). The simultion itself needs a further a script in which following things are described using the functions defined in vismach.py:

* geometry is defined or loaded from a .stl or .obj file 
* joints are defined an and connected to a hal PIN
* colour is definded

The scripts are located in /usr/bin. At the moment are more simulations available:

* 5axisgui
* hbmgui
* hexagui
* maho600gui
* max5gui
* puma560gui
* pumagui
* scaragui


## Classes defined in vismach.py

Details about functions have can be found from vismach.py an the already existing examples like 5axisgui or scaragui; a short summary follows:
### Transform/place Objects:

* Translate()
* Scale()
* <nowiki>HalTranslate()</nowiki>
* <nowiki>HalRotate()</nowiki>
* Rotate()
* Track()
* <nowiki>CordsBase()</nowiki>
* Capture();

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

### further classes

* Color(); apply colour for the specified part 
* Hud(); head up display
* 0


The use of the classes can be seen in the scaragui script located in /usr/bin. For first experiments one might just have a look at 5axisgui, where geometry ist generated with simple boxes.

The comfortable way to generate a machine for a simulation is using CAD and export .obj or .stl files for each axis consisting the geometry, then read them in your script using the class <nowiki>AsciiOBJ</nowiki> or <nowiki>AsciiSTL</nowiki>. The files can be produced using [FreeCAD|http//:www.freecadweb.org](FreeCAD|http//:www.freecadweb.org.html): Model the solid for each axis, create a mesh an [export|http://www.youtube.com/watch?v=9-6npcoG-C0](export|http://www.youtube.com/watch?v=9-6npcoG-C0.html) it as .obj or .stl.


Here are some screenshots:

![puma_vismach.png]({{ site.baseurl }}/images/puma_vismach.png)

![hbm-vismach-ss1.png]({{ site.baseurl }}/images/hbm-vismach-ss1.png)
'
![hbm-vismach-ss2.png]({{ site.baseurl }}/images/hbm-vismach-ss2.png)

![scara_vismach.png]({{ site.baseurl }}/images/scara_vismach.png)

![hexapod_sim3.png]({{ site.baseurl }}/images/hexapod_sim3.png)




vismach can be used to verify motions that don't show up in AXIS preview, such as custom kinematics or m-codes

this screenshot shows a "virtual rotary table" using the C-axis

![rotatekins.png]({{ site.baseurl }}/images/rotatekins.png)

Another example on what one can do with <nowiki>LinuxCNC</nowiki> (ex Enhanced Machine Controller) and Vismach help.
 
![Dab_Tetrapod.png]({{ site.baseurl }}/images/Dab_Tetrapod.png)
