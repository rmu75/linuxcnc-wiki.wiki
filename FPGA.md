# Dedicated to FPGA development for EMC2
### Contents
<toc>
----

[http://en.wikipedia.org/wiki/Field-programmable_gate_array](http://en.wikipedia.org/wiki/Field-programmable_gate_array)

## # How to Section
See the page [http://wiki.linuxcnc.org/cgi-bin/wiki.pl?JTAG_Boundary_Scan_Example_For_A_Mesanet_7i43](http://wiki.linuxcnc.org/cgi-bin/wiki.pl?JTAG_Boundary_Scan_Example_For_A_Mesanet_7i43) <br>
for information how to get the Xilinx software working.

Simulation:
ghdl: [http://ghdl.free.fr/](http://ghdl.free.fr/) and viewer: GTKWave [http://gtkwave.sourceforge.net/](http://gtkwave.sourceforge.net/) <br>
attila.kinali.ch/ghdl.pdf

[http://www.dossmatik.de/ghdl/ghdl_unisim.pdf](http://www.dossmatik.de/ghdl/ghdl_unisim.pdf) (in german)

VHDL Cookbook: [http://www.cs.umbc.edu/portal/help/VHDL/](http://www.cs.umbc.edu/portal/help/VHDL/)


## # Hardware

[http://enterpoint.co.uk/products/spartan-3-development-boards/raggedstone-1/](http://enterpoint.co.uk/products/spartan-3-development-boards/raggedstone-1/) <br>
has two versions: with xc3s400 and xc3s1500 chip.
:http://projects.varxec.net/raggedstone1Processor

:small changes to this to get it working with ISE11 and emc2 from ubuntu 8.04
:upload:vhdl-source.tar.gz   upload:rs1linuxdriver-0.0.4.tar.gz
:2011-02-04 this code (vhdl and c) works with ISE12.4 and emc2 from ubuntu 10.04
:testet on rs1-400 and rs1-1500 there is much room for emc spezific logic
:![planahead-400-1.png]({{ site.baseurl }}/images/planahead-400-1.png) ![planahead-1500-1.png]({{ site.baseurl }}/images/planahead-1500-1.png) 

The [http://enterpoint.co.uk/products/modules/pci-io-header-module/](http://enterpoint.co.uk/products/modules/pci-io-header-module/) <br>
is helpful for programming the board <br>

And if pci slot disappear Raggedstone2 may be a development platform: <br>
[http://enterpoint.co.uk/products/spartan-6-development-boards/raggedstone-2/](http://enterpoint.co.uk/products/spartan-6-development-boards/raggedstone-2/) <br>

Digilent Spartan 3E Starter Board<br>
:http://www.digilentinc.com/Products/Detail.cfm?Prod=S3EBOARD<br>
:Breakout board upload:s3ebowiki.tar.gz <br>

Cheap DP83848-based RMII PHY: [http://www.ebay.com/sch/i.html?_nkw=dp83848+kit](http://www.ebay.com/sch/i.html?_nkw=dp83848+kit)

## # Software (HDL)
### # [http://opencores.org/](http://opencores.org/)
some for emc interesting projects: <br>
:System controller/PCI Target 
:Other/PWM/Timer/Counter (PTC) Core
:Other/quad_decoder
:Communication controller/SPI controller core (and some other spi's)
:Arithmetic core/pid_controler
:Processor/AVR Core (and some other cpu's)

### # [http://www.fpga4fun.com/](http://www.fpga4fun.com/)
:http://www.fpga4fun.com/QuadratureDecoder.html <br>
:http://www.fpga4fun.com/EPP.html
:http://www.fpga4fun.com/PCI-Express.html

### # Aeroflex Gaisler
:Information about GRETH 10/100 MAC with RMII: [http://www.gaisler.com/cms/index.php?option=com_content&task=view&id=199&Itemid=145](http://www.gaisler.com/cms/index.php?option=com_content&task=view&id=199&Itemid=145)
:GRLIB VHDL library, GPL license (includes GRETH): [http://www.gaisler.com/cms/index.php?option=com_content&task=section&id=13&Itemid=125](http://www.gaisler.com/cms/index.php?option=com_content&task=section&id=13&Itemid=125)

## # Non-realtime communication via ethernet

### # Udp Rx Tx in FPGA
:http://www.mikrocontroller.net/topic/171526 (look for udpSender.rar and udpReceiver.rar)
:this is from:http://itee.uq.edu.au/~peters/xsvboard/index.html look for "VHDL IP Stack"<br>
:grlib has 100mb mac: [http://www.gaisler.com/cms/index.php?option=com_content&task=section&id=13&Itemid=125](http://www.gaisler.com/cms/index.php?option=com_content&task=section&id=13&Itemid=125) <br>
:for info about MII interface search the internet for "802.3-2008" <br>
:and find "Part 3: Carrier sense multiple access with Collison Detection (CSMA/CD) Access Method and Physical Layer Specifications"" 802.3-2008_section1.pdf 802.3-2008_section2.pdf <br>

:upload:udp-tx-jf-2011-02-12.tar.gz <br>
:this runs on a Digilent Spartan 3E Starter Board (with some startup delay) <br>
:this is a 10Mbit design: sudo ethtool -s eth1 speed 10 duplex full autoneg off
:http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,400,792&Prod=S3EBOARD <br>
:![udp-rx.png]({{ site.baseurl }}/images/udp-rx.png) <br>
:ISE12.4: 63 warnings, but it works, occupied slices 6% <br>

:tx_rx upload:udp_tx_rx_vhdl.tar.gz
:sudo arp -i eth1 -s 192.168.2.44 00aaaaaaaaaa
:jjf@nb8:~$ arp
:192.168.2.44             ether   00:aa:aa:aa:aa:aa   CM                    eth1
:2011-02-15 today I get an answer from fpga 
:![udp_tx_rx_01.png]({{ site.baseurl }}/images/udp_tx_rx_01.png)
:upload:udp_tx_rx_c.tar.gz this is the small test program
:there is a wrong port in UDPSender.vhd line 347,348!

### # Microcontrollers
:The EKC-LMS8962 may be a good starting point for development (Farnell 94)
:3ph-PWM, 2x quadrature decoder with velocity, A/D(10bit), IEEE 1588 PTP, lwIP and uIP

## # Real Time communication via ethernet
:[Latency of different CPUs](https://www.osadl.org/Combined-latency-plot-of-all-RT-systems.qa-latencyplot-allrt.0.html)
:[Information about Real-Time Ethernet in Industry Automation](http://www.pdv.reutlingen-university.de/rte/)
:[Comparison of latency with networking, Linux/RTAI/Xenomai/VxWorks](http://conferences.fnal.gov/cgi-bin/rt2007/download.pl?paper_id=PS1B004&wanted_file=PS1B004.PDF)
:[Ethernet as a real-time network (last page)](http://cosylab.com/mma_bin.php?id=2010112415561423)

### # Protocols

* RTnet - noncommercial; open; not implemented in any FPGA yet
* *Wireshark plugin and raw tcpdump sample data [are available](http://www.erwinrol.com/index.php?opensource/ethereal.php)
* *Assuming a network that consists of one computer and one FPGA, most of RTnet can be ignored; when operating full-duplex with only two devices, there is no possibility of a collision.
* Ethernet POWERLINK - commercial; open; work has been done on [an FPGA implementation](http://www.epl-me.org/wiki) 
* EtherCAT - proprietary; synthesizable IP can be licensed from Beckhoff

### # Howto setup rtnet on ubuntu10.04-emc2
:follow (with little changes) [http://www.xenomai.org/index.php/RTnet:Installation_%26_Testing](http://www.xenomai.org/index.php/RTnet:Installation_%26_Testing) <br>
:sudo apt-get build-dep emc2 <br>
:sudo rm /lib/modules/2.6.32-122-rtai/build/sources <br>
:sudo ln -s /usr/src/linux /lib/modules/2.6.32-122-rtai/build/sources <br>
:(check that /usr/src/linux is link to /usr/src/linux-2.6.32-122.35-rtai) <br>
:wget [http://www.rtnet.org/download/rtnet-0.9.12.tar.bz2](http://www.rtnet.org/download/rtnet-0.9.12.tar.bz2) and untar to /usr/src/rtnet-0.9.12 <br>
:sudo ln -s /usr/src/rtnet-0.9.12 /usr/src/rtnet <br>
:cd /usr/src/rtnet <br>
:you can select from 3 choices <br>
::./configure --help and ./configure --enable-8139 --enable-examples --with-rtext=/usr/realtime-2.6.32-122-rtai <br>
::make menuconfig <br>
::make gconfig (may require sudo apt-get install glade etc.) <br>
:make and sudo make install
:sudo mknod /dev/rtnet c 10 240
:<br>
:my setup is with 2 network cards: lspci <br>
::00:04.0 Ethernet controller: Silicon Integrated Systems [SiS] SiS900 PCI Fast Ethernet (rev 91) <br>
::00:05.0 Ethernet controller: Realtek Semiconductor Co., Ltd. RTL-8139/8139C/8139C+ (rev 10) <br>
:unload modules for rtnet-card: sudo rmmod 8139too sudo rmmod 8139cp <br>
:load rtai-modules <br>
::cd /usr/realtime-2.6.32-122-rtai/modules/
:: sudo insmod ./rtai_hal.ko sudo insmod ./rtai_lxrt.ko sudo insmod ./rtai_sem.ko sudo insmod ./rtdm.ko <br>
:cd /usr/local/rtnet/ <br>
:edit etc/rtnet.conf for single node with local loopback <br>
:sudo sbin/rtnet start
:my results
::jjf@emc2-94:/usr/local/rtnet$ sudo sbin/rtping 127.0.0.1
::Real-time PING 127.0.0.1 56(84) bytes of data.
::64 bytes from 127.0.0.1: icmp_seq=2 time=7.6 us
::64 bytes from 127.0.0.1: icmp_seq=3 time=8.0 us
::64 bytes from 127.0.0.1: icmp_seq=4 time=7.5 us
::64 bytes from 127.0.0.1: icmp_seq=5 time=5.7 us
::64 bytes from 127.0.0.1: icmp_seq=6 time=5.3 us
::64 bytes from 127.0.0.1: icmp_seq=7 time=7.3 us
::64 bytes from 127.0.0.1: icmp_seq=8 time=8.1 us
::64 bytes from 127.0.0.1: icmp_seq=9 time=5.5 us
:sudo sbin/rtnet stop <br>
:
:edit etc/rtnet.conf for 2 nodes with TDMA_CYCLE=5000 and TDMA_OFFSET=200<br>
:after sudo sbin/rtnet start on both
::master node: Waiting for all slaves...
::slave node 
:::Stage 1: searching for master...
:::Stage 2: waiting for other slaves...
:::Stage 3: waiting for common setup completion...
: heavy blinking of switch led's <br>
:from master node
::jjf@emc2:/usr/local/rtnet$ sudo sbin/rtping 192.168.2.94
::Real-time PING 192.168.2.94 56(84) bytes of data.
::64 bytes from 192.168.2.94: icmp_seq=1 time=1976.2 us
::64 bytes from 192.168.2.94: icmp_seq=2 time=2196.3 us
::64 bytes from 192.168.2.94: icmp_seq=3 time=2196.7 us
:from slave node
::jjf@emc2-94:/usr/local/rtnet$ sudo sbin/rtping 192.168.2.92
::Real-time PING 192.168.2.92 56(84) bytes of data.
::64 bytes from 192.168.2.92: icmp_seq=1 time=8956.5 us
::64 bytes from 192.168.2.92: icmp_seq=2 time=8895.4 us
::64 bytes from 192.168.2.92: icmp_seq=3 time=8796.1 us
:-
:with TDMA_CYCLE=2500 and TDMA_OFFSET=200<br>
::ping times master:520µs slave 3300µs
:http://www.rtnet.org/download/Dev04_API-Tutorial.pdf
:http://doc.utwente.nl/53551/kiszka05rtnet.pdf

### # Powerlink made Easy
:http://www.epl-me.org/wiki <br>
:http://www.epl-me.org/browser/Release here is some hdl code <br>

## # Links
:http://www.fpga-faq.com/ <br>
:http://en.wikibooks.org/wiki/VHDL_for_FPGA_Design <br>
:http://members.optusnet.com.au/jekent/FPGA.htm <br>
:http://www.fit.vutbr.cz/~meduna/work/doku.php?id=projects:vlam:pbcc:pbcc<br>
:http://www.xilinx.com/esp/ind_sci_med/industrial-motor-control.htm<br>
