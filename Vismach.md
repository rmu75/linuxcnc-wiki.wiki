# Vismach

Vismach is a simulator to show 3D previews of a physical machine. It's supposed to be a quick hack and as such doesn't have any documentation.
The source on git is in [lib/python/vismach.py](http://git.linuxcnc.org/gitweb?p=emc2.git;a=blob_plain;hb=HEAD;f=lib/python/vismach.py)
and the models on git are in [configs/sim/axis/vismach/](http://git.linuxcnc.org/gitweb?p=linuxcnc.git;a=tree;f=configs/sim/axis/vismach;h=541128011d398a4eb33fa960c776b1f5e5404b02;hb=HEAD)

here are some screenshots:

![puma_vismach.png]({{ site.baseurl }}/images/puma_vismach.png)

![hbm-vismach-ss1.png]({{ site.baseurl }}/images/hbm-vismach-ss1.png)

![hbm-vismach-ss2.png]({{ site.baseurl }}/images/hbm-vismach-ss2.png)

![scara_vismach.png]({{ site.baseurl }}/images/scara_vismach.png)

![hexapod_sim3.png]({{ site.baseurl }}/images/hexapod_sim3.png)






vismach can be used to verify motions that don't show up in AXIS preview, such as custom kinematics or m-codes

this screenshot shows a "virtual rotary table" using the C-axis

![rotatekins.png]({{ site.baseurl }}/images/rotatekins.png)

Another example on what one can do with <nowiki>LinuxCNC</nowiki> (ex Enhanced Machine Controller) and Vismach help.
 
![Dab_Tetrapod.png]({{ site.baseurl }}/images/Dab_Tetrapod.png)
