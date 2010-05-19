## hal_joystick has been depreciated from EMC 2.4

<b>How to write a new hal component </b>

If you don't like the encoder-decoder method because you think it is a too complicated way to do a simple task, here you find instructions on how to create a new hal component that directly perform the task.
New EMC2.1 provides a very useful tool called <i>comp</i>. You can read about it in the [Hal manual](http://linuxcnc.org/docs/HAL_Documentation.pdf).
Thank to comp you can create new hal components in a very simply and quickly way.

We need a component that convert a float value (joypad axis) in an integer counter (jog counts). So if we move our joypad and keep it in place so that, for example, the output is 0.03, our component has to update the counter increasing it. We also want the component to increase or decrease the counter with a speed proportional to the joypad axis value. So the machine movements will be proportional to the joypad movements.

The code to do that is very simply, you can download the source [here](http://wiki.linuxcnc.org/uploads/joycounts.comp).
Let's explain it:

  01: <b>component joycounts;</b>
  02: <b>pin in float axisvalue;</b>
  03: <b>pin out s32 counts;</b>
  04: <b>param rw float scale=10;</b>
  05: <b>param r float fcounts=0;</b>
  06: <b>function updatecounts fp;</b>
  07: <b>;;</b>

the first 6 line are the real time component definitions. Name, pins, parameters and functions. Our component joycounts will have two pins, a float input pin (for the joypad axis value) and a signed integer output (for the jog-counts). Also it will have a scale parameter (default value 10) and the read only parameter fcounts that will serve in the next code as a float point counter. The component will have only one function to update the counter.

  08: <b>#include <rtapi_math.h></b>
  09: <b>FUNCTION(updatecounts){</b>
  10: <b>     fcounts=fcounts+scale*axisvalue;</b>
  11:	<b>   counts=floor(fcounts);</b>
  12:	<b>}</b>
Math functions are required because we will use the <i>floor</i> function.
Every cycle of the thread wich the updatecounts function is attached to, the float point counter will be updated adding the value read from the axisvalue pin scaled using the scale parameter. But we need an integer counter to send its value to axis jog-counts pin. So we will give the floor value of fcounts to the counts integer pin. That's all.

To compile and install the component, just place it for example in your home folder, open a terminal and type:

  <b>$ sudo comp --install joycounts.comp</b>

Now you can load the component when you need it. Note: In order to compile comp modules you must install the packages emc2-dev and build-essential.

Let's examine now the hal file that uses this new component:

First load three joycounts components for X Y and Z:

  <b>loadrt joycounts count=3</b>

Link the joypad axis pins to the joycounts input pins:

  <b>net velX joypad.axis.0 => joycounts.0.axisvalue</b>
  <b>net velY joypad.axis.1 => joycounts.1.axisvalue</b>
  <b>net velZ joypad.axis.3 => joycounts.2.axisvalue</b>

Link the joycounts output to the axis jog-counts pin for X Y Z:

  <b>net countX joycounts.0.counts => axis.0.jog-counts</b>
  <b>net countY joycounts.1.counts => axis.1.jog-counts</b>
  <b>net countZ joycounts.2.counts => axis.2.jog-counts</b>

Enable jog for X Y and Z:

  <b>setp axis.0.jog-enable TRUE</b>
  <b>setp axis.1.jog-enable TRUE</b>
  <b>setp axis.2.jog-enable TRUE</b>

Set the scale value of the joycounts component for X Y and Z (a negative value will invert the axis direction):

  <b>setp joycounts.0.scale 0.2</b>
  <b>setp joycounts.1.scale -0.2</b>
  <b>setp joycounts.2.scale 0.2</b>

Attach realtime functions to threads:

  <b>addf joycounts.0.updatecounts servo-thread</b>
  <b>addf joycounts.1.updatecounts servo-thread</b>
  <b>addf joycounts.2.updatecounts servo-thread</b>

Now you can use this hal file to jog with your joypad. 
The complete hal file that uses the joycounts (includes the buttons functions) is downloadable [here](http://wiki.linuxcnc.org/uploads/joypadcomp.hal) 

Note added by Patrick Robin on Feb 9 2009: On my system, I had to add a line after the loadrt command in the file linked above to make it work. It now looks like this at the beginning of the file:

loadusr hal_joystick -d /dev/input/js0 -p joypad <br>
loadusr -w sleep 3 <br>
loadrt joycounts count=3 <br>

This avoids a race condition were axis.0 is not yet available for commands that come after



[BACK](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?Using_A_Joypad_To_Move_Your_CNC_Machine)

