The HAL configuration commands for the original EMC pinout look like this:

<pre>
linksp Xstep parport.0.pin-03-out
linksp Xdir  parport.0.pin-02-out
linksp Ystep parport.0.pin-05-out
linksp Ydir  parport.0.pin-04-out
linksp Zstep parport.0.pin-07-out
linksp Zdir  parport.0.pin-06-out
</pre>

That puts the step commands on the odd numbered pins and the direction commands on the even numbered pins.

For xylotex, replace those commands with:

<pre>
linksp Xstep parport.0.pin-02-out
linksp Xdir  parport.0.pin-03-out
linksp Ystep parport.0.pin-04-out
linksp Ydir  parport.0.pin-05-out
linksp Zstep parport.0.pin-06-out
linksp Zdir  parport.0.pin-07-out
</pre>

You can generate any custom pinout the same way.

For convenience, the two pinouts above are included in the emc2/configs directory, as standard_pinout.hal and xylotex_pinout.hal

If you want to change the polarity of the direction pins (to reverse an axis), just add a line like this:

<pre>
setp parport.0.pin-03-out-invert 1
</pre>

That line inverts pin 3 of the parport, which is X direction for Xylotex.  You can invert any pin or pins.
 
