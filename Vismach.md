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

Details about the functions have to be found out from  vismach.py - there is no documetation at the moment. One can see the funtions in use in the scripts named above.
   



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
