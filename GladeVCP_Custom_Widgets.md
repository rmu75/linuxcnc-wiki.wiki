Here we attempt to describe how to build a custom glade widget using python.<br>
Note i am not a programmer by trade, more of a hacker, so what I show you works, but there may be better ways.<br>
This is current as of June 2012 (under construction)

We will use a calculator widget that is already in linuxcnc (master) 
<toc><br><br>
## # Custom stand-alone GTK widget
We will start with a regular custom widget program that uses GLADE to build the display but this widget is not included in the GLADE interface.

I found this calculator widget on the net: [http://sraji.wordpress.com/2009/09/08/calculator-using-python-and-glade/](http://sraji.wordpress.com/2009/09/08/calculator-using-python-and-glade/) <br>
I changed the keys a a bit for my use and switched to glade builder from libraryglade<br> 
here is the source code: upload:custom_calculator.zip<br>
I apologize - this program uses leading tabs instead of spaces -that sucks but thats what the original program used.<br> 
![calculator.png]({{ site.baseurl }}/images/calculator.png)
If you run this with: python newcalculatorglade.py<br>
It will display a calculator and pushing keys will change the display and pushing equals will do the math.<br>
### # What do we start with?
When building a custom widget we pick an object that is close to what we want and then add to it from there.(thats the calculator example)<br>
In the case of a really custom widget - one where you want to draw things you pick a widget and 'override' its original function calls and make it do what you want.<br>
here is an example for a clock using gtkDrawingArea:<br>
[http://www.pygtk.org/articles/cairo-pygtk-widgets/cairo-pygtk-widgets.htm](http://www.pygtk.org/articles/cairo-pygtk-widgets/cairo-pygtk-widgets.htm) <br>
[http://www.pygtk.org/articles/cairo-pygtk-widgets/cairo-pygtk-widgets2.htm<br>](http://www.pygtk.org/articles/cairo-pygtk-widgets/cairo-pygtk-widgets2.htm<br>)
here is another one - this one use the base class widget: <br>
[http://www.pygtk.org/articles/writing-a-custom-widget-using-pygtk/writing-a-custom-widget-using-pygtk.htm](http://www.pygtk.org/articles/writing-a-custom-widget-using-pygtk/writing-a-custom-widget-using-pygtk.htm) <br>
### # looking at the code
|| This is the pre amble to set things up<br>The first line lets you run this program from the gui by clicking on it<br>Importing sys and math allows system calls and math functions<br>importing pygtk actually seems not necessary - you could remove it.<br> importing gtk is necessary<br>If importing gtk fails an error message is printed and the program ends<br>  || ![calculator_code1.png]({{ site.baseurl }}/images/calculator_code1.png) ||
|| Here we initialize the class <br> The class name is the generic name for our widget - Calculator<br> the eval_string is a variable used through out the program<br>gladefile is the path/name of the GLADE file we have produced for this widget. In this case it assumes that the glade file is in the path that the program was launched from which is probably not a good assumption.Gtk.builder is the method that builds our widget from the glade file. Then we write a dictionary of the signals and corresponding function calls. The signals were picked in the GLADE editor. Using a dictionary is one way of connecting signals- another common one seen is letting GLADE autoconnect them. If that is done the function calls names are the same as the signalnames, <br> Then we connect the signals. At the end we tell builder to find the window_calculator object in the GLADE file and show it || ![calculator_code2.png]({{ site.baseurl }}/images/calculator_code2.png) ||
||We skipped a few lines here.<br> here is the code that the signals from the calculator buttons call<br>.At the bottom is the funny if __name__ = __main__ command. This lets the program know if it is launched stand alone to run the commands under it. other wise it will just call the initialization code. The cal = Calculator() is the instantiation command, it creates an object of class Calculator, then the next command calls gtk.main() so it listens for signals from the buttons<br>|| ![calculator_code3.png]({{ site.baseurl }}/images/calculator_code3.png) ||
## # Custom GTK widget in glade editor
Now we want it to show up in the glade editor so we can add it to other containers.<br>
upload:calculator_widget.zip <br>
The first problem is that by building it with the GLADE editor we had to add it to a top window.<br>
A top window can not be put into anything else so we must re-parent the custom widget.<br>
(This would not be true if we had built the widget without the GLADE editor.)<br>
I have found out that if you right click any widget in the glade editor that you can force it to be a top widget - so you then you wouldn't need to re-parent <br>
In this version of the widget we added functions to change the display font, to get the current value, to set the display value and to get that preset-value later and set the display as editable or not.<br>
The GLADE editor uses Gobject to interact with the widget while displaying it, so we must add that to our program if we want to be able to interact with the widget live.<br>
### # looking at the new code
||We import pango so we can do font changes.The arrow points to code that finds the path to where the program actually is rather then where it was called from. This is used later to load the glade file, which is assumed in the same folder as this program. We also import Gobject needed for GLADE interaction. <br><br> Note that our calculator class is now subclassed from VBox. Meaning it is based on (and acts like) GTK's VBox widget.  The first purple box shows the Gobject code for some attributes that we would like to be able to change in the glade editor<br><br>The second shows some new variables - note font and is_editable are the same as the Gobject attributes names -|| ![widget_code1.png]({{ site.baseurl }}/images/widget_code1.png) ||
||This arrow points to where we re-parent out widget to our Vbox<br> The rest of the code is the functions to get and set the attributes<br> || ![widget_code2.png]({{ site.baseurl }}/images/widget_code2.png) ||
||These are the functions that Gobject calls when attributes changes<br> Note that when when are attributes are set we call the appropriate function to actually do the work.<br><br>In the main function (used for testing) note that you can set the attributes directly by calling their function directly.|| ![widget_code3.png]({{ site.baseurl }}/images/widget_code3.png) ||
### # How to add widget to GLADE editor

There are two files that we must edit (talking about RIP compiled version)<br>
HAL_python.xml and halpythonplugin.py <br>
## # hal_pythonplugin
![hal_pythonplugin_01.png]({{ site.baseurl }}/images/hal_pythonplugin_01.png)
## # HAL_python.xml
![xml_03.png]({{ site.baseurl }}/images/xml_03.png)
![xml_01.png]({{ site.baseurl }}/images/xml_01.png)
<br>
|| Here we add some commands so that the number-of-items question is not asked and some other option are not shown<br>These come up because thw widget is based on the VBox widget. || ![xml_02.png]({{ site.baseurl }}/images/xml_02.png) ||
