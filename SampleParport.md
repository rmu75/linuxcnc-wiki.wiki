This page describes adding a stepper powered rotary axis to the three axis stepper setup in HAL.  You already know that it is possible to run up to six axes.  You may also know that one of the first steps to adding an axis is to expand the INI file by copying an axis definition and changing a few values.

The first thing you want to do is copy several files so that you preserve the originals.  This will help if you need to back up because a change killed something.  For this configuration page let's assume that you are in the emc2 directory, regardless of where that is on your computer.  On mine that is here.  

    rayh@ray64:~/emcdevelop/testing/emc2$

You will often see this because it is the command prompt in my bash terminal.  Most of the way through this page I'll shorten it so just look for the emc2$. (add from here)

----

Now I've written the first take of a small script to use to show myself around the HAL.  This is available from [http://www.linuxcnc.org/dropbox/hal_show.tcl](http://www.linuxcnc.org/dropbox/hal_show.tcl) 

Below is a conversation that is the basis for this page.  (we need to edit this into a man-readable page.

----

[chinamill] (totally HAL newbie)

>rayh< No problem.  I was the same a few weeks ago.

[chinamill] Where do I create the signal? (or where can I read how the signals where created for XYZ?)

>rayh< May I send you a short Tcl/Tk script that will show the signals.

[chinamill] sure...

>rayh< put this in the emc2 directory

>rayh< start emc2

>rayh< It just shows hal pins and things.

[chinamill] ok

>rayh< Once emc2 is running, start another terminal in the emc2 directory

>rayh< and enter the command "./hal_show.tcl"

[chinamill] I have to prepare a little... I'm running the realtime kernel on another computer

[chinamill] ok...

>rayh< it should Okay.

>rayh< If you need to do this another time, that is fine.

[chinamill] nono, I'm working hard...

[chinamill] Now its setup... The emc window next by the new window

[chinamill] I can see hal settings...

>rayh< let's copy some of the files in the emc/config directory and edit the copied ones

[chinamill] :) good idea

>rayh< What would you like to call your setup

[chinamill] 4axis_parport_steppers

[chinamill] too long?

>rayh< it will work

>rayh< perhaps we could use 4axis as the basis for file names

[chinamill] good

>rayh< so copy configs/emc.ini to configs/4axis.ini

    rayh looks at a few other files

[chinamill] I made a backup of the config dir... so I think i will just do it in the emc.ini

[chinamill] ok?

>rayh< Okay.  That will work.

>rayh< I'll do the same here for this test.

[chinamill] ok I'm ready

>rayh< I need to move some stuff partition is nearly full

>rayh< one minute.

[chinamill] ok... I'll stand by...

>rayh< In emc.ini change these lines.

>rayh< AXES =                  3 to AXES =                  4

[chinamill] done

[chinamill] COORDINATES =           X Y Z A ???

>rayh< COORDINATES =           X Y Z to COORDINATES =           X Y Z A

[chinamill] done

>rayh< HOME =                  0 0 0 0

[chinamill] done

>rayh< good you are getting the idea.

[chinamill] I tried this already (except adding the last zero at home)

>rayh< copy all of one of the axis definitions to just after the last [AXIS_2]

[chinamill] done

>rayh< edit  [AXIS_2] to  [AXIS_3]

[chinamill] done

[chinamill] ANGUALAR?

>rayh< Yes if you wish to use degrees

[chinamill] yep

>rayh< but ANGULAR

[chinamill] units 1.0

>rayh< yep

[chinamill] rest ok for now?

>rayh< okay.  I say YES to the ignore limits

[chinamill] ok

>rayh< and I'd cut the value for input scale way back  try 60

>rayh< That would allow 1 arc second moves

>rayh< and still allow you to get the speed of the axis up later.

[chinamill] ok..

[chinamill] done

>rayh< Okay now we move to the core_stepper.hal file

[chinamill] ok.

>rayh< Have you got emc running?

[chinamill] not on this computer... I will copy these modified files to the mill computer later

[chinamill] ok?

>rayh< Okay.

>rayh< can you copy the file I sent to that computer now and start the emc2?

[chinamill] that is done

>rayh< okay.

>rayh< Start using scripts/emc.run

[chinamill] yep

>rayh< open a second terminal in emc2

>rayh< and enter ./hal_show.tcl

[chinamill] (this is done on the other computer)

>rayh< I must rename that file!

[chinamill] on this one I have no realtime kernel

>rayh< Right.

>rayh< Did servo_tune start up okay?

[chinamill] yep..

[chinamill] I can browse

>rayh< Good press the show all button

[chinamill] ok

>rayh< This is everything that HAL knows.

[chinamill] ok

[chinamill] (its alot)

>rayh< Yes it is but not so bad to learn if we look at a little at a time.

[chinamill] :)

>rayh< So let's do that by using the other show buttons.

>rayh< start with pins

>rayh< You will see right off that there are 8 available

[chinamill] ok

>rayh< axes

[chinamill] yes

[chinamill] (i'm running back and forth) like a gasell

>rayh< we won't have trouble with adding a fourth.

>rayh< I know the feeling.

[chinamill] (the mill is in the other room)

[chinamill] ok.. Is the signal there already or what?

>rayh< Right below the show buttons on servo_tune there is an entry widget

[chinamill] I'll check

>rayh< The motion module that makes the axis pins has those available yes.

[chinamill] yes

[chinamill] for searching i guess

>rayh< click in that entry and type "axis.0"

>rayh< then press the show pins again.

[chinamill] I'll run :)

>rayh< These are the motion pins for axis.0

[chinamill] ok

[chinamill] (a lot of FALSE)

>rayh< look at the first line  02    bit   -W     FALSE      axis.0.amp-enable-out ==> Xen

>rayh< you see the ==> Xen

[chinamill] yes

>rayh< That tells us that the pin  axis.0.amp-enable-out is connected to a signal Xen

[chinamill] (i got the mill working with xyz and emc2)

>rayh< great.

[chinamill] ok

>rayh< place just an X in that search entry and press show signals

>rayh< This shows all of the signals used for the X axis.  Look for the Xen

[chinamill] look beautiful

>rayh< Now you can see that the signal Xen is connected to ==> stepgen.0.enable

[chinamill] yes

[chinamill] the bit is set FALSE though...

>rayh< Yes.  If you brought the machine out of estop and searched again it would show true.

[chinamill] aha...

[chinamill] I guess we need a Aen

>rayh< Now if you search for stepgen.0 using show pins you will see all of the connections to the step generator.

>rayh< You are getting it.

>rayh< You will need to add all of these connections within the .hal files for the A axis.

[chinamill] ok

>rayh< It looks like a lot when viewed this way

>rayh< but taken one at a time it is not so bad.

[chinamill] I tried this, bit in the wrong way I guess

>rayh< the smallest mistake on any of the xxx.hal files will cause a failure.

>rayh< and the reason for the failure is not always clear from the error message.

[chinamill] I think its good with abstraction... only need a little guidens... (we should try to update the wiki)

>rayh< The developers are working on this problem.

[chinamill] ok..

>rayh< You bet.  A wiki page for this was just created

[chinamill] :)

>rayh< We need to do a few more things so that we enable the extra axes in stepgen.

>rayh< so that we have pins to connect to.

>rayh< open core_stepper.hal

[chinamill] done

>rayh< the 4th line looks like loadrt stepgen step_type=0,0,0

[chinamill] yes

>rayh< add a ,0

[chinamill] done

>rayh< Now we are getting into new stuff for me as well.

>rayh< when that line looks like  loadrt stepgen step_type=0,0,0,0 save the file and restart the emc2

>rayh< search for stepgen again using the show pins button.

[chinamill] I'll run

>rayh< k

[chinamill] done

>rayh< back

>rayh< you should see a set of pins for stepgen.3

[chinamill] yep

[chinamill] axis 4!

>rayh< That's it.

    rayh does a bit of testing

[chinamill] newsig Apos-cmd float ad to core_stepper.hal?

[chinamill] linksp Apos-cmd <= axis.3.motor-pos-cmd

[chinamill] linksp Apos-cmd => stepgen.3.position-cmd

>rayh< In each section you can simply copy what is there for the other axes.

[chinamill] ok

>rayh< Since we have added the extra axis to the INI file

>rayh< setp stepgen.3.position-scale [AXIS_3]INPUT_SCALE

>rayh< will bring those values into HAL from that section of the INI.

[chinamill] ok

>rayh< And last you should edit standard_pinout.hal and place the signals from Astep and Adir

>rayh< on parport pins.

>rayh< If you match the emc those would be 09-out and 08-out

[chinamill] ok... and pin 9 is not used for something else? like spindle something

>rayh< We can look at that using the servo_tune script.  Search for parport using show pins

[chinamill] (if one is looking at the bottom of standard_pinout.hal

[chinamill] ok

>rayh< and yes it does so you will want to remove that line or use another out for the A axis.

>rayh< IMO, I'd use 8 and 9 for A and move spindle on.

[chinamill] yep...

[chinamill] How to move the spindle on

>rayh< simply change linksp spindle_on parport.0.pin-09-out

>rayh< to something like linksp spindle_on parport.0.pin-01-out

[chinamill] ok..

[chinamill] I'll test...

>rayh< Now if you have made no typo it should start.

>rayh< I have never been successful on the first try so I will be very angry -; if you are.

(Darn, chinamill was successful)
