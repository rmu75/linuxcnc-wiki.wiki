## Function and Accelerator Keys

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
    End     touch off selected axis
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


Note that MDI mode disables most of the keys, since they are valid
symbols that can be typed in. F1-F5 work in MDI, as do the spindle
speed change keys F11 and F12.

## tkemc Bindings
These are the actual bindings from the tkemc source.


    <nowiki>bind . <KeyPress-F1> {toggleEstop}</nowiki>
    <nowiki>bind . <KeyPress-F2> {toggleMachine}</nowiki>
    <nowiki>bind . <KeyPress-F3> {emc_mode manual}</nowiki>
    <nowiki>bind . <KeyPress-F4> {emc_mode auto}</nowiki>
    <nowiki>bind . <KeyPress-F5> {emc_mode mdi}</nowiki>
    <nowiki>bind . <KeyPress-F6> {emc_task_plan_init}</nowiki>
    <nowiki>bind . <KeyPress-F10> {break}</nowiki>

    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-0> {axisSelect 0}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-grave> {axisSelect 0}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-1> {axisSelect 1}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-2> {axisSelect 2}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-3> {axisSelect 3}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-4> {axisSelect 4}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-5> {axisSelect 5}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-at> {toggleCmdAct}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-numbersign> {toggleRelAbs}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-dollar> {toggleJointWorld}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-comma> {decrJogSpeed}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-period> {incrJogSpeed}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-c> {toggleJogType}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-i> {toggleJogIncrement}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-x> {axisSelect 0}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-y> {axisSelect 1}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-z> {axisSelect 2}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <$modifier-t> {popupToolOffset}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-b> {emc_brake off}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <Shift-KeyPress-B> {emc_brake on}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <$modifier-t> {popupToolOffset}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-F7> {toggleMist}</nowiki>
 
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-F8> {toggleFlood}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-F9> {toggleSpindleForward}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <KeyPress-F10> {toggleSpindleReverse}</nowiki>
    <nowiki>bind [ManualBindings](ManualBindings.html) <Home> {emc_home $activeAxis}</nowiki>
 
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-1> {emc_feed_override 10}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-2> {emc_feed_override 20}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-3> {emc_feed_override 30}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-4> {emc_feed_override 40}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-5> {emc_feed_override 50}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-6> {emc_feed_override 60}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-7> {emc_feed_override 70}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-8> {emc_feed_override 80}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-9> {emc_feed_override 90}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-0> {emc_feed_override 100}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-at> {toggleCmdAct}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-numbersign> {toggleRelAbs}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-o> {fileDialog}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-r> {emc_run $runMark ; set runMark 0}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-p> {emc_pause}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-s> {emc_resume}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-a> {emc_step}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <KeyPress-v> {emc_run -1}</nowiki>
    <nowiki>bind [AutoBindings](AutoBindings.html) <$modifier-t> {popupToolOffset}</nowiki>

 


