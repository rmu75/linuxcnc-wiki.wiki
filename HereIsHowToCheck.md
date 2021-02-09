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

Now we load halmeter to check the axes values:
  
  halcmd: <b>loadusr halmeter</b>

The "Select Item To Probe" window should open and you will see all pins created by hal_input:

  ![select.png]({{ site.baseurl }}/images/select.png)

Select the position pin of the desired joystick axis, the little Halmeter window will show the position value for that axis as you move the joystick.

  ![meter.png]({{ site.baseurl }}/images/meter.png)

Try to move your joypad in order to see which is the axis.0
You can check all other axes and buttons if you want. 






