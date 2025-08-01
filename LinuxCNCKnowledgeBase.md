<html><img style="float:right" src="http://wiki.linuxcnc.org/uploads/chips-170.png"></html>
[Bienvenidos en Espanol](Bienvenidos_en_Espanol.html)
# Welcome to the community maintained website of the <nowiki>LinuxCNC</nowiki> Project
# Notice the wiki password has changed: See [BasicSteps](BasicSteps.html)
# Table of Contents

* [LinuxCNCVersion2|About LinuxCNC](LinuxCNCVersion2|About_LinuxCNC.html) - Description
* * [HardwareDesign](HardwareDesign.html) linuxcnc's hardware design model explained
* Getting Started
* * [Hardware Requirements](Hardware_Requirements.html) - what kind of PC can you use?
* * [LinuxCNC Supported Hardware](LinuxCNC_Supported_Hardware.html) - hardware that works with <nowiki>LinuxCNC</nowiki>
* * [Latency-test](Latency-test.html) - real-time performance database
* * Installing <nowiki>LinuxCNC</nowiki> - [https://linuxcnc.org/docs/stable/html/getting-started/getting-linuxcnc.html](https://linuxcnc.org/docs/stable/html/getting-started/getting-linuxcnc.html)
* * [Buildbot -get pre official-release bugfixes](http://buildbot.linuxcnc.org/)
* * Building <nowiki>LinuxCNC</nowiki>  from source - [http://linuxcnc.org/docs/master/html/code/building-linuxcnc.html](http://linuxcnc.org/docs/master/html/code/building-linuxcnc.html)

* Links
* * [Tutorials](Tutorials.html) - Links to tutorials and <nowiki>LinuxCNC</nowiki> guides
* * [Videos](Videos.html) - <nowiki>LinuxCNC</nowiki> controlled machines in action
* * [Case Studies](Case_Studies.html) - example machines run by <nowiki>LinuxCNC</nowiki>

* Documentation 
* * <nowiki>LinuxCNC</nowiki> Manuals (Current, Future, Older versions) Page: [http://www.linuxcnc.org/docs/](http://www.linuxcnc.org/docs/)
* * [Authors](Authors.html) - People working on the wiki (hint: we always need more)
* * Contributing to formal <nowiki>LinuxCNC</nowiki> documentation:
* ** [Translation](Translation.html) Translating <nowiki>LinuxCNC</nowiki> Documentation
* ** [Internationalization](Internationalization.html) Translating po files used by GUIs
* ** <nowiki>Documentation about the LinuxCNC documentation toolchain</nowiki> [BeyondWikiToo](BeyondWikiToo.html)
* * [BasicSteps](BasicSteps.html) shows how to edit the wiki to add new info

* Communication
* * Mailing list for users: [emc-users](https://lists.sourceforge.net/lists/listinfo/emc-users)
* ** [Sourceforge archive](http://sourceforge.net/mailarchive/forum.php?forum_name=emc-users) (unreliable)
* ** [Gmane.org archive](http://gmane.org/info.php?group=gmane.linux.distributions.emc.user) (better)
* * Mailing list for developers: [emc-developers](https://lists.sourceforge.net/lists/listinfo/emc-developers)
* ** [Gmane.org archive](http://dir.gmane.org/gmane.linux.distributions.emc.devel)
* * commit mailing list: [emc-commit](https://lists.sourceforge.net/lists/listinfo/emc-commit)
* * Bug and Feature [Trackers](Trackers.html)
* * IRC: #<nowiki>LinuxCNC</nowiki> and #<nowiki>LinuxCNC-devel</nowiki> on irc.libera.chat
* ** Searchable IRC archives: [Austria](http://LinuxCNC.mah.priv.at/irc/) [Russia](http://psha.org.ru/irc/)
* ** Occasional meetings are held in #linuxcnc-meet.  See [MeetingsOnIRC](MeetingsOnIRC.html) for more information.
* * Forums
* **[LinuxCNC Forum on linuxcnc.org](http://forum.linuxcnc.org/)
* **[CNCZone LinuxCNC Forum](http://www.cnczone.com/forums/forumdisplay.php?f=125)
* **[Russian LinuxCNC Forum and wiki](http://www.cnc-club.ru)

* [Configuring LinuxCNC](Configuring_LinuxCNC.html) - how to make it fit your needs
* * Sample Configurations
* ** [TB6560](TB6560.html) - cheap stepper boards from China
* ** [Rot4thaxiskins](Rot4thaxiskins.html) - configuration of a 3 axis machine with an additional rotatory axis
* * Stepper specific info
* ** [TweakingSoftwareStepGeneration](TweakingSoftwareStepGeneration.html) - a good discussion to assist in setting up software stepping
* ** [Stepper Drive Timing](Stepper_Drive_Timing.html) - Step and Direction timing charts
* ** [Steppers with encoders](Steppers_with_encoders.html) - jlmjvm's story
* ** [Stepper Formulas](Stepper_Formulas.html)
* ** [Stepper Motor Speed Limitations](Stepper_Motor_Speed_Limitations.html)
* ** [Mechanical Spreadsheet](Mechanical_Spreadsheet.html) - Spreadsheet to assist with choosing steppers
* * Servo specific info
* ** [Tuning LinuxCNC/HAL PID loops](Tuning_LinuxCNC/HAL_PID_loops.html)
* ** [PWM_Servo_Amplifiers](PWM_Servo_Amplifiers.html)
* ** [Servo_Tuning_Detail_How To](Servo_Tuning_Detail_How_To.html)
* * Advanced Configuration:
* ** Touch Screens
* *** [Debian Wheezy](Debian_Wheezy.html) - How to install and calibrate a Touch Screen with Debian Wheezy.
* ** [Kinematics](Kinematics.html)
* *** [Parameters for kinematics](Parameters_for_kinematics.html) - How to pass parameters to kinematics
* ** [Homing and Limit Switch](Homing_and_Limit_Switch.html) - Comparison of different Home and Limit Switch Configurations
* ** GUI Tutorial
* *** [Glade3, Python Tutorial](http://www.gnipsel.com/glade/index.html) Good to do this tutorial before creating a Custom Gui
* *** [Creating a Custom Gui Tutorial](http://www.gnipsel.com/linuxcnc/gui/index.html) Using Glade3, <nowiki>GladeVCP</nowiki>, Python
* ** GUI Add-ons
* *** [GladeVcpSetup](GladeVcpSetup.html) Glade Virtual Control Panel Setup
* *** [GladeVCPprogramming](GladeVCPprogramming.html) Glade Virtual Control Panel Programming
* *** [HalWidgets](HalWidgets.html) Glade HAL Widgets
* *** [ActionWidgets](ActionWidgets.html) Glade Action Widgets
* *** [pyVCP](pyVCP.html) HAL visual control panel in Python
* *** [Halui](Halui.html) - How to use the HAL User Interface
* *** [GTK Themes](GTK_Themes.html) have Touchy and Gladevcp panels look different then the desktop theme
* ** Control pendants and add-ons
* *** [Using X11 joystick driver](Using_X11_joystick_driver.html) - Make joypad to send hotkeys to axis
* **** [spindleoverride](spindleoverride.html) - How to add a hardware quadrature encoder to control spindle speed override
* *** [LxCVisionHandbox](LxCVisionHandbox.html) A DIY Pendant with Handwheel and Touchscreen 
* *** Adding external controls
* **** [[Hidcomp](http://hidcomp.sourceforge.net/)] Connect complex USB controls to HAL
* **** [Hooking up a MPG Pendant](Hooking_up_a_MPG_Pendant.html)
* **** [Adding inputs with USB Arcade Joystick interface](https://git.cnckloon.nl/PeterT/CNCMachine/wiki/Joystick-USB) 
* **** [Hooking up a jogwheel](http://www.anderswallin.net/2006/11/jogging-LinuxCNC/)
* **** [Using a joypad to jog and control spindle speeds](Using_a_joypad_to_jog_and_control_spindle_speeds.html)
* **** [Super simple method for controlling with a USB joypad](Super_simple_method_for_controlling_with_a_USB_joypad.html)
* **** [A new approach for using joypads with LinuxCNC](A_new_approach_for_using_joypads_with_LinuxCNC.html)
* **** [Simple Remote Pendant](Simple_Remote_Pendant.html) using Halui and Hal_input
* **** [Adding More Controls to Simple Remote Pendant](Adding_More_Controls_to_Simple_Remote_Pendant.html)
* **** [Jogging with buttons on a pendant](Jogging_with_buttons_on_a_pendant.html) using Halui
* **** [Adding Custom MDI buttons](Adding_Custom_MDI_buttons.html)
* **** [One Button Toggle](One_Button_Toggle.html) for flood etc on pendents or pyVCP the easy way
* **** [One Button Run/Resume](One_Button_Run/Resume.html) to either start a program or resume a paused program
* **** [Parallel Port Tester](Parallel_Port_Tester.html) To test I/O on the parallel port
* **** [About Charge Pumps](About_Charge_Pumps.html) Overview of Pump and Buckets
* **** [Using a XHC-HB04 wireless MPG Pendant](Using_a_XHC-HB04_wireless_MPG_Pendant.html)
* *** [vismach](vismach.html) - fancy 3d machine simulator
* ** Running <nowiki>LinuxCNC</nowiki> over network
* *** [Running Multiple User Interfaces](Running_Multiple_User_Interfaces.html)
* *** [emcrsh](emcrsh.html) Telnet text interface to <nowiki>LinuxCNC</nowiki>
* *** [halrmt](halrmt.html) Telnet text interface to HAL
* ** Classic Ladder: adding a software PLC
* *** [ClassicLadder](ClassicLadder.html) -on-line docs for version 7.100 (<nowiki>LinuxCNC</nowiki> 2.1 - 2.2.8) 
* *** [ClassicLadder ver 7.124](ClassicLadder_ver_7.124.html) - new version includes userspace MODBUS (<nowiki>LinuxCNC</nowiki> 2.3.0 - on)
* *** [ClassicLadderExamples](ClassicLadderExamples.html) -examples of ladder and sequential programs such as turret indexing
* *** [Sample HAL and [ClassicLadder](Sample_HAL_and_ClassicLadder.html)](ClassicLadder](Sample_HAL_and_ClassicLadder.html).html) - examples of using Classic Ladder to control e-stop and lube pump
* *** [Basic Ladder Logic](Basic_Ladder_Logic.html) - discussion of general ladder programming  
* ** Spindle control:
* *** [Analog Spindle Speed Control](Analog_Spindle_Speed_Control.html) Using the Mesa 5i20/7i33 to control spindle speed
* *** [SpindleOrientation](SpindleOrientation.html) Spindle Orientation
* *** [SpindleOrient](SpindleOrient.html) Spindle Orientation Chart
* *** [Closed Loop Spindle Speed Control](Closed_Loop_Spindle_Speed_Control.html)
* *** [VFD_Modbus](VFD_Modbus.html) Using MODBUS for a VFD
* ** Lubrication:
* *** [CentralizedLubricator](CentralizedLubricator.html) Willey Vogel/SKF Centralized Lubricator 
* ** Touch probes:
* *** [Preventing probe crashes using HAL](Preventing_probe_crashes_using_HAL.html)
* *** [Touch_Probe](Touch_Probe.html) - Using and building a Touch Probe
* *** [single button touch-off](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?ClassicLadderExamples#Single_button_probe_touchoff) using a touch-off plate (or probe) for setting Z origin.
* *** [AcceleroMeter + Fourier transform Tool Height Detection](AcceleroMeter_+_Fourier_transform_Tool_Height_Detection.html)
* ** Interface Electronics:
* *** [Shift Register Port Expander](Shift_Register_Port_Expander.html) - Using shift registers to add additional I/O pins
* ** GUI:
* *** [BackToolLathe](BackToolLathe.html) - Changing Axis to display for a lathe with back tools.
* ** Tool changing:
* *** [Tool Changes](Tool_Changes.html) - Installing and Using the Manual Tool Changer
* *** [RackToolChanger](RackToolChanger.html) - Configuring <nowiki>LinuxCNC</nowiki> to use Rack Tool Changer
* *** [ManualToolChangeMacro](ManualToolChangeMacro.html) - Jogging while paused
* ** Gaining accuracy:
* *** [Screw Compensation](Screw_Compensation.html) - Using a comp file
* *** [combining two feedback devices on one axis](combining_two_feedback_devices_on_one_axis.html) eg a rotary encoder on motor and a linear encoder on machine
* ** Other uses of <nowiki>LinuxCNC</nowiki>:
* *** [m5i20_laser](m5i20_laser.html) - Another example of using halvcp and M5i20 board
* *** [rapid prototyper CNCZone](http://www.cnczone.com/forums/linuxcnc_formerly_emc2/95045-emc2_working_perfectly_controlling_3d.html)
* *** [LinuxCNCRepStrap 3d printer](http://objects.reprap.org/wiki/Builders/LinuxCNCRepStrap)
* ** Camera based edge finder integration
* *** [Campy for Wheezy](Campy_for_Wheezy.html)
* *** [Adding camview](Adding_camview.html)
* *** [Adding digital zoom to camview-emc](Adding_digital_zoom_to_camview-emc.html)
* ** MESA Bitfile Configuration
* ***[Editing MESA Bitfiles](Editing_MESA_Bitfiles.html)
* ***[Editing MESA Bitfiles Spartan2](Editing_MESA_Bitfiles_Spartan2.html)
* ***[Recover Corrupt/Blank EEPROM 5i24,6i24,7i24, 6i25](Recover_Corrupt/Blank_EEPROM_5i24,6i24,7i24,_6i25.html)
* ** Remapped G-codes
* *** Mill Codes
* *** Lathe Codes
* **** [G74 - Peck Drilling / Face Grooving](G74_-_Peck_Drilling_/_Face_Grooving.html)
* *** Common
* * HAL: controlling the world
* ** [HAL Components](HAL_Components.html) - Custom realtime components, i.e. and2, or2, not, mux2 etc.
* ** [ContributedComponents](ContributedComponents.html) - Components add new capabilities to HAL
* ** [ContributedHalFiles](ContributedHalFiles.html) -- .hal files combine Components in useful ways
* ** [Eagle2HAL|Use Eagle CAD Schematics editor to configure HAL](Eagle2HAL|Use_Eagle_CAD_Schematics_editor_to_configure_HAL.html)
* ** [Halitosis](Halitosis.html) A total configuration system creates stepper/servo configs from DENAVIT-HARTENBERG definitions and pin outputs and create full vismach simulation and machine configs, editor to configure HAL
* * User Configurations:
* ** [MillSetup](MillSetup.html) Notes on Limits, Home, Work Offsets, Tool Length Offsets, and Touch Off in <nowiki>LinuxCNC</nowiki> 
* ** [KX3](KX3.html) A simple howto for a Sieg KX3 mini-mill
* ** [GantryPlasmaMachine](GantryPlasmaMachine.html) An example of a trivkins gantry machine
* ** [JY5300 MHC2](JY5300_MHC2.html) An setup for mini-mill/3D with JY5300-2 controller with MHC2 handwheel pendant
* * [Internationalization](Internationalization.html) - run <nowiki>LinuxCNC</nowiki> in your language
* * [Suppliers](Suppliers.html) - Parts and Raw Materials suppliers

* [Using LinuxCNC](Using_LinuxCNC.html) - how to properly use it
* * One-page [G-code quick reference](http://linuxcnc.org/docs/html/gcode.html) [Version française (html)](http://linuxcnc.org/docs/html/gcode_fr.html)
* * [CoordinateSystems](CoordinateSystems.html) - Understanding Coordinate Systems and Offsets
* * [G code Tutorials](G_code_Tutorials.html)
* ** [G code Tutorial](http://www.gnipsel.com/linuxcnc/g-code/index.html) A step by step tutorial from the beginning.
* ** [Understanding G-Code](Understanding_G-Code.html) - A tutorial on writing your own G-Code
* * [Simple LinuxCNC G-Code Generators](https://github.com/linuxcnc/simple-gcode-generators) - Facing, Pockets, Drill Patterns Etc.
* * [GWiz - A Gcode Wizard Framework](GWiz_-_A_Gcode_Wizard_Framework.html)
* * [Example G-Code Programs](Example_G-Code_Programs.html) - Some examples of how to do things with G-Code.
* * [Using Gedit to aid in creating Gcode](Using_Gedit_to_aid_in_creating_Gcode.html)
* * [Cam](Cam.html) programs
* * [Converting Tools ](Converting_Tools_.html) simple pythons to convert your NC-Code ex. inchtometric
* ** [LinesToArcs](LinesToArcs.html) Convert G1 line segments to G2/G3 arcs.

* * Advanced examples of using <nowiki>LinuxCNC</nowiki>:
* ** [GcodeInfo](GcodeInfo.html) - Things you might want to know about G-Codes
* ** [Oword](Oword.html) - G-Code Owords - loops, conditionals and subroutines
* ** [Mword](Mword.html) - G-Code relating to M words
* ** [M100-199](M100-199.html) - M codes to call an external program
* ** [CustomMcodesToHal](CustomMcodesToHal.html) - Custom M Codes to Hal
* ** [G12-13](G12-13.html) - Circular Pocketing Hass like subroutines for <nowiki>LinuxCNC</nowiki>
* ** [G150](G150.html) - Rectangular Pocketing Hass like subroutines for <nowiki>LinuxCNC</nowiki>
* ** [HAL Components](HAL_Components.html) - Custom realtime components, i.e. and2, or2, not, mux2 etc.
* ** [ElectricalDischargeMachining](ElectricalDischargeMachining.html)
* ** [Plasma](Plasma.html) - Examples of things relating to plasma tables
* ** [TrajectoryControl](TrajectoryControl.html)
* ** [Lathe Advanced Features](Lathe_Advanced_Features.html)
* ** [Rigid Tapping](Rigid_Tapping.html)
* ** [Rastering with a Laser](Rastering_with_a_Laser.html)
* * Advanced extensions of <nowiki>LinuxCNC</nowiki>:
* ** [LaserBeamCompensation](LaserBeamCompensation.html)
* * [ToolTable](ToolTable.html)

* [TroubleShooting](TroubleShooting.html) - what to check if something fails
* * [Hardware Problems](Hardware_Problems.html) - known hardware with problems and possible fixes
* * [Latency-test](Latency-test.html) - real-time performance database
* * [FixingSMIIssues](FixingSMIIssues.html) - fixing SMI issues that cause high latency
* * [StepMotorWireIdentification](StepMotorWireIdentification.html) - Stepper Wire Identification
* * [Diagnosing Hardware](Diagnosing_Hardware.html) - Diagnosing Hardware Problems

* [LinuxCNC Development](LinuxCNC_Development.html) - development related resources
* * [Lncnc 3 Idea Whiteboard](Lncnc_3_Idea_Whiteboard.html) 
* * [GladeVCP Custom Widgets](GladeVCP_Custom_Widgets.html) help with building GTK/Glade widgets for linnuxcnc
* * [source from Git](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Installing_LinuxCNC#Getting_the_source_with_git) getting the source code for development, see [Git](Git.html) on how to use it with the <nowiki>LinuxCNC</nowiki> repository 
* * [ContributedComponents](ContributedComponents.html) - Components add new capabilities to <nowiki>LinuxCNC</nowiki>
* * [MakefileDeMystified](MakefileDeMystified.html) - Info about how to add new source code to compile with <nowiki>LinuxCNC</nowiki>
* * [SPI_Sub-Driver_For_Hostmot2](SPI_Sub-Driver_For_Hostmot2.html)
* * [using HAL in python](using_HAL_in_python.html) Sample of using HAL in python and creating a custom widget in pygtk
* * [Gscreen](Gscreen.html) developing a python/GTK/GLADE based screen
* * [Gremlin](Gremlin.html) Notes on using and modifying this backplot application
* * [gmoccapy](gmoccapy.html) A GUI to be used with touchscreen, based on gscreen
* * [buildyourowndebpackages](buildyourowndebpackages.html) Build your own .deb packages

* Misc stuff
* * [List_Of_CAM_References](List_Of_CAM_References.html)
* * [Coders_For_LinuxCNC-Compatible_CAM](Coders_For_LinuxCNC-Compatible_CAM.html)
* * Editors and tips for using:
* ** [Highlighting_In_Gedit](Highlighting_In_Gedit.html)
* ** [Highlighting in Vim](Highlighting_in_Vim.html)
* * [SPI sub-driver for hostmot2](SPI_sub-driver_for_hostmot2.html)
* * [LinuxCNCRunningInsideVirtualbox](LinuxCNCRunningInsideVirtualbox.html) <nowiki>LinuxCNC</nowiki> runs inside virtualbox 3.2.6
* * [JTAG boundary scan example for a mesanet 7i43](JTAG_boundary_scan_example_for_a_mesanet_7i43.html)
* * [The isolcpus boot parameter and GRUB2](The_isolcpus_boot_parameter_and_GRUB2.html)
* * [Best Wiring Practices](Best_Wiring_Practices.html) This page describes some best wiring practices when wiring up your CNC machine.
* * [Example of New Page](Example_of_New_Page.html) This is an example of how to create a new page
* * [Simulating a hm2_eth driver](Simulating_a_hm2_eth_driver.html) - Component for mocking/stub a hm2_eth driver, e.g. mesacard 7i76e

### Why won't <nowiki>LinuxCNC</nowiki> run on Windows?
#<nowiki>LinuxCNC</nowiki> runs in real-time, to give smooth motion.  This is critical to accuracy and machine life.  Hard real-time is not available on Windows in a price range many can afford... especially those interested in using a PC-based control.
#<nowiki>LinuxCNC</nowiki> is intended to control machine tools.  Machine tools are '''DANGEROUS''' and reliability/consistent behavior is extremely important.  Compared to Windows, few viruses affect Linux. Even without consideration of viruses, Linux is far more stable.
#The above also apply to '''virtual machines (e.g., VMware or Virtual Box) and emulators.'''  It may be possible to trick <nowiki>LinuxCNC</nowiki> to run on a virtual machine but do so at your own risk!
#The above notwithstanding, one can access a running <nowiki>LinuxCNC</nowiki> machine from a Windows machine, e.g., by running a Windows-based VNC client or X11 server. 

(but linuxcnc in "simulator" mode works fine in virtualization products, whether the underlying hardware is Linux or another OS)

----

If you want to add information to this page or add a new page, follow some [BasicSteps.](BasicSteps..html)
