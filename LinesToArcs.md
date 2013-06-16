# g1tog23
This is a simple command line program that takes a gcode file and replaces G1 sequences that fit an arc with G2/G3 codes.  

## Why?
When a CAD model is 3d printed, all the arc information is lost when the CAD model is converted to STL.  The output of a slicer program will be a series of short line segments.  Linuxcnc doesn't process little line segments very quickly (on my machine anyway) but it is fine with arcs.  So this program attempts to restore the line segments to arcs.

## The program
The program has been hacked from the file, author.py, that is in the linuxcnc source tree.  The recursive subdivision smarts have been removed and now just processes the file sequentially.  As such, it is now pretty slow, but it does a better job of find arcs.

This was written for Slic3r output and as such, has only been tested with Slic3r output.  It only converts arcs in the XY plane.  It only works in millimeters (because the tolerance factors, defined in g1tog23.py, have been tweaked for millimeters - easy to change).

The program can read and write to stdin/stdout, or it can take the name of the file to convert as a command line argument. When passed as a command line argument, a backup of the file is made first (filename.ngc.bak) Eg

Usage...

<tt>
g1tog23.py < mygcode.ngc > new_mygcode.ngc
</tt>

or

<tt>
g1tog23.py mygcode.ngc
</tt>

In my setup, I've added the script to the Slic3r, Print Settings, Output Options, Post-processing scripts list so the script is always run when Slic3r generates output.  I run slic3r under MS-Windows, so I launch g1tog23 via a batch file.

Note that the output file size can be larger, but the number of lines will never increase.  This is because x/y/z/a is always output with all digits displayed even if they don't change from line to line.

At the end of the new file, a summary is added.  For example,

    ; filament used = 16140.7mm (110.3cm3)
    ; GCode file processed by d:\3dprinting\g1tog23.py
    ; Input Line Count = 561428
    ; Output Line Count = 141307
    ; Line reduction = 74%


## Files

upload:author.py

upload:g1tog23.py

upload:g1tog23.bat

