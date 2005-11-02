SuSE is a RPM-based system, so it doesn't differ very much from a [RedHat](RedHat.html) distribution.<br>
<br>
At least one user (alex_joni) uses SuSE 8.2 with emc and Emc2.<br>
<br>
In order to install you need to download a kernel source from [http://www.kernel.org](http://www.kernel.org) (stick with a 2.4 for now),
the main reason for this is that SuSE's kernel package contains a lot of patches, and patching it further with a RT-system will cause errors.<br>
After getting the kernel source follow the [RtaiInstall,](RtaiInstall,.html) then get the latest sources from [SourceForge](SourceForge.html) using [CVS](CVS.html). (GettingEmc) <br>
<br>
From there it's pretty simple:<br><br>
::compile RCSLIB<br>
::make PLAT=linux_rtai all<br>
::make PLAT=rtai all<br>
<br>
::compile EMC<br>
::make PLAT=linux_rtai all<br>
::make PLAT=rtai all<br>
<br>
<br>
then enjoy running emc.
