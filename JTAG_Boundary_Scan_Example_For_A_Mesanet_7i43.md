# Get to know your hardware - How to do a JTAG boundary scan for a Mesanet 7i43 under Linux Ubuntu 10.10 AMD64

In this short how-to I'd like to show you how to establish communication with your Mesanet 7i43

## # Disclaimer
Use at your own risk.

## # Introduction
Many of todays ICs come with a special bus called JTAG, which is useful for debugging, programming the IC, and development in general. If you have not yet come across [JTAG](https://en.wikipedia.org/wiki/JTAG), then please do read the Wikipedia article first.

## # Motivation
Last summer, I accidentally killed the [CPLD](https://en.wikipedia.org/wiki/Complex_programmable_logic_device) on the 7i43, which is an XC9572XL. I replaced the CPLD on the PCB with a new one. But unlike an [FPGA](https://en.wikipedia.org/wiki/Field-programmable_gate_array), CPLDs have to be programmed.

## # Requirements
Well, there is lots of different hardware out there, so the following is what I used.
# PC with bidirectional parallel port running Linux.
# A parallel port JTAG adapter. I got mine for another FPGA project at ebay.de for EUR 13,- incl. shipping. [datasheet](http://www.anvilex.de/Extern/Datasheets/DS_P009_08.pdf). There are many other JTAG adapters available, parallel port clones of the Xilinx cables and USB ones, YMMV.
# An FPGA board with a populated JTAG header. I had to solder on a header to the 7i43 and create a small adapter cable from my cheap parallel port JTAG adapter to match the pinout on the 7i43 board.
# <nowiki>Xilinx ISE WebPACK</nowiki>, which contains a program called impact. The download is huge and might take a while. The <nowiki>ISE WebPACK</nowiki> is free as in free beer.
# I personally do not like the Xilinx parallel port driver, since it does not compile on my stock Ubuntu 10.10 AMD64 kernel. Fortunately there is another driver available. Get it this way: git clone git://git.zerfleddert.de/usb-driver

## # Installation
First do check your BIOS. Enable a bidirectional mode, EPP or ECP.

Then install <nowiki>ISE WebPACK</nowiki>.

Compile the usb-driver by running make in its directory. You will certainly want to install compile dependencies first, see the included README.

## # Usage
Check the permissions on your /dev/parport0 first with ls -l /dev/parport0. On Ubuntu, if your user is not in the lp user group then you will need to add your user to this group and log out and log in again. When you log in again, check in your shell with 'id', that you now really belong to the lp group.

In your shell type:<br>
LD_PRELOAD=/path/to/libusb-driver.so impact<br>
And please remember to substitute your own path. Example:
LD_PRELOAD=/home/mx/mesanet_7i43/usb-driver/libusb-driver.so impact

Now you need to set the environment variables for ISE, mine are in <nowiki>/home/mx/Xilinx/12.3/ISE_DS/settings64.sh</nowiki>, so the command is:
<nowiki>source /home/mx/Xilinx/12.3/ISE_DS/settings64.sh</nowiki>

Then start impact in your shell by simply entering:<br>
impact

To speed up the invocation of all this I created a small shell script: impact.bash<br>
<pre>
#!/bin/bash
source /home/mx/Xilinx/12.3/ISE_DS/settings64.sh
export LD_PRELOAD=/home/mx/mesanet_7i43/usb-driver/libusb-driver.so
/home/mx/Xilinx/12.3/ISE_DS/ISE/bin/lin64/impact
</pre>

Now in the first box let impact create a project for you. In the second box let impact identify your devices automatically.

In the next box do not yet assign files to the ICs.

If you want to program the CPLD, then look at the files I43CPLD2.JED (200k version) or I43CPLD4.JED (400k version) in the 7i43.zip file on the [Mesa Electronics](http://mesanet.com/software/parallel/7i43.zip) web page.

## # Picture
The Mesa Electronics 7i43 FPGA board<br>
![mesanet_7i43_with_jtag_connector.jpg]({{ site.baseurl }}/images/mesanet_7i43_with_jtag_connector.jpg)

A parallel port JTAG cable with an adapter to match the FPGA board's JTAG connector<br>
![anvilex_jtag_parallel_port_cable_with_adapter.jpg]({{ site.baseurl }}/images/anvilex_jtag_parallel_port_cable_with_adapter.jpg)

Choose no here<br>
![screenshot001-Automatic%20Project%20File%20Load.png]({{ site.baseurl }}/images/screenshot001-Automatic%20Project%20File%20Load.png)

Select yes here<br>
![screenshot002-Automatically%20create%20and%20save%20a%20project.png]({{ site.baseurl }}/images/screenshot002-Automatically%20create%20and%20save%20a%20project.png)

Select OK here<br>
![screenshot003-Welcome%20to%20iMPACT.png]({{ site.baseurl }}/images/screenshot003-Welcome%20to%20iMPACT.png)

If you want to program the CPLD or upload a configuration to the FPGA, then select yes here, otherwise no<br>
![screenshot004.png]({{ site.baseurl }}/images/screenshot004.png)

Choose a file to program the CPLD<br>
![screenshot005-Assign%20New%20Configuration%20File.png]({{ site.baseurl }}/images/screenshot005-Assign%20New%20Configuration%20File.png)

Accept the suggested device programming properties<br>
![screenshot006-Device%20Programming%20Properties%20-%20Device%201%20Programming%20Properties.png]({{ site.baseurl }}/images/screenshot006-Device%20Programming%20Properties%20-%20Device%201%20Programming%20Properties.png)

And then you should be done<br>
![screenshot_ise_impact_m_70d__boundary_scan.png]({{ site.baseurl }}/images/screenshot_ise_impact_m_70d__boundary_scan.png)

Maximilian_H, January 2011

