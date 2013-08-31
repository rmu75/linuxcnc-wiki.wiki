# Tutorial on installing a remote pendent on linuxCNC using [qjoypad](http://qjoypad.sourceforge.net/)

Summary: qjoypad is a utility that takes joypad button and joystick movements and turns them into keyboard strokes. These keyboard commands can be used to control linuxCNC. This tutorial shows how to install and configure qjoypad for linuxCNC.

# installing qjoypad

qjoystick can be installed either by building the source code, or by downloading a binary file. The binary can be downloaded [here](http://archive.getdeb.net/ubuntu/pool/games/q/qjoypad/qjoypad_4.1.0-1~getdeb1_i386.deb) however qjoypad has several dependencies that must be installed as well, so adding a repository and using apt-get is recommended. 

#Install the repository GPG key:<br> <tt>wget -q -O- [http://archive.getdeb.net/getdeb-archive.key](http://archive.getdeb.net/getdeb-archive.key) | sudo apt-key add - </tt>
#Add the following line to /etc/apt/sources.list by typing:
##<tt>sudo gedit /etc/apt/sources.list</tt>
##then add the following line to the file:<br> <tt>deb [http://archive.getdeb.net/ubuntu/](http://archive.getdeb.net/ubuntu/) lucid-getdeb games</tt>
##save the file.
#Update the package index:<br> <tt>sudo apt-get update</tt>
#Install qjoypad deb package:<br> <tt>sudo apt-get install qjoypad joystick</tt>

The final command installs qjoystick and the joystick kernel module, a required dependency which does not get installed by default.

# Configuring qjoypad
This video provides most of the information on configuring qjoypad provided below.
[LinuxCNC with USB controller](http://www.youtube.com/watch?v=rZxxy6C0ErE)

Now you have qjoypad installed, start it either by typing <tt>qjoypad</tt> or by running it from the applications menu. Now plug in your joypad. Right click on the joypad icon in the system tray, a menu will appear. From that menu click update joystick devices. <b>NOTE:</b> your computer might need to be restarted before this will work. Now left click on the system tray icon. It should open a window like this:

[http://wiki.linuxcnc.org/uploads/QJoyPad_4.1.png](http://wiki.linuxcnc.org/uploads/QJoyPad_4.1.png)

Click on the quick set button. The menus should guide you through configuration.

[http://wiki.linuxcnc.org/uploads/Set_Joystick.png](http://wiki.linuxcnc.org/uploads/Set_Joystick.png)
[http://wiki.linuxcnc.org/uploads/Choose_a_key.png](http://wiki.linuxcnc.org/uploads/Choose_a_key.png)

When you are done save by clicking the update button and typing in a name. 

[http://wiki.linuxcnc.org/uploads/Name_new_layout.png](http://wiki.linuxcnc.org/uploads/Name_new_layout.png)

It is recommended that you go back and change the threshold values for the joysticks (axis) on the controller so they aren't as sensitive.

# AXIS command keys

[AXIS Keyboard Shortcuts](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Keyboard_Shortcuts)

note that qjoypad will not use multiple key shortcuts (uppercase shortcuts included) to get around this a button must be set to SHIFT, another to CTL, ETC

This tutorial is in large part based off of this video which provides most of the information on configuring qjoypad.
[LinuxCNC with USB controller](http://www.youtube.com/watch?v=rZxxy6C0ErE)
