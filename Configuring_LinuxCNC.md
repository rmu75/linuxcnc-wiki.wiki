## Configuring <nowiki>LinuxCNC</nowiki>

* First copy one of the sample config directories from /usr/share/doc/linuxcnc/examples/sample-config to ~/linuxcnc/configs/ or follow the instructions under [CustomizingConfigsOnUbuntu](CustomizingConfigsOnUbuntu.html) (outdated)
* Then, modify the .ini file located in ~/linuxcnc/configs/ to suit your machine [as described here](http://linuxcnc.org/docs/html/config/ini-config.html)
* You can select between various user [Interfaces](Interfaces.html)
* <nowiki>LinuxCNC</nowiki> uses a Hardware Abstraction Layer ([HAL](HAL.html)) which is very configurable. You can easily map any signal to any hardware pin, or modify signals with hal components as if they were real analog or digital electronic signals. See [SampleParport](SampleParport.html) for an example.
* * There is available a [HAL tutorial](http://www.linuxcnc.org/docs/devel/html/hal/basic-hal.html) that specifically describes how to change the pinout of a parallel-port stepper machine, including the addition of an external ESTOP input.  See [here](http://linuxcnc.org/docs/html/config/stepper.html) for details. 
* [ClassicLadder](ClassicLadder.html), a software PLC, has been added to <nowiki>LinuxCNC</nowiki>. It allows plenty of flexibility for creating custom machine logic, in a format that most integrators are familiar with.
