## ''Contents''
<toc>
----

## # Adding EMC's Man pages to a run-in-place environment.

jeppler suggests.

Run the command ". scripts/emc-environment" from the root directory of your EMC2 install and a command like "man stepgen" on its own will work.  This persists only as long as the terminal it was run in exists.  You can see the effect of this if you enter "echo $MANPATH."  If this command returns an empty string you will have to run the script command again.


## # cute trick to find out who is most to blame for a particular source file.
    cvs annotate emc.in | awk '{print $2}' | sort | uniq -c | sort -n
(counts how many lines of the current revision were most recently touched by each author)
