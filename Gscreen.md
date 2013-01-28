# Gscreen Development / Docs
Gscreen is a screen for running gcode in linuxcnc.<br>
The mandate for it's development is a more natural screen for machinists and relative ease of customization<br>
I'm open to suggestions and code patches - send them to the linuxcnc dev maillist or post on the forum<br>
 
<toc><br><br>
![gscreen_mn.png]({{ site.baseurl }}/images/gscreen_mn.png)

## # Programming Features
programmed in python - powerful and easy to read language<br>
uses GTK screen widgets - GTK is common, powerful, supports GLADE, has lots of examples and looks natural in Ubuntu <br>
uses GLADE for screen layout - GLADE is a point and click screen widget editor -you can easily edit the layout with out programming.<br>
uses GLADEvcp widgets - GLADEvcp widgets are designed for machine control and include hooks for HAL pins<br>
Theme-able - GTk screens can have themes just like the desktop. It changes the look and feel of the screen. Themes can be edited separately<br>

## # Operational Features
Designed with a touch screen in mind though keyboard is needed for MDI and Gcode editing so far.<br>
has a graphical display of the tool movement like AXIS (it use some of the same code)<br>
can have two display screens (monitors)<br>
Can edit Gcode on screen<br>
supports XYZA mills and XZ lathes with the default screen - using a custom screen all 9 axis are available<br>
Hoping for a more natural industrial look and feel<br>
supports embeded windows such as webcams<br>
has two user message systems that can be accessed from HAL pins the error status line on top and a dialog system.<br>

![gscreen3.png]({{ site.baseurl }}/images/gscreen3.png)
## # Manual Mode Layout
### # Estop
In the top right you will see the Estop button with two LEDs.<br>
Press once to get out of Estop, again to turn the machine on, and again to Estop /Machine off<br>
### # Mode
On the bottom right is the mode button<br>
This switches between Manual, MDI and Auto mode.<br>
Each one has different button options that will show up.<br>
### # Menu Level
The Menu button is right close to the bottom<br>
Double clicking this will switch the Main screen from the running, preference and debugging screens<br>
at this time you can also switch between these tabs at the upper left (you can see the tabs showing)<br> 
when in auto mode single clicking this will switch the center tab window between any available tabs<br>
Any optionally loaded tab programs will be shown here<br>
### # Overrides
This button is on the right near the bottom<br>
pressing this changes the horizontal action buttons along the bottom for selecting an override to change<br>
Use the vertical action buttons to change the settings<br>
The + and - buttons will raise/lower the rate by 5%<br>
the zero button will zero the rate<br>
The set button will set the rate to the closes whole percent of the entry spinbox<br>
click the override button again to return to the main screen<br>
### # Graphics
This brings up the graphic screen options on the bottom action buttons<br>
### # Entry spinbox
This is on the top right<br>
Used for setting Axis origin and overrides<br>
Double clicking this will bring up a calculator entry dialog<br>
While the calculator is showing, the entry spinbox is ignored and the calculator display will be used<br>
If you close the calculator with the accept button the shown display will be copied to the entry spinbutton<br>
Closing with the cancel button will set the entry spin button with the original value<br>
### # Error status
At the top left<br>
This displays the last error linuxcnc or Gscreen detected<br>
User messages can be display here<br>
These will not be cleared unless the clear button is pressed<br>
The clear button only clears the last message, any previous messages will show<br>
error messages will also be displayed with desktop notification bubble<br>
### # Tool Info
On the top to the right<br>
This displays the current active tool number and the active user coordinate system<br>
### # Axis selection buttons
Allows selection of individual axis for setting of origin,jogging etc<br>
Some actions allow multiple axis to be selected some don't eg. zeroing the origin does jogging does not,<br>
### # Vertical action buttons
On the right side<br>
In general these don't change much but allow actions dependent on other selections<br>
there are buttons to zero and set-to-entry's-number 
### # Horizontal action buttons
These change a lot depending on mode and selection buttons<br>
### # Graphics window
The graphics window can be double clicked to hide/show the DRO/axis selection buttons<br>
The mouse, touchscreen and/or buttons can be used to pan/rotate the view<br>
When the DRO/axis selection buttons are hidden the graphics screen's DRO is shown on the left<br>
The offsets can also be shown by selecting that option in the preference screen<br>
Different views and clean up of the plot can be selected by pressing the graphics selection button on the right near the bottom<br>
### # DRO
Beside the Axis selection buttons<br>
This displays the absolute / relative and distance to go values for each axis<br>
You can select which one is displayed in large text be pressing the toggle readout button<br>
The color of the text can be selected in the preference screen<br>
Absolute is the machine coordinates<br>
Relative is the current user coordinate system position<br>
DTG is the distance between where the axis is now and where it has been asked to go to <br>

## # Preference menu Page
![gscreen_pref.png]({{ site.baseurl }}/images/gscreen_pref.png)

The preference page records your choices in a hidden file on your home folder (.gscreen_preferences)<br>
most are self explanatory though hiding the pointer put you in touchscreen mode - which changes some behaviour<br> 


## # Debug menu page
![gscreen_debug.png]({{ site.baseurl }}/images/gscreen_debug.png)

The debug page allows one to issue terminal commands (such as halcmd commands), launch HAL meter and other debugging / investigative tools.

## # Tool Editor
![gscreen-tooledit.png]({{ site.baseurl }}/images/gscreen-tooledit.png)

This allows you to make changes to the tool file.<br>
Pressing the style button toggles between lathe specific info and all info.<br>
to edit a line, press the select check box of the tool you wish to edit.<br>
Press the apply button to save the changes, if the apply button is desensitized then linuxcnc cannot register the changes at that moment<br>
Reload will force tooledit to check for changes in the toolfile that may have come from running a gcode file.<br>

## # Manual Mode
In this mode You can:<br>
-Home the machine<br>
-set or zero the origin<br>
-Toggle the DRO readout<br>
-select jog mode.<br>
In jog mode you can jog individual axis with the on screen buttons at the current jog rate<br>
or you can move directly to a position by inputting a number and pressing the 'move to' button<br>
You can start the spindle turning by selecting the fwd or revs buttons (starts at 100 RPM)<br>
If you select the spindle button then pressing the + or - button will change the speed +- 100 RPM<br>
pressing the red stop button (or deselecting the direction button) will stop the spindle <br>
pressing the set at button will set the RPM at the current entry number<br>
There are HAL pins related to jogging that can be used to select a MPG/axis for jogging.<br>
set the overrides including jog increments / continuous speed<br>
-turn the coolants on and off<br>

At anytime you can:<br>
-estop or start the machine<br>
-bring up the calculator (double click the spinbutton in the upper right)<br>
-adjust the overrides<br>
-adjust the view of the graphics plot<br>
-move to a different menu screen<br>
-move to a different mode (MDI or Auto) as long as you have finished homing<br>

## # MDI Mode
-run mdi command by typing them in the MDI text entry and pressing the checkmark<br>

## # Auto Mode
For running CNC g code programs<br>
Horizontal buttons:<br>
-you can load a new file by clicking the file folder. filter programs can be loaded too<br>
-you can set/unset optional block and optional stop<br>
-if you have edited the gcode you can save or save-as the changes (in fact you must save the changes to register them)<br>
-You can reload the graphics plot<br>
-by pressing the next tab you will cycle through the tab_box tabs<br>
Vertical buttons:<br>
-you can stop, start, pause and single-step the program.<br>
-The full graphics button toggles hiding the DRO and gcode display panels (which enlarges the graphics panel)<br>
-By pressing the edit button the Gcode display enlarges and one can edit it. You have to save the changes for linuxcnc to register the changes<br>
-Overrides, graphic views and menu level can be adjusted at anytime.<br>
 
## # Embedded Programs
![gscreen-embeded2.png]({{ site.baseurl }}/images/gscreen-embeded2.png)
<br>
You can embed programs into gscreen just like AXIS and TOUCHY<br>
The syntax is slightly different and you can embed in notebooks tabs as well as hbox and vboxs<br>
<br>

EMBED_TAB_NAME = Embedded 1<br>
EMBED_TAB_LOCATION = vcp_box<br>
EMBED_TAB_COMMAND = gladevcp -x {XID} -t Redmond vcp_box.glade<br>
<br>
EMBED_TAB_NAME = Embedded 2<br>
EMBED_TAB_LOCATION = notebook_mode<br>
EMBED_TAB_COMMAND = gladevcp -x {XID} -t Redmond gladevcp-test.ui<br>
<br>
TAB_NAME is the label if yousing a notebook tab<br>
TAB_LOCATION is the widget name in the glade file<br>
COMMAND works the same as the other screens<br>
<br.
There is a sample INI file in sim/gscreen<br>
 
## # user message dialogs
![gscreen-message1.png]({{ site.baseurl }}/images/gscreen-message1.png)
<br>
Gscreen can build simple HAL pin controlled dialog messages<br>
You can have the message display as a separate dialog box or just in the status bar or both<br>
Ok dialogs require the user to acknowledge them<br>
This will set a HAL pin to relay the acknowledgement<br>
status messages will display in the status bar when the HAL pin is set true<br>
<br>
MESSAGE_BOLDTEXT = NONE<br>
MESSAGE_TEXT = This is a statusbar test<br>
MESSAGE_TYPE = status<br>
MESSAGE_PINNAME = statustest<br>
<br>
MESSAGE_BOLDTEXT = NONE<br>
MESSAGE_TEXT = This is an ok dialog test<br>
MESSAGE_TYPE = okdialog<br>
MESSAGE_PINNAME = okdialogtest<br>
<br>
MESSAGE_BOLDTEXT = NONE<br>
MESSAGE_TEXT = This is an yes/no dialog test<br>
MESSAGE_TYPE = yesnodialog<br>
MESSAGE_PINNAME = yesnodialogtest<br>
<br>
## # two monitor support
By building glade file for the second screen (gscreen2.glade), there are options to move it to the second monitor<br>
if using a touch screen you must limit the touch screen to it's monitor - search the web for touchscreen calibration<br>

## # Installation

Here we will cover the basics of using Gscreen in linuxcnc.<br>

* INI file
* * [DISPLAY] section
* ** DISPLAY = gscreen<br>There are options -c skinname and -d<br>-c skinname tells Gscreen to search for a custom GLADE screen file and custom handler file with the name skinname. ( skinname can be anyname )<br>The files searched for would be skinname.glade, skinname2.glade, and skinname_hander.py<br>If either of the skinnname glade file are missing the standard files will be used.<br>-d  tells Gscreen to print extra debug messages to the terminal.<br>

* ** PREFERENCE_FILE_PATH = ~/.gscreen_preferences<br> Allows one to specify the path and name of the preference file to use, otherwise all gscreens use the default one showm. the . at the beginning makes it a hidden file.<br>

* ** CYCLE_TIME = 100<br> The update time of Gscreen in milliseconds. Too low of a number uses too much CPU time making the screen laggy, too high makes it out of date.<br>50 is the minimum, there is no checked maximum. If this is missing 100 is the default<br>

* ** MAX_LINEAR_VELOCITY = 1.2<br>The maximuim velocity that the machine can be continuously JOGGED at<br>

* ** DEFAULT_LINEAR_VELOCITY = .25<br>T deafult spped the machine will be continuously JOGGED at<br>

* ** INCREMENTS = 1 in, 0.1 in, 10 mil, 1 mil, 1mm, .1mm, 1/8000 in<br> list of incremental jogging rates - note metric and imperial are accepted<br>

* ** MAX_SPINDLE_OVERRIDE = 1.25<br>Represents percentage of maximum override  eg this is 125% of specified speed.<br>

* ** MIN_SPINDLE_OVERRIDE =.75<br>Represents percentage of minimum override. eg this is 75% od specified speed<br>

* ** MAX_FEED_OVERRIDE = 2.0<br>Represents percentage of maximum override  eg this is 200% of specified speed.<br>

* ** LATHE = 1<br> Used to select if the display is used for a lathe. It is ok to have this missing, it's then assumed false.<br? 

* ** TOOL_EDITOR

* ** GEOMETRY = <br>Used by the gremlin plotter to select how the rotary axis will be displayed<br> 

* * [TRAJ]

* ** COORDINATES= <br> List of axis that are to be displayed.<br>

* ** MAX_VELOCITY=<br>Maximum Velocity of the machine, used to calculate velocity override<br> 

* ** LINEAR_UNITS=<br>Used to set machine's native units<br>

* ** ANGULAR_UNITS

* * [EMCIO]

* ** TOOL_TABLE

* * [HAL]

* ** POSTGUI =

* HAL Pins
Gscreen usually exports a these HAL pins:<br>
If you are using a custom screen or handler file thes pins may be present but not functional, may not be present at all or other pins will be present.<br>
The manual tool change pins will always be available<br>

This pins are self explanatory - other then they can be unselected in Gscreen:<br>
<b>gscreen.flood-coolant.out</b><br>
<b>gscreen.mist-coolant.out</b><br>
These can be selected in Gscreens preference file<br>
Together this allows 4 coolant options<br>
This was a request from my main tester if you were wondering why<br>
<b>gscreen.aux-coolant-m7.out</b><br>
<b>gscreen.aux-coolant-m8.out</b><br>

Ignore these:<br>
gscreen.button_h1_0<br>
gscreen.button_h1_0-not<br>

Jog enable for each axis - will be true when both jogging mode and the axis button has be selected<br>
Jog enable will be true when in manual and jogging mode<br>
jog increment is the current jog increment selected in Gscreen - useful for MPG jogging<br>
<b>gscreen.jog-enable-x.out</b><br>
<b>gscreen.jog-enable-y.out</b><br>
<b>gscreen.jog-enable-z.out</b><br>
<b>gscreen.jog-enable.out</b><br>
<b>gscreen.jog-increment.out</b><br>

These are for selecting an mpg counter to update the override rates - see halui<br>
<b>gscreen.f-override-enable-out</b><br>
<b>gscreen.s-override-enable-out</b><br>
<b>gscreen.mv-override-enable-out</b><br>

Ignore this pin:<br>
gscreen.s_display<br>
This is from the second screen sample spindle readout -float<br>
<b>gscreen.s_display2</b><br>
Connect to this to have the spindle at speed LED light up -bit<br> 
<b>gscreen.spindle-at-speed</b><br>
This is the pin to connect to for the spindle speed bar display -float<br>
<b>gscreen.spindle-readout.in</b><br>

These are for using the manual-toolchange message dialog:<br>
<b>gscreen.change-tool</b><br>
<b>gscreen.tool-changed </b><br>
<b>gscreen.tool-number </b><br>
<br>
There will be more pins if you use other options such as user messages, or custom screens with extra gladevcp widgets<br>
If you use embedded gladevcp panels their pinname will be different.<br>
When first started Gscreen prints it"s available HAL pins on it's debug page.<br>

## # Customization options

![gscreen_custom1.png]({{ site.baseurl }}/images/gscreen_custom1.png)<br>
[Gscreen Customization](Gscreen_Customization.html)<br>
This is rapidly evolving...:<br>
One thing to remember is if you use a custom screen option YOU are responsible for fixing it (if required) when updating linuxcnc.<br>

* Local Glade files
if present, local glade files in the config folder will be loaded instead of the stock glade files<br>
There is a switch to set set the base name -c name or if you name them gscreen.glade you don't need the switch <br><br>
Note when making changes it is far easier to add widgets then subtract widgets and still have the screen work properly<br>
making objects 'not visible' is one way to change the display without getting errors - this won't always work some widgets will be set visible again<br>
Changing the names of gscreens regular widgets is probably not gonna work well either - but moving a widget while keeping the name is usually workable<br>
You can now tell Gscreen to just load the glade file and not connect it's internal signals to it - This allows gscreen to load any GTK builder saved glade file<br>
This means you can display a completely custom screen<br>

* handler files
If present a handler file named gscreen_handler.py (or skinname_handler.py if using the switch) will be loaded and registered<br>
only one file is allowed<br>
There is a sample config called gscreen-gaxis<br>
please see the gladevcp write-up about handler files<br><br>
Here is gaxis and it's handler file:<br>
![gscreen-gaxis1.png]({{ site.baseurl }}/images/gscreen-gaxis1.png)
![gaxis_handler1.png]({{ site.baseurl }}/images/gaxis_handler1.png)
![gaxis_handler2.png]({{ site.baseurl }}/images/gaxis_handler2.png)
<br>
There are special functions Gscreen checks the handler file for.<br>

* <b>initialize_widgets(self):</b><br> You can use this to set up any widgets and or call Gscreen's widget initialization function by adding 'self.gscreen.initialize_widgets' or add 'pass' so no widgets are initialized.<br>Gscreen's default initialization call now actually calls many separate functions. If you wish to incorporate some of those widgets then just call those functions directly. 

* <b>initialize_pins(self):</b><br>Same idea for this - it initializes HAL pins

* <b>periodic(self)</b><br>This is called every 50 milliseconds - use it to update your widgets/HAL pins. you can call Gscreen regular periodic afterwards too, self.gscreen.update_position() or just add pass to not update anything.<br>Gscreen's default initialization call now actually calls many separate functions. If you wish to incorporate some of those widgets then just call those functions directly.

* <b>connect_signals(self,handlers):</b><br>Same idea again. If you are using a completely different screen the default Gscreen you must add this or gscreen will try to connect signals to widgets that are not there. Gscreen's default function is called with self.gscreen.connect_signals(handlers) If you wish to just add extra signals to your screen but still want the default ones call this first then add more signals. If you signals are simple (no user data passed) then you can also use the GLADE signal selection in the GLADE editor.

* <b>on_tool_change(self,widget)</b><br> You can use this to override the manual tool change dialog -this is called when 'gscreen.tool-change' changes state.

* <b>dialog_return(self,widget,displaytype,pinname):</b><br> use this to override any user message or manual tool change dialog. Called when the dialog is closed

<b>Here is another screen : it's GTK widgets placed on top of a image file:</b><br>
The axes DROs in this pic are actual numbers from a running linuxcnc<br><br>
![gscreen-mapped2.png]({{ site.baseurl }}/images/gscreen-mapped2.png)
