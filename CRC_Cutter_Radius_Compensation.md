## What is CRC Cutter Radius Compensation
Here is our interpreter manual info on that 
[http://linuxcnc.org/docs/devel/html/gcode/tool_compensation.html#sec:cutter-compensation](http://linuxcnc.org/docs/devel/html/gcode/tool_compensation.html#sec:cutter-compensation)
Cutter Compensation allows the programmer to program the tool path without knowing the exact tool diameter.
The only caveat is the programmer must program the lead in move to be,
at least as long as the largest tool radius that might be used.

There are two possible paths the cutter can take while cutter compensation is
'''on to the left or right side of a line when facing the direction of cutter motion from behind the cutter.'''
    To visualize this imagine you were standing on the part walking behind the tool as it progresses across the part.<br>
'''G41 is your left side of the line and G42 is the right side of the line.'''<br>
![crc_path_dir.jpg]({{ site.baseurl }}/images/crc_path_dir.jpg)<br>
The end point of each move depends on the next move.
    If the next move creates an outside corner the move will be to the end point of the compensated cut line.
    If the next move creates in an inside corner the move will stop short so to not gouge the part.

## Usige G-code internal G10 tooltable settings
To get best quality of your Parts it is necessary and common to go more then one time over the Path in different tool distance to the Part. 

This is best to do on G-code using G41/G42 
Example G41 D1 sets the Machine to Calculate the offset to the given G-code as tooltable Radius Left to the path direction! 

You can get real quick  good parts by doing a rough cut, a smooth cut, and a finish path with '''same tool''', but with '''different diameter values'''.<br>
Where G10 L1 P1 R2.49 is used to set the tooltable out of the G-code so no handling to the tooltable is needed<br>
![crc_path.jpg]({{ site.baseurl }}/images/crc_path.jpg)

picture above shows the effect of a g-code program like <br>

G17 G21 G54 G90 G61<br>
(Working on G10 L1 setting tooltable at runtiume)<br>
'''(T1 Real diameter 4.98 D1  G10 L1 P1 R2.49)'''<br>
<b>(T1 Rogph Diameter 6.0 D1)</b><br>
<b>(T1 Smooth diameter 5.2 D1)</b><br>
T1 M06<br>
G00 X-5 Y5 S100 M03<br>
Z2<br>
G01 Z-5 F100<br>
'''G10 L1 P1 R3'''<br>
G41 D1 (call first tool Diameter Rogph)<br><br>

(Path simple square)<br>
O100 sub<br>
G03X0 Y10 I0 J5 F1200<br>
G01 X0 Y20<br>
X20 Y20<br>
X20 Y0<br>
X0 Y0<br>
X0 Y10<br>
G03X-5 Y15 I-5 J0<br>
G00 Z30<br>
(CRC off in sub)<br>
G40<br>
O100 endsub<br>

(roghing path)<br>

O100 call<br>
(reset to the startpoint)<br>
G00 X-5 Y5 S100 M03<br>
Z2<br>
G01 Z-5 F100<br>
(change tooltable and reload tooltable with G10)<br>
'''G10 L1 P1 R2.6'''<br>
(call the smooth path)<br>
G41 D1<br>
O100 call<br>

(finish path)<br>
G00 X-5 Y5 S100 M03<br>
Z2<br>
G01 Z-5 F100<br>
'''G10 L1 P1 R2.49'''<br>
G41 D1<br>
O100 call<br>

M30<br><br>

This is best to use if you will often change parts.<br>

you can also set more tool diameters in the tooltable and use the offsets '''Dxx'''<br>
G41 D11 ...G41 D1<br>
it is common use to set T1 T11 T21 as the same tool and use D1 D11 D12 as the Diameter CRC offset values.<br>

* * Written By Lothar Sammel Germany
