## HAL
![crapahalic-cropped.png]({{ site.baseurl }}/images/crapahalic-cropped.png)
<br>(picture of the [Crapahalic](Crapahalic.html) gui)
----
<br>

HAL stands for Hardware Abstraction Layer and provides a quick and simple way to change pinouts in software and perform basic (and not so basic) "glue logic" functions in [RealTime.](RealTime..html) HAL was designed for the engineer performing basic machine calibration and the system integrator connecting various inputs and outputs such as switches, encoders, servos, and safety checks. 

Begin by reading the "Hal for Integrators" document at [http://www.linuxcnc.org/docs/HAL_User_Manual.pdf](http://www.linuxcnc.org/docs/HAL_User_Manual.pdf)


There is also a configuration assistant that you can start with.  It's name is halconfig.tcl and it can be run by issuing the command
<pre> tcl/bin/halconfig.tcl </pre>
from your emc2 directory, or by selecting "halconfig" from the menu in your graphical interface, for example AXIS.

Read more about [halconfig](halconfig.html) if you like.

Then proceed to more advanced topics such as:

* [Tuning_EMC2/HAL_PID_Loops](Tuning_EMC2/HAL_PID_Loops.html) for servo motors
* [Sample_HAL_And_ClassicLadder](Sample_HAL_And_ClassicLadder.html)
* "[SampleParport](SampleParport.html)" - adding an axis to an existing configuration
* [HalScope](HalScope.html) a software oscilloscope
* [Halui](Halui.html) software switches and readouts
* [Stepgen](Stepgen.html) module for controlling motors via a parallel port 
* [Torch Height Control](Torch_Height_Control.html) for plasma cutters
* [SpindleSynchronizedMotion](SpindleSynchronizedMotion.html) for lathe threading
