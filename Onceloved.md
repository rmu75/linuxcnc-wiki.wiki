## ethercat&#20248;&#21270;&#25351;&#21335;

* IRQ_LIST_ENP2S0=$(cat /proc/interrupts | grep <b>enp2s0</b> | awk '{print $1}' | sed 's/://')
::for irq in $IRQ_LIST_ENP2S0; do
:    echo 8 > /proc/irq/$irq/smp_affinity
done

* 22
* 33
* 44
* 55
