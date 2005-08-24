## Compiling EMC2 from the CVS


If the CVS doesn't compile right off the bat, make sure that you have all the necessary -devel packages:<br>
(This is not a complete list yet, but it's a starting point.)<br>
glibc-devel, libstdc++-devel, tcl-devel, tk-devel, gtk+-devel, 


> What do I need to add to the BDI-4.20 in order to<br>
> use halmeter and halscope? 

You need to have the gtk development package installed.

    sudo apt-get update
    sudo apt-get install libgtk1.2-dev

Then run emc2's ./configure again.  The output from configure includes a line like:

    "checking for GTK version... none"
or
    "checking for GTK version... 1.2"

If it says none, you don't have the neccessary packages installed, so all GTK related stuff (only halmeter and halscope so far) will be skipped. Once the GTK dev package is installed, you'll get "1.2" or maybe "2.x", and the GTK stuff will compile.



