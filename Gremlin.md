# Gremlin Development Notes

Gremlin is a backplot application that may be used with user interfaces.<br>

For now, this will be a place for notes on particular issues with Gremlin. Hopefully, it will become a comprehensive reference that may be used to create a formal entry into the manual.

## hershey.py?
<html><img style="float:right" src="http://wiki.linuxcnc.org/uploads/hershey_font.png"></html>
It took me a while to find out why hershey.py has the hershey name. The answer may be here: [http://en.wikipedia.org/wiki/Hershey_font](http://en.wikipedia.org/wiki/Hershey_font) and [http://www.ghostscript.com/doc/current/Hershey.htm](http://www.ghostscript.com/doc/current/Hershey.htm) . hershey.py has on-board the font data for digits 0-9, -, ., and upper-case letters G, X, Y, Z, U, V, W for labeling axes and the reference frame (for example G54).</td>

## Soft Limit Box and Tool Offsets
While using Gremlin, I had instances where the tool would travel across the soft limit lines. If the soft limit values in the .ini file are set to match the machine's firm limits (limit sensors) or hard limits (physical contact with housings or bumpers), the soft limits can provide a safer and more convenient means to deal with running to an end of travel. With the proper settings, the firm or hard limits should never be crossed. This seems to work physically, but not virtually on the display. Analyzing the problem seems to come down to how tool offsets are or are not handled. Here is an example.
<html><table><tr>
<td style="padding:10px;"><img src="http://wiki.linuxcnc.org/uploads/G49_TLO_Off.png"><br>Figure 1</td>
<td style="padding:10px;"><img src="http://wiki.linuxcnc.org/uploads/G43_TLO_On.png"><br>Figure 2</td>
</tr></table></html>
Using gedit on the configuration's .var file, I changed all register values to 0.000000, except for #5220 = 1.000000. This makes all coordinate systems (G53, G54-9) origins at machine zero. I edited the .tbl file to zero all offsets except T1 with an offset of X=-1 and Z=-3. My configuration is for a lathe sim, so other axes don't matter. The configuration's limits are set to [AXIS_0], MIN_LIMIT = -7.0, MAX_LIMIT = 3.0; [AXIS_2], MIN_LIMIT = -8.0, MAX_LIMIT = 2.0. Figure 1 shows the tool and soft limit location (red dotted line) with G49, tool offsets Off. Figure 2 shows G40, tool offsets On. No axis motion happens when switching between G49 and G43, or at least until a position change is called, so in figure 2 the tool should still be within the soft limit. Whether or how to fix this is unresolved.

## glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
    def redraw(self):
        s = self.stat
        s.poll()

        machine_limit_min, machine_limit_max = self.soft_limits()
...
        if self.get_show_limits():
            print '*** Tool Offsets =', self.stat.tool_offset
            glLineWidth(1)
            glColor3f(1.0,0.0,0.0)
            glLineStipple(1, 0x1111)
            glEnable(GL_LINE_STIPPLE)
            glBegin(GL_LINES)

            if self.is_rear_tool_post_lathe():
                x_dir = -1
            else:
                x_dir = 1
            # Draw 3d box at soft limits for X, Y, and Z axes
            glVertex3f(x_dir * (machine_limit_min[0]<span style=background-color:#ffff88> - self.stat.tool_offset[0]</span>), machine_limit_min[1]<span style=background-color:#ffff88> - self.stat.tool_offset[1]</span>, machine_limit_max[2]<span style=background-color:#ffff88> - self.stat.tool_offset[2]</span>)
            glVertex3f(x_dir * (machine_limit_min[0]<span style=background-color:#ffff88> - self.stat.tool_offset[0]</span>), machine_limit_min[1]<span style=background-color:#ffff88> - self.stat.tool_offset[1]</span>, machine_limit_min[2]<span style=background-color:#ffff88> - self.stat.tool_offset[2]</span>)

            glVertex3f(x_dir * (machine_limit_min[0]<span style=background-color:#ffff88> - self.stat.tool_offset[0]</span>), machine_limit_min[1]<span style=background-color:#ffff88> - self.stat.tool_offset[1]</span>, machine_limit_min[2]<span style=background-color:#ffff88> - self.stat.tool_offset[2]</span>)
            glVertex3f(x_dir * (machine_limit_min[0]<span style=background-color:#ffff88> - self.stat.tool_offset[0]</span>), machine_limit_max[1]<span style=background-color:#ffff88> - self.stat.tool_offset[1]</span>, machine_limit_min[2]<span style=background-color:#ffff88> - self.stat.tool_offset[2]</span>)
...
</pre></td></tr></table></html>
<br>
![G43_TLO_On-2.png]({{ site.baseurl }}/images/G43_TLO_On-2.png)
<br>
Getting closer.
<br>
The grid may be harder because draw_grid_lines_permuted calls draw_grid_lines and it looks like a fix to draw_lines will break draw_lines_permuted.

## Adding Rear Tool Lathe Features
Some features are needed for the development of a user interface for a lathe using a tool post or changer located behind the spindle. Primarily, the X axis direction has been changed so that the X plus direction points away from the normal operator position. The issues that come from this are:

### # How best to flag this configuration so that software applies the proper actions?
The solution so far is to check the .ini file GEOMETRY tag for "-XY". The the code path parallels the code for LATHE=1:

### gremlin.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
class Gremlin(gtk.gtkgl.widget.DrawingArea, glnav.GlNavBase,
              rs274.glcanon.GlCanonDraw):
...
        temp = inifile.find("DISPLAY", "LATHE")
        self.lathe_option = bool(temp == "1" or temp == "True" or temp == "true" )
        <span style=background-color:#ffff88>temp2 = inifile.find("DISPLAY", "GEOMETRY")</span>
        <span style=background-color:#ffff88>self.is_rear_tp_lathe = bool(temp2 == "-XZ")</span>
...
    def is_lathe(self): return self.lathe_option
    <span style=background-color:#ffff88>def is_rear_tool_post_lathe(self): return self.is_rear_tp_lathe</span>
</pre></td></tr></table></html>

### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
class GLCanon(Translated, [ArcsToSegmentsMixin):](ArcsToSegmentsMixin):.html)
...
    def draw_axes(self, n, letters="XYZ"):
...
            if self.is_lathe():
...
    def calc_extents(self):

        self.min_extents, self.max_extents, self.min_extents_notool, self.max_extents_notool = gcode.calc_extents(self.arcfeed, self.feed, self.traverse)
        if self.is_rear_tp_lathe:
            # the min/max come in from gcode_calc extents as the negative of the actual value
            # if we're displaying a plot for a rear TP lathe
            self.min_extents[0] *= (-1)
            self.max_extents[0] *= (-1)   
...
    def draw_axes(self, n, letters="XYZ"):
        glNewList(n, GL_COMPILE)
        x,y,z,p = 0,1,2,3
        s = self.stat
        view = self.get_view()


        glColor3f(*self.colors['axis_x'])
        glBegin(GL_LINES)
        if self.is_rear_tool_post_lathe():
            glVertex3f(-1.0,0.0,0.0)
        else:
            glVertex3f(1.0,0.0,0.0)
        glVertex3f(0.0,0.0,0.0)
        glEnd()

        if view != x:
            glPushMatrix()
            if self.is_lathe():
                <span style=background-color:#ffff88>if self.is_rear_tool_post_lathe():</span>
                    <span style=background-color:#ffff88>glTranslatef(-1.3, 0, 0)</span>
                    <span style=background-color:#ffff88>glRotatef(-90, 0, 0, 1)</span>
                    <span style=background-color:#ffff88>glRotatef(90, 0, 1, 0)</span>
                <span style=background-color:#ffff88>else:</span>
                    <span style=background-color:#ffff88>glTranslatef(1.3, -0.1, 0)</span>
                    <span style=background-color:#ffff88>glTranslatef(0, 0, -0.1)</span>
                    <span style=background-color:#ffff88>glRotatef(-90, 0, 1, 0)</span>
                    <span style=background-color:#ffff88>glRotatef(90, 1, 0, 0)</span>
                    <span style=background-color:#ffff88>glTranslatef(0.1, 0, 0)</span>
...
</pre></td></tr></table></html>
### # The Gremlin X axis origin arrow needs to point up instead of down
### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
        glColor3f(*self.colors['axis_x'])
        glBegin(GL_LINES)
        <span style=background-color:#ffff88>if self.is_rear_tool_post_lathe():</span>
            <span style=background-color:#ffff88>glVertex3f(-1.0,0.0,0.0)  # Draws line up</span>
        <span style=background-color:#ffff88>else:</span>
            <span style=background-color:#ffff88>glVertex3f(1.0,0.0,0.0)  # Draws line down</span>
        <span style=background-color:#ffff88>glVertex3f(0.0,0.0,0.0)</span>
        glEnd()

        if view != x:
            glPushMatrix()
            if self.is_lathe():
                <span style=background-color:#ffff88>if self.is_rear_tool_post_lathe():</span>
                    <span style=background-color:#ffff88>glTranslatef(-1.3, 0, 0)  # Draws an X above the line</span>
                    <span style=background-color:#ffff88>glRotatef(-90, 0, 0, 1)</span>
                    <span style=background-color:#ffff88>glRotatef(90, 0, 1, 0)  # Rotates it to face the viewer</span>
                <span style=background-color:#ffff88>else:</span>
                    <span style=background-color:#ffff88>glTranslatef(1.3, -0.1, 0)</span>
                    <span style=background-color:#ffff88>glTranslatef(0, 0, -0.1)</span>
                    <span style=background-color:#ffff88>glRotatef(-90, 0, 1, 0)</span>
                    <span style=background-color:#ffff88>glRotatef(90, 1, 0, 0)</span>
                    <span style=background-color:#ffff88>glTranslatef(0.1, 0, 0)</span>
...
</pre></td></tr></table></html>

### # The tool tip image is on the wrong side of the tool's control point
Study of how tool orientation 9 is drawn
### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
        if orientation == 9:
            glBegin(GL_TRIANGLE_FAN)
            for i in range(37):  # 10 degree increments in 360
                t = i * math.pi / 18  # angle in Radians
                glVertex3f(radius * math.cos(t), 0.0, radius * math.sin(t))
            glEnd()
...
</pre></td></tr></table></html>
<br>
This image shows a circle using the same GL_TRIANGLE_FAN method except at 30 degree increments.<br>
![to9_fan-1.png]({{ site.baseurl }}/images/to9_fan-1.png) <br>
This sheds light on the other tool orientations which prompts a proper fix.<br>
...<br>
The fix was easier than I thought. I copied the existing orientation map and swapped settings for 2 and 3, 6 and 8, and 1 and 4. Easy peasy.
### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
    def lathetool(self, current_tool):

        <span style=background-color:#ffff88>if self.is_rear_tool_post_lathe:</span>
            <span style=background-color:#ffff88>lathe_shapes = [</span>
                <span style=background-color:#ffff88>None,                           # 0</span>
                <span style=background-color:#ffff88>(-1,-1), (-1,1), (1,1), (1,-1), # 1..4</span>
                <span style=background-color:#ffff88>(0,-1), (-1,0), (0,1), (1,0),   # 5..8</span>
                <span style=background-color:#ffff88>(0,0)                           # 9</span>
            <span style=background-color:#ffff88>]</span>
        <span style=background-color:#ffff88>else:</span>
            <span style=background-color:#ffff88>lathe_shapes = [</span>
                <span style=background-color:#ffff88>None,                           # 0</span>
                <span style=background-color:#ffff88>(1,-1), (1,1), (-1,1), (-1,-1), # 1..4</span>
                <span style=background-color:#ffff88>(0,-1), (1,0), (0,1), (-1,0),   # 5..8</span>
                <span style=background-color:#ffff88>(0,0)                           # 9</span>
            <span style=background-color:#ffff88>]</span>
...
        if orientation == 9:
            glBegin(GL_TRIANGLE_FAN)
            for i in range(37):  # 10 degree increments in 360
                t = i * math.pi / 18  # angle in Radians
                glVertex3f(radius * math.cos(t), 0.0, radius * math.sin(t))
            glEnd()
        else:
#            dx, dy = self.lathe_shapes[orientation]
            <span style=background-color:#ffff88>dx, dy = lathe_shapes[orientation]</span>
            min_angle = min(backangle, frontangle) * math.pi / 180
            max_angle = max(backangle, frontangle) * math.pi / 180
...
</pre></td></tr></table></html>

### # The soft limit and grid borders are reversed on the X axis
fix for limits<br>
### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
    def redraw(self):
        s = self.stat
        s.poll()

        machine_limit_min, machine_limit_max = self.soft_limits()
...
        if self.get_show_limits():
            glLineWidth(1)
            glColor3f(1.0,0.0,0.0)
            glLineStipple(1, 0x1111)
            glEnable(GL_LINE_STIPPLE)
            glBegin(GL_LINES)

            <span style=background-color:#ffff88>if self.is_rear_tool_post_lathe():</span>
                <span style=background-color:#ffff88>x_dir = -1</span>
            <span style=background-color:#ffff88>else:</span>
                <span style=background-color:#ffff88>x_dir = 1</span>
            # Draw 3d box at soft limits for X, Y, and Z axes
            glVertex3f(<span style=background-color:#ffff88>x_dir *</span> machine_limit_min[0], machine_limit_min[1], machine_limit_max[2])
            glVertex3f(<span style=background-color:#ffff88>x_dir *</span> machine_limit_min[0], machine_limit_min[1], machine_limit_min[2])

            glVertex3f(<span style=background-color:#ffff88>x_dir *</span> machine_limit_min[0], machine_limit_min[1], machine_limit_min[2])
            glVertex3f(<span style=background-color:#ffff88>x_dir *</span> machine_limit_min[0], machine_limit_max[1], machine_limit_min[2])
...
</pre></td></tr></table></html>
<br>
fix for grid<br>
### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
    def draw_grid_lines(self, space, (ox, oy), (dx, dy), lim_min, lim_max,
            inverse_permutation):
        # draw a series of line segments of the form
        #   dx(x-ox) + dy(y-oy) + k*space = 0
        # for integers k that intersect the AABB [lim_min, lim_max]
        lim_pts = [
                (lim_min[0], lim_min[1]),
...
            <span style=background-color:#ffff88>if self.is_rear_tool_post_lathe():</span>
                <span style=background-color:#ffff88>x_dir = -1</span>
            <span style=background-color:#ffff88>else:</span>
                <span style=background-color:#ffff88>x_dir = 1</span>

            glVertex3f(*inverse_permutation((x0, <span style=background-color:#ffff88>x_dir *</span> y0, lim_min[2])))
            glVertex3f(*inverse_permutation((x1, <span style=background-color:#ffff88>x_dir *</span> y1, lim_min[2])))
...
</pre></td></tr></table></html>

### # The part X axis extent bar is reversed
Fixed by Rogge

### # G5x application of X offset reversed
### glcanon.py
<html><table style="border:1px solid black; background-color:#ccddff; padding:10px;"><tr><td>
<pre>
...
class [GlCanonDraw:](GlCanonDraw:.html)
    colors = {
        'traverse': (0.30, 0.50, 0.50),
...
    def redraw(self):
        s = self.stat
        s.poll()
...
        if self.get_show_live_plot() or self.get_show_program():

            alist = self.dlist(('axes', self.get_view()), gen=self.draw_axes)
            glPushMatrix()
            if self.get_show_relative() and (s.g5x_offset[0] or s.g5x_offset[1] or s.g5x_offset[2] or
                                             s.g92_offset[0] or s.g92_offset[1] or s.g92_offset[2] or
                                             s.rotation_xy):
                olist = self.dlist('draw_small_origin',
                                        gen=self.draw_small_origin)
                glCallList(olist)
                g5x_offset = self.to_internal_units(s.g5x_offset)[:3]
                <span style=background-color:#ffff88>if  self.is_rear_tool_post_lathe():</span>
                    <span style=background-color:#ffff88>g5x_offset[0] *= -1</span>
                g92_offset = self.to_internal_units(s.g92_offset)[:3]
...
</pre></td></tr></table></html>

<br>
Other features may need work, such as G92?
<br>

Created 2013/01/23, Kirk Wallace
