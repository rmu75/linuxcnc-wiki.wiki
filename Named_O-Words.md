
# Named o-words for rs274ngc
<i>(Note: named owords have not been implemented yet)</i>

Named owords can have a similar syntax.

<tt>o<a label></tt> is a named label. Named labels are of local scope with the exception of the named labels which refer to subroutines. Thus, two subroutines may have owords "o<Loop>" without causing an error.
<pre>
    o<BoreHole> sub
    o<BoreHole> return
    o<BoreHole> end
    o<BoreHole> call
</pre>

All refer to the same subroutine.

Local named owords are stored internally as the subroutine name, followed by an '_', followed by the local oword name. In the case of a local named oword that is not within a subroutine, the letters 'main_' are prepended to the name. The character '_' may be part of an o_word name, but may NOT be the first character.
