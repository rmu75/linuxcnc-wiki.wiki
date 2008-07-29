<toc>
----
## # Things I would like to do

### # Implement an interface to machines not requiring realtime capabilities
## # Todo

* Where do I add hooks to motion and io modules the easiest way?
* How do I sync time between EMC2 and user-space driver controlling external machine
## # Random notes

* Named pipes is probably the easiest interface to a user-space driver for now

### # Adding true milling visualization capability to [AXIS](http://linuxcnc.org/docs/html/gui_axis.html)
## # What is this?
[AXIS](http://linuxcnc.org/docs/html/gui_axis.html) is a GUI frontend to EMC2. 
Currently [AXIS](http://linuxcnc.org/docs/html/gui_axis.html) only displays the path as a line. It would be nice to have it show the actual milled object instead. For 3D milling (i.e. with no angular movement of the spindle or object) this is relatively easy for smaller objects with limited accuracy as it can be done by a 2D set of "rods" which are then shortened based on the traversed path (20 um accuracy on a 100 mm x 100 mm x 100 mm object would take up ~50 MB memory which is not a problem on a modern PC; larger object however drastically increases memory consumption). However in 6D (i.e. with angular movement of the spindle/object) this brute-force approach is way to memory consumption.
==== # Todo ===

* It seems that AXIS is currently polling the EMC2 subsystems for current position (verify that this is correct!); this however means that the visualization accuracy is limited no matter what kind of cool interface AXIS will be extended with. Thus somehow the actual traversed path will need to be accessed by AXIS. How to do?
* A brute-force approach for this task would be to use [GTS](http://gts.sourceforge.net/) to compute an internal representation of the milled surface by using binary subtraction of the tool wrt. the object. The performance will however need to be assessed.
* Visualization of the surface using openGL will hopefully not be a problem, although some housekeeping will need to performed in order to avoid all details/triangles to be shown at each redraw

### # Document/understand the main dataflows and data structures used in EMC2
I only use simulated EMC2 (as I don't need the realtime stuff myself) so the following is only applicable to this; however the main dataflows for non-simulated runs should be similar I guess. EMC2 is compiled in simulated mode by using the command-line argument <tt>--enable-simulator</tt> during the configure step as described in [Installing EMC from source](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?Installing_EMC2#On_Ubuntu_6_06_or_8_04_from_source).
## # Todo
In no particular order:

* How is motion.c simulated (and where)?
* * Partial answer from IRC: It's done pretty much like in RT, there is a HAL thread (that runs like a pthread iirc) and there are functions added to that thread, the functions get executed in order so you would have to add your function to that thread, I'd suggest you start reading the HAL docs first
## # Random notes

* The user-space "trajectory planner" (actually just the output of the canonical functions) stops interpreting when the RT motion.c buffer gets full, xxx link to source
* motion.c takes care of actual trajectory computation, according to IRC chat (21/7-2008, emc-devel), xxx link to source
* emc typically uses two RT threads, servo and base, according to IRC chat (20/7-2008, emc), xxx link to source
* Shared memory I/F (which is one struct, no queue) is only used to transfer low-rate (<< servorate) data to motion.c; motion.c queues the commands in internal buffer (xxx link to source), which is currently 2000 structs long according to <tt>emc/motion/emcmotcfg.h:#define DEFAULT_TC_QUEUE_SIZE 2000</tt>
* Links from IRC chat from jepler to be tested:
* * [http://emergent.unpy.net/files/sandbox/positionlog.hal](http://emergent.unpy.net/files/sandbox/positionlog.hal) :
* * <tt>loadrt sampler depth=1000 cfg=fff<br>net Xpos => sampler.0.pin.0<br>net Ypos => sampler.0.pin.1 <br>net Zpos => sampler.0.pin.2 <br><br>addf sampler.0 servo-thread</tt>
* * [http://emergent.unpy.net/files/sandbox/positionlog-ini.patch](http://emergent.unpy.net/files/sandbox/positionlog-ini.patch) :
* * <tt>--- axis.ini    21 Oct 2007 02:40:30 -0000      1.35<br>+++ axis.ini    21 Jul 2008 13:36:20 -0000<br>@@ -113,6 +113,7 @@ <br> HALFILE =                    core_sim.hal<br> HALFILE =                   axis_manualtoolchange.hal<br> HALFILE = simulated_home.hal<br>+HALFILE = positionlog.hal<br> #HALFILE = gamepad.hal<br>  # list of halcmd commands to execute<br></tt>
* * [http://emergent.unpy.net/files/sandbox/timer_control.patch](http://emergent.unpy.net/files/sandbox/timer_control.patch)
* Other stuff:
<tt>
from emctaskmain.cc:
emcTaskPlanRead() (emctask.cc) makes the RS274 interpreter read the next line in the gcode file

emcStatus->task.readLine is updated with line number as well as interp_list

emcTaskPlanCommand() is called, however this seems to do almost nothing

emcTaskPlanExecute() (emctask.cc) is then called, which in turn calls Interp.execute() however I have no idea what this does; does not really seems to do much although the description states that machininng functions are actually called...

emc_nml.hh:
EMC_TRAJ_STAT
  [EmcPose](EmcPose.html) position
  [EmcPose](EmcPose.html) actualPosition

EMC_MOTION_STAT
  EMC_TRAJ_STAT traj

EMC_STAT
  EMS_TAK_STAT task
  EMC_MOTION_STAT motion
  EMC_IO_STAT io

emctasmain.cc:
  EMC_STAT *emcStatus 

struct [EmcPose](EmcPose.html)
  [PmCartesian](PmCartesian.html) tran
  double a, b, c
  double u, v, w

struct [PmCartesian](PmCartesian.html)
  double x, y, z

taskintf.cc
  emcmot_status_t emcmotStatus

--enable-simulator:
    SIMULATOR=yes
    RTS=simulator
    BUILD_SYS=sim
</tt>
## # Related links
Note that some of these are rather old, but they are still useful. Some of the file locations are not correct though; but using <tt>find</tt> on linux is easy...

* [Short source code description](http://linuxcnc.org/handbook/part3/sourcefiles.html)
* [Installing EMC from source](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?Installing_EMC2#On_Ubuntu_6_06_or_8_04_from_source)
* [EMC components](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?EMC_Components) Nice short description of main EMC components. 
* [Stand-alone interpreter difficulties](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?StandAloneInterpreter)
* [Exact stop trajectory controller notes](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?Simple_Tp_Notes)
* [Custom NML messages](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?CustomNMLMessage) Not really useful on it's own, but may be in the future when I know more about EMC
* [Command chain](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?CommandChain)
* [Cubic interpolation](http://linuxcnc.org/handbook/part3/interpolation.html) Also describes overall processing wrt. to the interpolation
* [Adding motion command](http://linuxcnc.org/handbook/part3/motion.html) Describes some of the dataflow
* [EMC doxygen generated source](http://linuxcnc.org/handbook/fileref/emc/index.html)
You may have noticed that I havn't referenced [Developers manual](http://www.linuxcnc.org/docs/devel/EMC2_Developer_Manual.pdf); for me it was impossible to use this to get started doing some programming on EMC...


### # Other stuff...

* Ellipse implementation could be interesting (although probably not really useful)
* Time-optimal realtime feedrate computations, see e.g.
* * [https://www.uwspace.uwaterloo.ca/bitstream/10012/3770/1/Thesis_Master_UWmargins06.pdf](https://www.uwspace.uwaterloo.ca/bitstream/10012/3770/1/Thesis_Master_UWmargins06.pdf)
* * or "Algorithms for timeoptimal control of CNC machines along curved tool paths" by Sebastian D. Timar*, Rida T. Farouki, Tait S. Smith, Casey L. Boyadjieff


## # Personal motivation
I currently have a crude interface running for a homebuilt Hexapod. I would like to use EMC2 for controlling it, due to its G-code interpreter and nice GUI. However I have no need for hard realtime control; all servos are controlled by specialized electronics which only needs an EIA-422-B (formerly known as RS-422) interface to a PC. All error checking and safety critical parts are thus completely separated from the PC (which I personally see as a plus given the overly complex nature of modern PCs). 

## # Contributed stuff
Currently I have only made a few minor changes to the wiki; hopefully this will change in the future... :-)

## # Other links
[Wiki help](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?BasicSteps)
