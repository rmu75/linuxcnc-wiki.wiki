The .ini file for the Pico Systems PWM Controller

In the [TASK] section, you need to specify<br>
TASK =                  milltask<br>
this task controller sends auxilliary I/O (spindle, coolant, etc.) to routines that
process it for controlling external hardware.

In the [EMCMOT] section, you need to specify<br>
EMCMOT =              motmod<br>
this is the real-time kernel module that handles all motion control.
    # Base task period, in nanoseconds - this is the fastest thread in the machine
BASE_PERIOD =                1000000
Unless you have need for a faster running thread for other purposes, running the base
period the same as the servo period reduces CPU overhead.

    # Servo task period, in nanoseconds - will be rounded to an integer multiple
    #   of BASE_PERIOD
SERVO_PERIOD =               1000000
The above is in ns units, and is equivalent to 1000 servo updates a second.

In the [HAL] section, you need to specify<br>
The standard hal files for PWM are :<br>
HALFILE =                    univpwm_load.hal<br>
HALFILE =                    univpwm_servo.hal<br>
HALFILE =                    univpwm_motion.hal<br>
HALFILE =                    univpwm_io.hal<br>

The traj section sets parameters for all axes and the trajectory planner.<br>
[TRAJ]<br>
AXES =                  4<br>
    # COORDINATES =         X Y Z R P W<br>
COORDINATES =           X Y Z A<br>
HOME =                  0 0 0 0<br>
LINEAR_UNITS =          mm<br>
ANGULAR_UNITS =         degree<br>
CYCLE_TIME =            0.010<br>
DEFAULT_VELOCITY =      5.0<br>
MAX_VELOCITY =          28.0<br>
DEFAULT_ACCELERATION =  40.0<br>
MAX_ACCELERATION =      60.0<br>
The velocity units are in user units/second, so the above MAX_VELOCITY is 28 mm/second, the DEFAULT_ACCELERATION
is in user units/second -squared, or 40 mm/sec/sec.


In each [AXIS_n] section, (where n ranges from 0 to number of axes - 1) you should
have the following settings:<br>

TYPE = either LINEAR or ANGULAR<br>

MAX_VELOCITY = user_units per SECOND (not minute)<br>

MAX_ACCELERATION = user_units per SECOND squared (not minute)<br>

P = 100 to start with, this is the main servo gain<br>

I = 1.0  an integral term to improve accuracy over a period of time<br>

D = 1.0  a differential term that damps the system response<br>

FF0 = 0.0  a positioning offset, left for pedantic reasons<br>

FF1 = 2.000 a velocity feedforward, helps reduce following error proportional to velocity<br>

FF2 = 0.025 an acceleration feedforward, helps reduce foll. error when accelerating<br>

BACKLASH = 0.0 compensates for machine backlash<br>

BIAS = 0.0 torque offset, might be useful with holding the knee up<br>

INPUT_SCALE = the number of encoder counts per user_unit.  If the position display moves the wrong way when you manually move the motor, make the sign negative.<br>

OUTPUT_SCALE = 1.0 This is an output gain setting, the sign reverses the motor direction.  Leave the parameter at either +1.0 or -1.0, otherwise it divides the possible output range by the value you enter!<br>

MAX_LIMIT = distance from home to the + travel limit, expressed in user_units.<br>

MIN_LIMIT = distance from home to the - travel limit, expressed in user_units.<br>

FERROR = 0.001 this sets the permitted following error (in user_units) proportional to velocity in user_units/second.<br>

MIN_FERROR = 0.005 this sets the minimum permitted following error when velocity is zero.
It is simply added to the FERROR * velocity to get the acceptable error at each servo cycle.<br>

HOMING_VEL = 0.25 sets the velocity (in user_units/sec) that homing is performed at.<br>

HOME_OFFSET =0.0 the location of the system's home position from where the home switch actually clicked.<br>

In the [EMCIO] section, you need to specify :<br>
EMCIO =               io<br>

