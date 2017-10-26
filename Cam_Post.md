## A list of CAM post processors for EMC

## ''Contents''
<toc>
----

## # Edge<html></html>CAM
Lathe:
    known working lathe post processor, with fully implemented G33 support; upload:EMC2_lathe.cgd , Edgecam 10.0
    (the lathe post will probably not work well with inch-based systems)

Mill:
    Known working mill post processor; upload:emc2_mill_v2_5.cgd , Edgecam 11.5. Boring does not work


## # Master<html></html>Cam X9

Mill: upload:mastercamX9-linuxcnc.zip has been successfully tested on a 3 axis machines


## # Master<html></html>cam 9

Lathe:
    untested????

Mill:

    -- Option 1: Use the stock MPFAN.PST from MC9, should work for 2D & 3D milling.
    Delete 1 line of code from the top of the NC file until it loads in EMC2.
    (approx. 3-4 lines)
    Programs from this on EMC2 mills all seem to work when using this post except
    for the lines at the beginning of the file that EMC2 doesn't like.  
    NOTE: you may have to remove some A.0 bits from random places in the file.

    -- Option 2: upload:EMC2.ZIP Mastercam post known to work for at least 2D machining...


## # Cam<html></html>works

Camworks Post for <nowiki>LinuxCNC</nowiki> 2.4+ V1.0.2<br>
Non Random tool change machines upload:linuxcnc-camworks.rar<br>
For Machines with Random tool changers upload:linuxcnc-camworks_random.rar<br>
Unzip to \CAMWorksData\CAMWorks(version)\Posts<br>

Test file parts & Output Code<br>
NOTE:Not updated with 1.0.2<br>
upload:EMC2-Post-CAMWORKS.zip<br>

Camworks Post info:<br>
Post for machines running <nowiki>LinuxCNC</nowiki><br>
Milling Post Only!


Functions Available:
#3 axis Simultaneous (4 & 5 Index)
#G43 Hight Compensation.
#G40, G41 & G42 Cutter Compensation.
#Hole Cycles: G81 G82 (Dwell Support), G83 & G73 
#Metric & Imperial (G21, G20).
#Use with CAMWorks Only.
#Rigid Tapping Support G33.1 XYZ K (right hand only)
#Subprogram Support (CALL, SUB, ENDSUB)
#Outputs in *.NGC saved File.
#Coolant Modes (M08 Flood,M09 Off,M07 Mist, M50 Through Hole)
#Boring Cycles Support (G85,G89)
#Feedrate output in Units/Min
#M00, M01 Stopcode Support.
#G10 L20 Support.
#Axis Support, 4=A, 5=B indexing only

Knwn Issues:
#No G61 option Support : To be added as post option
#5 axis Simultaneous to be tested

Version 
1.0.2<br>
date:03-02-13
Change Log: for 1.0.2<br>
# Fix XYZ values for drilling cycles when restarting program
# Fix Plane selections.

Change Log: for 1.0.1<br>
#Fix Dwell output on Spot drilling 0.2 in cam now posts as 0.2sec. <br>
#Change N numbers from all lines to Tool change lines only. <br>
#Fix Reigid tapping output - mainly code tiddy up. <br>
#tiddy up some code output. <br>
#Fix rotary output to output sign value on - index positions. <br>


Old Camworks post limited functions:
Mill: upload:PP_EMC2_Camworks.zip
unzipp in \CAMWorksData\CAMWorks2009\Posts


## # Vectric <html></html>cut2D / cut3D / vcarve

( Available from [http://www.vectric.com](http://www.vectric.com) )
<BR><BR>
<nowiki>LinuxCNC</nowiki> post processors for Vectric cut2D and cut3D
by cncbasher
<BR><BR>
Metric version: upload:Linuxcnc_mm.pp
<BR><BR>
Imperial version: upload:Linuxcnc_inch.pp
<BR><BR><BR>
Updated versions now covering vcarve and allowing multiple toolchanges
<BR><BR>
Both versions: upload:ventric-linuxcnc-posts.zip


## # HEEKSCAD <html></html> CAM 2D / 3D

( Available from [http://code.google.com/p/heekscad](http://code.google.com/p/heekscad) and [http://code.google.com/p/heekscnc](http://code.google.com/p/heekscnc) )

<BR><BR>

<nowiki>LinuxCNC</nowiki> post processors that I have changed are in this file -> HEEKSCNC folder Mai 2013 upload:heekscnc.zip
<BR>
I use the 0.18 version on ubuntu 10.04 there is a pre DEB pack in the download area of CAD and CNC

then under "/usr/lib/ " there is a folder heekscnc where the files belong that are in the ZIP 

have fun 
<BR><BR><BR><BR>
