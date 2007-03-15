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
To cause 'make' to proceed, you can tell it that the file exists and is older than any other file: <tt>make -o emc/kinematics/mmxavg.h</tt>.  Assuming the references to this file were only in old dependency information, this will allow the build to proceed and will also replace the outdated dependency information.  If that doesn't work, the next things to try are <tt>rm -rf depends</tt> to get rid of all cached dependency information, or <tt>make clean</tt> to get rid of all targets, object files, and dependency information.
