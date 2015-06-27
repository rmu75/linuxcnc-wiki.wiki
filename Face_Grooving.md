# Notes on creating a new lathe g-code, G74 Drill <nowiki>Peck/Face</nowiki> Groove using Python remaping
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
So, far the parameters are:
:x = (not used)
:z = The z endpoint. The start point is from the previous move.
:k = The peck length. Pecks start from the Z start point. The last peck length is the distance between the z endpoint and the last full peck length.

## toplevel.py
<html>
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/python</span>

<span style="color: #007020; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">remap</span>
</pre></div>

</html>

## remap.py
<html>
<!-- HTML generated using hilite.me --><div style="background: #f8f8f8; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #408080; font-style: italic">#!/usr/bin/python</span>

<span style="color: #008000; font-weight: bold">import</span> <span style="color: #0000FF; font-weight: bold">sys</span>
<span style="color: #008000; font-weight: bold">import</span> <span style="color: #0000FF; font-weight: bold">linuxcnc</span>
<span style="color: #008000; font-weight: bold">import</span> <span style="color: #0000FF; font-weight: bold">interpreter</span>
<span style="color: #008000; font-weight: bold">from</span> <span style="color: #0000FF; font-weight: bold">interpreter</span> <span style="color: #008000; font-weight: bold">import</span> INTERP_OK
<span style="color: #008000; font-weight: bold">import</span> <span style="color: #0000FF; font-weight: bold">math</span>

throw_exceptions <span style="color: #666666">=</span> <span style="color: #666666">1</span> <span style="color: #408080; font-style: italic"># raises [InterpreterException](InterpreterException.html) if execute() or read() fail</span>

<span style="color: #008000; font-weight: bold">def</span> <span style="color: #0000FF">g740</span>(<span style="color: #008000">self</span>, <span style="color: #666666">**</span>words):
    <span style="color: #008000; font-weight: bold">print</span> <span style="color: #BA2121">&quot;---kaw - g740 words = &quot;</span>, words

    <span style="color: #408080; font-style: italic"># G74 is typically called like so:</span>
    <span style="color: #408080; font-style: italic"># G74 x ? z ? k ? (x = diameter, usually 0; z = hole endpoint; k = peck length) </span>

    <span style="color: #008000">self</span><span style="color: #666666">.</span>status <span style="color: #666666">=</span> linuxcnc<span style="color: #666666">.</span>stat()      <span style="color: #408080; font-style: italic">#get status channel instantiated</span>
    <span style="color: #008000">self</span><span style="color: #666666">.</span>status<span style="color: #666666">.</span>poll()

    <span style="color: #408080; font-style: italic"># get machine G30 position in current G20/21 units</span>
    x_start <span style="color: #666666">=</span> <span style="color: #008000">self</span><span style="color: #666666">.</span>params[<span style="color: #666666">5420</span>]
    z_start <span style="color: #666666">=</span> <span style="color: #008000">self</span><span style="color: #666666">.</span>params[<span style="color: #666666">5422</span>]

    <span style="color: #008000; font-weight: bold">if</span> <span style="color: #BA2121">&#39;z&#39;</span> <span style="color: #AA22FF; font-weight: bold">in</span> words:
        z_end <span style="color: #666666">=</span> words[<span style="color: #BA2121">&#39;z&#39;</span>]
    <span style="color: #008000; font-weight: bold">else</span>:
        z_end <span style="color: #666666">=</span> z_start

    <span style="color: #008000; font-weight: bold">if</span> <span style="color: #BA2121">&#39;k&#39;</span> <span style="color: #AA22FF; font-weight: bold">in</span> words:
        peck_length <span style="color: #666666">=</span> words[<span style="color: #BA2121">&#39;k&#39;</span>]
    <span style="color: #008000; font-weight: bold">else</span>:
        peck_length <span style="color: #666666">=</span> <span style="color: #666666">0</span>
    z_range <span style="color: #666666">=</span> z_end <span style="color: #666666">-</span> z_start
    <span style="color: #008000; font-weight: bold">if</span> peck_length <span style="color: #666666">&gt;</span> <span style="color: #666666">0</span>:
        num_pecks <span style="color: #666666">=</span> <span style="color: #008000">int</span>(math<span style="color: #666666">.</span>fabs(z_range <span style="color: #666666">/</span> peck_length))
    <span style="color: #008000; font-weight: bold">else</span>:
        num_pecks <span style="color: #666666">=</span> <span style="color: #666666">0</span>

    <span style="color: #008000; font-weight: bold">if</span> (<span style="color: #008000">self</span><span style="color: #666666">.</span>status<span style="color: #666666">.</span>gcodes[<span style="color: #666666">5</span>] <span style="color: #666666">==</span> <span style="color: #666666">210</span>):  <span style="color: #408080; font-style: italic"># if is_metric</span>
        backoff_length <span style="color: #666666">=</span> <span style="color: #666666">0.50</span>  <span style="color: #408080; font-style: italic"># mm</span>
    <span style="color: #008000; font-weight: bold">else</span>:
        backoff_length <span style="color: #666666">=</span> <span style="color: #666666">0.020</span>  <span style="color: #408080; font-style: italic"># inch</span>
    <span style="color: #BA2121; font-style: italic">&quot;&quot;&quot;</span>

<span style="color: #BA2121; font-style: italic">    for i in range(num_pecks):</span>
<span style="color: #BA2121; font-style: italic">        z_target = z_start - ((i + 1) * peck_length)</span>
<span style="color: #BA2121; font-style: italic">        self.execute(&quot;G1 Z %s&quot; % z_target)</span>
<span style="color: #BA2121; font-style: italic">        z_backoff = z_target + backoff_length</span>
<span style="color: #BA2121; font-style: italic">        self.execute(&quot;G0 Z %s&quot; % z_backoff)</span>
<span style="color: #BA2121; font-style: italic">    &quot;&quot;&quot;</span>

    <span style="color: #008000">self</span><span style="color: #666666">.</span>execute(<span style="color: #BA2121">&quot;G1 Z&quot;</span>)
    <span style="color: #BA2121; font-style: italic">&quot;&quot;&quot;</span>
<span style="color: #BA2121; font-style: italic">    self.execute(&quot;G1 Z %s&quot; % z_end)</span>
<span style="color: #BA2121; font-style: italic">    self.execute(&quot;G0 Z %s&quot; % z_start)</span>
<span style="color: #BA2121; font-style: italic">    &quot;&quot;&quot;</span>
    sys<span style="color: #666666">.</span>stdout<span style="color: #666666">.</span>flush()
    <span style="color: #008000; font-weight: bold">return</span> INTERP_OK
<br>
</pre></div>
</html>

<br>
The above is just a simple peck drilling routine. The X parameter (maybe more) and face grooving still need to be defined and implemented. A section in Peter Smid's book "CNC Programming Handbook, 3rd Edition" Page 222, covering G74 was used as a reference: [https://books.google.com/books?id=w7-jBgAAQBAJ&pg=PA222](https://books.google.com/books?id=w7-jBgAAQBAJ&pg=PA222)
