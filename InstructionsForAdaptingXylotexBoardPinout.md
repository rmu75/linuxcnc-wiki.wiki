Contributed by - slomo<br>
More information by - cradek<br><br>

You can make your Xylotex board work with EMC1 by<br>
making a hardware or software change.<br>

To fix in software, edit emc/src/emcmot/emcmot.c and<br>
change #undef XYLOTEX to #define XYLOTEX, then rebuild.<br>
Otherwise, you have to rewire EMC's output to match <br>
the Xylotex:<br><br>

Emc expects step/dir pins as follows:<br>
	pin 2 X direction<br>
	pin 3 X step<br>
	pin 4 Y direction<br>
	pin 5 Y step<br>
	pin 6 Z direction<br>
	pin 7 Z step<br>
The xylotex expects the following:<br>
	pin 2 X step<br>
	pin 3 X direction<br>
	pin 4 Y step<br>
	pin 5 Y direction<br>
	pin 6 Z step<br>
	pin 7 Z direction<br>
Radio shack part #<br>
	rs-232 serial jumper box from Radio Shack, part number 276-1403A<br><br>

This will allow you to switch the pins around so the xylotex will work<br>
with the EMC software<br><br>

Solder the input side to the corrosponding output pin:<br>
	input  / output
    - - - - - - - - - - - - - - - - - - - - <br>
	solder 1 to 1<br>
	solder 2 to 3<br>
	solder 3 to 2<br>
	solder 4 to 5<br>
	solder 5 to 4<br>
	solder 6 to 7<br>
	solder 7 to 6<br>
The remaining are soldered straight thru. <br>

 
