When a header file is removed, the dependency information in depends/ will still refer to it after the update.  This will lead to the message
<tt>make: Failed to remake makefile `Makefile'.</tt>.  The file that causes this error will be shown when invoking <tt>make --debug=m,b</tt>, as shown in the following transcript:
<pre>$ make --debug=b,m
GNU Make 3.81beta4
Copyright (C) 2003  Free Software Foundation, Inc.
This is free software; see the source for copying conditions.
There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.

This program built for i486-pc-linux-gnu
Reading makefiles...
Updating makefiles....
    File `/home/jepler/emc2/src/emc/kinematics/mmxavg.h' does not exist.
   Must remake target `/home/jepler/emc2/src/emc/kinematics/mmxavg.h'.
   Failed to remake target file `/home/jepler/emc2/src/emc/kinematics/mmxavg.h'.
    File `emc/kinematics/mmxavg.h' does not exist.
   Must remake target `emc/kinematics/mmxavg.h'.
   Failed to remake target file `emc/kinematics/mmxavg.h'.
  File `emc/Submakefile' does not exist.
make: Failed to remake makefile `Makefile'.
</pre>
