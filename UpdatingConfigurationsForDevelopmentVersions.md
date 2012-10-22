<toc>
The purpose of this page is to describe changes to configuration files for the development version of emc2 ("master").  For  released versions, see [UPDATING](UPDATING.html).

## Changes from 2.4.x to master
(no incompatible changes yet)

HAL_INPUT - pin name changed eg. input.0.btn.trigger should be renamed to input.0.btn.joystick


## Changes from 2.5 to Master
Hostmot2 7i64 driver
    Digital inputs change from hm2_5i23.0.7i64.0.0.digin.00.in and hm2_5i23.0.7i64.0.0.digin.00.in-not to hm2_5i23.0.7i64.0.0.digin-00 and hm2_5i23.0.7i64.0.0.digin-00-not
Hostmot2 8i20 driver 
Amp-enable pin deleted. 
Fault/Status registers are now individual pins. 
