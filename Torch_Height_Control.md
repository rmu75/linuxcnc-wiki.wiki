## Info on how to set up a torch heigt controller.

ATTENTION! <br>

There is a more recent plasma sample config shipping with EMC, the new config is called plasma-thc while the old config is called dallur-thc.<br>

The new config uses HAL components instead of [ClassicLadder](ClassicLadder.html) logic, it also features a much more advanced control panel, noise filtering and support for serial interface.<br>

The configs can be browsed in the EMC CVS repository:<br>

[http://cvs.linuxcnc.org/cvs/emc2/configs/dallur-thc/<br>](http://cvs.linuxcnc.org/cvs/emc2/configs/dallur-thc/<br>)
[http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/<br>](http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/<br>)

There is also a third simulator config, the simulator config has virtual input signals for testing:<br>

[http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc-sim/<br>](http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc-sim/<br>)

The new config includes different variants for all THC systems by Bob Campbell and CandCNC:
<br>
THC300 [http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/thc300.odg<br>](http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/thc300.odg<br>)
MP1000A [http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/mp1000A.odg<br>](http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/mp1000A.odg<br>)
MP1000B/C [http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/mp1000B.odg<br>](http://cvs.linuxcnc.org/cvs/emc2/configs/plasma-thc/mp1000B.odg<br>)

See also the README [http://cvs.linuxcnc.org/cgi-bin/cvsweb.cgi/~checkout~/emc2/configs/plasma-thc/README?rev=1.2;content-type=text%2Fplain](http://cvs.linuxcnc.org/cgi-bin/cvsweb.cgi/~checkout~/emc2/configs/plasma-thc/README?rev=1.2;content-type=text%2Fplain)
<br>
<br> Here is a screenshot of the plasma-thc UI with all panels
<br>![Screenshot.png]({{ site.baseurl }}/images/Screenshot.png)
<br>
<br>
<pre>
This page is intended to help EMC users set up a Plasma Control system with Torch Height Control and Charge Pump (15khz).

At this time this config is still experimental so please be carefull and feel free to report any issues to Rugludallur on IRC or rugludallur@rugludallur.com.

The attached configs were made with a THC300 from Bob Campbell but is based mostly on documentation from CandCNC
and should work just fine on the THC1000 from CandCNC.
CandCNC also offers the possibility of controlling the voltage settings from software and it might be worth adding that functionality to the configuration.

The configs assume that Parallel Port 1 is connected to a breakout/combo board from Bob Cambell but Parallel Port 2 to the THC300/THC1000.
Note that this configuration has 4 axis configured, X,Y,Z,A where A is the second motor on the Y axis and is slaved to the Y axis.

The configuration assumes that Z axis is homed to TOP as is tradition with Z axis and that a Torch Float switch is connected via the THC300,
please note that the Float switch should not be confused/joined with the Z axis home/limit switch.

It is highly recomended to have an inductive or capacative NPN or PNP float switch.
</pre>
Here is a list of the parallel pins that are used:<br>

Pin 08 - Dir signal for Z axis<br>
Pin 09 - Dir signal for A axis (reversed from Pin 7)<br>
Pin 10 - External Estop<br>
Pin 11 - Limit/home switch for X axis<br>
Pin 12 - Limit/home switch for Y axis<br>
Pin 13 - Limit/home switch for Z axis<br>
Pin 15 - Limit/home Switch for A axis<br>
Pin 17 - Charge Pump 15Khz out<br>
<br>
Port2:<br>
Pin 01 - Spindle ON (Torch ON)<br>
Pin 11 - Move Z axis DOWN<br>
Pin 12 - Move Z axis UP<br>
Pin 15 - Arc OK signal<br>
Pin 13 - Torch Float Switch (contact switch)<br>
Pin 17 - Charge Pump 15Khz out<br>
<br>
The logic is implemented in HAL and Classicladder, this Kivio document shows the HAL in a flowchart but the Classicladder should explain itself, provided are images of both and links to the original documents which you can update with any changes.<br>
<br>
![Dallur_thc.png]({{ site.baseurl }}/images/Dallur_thc.png)<br>
![dallur-classicladder.png]({{ site.baseurl }}/images/dallur-classicladder.png)<br>
upload:Dallur_thc_design.flw<br>
![Dallur_vcp.png]({{ site.baseurl }}/images/Dallur_vcp.png)<br>
<br>
Here are the configuration files, these are still experimental.<br>
<br>
upload:dallur-classicladder.hal<br>
upload:dallur-advanced.ini<br>
upload:dallur-core_stepper.hal<br>
upload:dallur-advanced.clp<br>
upload:dallur-advanced.hal<br>
upload:dallur-advanced.vcp<br>
upload:dallur-halvcp.hal<br>

Here is the sofware design document:<br>
<br>
upload:dallur-thc-design.txt<br>

## More Information

For more info on the modules used see:<br>
HALUI  [halui](halui.html)<br>
HALVCP [M5i20_Halvcp_Test_Panel](M5i20_Halvcp_Test_Panel.html)<br>
EMC2 [ClassicLadder<br>](ClassicLadder<br>.html)
Original Classicladder [http://membres.lycos.fr/mavati/classicladder/<br>](http://membres.lycos.fr/mavati/classicladder/<br>)
New Plasma Design [http://dallur.com/fileadmin/user_upload/NewPlasmaDesign.odg](http://dallur.com/fileadmin/user_upload/NewPlasmaDesign.odg)



upload:THC.pdf
upload:THCr.pdf
