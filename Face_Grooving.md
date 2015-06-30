# Notes on creating a new lathe g-code, G74 Peck <nowiki>Drill/Face</nowiki> Groove using Python remapping
(Page started 2015/06/27 Kirk Wallace)

== .ini file entry ===

<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%">
<br>
...
<span style="color: #007020; font-weight: bold">[RS274NGC]</span>
...
<span style="color: #60a0b0; font-style: italic"># REMAPPING</span>
<span style="color: #4070a0">REMAP</span><span style="color: #666666">=</span><span style="color: #4070a0">g74 modalgroup=1 argspec=xzk py=g740</span>
...
<span style="color: #007020; font-weight: bold">[PYTHON]</span>
<span style="color: #4070a0">TOPLEVEL</span>     <span style="color: #666666">=</span> <span style="color: #4070a0">python/toplevel.py</span>
<span style="color: #4070a0">PATH_PREPEND</span> <span style="color: #666666">=</span> <span style="color: #4070a0">python</span>
...
<br>
</pre></div>

</html>
<br>

## toplevel.py
<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/python</span>

<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">remap</span>
</pre></div>

</html>

## remap.py
<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/python</span>

<span style="color: #007020; font-weight: bold">from</span> <span style="color: #0e84b5; font-weight: bold">interpreter</span> <span style="color: #007020; font-weight: bold">import</span> INTERP_OK
<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">math</span>

<span style="color: #007020; font-weight: bold">def</span> <span style="color: #06287e">g740</span>(<span style="color: #007020">self</span>, <span style="color: #666666">**</span>words):
    <span style="color: #60a0b0; font-style: italic"># G74 is typically called like so:</span>
    <span style="color: #60a0b0; font-style: italic"># G74 x ? z ? k ? (x = diameter, usually 0; z = hole endpoint; k = peck length) </span>

    <span style="color: #60a0b0; font-style: italic"># get position</span>
    <span style="color: #007020; font-weight: bold">if</span> (<span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #4070a0">&#39;_lathe_diameter_mode&#39;</span>]):  <span style="color: #60a0b0; font-style: italic"># if is_lathe_mode</span>
        x_mode <span style="color: #666666">=</span> <span style="color: #40a070">2</span>
    <span style="color: #007020; font-weight: bold">else</span>:
        x_mode <span style="color: #666666">=</span> <span style="color: #40a070">1</span>

    x_start <span style="color: #666666">=</span> <span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #40a070">5420</span>] <span style="color: #666666">*</span> x_mode
    z_start <span style="color: #666666">=</span> <span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #40a070">5422</span>]

    <span style="color: #007020; font-weight: bold">if</span> <span style="color: #4070a0">&#39;x&#39;</span> <span style="color: #007020; font-weight: bold">in</span> words:
        x_end <span style="color: #666666">=</span> words[<span style="color: #4070a0">&#39;x&#39;</span>] <span style="color: #666666">*</span> x_mode
    <span style="color: #007020; font-weight: bold">else</span>:
        x_end <span style="color: #666666">=</span> x_start <span style="color: #666666">*</span> x_mode

    <span style="color: #007020; font-weight: bold">if</span> <span style="color: #4070a0">&#39;z&#39;</span> <span style="color: #007020; font-weight: bold">in</span> words:
        z_end <span style="color: #666666">=</span> words[<span style="color: #4070a0">&#39;z&#39;</span>]
        <span style="color: #007020; font-weight: bold">if</span> z_end <span style="color: #666666">&gt;</span> z_start:
            <span style="color: #007020; font-weight: bold">return</span> <span style="color: #4070a0">&quot;G74 error - Z cannot be larger than the starting Z position&quot;</span>
    <span style="color: #007020; font-weight: bold">else</span>:
        z_end <span style="color: #666666">=</span> z_start

    <span style="color: #007020; font-weight: bold">if</span> <span style="color: #4070a0">&#39;k&#39;</span> <span style="color: #007020; font-weight: bold">in</span> words:
        peck_length <span style="color: #666666">=</span> words[<span style="color: #4070a0">&#39;k&#39;</span>]
        <span style="color: #007020; font-weight: bold">if</span> peck_length <span style="color: #666666">&lt;</span> <span style="color: #40a070">0</span>:
            <span style="color: #007020; font-weight: bold">return</span> <span style="color: #4070a0">&quot;G74 error - K cannot be negative&quot;</span>
    <span style="color: #007020; font-weight: bold">else</span>:
        peck_length <span style="color: #666666">=</span> <span style="color: #40a070">0</span>

    <span style="color: #007020; font-weight: bold">if</span> (<span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #4070a0">&#39;_metric&#39;</span>]):  <span style="color: #60a0b0; font-style: italic"># if is_metric</span>
        backoff_length <span style="color: #666666">=</span> <span style="color: #40a070">0.50</span>  <span style="color: #60a0b0; font-style: italic"># mm</span>
        rounding_fudge <span style="color: #666666">=</span> <span style="color: #40a070">0.0001</span>
    <span style="color: #007020; font-weight: bold">else</span>:
        backoff_length <span style="color: #666666">=</span> <span style="color: #40a070">0.020</span>  <span style="color: #60a0b0; font-style: italic"># inch</span>
        rounding_fudge <span style="color: #666666">=</span> <span style="color: #40a070">0.00001</span>

    z_range <span style="color: #666666">=</span> math<span style="color: #666666">.</span>fabs(z_end <span style="color: #666666">-</span> z_start) <span style="color: #666666">-</span> rounding_fudge  <span style="color: #60a0b0; font-style: italic"># rounding_fudge prevents extra peck</span>
    <span style="color: #007020; font-weight: bold">if</span> peck_length <span style="color: #666666">&gt;</span> <span style="color: #40a070">0</span>:
        num_pecks <span style="color: #666666">=</span> <span style="color: #007020">int</span>(z_range <span style="color: #666666">/</span> peck_length)
    <span style="color: #007020; font-weight: bold">else</span>:
        num_pecks <span style="color: #666666">=</span> <span style="color: #40a070">0</span>

    z_list <span style="color: #666666">=</span> []
    <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(num_pecks <span style="color: #666666">+</span> <span style="color: #40a070">1</span>):
        z_list<span style="color: #666666">.</span>append(z_start <span style="color: #666666">-</span> (i <span style="color: #666666">*</span> peck_length))
    z_list<span style="color: #666666">.</span>append(z_end)

    <span style="color: #60a0b0; font-style: italic">#print &quot;--kaw - z_list =&quot;, z_list</span>

    <span style="color: #007020; font-weight: bold">if</span> math<span style="color: #666666">.</span>fabs(x_end <span style="color: #666666">-</span> x_start) <span style="color: #666666">&gt;</span> rounding_fudge:  <span style="color: #60a0b0; font-style: italic"># We&#39;re groove&#39;n</span>
        <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(num_pecks <span style="color: #666666">+</span> <span style="color: #40a070">1</span>):
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G0 Z </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> z_list[i])
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G1 Z </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> z_list[i <span style="color: #666666">+</span> <span style="color: #40a070">1</span>])
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G1 X </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> x_end)
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G1 Z </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> (z_list[i] <span style="color: #666666">+</span> backoff_length))
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G0 X </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> x_start)

    <span style="color: #007020; font-weight: bold">else</span>:  <span style="color: #60a0b0; font-style: italic"># We&#39;re drilling</span>
        <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(num_pecks <span style="color: #666666">+</span> <span style="color: #40a070">1</span>):
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G1 Z </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> z_list[i <span style="color: #666666">+</span> <span style="color: #40a070">1</span>])
            <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G0 Z </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> (z_list[i <span style="color: #666666">+</span> <span style="color: #40a070">1</span>] <span style="color: #666666">+</span> backoff_length))

    <span style="color: #007020">self</span><span style="color: #666666">.</span>execute(<span style="color: #4070a0">&quot;G0 Z </span><span style="color: #70a0d0; font-style: italic">%s</span><span style="color: #4070a0">&quot;</span> <span style="color: #666666">%</span> z_start)

    <span style="color: #007020; font-weight: bold">return</span> INTERP_OK
<br>
</pre></div>
</html>

The G74 routine above relies on an initial move to a starting position. This position is captured and used for x_start and z_start. The X and Z words in the G74 command are used for x_end and z_end. If x_start and x_end are equal, this invokes a plunge with chip break routine, otherwise a grooving routine is invoked. Since Python can round off floating point numbers, a "close enough" algorithm is use to test x_start and x_end equality. A check for peck_length > 0 is used to prevent a divide by zero error in the num_pecks calculation. Apparently, the x position parameter 5420 does not follow the lathe diameter mode, so we need to check for it and adjust x values. This needs testing, so beware. The z_range is adjusted a tiny bit so that an extra peck doesn't get added to the end. The peck algorithm counts the number of full pecks in z-range then adds a final z position of z_end. If the peck length fits evenly in z_range, the last full peck will happen to be at z_end, which we don't need because it's added later.

Peter Smid's book "CNC Programming Handbook, 3rd Edition" Page 222, covering G74 was used as a reference: [https://books.google.com/books?id=w7-jBgAAQBAJ&pg=PA222](https://books.google.com/books?id=w7-jBgAAQBAJ&pg=PA222)

Parameters are:
:X = Optional. Leaving X off or setting it equal to the start position invokes a face plunge with chip break routine, usually used for drilling or face plunge grooving. For grooving, this is the end X position. The X start position is were the tool was just before invoking G74. Grooving will need a tool that can cut on its side. Care is needed in limiting the area of the side cut by limiting the K peck depth value. The X value will need to be adjusted by the cutter width to get the desired groove width. In other words: groove width = (x_end - x_start) + cutter width.
:Z = Required. Z is the Z endpoint, or hole or face groove depth. The start position is were the tool was just before invoking G74.
:K = Required. The peck length. Pecks start from the Z start position. The last peck length is the distance between the z endpoint and the last full peck length.
<html>
  <table>
    <tr>
      <td><img src="http://wiki.linuxcnc.org/uploads/Screenshot_G74_Peck_Drill-1.png"></td>
      <td>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%">(G74 Peck Drilling Example)
G7 (Dia<span style="color: #666666">.</span> Mode)
G18 (XZ Plane)
G90 (Absolute Distance Mode)
G40 (Turn Cutter Compensation Off)
G21 (units <span style="color: #007020; font-weight: bold">in</span> inches)
G54 (Work Offset)

G30 Z <span style="color: #60a0b0; font-style: italic">#5422 (Park Tool)</span>
T <span style="color: #40a070">0707</span>

S <span style="color: #40a070">500</span> (RPM)

M8 (Coolant ON)
M3 (Spindle ON, Forward)

G0  X  <span style="color: #40a070">0.000</span>
G0           Z <span style="color: #40a070">25.000</span>
G74          Z  <span style="color: #40a070">0.000</span> K <span style="color: #40a070">8</span> F <span style="color: #40a070">200</span>

M9 (Coolant OFF)
M5 (Spindle OFF)
G30 Z <span style="color: #60a0b0; font-style: italic">#5422 (Park Tool)</span>

M30 (End of Program)
</pre></div>

      </td>
      <td><p>&nbsp;&nbsp;&nbsp;</p></td>
      <td><img src="http://wiki.linuxcnc.org/uploads/Screenshot_G74_Face_Groove-1.png"></td>
      <td>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%">(G74 Grooving Example)
G7 (Dia<span style="color: #666666">.</span> Mode)
G18 (XZ Plane)
G90 (Absolute Distance Mode)
G40 (Turn Cutter Compensation Off)
G21 (units <span style="color: #007020; font-weight: bold">in</span> inches)
G54 (Work Offset)

G30 Z <span style="color: #60a0b0; font-style: italic">#5422 (Park Tool)</span>
T <span style="color: #40a070">0707</span>

S <span style="color: #40a070">500</span> (RPM)

M8 (Coolant ON)
M3 (Spindle ON, Forward)

G0  X <span style="color: #40a070">10.000</span>
G0           Z <span style="color: #40a070">20.000</span>
G74 X <span style="color: #40a070">25.000</span> Z <span style="color: #40a070">10.000</span> K <span style="color: #40a070">3</span> F <span style="color: #40a070">200</span>

M9 (Coolant OFF)
M5 (Spindle OFF)
G30 Z <span style="color: #60a0b0; font-style: italic">#5422 (Park Tool)</span>

M30 (End of Program)
</pre></div>

      </td>
    </tr>
    <tr>
      <td colspan=3>Peck Drill Example</td>
      <td colspan=2>Grooving Example</td>
    </tr>  </table>
</html>
----
## Another Approach - Using .ngc
## .ini
<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%">
<br>
...
<span style="color: #007020; font-weight: bold">[RS274NGC]</span>
...
<span style="color: #60a0b0; font-style: italic"># REMAPPING</span>
<span style="color: #4070a0">REMAP</span><span style="color: #666666">=</span><span style="color: #4070a0">g74 modalgroup=1 argspec=xzk ngc=g740</span>
...
<br>
</pre></div>
</html>

## g740.ngc
<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%">o&lt;g740&gt;sub
(Peck Drill)

(capture start position)
#&lt;x_start&gt; <span style="color: #666666">=</span> #<span style="color: #40a070">5420</span>   (Current X Location)
#&lt;z_start&gt; <span style="color: #666666">=</span> #<span style="color: #40a070">5422</span>   (Current Z Location)

#&lt;z_end&gt; <span style="color: #666666">=</span> #&lt;z&gt;
#&lt;peck&gt; <span style="color: #666666">=</span> #&lt;k&gt;
#&lt;z_range&gt; <span style="color: #666666">=</span> [ABS[#&lt;z_end&gt; - #&lt;z_start&gt;]]

#&lt;num_pecks&gt; <span style="color: #666666">=</span> [#&lt;z_range&gt; / #&lt;peck&gt;]
o<span style="color: #40a070">10</span> <span style="color: #007020; font-weight: bold">if</span> [#&lt;peck&gt; GT <span style="color: #40a070">0</span>]
    #&lt;num_pecks&gt; <span style="color: #666666">=</span> [#&lt;z_range&gt; / #&lt;peck&gt;]
o<span style="color: #40a070">10</span> <span style="color: #007020; font-weight: bold">else</span>
    #&lt;num_pecks&gt; <span style="color: #666666">=</span> <span style="color: #40a070">0</span>
o<span style="color: #40a070">10</span> endif

o<span style="color: #40a070">20</span> <span style="color: #007020; font-weight: bold">if</span> [#&lt;_metric&gt;]
    #&lt;back_off&gt; <span style="color: #666666">=</span> <span style="color: #40a070">0</span>.<span style="color: #40a070">500</span>  (mm)
o<span style="color: #40a070">20</span> <span style="color: #007020; font-weight: bold">else</span>
    #&lt;back_off&gt; <span style="color: #666666">=</span> <span style="color: #40a070">0</span>.<span style="color: #40a070">0200</span>  (inch)
o<span style="color: #40a070">20</span> endif

#&lt;pass&gt; <span style="color: #666666">=</span> <span style="color: #40a070">1</span>
o<span style="color: #40a070">30</span> repeat [#&lt;num_pecks&gt;]
    #&lt;z_target&gt; <span style="color: #666666">=</span> [#&lt;z_start&gt; - [#&lt;pass&gt; * #&lt;peck&gt;]]
    G<span style="color: #40a070">1</span> Z #&lt;z_target&gt;
    G0 Z [#&lt;z_target&gt; + #&lt;back_off&gt;]
    #&lt;pass&gt; <span style="color: #666666">=</span> [#&lt;pass&gt; + <span style="color: #40a070">1</span>]
o<span style="color: #40a070">30</span> endrepeat

G<span style="color: #40a070">1</span> Z #&lt;z_end&gt;
G0 Z #&lt;z_start&gt;

o&lt;g740&gt; endsub
M<span style="color: #40a070">2</span>
</pre></div>
</html>
<br>
The above could use some input parameter checking. The loop does a needless back-off if the the peck length fits evenly in the Z range. Maybe a while z_target > z_end loop would be better.
----
## Yet Another version
## remap.py
<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/python</span>

<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">sys</span>
<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">linuxcnc</span>
<span style="color: #007020; font-weight: bold">from</span> <span style="color: #0e84b5; font-weight: bold">interpreter</span> <span style="color: #007020; font-weight: bold">import</span> INTERP_OK
<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">math</span>
<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">emccanon</span>

<span style="color: #007020; font-weight: bold">def</span> <span style="color: #06287e">g740</span>(<span style="color: #007020">self</span>, <span style="color: #666666">**</span>words):
    <span style="color: #60a0b0; font-style: italic"># G74 is typically called like so:</span>
    <span style="color: #60a0b0; font-style: italic"># G74 x ? z ? k ? (x = diameter, usually 0; z = hole endpoint; k = peck length) </span>

    <span style="color: #60a0b0; font-style: italic"># get machine G30 position in current G20/21 units</span>
    x_start <span style="color: #666666">=</span> <span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #40a070">5420</span>]
    z_start <span style="color: #666666">=</span> <span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #40a070">5422</span>]

    <span style="color: #007020; font-weight: bold">if</span> <span style="color: #4070a0">&#39;z&#39;</span> <span style="color: #007020; font-weight: bold">in</span> words:
        z_end <span style="color: #666666">=</span> words[<span style="color: #4070a0">&#39;z&#39;</span>]
    <span style="color: #007020; font-weight: bold">else</span>:
        z_end <span style="color: #666666">=</span> z_start

    <span style="color: #007020; font-weight: bold">if</span> <span style="color: #4070a0">&#39;k&#39;</span> <span style="color: #007020; font-weight: bold">in</span> words:
        peck_length <span style="color: #666666">=</span> words[<span style="color: #4070a0">&#39;k&#39;</span>]
    <span style="color: #007020; font-weight: bold">else</span>:
        peck_length <span style="color: #666666">=</span> <span style="color: #40a070">0</span>

    z_range <span style="color: #666666">=</span> z_end <span style="color: #666666">-</span> z_start
    <span style="color: #007020; font-weight: bold">if</span> peck_length <span style="color: #666666">&gt;</span> <span style="color: #40a070">0</span>:
        num_pecks <span style="color: #666666">=</span> <span style="color: #007020">int</span>(math<span style="color: #666666">.</span>fabs(z_range <span style="color: #666666">/</span> peck_length))
    <span style="color: #007020; font-weight: bold">else</span>:
        num_pecks <span style="color: #666666">=</span> <span style="color: #40a070">0</span>

    <span style="color: #007020; font-weight: bold">if</span> (<span style="color: #007020">self</span><span style="color: #666666">.</span>params[<span style="color: #4070a0">&#39;_metric&#39;</span>]):  <span style="color: #60a0b0; font-style: italic"># if is_metric</span>
        backoff_length <span style="color: #666666">=</span> <span style="color: #40a070">0.50</span>  <span style="color: #60a0b0; font-style: italic"># mm</span>
    <span style="color: #007020; font-weight: bold">else</span>:
        backoff_length <span style="color: #666666">=</span> <span style="color: #40a070">0.020</span>  <span style="color: #60a0b0; font-style: italic"># inch</span>

    <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(num_pecks):
        z_target <span style="color: #666666">=</span> z_start <span style="color: #666666">-</span> ((i <span style="color: #666666">+</span> <span style="color: #40a070">1</span>) <span style="color: #666666">*</span> peck_length)
        line <span style="color: #666666">=</span> i <span style="color: #666666">*</span> <span style="color: #40a070">2</span>
        emccanon<span style="color: #666666">.</span>STRAIGHT_FEED(line,x_start,<span style="color: #40a070">0</span>,z_target,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>)
        emccanon<span style="color: #666666">.</span>STRAIGHT_TRAVERSE(line <span style="color: #666666">+</span> <span style="color: #40a070">1</span>,x_start,<span style="color: #40a070">0</span>,(z_target <span style="color: #666666">+</span> backoff_length),<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>)

    emccanon<span style="color: #666666">.</span>STRAIGHT_FEED(line <span style="color: #666666">+</span> <span style="color: #40a070">1</span>,x_start,<span style="color: #40a070">0</span>,z_end,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>)
    emccanon<span style="color: #666666">.</span>STRAIGHT_TRAVERSE(line <span style="color: #666666">+</span> <span style="color: #40a070">2</span>,x_start,<span style="color: #40a070">0</span>,(z_start),<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>,<span style="color: #40a070">0</span>)

    <span style="color: #007020; font-weight: bold">return</span> INTERP_OK
<br>
</pre></div>
</html>
