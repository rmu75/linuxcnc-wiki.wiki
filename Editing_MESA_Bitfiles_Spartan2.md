# <nowiki>LinuxCNC</nowiki> Bitfiles for Mesa <nowiki>HostMot2</nowiki> Spartan2 boards

If you have a 5I20 or 4I65 you are in the right place, otherwise, follow the directions for the other newer mesa cards.

This is a step by step guide showing how to install xilinx and make bitfiles for your <b>Spartan2 (5I20, 4I65)</b> [Mesa](http://www.mesanet.com/) boards running running [HostMot2](http://www.linuxcnc.org/docs/html/drivers/hostmot2.html) in [LinuxCNC](http://www.linuxcnc.org) or at least what I encountered along the way. 

Bitfiles for other boards should be built with Xilinx ISE 14.5 or greater which is covered in another tutorial. This software was installed on Ubuntu 10.04 from the live CD install.		

## Get the software

Navigate to the [xilinx website](http://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/design-tools.html) and download the xilinx ISE Foundation tar/gz file. Notice to the right of the download link you can obtain a Registration ID. It is free however you will need it to install the webpack software. Save these numbers for later on. You can also <b>download the latest service pack</b> here or do it as an update during the install. I chose ver 9.2 from the Archives because I'm told it is the most compatible version for earlier MESA boards.          
		
![xilinx_downloads.jpg]({{ site.baseurl }}/images/xilinx_downloads.jpg)

Once you have downloaded the file unpack it. Open a terminal window and navigate to that directory. In my case it was <b><nowiki>/tom/xilinx/ISE_DVD_92i/</nowiki></b>.
		
Next type in:
-------------------
   sudo ./setup
-------------------

and the install should begin. If it complains about not having <b>libstdc++ 5</b> (I didn't catch the exact libstdc++ error I got.) you can download and install it from a terminal window as shown below then run the setup again. 
-------------------
   wget [http://mirror.pnl.gov/ubuntu//pool/universe/g/gcc-3.3/libstdc++5_3.3.6-20~lucid1_i386.deb](http://mirror.pnl.gov/ubuntu//pool/universe/g/gcc-3.3/libstdc++5_3.3.6-20~lucid1_i386.deb)

   sudo dpkg -i libstdc++5_3.3.6-20~lucid1_i386.deb
-------------------

You should be greeted with the following splash screen


![welcome.jpg]({{ site.baseurl }}/images/welcome.jpg)

Click on the <b>Next</b> button and you will be prompted to enter your registration id.

![enter_registration_id.jpg]({{ site.baseurl }}/images/enter_registration_id.jpg)

After entering it, you can pick the destination directory for the install. I chose the default.

![destination_directory.jpg]({{ site.baseurl }}/images/destination_directory.jpg)

After choosing your installation options you will be presented with the option for a web update. This will download the latest servicepack after the install has completed.

![installation_options.jpg]({{ site.baseurl }}/images/installation_options.jpg)

Once you have installed xilinx, you will need to install [GHDL](http://ghdl.free.fr/site/pmwiki.php?n=Main.Download) by typing the following in the terminal window. (You may or may not need to add it to the repository but the commands are shown.)

-------------------
   sudo add-apt-repository ppa:pgavin/ghdl
   sudo apt-get update
   sudo apt-get install ghdl
-------------------
        
Make sure you have the latest [mesa source](http://www.mesanet.com/software/parallel) files for your board before you begin.


To launch the program, open a terminal and navigate to where you installed Xilinx 9.2 and type:
-------------------
   sudo su 
   source settings.sh
   ise
-------------------

This will run as root, set up the environment and launch ISE Webpack.

Click on <b><nowiki>Files -> open project</nowiki></b> and navigate to where your mesa source is located.

In this example it is: <b>/home/tom/linuxcnc/mesa/5i20/CONFIGS/HOSTMOT2/SOURCE/</b>

Open the fivei20.ise project file:

![xilinx2.jpg]({{ site.baseurl }}/images/xilinx2.jpg)

You will want to make a copy of one of the .vhd pin files to edit that will best match what you want. It is not a good idea to edit the original ones.

## A Bit on Bitfiles

This is not a tutorial for editing bitfiles however here are a few things I have figured out about them:

* The first array in the .vhd file is the *moduleIDType* array with 32 entries and the module ID fields are:

     <b>'TAG,  VERSION,  CLOCK,  INSTANCES,  BASE ADDRESS,  NUMBER OF REGISTERS,  STRIDES,  MPBITMASK'</b>

* If you add or remove a function from the array you need to add or remove a <nowiki>NullTag</nowiki> entry so the array length is 32.

* A couple entries of interest are the <b>TAG</b> entry which is the function name and the <b>INSTANCES</b> entry which designates how many entries it appears in the <nowiki>PinDescType</nowiki> array below it.

* The <b>INSTANCES</b> for the <b><nowiki>IOPortTag</nowiki></b> is determined by the number of headers the card has. For example a .vhd file with _48 suffix will have 2, a _72 will have 3, a _96 will have 4. 


* The <b><nowiki>PinDescType</nowiki></b> array will vary in length depending on the card but will describe the functions of the IO pins. These should match up with any daughter card IO that is connected so the functions perform as expected.

* To use SSerial on the 5I20 or 4I65 you need to use a different ucf file. This is due to limitations in ISE prior to about V 11. Use <b><nowiki>5i20ss.ucf</nowiki></b> or <b><nowiki>4I65ss.ucf</nowiki></b> for sserial configs. It needs to be edited in the .ise file so there should be an .ise file for ss builds and one for non ss builds.

* * To do this, open the <b>Libraries</b> tab as shown below. Open the <b>work</b> folder by double clicking on it. There you should see a file <b>5i20.ucf</b>. Right click on it and <b>Remove</b> the file. Now right click on the <b>work</b> folder then select <b>Add Source</b> and add the <b>5i20ss.ucf</b> file instead. Now go to the <b>File</b> menu and <b>Save Project As...</b> and save it as <b>5i20ss.ise</b>.

## Time to build the file

Once you have edited your pin file you need to add the vhd file to the library.

The top left window shows 3 tabs, <b>Source</b>, <b>Snapshots</b>, <b>Libraries</b>. Select <b>Libraries</b> and click on <b>work</b>.

![xilinx92_1.jpg]({{ site.baseurl }}/images/xilinx92_1.jpg)

A list of all the source files will be seen then. Right click on <b>work</b> and <b>Add Source</b> then navigate to your new pin.vhd file and add it to the library.

Now chose the design pane. The top level file should have a little green pawn shop symbol by it double click on that file.
 

<b><nowiki>Top9030HostMot2 - dataflow (Top9030HostMot2.vhd)</nowiki></b>

		
Scroll down in the file and clone one of the pinout lines (and comment out the currently selected one) as shown below.

For example:
-------------------
   --use work.PIN_SVST8_4_72.all;
-------------------
 
Scroll up a bit in the file and make sure the proper board is selected.

For example:
-------------------
   use work.i20card.all;
-------------------

Ok save the file (control s).

You will want to change the synthesize setting to optimize for speed so right click on <b>Synthesize - XST</b> in the Processes window as shown:

![xilinx92_2.jpg]({{ site.baseurl }}/images/xilinx92_2.jpg)


![xilinx92_3.jpg]({{ site.baseurl }}/images/xilinx92_3.jpg)

Under Synthesis Options set Optimization Goal to <b>Speed</b> instead of area an click on <b>OK</b>.

Now you should be good to go so double click on Generate Programming File in the pane to get a .bit file.

## Copy and rename the file

The bit file will be located in the source directory and named <b><nowiki>TopE9030HostMot2.bit</nowiki></b> in this case.

When it is done, navigate to the directory linuxcnc looks for your bitfiles and copy the new file over renaming it as you do:
-------------------
cd /lib/firmware/hm2/5i20/

cp <nowiki>/home/tom/linuxcnc/mesa/5i20/CONFIGS/HOSTMOT2/SOURCE/Top9030HostMot2.bit /lib/firmware/hm2/7i43-4/SVST8_4_72NEW.BIT</nowiki>
-------------------

## That's it!

I hope this was in some way helpful.
