The .ini file for the Pico Systems PWM Controller

In the [TASK] section, you need to specify<br>
TASK =                  bridgeporttask<br>
this task controller sends auxilliary I/O (spindle, coolant, etc.) to routines that
process it for controlling external hardware.

In the [EMCMOT] section, you need to specify<br>
EMCMOT =              univpwmmod<br>
this is the real-time kernel module that handles all motion control and digital I/O between EMC and
the UPC board.

Unless you are using a PCI plug-in parallel port card, you should probably
have this :<br>
IO_BASE_ADDRESS   =    0x378<br>
Which specifies the standard parallel port address for communication with the
UPC board.

Period should be commented out like this :<br>
; PERIOD =                0.000016<br>
The ";" prevents this setting from taking effect.  The PERIOD interrupt
is used for some software step generation programs, but has no use here.

In each [AXIS_n] section, (where n ranges from 0 to number of axes - 1) you should
have the following settings:<br>

TYPE = either LINEAR or ANGULAR<br>
UNITS = the size of a "user unit".  If you want user units to be inches, make this
             0.0393700787 (one mm expressed in inches); for mm use 1.0

MAX_VELOCITY = user_units per SECOND (not minute)<br>

P = 1000 to start with, this is the main servo gain<br>

I = 5.0  an integral term to improve accuracy over a period of time<br>

D = 50.0  a differential term that damps the system response<br>

FF0 = 0.0  a positioning offset, left for pedantic reasons<br>

FF1 = 2.000 a velocity feedforward, helps reduce following error proportional to velocity<br>

FF2 = 0.25 an acceleration feedforward, helps reduce foll. error when accelerating<br>

BACKLASH = 0.0 you really don't want to use this, anyway<br>

BIAS = 0.0 torque offset, might be useful with holding the knee up<br>

CYCLE_TIME = 0.001 this is the servo update cycle, in seconds, set to 1 KHz here<br>

INPUT_SCALE = the number of encoder counts per user_unit.  If the position display moves the wrong way when you manually move the motor, make the sign negative.  (Follow with a 0)<br>

OUTPUT_SCALE = 1.0 0.0 This is an output gain setting, the sign reverses the motor direction.  Leave the first parameter at either +1.0 or -1.0, otherwise it divides the possible output range by the value you enter!<br>

MAX_LIMIT = distance from home to the + travel limit, expressed in user_units.<br>

MIN_LIMIT = distance from home to the - travel limit, expressed in user_units.<br>

MIN_OUTPUT = -100.0 Needed to get full range on the PWM duty cycle.<br>

MAX_OUTPUT = 100.0 Needed to get full range on the PWM duty cycle.<br>

FERROR = 0.001 this sets the permitted following error (in user_units) proportional to velocity in user_units/second.<br>

MIN_FERROR = 0.005 this sets the minimum permitted following error when velocity is zero.
It is simply added to the FERROR * velocity to get the acceptable error at each servo cycle.<br>

HOMING_VEL = 0.25 sets the velocity (in user_units/sec) that homing is performed at.<br>

HOME_OFFSET =0.0 the location of the system's home position from where the homne switch actually clicked.<br>

SETUP_TIME = 50000 this parameter on the first axis [AXIS_0] sets the PWM frequency in Hz.
So, 50000 is 50 KHz, the correct frequency for the Pico System PWM servo amplifier.  If using other PWM servo drives, get the correct PWM frequency from the manufacturer.<br>

In the [EMCIO] section, you need to specify :<br>
EMCIO =               ppmcbridgeportio<br>

ESTOP_SENSE_INDEX         =     14<br>
ESTOP_SENSE_POLARITY      =     0<br>

ESTOP_WRITE_INDEX         =     7<br>
ESTOP_WRITE_POLARITY      =     0<br>

You need to make sure none of the other xxx_WRITE_INDEX values are set to 7, as they must not
interfere with the ESTOP function.


