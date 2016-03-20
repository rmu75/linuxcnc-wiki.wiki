# Back / Rear Tool Lathe Info

<toc><br><br>


## # Axis .axisrc file settings.

To display a rear tool lathe in Axis, create an .axisrc file in your home directory and place the following code.


<pre>
if lathe:
    bind_axis("Down", "Up", 0)
    def set_view_y(event=None):
	widgets.view_z.configure(relief="link")
	widgets.view_z2.configure(relief="link")
	widgets.view_x.configure(relief="link")
	widgets.view_y.configure(relief="sunken")
	widgets.view_p.configure(relief="link")
	vars.view_type.set(4)
	o.reset()
	glRotatef(90, 1, 0, 0)
	glRotatef(90, 0, 1, 0)
	if o.canon:
 		mid = [(a+b)/2 for a, b in zip(o.canon.max_extents, o.canon.min_extents)]
 		glTranslatef(-mid[0], -mid[1], -mid[2])
 		size = [(a-b) for a, b in zip(o.canon.max_extents, o.canon.min_extents)]
 		o.set_eyepoint_from_extents(size[0], size[2])
 	else:
		o.set_eyepoint(5.)
	o.perspective = False
	o.lat = -90
	o.lon = 0
	o.tkRedraw()
  
[TclCommands.set_view_y](TclCommands.set_view_y.html) = commands.set_view_y = set_view_y
root_window.bind("v", commands.set_view_y)
root_window.after_idle(commands.set_view_y)
</pre>


## # Linuxcnc tool orientations & arcs
 

Information on rear/back tool display linuxcnc

![tool_positions-FandB.png]({{ site.baseurl }}/images/tool_positions-FandB.png)

the above image shows how the linuxcnc tools should be shown for current tool orientations (as of 2.5.x)
the front tool display is the current orientations,
the Rear / back tool post is what it should look like if implemented properly.
also shown is Arc directions when programed and back plotted. 


## # Fanuc like tool orientations & Arcs

![tool_positions-FandB-fanuc2.png]({{ site.baseurl }}/images/tool_positions-FandB-fanuc2.png)

if Linuxcnc is ever to to be updated to follow fanuc, mitsubishi, hass, or other larger industrial controls, the above is what should be implemented. 
also shown is Arc directions when programed and back plotted. 

