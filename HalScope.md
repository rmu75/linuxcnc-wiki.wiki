## Ideas for improving halscope
The following are ideas mentioned in an IRC discussion on 20060504:

* In the GUI:
* * "XY" functionality: instead of plotting ''signal'' vs ''time'', plot ''signal1'' vs ''signal2''
* * Allow graphing functions of signals: e.g., ''sqrt(dx*dx + dy*dy + dz*dz)'' to show velocity in 3-space
* * Allow computing derivatives and integrals in the GUI rather than by using blocks components
* In the realtime module:
* * Allow more complex triggering modes: ''derivative(signal)'', ''signal1-signal2'', glitch detection, pulse width, etc
* In both:
* * roll mode - scope aquires data continously and displays it, like a stripchart.  When triggered it finishes acquiring and displays as normal
## Otherwise Undocumented Information
One can invoke halscope at a command line
<html><table style="border:1px solid black; background-color:#ccddff; padding:5px;"><tr><td>
<pre>halscope</pre></td></tr></table></html>
Which will return an error if it doesn't find a running HAL configuration. If you have <nowiki>LinuxCNC</nowiki> or an HAL application running, halscope will come up and be ready to use.

Invoking halscope with -h at a command line
<html><table style="border:1px solid black; background-color:#ccddff; padding:5px;"><tr><td>
<pre>halscope -h
Usage:
  halscope [-h] [-i infile] [-o outfile] [num_samples]
</pre></td></tr></table></html>

-i with a file name appended starts halscope and configures it using the named file. Without -i, halscope tries to load autosave.halscope . Normally one would invoke halscope and connect signals, set signal levels, positions, trigger level and such. If you plan on using the setup again, select File then Save Configuration and give your file a name. When halscope quits it also automatically saves the active configuration in autosave.halscope, so alternatively, you could copy the autosave.halscope file and rename the copy. Beware, the autosave.halscope file gets saved on every program exit, so don't use the autosave.halscope file to reuse a configuration you want to hold on to. 

Another option, and maybe preferred, is to invoke halscope with the -o option which saves a configuration file to the file name after the -o .
<html><table style="border:1px solid black; background-color:#ccddff; padding:5px;"><tr><td>
<pre>halscope -o encoder_debugging.halscope</pre></td></tr></table></html>

The last halscope option is an entry to change the number of samples captured, but this is covered in the Advanced HAL Tutorial documentation.
