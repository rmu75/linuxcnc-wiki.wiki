<html>
<div class="span10 message-published">
			
	<small class="text-muted pull-right">
				<i class="icon icon-clock" aria-hidden="true"></i>		<span class="kdate " title="5 years 5 months ago">18 Feb 2017 18:48</span>		 - <i class="icon icon-edit" aria-hidden="true"></i> <span class="kdate " title="2 years 6 months ago">29 Dec 2019 09:03</span>		<a href="#88210" id="88210"
		   rel="canonical">#88210</a>
		<span class="visible-phone">by <a class="kwho-admin hasTooltip" href="https://forum.linuxcnc.org/cb-profile/tommylight" title="View tommylight's Profile" rel="nofollow">tommylight</a></span>
	</small>

	<div class="badger-left badger-info  badger-moderator  message-published">
		<div class="kmessage">
			<div class="mykmsg-header">
				<em><a href="/10-advanced-configuration/32367-servo-tuning-detailed-how-to#88210" title="Servo tuning how to:

: I am fully aware that i am not good at explaining things, all the work i have done on this forum has been and still is my way of trying to correct that drawback. Thank you..." class="hasTooltip">Servo Tuning detailed How To.</a></em> was created by <em><a class="kwho-admin hasTooltip" href="https://forum.linuxcnc.org/cb-profile/tommylight" title="View tommylight's Profile" rel="nofollow">tommylight</a></em>			</div>

			<div class="kmsg">
				Servo tuning how to:<br>
<br>
<span style="color:orange;">Thanks to all the Linuxcnc developers, maintainers, forum members.</span><br>
<br>
<span style="color:red;">Side note</span>: <i>I am fully aware that i am not good at explaining things, all the work i have done on this forum has been and still is my way of trying to correct that drawback. Thank you for your continued support.</i><br>
<br>
This how to relates to using a Mesa 7i77 servo card, but everything mentioned here can be used for other hardware cards and servo drives. Most of the procedures apply to any and all hardware retrofits, especially the parts pertaining to safety and wiring.<br>
<b>I take no responsibility for any damage, injury or whatever, this is intended as educative information and as such caries no liabilities, implicit or otherwise.<br>
Safety procedures should be followed at all times.<br>
</b><br>
<br>
&gt;&gt;&gt;<i><b>Preparations for tuning</b></i>:<br>
<br>
===Make sure you have proper grounding to the machine, make sure the grounding safety works properly.<br>
===Clear everything around the machine so it does not interfere while moving.<br>
===Make sure limit switches work, most machines have limit switches wired through the e-stop loop to disable or cut power to drives.<br>
===From here on, be sure you have the e-stop button near and make sure it functions properly, killing power to servo drives or the whole machine in case something goes wrong.<br>
===Make sure you know what wire does what, wires for enable, encoders, servo input etc should be labelled as such, especially the encoders power polarity as reversing that will most probably destroy the encoders.<br>
===Do not wire everything and power on the machine and boards, that usually ends up with smoke or destroyed machine parts, even injury or.....<br>
===Wear shoes with rubber soles, they will save your life in case you accidentally touch a live wire.<br>
===Do not leave loose wires without isolation.<br>
===Isolate any part of the machine with live wires that you do not need during this set-up, but you might accidentally come in touch with during working.<br>
<br>
&gt;&gt;&gt;<i><b>MESA</b></i>&lt;&lt;&lt;<br>
<br>
===Check that the Mesa cards are powered and nothing is connected to the 7i77 except power, take out all the plugs except power. Make sure you have 5V logic power, Vin and Vfield, or at least Vin with the jumper set for Vfield. Anything from 8 to 28V can be used. Refer to Mesa user manuals for details on how the jumpers should be set.<br>
<br>
&gt;&gt;&gt;<i><b>Wiring and Tuning</b></i>&lt;&lt;&lt;<br>
<br>
===Wire the encoders and plug them on the board one by one while checking the DRO and making sure they count up and down properly, also make sure they count up while moving on the positive side and vice versa. If you can not move the motors by hand, wire and plug all the encoders.<br>
===Try to get the scaling right for the encoders if you have info on the /encoder counts/lead screw pitch/reduction ratio/belt pulley teeth etc. Any change of the scale on a tuned axis will mess up the tuning, depending on how much it changed.<br>
===Wire the drive enable wires to the respective connectors but do not plug them.<br>
===Open the &quot;Show hal configuration&quot; from the &quot;Machine&quot; menu in Linuxcnc, navigate to &quot;pins&quot;, &quot;hm2_5i25&quot;, &quot;0&quot;, &quot;7i77&quot;, &quot;0&quot;, &quot;1&quot; you should have the image below:<br>
<div id="results1" class="kmsgimage">
		<a href="https://forum.linuxcnc.org/media/kunena/attachments/17274/halconfigsmal.png"
	   title="halconfigsmal.png" data-fancybox="gallery">
		<img src="https://forum.linuxcnc.org/media/kunena/attachments/17274/halconfigsmal.png" style="max-height:3200px;" width="707"
		     height="536"
		     alt="halconfigsmal.png"/>
	</a>
	</div>
<br>
===Plug only one connector with &quot;enable&quot; wired and check if it functions properly enabling the drive when you press F2 on Linuxcnc, also watch the &quot;hm2_5i25.0.7i77.0.1.analogena&quot; on the window as shown above, you should see the LED change color. If it works, plug in the next one, if not, reverse the wires on the plug and test again, repeat for each drive separately.  While checking this also check the DRO, if the servo drives are working properly you should see the DRO slowly changing while the drive is on.<br>
===Wire the drive &quot;+-10V&quot;signal wires to analogue outputs on the mesa card, in this case the + - 10V. Again only for one drive, plug in the connector to the Mesa board. Press F2 on Linuxcnc and follow the DRO, if the last digits bounce up and down, set the jog speed to something low like 50mm/minute or 2in/minute, try jogging it slowly by short pressing the corresponding axis key on the keyboard watching the DRO, at some point it will fault with joint.N.f-error so it is all good. If the machine makes an audible sound from one of the axis jumping as soon as you press the jog button, open the &quot;calibration&quot; menu from the &quot;machine&quot; menu in Linuxcnc (picture below), chose the axis or joint you are tuning and add a &quot;-&quot; to the &quot;output scale&quot; and press &quot;test&quot;. Enable Linuxcnc and try to jog at a low jog speed, no jumping should occur after 2 or 3 short presses, only fault with joint.N.f-error. Check that you have counting up on the DRO when jogging on the positive side of the machine and vice versa. It is slow but it is enough to see that it is all working properly. If you have reversed movement, you need to change both &quot;encoder scale&quot; and &quot;output scale&quot; values to negative or positive, depending on how they were before in the INI file and restart Linuxcnc.<br>
When you get this right, meaning you can do 2-3 very short jogs in both directions before an joint.N.f-error fault occurs, DRO changing accordingly and at joint.N.f-error the drives are disabled, move on to tuning that axis. One by one.<br>
<div id="results1" class="kmsgimage">
		<a href="https://forum.linuxcnc.org/media/kunena/attachments/17274/calibrationscale.png"
	   title="...ationscale.png" data-fancybox="gallery">
		<img src="https://forum.linuxcnc.org/media/kunena/attachments/17274/calibrationscale.png" style="max-height:3200px;" width="840"
		     height="525"
		     alt="calibrationscale.png"/>
	</a>
	</div>
<br>
<br>
===On the calibration window, you should set the ff1 to 0, add something like 0.00001 to the dead-band field, leave the rest as is, meaning everything at 0 except the P value. Do this for all the axis. Press OK and &quot;save to file&quot; on the &quot;calibration&quot; screen.<br>
<br>
&gt;&gt;&gt;<i><b>Fine tuning procedure</b></i>:<br>
<br>
<div id="results1" class="kmsgimage">
		<a href="https://forum.linuxcnc.org/media/kunena/attachments/17274/halscopeservothread.png"
	   title="...ervothread.png" data-fancybox="gallery">
		<img src="https://forum.linuxcnc.org/media/kunena/attachments/17274/halscopeservothread.png" style="max-height:3200px;" width="840"
		     height="525"
		     alt="halscopeservothread.png"/>
	</a>
	</div>
<br>
===If you get the above window when you open the &quot;hal scope&quot;, just click OK.<br>
===Open the &quot;hal scope&quot; and &quot;calibration&quot; from the Machine menu, arrange windows so you can see &quot;hal scope&quot; and &quot;linuxcnc&quot; up to the DRO part at the same time, best way to do this is by moving the Linuxcnc window to the right beyond the visible area till the DRO part and the &quot;hal scope&quot; on the left side of the screen. On the &quot;hal scope&quot; press &quot;1&quot; at the bottom left and chose &quot;joint.N.motor-pos-cmd&quot; by scrolling down, press &quot;2&quot; and find and choose &quot;joint.N.f-error&quot;, set it at &quot;auto&quot; and &quot;roll&quot; on the upper right corner.<br>
<span style="color:orange;">I set the halscope for all the axis at the same time and save that configuration in the same folder where the config is, that way after restart i can just load and press &quot;roll&quot;, as in the below picture.</span><br>
<div id="results1" class="kmsgimage">
		<a href="https://forum.linuxcnc.org/media/kunena/attachments/17274/halscope4axis.png"
	   title="halscope4axis.png" data-fancybox="gallery">
		<img src="https://forum.linuxcnc.org/media/kunena/attachments/17274/halscope4axis.png" style="max-height:3200px;" width="840"
		     height="525"
		     alt="halscope4axis.png"/>
	</a>
	</div>
<br>
===In Linuxcnc enable with F2 and very short press in one direction for the axis you are tuning while watching the scope. You will see the &quot;joint.N.f-error&quot; line jump all over the place. Do a very short jog and leave it, go check the motor for vibration, or even better, use a mobile phone with an accelerometer app and place it on a moving part on the machine so you can see the vibrations of the machine on the phone screen--- to much vibration-&gt;lower the P value, no vibration-&gt;increase the P value on the &quot;calibration&quot; window for that axis. Test again with a short jog and check for vibrations. When you get it to the point where you can barely feel vibrations with your hand on the motor, leave it at that P value and move on to tuning the FF1.<br>
<br>
<span style="color:orange;">when changing values on the &quot;calibration&quot; window, do not forget to press &quot;test&quot; after each change and &quot;cancel&quot; after the test and before you change any value</span><br>
<br>
===Tuning FF1 requires a bit of care and a lot of attention to details on the &quot;joint.N.f-error&quot; line on the &quot;hal scope&quot;. Start with a low value of 0.01 and try to move the axis slowly with short presses on the keyboard, while watching the &quot;joint.N.f-error&quot; line on the halscope. Change the value to 0.5 and do the same as above. Based on how fast the line of &quot;joint.N.f-error&quot; went up or down during the 2 tests, chose the value that caused a slower rise or fall and add or lower the FF1 value.<br>
<br>
<span style="color:orange;">Example:<br>
say the 0.5 value had a slower rise or fall of the f-error line on the scope, put 0.4 and test again. If the move of the f-error line was slower, lower it a bit more say 0.3 and test again, it it was faster, increase it a bit to 0.45 and test again.<br>
End of example</span><br>
<br>
===Repeat that procedure making smaller and smaller changes to FF1 value as required, soon you should see a nice horizontal line with really small changes and move the axis without causing a fault.<br>
<br>
===Now increase the jog velocity to 500mm/minute or 20in/minute<br>
Repeat the above procedure again with really small changes of the FF1 value until you can jog back and forth without error and with a nice horizontal line on the scope.<br>
===Increase the jog velocity again to twice that, repeat the above procedure.<br>
<br>
===After several minor adjustments you will have a smooth and fast moving axis with a nice nearly flat f-error line on the scope and stopping on a dime ! If you have a bit of oscillation at the start and the end of a move on the scope line, try to add a REALLY small amount of FF2, 10 times smaller than FF1 at least, or lower.<br>
<br>
===Added on 07.05.2017===<br>
<br>
===In case you get a jagged line that goes slowly up or down while joging at a higher speed, you should add a bit of I-gain and D-gain. The values for this should be realy smal in most cases but sometimes I might need to be up to half of the P value. D should be extreemly smal, and from experience in most cases should be left at 0 as any smal value will mess the tuning.<br>
<br>
+++Advice+++<br>
Never try to gues the values, you end up loosing to much time. Servo tuning is not hard, especialy after reading the very concise tutorial by JT, and a perfect explanation on how PID loop works using a car analogy by Andy, both of them on this forum. It is a procedure, and as such should be followed with great attention to details, and no skipping on anything. If something is not working as it should, stop, check everything, read on what the causes could be, and try again.<br>
<br>
Added 22.08.2019<br>
-PCW mentioned several times that the FF1 value can be:<br>
<br>
You either calculate FF1 (10/velocity@10V)<br>
or<br>
scale the analog output in velocity in which case FF1 = 1.0<br>
<br>
Explanation: that is in case you know the maximum velocity the drive/motor combo can do at 10V analog input to the drive.<br>
An initial P value of 1 is probably OK<br>
Remove the maxerror lines in the hal file, if you dont have the maxerror lines removed, you will no be able to tune.<br>
<br>
Thank you, PCW<br>
<br>
Added 29.12.2019<br>
Blatantly copied and pasted from a post made by PCW regarding H bridge drives:<br>
Bare H-bridge drives running PM DC motors behave somewhat like velocity mode servos<br>
(with quite low velocity feedback gain) So they end up being somewhere between velocity<br>
and torque mode.<br>
That is, you are setting the average motor drive voltage with the PWM value. This sets the<br>
approximate motor velocity because the motor will accelerate to a velocity where the generated<br>
back EMF is close to the supplied voltage. If the motor impedance was zero, you would have close<br>
to a perfect velocity mode servo, but the impedance is substantial which leads to the low<br>
inherent feedback gain.<br>
<br>
Normally for Hbridges, I would start with a low P value and tune the D term as high as<br>
possible without excessive buzzyness, then set FF1 so that the actual position does<br>
not lead or lag the commanded position at full speed, then I would tune FF2 so that<br>
the actual position does not lead or lag the commanded position during acceleration<br>
Then I would tune P as high as possible without oscillation, overshoot and then when<br>
everything else is close, add as much I term as possible without instability.<br>
Thank you, PCW.<br>
Please feel free to voice your advice, critique, additional info etc.<br>
Regards,<br>
Tom			</div>

					</div>
	</div>
</html>
