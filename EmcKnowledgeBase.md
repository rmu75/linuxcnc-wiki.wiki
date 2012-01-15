<html><img style="float:right" src="http://wiki.linuxcnc.org/uploads/screen_thumb.png"></html>
# Welcome to the community maintained website of the Enhanced Machine Controller (EMC) Project
# News

## EMC on Ubuntu 10.04 Lucid Lynx
[Official announcement](http://mid.gmane.org/4132D14768A44BE1A70DDE0F1F9B6FF2@AJDESKTOP) of pre-built packages and a Live CD for Ubuntu 10.04 LTS "Lucid Lynx".
### Why are there packages only for 8.04 and 10.04
We have chosen to use 8.04 and 10.04 because they are "long term support" (LTS) releases. If you use an LTS release, you can be sure of support and security fixes from the Ubuntu team for 3-5 years. However, we would be happy to accept and host packages for other versions if a user/developer of emc2 wishes to contribute them.
### Upgrading from Ubuntu 8.04 to 10.04 will remove emc2
If you use the Ubuntu updater to upgrade from 8.04 to 10.04, it will remove the emc2 packages.  After the upgrade, you can install the new packages for 10.04.  Instead of upgrading, we recommend performing a fresh install of 10.04 so that your existing 8.04 setup is retained; after installing emc2 on 10.04, copy your old configuration files and update them if necessary.  This way, if you find that the experimental 10.04 packages do not work as well for you, you can simply return to your working 8.04 system.
## EMC 2.4.7 release
The latest version of EMC is EMC 2.4.7.  [Released|View a list of changes in this release](Released|View_a_list_of_changes_in_this_release.html) [UpdatingTo2.4|Instructions on upgrading from 2.3.x to 2.4.x](UpdatingTo2.4|Instructions_on_upgrading_from_2.3.x_to_2.4.x.html)
## EMC on Ubuntu 8.04 Hardy Heron
[Official announcement](http://permalink.gmane.org/gmane.linux.distributions.emc.user/7179) of pre-built packages and a Live CD for Ubuntu 8.04 LTS "Hardy Heron".  After installing from the CD, [UpdatingTo2.4|upgrade online to emc 2.4](UpdatingTo2.4|upgrade_online_to_emc_2.4.html).
----  

# Table of Contents

* [EmcVersion2|About EMC2](EmcVersion2|About_EMC2.html) - Description
* * [Screenshots](Screenshots.html) - Various screenshots of emc2 and related programs
* * [Videos](Videos.html) - EMC controlled machines in action
* * [Case Studies](Case_Studies.html) - example machines run by EMC
* * [ControlComparisons|Comparisons](ControlComparisons|Comparisons.html) between EMC and other controllers
* * [OldReleases](OldReleases.html) differences between older versions of EMC2
* * [Released](Released.html) differences between versions of 2.4.X
* * [Released 2.5.X](Released_2.5.X.html) differences between versions of 2.5.X

* Getting Started
* * [Hardware Requirements](Hardware_Requirements.html) - what kind of PC can you use?
* * [EMC2 Supported Hardware](EMC2_Supported_Hardware.html) - hardware that works with EMC2
* * [Latency-test](Latency-test.html) - real-time performance database
* * [Installing EMC2](Installing_EMC2.html) - how to get the software
* * [Install To [CompactFlash](Install_To_CompactFlash.html)](CompactFlash](Install_To_CompactFlash.html).html) instruction to install in solid state [CompactFlash](CompactFlash.html) memory.
* * [EMC2_Pure_Simulator](EMC2_Pure_Simulator.html) How to get the simulator version (no realtime)

* [Documentation](Documentation.html) 
* * [FAQ](FAQ.html)
* * The manuals---PDF style:
* ** [EMC Getting Started Guide (PDF) Very Short Guide](http://www.linuxcnc.org/docs/EMC2_Getting_Started.pdf)
* ** [EMC2 User Manual (PDF)](http://linuxcnc.org/docs/EMC2_User_Manual.pdf) [Manuel de l'utilisateur d'EMC2 (French)](http://linuxcnc.org/docs/EMC2_User_Manual_fr.pdf)
* ** [EMC2 Integrator Manual (PDF)](http://www.linuxcnc.org/docs/EMC2_Integrator_Manual.pdf) [Manuel de l'intégrateur d'EMC2 (French)](http://www.linuxcnc.org/docs/devel/EMC2_Integrator_Manual_fr.pdf)
* ** [EMC2 Developer Manual (PDF)](http://www.linuxcnc.org/docs/devel/EMC2_Developer_Manual.pdf)
* ** [HAL User Manual (PDF)](http://www.linuxcnc.org/docs/HAL_User_Manual.pdf) [Manuel de HAL (French)](http://www.linuxcnc.org/docs/devel/HAL_User_Manual_fr.pdf)
* * The manual---HTML style:
* ** [http://www.linuxcnc.org/docs/](http://www.linuxcnc.org/docs/) - Home for automatically generated documentation
* * [QuickStart](QuickStart.html) - A guide to get up and running.
* * [ClassicLadder](ClassicLadder.html) version 7.100 (EMC 2.1-EMC 2.2.9) online docs.
* * [Authors](Authors.html) - People working on the wiki (hint: we always need more)
* * Contributing to formal EMC documentation:
* ** EMC2 V2.4 [BeyondWiki](BeyondWiki.html)
* ** EMC2 V2.5 [BeyondWikiToo](BeyondWikiToo.html)
* * [BasicSteps](BasicSteps.html) shows how to edit the wiki to add new info


* Communication
* * Mailing list for users: [EMC-users](https://lists.sourceforge.net/lists/listinfo/emc-users)
* ** [Sourceforge archive](http://sourceforge.net/mailarchive/forum.php?forum_name=emc-users) (unreliable)
* ** [Gmane.org archive](http://gmane.org/info.php?group=gmane.linux.distributions.emc.user) (better)
* * Mailing list for developers: [EMC-developers](https://lists.sourceforge.net/lists/listinfo/emc-developers)
* ** [Gmane.org archive](http://dir.gmane.org/gmane.linux.distributions.emc.devel)
* * commit mailing list: [EMC-commit](https://lists.sourceforge.net/lists/listinfo/emc-commit)
* * commit RSS Feed: [git RSS](http://cia.navi.cx/stats/project/emc/.rss)
* * Bug and Feature [Trackers](Trackers.html)
* * IRC: #emc and #emc-devel on irc.freenode.net
* ** Searchable IRC archives: [Austria](http://emc.mah.priv.at/irc/) [Russia](http://psha.org.ru/irc/)
* ** #emc [IRC Archive](http://www.linuxcnc.org/irc/irc.freenode.net:6667/emc/)
* ** #emc-devel [IRC Archive](http://www.linuxcnc.org/irc/irc.freenode.net:6667/emcdevel/)
* ** Try the [embedded Java client](http://www.linuxcnc.org/component/option,com_mospjirc/Itemid,8/lang,en/)
* ** [Top_300_Active_User_In_Emc_Irc_Channel| Top 300 active users in EMC IRC channel](Top_300_Active_User_In_Emc_Irc_Channel|_Top_300_active_users_in_EMC_IRC_channel.html)
* ** [Top_200_Host_In_Emc_Irc_Channel| Top 200 hosts in EMC IRC channel](Top_200_Host_In_Emc_Irc_Channel|_Top_200_hosts_in_EMC_IRC_channel.html)
* ** [Top_200_Link_In_Emc_Irc_Channel| Top 200 links in EMC IRC channel](Top_200_Link_In_Emc_Irc_Channel|_Top_200_links_in_EMC_IRC_channel.html)
* * [CIA project statistics](http://cia.vc/stats/project/emc)
* * [Planet-EMC](http://unpy.net/planet-emc/) feed aggregator.
* * Forums
* **[CNCZone EMC Forum](http://www.cnczone.com/forums/forumdisplay.php?f=125)
* **[EMC Forum -Trial on linuxcnc.org](http://www.linuxcnc.org/component/option,com_kunena/)
* **[German EMC Forum](http://www.cnc-ready.at/index.php?option=com_kunena&func=listcat&Itemid=86&lang=de)

* [Configuring EMC2](Configuring_EMC2.html) - how to make it fit your needs
* * Stepper specific info
* ** [TweakingSoftwareStepGeneration](TweakingSoftwareStepGeneration.html) - a good discussion to assist in setting up software stepping
* ** [Stepper Drive Timing](Stepper_Drive_Timing.html) - Step and Direction timing charts
* ** [Steppers with encoders](Steppers_with_encoders.html) - jlmjvm's story
* ** [Stepper Formulas](Stepper_Formulas.html)
* ** [Stepper Motor Speed Limitations](Stepper_Motor_Speed_Limitations.html)
* ** [Mechanical Spreadsheet](Mechanical_Spreadsheet.html) - Spreadsheet to assist with choosing steppers
* * Servo specific info
* ** [Tuning EMC2/HAL PID loops](Tuning_EMC2/HAL_PID_loops.html)
* ** [PWM_Servo_Amplifiers](PWM_Servo_Amplifiers.html)
* * Advanced Configuration:
* ** [Kinematics](Kinematics.html)
* *** [Parameters for kinematics](Parameters_for_kinematics.html) - How to pass parameters to kinematics
* ** [Homing and Limit Switch](Homing_and_Limit_Switch.html) - Comparison of different Home and Limit Switch Configurations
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
* *** Adding external controls
* **** [[Hidcomp](http://hidcomp.sourceforge.net/)] Connect complex USB controls to HAL
* **** [Hooking up a MPG Pendant](Hooking_up_a_MPG_Pendant.html)
* **** [Hooking up a jogwheel](http://www.anderswallin.net/2006/11/jogging-emc2/)
* **** [Using a joypad to move your CNC machine](Using_a_joypad_to_move_your_CNC_machine.html)
* **** [Using a joypad to jog and control spindle speeds](Using_a_joypad_to_jog_and_control_spindle_speeds.html)
* **** [A new approach for using joypads with EMC2](A_new_approach_for_using_joypads_with_EMC2.html)
* **** [Simple Remote Pendant](Simple_Remote_Pendant.html) using Halui and Hal_input
* **** [Adding More Controls to Simple Remote Pendant](Adding_More_Controls_to_Simple_Remote_Pendant.html)
* **** [Jogging with buttons on a pendant](Jogging_with_buttons_on_a_pendant.html) using Halui
* **** [Adding Custom MDI buttons](Adding_Custom_MDI_buttons.html)
* **** [One Button Toggle](One_Button_Toggle.html) for flood etc on pendents or pyVCP the easy way
* **** [Parallel Port Tester](Parallel_Port_Tester.html) To test I/O on the parallel port
* **** [About Charge Pumps](About_Charge_Pumps.html) Overview of Pump and Buckets
* *** [vismach](vismach.html) - fancy 3d machine simulator
* ** Running EMC over network
* *** [Running Multiple User Interfaces](Running_Multiple_User_Interfaces.html)
* *** [emcrsh](emcrsh.html) Telnet text interface to EMC
* *** [halrmt](halrmt.html) Telnet text interface to HAL
* ** Classic Ladder: adding a software PLC
* *** [ClassicLadder](ClassicLadder.html) -on-line docs for version 7.100 (EMC 2.1 - 2.2.8) 
* *** [ClassicLadder ver 7.124](ClassicLadder_ver_7.124.html) - new version includes userspace MODBUS (EMC 2.3.0 - on)
* *** [ClassicLadderExamples](ClassicLadderExamples.html) -examples of ladder and sequential programs such as turret indexing
* *** [Sample HAL and [ClassicLadder](Sample_HAL_and_ClassicLadder.html)](ClassicLadder](Sample_HAL_and_ClassicLadder.html).html) - examples of using Classic Ladder to control e-stop and lube pump
* *** [Basic Ladder Logic](Basic_Ladder_Logic.html) - discussion of general ladder programming  
* ** Spindle control:
* *** [Analog Spindle Speed Control](Analog_Spindle_Speed_Control.html) Using the Mesa 5i20/7i33 to control spindle speed
* *** [SpindleOrientation](SpindleOrientation.html) Spindle Orientation
* *** [Closed Loop Spindle Speed Control](Closed_Loop_Spindle_Speed_Control.html)
* ** Touch probes:
* *** [Preventing probe crashes using HAL](Preventing_probe_crashes_using_HAL.html)
* *** [Touch_Probe](Touch_Probe.html) - Using and building a Touch Probe
* *** [single button touch-off](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?ClassicLadderExamples#Single_button_probe_touchoff) using a touch-off plate (or probe) for setting Z origin.
* *** [AcceleroMeter + Fourier transform Tool Height Detection](AcceleroMeter_+_Fourier_transform_Tool_Height_Detection.html)
* ** GUI:
* *** [BackToolLathe](BackToolLathe.html) - Changing Axis to display for a lathe with back tools.
* ** Tool changing:
* *** [Tool Changes](Tool_Changes.html) - Installing and Using the Manual Tool Changer
* *** [RackToolChanger](RackToolChanger.html) - Configuring EMC2 to use Rack Tool Changer
* ** Gaining accuracy:
* *** [Screw Compensation](Screw_Compensation.html) - Using a comp file
* *** [combining two feedback devices on one axis](combining_two_feedback_devices_on_one_axis.html) eg a rotary encoder on motor and a linear encoder on machine
* ** Other uses of EMC2:
* *** [m5i20_laser](m5i20_laser.html) - Another example of using halvcp and M5i20 board
* *** [rapid prototyper](http://dev.www.reprap.org/bin/view/Main/EmcRepStrap)
* *** [EMCRepStrap 3d printer](http://objects.reprap.org/wiki/Builders/EMCRepStrap)
* * HAL: controlling the world
* ** [HAL Components](HAL_Components.html) - Custom realtime components, i.e. and2, or2, not, mux2 etc.
* ** [ContributedComponents](ContributedComponents.html) - Components add new capabilities to HAL
* ** [ContributedHalFiles](ContributedHalFiles.html) -- .hal files combine Components in useful ways
* ** [Eagle2HAL|Use Eagle CAD Schematics editor to configure HAL](Eagle2HAL|Use_Eagle_CAD_Schematics_editor_to_configure_HAL.html)
* * User Configurations:
* ** [MillSetup](MillSetup.html) Notes on Limits, Home, Work Offsets, Tool Length Offsets, and Touch Off in EMC2.2 
* ** [KX3](KX3.html) A simple howto for a Sieg KX3 mini-mill
* * [Internationalization](Internationalization.html) - run EMC2 in your language
* * [Suppliers](Suppliers.html) - Parts and Raw Materials suppliers

* [Using EMC2](Using_EMC2.html) - how to properly use it
* * One-page [G-code quick reference](http://linuxcnc.org/docs/html/gcode.html) [PDF version](http://axis.unpy.net/files/01142603825/gcode.pdf) by Jeff Epler. [Version française (html)](http://linuxcnc.org/docs/html/gcode_fr.html)
* * [CoordinateSystems](CoordinateSystems.html) - Understanding Coordinate Systems and Offsets
* * [Understanding G-Code](Understanding_G-Code.html) - A tutorial on writing your own G-Code
* * [Simple EMC G-Code Generators](Simple_EMC_G-Code_Generators.html) - Facing, Pockets, Drill Patterns Etc.
* * [GWiz - A Gcode Wizard Framework](GWiz_-_A_Gcode_Wizard_Framework.html)
* * [Example G-Code Programs](Example_G-Code_Programs.html) - Some examples of how to do things with G-Code.
* * [Using Gedit to aid in creating Gcode](Using_Gedit_to_aid_in_creating_Gcode.html)
* * [Cam](Cam.html) programs
* * [Converting Tools ](Converting_Tools_.html) simple pythons to convert your NC-Code ex. inchtometric

* * Advanced examples of using emc2:
* ** [GcodeInfo](GcodeInfo.html) - Things you might want to know about G-Codes
* ** [Oword](Oword.html) - G-Code Owords - loops, conditionals and subroutines
* ** [Mword](Mword.html) - G-Code relating to M words
* ** [M100-199](M100-199.html) - M codes to call an external program
* ** [CustomMcodesToHal](CustomMcodesToHal.html) - Custom M Codes to Hal
* ** [G12-13](G12-13.html) - Circular Pocketing Hass like subroutines for EMC2
* ** [G150](G150.html) - Rectangular Pocketing Hass like subroutines for EMC2
* ** [HAL Components](HAL_Components.html) - Custom realtime components, i.e. and2, or2, not, mux2 etc.
* ** [ElectricalDischargeMachining](ElectricalDischargeMachining.html)
* ** [Plasma](Plasma.html) - Examples of things relating to plasma tables
* ** [TrajectoryControl](TrajectoryControl.html)
* ** [Lathe Advanced Features](Lathe_Advanced_Features.html)
* ** [Rigid Tapping](Rigid_Tapping.html)
* ** [Rastering with a Laser](Rastering_with_a_Laser.html)
* * Advanced extensions of emc2:
* ** [LaserBeamCompensation](LaserBeamCompensation.html)
* * [ToolTable](ToolTable.html)

* [TroubleShooting](TroubleShooting.html) - what to check if something fails
* * [Hardware Problems](Hardware_Problems.html) - known hardware with problems and possible fixes
* * [Latency-test](Latency-test.html) - real-time performance database
* * [FixingSMIIssues](FixingSMIIssues.html) - fixing SMI issues that cause high latency
* * [StepMotorWireIdentification](StepMotorWireIdentification.html) - Stepper Wire Identification

* [EMC2 Development](EMC2_Development.html) - development related resources
* * [DevelopmentIdeaList](DevelopmentIdeaList.html) - development related thoughts, ideas, todo lists
* * [source from Git](http://wiki.linuxcnc.org/cgi-bin/emcinfo.pl?Installing_EMC2#Getting_the_source_with_git) getting the source code for development, see [Git](Git.html) on how to use it with the emc repository 
* * [ContributedComponents](ContributedComponents.html) - Components add new capabilities to EMC
* * [MakefileDeMystified](MakefileDeMystified.html) - Info about how to add new source code to compile with EMC2
* * [UpdatingConfigurationsForDevelopmentVersions](UpdatingConfigurationsForDevelopmentVersions.html)
* * [SPI_Sub-Driver_For_Hostmot2](SPI_Sub-Driver_For_Hostmot2.html)
* * [pncconf](pncconf.html) Development of a configuration program like stepconf for servo systems
* * [halitosis](halitosis.html) Development of a configuration program like stepconf for servo/stepper/any systems including configuration of vismach, kinematics, and VCP widgets, and flexible input systems webcams, encoders, etc...
* * [using HAL in python](using_HAL_in_python.html) Sample of using HAL in python anf creating a custom widget in pygtk
* Misc stuff
* * [List_Of_CAM_References](List_Of_CAM_References.html)
* * [Coders_For_EMC-Compatible_CAM](Coders_For_EMC-Compatible_CAM.html)
* * Editors and tips for using:
* ** [Highlighting_In_Gedit](Highlighting_In_Gedit.html)
* ** [Highlighting in Vim](Highlighting_in_Vim.html)
* * [SPI sub-driver for hostmot2](SPI_sub-driver_for_hostmot2.html)
* * [EMC2AtNAMES](EMC2AtNAMES.html) Planning for an EMC2 presence at the NAMES conference, April 18-19, 2009, Toledo, OH
* * [EMC2RunningInsideVirtualbox](EMC2RunningInsideVirtualbox.html) EMC2 runs inside virtualbox 3.2.6
* * [JTAG boundary scan example for a mesanet 7i43](JTAG_boundary_scan_example_for_a_mesanet_7i43.html)
* * [The isolcpus boot parameter and GRUB2](The_isolcpus_boot_parameter_and_GRUB2.html)
* * [Example of New Page](Example_of_New_Page.html) This is an example of how to create a new page

## Linux Distributions
[The EMC2 Live CD](http://linuxcnc.org/index.php?option=com_content&task=view&id=21&Itemid=4&lang=en) is based on Ubuntu 10.04, includes EMC 2.4.3, and can also be used to install Ubuntu and EMC2 to your hard drive.  After installing, you can easily upgrade to the latest version of EMC2 over a network connection.

An entire special distribution of Linux is not needed to easily install and run EMC2; see  [the instructions for installing the EMC2 packages for Ubuntu](http://linuxcnc.org/index.php?option=com_content&task=view&id=21&Itemid=4&lang=en) 10.04.  These packages are maintained by the EMC board of directors and are kept up-to-date (and provide a very easy upgrade capability) as new releases are made.

### Specialized Linux Distributions
EMC2 on [ArchLinux](http://www.archlinux.org/) build and installation including the RTAI kernel patches [Arch-HOWTO](http://neo-technical.wikispaces.com/emc2-arch). Arch is a lightweight and flexible Linux® distribution that tries to Keep It Simple. The Arch focus on simplicity and economy for developers means, among other things, that the main effort in assisting the user is not expended in crafting GUI configuration tools &#8212; the package manager, for example, does not have an official graphical front-end &#8212; but making well-annotated configuration files and extensive use of shell scripts. This has earned it a reputation as a distribution for intermediate and advanced Linux users who aren't afraid of the command line.

### Why won't EMC run on Windows?
#EMC runs in real-time, to give smooth motion.  This is critical to accuracy and machine life.  Hard real-time is not available on Windows in a price range many can afford... especially those interested in using a PC-based control.
#EMC is intended to control machine tools.  Machine tools are '''DANGEROUS''' and reliability/consistent behavior is extremely important.  Compared to Windows, few viruses affect Linux. Even without consideration of viruses, Linux is far more stable.
#The above also apply to '''virtual machines (e.g., VMware or Virtual Box) and emulators.'''  It may be possible to trick EMC to run on a virtual machine but do so at your own risk!
#The above notwithstanding, one can access a running EMC machine from a Windows machine, e.g., by running a Windows-based VNC client or X11 server. 

## The [future](future.html) of EMC

## [Glossary](Glossary.html)
----

If you want to add information to this page or add a new page, follow some [BasicSteps.](BasicSteps..html)
