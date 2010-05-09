'''The following instructions only apply to Ubuntu 8.04 "Hardy Heron".  emc 2.4.0 is not available for older releases of Ubuntu.'''

Because there are several minor incompatabilities between 2.3.5 and 2.4.x, your
existing install will not automatically be updated to 2.4.x.  If you want to
run 2.4.x, change to the emc-2.4 repository by following these
instructions:           

run <HTML>System/Administration/Synaptic Package Manager</HTML>

go to <HTML>Settings/Repositories</HTML> 
                        
In the list of Third-Party software there should be at least two lines
for linuxcnc.org.

For each of them:       

* Select the line and click Edit
* on the Components line, change emc2.3 to emc2.4
* Click OK              

Close the "Software Preferences" window                 

Click "Reload" as instructed
                                                        
Click "Mark All Upgrades"
                        
If you use a mesa card, find the proper hostmot2-firmware package for your card and mark it for installation.
Hint: do a search for "hostmot2-firmware in the synaptic package manager.
                                                        
Click "Apply"           

'''Once you have done the upgrade, update any custom configurations by following these instructions: [UPDATING](UPDATING.html)'''

As future 2.4.x versions become available, the ubuntu package manager will prompt you to install them as updates.

## Returning to emc 2.3.5
If you discover problems with this release, you can return to the old stable release, 2.3.5.  (Please also let us know about the problem you encountered, so we can fix it!)

To return to emc 2.3.5, go back to the Software Sources window, change emc2.4
back to emc2.3.  "Reload".  Find emc2 in the package list.  Select "Force
Version" in the menu.  Choose "1:2.3.5".  If you have emc2-dev installed,
select it and Force Version for it too.  Choose "Apply".
