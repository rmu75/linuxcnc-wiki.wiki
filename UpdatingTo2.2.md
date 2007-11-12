Because (minor) changes to configuration files are needed, your
existing install will not automatically be updated to 2.2.  If you want
to run 2.2, you will have to change to the EMC 2.2 repository by
following these instructions:

Open the terminal window.  Enter the following commands:
    sudo gpg --keyserver pgpkeys.mit.edu --recv-key 96935D7D
    sudo gpg -a --export 96935D7D | apt-key add -      
Enter the password where prompted in order to
run the administrative commands.  If you don't perform this
step, you will get a warning about "unauthenticated software" when
installing bugfix releases.

run <HTML>System/Administration/Synaptic Package Manager</HTML>

go to <HTML>Settings/Repositories</HTML>

In the list of Channels are two lines
for linuxcnc.org. (If there are no entries for linuxcnc.org see [Repository_Updating](Repository_Updating.html))

For each of them:

* Select the line and click Edit
* on the Components line, change emc2 or emc2.1 to emc2.2
* Click OK

Close the "Software Preferences" window

Click "Reload" as instructed

Click "Mark All Upgrades"

Click "Apply"

'''Once you have done the upgrade, you will need to update any custom configurations by following these instructions: [UPDATING](UPDATING.html)'''


