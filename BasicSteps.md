[Pasos Basicos en Espanol](Pasos_Basicos_en_Espanol.html)

## Log in before editing pages

Because of wiki-spamming bots, this wiki now requires that you log in before editing pages. Anyone can log in. You don't have to register or anything.<br>  
this can be done on [Preferences](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?action=editprefs) <br>

Choose a name for yourself, and in the box marked 'Administrator Password' enter the name of our mascot, whose picture is in the upper right of this page.  If you don't know his name, please ask someone involved with the linuxcnc project.  Sorry for this.  Previously we had the wiki password right here, but it allowed spammers to vandalize the wiki and we've unfortunately had to remove it now. <br>

Now, each page will have an 'Edit' link at the bottom. <br>
Make sure that your browser will accept session cookies from wiki.linuxcnc.org.

## Help with Markup
Most text will appear as you type it, but HTML and/or special wiki codes can be used to enhance appearance.
Text formatting info for this wiki can be found at: [usemod.com](https://www.usemod.org/cgi-bin/wiki.pl?TextFormattingRules)

You can see the result of your edits by using the "preview" button at the bottom of the edit window. The recomposed page will be shown below the "preview" button. Remember to "save" after you get the preview to appear as you intended.

If you want, you can use &#60;br&#62; to create additional carriage-return/linefeeds in places. The software respects normal carriage returns in most places.

If you want to create a link and new page you can just include a keyphrase with more than one capital letter. You can string together several words with no spaces, but capitalize each word.<br>
<br> &#76;ikeThis <br><br> 
This is called a &#87;ikiName, and makes the wiki create a link.  After saving you need to click the ? mark next to the &#76;ikeThis[?] to edit the newly created page.

The question mark on the original page is automatically removed and replaced by a link the first time you click on it.

Do not edit the keyphrase after creating the link or the link will no longer point to your new page.

If for some reason you prefer NOT to use the Caps auto-url scheme, just use any free text, but enclose your text in double square brackets and the enclosed text will be used to create a link.

&#91;[like this]&#93;  

You can also create external links that display the text of your choice by enclosing the URL and text label within brackets e.g. <nowiki>[Our Web Site](http://www.linuxcnc.org)</nowiki> will display [Our Web Site](http://www.linuxcnc.org) and be linked properly.

Finally, if you are a bit nervous of saving your first edits, you can see those scratchings on the [SandBox](SandBox.html) page without fear that you will trash anything important.

Full documentation on using this wiki can be found at: [usemod.org](https://www.usemod.org/cgi-bin/wiki.pl?UseModWiki)

## Some notes on style
<nowiki>When choosing page names, don't make them too long.  [LinuxCNCOnDebian](LinuxCNCOnDebian.html) and [LinuxCNC on debian](LinuxCNC_on_debian.html) are both better names than [ApageDescribingHowToInstallLinuxCNCOnDebian.</nowiki>](ApageDescribingHowToInstallLinuxCNCOnDebian.</nowiki>.html)

If you mention <nowiki>LinuxCNC</nowiki> in your wiki page, please follow the official capitalization, like this: <nowiki>LinuxCNC</nowiki>. Note that since <nowiki>LinuxCNC</nowiki> is a subject that the wiki already knows, the wiki will, by default, make it a wiki link, and it will end up looking like this: LinuxCNC. Therefore, whenever you mention <nowiki>LinuxCNC</nowiki>, unless there is a reason not to, please use the nowiki tags around it, like this: 

<pre>
...blah blah blah &#60;nowiki&#62;LinuxCNC&#60;/nowiki&#62; blah blah blah...
</pre>

Consistent use of the nowiki tags will make the wiki look better by avoiding unneeded links back to the <nowiki>LinuxCNC</nowiki> wiki homepage. 

Don't type in extra carriage returns&mdash;the wiki breaks lines at each one, making the lines look irregular.  If you copy and paste text into the edit window, you may have to manually remove these extra carriage returns with delete or backspace.  Most of the time you should see these problems in the preview but sometimes you might expand or contract the width of your browser to catch all of these pesky hidden codes.

Do please add a 'page current as of month/year', your name would be good too if you started the page<br>

This is how you use an uploaded image: <nowiki> ![chips-happy.png]({{ site.baseurl }}/images/chips-happy.png) </nowiki>

![chips-happy.png]({{ site.baseurl }}/images/chips-happy.png) <br>
Go get 'em!

