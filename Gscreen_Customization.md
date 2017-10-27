This is under construction and will likely be slightly out of date since Gscreen is still being developed<br> 
This is rapidly evolving...:<br>
<toc><br><br>

## # Intro
Gscreen borrows heavily from <nowiki>GladeVCP</nowiki>.<br>
<nowiki>GladeVCP</nowiki> uses the GTK widget editor GLADE to build virtual control panels (VCP) by point and click.<br>
Gscreen combines this with python programming to create a user screen (GUI) for running a CNC machine<br>
Which is great, right? As long as you like the screen I built it is - which has got to be right cause it's perfect :) <br>
Well, OK, you have a special machine and you want some buttons and status LEDs - no problem, that's what <nowiki>GladeVCP</nowiki> is for and Gscreen supports it.<br>
But <nowiki>GladeVCP</nowiki> is restricted to positions on the screen that were made for embedding, and you want the button on the left side, damn it!<br>
Hmmm, well, <nowiki>GladeVCP</nowiki> uses the GLADE editor to build the panels and so does Gscreen - so why don't we just use the editor to edit Gscreen?<br>
Well, that is the first level of real customisation of Gscreen!<br>
So the first three you need to know something about are [GLADE](http://glade.gnome.org) (the editor), [<nowiki>PyGTK</nowiki>](http://www.pygtk.org/pygtk2tutorial/index.html) (the widget toolkit), and [<nowiki>GladeVCP</nowiki>](http://www.linuxcnc.org/docs/2.5/html/gui/gladevcp.html) (<nowiki>LinuxCNC</nowiki>'s connection to <nowiki>GLADE/PyGTK</nowiki>)<br>
You must know how to use the GLADE editor, <nowiki>PyGTK</nowiki> is the widget toolkit so you need to know what the widgets are and can do, <nowiki>GladeVCP</nowiki> has some special widgets added just for <nowiki>LinuxCNC</nowiki><br> And if you were wondering, a widget is just the generic name used for the buttons, sliders, labels, etc. of the <nowiki>PyGTK</nowiki> toolkit.<br>

### # What's a GLADE file do?
Hey, didn't you read the link I showed you?<br>
A GLADE file is a text file organized in the XML standard ( Don't worry about that ) that describes the layout and the widgets of the screen<br>
<nowiki>PyGTK</nowiki> uses this file to actually display and react to those widgets.<br>
The GLADE editor makes it relatively easy to build and edit this file<br>
You must use the GLADE editor that uses the GTK2 widgets. Ubuntu 12.04 uses the newest GLADE editor that uses GTK3 widgets.<br>
In that case you must download the older GLADE editor from their repository<br>

### # <nowiki>PyGTK</nowiki>, that's a funny name
<nowiki>PyGTK</nowiki> is the python binding to GTK - That clear it all up???<br>
OK, GTK really is the one that displays everything, it's programmed in a language called C.<br>
<nowiki>PyGTK</nowiki> uses a language called Python to interact with GTK. Python is much easier/faster to work with then C<br>

### # <nowiki>GladeVCP</nowiki>
<nowiki>GladeVCP</nowiki> binds <nowiki>LinuxCNC</nowiki>, HAL, <nowiki>PyGTK</nowiki> and GLADE all together.<br>
<nowiki>LinuxCNC</nowiki> requires some special widgets so <nowiki>GladeVCP</nowiki> supplies them. Many are just HAL extensions to existing <nowiki>PyGTK</nowiki> widgets<br>
<nowiki>GladeVCP</nowiki> creates the HAL pins for the special widgets described in the GLADE file.<br>
<nowiki>GladeVCP</nowiki> also allows one to add python commands to interact with the widgets, to make them do things not available in their default form<br>
If you can build a <nowiki>GladeVCP</nowiki> panel you can customise Gscreen<br>


## # Overview

There are two files that can be used, individually or in combination to add customizations.<br>
Local glade files and handler files<br>
Normally Gscreen uses the stock GLADE file and possibly a handler file (if using a sample 'skin')<br>
You can specify Gscreen to use 'local' Glade and handler files.<br>
Gscreen looks in the folder that holds all the configuration files for the config you selected.<br>

* Local Glade files
If present, local glade files in the config folder will be loaded instead of the stock GLADE files<br>
Local GLADE files allow you to use your customized designs rather then the default screens.<br>
There is a switch in the INI file to set set the base name: -c name  so Gscreen looks for MYNAME.glade and MYNAME_handler.py. HAL pins will start with this name too.<br>

You can now tell Gscreen to just load the glade file and not connect it's internal signals to it - This allows gscreen to load any GTK builder saved glade file<br>
This means you can display a completely custom screen, but also requires you to use a handler file.<br>
Gscreen uses the GLADE file to define the widgets, show it can show and interact with them. Many of them have specific names, others have GALDE given generic names.<br>
If the widget will be displayed but never changed then a generic name is fine.<br>
If one needs to control or interact with the widget then a hopefully purposeful name is given (all names are unique).<br>
If you change the name of a widget, Gscreen won't be able to find it. At best this makes the widget not work anymore at worst it will cause an error when loading<br>
Widgets can also have signals defined for them in the GLADE editor. It defines what signal is given and what method to call<br>
Gscreen's default screens don't use many signals defined in the editor, it defines them in the python code.<br>
If you move (cut and paste) a widget with signals, the signals will not be copied. You must add them again manually.<br>

* handler files
A handler file is a file containing python code, which Gscreen adds to it's default routines.<br>
A handler file allows one to modify defaults, or add logic to a Gscreen skin without having to modify Gscreen proper.<br>
You can combine new functions with Gscreen's function to modify behaviour as you like. You can completely bypass all of Gscreen's functions and make if work completely differently.<br>
If present a handler file named gscreen_handler.py (or MYNAME_handler.py if using the INI switch) will be loaded and registered<br>
only one file is allowed<br>
Gscreen looks for the handler file, if found it will look for specific function names and call them instead of the default ones.<br>
If adding widgets you can set up signal calls from the GLADE editor to call routines you have written in the handler file. In this way you can have custom behaviour.<br>
Handler routines can call Gscreen's default routines, either before or after running it's own code. In this way you can tack on extra behaviour such as adding a sound<br>
<br>
Please see the <nowiki>GladeVCP</nowiki> write-up about the basics to <nowiki>GladeVCP</nowiki> handler files - Gscreen uses a very similar technique<br><br>

## # Hey, I can build a <nowiki>GladeVCP</nowiki> panel! What about Gscreen?
Gscreen is just a really big complicated <nowiki>GladeVCP</nowiki> panel, with a bunch of python code to control it.<br>
To customize it we need the GLADE file loaded in the GLADE editor.<br>

* RIP compiled commands 
Use a compiled from source 'master' version of <nowiki>LinuxCNC</nowiki><br>
open a terminal and cd to the top of the <nowiki>LinuxCNC</nowiki> folder<br>
Set up the environment by entering '. scripts/rip-environment'<br>
now enter 'glade', you see a bunch of warnings in the terminal and the editor should open<br>
The stock Gscreen GLADE file is in: src/emc/usr_intf/gscreen/ sample skins are in /share/gscreen/skins/<br>
This should be copied to a config folder.<br>
Or you can make a clean-sheet Glade file by saving it in a config folder.<br>
<br>
OK, you have loaded the stock glade file and now can edit it. The first thing you notice is it does not look in the editor like what it's displayed as.<br>
Gscreen uses some tricks, such as hiding all boxes of buttons except one and changing that one depending on the mode.<br>
The same goes for notebooks, some screens use notebooks with the tabs not shown. To change pages in the editor you need to temporarily show those tabs.<br>
<br>
When making changes it is far easier to add widgets then subtract widgets and still have the screen work properly.<br>
Making objects 'not visible' is one way to change the display without getting errors - this won't always work, some widgets will be set visible again.<br>
Changing the names of Gscreen's regular widgets will probably not work well without python code - but moving a widget while keeping the name is usually workable.<br>
<br>
Gscreen leverages <nowiki>GladeVCP</nowiki> widgets as much as possible, to avoid adding python code. Learning about <nowiki>GladeVCP</nowiki> widgets is a prerequisite.<br>
If the existing widgets give you the function you want/need then no python code need be added, just save the GLADE file in your config folder.<br>
If you need something more custom then you must do some python programming.<br>
The name of the parent window needs to be window1. Gscreen assumes this name.<br>
<br>
Remember, if you use a custom screen option YOU are responsible for fixing it (if required) when updating <nowiki>LinuxCNC</nowiki>.<br>

## # Building a simple test screen

![tester-fin.png]({{ site.baseurl }}/images/tester-fin.png)

Lets build a simple usable screen.<br>
Build this in the GLADE editor ( if using a RIP package run it from a terminal after using . scripts/rip-environment ):<br>
![tester-1.png]({{ site.baseurl }}/images/tester-1.png)
<br>
Things to note:<br>
-The top level window must be called the default name, window1 Gscreen relies on this,<br>
- EMC actions (on the left side selection pallet) end up being hal_actions on the top right panel description (a renaming miss)<br> 
-Add actions by clicking the one you want and then clicking somewhere on the window, they don't add anything visual to the window.<br>
-Add all the ones you see on the top right. <br>
-After adding the actions we must link the buttons to the actions for them to work.(see below)<br>
-The gremlin widget doesn't have a default size, so setting a requested size is helpful.(see below)<br>
-The sourceview widget will try to use the whole window, so adding it to a scrolled window will cover this. (This has already been done in the example).<br>
-The buttons will expand as the window is made larger, which is ugly, so we will set the box they are in to not expand (see below).<br>
-The button types to use depend on the emc_action used -eg emc_toggle_action usually require toggle buttons.(Follow the example for now)<br>
<br>
In this screen we are using emc_actions to communicate to <nowiki>LinuxCNC</nowiki> the actions we want.<br>
This allows us standard functions without adding python code in the handler file. Let's link the estop toogle button to the estop action<br>
Select the estop toggle button and under the general tab look for 'Related Action' and click the button beside it.<br>
Now select the toggle estop action. Now the button will toggle estop on and off when clicked.<br>
Under the general tab you can change the text of the button's label to describe it's function.<br>
Do this for all the buttons.<br>
![tester-2.png]({{ site.baseurl }}/images/tester-2.png)<br>
<br>
Select the gremlin widget. Click the common tab, set the requested height to 100, and click the checkbox beside it.<br>
<br>
Click the horizontal box that holds the buttons. Click the packing tab and click 'expand' to 'No'<br>
<br>
OK, that's it - we need to save it as tester.glade and save it in sim/gscreen/gscreen_custom/ folder.<br>
Now launch <nowiki>LinuxCNC</nowiki> and click to sim/gscreen/gscreen_custom/tester and start it.<br>
If all goes well our screen will pop up and the buttons will do their job.<br>
This works because the tester.ini tells gscreen to look for and load tester.glade and tester_handler.py.<br>
The tester_handler.py file is included in that folder and is coded just show the screen and not much else.<br>
Since the special widgets directly communicate with <nowiki>LinuxCNC</nowiki> - you can still do useful things.<br>
If your screen-needs are covered by the available special widgets then this is as far as you need to go to build a screen. <br>
If you want something more there are still many tricks available, from just adding 'function calls' to get canned behaviour,<br>
to coding your own python code to customize exactly what you want. But that means learning about handler files.<br>

## # Handler file example
Here is gaxis and its handler file:<br>
![gscreen-gaxis1.png]({{ site.baseurl }}/images/gscreen-gaxis1.png)
![gaxis_handler1.png]({{ site.baseurl }}/images/gaxis_handler1.png)
![gaxis_handler2.png]({{ site.baseurl }}/images/gaxis_handler2.png)
<br>
There are special functions Gscreen checks the handler file for.<br>

* <b>initialize_preferences</b><br>You can install new preference routines.

* <b>initialize_keybindings</b><br>You can install new keybinding routines.

* <b>initialize_pins(self):</b><br>makes / initializes HAL pins

* <b>connect_signals(self,handlers):</b><br>If you are using a completely different screen the default Gscreen you must add this or gscreen will try to connect signals to widgets that are not there. Gscreen's default function is called with self.gscreen.connect_signals(handlers) If you wish to just add extra signals to your screen but still want the default ones call this first then add more signals. If you signals are simple (no user data passed) then you can also use the GLADE signal selection in the GLADE editor.

* <b>initialize_widgets(self):</b><br> You can use this to set up any widgets and or call Gscreen's widget initialization function by adding 'self.gscreen.initialize_widgets' or add 'pass' so no widgets are initialized.<br>Gscreen's default initialization call now actually calls many separate functions. If you wish to incorporate some of those widgets then just call those functions directly. 

* <b>on_tool_change(self,widget)</b><br> You can use this to override the manual tool change dialog -this is called when 'gscreen.tool-change' changes state.

* <b>dialog_return(self,widget,displaytype,pinname):</b><br> use this to override any user message or manual tool change dialog. Called when the dialog is closed

* <b>periodic(self)</b><br>This is called every (default 100) milliseconds - use it to update your widgets/HAL pins. you can call Gscreen regular periodic afterwards too, self.gscreen.update_position() or just add pass to not update anything.<br>Gscreen's default initialization call now actually calls many separate functions. If you wish to incorporate some of those widgets then just call those functions directly.

## # What does Gscreen do when it starts up?
Gscreen is really just infrastructure to load a custom <nowiki>GladeVCP</nowiki> file and interact with it.<br>
Originally there was going to be just one customizable 'Skin', later I switched to making Gscreen more general and the handler file control more detailed.

Gscreen starts by reading the options it was started with.
It sets the debug mode and sets the optional skin name.<br>
It then checks to see if there are 'local' XML, handler and/or locale files in the config folder - It will use them instead of the default ones (in share/gscreen/skins/)<br>
The main screen is loaded and translations set up.<br>
If present the second screen will be loaded and translations set up.<br>
Optional Audio is initialized if available.<br>
It reads some of the INI file to initialize the units, and the number/type of axes.<br>
It then initializes python's binding to HAL to build a userspace component with the Gscreen name.<br>
<nowiki>GladeVCP</nowiki>'s makepins is called to parse the XML file to build HAL pins for the HAL widgets and register the <nowiki>LinuxCNC</nowiki> connected widgets.<br>
Now Gscreen checks for a 'local' handler file in the config folder or else uses the stock one from the skin folder.<br>
If there is a handler file Gscreen parses it, and registers the function calls into Gscreen's namespace.<br>
At this point Glade matches/registers all signal calls to functions in Gscreen and the handler file.<br>
Gscreen checks the INI file for an option preference file name otherwise it uses '.gscreen_preferences'<br>
Now it checks to see if there is a preference function call ('initialize_preferences(self)') in the handler file otherwise it uses the stock Gscreen one.<br>
Checks for classicladder realtime component.<br>
Checks for the system wide GTK theme.<br>
Collects the jogging increments from the INI file.<br>
Collects the angular jogging increments from the INI file.<br>
Collects the default and max jog rate from the INI.<br>
Collects the max velocity of any axes from the INI's TRAJ section.<br>
If there are angular axes then collects the default and max velocity from the INI file.<br>
Collect all the override setting from the INI.<br>
Check if its a lathe config from the INI file.<br>
Find the name of the tool_table,tool editor and param file from the INI.<br>
Check the handler file for keybindings function ('initialize_keybindings(self)') or else use Gscreen stock one.<br>
Check the handler file for pins function ('initialize_pins(self)') or else use Gscreen stock one.<br>
Check the handler file for manual_toolchange function ('initialize_manual_toolchange(self)') or else use Gscreen stock one.<br>
Check the handler file for connect_signals function ('initialize_connect_signals(self)') or else use Gscreen stock one.<br>
Check the handler file for widgets function ('initialize_widgets(self)') or else use Gscreen stock one.<br>
Set up messages specified in the INI file.<br>
Tell HAL the Gscreen HAL component is finished making pins and is ready.<br>
If there is a terminal widget in the screen it will print all the Gscreen pins to it.<br>
Sets the display cycle time based on the INI file.<br>
Checks the handler file for 'timer_interupt(self)' function call otherwise use Gscreen's default function call.<br>

## # Other examples
<b>Here is another screen: it's GTK widgets placed on top of an image file:</b><br>
The axes DROs in this pic are actual numbers from a running <nowiki>LinuxCNC</nowiki><br><br>
![gscreen-mapped2.png]({{ site.baseurl }}/images/gscreen-mapped2.png)
