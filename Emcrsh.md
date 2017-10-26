    <b> Using linuxcncrsh:</b>

  Include the following line in a .hal file that is loaded by your <nowiki>LinuxCNC</nowiki> installation at startup.

  loadusr linuxcncrsh {-- --port <port number> --name <server name> --connectpw <password>
                  --enablepw <password> --sessions <max sessions> -ini<inifile>}

  With -- --port Waits for socket connections (Telnet) on specified socket, without port
            uses default port 5007.
  With -- --name <server name> Sets the server name to specified name for Hello.
  With -- --connectpw <password> Sets the connection password to 'password'. Default EMC
  With -- --enablepw <password> Sets the enable password to 'password'. Default EMCTOO
  With -- --sessions <max sessions> Sets the maximum number of simultaneous connections
            to max sessions. Default is no limit (-1).
  With -- -ini <inifile>, uses inifile instead of emc.ini. Double dashes are needed in front of all options, except the last -ini.

  When testing linuxcncrsh for the first time, none of the options are essential, so the line
  loadusr linuxcncrsh appended to the end of your .hal file is sufficient to load the linuxcncrsh service when <nowiki>LinuxCNC</nowiki> is started.
  Note you can start the <nowiki>LinuxCNC</nowiki> session interactively, or from a local or remote terminal session using /usr/bin/linuxcnc. 
  You interact with the <nowiki>LinuxCNC</nowiki> session via the linuxcncrsh service from a remote terminal, using Telnet <server> <port>, where server is the 
  name (or IP address) of  the machine running <nowiki>LinuxCNC</nowiki>. The default port is 5007, so a typical usage is telnet mycnc.local 5007.

  There are six optional commands supported by linuxcncrsh, where the commands set and get are followed by <nowiki>LinuxCNC</nowiki>
  specific sub-commands. Commands and most parameters are not case sensitive. The exceptions are 
  passwords, file paths and text strings.

----
Example Session
----
This example shows a session from a local or remote computer. Bold items are typed by you. The default password is EMC, unless you changed it when setting up the ''loadusr'' command in your .hal file. 

<tt>
  --(0)> <b>telnet 10.0.1.7 5007</b>
    Trying 10.0.1.7...
    Connected to 10.0.1.7
    Escape character is '^]'.
    <b>hello EMC x 1.0</b>
    HELLO ACK EMCNETSVR 1.1
    <b>help</b>
    help
    Available commands:
   Hello <password> <client name> <protocol version>
   Get <emc command>
   Set <emc command>
   Shutdown
   Help <command>

    <b>quit</b>
    quit
</tt>
  
----
The supported <b>commands</b> are as follows:
----  
  ==> <b>HELLO</b> <==
  
  Hello <password> <client> <version>
    is a typical usage. Note that although <client> and <version> are not currently used by emcrsh, you MUST supply dummy inputs for these.
    For example, Hello EMC 1 1.
  If a valid password was entered the server will respond with
  
  HELLO ACK <Server Name> <Server Version>
  
  Where server name and server version are looked up from the implementation.
  if an invalid password or any other syntax error occurs then the server 
  responds with:
  
  HELLO NAK
  
  ==> <b>Get</b> <==
  
  The get command includes one of the <nowiki>LinuxCNC</nowiki> sub-commands, described below and
  zero or more additional parameters. 
  
  ==> <b>Set</b> <==
  
  The set command inclides one of the <nowiki>LinuxCNC</nowiki> sub-commands, described below and
  one or more additional parameters.
  
  ==> <b>Quit</b> <==
  
  The quit command disconnects the associated socket connection.
  
  ==> <b>Shutdown</b> <==
  
  The shutdown command tells <nowiki>LinuxCNC</nowiki> to shutdown before quitting the connection. This
  command may only be issued if the Hello has been successfully negotiated and the
  connection has control of the CNC (see enable sub-command below). This command
  has no parameters.
  
  ==> <b>Help</b> <==
  
  The help command will return help information in text format over the telnet
  connection. If no parameters are specified, it will itemize the available commands.
  If a command is specified, it will provide usage information for the specified
  command. Help will respond regardless of whether a "Hello" has been
  successsfully negotiated.
  
---- 
Supported Get and Set <b>sub-commands</b> are:
----
;<b>echo on | off</b>:
  With get will return the current echo state, with set, sets the echo
  state. When echo is on, all commands will be echoed upon receipt. This
  state is local to each connection.
  
;<b>verbose on | off</b>:
  With get will return the current verbose state, with set, sets the
  verbose state. When in verbose mode is on, all set commands return
  positive acknowledgement in the form SET <COMMAND> ACK. In addition,
  text error messages will be issued when in verbose mode. This state
  is local to each connection.
  
;<b>enable <pwd> | off</b>:
  With get will return On or Off to indicate whether the current connection
  is enabled to perform control functions. With set and a valid password,
  the current connection is enabled for control functions. "OFF" may not
  be used as a password and disables control functions for this connection.
  
;<b>config [TBD]</b>:
  
;<b>comm_mode ascii | binary</b>:
  With get, will return the current communications mode. With set, will
  set the communications mode to the specified mode. The binary protocol 
  is TBD.
  
;<b>comm_prot <version no></b>:
  With get, returns the current protocol version used by the server,
  with set, sets the server to use the specified protocol version,
  provided it is lower than or equal to the highest version number
  supported by the server implementation.

;<b>INIFILE</b>:
  Returns the path and file name of the current configuration inifile.

;<b>plat</b>:
  Returns the platform for which this was compiled, e.g., linux_2_0_36

;<b>ini <var> <section></b>:
  Returns the string value of <var> in section <section>, in EMC_INIFILE

;<b>debug {<new value>}</b>:
  With get, returns the integer value of EMC_DEBUG, from <nowiki>LinuxCNC</nowiki>. Note that
  it may not be true that the local EMC_DEBUG variable here (in linuxcncrsh and
  the GUIs that use it) is the same as the EMC_DEBUG value in <nowiki>LinuxCNC</nowiki>. This
  can happen if <nowiki>LinuxCNC</nowiki> is started from one .ini file, and the GUI is started
  with another that has a different value for DEBUG.
  With set, sends a command to <nowiki>LinuxCNC</nowiki> to set the new debug level,
  and sets the EMC_DEBUG global here to the same value. This will make
  the two values the same, since they really ought to be the same.

;<b>set_wait none | received | done</b>:
  Set the wait for commands to return to be right away (none), after the
  command was sent and received (received), or after the command was
  done (done).

;<b>wait received | done</b>:
  Force a wait for the previous command to be received, or done. This lets
  you wait in the event that "emc_set_wait none" is in effect.

;<b>set_timeout <timeout></b>:
  Set the timeout for commands to return to <timeout>, in seconds. Timeout
  is a real number. If it's <= 0.0, it means wait forever. Default is 0.0,
  wait forever.

;<b>update (none) | none | auto</b>:
  With no arg, forces an update of the <nowiki>LinuxCNC</nowiki> status. With "none", doesn't
  cause an automatic update of status with other emc_ words. With "auto",
  makes emc_ words automatically update status before they return values.

;<b>error</b>:
  Returns the current <nowiki>LinuxCNC</nowiki> error string, or "ok" if no error.

;<b>operator_display</b>:
  Returns the current <nowiki>LinuxCNC</nowiki> operator display string, or "ok" if none.

;<b>operator_text</b>:
  Returns the current <nowiki>LinuxCNC</nowiki> operator text string, or "ok" if none.

;<b>time</b>:
  Returns the time, in seconds, from the start of the epoch. This starting
  time depends on the platform.

;<b>estop (none) | on | off</b>:
  With no arg, returns the estop setting as "on" or "off". Otherwise,
  sends an estop on or off command.

;<b>machine (none) | on | off</b>:
  With no arg, returns the machine setting as "on" or "off". Otherwise,
  sends a machine on or off command.

;<b>mode (none) | manual | auto | mdi</b>:
  With no arg, returns the mode setting as "manual", "auto", or "mdi".
  Otherwise, sends a mode manual, auto, or mdi command.

;<b>mist (none) | on | off</b>:
  With no arg, returns the mist setting as "on" or "off". Otherwise,
  sends a mist on or off command.

;<b>flood (none) | on | off</b>:
  With no arg, returns the flood setting as "on" or "off". Otherwise,
  sends a flood on or off command.

;<b>lube (none) | on | off</b>:
  With no arg, returns the lubricant pump setting as "on" or "off".
  Otherwise, sends a lube on or off command.

;<b>lube_level</b>:
  Returns the lubricant level sensor reading as "ok" or "low".

;<b>spindle (none) | forward | reverse | increase | decrease | constant | off</b>:
  With no arg, returns the value of the spindle state as "forward",
  "reverse", "increase", "decrease", or "off". With arg, sends the spindle
  command. Note that "increase" and "decrease" will cause a speed change in
  the corresponding direction until a "constant" command is sent.

;<b>brake (none) | on | off</b>:
  With no arg, returns the brake setting. Otherwise sets the brake.

;<b>tool</b>:
  Returns the id of the currently loaded tool

;<b>tool_offset</b>:
  Returns the currently applied tool length offset

;<b>load_tool_table <file></b>:
  Loads the tool table specified by <file>

;<b>home 0 | 1 | 2 | ...</b>:
  Homes the indicated axis.

;<b>jog_stop 0 | 1 | 2 | ...</b>:
  Stop the axis jog

;<b>jog 0 | 1 | 2 | ... <speed></b>:
  Jog the indicated axis at <speed>; sign of speed is direction

;<b>jog_incr 0 | 1 | 2 | ... <speed> <incr></b>:
  Jog the indicated axis by increment <incr> at the <speed>; sign of
  speed is direction

;<b>feed_override {<percent>}</b>:
  With no args, returns the current feed override, as a percent. With
  argument, set the feed override to be the percent value

;<b>spindle_override {<percent>}</b>:
  With no args, returns the current spindle override, as a percent. With
  argument, set the spindle override to be the percent value

;<b>abs_cmd_pos 0 | 1 | ...</b>:
  Returns double obj containing the XYZ-SXYZ commanded pos in abs coords,
  at given index, 0 = X, etc.

;<b>abs_act_pos</b>:
  Returns double objs containing the XYZ-SXYZ actual pos in abs coords

;<b>rel_cmd_pos 0 | 1 | ...</b>:
  Returns double obj containing the XYZ-SXYZ commanded pos in rel coords,
  at given index, 0 = X, etc., including tool length offset

;<b>rel_act_pos</b>:
  Returns double objs containing the XYZ-SXYZ actual pos in rel coords,
  including tool length offset

;<b>joint_pos</b>:
  Returns double objs containing the actual pos in absolute coords of individual
  joint/slider positions, excludes tool length offset

;<b>pos_offset X | Y | Z | R | P | W</b>:
  Returns the position offset associated with the world coordinate provided

;<b>joint_limit 0 | 1 | ...</b>:
  Returns "ok", "minsoft", "minhard", "maxsoft", "maxhard"

;<b>joint_fault 0 | 1 | ...</b>:
  Returns "ok" or "fault"

;<b>joint_homed 0 | 1 | ...</b>:
  Returns "homed", "not"

;<b>mdi <string></b>:
  Sends the <string> as an MDI command

;<b>task_plan_init</b>:
  Initializes the program interpreter

;<b>open <filename></b>:
  Opens the named file

;<b>run {<start line>}</b>:
  Without start line, runs the opened program from the beginning. With
  start line, runs from that line. A start line of -1 runs in verify mode.

;<b>pause</b>:
  Pause program execution

;<b>resume</b>:
  Resume program execution

;<b>abort</b>:
  Abort program or MDI execution

;<b>step</b>:
  Step the program one line

;<b>program</b>:
  Returns the name of the currently opened program, or "none"

;<b>program_line</b>:
  Returns the currently executing line of the program

;<b>program_status</b>:
  Returns "idle", "running", or "paused"

;<b>program_codes</b>:
  Returns the string for the currently active program codes

;<b>joint_type <joint></b>:
  Returns "linear", "angular", or "custom" for the type of the specified joint

;<b>joint_units <joint></b>:
  Returns "inch", "mm", "cm", or "deg", "rad", "grad", or "custom",
  for the corresponding native units of the specified axis. The type
  of the axis (linear or angular) is used to resolve which type of units
  are returned. The units are obtained heuristically, based on the
  EMC_AXIS_STAT::units numerical value of user units per mm or deg.
  For linear joints, something close to 0.03937 is deemed "inch",
  1.000 is "mm", 0.1 is "cm", otherwise it's "custom".
  For angular joints, something close to 1.000 is deemed "deg",
  PI/180 is "rad", 100/90 is "grad", otherwise it's "custom".
 
;<b>program_units</b>:
  program_linear_units
  Returns "inch", "mm", "cm", or "none", for the corresponding linear 
  units that are active in the program interpreter.

;<b>program_angular_units</b>:
  Returns "deg", "rad", "grad", or "none" for the corresponding angular
  units that are active in the program interpreter.

;<b>user_linear_units</b>:
  Returns "inch", "mm", "cm", or "custom", for the
  corresponding native user linear units of the <nowiki>LinuxCNC</nowiki> trajectory
  level. This is obtained heuristically, based on the
  EMC_TRAJ_STAT::linearUnits numerical value of user units per mm.
  Something close to 0.03937 is deemed "inch", 1.000 is "mm", 0.1 is
  "cm", otherwise it's "custom".

;<b>user_angular_units</b>:
  Returns "deg", "rad", "grad", or "custom" for the corresponding native
  user angular units of the <nowiki>LinuxCNC</nowiki> trajectory level. Like with linear units,
  this is obtained heuristically.

;<b>display_linear_units</b>:
  display_angular_units
  Returns "inch", "mm", "cm", or "deg", "rad", "grad", or "custom",
  for the linear or angular units that are active in the display. 
  This is effectively the value of linearUnitConversion or
  angularUnitConversion, resp.

;<b>linear_unit_conversion {inch | mm | cm | auto}</b>:
  With no args, returns the unit conversion active. With arg, sets the
  units to be displayed. If it's "auto", the units to be displayed match
  the program units.
 
;<b>angular_unit_conversion {deg | rad | grad | auto}</b>:
  With no args, returns the unit conversion active. With arg, sets the
  units to be displayed. If it's "auto", the units to be displayed match
  the program units.

;<b>probe_clear</b>:
  Clear the probe tripped flag.

;<b>probe_tripped</b>:
  Has the probe been tripped since the last clear.

;<b>probe_value</b>:
  Value of current probe signal. (read-only)

;<b>probe</b>:
  Move toward a certain location. If the probe is tripped on the way stop
  motion, record the position and raise the probe tripped flag.

;<b>teleop_enable</b>:
  Should motion run in teleop mode? (No args
  gets it, one arg sets it.)

;<b>kinematics_type</b>:
  returns the type of kinematics functions used identity=1, serial=2,
  parallel=3, custom=4
  
;<b>override_limits on | off</b>:
  If parameter is on, disables end of travel hardware limits to allow
  jogging off of a limit. If parameters is off, then hardware limits
  are enabled.

;<b>optional_stop  none | 0 | 1</b>:
  returns state of optional setop, sets it or deactivates it (used to stop/continue on M1)
  
 
