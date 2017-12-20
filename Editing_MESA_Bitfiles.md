# Making bitfiles for MESA Hostmot2 boards.


If you have a 5I20 or 4I65 follow the Spartan2 directions instead. Most newer MESA boards can use the directons below.        



This is a guide showing how to generate a bitfile for your [Mesa](http://www.mesanet.com/) boards running [HostMot2](http://www.linuxcnc.org/docs/html/drivers/hostmot2.html) in [LinuxCNC](http://www.linuxcnc.org) or at least what I encountered along the way. My <nowiki>LinuxCNC</nowiki> was installed on Ubuntu 10.04 from the live CD install and this tutorial uses Xilinx Design Suite 14.5 on Linux. If you haven't already installed the Xilinx Design Suite you can download it [here](http://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/design-tools.html).

## Launching Xilinx Design Suite 14.5

Open terminal and type <b>sudo su</b> to run as root.
Navigate to the directory <b><nowiki>/opt/Xilinx/14.5/ISE_DS</nowiki></b> or where you installed Xilinx Design Suite.

Type in: <b>source settings32.sh</b> which came with the Design Suite to set up the environment.
Launch the program from the terminal by typing: <b>ise</b> 
The Application should launch.

## Things to know

In this example I will be using the hostmot2 EPPHM2 firmware.
You will need to choose:

* The right project file (.xise) for your board
* The right FPGA chip selected in the Top(XXX)<nowiki>HostMot2</nowiki> file. ( where (XXX) could be: epp,epps,spi,usb,ether,serial,pci etc).
* The right ucf file assosciated with the top vhdl file. (The card specific project files do that for you)

Otherwise you will get bit hash/mish mash in PCW's words.

Here are a list of Top vhd files and their associated boards:

-------------------
<pre>
        Top9054HostMot2.vhd 5I21,5I22,5I23,3X20, 4i68, 4I69+
        [TopEPPHostMot2.vhd](TopEPPHostMot2.vhd.html) 7I43, 7I61 EPP
        [TopEPPSHostMot2.vhd](TopEPPSHostMot2.vhd.html) 7I90 EPP
        [TopPCIHostMot2.vhd](TopPCIHostMot2.vhd.html) 5I24, 5I25, 6i25, 4I74
        [TopUSBHostMot2.vhd](TopUSBHostMot2.vhd.html) 7I32, 7I61 USB
        [TopEthernet16HostMot2.vhd](TopEthernet16HostMot2.vhd.html) 7I80, 7I76E, 7I77E
        Top9030HostMot2.vhd 5I20, 4i65
        [TopGCSPIHostMot2.vhd](TopGCSPIHostMot2.vhd.html) 7I90 SPI
        [TopSerial16HostMot2.vhd](TopSerial16HostMot2.vhd.html) 7I90 serial
        [TopUSBHostMot2.vhd](TopUSBHostMot2.vhd.html) 7I43, 7I61 USB
        [TopGCSPIHostMot2.vhd](TopGCSPIHostMot2.vhd.html) 7I90,7I91 SPI
</pre>
-------------------

![xilinx1.jpg]({{ site.baseurl }}/images/xilinx1.jpg)

Click on <b>open project</b> and navigate to where your mesa source is located.
In this example it is: <b>/home/tom/linuxcnc/mesa/7i43/CONFIGS/HOSTMOT2/EPPHM2/SOURCE/</b>

Open the hm2epp.xise project file.
		
![xilinx2.jpg]({{ site.baseurl }}/images/xilinx2.jpg)
		
You will want to make a copy of one of the .vhd pin files to edit that will best match what you want. It is not a good idea to edit the original ones.

## A Bit on Bitfiles
           
This is not a tutorial for editing bitfiles however here are a few things I have figured out about them:

* The first array in the .vhd file is the <b>moduleIDType</b> array with 32 entries and the module ID fields are:

     <b>'TAG,  VERSION,  CLOCK,  INSTANCES,  BASE ADDRESS,  NUMBER OF REGISTERS,  STRIDES,  MPBITMASK'</b>

* If you add or remove a function from the array you need to add or remove a <nowiki>NullTag</nowiki> entry so the array length is 32.

* A couple entries of interest are the <b>TAG</b> entry which is the function name and the <b>INSTANCES</b> entry which designates how many entries it appears in the <b><nowiki>PinDescType</nowiki></b> array below it.

* The <b>INSTANCES</b> for the <b><nowiki>IOPortTag</nowiki></b> is determined by the number of headers the card has. For example a .vhd file with _48 suffix will have 2, a _72 will have 3, a _96 will have 4. 

* The <b><nowiki>PinDescType</nowiki></b> array will vary in length depending on the card but will describe the functions of the IO pins. These should match up with any daughter card IO that is connected so the functions perform as expected.

## Time to build the file

Once you have edited your pin file you need to add the vhd file to the library.
          
About 2/3 the way down on the screen you should have a library tab in the left middle of the navigator pane. There should be four tabs: <b>Start</b>, <b>Design</b>, <b>Libraries</b>, and 
          <b>Files</b>. Select <b>Libraries</b> and click on <b>work</b>.

![xilinx3.jpg]({{ site.baseurl }}/images/xilinx3.jpg)

A list of all the source files will be seen then. Right click on <b>work</b> and <b>Add Source</b> then navigate to your new pin.vhd file and add it to the library.
		
![xilinx4.jpg]({{ site.baseurl }}/images/xilinx4.jpg)
		
Now chose the design pane. The top level file should have a little green pawn shop symbol by it. Double click on that file:


<b><nowiki>TopEPPHostMot2 - Behavioral (TopEPPHostMot2.vhd)</nowiki></b>
		
Scroll down in the file and clone one of the pinout lines (and comment out the currently selected one) as shown below.

For example:
-------------------
    --use work.PIN_SVST2_4_7I47_48.all;
-------------------
Scroll up a bit in the file and make sure the proper board is selected.

For example:
-------------------
    use work.i43_400card.all;
-------------------

Ok save the file (control s).
		
![xilinx5.jpg]({{ site.baseurl }}/images/xilinx5.jpg)

Due to a bug in xilinx you may need to change the synthesize setting to optimize for speed so right click on Synthesize - XST as shown:

![xilinx6.jpg]({{ site.baseurl }}/images/xilinx6.jpg)



![xilinx7.jpg]({{ site.baseurl }}/images/xilinx7.jpg)

Under Synthesis Options set <b>-opt_mode</b> to <b>Speed</b> instead of area an click on <b>OK</b>.


Now you should be good to go so double click on <b>Generate Programming File</b> in the pane to get a .bit file. 

## Copy and rename the file

The bit file will be located in the source directory and named <b><nowiki>TopEPPHostMot2.bit</nowiki></b> in this case.

When it is done, navigate to the directory linuxcnc looks for your bitfiles and copy the new file over renaming it as you do:

-------------------
cd /lib/firmware/hm2/7i43-4/

cp /home/tom/linuxcnc/mesa/7i43/CONFIGS/HOSTMOT2/EPPHM2/SOURCE/TopEPPHostMot2.bit /lib/firmware/hm2/7i43-4/SVST2_4_7I47SS.BIT
-------------------
For Flash based FPGA cards mesaflash is the tool you need to upload your new bit files.

For help open a terminal, navigate to the mesaflash install directory and type:
-------------------
sudo ./mesaflash --help
-------------------


## That's it!

I hope this was in some way helpful.

