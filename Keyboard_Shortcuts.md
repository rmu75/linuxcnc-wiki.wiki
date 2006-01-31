## Function and Accelerator Keys

<nowiki>
    Escape  abort motion                        <-|
    F1      toggle estop/estop reset state        |
    F2      toggle machine off/machine on state   |- work in MDI mode also
    F3      manual mode                           |
    F4      auto mode                             |
    F5      MDI mode                            <-|
    F6      reset interpreter
    F7      toggle mist on/mist off
    F8      toggle flood on/flood off
    F9      toggle spindle forward/off
    F10     toggle spindle reverse/off
    F11     decrease spindle speed              <-|- work in MDI mode also
    F12     increase spindle speed              <-|
    x       select X axis
    y       select Y axis
    z       select Z axis
    Left, Right Arrow  jog X axis
    Up, Down Arrow     jog Y axis
    Page Up, Down      jog Z axis
    Home    home selected axis
    <, >    decrement or increment axis speed
    c/C     select continuous jogging
    i/I     select incremental jog, and toggle through increments
    1-9,0   set feed override to 10%-90%, 0 is 100%
    @       toggle commanded/actual position display
    #       toggle absolute/relative position display
    o/O     open a program
    r/R     run an opened program
    p/P     pause an executing program
    s/S     resume a paused program
    a/A     step one line in a paused program
    b       take spindle brake off
    Alt-b   put spindle brake on
    Alt-s   start logging
    Alt-p   pause logging
    Alt-f   save log file
    Ctrl-p  print log file (if /usr/X11R6/bin/xgraph is installed)
</nowiki>

Note that MDI mode disables most of the keys, since they are valid
symbols that can be typed in. F1-F5 work in MDI, as do the spindle
speed change keys F11 and F12.

## tkemc Bindings
These are the actual bindings from the tkemc source.

<nowiki>
    bind . <KeyPress-F1> {toggleEstop}
    bind . <KeyPress-F2> {toggleMachine}
    bind . <KeyPress-F3> {emc_mode manual}
    bind . <KeyPress-F4> {emc_mode auto}
    bind . <KeyPress-F5> {emc_mode mdi}
    bind . <KeyPress-F6> {emc_task_plan_init}
    bind . <KeyPress-F10> {break}

    bind [ManualBindings](ManualBindings.html) <KeyPress-0> {axisSelect 0}
    bind [ManualBindings](ManualBindings.html) <KeyPress-grave> {axisSelect 0}
    bind [ManualBindings](ManualBindings.html) <KeyPress-1> {axisSelect 1}
    bind [ManualBindings](ManualBindings.html) <KeyPress-2> {axisSelect 2}
    bind [ManualBindings](ManualBindings.html) <KeyPress-3> {axisSelect 3}
    bind [ManualBindings](ManualBindings.html) <KeyPress-4> {axisSelect 4}
    bind [ManualBindings](ManualBindings.html) <KeyPress-5> {axisSelect 5}
    bind [ManualBindings](ManualBindings.html) <KeyPress-at> {toggleCmdAct}
    bind [ManualBindings](ManualBindings.html) <KeyPress-numbersign> {toggleRelAbs}
    bind [ManualBindings](ManualBindings.html) <KeyPress-dollar> {toggleJointWorld}
    bind [ManualBindings](ManualBindings.html) <KeyPress-comma> {decrJogSpeed}
    bind [ManualBindings](ManualBindings.html) <KeyPress-period> {incrJogSpeed}
    bind [ManualBindings](ManualBindings.html) <KeyPress-c> {toggleJogType}
    bind [ManualBindings](ManualBindings.html) <KeyPress-i> {toggleJogIncrement}
    bind [ManualBindings](ManualBindings.html) <KeyPress-x> {axisSelect 0}
    bind [ManualBindings](ManualBindings.html) <KeyPress-y> {axisSelect 1}
    bind [ManualBindings](ManualBindings.html) <KeyPress-z> {axisSelect 2}
    bind [ManualBindings](ManualBindings.html) <$modifier-t> {popupToolOffset}
    bind [ManualBindings](ManualBindings.html) <KeyPress-b> {emc_brake off}
    bind [ManualBindings](ManualBindings.html) <Shift-KeyPress-B> {emc_brake on}
    bind [ManualBindings](ManualBindings.html) <$modifier-t> {popupToolOffset}
    bind [ManualBindings](ManualBindings.html) <KeyPress-F7> {toggleMist}
 
    bind [ManualBindings](ManualBindings.html) <KeyPress-F8> {toggleFlood}
    bind [ManualBindings](ManualBindings.html) <KeyPress-F9> {toggleSpindleForward}
    bind [ManualBindings](ManualBindings.html) <KeyPress-F10> {toggleSpindleReverse}
    bind [ManualBindings](ManualBindings.html) <Home> {emc_home $activeAxis}
 
    bind [AutoBindings](AutoBindings.html) <KeyPress-1> {emc_feed_override 10}
    bind [AutoBindings](AutoBindings.html) <KeyPress-2> {emc_feed_override 20}
    bind [AutoBindings](AutoBindings.html) <KeyPress-3> {emc_feed_override 30}
    bind [AutoBindings](AutoBindings.html) <KeyPress-4> {emc_feed_override 40}
    bind [AutoBindings](AutoBindings.html) <KeyPress-5> {emc_feed_override 50}
    bind [AutoBindings](AutoBindings.html) <KeyPress-6> {emc_feed_override 60}
    bind [AutoBindings](AutoBindings.html) <KeyPress-7> {emc_feed_override 70}
    bind [AutoBindings](AutoBindings.html) <KeyPress-8> {emc_feed_override 80}
    bind [AutoBindings](AutoBindings.html) <KeyPress-9> {emc_feed_override 90}
    bind [AutoBindings](AutoBindings.html) <KeyPress-0> {emc_feed_override 100}
    bind [AutoBindings](AutoBindings.html) <KeyPress-at> {toggleCmdAct}
    bind [AutoBindings](AutoBindings.html) <KeyPress-numbersign> {toggleRelAbs}
    bind [AutoBindings](AutoBindings.html) <KeyPress-o> {fileDialog}
    bind [AutoBindings](AutoBindings.html) <KeyPress-r> {emc_run $runMark ; set runMark 0}
    bind [AutoBindings](AutoBindings.html) <KeyPress-p> {emc_pause}
    bind [AutoBindings](AutoBindings.html) <KeyPress-s> {emc_resume}
    bind [AutoBindings](AutoBindings.html) <KeyPress-a> {emc_step}
    bind [AutoBindings](AutoBindings.html) <KeyPress-v> {emc_run -1}
    bind [AutoBindings](AutoBindings.html) <$modifier-t> {popupToolOffset}
</nowiki>
 


