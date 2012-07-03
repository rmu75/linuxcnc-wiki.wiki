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
