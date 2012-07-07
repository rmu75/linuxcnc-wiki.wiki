## hal_joystick has been depreciated from EMC 2.4

First open a terminal.
Type:

  <b>$ halrun </b>

now, after you've plugged your joypad, load the hal_joystick component (I will assume that the address of your joypad is /dev/input/js0, the default if you have only one joypad attached):

  halcmd: <b>loadusr hal_joystick -d /dev/input/js0 -p joypad</b>

now we load one halmeter to check the axes values:
  
  halcmd: <b>loadusr halmeter</b>

the little halmeter window should open, click on select and you will see all pins created by hal_joystick:

  ![select.jpg]({{ site.baseurl }}/images/select.jpg)

select the first axis, and click <i>apply</i>; now you should see the little halmeter window shoving the value for that axis:

  ![meter.jpg]({{ site.baseurl }}/images/meter.jpg)

If it is 0 and you are not moving the joypad, everything is fine. Try to move your joypad in order to see which is the axis.0
You can check all other axes if ou want, however if the first outputs the right values, others should do the same. If things are not that good, you could try to calibrate your joypad using <i>jscal</i> (install the package <i>joystick</i> from synaptic)

[BACK](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Using_A_Joypad_To_Move_Your_CNC_Machine)




