# Comix for Crankers
## Start with an apt file, end with Emc motion
## (if you'd like to use my test file ... upload:squareTJP-1.apt   )
<br>
### Begin by opening a terminal and be familiar with where your files are located
### You must have apt360, postp, and vapt installed for this to work
### At the prompt, enter
<pre>apt /apt360/examples/squareTJP-1.apt | /vapt/vapt.py </pre> 
### I know thats a mouthful but try it & adjust for your locations & example choice
![tut01-cmdline.png]({{ site.baseurl }}/images/tut01-cmdline.png)
![tut02-vapt2.png]({{ site.baseurl }}/images/tut02-vapt2.png)

### The file was processed, and appears graphically in the vapt window.
### At the same time, some gcode was produced. Lets look at that.
### Open your text editor, then open the file squareTJP-1.tap (in your current directory)
### The extension is .tap becuz traditionally, nc machines used paper tap(e).

<br>
![tut03-ls-tap.png]({{ site.baseurl }}/images/tut03-ls-tap.png)
![tut05-kate-gcode1.png]({{ site.baseurl }}/images/tut05-kate-gcode1.png)
### Run EMC2 and load the .tap file ( use 'any' in the file selector dialog )
### We got a problem in the gcode. The 'post' doesnt follow the emc specs (yet).
### But it's a tiny error, and we can 'hack' it by interactively asking emc what it wants.
### This technique only address the 1st error that emc reports.
### Here, I guessed that emc didnt like the % at the beginning, so I whack it :)

<br>
![tut06-emcRun-1.png]({{ site.baseurl }}/images/tut06-emcRun-1.png)
![tut06-editpercentout.png]({{ site.baseurl }}/images/tut06-editpercentout.png)

### Another small problem to hack...
### The program didnt have a feedrate, so lets add F50. before any coordinated motion.
### ( G00 doesn't need a feedrate, because it uses Rapid velocity. )

<br>
![tut06-runEmc-2.png]({{ site.baseurl }}/images/tut06-runEmc-2.png)
![tut07-editaddfrate.png]({{ site.baseurl }}/images/tut07-editaddfrate.png)

### We're close to the end of the file now, so most is ok.
### The end of the file is missing a conclusion, so lets add M02.

<br>
![tut08-eofng.png]({{ site.baseurl }}/images/tut08-eofng.png)
![tut08-editaddm02.png]({{ site.baseurl }}/images/tut08-editaddm02.png)

### Woohoo! it's all loaded and no complaints!

<br>
![tut10-emcHappy.png]({{ site.baseurl }}/images/tut10-emcHappy.png)

### and it runs! using open source cad & open source cnc
<br>
<b> kudos to the authors of EMC and APT360! </b> ![tut11-emcrunsaptcode-mehappy.png]({{ site.baseurl }}/images/tut11-emcrunsaptcode-mehappy.png)
