02JAN2013
happy new year!
<pre>
An irc user asked if Linuxcnc could handle XYZ with a C axis ( turns around Z )
[IchGuckLive](IchGuckLive.html) built a set of config files modified from the sim axis 9  config

They can be placed in a new folder inside your 'configs' directory in your Linuxcnc directory

name the directory as you like, it was 'ravenrock' ( the irc user that began the enquiry )

heres the files
</pre>
upload:axis_manualtoolchange.hal
<br>
upload:core_sim9.hal
<br>
upload:dump.rdb
<br>
upload:locking_indexer.hal
<br>
upload:ravenrockCXYZ.ini
<br>
upload:README
<br>
upload:sim_spindle_encoder.hal
<br>
upload:simulated_home.hal
<br>
upload:standard_pinout.hal
<br>
upload:stepper.tbl
<br>
upload:stepper.var
<br>
upload:stepper_xyza.hal
<br>
upload:stepper_xyzc.hal
<br>
upload:catskin2.ngc
<br>

<pre>
[IchGuchLive](IchGuchLive.html) sent a terrific Venus,ngc,
as in [DeMilo/WingedVictory/...](DeMilo/WingedVictory/....html)  but its too big for wiki
with its vertical tool orientation, it would not cut well
but it should extrude nicely :)

so I included very lame 'catskin2.ngc'
it cuts a circle 2 ways, once interpolated(XY), once fed(C) 

the trick is in specifying the GEOMETRY and AXIS statements

the standard supplied file 'stepper_xyza.hal' >was< left out, 
just a simplification while [IchGuchLive](IchGuchLive.html) prooved the idea.

I've included a new 'stpgen_xyzc.hal
there are no changes to core_sim9.hal
but there are a few notes ( this local copy will be used )

To understand it more you shoud look at other configs to see the differences
There are many place where tiny changes are needed, 
esp. when combining the supplied core_sim9 and the normal stepper_xyza.hal ( as a template )

( these 2 files dont play nice, 
  each tries to loadrt and addf and net things the other also does :p )
</pre>
![xyzc-catskin2.png]({{ site.baseurl }}/images/xyzc-catskin2.png)

it is like a troyke on a bridgeport
<br>
unforch i recalled using a compound troyke ( XY C UV ) cutting mold pockets :(
