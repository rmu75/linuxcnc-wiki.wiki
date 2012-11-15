# Here is a page to document ideas for linuxcnc 3
From time to time I think of an idea that I think is important to discuss/plan for. <br>
It's much easier to plan the infrastructure for a feature in the future if it's written down for reference,<br>
It's my thought this could be a reference for discussion else where.<br>
Please add your 2 cents worth here. - feel free to add another heading if required<br>

<toc><br><br>

## # Linux Distribution
### # Evaluate for stability and usability
Ubuntu seem to moving away from a desktop that is usable for serious work.<br>
Others such as Mint have the right philosophy about usability yet are still modern and updated regularly <br>
What is it that is important to use?,br>

## # Programming Languages
### # Consider limiting languages
Do we need more the C C++ and Python? <br>
Should we go with PYObject right away?<br>

## # HAL
### # Some simple logic in HAL
Having a component that could decide on a action based on the pass/fail of loading another could be useful<br>
For example if a USB joystick is present then HAL loads the pins for it otherwise it skips them<br>
 
## # GUI / User Interface
### # Widget Toolkits
Drop Tkinter, migrate to GTK3, consider QT4<br>

## # Trajectory Planner

## # Interpreter

## # Configuration
### # Have the spindle be considered a special axis and optional.
Not all machines have spindles. It would be nice if the spindle had acceleration and velocity limits specified in the INI file, like other axes.<br>
Is it possible to have the spindle control as a module then you could have special modules for gear changes and hand-off hooks to the C axis.<br>

## # Other
