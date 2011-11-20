Gladevcp is a GUI component for EMC2.

## EMC2 version dependencies:

* It is available in the  <b>v2.5_branch </b> and  <b>master </b> branches of EMC2.

* It is <b>not available in the v2.4 </b>series of EMC2.

## Platform dependencies:

* <b>to edit </b> gladevcp panels, you must have the <b>minium Glade version 3.6.7 </b> installed which is default on a <b>10.04 </b>-based platform, but which is <b> not available on 8.04</b>.
* to install glade, run 'sudo apt-get install glade' .
* hence, <b>to both edit and run</b> gladevcp panels, you must be running on a <b>10.04 </b>-based platform.
* <b>you can run gladevcp panels on an 8.04 platform, but you will not be able to edit them</b>. You need to edit them on 10.04, and save the files in <b>libglade format</b>, and with <b>gtk catalog version 2.12</b> (see glade preferences tab). Then transfer them to the 8.04 platform.
* Not all gladevcp widgets are available on 8.04.

To edit gladevcp panels, the minimum required Glade version 3.6.7.

## If you are building from source / git
the package dependenices will <b>not be automatically installed</b>. To do so:

    $ apt-get install python-gnome2 python-glade2 python-numpy python-numpy python-imaging  python-imaging-tk python-xlib python-gtkglext1 python-configobj gtksourceview2 glade

## All up-to-date documentation is now in [http://www.linuxcnc.org/docs/2.5/html/gui/gladevcp.html](http://www.linuxcnc.org/docs/2.5/html/gui/gladevcp.html)

The original wiki pages have been deleted since they caused too much confusion.
