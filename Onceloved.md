<html><img style="float:right" src="http://wiki.linuxcnc.org/uploads/chips-170.png"></html>
## <nowiki>EtherCAT</nowiki>&#20248;&#21270;&#25351;&#21335; -- <nowiki>EtherCAT</nowiki> Optimization Guide

* &#23545;&#20110;&#20013;&#26029;&#21495;&#27599;&#27425;&#24320;&#26426;&#37117;&#21464;&#21270;&#24773;&#20917;&#20351;&#29992;&#19979;&#38754;&#20195;&#30721;&#33719;&#21462;&#20013;&#26029;&#21495;
:&#22312;&#22235;&#26680; CPU &#19978;&#65292;CPU 0 &#21040; CPU 3 &#23545;&#24212;&#30340;&#20108;&#36827;&#21046;&#25513;&#30721;&#26159;&#65306;
:CPU 0 -> 0001&#65288;&#21313;&#20845;&#36827;&#21046;&#20026; 0x1&#65289;
:CPU 1 -> 0010&#65288;&#21313;&#20845;&#36827;&#21046;&#20026; 0x2&#65289;
:CPU 2 -> 0100&#65288;&#21313;&#20845;&#36827;&#21046;&#20026; 0x4&#65289;
:CPU 3 -> 1000&#65288;&#21313;&#20845;&#36827;&#21046;&#20026; 0x8&#65289;  &#25105;&#32465;&#23450;&#30340;&#26159;&#26368;&#21518;&#19968;&#20010;&#26680;&#24515; &#25152;&#20197;&#24212;&#35813;&#26159;8

:IRQ_LIST=$(cat /proc/interrupts | grep enp2s0 | awk '{print $1}' | sed 's/://')
:for irq in $IRQ_LIST; do
: echo 8 > /proc/irq/$irq/smp_affinity
:done

* &#35774;&#32622;&#20013;&#26029;&#24310;&#36831;&#21644;&#31105;&#29992;&#33410;&#33021; &#38656;&#35201;&#23433;&#35013;ethtool
:ethtool -C eno1 rx-usecs 0
:ethtool -C eno1 tx-usecs 0
:ethtool --set-eee eno1 eee off

* &#20351;&#29992;&#27719;&#24029;&#24635;&#32447;&#20282;&#26381;&#22312;&#36864;&#20986;linuxcnc&#30340;&#26102;&#20505;&#20986;&#29616;&#21516;&#27493;&#38169;&#35823;&#30340;&#35299;&#20915;&#26041;&#27861;
:SHUTDOWN = shutdown.hal &#25991;&#20214;&#20869;&#23481;&#65306;unloadrt lcec

*
*
## &#25105;&#20351;&#29992;&#30340;&#20869;&#26680;&#21442;&#25968;

* quiet isolcpus=3 irqaffinity=0,1,2 idle=poll acpi_irq_nobalance nosoftlockup i915.enable_rc6=0 i915.enable_dc=0 i915.disable_power_well=0 i915.enable_execlists=0 i915.powersave=0 cpufreq.off hugepages=1024 numa_balancing=disable nmi_watchdog=0 noht nohalt mce=ignore_ce clocksource=tsc tsc=reliable intel_idle.max_cstate=0 processor.max_cstate=0 intel.max_cstate=0 processor_idle.max_cstate=0 hpet=disable clocksource=tsc tsc=reliable igb.EEE=0 pcie_aspm=off  r8169.eee_enable=0 radeon.dpm=0
## &#31616;&#21333;&#30340;<nowiki>EtherCAT</nowiki>&#19977;&#36724;&#37197;&#32622;

* upload:cnc.zip
