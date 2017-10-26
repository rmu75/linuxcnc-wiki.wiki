# Classicladder Ver 7.124 documentation
# While under development version
<toc><br><br>
This page was considered current as of Jan of 2009.The most current docs are in the <nowiki>LinuxCNC</nowiki> manual now <br>
This page documents the features and workings of [ClassicLadder ver 7.124](ClassicLadder_ver_7.124.html) available in 2.3 <br>
For info about the earlier release click here (version 7.100) -> [ClassicLadder<br>](ClassicLadder<br>.html)
<br>
Classicladder is the original work of Marc Le Douarain.<br>
Classic Ladder version 7.124 has been adapted to EMC2 and is in 2.3<br>
<br>
![ladder7124.png]({{ site.baseurl }}/images/ladder7124.png)<br>
## # Loading options
The realtime module is loaded much the same as before, but you can specify how many new timers you want with numTimerIec='number'.<br>
Also Classicladder now has 10 each of s32 in and out pins by default .<br>
The user module still can be loaded with the --nogui option but also has a option for loading MODBUS info.<br>
For TCP protocol do not specify anything for MODBUS_MASTER_SERIAL_PORT= <br>
Now you should use --modmaster instead of --config=filename to signal that you want modbus master initialized. <br>
The modbus communications page info is now saved/loaded with everything else in a ladder program.<br> 
all possible options (you can combine most):<br>
--nogui                   don't start the GUI<br>
--config=filename         initialize modbus and load modbus info from file name ( deprecated now )<br>
--modmaster               initialize modbus master support (modbus info now comes from the saved ladder program and/or modbus com page in the config window)<br>
--modserver               initialize modbus slave support (only TCP right now)<br>
--modbus_port=portnumber  used to designate the portnumber to use for TCP modbus slave (9502 is default)<br>
--newpath                 used to change the path/filename after loading a program (Stepconfig uses this to load different programs but always save them as custom.plc<br>
And of course you can specify a path/filename to load a ladder program<br>
<br>
## # The Classicladder GUI
||<b> This is the Section Display window</b> || ![cl_v7124_section_display.png]({{ site.baseurl }}/images/cl_v7124_section_display.png) ||
<br>
You might notice that there is a line under the ladder program display that reads '%TM0: Preset=5 Base=Secs Mode= TON'<br>
That is the status bar that gives you info about elements of the ladder program that you click on.<br>
This status line will now display HAL signal names for variables %I, %Q and the first %W (in an equation) <br>
the vars button is for looking at variables, toggle it to display one, the other, both, then none of the windows.<br>
Config is for configuring MODBUS and to display how many elements there are. <br>
The rung displayed has a new timer (top) and a sorta old timer (bottom) in it. Marc changed the old timers by adding a control pin to it (C).<br>
The way to make it work like the old timers is to connect  E and C together. But this would break old programs. <br>
The new timer (called timer_iec) is to replace the old timers and monostables.<br>
You might see some funny labels, such as (103) in the rungs. This is displayed (on purpose) because of an old bug- when erasing elements older versions sometimes didn't <br>
erase the object with the right code. You might have noticed that the long horizontal connection button sometimes didn't work in the older versions. This was because<br>
it looked for the 'free' code but found something else. The number in the brackets is the unrecognized code. The ladder program will still work properly, to fix it <br>
erase the  codes with the editor and save the program. 
   
## # Modbus
In this version Modbus is enabled. <br>
I would like to thank Dave Keeton for his patient testing of the new MODBUS routines<br>
And assure his wife he really was working on this - not (just?) drinking beer<br> 
Dave used an embedded controller called Cubloc (model 280 I think) [http://cubloc.com/product/01_01.php](http://cubloc.com/product/01_01.php) for a slave device.<br>
I tested with a, free as in cost, PLC simulator Program ( only for windows ) [http://www.plcsimulator.org/index.html<br>](http://www.plcsimulator.org/index.html<br>)
and my Yaskawa P7 VFD drive <br>
<br>
Things to consider:<br>
Modbus is a userspace program so it might have latency issues on a heavily laden computer<br>
Modbus is not really suited to Hard real time events such as position control of motors or to control E-stop.<br>
The classicladder GUI must be running for Modbus to be running.<br>
Modbus is not fully finished so it does not do all modbus functions.<br>
To get MODBUS to initialize you must specify that when loading the classicladder userspace program<br>
eg. loadusr -w classicladder --modmaster myprogram.clp <br>
(assuming myprogram.clp is present -w makes HAL wait till you close classicladder before closing realtime session)<br>
my idea behind this is to get a working modbus solution out there then we can decide how it should be done in the best way.<br>
As it stands now classicladder also loads a TCP modbus slave (if you add --modserver on comand line) - I have not tested this nor have I tested the  TCP modbus master.<br>
I have done some testing with the serial port and had to add some functions to get it to talk to my VFD -but it does work.<br>
Modbus function 1,2,3,4,5,6,8,15,16 (read coils,read inputs, read holding registers, read input registers, write single coils, write single register, echo test, write multiple coils,   write multiply registers) are currently available.<br>
If you do not specify a --modmaster when loading the classicladder user program this (next) page  will not be displayed.<br>  
<br>
|| ![Config-io.png]({{ site.baseurl }}/images/Config-io.png) ![Config-com2.png]({{ site.baseurl }}/images/Config-com2.png)<br>||

    <b>SERIAL PORT            -</b>  <b>For IP -</b>blank 
                        <b>-  For serial -</b> the location/name of serial driver eg. /dev/ttyS0 ( or /dev/ttyUSB0 for a USB to serial converter )
    <b>SERIAL SPEED           -</b>  Should be set to speed the slave is set for - 300, 600, 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200 are supported.
    <b>PAUSE AFTER TRANSMIT   -</b>  Pause (milliseconds) after transmit and before receiving answer -some devices need more time (eg usb-serial converters)
    <b>PAUSE INTER-FRAME      -</b>  Pause (milliseconds) after receiving answer from slave- this sets the duty cycle of requests (it's a pause for EACH request)  
    <b>REQUEST TIMEOUT LENGTH -</B>  Length (milliseconds) of time before we decide that the slave didn't answer.
    <b>MODBUS ELEMENT OFFSET  -</b>  used to offset the element numbers by 1 (for manufacturers numbering differences)
    <b>DEBUG LEVEL            -</b>  Set this to 0-3 (0 to stop printing debug info besides no-response errors).
    <b>READ COILS/INPUTS MAP TO-</b> Select what variables that read coils/inputs will update. (B or Q)
    <b>WRITE COILS MAP TO      -</b>  Select what variables that write coils will updated.from (B,Q,or I)
    <b>READ REGISTERS/HOLDING   -</b> Select what variables that read registers will update. (W or QW)
    <b>WRITE REGISTERS MAP TO   -</b> Select what variables that read registers will updated from. (W, QW, or IW)
    <b>SLAVE ADDRESS          -</b>  <b>For serial-</b>The slaves ID number usually settable on the slave device (usually 1-256)
                        <b>-  For IP -</b>The slave IP address plus optionally the port number.
    <b>TYPE ACCESS            -</b>  This selects the MODBUS function code to send to the slave (eg what type of request)
                                  Coils/inputs are read/written to I, B, or Q variables (user selects)
                                  registers and holding registers map to W, IW, or QW variables (usr selects)
    <b>1st MODBUS ELEMENT     -</b>  The address (or register number)  of the first element in a group. (remember to set MODBUS ELEMENT OFFSET properly)
    <b>NUMBER OF ELEMENTS     -</b>  The number of elements in this group
    <b>LOGIC                  -</b>  You can invert the logic here
    <b>1st%I%Q IQ WQ MAPPED   -</b>  This is the starting number of %B, %I, %Q, %W, %IW, or %QW variables that are mapped onto/from the modbus element group 
                                  (starting at the first modbus element number)

In the example above:
Port number- for my computer /dev/ttyS0 was my serial port<br>
The serial speed is set to 9600 baud.<br>
Slave address is set to 12  ( on my VFD I can set this from 1-31, meaning I can talk to 31 VFDs maximum on one system)<br>
The first line is set up for 8 input bits starting at the first register number (register 1) so register numbers 1-8 and maps them on to 
Classicladder's %B variables starting at %B1 ending at %B8.<br>
The second line is set for 2 output bits starting at the ninth register number (register 9) so register numbers 9-10 and maps them on to classicladder's %Q variables starting at %Q9 ending at %Q10.<br>
The third line is set to write 2 registers (16 bit each) starting at the 0 th register number (register 0) so register numbers 0-1 and maps them on to classicladder's %W variables starting at %W0 ending at %W1 <br>
It's easy to make an off-by-one error as sometimes the modbus elements are referenced starting at one rather then 0 (actually by the standard that is the way it's supposed to be!) You can use the modbus element offset radio button to help with this.<br>
The documents for your modbus slave device will tell you how the registers are set up- there is no standard way.<br>
The SERIAL PORT, PORT SPEED, PAUSE, and DEBUG level are editable for changes (when you close the config window values are applied though Radio buttons apply immediately) <br>
To use the echo function select the echo function and add the slave number you wish to test. You don't need to specify any variables.<br>
The number 257 will be sent to the slave number you specified and the slave should send it back. you will need to have classicladder running in a terminal to see the message.

* MODBUS settings
<b>serial</b><br>
Classicladder uses RTU protocol (not ASCII)<br>
The default settings are:8 data bits ,No parity is used. and 1 stop bit also know as 8-N-1 <br>
Its is possible to change these be hand editing the saved ladder (.clp) file. (GUI additions to follow after testing of new settings)<br>
Baud rate must be the same for slave and master. Classicladder can only have one baud rate so all the slaves must be set to the same rate.<br>
Pause inter frame is the time to pause after receiving an answer.<br>
MODBUS_TIME_AFTER_TRANSMIT is the length of pause after sending a request and before receiving an answer (this apparently helps with USB converters which are slow)<br>


This is from Marc's read me:<br>
HARDWARE (DISTRIBUTED INPUTS/OUTPUTS)...
----------------------------------------
[ClassicLadder](ClassicLadder.html) can use distributed inputs/outputs on modules using the modbus<br>
protocol ("master": pooling slaves).<br>
The slaves and theirs I/O can be configured in the config window.<br>
2 exclusive modes are available : ethernet using Modbus/TCP and serial using Modbus/RTU.<br>

No parity is used.<br>
If no port name for serial is set, IP mode will be used...<br>
The slave address is the slave address (Modbus/RTU) or the IP address.<br>
The IP address can be followed per the port number to use (xx.xx.xx.xx:pppp) else<br>
the port 9502 will be used per default.<br>
2 products have been used for tests: a Modbus/TCP one (Adam-6051, [http://www.advantech.com)<br>](http://www.advantech.com)<br>)
and a serial Modbus/RTU one (http://www.ipac.ws)<br>
See examples: adam-6051 and modbus_rtu_serial.<br>
Web links: [http://www.modbus.org](http://www.modbus.org) and this interesting one: [http://www.iatips.com/modbus.html<br>](http://www.iatips.com/modbus.html<br>)
<br>

MODBUS TCP SERVER INCLUDED<br>
-------------------------------------------------------
[ClassicLadder](ClassicLadder.html) has a Modbus/TCP server integrated. Default port is 9502, standard 502 requires that the application has been launched with root privileges.<br>
List of Modbus functions code supported are: 1, 2, 3, 4, 5, 6, 15 and 16.<br>
Modbus bits and words correspondence table is actually not parametric and correspond directly to the %B and %W variables.<br>
Infos on modbus protocol are available here:<br>
[http://www.modbus.org<br>](http://www.modbus.org<br>)
[http://www.sourceforge.net/projects/jamod<br>](http://www.sourceforge.net/projects/jamod<br>)
[http://www.modicon.com/techpubs/toc7.html<br>](http://www.modicon.com/techpubs/toc7.html<br>)

## # The Variables

These Variables are used in COMPARE to get information about, or change specs of, ladder objects<br>
Such as changing a counter preset, or seeing if the a timer is done running.<br>

List of variables :<br><br>
Bxxx : Bit memory xxx (boolean)<br>
Wxxx : Word memory xxx (32 bits integer)<br>
Txx,R : Timer xx running (boolean, user read only)<br>
Txx,D : Timer xx done (boolean, user read only)<br>
Txx,V : Timer xx current value (integer, user read only)<br>
Txx,P : Timer xx preset (integer)<br>
TMxxx.Q timer xxx done   (read )<br>
TMxxx.P timer xxx preset (read write)<br>
TMxxx.V timer xxx value  (read write)<br>
Mxx,R : Monostable xx running (boolean)<br>
Mxx,V : Monostable xx current value (integer, user read only)<br>
Mxx,P : Monostable xx preset (integer)<br>
Cxx,D : Counter xx done (boolean, user read only)<br>
Cxx,E : Counter xx empty overflow (boolean, user read only)<br>
Cxx,F : Counter xx full overflow (boolean, user read only)<br>
Cxx,V : Counter xx current value (integer)<br>
Cxx,P : Counter xx preset (integer)<br>
Ixxx : Physical input xxx (boolean) - connects to HAL input bit -<br>
Qxxx : Physical output xxx (boolean) - connects to HAL output bit -<br>
IQxxx : Connects to HAL s32 input pins<br>
QWxxx : Connects to HAL s32 output pins<br>
IFxxx : Connects to HAL float input pins<br>
QFxxx : Connects to HAL float output pins<br>
Xxxx : Activity of step xxx (sequential language)<br>
Xxxx,V : Time of activity in seconds of step xxx (sequential language)<br>
Exx   :Error variable there are max 10 (0-9) 0 is used internally for modbus com errors<br>


== # Bugs ==<br>

* In compare blocks the function %W=ABS(%W1-%W2) is accepted but does not compute properly. only %W0=ABS(%W1) is currently legal
* When loading a ladder program it will load modbus info but will not tell classicladder to initialize modbus. You must initialize modbus when you first load the GUI by adding --modmaster 
* If the section manager is placed on top of the section display, across the scroll bar and exit is clicked the user program crashes.
* When using --modmaster you must load the ladder program at the same time or else only TCP will work.<br> 
* reading/writing multiply registers in modbus has checksum errors<br>
* It seems sometimes when saving the modbus port name the data is saved corrupted...the work around is to edit the .clp file by hand.

== # Other new items ==<br>
<br>
### # Indexed or vectored variables
Variables indexed with a variable are now available. Some might call this vectored variables.<br>
Example: %W0[%W4] => if %W4 equals 23 it corresponds to %W23 <br>
### # New timers (IEC)

There are new timer that are IEC compliant.<br>
There are three modes - TON, TOF, TP.<br>
TON when timer input is held true, sets output true after countdown is done and as long as timer input is still true.<br>
TOF When timer input is held true, sets output true till the input is false then the timer counts down and sets output false.<br>
TP  when timer input is pulsed true or held true timer sets output true till timer counts down. (one-shot)<br>
The time intervals can be set in multiples of 100ms, seconds, or minutes.<br>

* Variables for IEC TIMERS are: <br>
<b>%TMxxx.Q </b>timer done   (read)<br>
<b>%TMxxx.P </b>timer preset (read write)<br>
<b>%TMxxx.V </b>timer value  (read write)<br>

### # AVG as well as MOY
In math expressions you can use AVG (average) instead of MOY (moyenne a French word for average)

### # Jump and call
Jump coils and call coils now work properly-you can have multiple call coils in one rung<br>

### # %QW and %IW variables
Classicladder now uses %IW and %QW variables to connect to s32 in and out pins instead of mapping on top of %W variables.<br>
The default number is 10 each.

### # %QF and %IF variables
Classicladder now can connect to float pins. Classicladder does not yet internally handle floats, so it cuts the floating point
off leaving an integer. Allows connections to float pins with out using a conversion component.
The default number is 10 each.

### # %E variables
%E variable are intended for internal error tracking.<br>
For now there are 10 %E variables<br>
%E0 is for Modbus communication errors<br>
you can read and write %E variables just like regular bit variables except the reserved ones will also be controlled by CL<br>

### # Internal file format
![sample.png]({{ site.baseurl }}/images/sample.png) ![fileformat.png]({{ site.baseurl }}/images/fileformat.png) 
This file represents the ladder rung above.<br>
Each line of numbers represent a line in the rung<br>
each group is sorted as so: element type, connection with top, variable type / variable number.<br>
looks like 0,0,0/0
You can see that the second line starts with 9 for 7 groups then 99 for two then 60<br>
9 stands for horizontal connection, 99 is used block and 60 is assignment block.<br>
In the assignment block group (60,0,0/0) the variable type is always 0, the last number (variable number) is the line number in the arithmetic_expressions section.(starts at 0 but any number can be missing if it is erased<br>
Here is a list of elements right from the source code:<br>
/* elements in the rungs */
#define ELE_FREE 0
#define ELE_INPUT 1
#define ELE_INPUT_NOT 2
#define ELE_RISING_INPUT 3
#define ELE_FALLING_INPUT 4
#define ELE_CONNECTION 9
#define ELE_TIMER 10

#define ELE_MONOSTABLE 11
#define ELE_COUNTER 12
#define ELE_TIMER_IEC 13
#define ELE_COMPAR 20
#define ELE_OUTPUT 50
#define ELE_OUTPUT_NOT 51
#define ELE_OUTPUT_SET 52
#define ELE_OUTPUT_RESET 53
#define ELE_OUTPUT_JUMP 54
#define ELE_OUTPUT_CALL 55
#define ELE_OUTPUT_OPERATE 60
/* for complex elements using many blocks : only one block
   is "alive", others are marked as UNUSABLE */
#define ELE_UNUSABLE 99
#define ELE_NO_DEFAULT_NAME 255

/* used only for edit */
#define EDIT_CNX_WITH_TOP 100
#define EDIT_POINTER 101
#define EDIT_LONG_CONNECTION 102
#define EDIT_ERASER 103

Here is a ist of variables:<br>
/* Type of vars */
/* booleans */
#define VAR_MEM_BIT 00
#define VAR_TIMER_DONE 10
#define VAR_TIMER_RUNNING 11
#define VAR_TIMER_IEC_DONE 15
#define VAR_MONOSTABLE_RUNNING 20
#define VAR_COUNTER_DONE 25
#define VAR_COUNTER_EMPTY 26
#define VAR_COUNTER_FULL 27
#define VAR_STEP_ACTIVITY 30
#define VAR_PHYS_INPUT 50
#define VAR_PHYS_OUTPUT 60
#define VAR_ERROR_BIT 70
#define VAR_ARE_WORD 199    /* after it, all vars are no more booleans */
/* integers */
#define VAR_MEM_WORD 200
#define VAR_STEP_TIME 220
#define VAR_TIMER_PRESET 230
#define VAR_TIMER_VALUE 231
#define VAR_MONOSTABLE_PRESET 240
#define VAR_MONOSTABLE_VALUE 241
#define VAR_COUNTER_PRESET 250
#define VAR_COUNTER_VALUE 251
#define VAR_TIMER_IEC_PRESET 260
#define VAR_TIMER_IEC_VALUE 261
#define VAR_PHYS_WORD_INPUT 270
#define VAR_PHYS_WORD_OUTPUT 280

here is another sample:<br>
![sample2.png]({{ site.baseurl }}/images/sample2.png) ![fileformat2.png]({{ site.baseurl }}/images/fileformat2.png) 

* Modifications done for EMC
There are many changes to adapt classicladder foe EMC see the zEMC_README.txt for a (hopefully) complete summary<br>
As for important to the user changes:
       -Hal signal names are displayed in the status bar when objects are clicked on (if the object can have a signal name)
       -Hal signal names are displayed in the symbols window       
          
### # Development pics / text

* Things I am considering:
       - The classicladder userspace program should check that the realtime module has loaded enough ladder elements for the program requested.
         This should be fairly easy as classicladder already saves ladder element numbers with ladder programs.

         I keep thinking that the userspace program should load the realtime program this would simplify some things-but break configs.
       - A button that loads a text reader that displays a description of a ladder program would be nice.
         It could also have pages for basic info such as variable names and explanations of ladder elements-
         like a help screen I guess. I like self documenting programs.         

* Develoment screen shots
Here's a test screen shot of a variable window made with glade for CL:<br>
![CL_glade_Window.png]({{ site.baseurl }}/images/CL_glade_Window.png)
![CL_glade_Window-1.png]({{ site.baseurl }}/images/CL_glade_Window-1.png)
![CL_glade_Window-2.png]({{ site.baseurl }}/images/CL_glade_Window-2.png)
