## Step 1 Identify your joypad
In a terminal window type:

<b>less /proc/bus/input/devices </b>

The output will look something like this:

    I: Bus=0003 Vendor=046d Product=c216 Version=0300
    N: Name="Logitech Logitech Dual Action"
    P: Phys=usb-0000:00:03.2-2/input0
    S: Sysfs=/class/input/input3
    H: Handlers=event3 js0
    B: EV=b
    B: KEY=fff 0 0 0 0 0 0 0 0 0
    B: ABS=30027

Don't proceed until you identify your joypad! You need to find a unique pattern in the output fields to specify your device. In my case I chose "Dual". See the <b>Input Specification</b> section of [http://linuxcnc.org/docs/html/man/man1/hal_input.1.html](http://linuxcnc.org/docs/html/man/man1/hal_input.1.html) for details.

## Step 2 Check what's available on your joypad.
In a terminal window type:

  <b>$ halrun </b>

Now, after you've plugged your joypad, load the hal_input component with the correct input specification from step 1.

  halcmd: <b>loadusr -W hal_input -KRAL Dual</b>

Now we load one halmeter to check the axes values:
  
  halcmd: <b>loadusr halmeter</b>

the little halmeter window should open, click on select and you will see all pins created by hal_input:

  ![select.png]({{ site.baseurl }}/images/select.png)

select the position of the desired joystick axis, and click on the position; now you should see the little halmeter window showing the position value for that axis:

  ![meter.png]({{ site.baseurl }}/images/meter.png)

If it is 0 and you are not moving the joypad, everything is fine. Try to move your joypad in order to see which is the axis.0
You can check all other axes if you want, however if the first outputs the right values, others should do the same. 






