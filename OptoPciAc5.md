# OPTO22 PCI AC5 ADAPTER CARD / HAL DRIVER
This page is considered current as of August of 2008. <br>
<b>This driver is only in CVS right now I would imagine EMC 2.3 would be when it would be released</b><br> 
<toc><br><br>

## # The adapter card
This is a card made by OPTO22 for adapting the PCI port to solid state relay racks such as their standard or G4 series.<br>
It has 2 ports that can control up to 24 points each and has 4 on board LEDS.<br>
The ports use 50 pin connectors the same as Mesa boards.<br>
Any relay racks/breakout boards thats work with Mesa Cards should work with this card with the understanding <br>
any encoder counters, pwm etc would have to be done in software- The AC5 does not have any 'smart' logic on board it just an adapter.<br>  
See the manufacturer's website for more info:<br>
[http://www.opto22.com/site/pr_details.aspx?item=PCI-AC5&qs=100110021011,,,1,3&](http://www.opto22.com/site/pr_details.aspx?item=PCI-AC5&qs=100110021011,,,1,3&) <br>
I would like to thank OPTO22 for releasing info in their manual,easing the writing of this driver!<br>

## # The Driver
This driver is for the PCI ac5 card and will not work with the ISA ac5 card.<br>
The HAL driver is a realtime module. It will support 4 cards as is (more cards are possible with a change in the source code).<br>
Load the basic driver like so:<br>

<b> loadrt opto_ac5 </b><br>

This will load the driver which will search for max 4 boards.It will set i/o of each board's 2 ports to a default setting.<br>
The default configuration is for 12 inputs then 12 outputs.<br>
The pin name numbers correspond to the position on the relay rack. For example the pin names for the default i/o setting of port 0 would be:<br>

<b>opto_ac5.0.port0.in-00 </b><br>
They would be numbered from 00 to 11<br>

opto_ac5.0.port0.out-12  <br>
<b>They would be numbered 12 to 23</b><br>
port 1 would be the same.<br>

To change the default setting load the driver something like so:<br>

<b> loadrt opto_ac5 portconfig0=0xffff portconfig1=0xff0000</b><br>

Of course changing the numbers to match the i/o you would like.<br>
each port can be set up different (but for now any other opto PCI ac5 boards will have their ports configured the same as the first board. I will fix that if it comes up).<br>
Heres how to figure out the number:<br>
The configuration number represents a 32 bit long code to tell the card which i/o points are output vrs input.<br>
The lower 24 bits are the i/o points of one port. The 2 highest bits are for 2 of the on board LEDS.<br>
A one in any bit position makes the i/o point an output.<br>
The two highest bits must be output for the LEDS to work.<br>
The driver will automatically set the two highest bits for you, we won't talk about them.<br>
The easiest way to do this is to fire up the calculator under APPLICATIONS/ACCESSORIES<br>
Set it to scientific (click view). set it BINARY (radio button Bin)<br>
Press 1 for every output you want and/or zero for every input.<br>
Remember that HAL pin 00 corresponds to the rightmost bit.<br>
24 numbers represent the 24 i/o points of one port.<br>
So for the default setting (12 inputs then 12 outputs) you would push 1 twelve times (thats the outputs) then 0 twelve times (thats the inputs).<br>
Notice the first i/0 point is the lowest (right most) bit. (that bit corresponds to HAL pin 00 .looks backwards)<br> 
You should have 24 digits on the screen. Now push the Hex radio button. The displayed number (fff000) is the configport number ( put a '0x' in front of it designating it a HEX number).<br>

Another example :<br>
to set the port for 8 outputs and 16 inputs  (the same as a Mesa card).<br>
Here is the 24 bits represented in a BINARY number.<br>
Bit 1 is the rightmost number.<br>

000000000000000011111111<br>

16 zeros for the 16 inputs<br>
8 ones for the 8 outputs<br>

Which converts to FF on the calculator so 0xff is the number to use for portconfig0 and/or portconfig1 when loading the driver.<br>

<b>Here's how the HAL pin numbering works:</b><br>

HAL pin 00 corresponds to bit 1 (the rightmost) which represents position 0 on an opto22 relay rack.<br>
HAL pin 01 corresponds to bit 2 (one spot to the left of the rightmost) which represents position 1 on an opto22 relay rack.<br>
etc.<br>
HAL pin 23 corresponds to bit 24 (the leftmost) which represents position 23 on an opto22 relay rack.<br>

<b>For the electrical connections:</b><br>

Hal pin 00 connects to pin 47 on the 50 pin connector of each port.<br>
Hal pin 01 connects to pin 45 on the 50 pin connector of each port.<br>
etc.<br>
Hal pin 23 connects to pin 1 on the 50 pin connector of each port.<br>

Note that opto22 and Mesa use opposite numbering systems:<br>
opto22          position 23 = connector pin 1.<br>
and the position goes down as the connector pin number goes up<br>
Mesa Hostmot4   position 1 = connector pin 1.<br>
and the position number goes up as the connector pin number goes up<br>


