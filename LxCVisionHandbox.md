<html><img style="float:right" src="http://wiki.linuxcnc.org/uploads/Ausführen.png" alt=![Ausführen.png]({{ site.baseurl }}/images/Ausführen.png) ></html>
![Ausführen.png]({{ site.baseurl }}/images/Ausführen.png) 
# <nowiki>LxCVision</nowiki> Handbox

The aim of this projekt is to create a remote pendant for jogging and setup, from scratch.<br>
This is part of the <b>LxCVision</b> projekt, the overal aim of witch is to create a new touch gui and 
provide a well documented way to controll <b>Mill Turn</b> and <b>EDM</b> machines using the <nowiki>EtherCAT</nowiki> bus.<br>
<b>Althoug it is a part of the <nowiki>LxCvision</nowiki> projekt the handbox can bee used with any <nowiki>LinuxCNC</nowiki> machine with a spare ethernet port.</b> 

The <nowiki>LxCVision</nowiki> Handbox can bee build with simple of the shelf componants and 
features a 3,5" touchscreen, 7 buttons and a Joggweel (quadrature encoder). <br>
A <b>arduino due</b> is used as its brains and a <b>3,5" Nextion Touchscreen</b> enables the user to easely coustomize the user interface.<br>

## Working Principal:

The Handbox provides the user with controls for jogging, stoping and starting the current programm and any amount of additional functions can be accessed do to the flexible UI that is provided throug the touch display.<br>
For safty reasons the pendant is a slve to the CNC control and does not perform any actions on its own. It merly extends the UI of the machine away from the main display.<br>
For example if the users wants to jogg an axis and turns the handwheel the pendant sends the axis to be jogged, the speed at whitch this is to be done and the direction to the control which will coordinate the required motion.

### The Arduino:
Processes all inputs and outputs from the buttons, encoder and touchdisplay. This means the pendant can operate independantly from the machines computer an doesn't use up its resourches while the machine is running.
 
## Bill of materials:

* <b>1 Arduino Due</b> without headers (The Due or a similar arduino compatible board with an ARM processor is needed becaus of the reaction speed required from a CNC pendant) 

* <b>1 Nextion 3,5" Touch display</b> (Any Nextion Display from the Enhanced or Intelligent Series can be used) 

* <b>1 <nowiki>EasyCAT</nowiki> shield</b> for the Arduino (Used as interface with the <nowiki>EtherCAT</nowiki> network that connects the pendant with the CNC computer)

* <b>1 rotary switch </b> (3 to 6 positions depending on the number of axis that need to be controlled)

* <b>5 momentary switches</b> with build in LEDs (1 Red, 1Green and 3 of a diffrent color)

* <b>2 momnetary switches</b> without LEDs 

* <b>1 rotary quadrature encoder</b> (used for the joggwheel, preferable 100 positions/rotation)

* <b>1 enclosure </b> that feels nice in the hand (the enclosure needs to be roughtly 120x200x30mm in order to fit the 3,5" display and the arduino)

* <b>1 cable grommet</b> (preferably with stress relief, diameter is dependant on the cable you use)

* <b>1 shielded cable</b> with 5 wire pairs (4 pairs for the <nowiki>EtherCAT</nowiki> and 1 pair for power, lenght is dependant on the machine the pendant will be instaled on)

* <b>some lenghts of wire</b> for connecting the varius commponants

* <b>15 - 20 10k ohm resisors</b> (needed as pulldown or pullup resistors for the arduino)

* <b>thick plastic foil</b> for insulating the components from each other (foil sheets for overhad projectors are ideal for this task)


## System Requirements:

* <b>+5V</b> that turns on and off with the machine

* <b>1 ethernet port</b> 

* <b> <nowiki>EtherCAT</nowiki> master</b> installed on the CNC computer (a tutorial on how to set one up and connect it with <nowiki>LinuxCNC</nowiki> can be found [here](here.html))
