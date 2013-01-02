02JAN2013
happy new year!

An irc user asked if Linuxcnc could handle XYZ with a C axis ( turns around Z )
[IchGuckLive](IchGuckLive.html) built a set of config files modified from the sim axis 9  config
here's teh files

They can be placed in a new folder inside your 'configs' directory in your Linuxcnc directory

name the directory as you like, it was 'ravenrock' ( the irc user that began the enquiry )

heres the files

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
<pre>
i'm not sure [IchGuchLive](IchGuchLive.html) wanted his Venus.ngc public, i think the rest is ok (or redundant )

the trick is in specifying the GEOMETRY and AXIS statements
the standard supplied file 'stepper_xyza.hal' >was< left out, just a simplification while [IchGuchLive](IchGuchLive.html) prooved the idea.
I've included a new 'stpgen_xyzc.hal and it is asked for by the new ravenrockCXYZ.ini
and
required a new core_sim9.hal ( or some other mods left up to gurus )
it now opens and jogs and seems a complete 4 axis suite TBD :)

i have to dload each and try it fresh (lest i've got some edits not seen in the wiki list )

</pre>
