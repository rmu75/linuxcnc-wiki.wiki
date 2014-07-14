# A CAM system for <nowiki>LinuxCNC</nowiki>

![Apt360.png]({{ site.baseurl }}/images/Apt360.png) [[home page at sourceforge](http://aptos.sourceforge.net/)]

![Apt360-Axis-Spirograph.png]({{ site.baseurl }}/images/Apt360-Axis-Spirograph.png)
![spiro1.jpg]({{ site.baseurl }}/images/spiro1.jpg)

## Daniel Falck has been looking at an open source CAM program named Apt360

"Around 1999 or 2000, I learned that there was a computer language named Apt (automatic programming tool) that was the basis for most modern CAM systems.  I also found out that there was source code available for this system.  But, alas, the source was only available for VAX systems, which I had no access to.  Well, fast forward to 2006, and the aptos project...." <br>
ramblings from DF- more to come on this story

<b>the Hitchhikers Guide to the Galaxy might have said:</b> <br>

* APT programming language is a high-level computer programming language used to generate instructions for numerically controlled machine tools. The name is derived from the acronym for Automatically Programmed Tool.

# Links

I ran across a cool project that is dedicated to resurrecting the old APT processor here: [Aptos](http://aptos.sourceforge.net/)

It seems that this project has inspired someone to write a viewer for APT (VAPT) and it can be found here: [Vapt](https://sourceforge.net/project/showfiles.php?group_id=85596)<br>
(Note: the latest version of Vapt (0.2.6) never got uploaded to the Vapt page (0.2.1), but it did get uploaded to the aptos project page. More info on this shortly.) <br>

This isn't a web link but, we have been hanging out in the freenode #cam channel (probably used to be dedicated to web cameras or something else : )

I was able to get both projects to run on Ubuntu Dapper and have been pretty pleased with what they can do. -DF <br>
(Anyone else have more to say here about tested OS versions? Virtualbox?) <br>

# Get Stuff

You might want to create an ~/aptos directory to contain the rest of the directories. <br>
Download and untar the three Aptos files from sourceforge into the ~/aptos directory, they will have version numbers attached. <br>
At this writing, the latest known are: <br>
[apt360-1.0.2](http://sourceforge.net/projects/aptos/files/apt360/apt360/apt360-1.0.2.tar.gz/download), [postp-0.2.1](http://sourceforge.net/projects/aptos/files/postp/postp-0.2.0/postp-0.2.0.tar.gz/download), and [vapt-0.2.6](http://sourceforge.net/projects/aptos/files/vapt/vapt-0.2.6/vapt.tar.gz/download) <br> 
Note that this most recent vapt seems to be missing a version number in compressed form, but it reveals itself after expanding. You might want to rename the tar file from vapt.tar.gz to vapt-0.2.6.tar.gz after downloading it if you plan to save it for future uses. 

# Build Stuff
Notes on installing apt360 (If you don't already have "build-essentials", this would be a good time to install it/them.)

<b>Fulfill apt360 and postp dependencies</b> (by using apt-get, synaptic, aptitude, etc.) <br>
Install all of these:  libf2c ,  bison ,  flex <br>
Maybe install  dxflib  (was at [http://www.ribbonsoft.com/dxflib_downloads.html](http://www.ribbonsoft.com/dxflib_downloads.html) and more recently at [http://www.qcad.org/en/dxflib-downloads](http://www.qcad.org/en/dxflib-downloads) ) <br>
(not necessary just to use apt360, and even post .tap files, this is only for the optional 'posting' of dxf files. ) <br>

<b>Install apt360: </b> in the ~/aptos/apt360-n.n.n directory, do: <br>
<code>./configure</code> (if a warning scrolls by about "no gsl lib, can't TABCYL", then install gsl-lib and gsllib0-dev.)<br>
<code>make</code> <br>
<code>sudo make install</code> (I had to use sudo for this, your results may vary.)<br>
Notes, problems, comments: <br>
Ubuntu 7.10: There are some problems - maybe related to the stock terminal that comes with it. The configure and make scripts are getting mangled.

<b>Install postp: </b><br>
postp has a python installer, so, within the postp directory: <br>
<code>sudo python setup.py install --prefix=/usr/local</code> <br>

<b>Install vapt: </b><br>
vapt has a python installer, so, within the vapt directory: <br>
<code>sudo python setup.py install --prefix=/usr/local</code> <br>

<b>Fulfill vapt dependencies</b> (by using apt-get, synaptic, aptitude, etc.) <br>
install  python-dev (development version of python) <br> 
install  pyopengl (some problems, python-opengl-togl seems to be broken in Ubuntu 7.10) 

Now create the two main symbolic links (change any of these if as needed if you want to switch between versions): <br>
<code>ln -s ~/aptos/apt360-1.0.2/ ~/aptos/apt360</code> <br>
<code>ln -s ~/aptos/postp-0.2.1/ ~/aptos/postp</code> <br>
Then go inside the apt360-n.n.n directory and create a symbolic link to the directory in which vapt resides. <br>
<code>ln -s ~/aptos/vapt-0.2.6/ ~/aptos/apt360-1.0.2/vapt</code> <br>

If you try to run vapt (first time) and you get an error about "install missing python-tk", install it, and the related -debug also. <br>
Now if you try to run vapt (second time) and you get an error about "can't find package Togl", congratulations, you're getting close!

Togl is on Sourceforge, so go [here](http://togl.sourceforge.net/download.html#prereq) and install the dependencies needed, You may already have Tk, Tcl, etc. <br>
Also install everything connected with libxmu- there are several, but they're all small. <br>
You can install Togl from the download directory you're storing it in, or from wherever you wish. <br>
Download and install Togl (1.7 for now, more on this later), then run ./configure and look at the errors. <br>
Install whatever is needed to fix the error (Google helps). Keep re-running ./configure until it will complete without errors. <br>
Do the same thing with make, but every time you install another thing, go back and re-run ./configure so ./configure knows about it. <br>
Then try to start vapt, look at the errors that occur, and Google them to learn what to install next. Keep at it until vapt will start and display a screen. 

Now, on to the fun part....

# Run Stuff

## apt360(aka:apt)

* apt360 is a traditional Unix command line based tool
* It takes input from a file with apt instructions (*.apt, see image) and outputs CL instructions to the terminal screen (see image). 
* In the .apt file, directives can be added to produce extra output, like gcode and or dxf files.
* Such directives can produce a .tap (gcode) or .dxf file (dxf not working 2007 02 10)
* Though apt360 is the project name and the folder name, 'apt' is the command 

* usage:  
* * <code>apt /path-to-your-apt360-dir/examples/test.apt</code>
* * could produce "test.apt" or "test.dxf" (depending on the post processor directive(s) in 'test.apt' )
* * it also produces a stream of cutter location (CL) instructions that can be viewed with Vapt
* * to view the cutter location (CL) information you can use Vapt (read on)

<b>Editing example *.apt source file</b><br>
![apt-src-file.png]({{ site.baseurl }}/images/apt-src-file.png)

<b>Example cutter location output from apt</b><br>
![apt-CL-output.png]({{ site.baseurl }}/images/apt-CL-output.png)

## Vapt

* vapt is a tool to show you the tool path and geometry
* it has a built in editor with tabs so that you can edit apt or g-code
* it will show you cutter location (sorry, no animated tools anymore)

* usage:- just type "vapt"

<b>Example Output of VAPT</b><br>
![vapt5.jpg]({{ site.baseurl }}/images/vapt5.jpg)

# Links to Apt Code Syntax

[http://www.nfrpartners.com/nfraptlang.htm](http://www.nfrpartners.com/nfraptlang.htm)

# Apt code examples

upload:spirograph.apt

upload:apt360_examples.tar.gz

# How To Run An Example, from Apt to Axis

[TutorAptToAxis](TutorAptToAxis.html)
