This is how I manipulate extra features on my lathe from gcode.  For instance I use M106 to set "high gear".  The [HighGearRequest](HighGearRequest.html) signal is an input to Ladder.  M106 sets [HighGearRequest](HighGearRequest.html) to TRUE.  Ladder waits until it's safe to switch gears (the spindle has stopped, etc.), then does it.  The end result of the gear change is the [HighClutch](HighClutch.html) HAL signal is set to TRUE.  M106 uses the <b>waitfor</b> script to wait for this [HighClutch](HighClutch.html) signal.  EMC2, in turn, waits for M106 to complete before continuing.

<b>The contents of ~/emc2/nc_files/M106:</b>

<pre>
#!/bin/sh
halcmd sets [HighGearRequest](HighGearRequest.html) 1
~/emc2/nc_files/waitfor [HighClutch](HighClutch.html) TRUE
halcmd sets [HighGearRequest](HighGearRequest.html) 0
</pre>

<b>The contents of ~/emc2/nc_files/waitfor:</b>

<pre>
#!/bin/bash

if [ $# != 2 ]; then
    echo usage: $0 [SignalName](SignalName.html) DesiredValue
    exit 1
fi

signal=$1
value=$2

while :; do
    set -- $(halcmd -s show sig $signal)
    if [ x"$2" == x"$value" ]; then
        exit 0
    fi
    sleep 1
done

</pre>
