## Configuring LinuxCNC

* First copy one of the sample config directories from /usr/share/doc/linuxcnc/examples/sample-config to ~/linuxcnc/configs/ or follow the instructions under [CustomizingConfigsOnUbuntu](CustomizingConfigsOnUbuntu.html) (outdated)
* Then, modify the .ini file located in ~/linuxcnc/configs/ to suit your machine [as described here](http://linuxcnc.org/docs/html/config/ini_config.html)
* You can select between various user [Interfaces](Interfaces.html)
* EMC2 uses a Hardware Abstraction Layer ([HAL](HAL.html)) which is very configurable. You can easily map any signal to any hardware pin, or modify signals with hal components as if they were real analog or digital electronic signals. See [SampleParport](SampleParport.html) for an example.
* * Chapter 6 of the [User Manual](http://www.linuxcnc.org/docs/devel/pdf/LinuxCNC_User_Manual.pdf) is a HAL tutorial that specifically describes how to change the pinout of a parallel-port stepper machine, including the addition of an external ESTOP input.  [HTML version](http://linuxcnc.org/docs/html/config/stepper.html)
* [ClassicLadder](ClassicLadder.html), a software PLC, has been added to EMC2. It allows plenty of flexibility for creating custom machine logic, in a format that most integrators are familiar with.
