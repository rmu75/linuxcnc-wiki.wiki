pncconf is a graphical configuration program based from Jeff's excellent program stepconf, for use with servo / hardware stepper systems.<br>
Pncconf is a work in progress. Alpha srage<br>
Right now it supports the Mesa 5i20,5i22,5i23,7i43 3x20 cards with a few different firmware each.<br>
I would hope to add other hardware cards/systems in the future (eg ppmc) <br>
It also supports I/O on max 3 parports, though you can't directly control an axis using the parport (it's for I/O like coolant etc)<br>
I've done some testing and would love to hear about anybody with real hardware to try<br>
if you wish to try it open a terminal, then type 'pncconf'<br>
comments/feedback welcome: Chris Morley on the emc-developers list or leave a message on emc or cnczone forum<br>
<toc><br><br>

== # Highlights: ==<br>
can choose different front ends (AXIS, Tkemc, Mini) though TKemc and Mini seem not to be suited for lathes (or I don't know how to make them suited)<br>
uses hostmot2 for the Mesa boards so is very flexible. <br>
You can choose which pins are general purpose I/O (GPIO) and whether they are input, output, or open drain output.<br>
supports pwm and pdm<br>
users can write custom signal names for components / GPIO to aid in using custom HAL files.<br>
has a built in pyvcp test panel for Mesa and parport to aid checking connections. <br>
test panel to aid in PID tuning (incomplete)<br>
test panel to aid in step tuning <br>
ability to add user picked extra HAL components to aid in using custom HAL file <br>
ability to add HALUI MDI commands.<br>
ability to add classicladder (same as stepconf)<br>
ability to add pyvcp panels (if not using AXIS will be stand alone panels one problem is the panel will cover the display or vice versa)<br>
supports compensation files (doesn't help to build them but will help to load them)<br>
supports a help button <br>
MPG jogging with multiple scaling and possibility to use one jogwheel with multiply axis. This is outside of GUI jogging<br>
supports PID controlled or stepper driven spindle (incomplete just started)
== # Conceptual Idea ==<br>
What was I thinking?<br>
I originally added a page to stepconf and wished to do more, but stepconf was built for a specific purpose and does it well. So why mess with it<br>
I wanted a way for new-to-EMC people who had servos to be able to configure a machine without having to learn everything about EMC, HAL, Pyvcp, etc all at once.<br>
One major difference between Mach and EMC2 is that EMC2 supports true closed loop - I think it needs a easier way to try it - I hope pncconf can help.<br>
I am new to python but found it fun to add the page to stepconf. Stepconf was familiar to people already and I think it can be done (or fun to try).<br>
Originally I was going to use the original mesa 5i20 driver but was convinced to try the hostmot2 (was the right idea)<br> 
When started using hostmot2 I pretty much had to add hardware stepping as hostmot2 supports this.<br>
I was also going to add the ability to use the parallel port for software encoder and software pwm but have decided to delay this indefinitely.<br>
I wanted it easier to add custom HAL files that could use the extra I / O of the mesa board while having pncconf reflect that fact - so user custom signal names were added<br>
being able to load extra components goes hand in hand with this so I am trying to come up with a practical way to do that too.<br>
I want it so ( 90 % of the cases) you will not have to hand edit the main, pncconf built, HAL file.<br>
I wanted to be able to select different font-ends ( AXIS / Tkemc, Mini) as some like one more then the other. This is tough as each supports different things and things differently<br>
I like this option a lot as with a simple click I can have EMC2 look entirely different!<br>

== # future ideas ==<br>
This assumes pncconf is useful / accepted<br>
I would like to make it easier to add joystick jogging -right now a user would have to do it entirely in a custom hal file<br>
I would like to add more axis - this is actually pretty easy<br>
I would like to support other I / O methods/cards<br>
I will support more Mesa cards/firmware as requested<br>
 
== # Using it to configure EMC2 ==<br>
So pncconf is far enough along that I have produced configs mostly for stepper systems<br>
=== # Load old config page ===<br>
Nothing different here from stepconf<br>
=== # Basic info page ===<br>
Here you can choose  one or two mesa board and up to 3 parallel ports for I / O<br>
The parallel ports can be specified as 'in' or 'out' which varies the amount of in or out pins avaliable.<br>
The limit and homing selections will change the available signal names <br>
if you checked mesa there will be quite a pause before the next page as the mesa info is set up-bit of a pain<br>
=== # Gui Configuration ===<br>
you can select different front-ends here from Axis,Tkemc and Mini<br>
each supports different things so what works with AXIS maynot with TKemc - more work needs to be done<br>
you can also select a pyvcp panel and if it is a stand alone panel it's initial screen position<br>
=== # Mesa setup page ===<br>
This is a busy page<br>
the configuration tab allows you to choose the board, firmware, number of components / gpio, frequency of pwm / pdm and the watchdog timeout<br>
pick the board you want to use then the firmware and you will see the component numbers change<br>
default is to have all the available components active. by choosing less of each component frees up gpio<br>
press 'accept component changes' to have the connector tabs reflect the changes<br>
any signalnames you had already pick will be lost unless the component is the same  as before the change<br>
Depending on the board chosen, the tabs will dim if not available.<br>
The connector tabs will display the signal names and the component type<br>
if the type is GPIO (general purpose Input / output) then you may choose between input,output,and opendrain<br>
if PWM GEN you may choose between pwm and pdm<br>
STEP GENs at the moment only support step and direction <br>
And ENCODERS only quadrature. You could change these options in a custom HAL file<br>
If you wish to connect a component to something in a custom HAL file write a unique signal name in the combo entry box<br>
certain components will add endings to your custom signal name, such as the encoder will add -position -count -velocity -index-enable and -reset<br>
=== # Mesa connector pages ===<br>
The available tabs are selected based on the mesa card type<br>
The available component types are based on the firmware/ component number selected on the setup page<br>
There are four major pintypes based on the components available:

* GPIO - general purpose input / output<br>
You can select the type in the pintype combobox<br>
This includes GPIOI - input, GPIOO - output, and GPIOD - open drain output<br>
The available signals will change if you switch between GPIOI and GPIOO/GPIOD.<br>

* ENCODER - a hardware base quadrature counter<br>
You select the A phase signal and the rest of the phases (B, I, and possibly M) are automatically included<br>

* STEPGEN - a hardware based step and direction generator<br>
Right now only step and direction stepgens are selectable (you could override that in a custom HAL file)<br>
You select the STEP signal and the direction and enable signals are automatically setup<br>

* PWMGEN - a hardware base pulse width (or density) modulation generator<br>
You can select PWM or PWD in the pintype combobox<br>
you select the PULSE signal and the direction and enable signals are automatically setup<br>
=== # Spindle Page ===<br>
The spindle page will only show if you choose a spindle signal.<br>
You can drive the spindle with a stepper motor, an analog controlled motor (with or without PID) or just a relay.<br>
You can also set up an encoder for PID / threading.<br>
 
== # Screenshots ==<br>
=== # Basic info page ===<br>

||This is the basic info for a machine <br>-similar to stepconf.<br>You can have two Mesa card now.<br>
The limit and home options change the signal names avalable in the parport and mesa pages ||![pncconf.basic2.png]({{ site.baseurl }}/images/pncconf.basic2.png) ||
=== # External Controls page ===<br>
||This is for external jogging / rapid controls and limit / homing switched. ||![pncconf.external.png]({{ site.baseurl }}/images/pncconf.external.png) ||
=== # GUI page ===<br>
||This is for loading different GUI frontends and setting defaults. Pyvcp panels are also selected here. ||![pncconf.gui.png]({{ site.baseurl }}/images/pncconf.gui.png) ||


=== # Motor Axis setup ===<br>
||This is the first of two pages to set up an axis<br>The stepper info is not available because a step generator was not selected for the X axis<br>The open loop test is for running the motor without PID control (just fwd, rev, speed) and observing the encoder count direction. It's important to have the motor and encoder direction right or a servo 'runaway' is possible under PID control<br>  ||![pncconf.mesa.motor.png]({{ site.baseurl }}/images/pncconf.mesa.motor.png) ||
![pncconf.mesa.axis.png]({{ site.baseurl }}/images/pncconf.mesa.axis.png)<br>
=== # Mesa I / O setup page ===<br>
![pncconf-mesa-config.png]({{ site.baseurl }}/images/pncconf-mesa-config.png)
![pncconf-mesa-con4.png]({{ site.baseurl }}/images/pncconf-mesa-con4.png)




