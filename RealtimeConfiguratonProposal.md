# Adapting LinuxCNC configure to multiple realtime environments

The current configuration options for LinuxCNC regarding 'real time
environments' are:

* --enable-simulator: - userland threads, HAL components are .so  shared objects, 
* --with-realtime=..rtai..: RTAI - kernel threads, HAL components are .ko kernel modules
* --with-realtime=..rtl..: RT linux - kernel threads (posix flavour), HAL components are .ko kernel modules (deprecated)

I believe the underlying assumptions at the time were: 

* a realtime enviroment uses kernel modules
* a system with userland threads and .so shared objects is not suited for real applications, just a 'simulator'
* consequently the simulator has no hardware drivers, since it is, well, a simulator and hence useless for real work.
* a simulator does not do any hardware I/O, so there is no need for setuid root programs (ioperm(2))

Several options for realtime Linux have appeared since, which are:

* Linux with the RT_PREEMPT kernel patch, to improve latency but otherwise remain with the user process programming paradigm - with some 'RT fortification system calls' peppered in

* Xenomai, which is similar to RTAI with it's hypervisor approach to  RT threads, but supports BOTH a kernel and a user process paradigm for 'realtime processes', albeit with a slight performance advantage  for in-kernel processes.

These two platforms provide new options:

* With RT_PREEMPT, the current 'simulator process' (rtapi_app) becomes 'realtime fortified' (locking down memory, scheduling priorities etc) but otherwise remains a user process; see for instance the current hardened rtapi_app for rt_preempt:  [http://git.mah.priv.at/gitweb/emc2-dev.git/blob/6640ed5d6ef20c582bf515a7ac7eb527ce486e19:/src/rtapi/linux_rtapi_app.cc](http://git.mah.priv.at/gitweb/emc2-dev.git/blob/6640ed5d6ef20c582bf515a7ac7eb527ce486e19:/src/rtapi/linux_rtapi_app.cc)

* while the option so far has not explored in the context of LinuxCNC, it seems entirely reasonable to employ normal Linux kernel threads for RTAPI functions; this has been done in the past, for instance with KHTTPD (in-kernel HTTP server to improve performance), and would be an interesting route to explore with RT_PREEMPT.

* with Xenomai, both paradigms are possible: kernel RT threads and kernel modules,  as well as userland RT threads and .so shared object modules

Also, given reasonable latency of one of the user RT process schemes, it becomes entirely feasible to use user-mode device drivers.

It should be obvious that these new options cannot be consistently
adressed with the current configuration assumptions. Realtime does not
imply kernel threads exclusively anymore, and User process mode does
not imply 'useless so no drivers' please.  Also, user RT modules will do I/O, hence rtapi_app needs to be setuid root in this case. 

As work progresses on different branches in parallel, configuration
problems will likely be solved ad-hoc (ad-hack?) and conflicts  will
arise during merge, also with the consequence of an even more incoherent set of options.


## Therefore, I propose to change the configuration namespace as follows:

--with-realtime will be deprecated in its current form, and replaced by:

--with-threads= one of:

* posix will be implied by the current '--enable-simulator' option, meaning: simulator rtapi_app, no RT hardening, user mode .so modules

* rt-preempt as above, but hardened rtapi_app.

* rt-preempt-kthreads: this would imply: an rt-preempt kernel,  kthreads for RTAPI execution, and .ko modules.

* xenomai-user: as posix, but using xenomai user RT process hardening (rouhgly as used in the miniemc2 project: [http://code.google.com/p/miniemc2/)](http://code.google.com/p/miniemc2/))

* xenomai-kernel: very similar to current RTAI threads.

* rtai: as before

These options will result in the following config.h defines, shell and
makefile variables:

'SIM' will be removed as it doesnt make sense any more, and replaced
by a combination of:

    RTAPI_THREADS = one of :
	      RTAI_KERNEL 
	      XENOMAI_KERNEL 
	      XENOMAI_USER 
	      RT_PREEMPT_USER 
	      RT_PREEMPT_KTHREADS
	      POSIX

    MODULE_TYPE = one of:	
	    KERNEL_MODULE
	    USER_DSO

hence, the currently relevant configurations will define:

SIM:    RTAPI_THREADS=POSIX and MODULE_TYPE=USER_DSO

RTAI:   RTAPI_THREADS=RTAI_KERNEL  and MODULE_TYPE=KERNEL_MODULE

For HAL, the RTAPI and ULAPI defines remain in their current form, and mean:

from hal.h (no change expected):
HAL uses the RTAPI/ULAPI interface.  If RTAPI is #defined, (done
    by the makefile) hal_lib.c would generate a kernel module hal_lib.o
    that is insmoded and provides the functions for all kernel module
    based components.  The same source file compiled with the ULAPI
    #define would make a user space hal_lib.o that is staticlly linked
    to user space code to make user space executables.

For RTAPI, it is a bit unclear whether the old assumption will suffice to cover all of the above cases; if not, one of the abovementioned defines should be used to resolve the issue:

..'rtapi.h', defines the RTAPI for both realtime and
    non-realtime code.  This is a change from Rev 2, where the non-
    realtime (user space) API was defined in ulapi.h and used
    different function names.  The symbols RTAPI and ULAPI are used
    to determine which mode is being compiled, RTAPI for realtime
    and ULAPI for non-realtime.


A 'sudo make setuid' step after build will be required except if the configuration does not a) insert kernel modules b) does not do any direct IO for which elevated permissions are required. 

---

I look forward to comments. 

Barring better proposals forthcoming, I will work with
the folks working on the rt-preempt and xenomai integration branches to implement this scheme.

Michael Haberler


