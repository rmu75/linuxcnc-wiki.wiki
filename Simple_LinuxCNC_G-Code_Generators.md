## Simple <nowiki>LinuxCNC</nowiki> G-Code Generators Written in Python

Many of the Python scripts hosted on this wiki page have been moved to a repository on Github, where you can download them individually, or as a Zip file: [https://github.com/linuxcnc/simple-gcode-generators](https://github.com/linuxcnc/simple-gcode-generators)

<toc>

From the official Python web site [http://python.org/](http://python.org/)  "Python is a dynamic object-oriented programming language that can be used for many kinds of software development." Python is powerful,open source, cross platform compatible and easy to learn and use.  It has become one of the favorite languages of the <nowiki>LinuxCNC</nowiki> development group.  A tutorial for Python can be found here  [http://docs.python.org/tutorial/](http://docs.python.org/tutorial/)

This page contains links to Python scrips that generate simple G-Codes for <nowiki>LinuxCNC</nowiki>. For me to fire up a high dollar CAD program and the use the POST processor to generate simple routines is a time waster. So I'm writing a series of Python programs to do this. If you did an <nowiki>LinuxCNC</nowiki> install with Ubuntu you are good to go you have all you need. Make sure you make the mods to your ini file so you can open these up from Axis and paste the generated code directly into Axis... as shown at the bottom of the page.

 
The programs will do Facing, Pockets, Slots, Drill Patterns etc. When they are all finished
I'll package them all up into one.

## # Drilling Speeds-n-Feeds

* * This one helps you to calculate the speeds and feeds for drilling

![Drill00.png]({{ site.baseurl }}/images/Drill00.png)

* * upload:drill.py Version 0.1
* * Some interesting reading on chip loading upload:Chip%20Load%20on%20Drills.odt

## # Arc Generator

* * This one takes the center of an arc, the diameter, the start and end angle and spits out the G-Code
* * The start point for the arc and the G2/3 code for the arc are generated. 
* * There might be a couple of bugs left in the code. If you find one e-mail me and I'll fix it.
* * upload:Arc%20Buddy.odt A very short tutorial on Arc Buddy
* * upload:Arc%20Tutorial%202.odt A more advanced tutorial on making arcs.
* * NEW a version of Arc Generator for front tool lathes.


![Mill_Arc_Generator18.png]({{ site.baseurl }}/images/Mill_Arc_Generator18.png)

![Lathe_Arc_Generator18.png]({{ site.baseurl }}/images/Lathe_Arc_Generator18.png)

* * upload:arcbuddy13.py Version 1.3
* * upload:arcbuddy14.py Version 1.4 adds send to axis with a feed rate so it will actually run.
* * upload:arcbuddy15.py Version 1.5 adds the ability to use in Gedit and refined to have a choice of what to send.
* * upload:arcbuddy16.py Version 1.6 9/2014 you can actually layout a path and create the G code for that path.
* * upload:arcgenm18.py Version 1.8 of Mill Arc Generator
* * upload:arcgenl18.py Version 1.8 of Lathe Arc Generator

This is a slightly different version of Arc Buddy that was modified by Sebastian Jardi Estadella for use in gEdit to insert the gcodes.
The instructions for use with gEdit are in the comments section.

upload:arcbuddy-sje.py

## # Facing Software

The facing software is super simple. You input a few things and press a button and your code is saved to your NC directory ready to open in <nowiki>LinuxCNC</nowiki>!

* * upload:face.py Version 1.4.0 Last Updated on 2012-07-13 License is GNU license.
* ** for windows users download and rename face.py to face.pyw, download and install python2.4 [from Python.org](http://www.python.org/)
![face-134.png]({{ site.baseurl }}/images/face-134.png)



* * Features
* ** Lead-in, lead-out value can now be changed - version 1.3.4
* ** Now has a radio button to set the X0-Y0 (Home) position: Left-Rear or Left-Front - version 1.3.3b
* ***** To change the default, see the comments in the file
* ** Now has a radio button for Inch/MM Version 1.3.2
* ** Now accepts fractions in any field where this is appropriate. Version 1.3.1
* ** One step file save after setting the NC File Directory Option.
* ** Vertical Scroll Bar added to text box.
* ** Added Spindle Speed setting that automaticly adds M2 and M5 if you specify a value
* ** Can leave Depth of Cut, Spindle Speed and Stepover blank.
* ** Added a menu!
* ** NC File Directory is saved to an .ini file!
* ** If you open in Axis you can directly save the g code to Axis!!!
* * Undocumented Features
* ** Assumes that the top of the material is Z0 and nothing is above Z0

## # Bolt Circle Array Software

* *upload:boltcircle2.py  

* *This program generates a circular array for canned drill cycles in a mill (ie 'bolt circle').  This program used face.py as a template, so it looks very similar. Some of the entry widgets have predefined values in them.  Look carefully at these before pressing the 'Generate G-code' button (-Dan Falck). Note this generates a snippet of G code intended to be inserted into your G code.

## # Counterbore Software

* * upload:counterbore.py
* * Version 1.3.1

* * This software generates the G-code for counterbores for socket head cap screws. 
* * If you have any comments just e mail me Big John T.

* *Features
* ** Pick a SHCS from one of the three lists and it puts the standard diameter and depth in for you.
* ** Minimum entrys needed are hole diameter/depth, tool diameter and location of the hole.
* ** M2 end of file option if you have to generate several size holes only use it on the last hole.
* ** Editing of X & Y list with mouse clicks on item. Maintains order if one is edited and put back.
* ** Speedy entry using number key pad and the key pad enter key for locations.

* *Bugs
* ** At this time there is a bug if you have a path that does not require a spiral... working on it

![Counterbore.png]({{ site.baseurl }}/images/Counterbore.png)

## # Grill Drilling Software

* * Version 1.3 upload:grill-13.py 
* * Version 1.2 upload:grill-12.py


* * This software peck drills a circular array of holes typically used as a speaker grill or
* * as ventilation holes in a chassis panel.

* *Features
* ** can drill circular, elliptical, rectangular or oval rectangular shaped array of holes
* ** usable as an axis filter program (see below)
* ** gcode can be copied to the clipboard for easy insertion into other gcode programs

![grill-13.png]({{ site.baseurl }}/images/grill-13.png)

![grill-11.png]({{ site.baseurl }}/images/grill-11.png)

## # Bezel Engraving Software

* * upload:bezel-11.py
* * Version 1.1

* * This software engraves a bezel like you would see on the front panel of a stereo around the volume control knobs.
* *Features
* ** adjustable number of minor and major ticks
* ** adjustable start and stop positions
* ** center position is marked with a dot for later drilling operations
* ** usable as an axis filter program (see below)
* ** gcode can be copied to the clipboard for easy insertion into other gcode programs
* ** use of variables for center point and Z values for easy code block reuse

![Bezel11.png]({{ site.baseurl }}/images/Bezel11.png)


## # Text Engraving Software

* * upload:engrave-11.py
* * Version 1.1
* * upload:cxf-fonts.tgz  cxf fonts for this application. Qcad version 3 fonts will not work (format changed)

* * This software engraves a text string.
* *Features
* ** uses Qcad font files (nice stroked font definitions) 
* ** you will need to obtain .cxf font files from the link above or use the ones from the qcad V2 package
* ** supports flipped(about x axis) or mirrored(about y axis) text
* ** mirrored text is useful for back cutting on Plexiglas panels
* ** usable as an axis filter program (see below)
* ** independent X and Y scaling so the look of a font can be modified
* ** adjustable character and word spacing
* ** string can be plotted at any arbitrary angle
* ** gcode can be copied to the clipboard for easy insertion into other gcode programs
* ** use of gcode variables for start point, scaling, rotation and Z values for easy code block reuse or tweaking

![engrave.png]({{ site.baseurl }}/images/engrave.png)


## # Multi-line Text Engraving Software

* * upload:engrave-lines-v4.zip

* * This software is a command-line program based upon the above engrave-11.py by Lawrence Glaister.
* *Features
* ** All options can be set on the command-line from switches to engrave up to 10 lines of text 
* ** X offset indents can be set for any line using -i switch followed by string of line numbers
* ** Will output a single .ngc file which offsets position at each new line
* ** Otherwise works as engrave-11 and uses it as the code generation engine
* ** Outputs to stdout so can be redirected to a file
* ** NB requires old version of QCad fonts (available separately at wwwDOTmgwareDOTcoDOTukSLASHLinuxCNCSLASHqcad-fonts.zip)

* * ![Selection_003.png]({{ site.baseurl }}/images/Selection_003.png)


## # Pycam - Drop Cutter Surfacing Software

![pycam_screenshot.png]({{ site.baseurl }}/images/pycam_screenshot.png)

A GPL 3D CNC Toolpath Generation program written by Lode Leroy

:http://pycam.wiki.sourceforge.net/ 

* * Requires python, pyopengl, and togl to run under linux
Download from here:
:http://sourceforge.net/project/showfiles.php?group_id=237831

## # Dxf2gcode - import a 2D DXF file and produce G-code

![DXF%202%20G-Code,%20Version%200.1.png]({{ site.baseurl }}/images/DXF%202%20G-Code,%20Version%200.1.png)

Written by Christian Kohloeffel.

:http://code.google.com/p/dxf2gcode/

Download from here:
:http://code.google.com/p/dxf2gcode/downloads/list

This program seems to work pretty well with DXF files from QCAD.

## # Rectangular-Circular Pocketing Generator

* *This is for Generating simple Pocket Style Toolpaths with Different depth/stepover 
* *Version 1 does only support Zero Path but you can simply edit the final path to G41 new spiral depth mode (04 2011) 
* *upload:pocket_V1.py
* *Screenshot :
* ![pocket_v1.png]({{ site.baseurl }}/images/pocket_v1.png)
* ** Written by Sammel Lothar Germany

## # Grid Rectangular Circular <nowiki>SpiderNet</nowiki> G-code Generator

* *This was written to test the speed and the acurathy of a milling mashine,
  with the grid alot of moves are taken and you can see the accurate by,
  checking Zero Border on the grid if it not harming the outside Shape!
  Now all shapes and functions are includet Aug_2010!

* ** upload:grid_v1.py
* *![grid_v1_0.png]({{ site.baseurl }}/images/grid_v1_0.png)
* *![grid_shape.png]({{ site.baseurl }}/images/grid_shape.png)
* ** Written by Sammel Lothar Germany

## # Airfoil G-code Generator 3-4Axis XY-XYUV Foam EDM Style

* * This is a generator for a Airfoil data it has 1550 Airfoil Wing Profile Data in stock
Download from here 1MB ZIP:
:http://www.heimwerkermarkt-tretter.de/airfoil.zip

* * it uses Tkinter Time PIL -> [StartFile](StartFile.html) 0_xyuv_Gcodegenerator.py
* * YOU need Python-Pil to be instalt to get it working
* *![airfoil_genaerator.jpg]({{ site.baseurl }}/images/airfoil_genaerator.jpg)
* ** Written by Sammel Lothar Germany
 

## # Other G Code Generators
: [CP1](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?Cp1) is a conversational machining program written by Ray Henry and Matt Shaver with additional MOP's by Lawrence Glaister.
: [TTT](http://www.timeguy.com/cradek/truetype) is a <nowiki>TrueType</nowiki> tracer with DXF and G-Code output

## # Using Python scripts with Axis

* * To download a file right click on it and select "Save link as"

### Do the following...

* * Place the .py files in your nc directory so it  is easy to find
* * Right click on the .py file in your file browser and select Properties. On the Permissions tab check Execute on the Owner line.
* * Add the following lines to the [FILTER] section of the Axis ini file
* ** [FILTER]
* ** PROGRAM_EXTENSION = .py Python Script
* ** py = python

* * If you don't have a [FILTER] section just add it
* * Now use File Open in AXIS to open face.py and after you generate the g-code select Write to AXIS and Quit

## # Using Python scripts with Windows

* * Rename the file from .py to .pyw
* * Download and install the python program

## # Using Python scripts online

![online_python.png]({{ site.baseurl }}/images/online_python.png)

Here are some python generators that can be used from <nowiki>LinuxCNC</nowiki> and online too.
They are simple, but you can easily make new ones for yourself... using the
hugomatic library, that abstracts the user interface. 
This is beta software, so please provide feedback.
[http://hugomatic.ca](http://hugomatic.ca)


## # mGcodeGenerator

* *A script for Blender. It can generate gcode ideal for <nowiki>LinuxCNC</nowiki> :) it exports from mesh  ( vertex / edge / edges (outlines) / objects ) to 2d, 2.5d and full 3d  for (3axis mill). 

## # [OpenVoronoi](OpenVoronoi.html) and [OpenCAMLib](OpenCAMLib.html)
There are some sample scripts and screenshots that use [OpenVoronoi](OpenVoronoi.html) and [OpenCAMLib](OpenCAMLib.html) at [https://github.com/aewallin/linuxcnc-scripts](https://github.com/aewallin/linuxcnc-scripts)

## # gcmc - G-Code Meta Compiler
[Gcmc](http://www.vagrearg.org/content/gcmc) is a front-end language for generating G-code, SVG and DXF for CNC mills, lathes, laser cutters and other numerical controlled machines employing G-code, SVG or DXF. The language is a context-free grammar created to overcome the archaic format of G-code programming and aims to be more readable and understandable. Gcmc makes extensive use of vector mathematics to support the 3D nature of CNC machining.
Examples:

[http://www.vagrearg.org/gcmc/example-text-on-circle-ngc-small.png](http://www.vagrearg.org/gcmc/example-text-on-circle-ngc-small.png)

[http://www.vagrearg.org/gcmc/example-involute-gear-small.png](http://www.vagrearg.org/gcmc/example-involute-gear-small.png)
