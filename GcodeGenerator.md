### convert Blender to .ngc

<toc>

## # about
It is a script for Blender. It can generate gcode ideal for <nowiki>LinuxCNC</nowiki> :) it export from mesh  ( vertex / edge / edges (outlines) / objects ) to 2d, 2.5d and full 3d  for (3axis mill). 

## # donation
:collect on the new hardware to write code.
:accept a donation: paypal (b.ceglik @ gmail.com)
:Title: Support for mgcodegenerator
:or url: [http://yoyo.ghost.pl/mgcodegenerator.html](http://yoyo.ghost.pl/mgcodegenerator.html)

## # requirements

* *program capable of reading the file type gcode. not necessarily <nowiki>LinuxCNC</nowiki>)
* *blender
* *python
* *linux / windows

## # tips

* *2d/2.5d/3d cam - gcode can be generated from the object type mesh not curve.
* *2d/2.5d cam - use of tool compensation is only possible with objects that have no errors in the grid. I recommend not to mix of objects made of meshs and edges. objects should be consistent. objects with protruding edges may generate errors. have not yet come to that so why sometimes the lines perfectly horizontal / vertical not generate correctly. solution is to gently rotate the object.
* *3d cam - to make surface tracking with higher quality put object on positive x ,y near 0,0 point. set edge detail to 5 ore more. edges will bi crisper. :) 


## # home page
[http://d3p.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator](http://d3p.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator)
or [http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator](http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator)

## # download

* *ver 0.2.09
:- more speed
:- handler for two deep recursion
:- 3d beaks tweaks look at new screenshots [http://www.yoyo.ghost.pl/fb/?subPage=na_tapecie#p:24;c:24&s=3d%20bake%20improvment](http://www.yoyo.ghost.pl/fb/?subPage=na_tapecie#p:24;c:24&s=3d%20bake%20improvment)
:http://yoyo.ghost.pl/down/mGcodeGenerator_0.2.09.py.zip

* *ver 0.2.08.1
:- more speed !
:- new group "after import tools"
:- edges > join > fill - fix remove duplications :)
:- edges > join > fill - try to split separated objects
:http://yoyo.ghost.pl/down/mGcodeGenerator_0.2.08.1.py.zip

* *ver 0.2.05
:- code clean up
:- set G00, G01 and z axis new limits
:- holders without midle dril
:- edges join fill now remove dublets in vectors
:- pockets surface mill now go closer to final edge (http://www.yoyo.ghost.pl/fb/?&id=1930&tag=mGcodeGenerator&subPage=detale)
:http://yoyo.ghost.pl/down/mGcodeGenerator_0.2.05.py.zip

* *ver 0.2.03
: - multipass header move reduce
: - save it - different behaviors
:http://yoyo.ghost.pl/down/mGcodeGenerator_0.2.03.py.zip

* *ver 0.2.02
:New features:
: - now you can define drill / impact speed in Z axis :)( usefully in case using two or leas leaf drills tools ) 
:http://yoyo.ghost.pl/down/mGcodeGenerator_120122_1223_0.2.02.tar.bz2

* *ver 0.2.01
:New features:
: - work path manager
: - pocket generator
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_110727_1331_0.2.01.zip

* *ver 0.1.82
:This version has several improvements:
: - smearing of the old head working paths. no longer have to scribble the previous generated paths :) juupiii :)
: - mega super extra button: P " Mash > Join > Fill ". specifically for work on imported dxf, automation of transactions involving merger objects (join), removing duplication vertex and fill to get objects allowing to gen toolcompensation path. Now in one click
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_101007_1157_0.1.82.zip

* *ver 0.1.81
:3d cam tune: faster, accurate detection of small surface, lack of objects falling into the.
:more compact ui
:now able to do that :) [http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator;3d%20cam;edge%20detection](http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator;3d%20cam;edge%20detection)
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_100917_1322_0.1.81.zip

* *ver 0.1.78
:streamlining operations 3dcam: 

* *addition subpass (http://yoyo.ghost.pl/fb/?&tag=mGcodeGenerator&id=1308&subPage=detale)
* *more accurate detection of the shape tools, 
* *options 0 `, 90` angle pass
* *"E" - edge detect, (http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=edge%20detection) but in the time available to prepare and improved
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_100626_0955_0.1.78.zip

* *ver 0.1.76
:fix avg work time :)
:now mGcodeGenerator save / load values :)
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_100624_1049_0.1.76.tar.bz2

* *ver 0.1.75
:clear g-codu generated.
:calculate the total, g0, g1 work long head
:calculate the probable time
:save the file with basic information about the generated code. diameter of the tool.
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_100532_1237_0.1.75.zip

* *ver 0.1.74
:New function! script is now able to generate multi pass work path :)
:http://yoyo.ghost.pl/down/mGcodeGenerator.py_100325_1352_0.1.74.tar.bz2

* *ver 0.1.73
:New function! script automatic detect in / out mill and add CW or CCW direction of path work.

* *ver 0.1.71
:New fiture. 2D/2.5D with or without tool compensation get (on/off) holders for cutting element. :)

* *ver 0.1.70
:Work path order! Now the automatic detection of the outer edges of the parts. Reorganization of the railway tracks milling.

* *ver 0.1.63
:speed up speed up speed up ~ 2 times faster :)
:repair some errors in 3d cam during path optimality  

* *ver 0.1.62
:added ability to force on / off tool compensatnion in 2d/2.5d cam
:Added ability to define height above the path the tool will work with speed G01 in 2d/2.5d cam
:repaired using z-axis when generating gcode is enabled using the tool compensation

* *ver 0.1.61
added a function called "tool shape compensation" for 2/2.5d cam. how to use it. bearing plane. machine itself determines where the outline. downloading information about the tool diameter offset adds. if the plane will be holes. machine determines that the internal offset is added.
Action objects beige faces has not changed.
that the machine fared better with searching use the offset direction triangli. Check the edge of the grid. Do not use too many tools in diameter.
from time to time, sometimes there are some bugs
preview [http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=tool%20shape%20compensation](http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=tool%20shape%20compensation)

* *ver 0.1.42
add inch/cm units toogle button.
optimalizatnio, optimalization optimalization

* *ver 0.1.41
optimalization, speeed up (~300x faster)!! total rebuild of 3dcam 

* *ver 0.1.10 
fixs and ands 091110_2316
add save as :P
add layer pass (layer % 2) == 0 on 0`; 1 on 90` 
fix some optimalization problems with finding path to work

* *ver 0.1.9
:first public release


## # how to install it
download the latest version of the script, unzip, move it to 

* *linux /usr/share/blender/scripts or ~/.blender/scripts
* *Windows XP: C:\Program Files\Blender Foundation\Blender\.blender\scripts
* *Windows XP (alt): C:\Documents and Settings\USERNAME\Application Data\Blender Foundation\Blender\.blender\scripts
* *Windows Vista: C:\Users\USERNAME\AppData\Roaming\Blender Foundation\Blender\.blender\scripts
when you start Blender. change the type of window (lower left corner of the window) for scripts window.
script should be available from the menu wizard> to gcode
have fun:)

## # how to use it
![menu_0.2.01.jpg]({{ site.baseurl }}/images/menu_0.2.01.jpg)

Tools / speed settings:

* * "inch./cm." - toggle button to choice units in generating file ( not press inch. / pressed mm. units )
* * "CW / CCW" - toggle button to choice mill direction
* * "Z axis safty" - it is a minimum height of tool from work area
* * "Z height level" - [2d bake] at such a height above the path the tool will work with speed G01. [3d bake] height off milled single layer. 
* * "G00 speed" - hyy 
* * "G01 speed" - hyy :P
* * "Tool size" - dimensions of tool 


2D / 2.5D bake:

* * "Bake 2d gcode (vertex only)" - click it and you will get a gcode only vertex of selected object/s. 
it is cool to generate drills.

* * "bake gcode" if (edges/s = false) - you will gate all edges of selected object/s without edges with are share with two neighborhood faces ( :/ my english :( ). 
it is perfect to generate some sign/s, letters

* * "bake gcode" if (edges/s = true) - you will gate all edges of selected object/s

* * "bake gcode (+tc)" - Tool compensation for 2d/2.5d bake. if (pressed) generator will try to make path with tool compensation. ( if "out/in" is not press you will get out of the object tool compensation, if press over obejct )

* * holders - it will generate a holders for milling deatail.

* * multipass - use for multi pass mil 2d/2.5d cam. counts of pass, height of mill pass


3D bake:

* * "bake gcode" it generate 3d gcode - tool will pass from top to down if "pass 90" is true it will add 90` pass
* * subdetect - it is value for sub detection / pubpixels. higher the slower but more accurate.
* * sub pass - at a sub detect the path to be generated

3D bake - diagram explaining what is what [http://www.yoyo.ghost.pl/down/mgcodegenerator_3dbake.jpg](http://www.yoyo.ghost.pl/down/mgcodegenerator_3dbake.jpg)

work example, dxf file download from web, import to blender, adds some mods, make nice render and generate gcode
:http://yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mGcodeGenerator%su31%20test


a few words about how to use it
:http://translate.google.com/translate?js=n&prev=_t&hl=en&ie=UTF-8&layout=1&eotf=1&u=http%3A%2F%2Fgravity-sux.blogspot.com%2F2010%2F05%2Fcnc-tutorial-jak-narysowac-i-wyciachac.html&sl=auto&tl=en translate to english
:http://gravity-sux.blogspot.com/2010/05/cnc-tutorial-jak-narysowac-i-wyciachac.html oryginal polish wersion

## # screenshots

* * 2d beak examples
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?ext=jpg&w=800&mkMini=./upload/1257719243_su31_test3.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?ext=jpg&w=800&mkMini=./upload/1257719243_su31_test3.jpg)
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1257719157_su31_test2.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1257719157_su31_test2.jpg)

* * 2.5d beak examples 
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1260632601_sany0007_.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1260632601_sany0007_.jpg)

* * 3d beak examples
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1258062206_2009-11-12%2022.40.19.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1258062206_2009-11-12%2022.40.19.jpg)
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1258060939_mGcodeGenerator_to_3dcam.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1258060939_mGcodeGenerator_to_3dcam.jpg)
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1284720328_3dcam_edge_tune.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1284720328_3dcam_edge_tune.jpg)

* * tools and futures :)

* pockets
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1351687142_pocket_fix.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1351687142_pocket_fix.jpg)

* holders
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1264506447_mGcodeGenerator_adwentowe_trzymatka2.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1264506447_mGcodeGenerator_adwentowe_trzymatka2.jpg)

* tool compensation
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1261217281_mGcodeGenerator_2dcam_toolOffset2.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1261217281_mGcodeGenerator_2dcam_toolOffset2.jpg)
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1258047399_tool_size.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1258047399_tool_size.jpg)

* multipass
[http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1269520624_multipass.jpg](http://www.yoyo.ghost.pl/fb/script_mybusybox.php?&ext=jpg&w=800&mkMini=./upload/1269520624_multipass.jpg)

* more more and more 
:http://www.yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mgcodegenerator#p:72;c:24&s=mgcodegenerator
:http://www.yoyo.ghost.pl/fb/?subPage=na_tapecie&tag=mgcodegenerator#p:216;c:24&s=cnc


## # video & video tutorials

* *preview
[http://www.youtube.com/watch?v=fl3om2mG5gA](http://www.youtube.com/watch?v=fl3om2mG5gA)

* *how to mill text in it 
:http://www.youtube.com/watch?v=f3_pOrRqC2g - using pockets
:http://www.youtube.com/watch?v=MCBy2FI1Y2w

* *how to impornt dxf file
:http://www.youtube.com/watch?v=FAEthFgAL0I - example (bed for bearings)
:http://www.youtube.com/watch?v=q0r5yoUFMbU

* *tool compensation
[http://www.youtube.com/watch?v=vkUwFFLSGUI](http://www.youtube.com/watch?v=vkUwFFLSGUI)


## # feed back
Bart&#322;omiej Ceglik
yoyoek[ no spam ]wp[ dot ]pl

if someone can correct my spelling :/ 
