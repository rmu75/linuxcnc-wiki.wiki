# Gscreen Development / Docs
Gscreen is a screen for running gcode in linuxcnc.<br>
The mandate for it's development is a more natural screen for machinists and relative ease of customization<br>
I'm open to suggestions and code patches - send them to the linuxcnc dev maillist or post on the forum<br>
 
<toc><br><br>
![gscreen2.png]({{ site.baseurl }}/images/gscreen2.png)

## # Programming Features
programmed in python - powerful and easy to read language<br>
uses GTK screen widgets - GTK is common, powerful, supports GLADE, has lots of examples and looks natural in Ubuntu <br>
uses GLADE for screen layout - GLADE is a point and click screen widget editor -you can easily edit the layout with out programming.<br>
uses GLADEvcp widgets - GLADEvcp widgets are designed for machine control and include hooks for HAL pins<br>
Theme-able - GTk screens can have themes just like the desktop. It changes the look and feel of the screen. Themes can be edited separately<br>

## # Operational Features
Designed with a touch screen in mind though keyboard is needed for MDI and Gcode editing so far.<br>
has a graphical display of the tool movement like AXIS (it use some of the same code)<br>
can have two display screens (monitors)<br>
Can edit Gcode on screen<br>
supports XYZA mills and XZ lathes<br>
Hoping for a more natural industrial look and feel<br>
supports embeded windows such as webcams<br>
has two user message systems that can be accessed from HAL pins the error status line on top and a dialog system.<br>

![gscreen3.png]({{ site.baseurl }}/images/gscreen3.png)
## # Operation
### # Estop
In the top right you will see the Estop button with two LEDs.<br>
Press once to get out of Estop, again to turn the machine on, and again to Estop /Machine off<br>
### # Mode
On the bottom right is the mode button<br>
This switches between Startup, Manual, MDI and Auto mode.<br>
Each one has different button options that will show up.<br>
### # Menu
The Menu button is right close to the bottom<br>
Double clicking this will switch the Main screen from the running, preference and debugging screens<br>
at this time you can also switch between these tabs at the upper left (you can see the tabs showing)<br> 
when in auto mode single clicking this will switch the center tab window between any available tabs<br>
Any optionally loaded tab programs will be shown here<br>

