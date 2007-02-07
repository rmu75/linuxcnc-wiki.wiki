## ''Contents''
<toc>
----

This page describes how to prepare a system with a Debian Etch server and many diskless EMC2 thin clients. Client machines have no harddisk and they use server's harddisk to store and read files. But they use their own RAM and CPU power to run EMC2.

## # Preparing a sample client system
Use server machine to do the followings.
<br>

### # Installing base system
Prepare a system which can run EMC2 and AXIS. <br>
See [Debian Etch Compile LinuxCNC](Debian_Etch_Compile_LinuxCNC.html) for more information.
<br>

### # Installing required packages
## # NFS client
NFS client allows diskless EMC2 clients to access and use the server's disk.
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
su -
apt-get install portmap nfs-common
</pre></div></td></table></html>
<br>

Because of dependencies the following packages will be installed too:
    libevent1 libgssapi2 libnfsidmap2 librpcsecgss3 ucf
<br>

## # SSH server
SSH server allows you to remotely control the diskless EMC2 client machines.
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install openssh-server
</pre></div></td></table></html>
<br>

### # Saving the client system
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get clean
cd /
tar czf root.tar.gz \
        bin/ \
        boot/ \
        cdrom \
        dev/ \
        etc/ \
        home/ \
        initrd/ \
        initrd.img \
        lib/ \
        media/ \
        mnt/ \
        opt/ \
        root/ \
        sbin/ \
        srv/ \
        tmp/ \
        usr/ \
        var/ \
        vmlinuz
</pre></div></td></table></html>
<br>

## # Preparing the server system
### # Installing DNS server
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install bind9
</pre></div></td></table></html>
<br>

### # Installing DHCP server
DHCP server assigns IP addresses to the diskless EMC2 clients.<br>
It's assumed that:
    * The IP address of Debian Etch server is 192.168.0.1
    * Gateway address is 192.168.0.254
    * MAC address of 1st diskless client machine is 08:03:2b:4c:49:33
    * MAC address of 2nd diskless client machine is 08:03:2b:4c:49:34
    * MAC address of 3rd diskless client machine is 08:03:2b:4c:49:35

To install DHCP server
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install dhcp3-server dhcp3-common
</pre></div></td></table></html>
<br>

''/etc/dhcp3/dhcpd.conf''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
ddns-update-style none;
option domain-name "domain.loc";
option domain-name-servers 192.168.0.1;

default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

subnet 192.168.0.0 netmask 255.255.255.0 {
	option broadcast-address 192.168.0.255;
	option routers 192.168.0.254;
	next-server 192.168.0.1;
	filename "pxelinux.0";

	host client_01 {
		hardware ethernet 08:03:2b:4c:49:33;
		fixed-address 192.168.0.11;
	}

	host client_02 {
		hardware ethernet 08:03:2b:4c:49:34;
		fixed-address 192.168.0.12;
	}

	host client_03 {
		hardware ethernet 08:03:2b:4c:49:35;
		fixed-address 192.168.0.13;
	}
}

</pre></div></td></table></html>
<br>

Change INTERFACES in ''/etc/default/dhcp3-server''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
INTERFACES="eth0"
</pre></div></td></table></html>
<br>

### # Installing TFTP server
TFTP server will transfer the initial files to the diskless EMC2 clients.
<br>

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install tftpd-hpa
cd /var/lib/tftpboot

mkdir client_01
mkdir client_01/nfsroot
cp /boot/vmlinuz-2.6.17-rtai client_01/
cp /boot/initrd.img-2.6.17-rtai client_01/

mkdir client_02
mkdir client_02/nfsroot
cp /boot/vmlinuz-2.6.17-rtai client_02/
cp /boot/initrd.img-2.6.17-rtai client_02/

mkdir client_03
mkdir client_03/nfsroot
cp /boot/vmlinuz-2.6.17-rtai client_03/
cp /boot/initrd.img-2.6.17-rtai client_03/
</pre></div></td></table></html>
<br>

Change RUN_DAEMON in ''/etc/default/tftpd-hpa''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
RUN_DAEMON="yes"
</pre></div></td></table></html>
<br>

### # Installing NFS Server
NFS server allows the diskless EMC2 client machines to mount a disk partition on the Debian Etch server. In this way, the diskless clients can run without a local harddisk.
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install nfs-kernel-server
touch /etc/modprobe.d/lockd
</pre></div></td></table></html>
<br>

Change STATDOPTS in ''/etc/default/nfs-common''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
STATDOPTS="--port 32765 --outgoing-port 32766"
</pre></div></td></table></html>
<br>

Change RPCMOUNTDOPTS in ''/etc/default/nfs-kernel-server''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
RPCMOUNTDOPTS="-p 32767"
</pre></div></td></table></html>
<br>

''/etc/modprobe.d/lockd''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
options lockd nlm_udpport=32764 nlm_tcpport=32764
</pre></div></td></table></html>
<br>

Add following lines to ''/etc/exports''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
/var/lib/tftpboot/client_01/nfsroot	192.168.0.11(rw,sync,no_root_squash,subtree_check)
/var/lib/tftpboot/client_02/nfsroot	192.168.0.12(rw,sync,no_root_squash,subtree_check)
/var/lib/tftpboot/client_03/nfsroot	192.168.0.13(rw,sync,no_root_squash,subtree_check)
</pre></div></td></table></html>
<br>


### # Installing SYSLINUX
SYSLINUX is used as a PXE bootloader during network boots.<br>
We'll create a config file for each clients in ''/var/lib/tftpboot/pxelinux.cfg/'' directory.<br>
The config file's name will be '''01-MAC_address'''. Don't forget to write '''01-''' before MAC address.

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
apt-get install syslinux
cd /var/lib/tftpboot
touch pxelinux.txt
cp /usr/lib/syslinux/pxelinux.0 .
mkdir pxelinux.cfg
cd pxelinux.cfg
touch 01-08:03:2b:4c:49:33
touch 01-08:03:2b:4c:49:34
touch 01-08:03:2b:4c:49:35
</pre></div></td></table></html>
<br>

''/var/lib/tftpboot/pxelinux.cfg/01-08:03:2b:4c:49:33''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
DISPLAY pxelinux.txt
DEFAULT EMC2

LABEL EMC2
KERNEL client_01/vmlinuz-2.6.17-rtai
APPEND initrd=client_01/initrd.img-2.6.17-rtai root=/dev/nfs nfsroot=192.168.0.1:/var/lib/tftpboot/client_01/nfsroot nfsopts="hard,intr,rsize=8192,wsize=8192" ip=dhcp vga=normal ramdisk_size=10240 pnpbios=off rw --

LABEL local
localboot 0

PROMPT 1
TIMEOUT 50
</pre></div></td></table></html>
<br>

''/var/lib/tftpboot/pxelinux.cfg/01-08:03:2b:4c:49:34''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
DISPLAY pxelinux.txt
DEFAULT EMC2

LABEL EMC2
KERNEL client_02/vmlinuz-2.6.17-rtai
APPEND initrd=client_02/initrd.img-2.6.17-rtai root=/dev/nfs nfsroot=192.168.0.1:/var/lib/tftpboot/client_02/nfsroot nfsopts="hard,intr,rsize=8192,wsize=8192" ip=dhcp vga=normal ramdisk_size=10240 pnpbios=off rw --

LABEL local
localboot 0

PROMPT 1
TIMEOUT 50
</pre></div></td></table></html>
<br>

''/var/lib/tftpboot/pxelinux.cfg/01-08:03:2b:4c:49:35''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
DISPLAY pxelinux.txt
DEFAULT EMC2

LABEL EMC2
KERNEL client_03/vmlinuz-2.6.17-rtai
APPEND initrd=client_03/initrd.img-2.6.17-rtai root=/dev/nfs nfsroot=192.168.0.1:/var/lib/tftpboot/client_03/nfsroot nfsopts="hard,intr,rsize=8192,wsize=8192" ip=dhcp vga=normal ramdisk_size=10240 pnpbios=off rw --

LABEL local
localboot 0

PROMPT 1
TIMEOUT 50
</pre></div></td></table></html>
<br>

''/var/lib/tftpboot/pxelinux.txt''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
Boot Menu
---------

EMC2     to start diskless EMC2 client
local    to boot from local harddisk
</pre></div></td></table></html>
<br>

### # Restarting deamons
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
/etc/init.d/dhcp3-server restart
/etc/init.d/openbsd-inetd restart
/etc/init.d/tftpd-hpa restart
/etc/init.d/portmap restart
/etc/init.d/nfs-common restart
/etc/init.d/nfs-kernel-server restart
</pre></div></td></table></html>
<br>

### # Configuring the clients' filesystems
## # Creating the first client's filesystem
<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd /var/lib/tftpboot/client_01/nfsroot
tar zxf /root.tar.gz
mkdir proc
mkdir sys
</pre></div></td></table></html>
<br>

Change client's hostname in ''/var/lib/tftpboot/client_01/nfsroot/etc/hostname''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
client01
</pre></div></td></table></html>
<br>
Don't use ''_'' in hostname
<br>
<br>

''/var/lib/tftpboot/client_01/nfsroot/etc/hosts''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
127.0.0.1     localhost
192.168.0.11  client01.domain.loc   client01

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts

</pre></div></td></table></html>
<br>


''/var/lib/tftpboot/client_01/nfsroot/etc/network/interfaces''
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
#allow-hotplug eth0
iface eth0 inet dhcp
</pre></div></td></table></html>
<br>
So, the client machine can get its IP from the DHCP server. <br>
Don't forget to comment "''allow-hotplug eth0''" or "''auto eth0''" line. <br>
Otherwise, the client's network connection will lost at the boot time.
<br>
<br>

Remove all lines from ''/var/lib/tftpboot/client_01/nfsroot/etc/fstab'' and add the followings
<html><table border="0" bgcolor="#ece7cb"><td align="left"><div class=wikitext><pre>
proc            /proc           proc    defaults        0       0
/dev/nfs        /               nfs     defaults        0       0
none            /tmp            tmpfs   defaults        0       0
none            /var/tmp        tmpfs   defaults        0       0
none            /var/run        tmpfs   defaults        0       0
none            /var/lock       tmpfs   defaults        0       0
</pre></div></td></table></html>
<br>

## # Creating the other clients' filesystems
Repeat the same things for each clients.
<br>

## # Using the client machines
### # Booting from network
## # Method 1: PXE-capable BIOS
If your client machine has a PXE-capable BIOS, modify its BIOS settings to boot from network and reboot.
<br>

## # Method 2: Thinstation Universal Boot Floppy
Thinstation is a thin client Linux distro and it allows your client machine to boot from network with a Universal Boot Floppy.<br>
Download <html><a href="http://downloads.sourceforge.net/thinstation/BootDisk522b.zip?modtime=1070186918&big_mirror=1">BootDisk522b.zip</a></html> from <html><a href="http://sourceforge.net/project/showfiles.php?group_id=80408">ThinStation Download</a></html> page.<br>
Insert a floppy disk to the driver.
<br>

<html><table border="0" bgcolor="#eeeeee"><td align="left"><div class=wikitext><pre>
cd
apt-get install unzip
wget [http://downloads.sourceforge.net/thinstation/BootDisk522b.zip?modtime=1070186918&big_mirror=1](http://downloads.sourceforge.net/thinstation/BootDisk522b.zip?modtime=1070186918&big_mirror=1)
unzip [BootDisk522b.zip](BootDisk522b.zip.html)
dd if=ebnet522.dsk of=/dev/fd0
</pre></div></td></table></html>
<br>

Use this floppy disk to boot from network on diskless EMC2 client machines.
<br>

### # Running EMC2
Boot your diskless EMC2 client machine and start to use it.
