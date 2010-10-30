## This page is to explain how HAL logic components work and are used
### for us non-electrical engineers.
Anyone that can add to this page it would help...
<br>
## Contents
<toc>
## # and2
### # Description
: The and2 is an AND gate. Two inputs must be on for the output to be on.
: ![and2.jpg]({{ site.baseurl }}/images/and2.jpg)
### # Examples
: To use and2 you have to create one or more as needed with
: <pre>loadrt and2 count=1</pre>
: If you want to link it to a thread like the servo thread use this
:<pre> addf and2.0 servo-thread</pre>
: To use it link two pins to the inputs like this
: <pre>net mypin01 parport.0.pin-01-in and2.0.in0
net mypin02 parport.0.pin-02-in and2.0.in1</pre>
: The output will be on when both pins are on.
: <pre>net my-thing and2.0.out</pre>
## # match8
### # Description
: Match8 is an interesting one. If the pattern match between a and b are the same then out is on. 
### # Examples
: if match8.N.a0 and match8.N.b0 are on then out will be on.
## # mux2
### # Description
: A Selector Switch for two float values

:![mux2.jpg]({{ site.baseurl }}/images/mux2.jpg)

### # Examples

## # mux4
### # Description
: A Selector Switch for four float values
: The sel0 and sel1 form a binary pattern to select the input wanted at the output.
: ![mux4.jpg]({{ site.baseurl }}/images/mux4.jpg)

### # Examples
## # not
### # Description
: Not simply inverts the input. If the input is on the output is off, if the input is off the output is on.
: ![not.jpg]({{ site.baseurl }}/images/not.jpg)

### # Examples
## # or2
### # Description
: or2 is an or gate. If either in is on out is on. If both are on the output is on.
: ![or2.jpg]({{ site.baseurl }}/images/or2.jpg)
### # Examples
## # xor2
### # Description
: xor2 is slighly differet from an or gate in that if both inputs are on the output is off. If either input is on the output is on.
: ![xor.jpg]({{ site.baseurl }}/images/xor.jpg)
### # Examples
## # Signals
: -not means that you're using the inverted value, so that a low voltage on the physical pin produces a TRUE value inside HAL (instead of "positive logic" where a high voltage on the physical pin produces a TRUE value)
