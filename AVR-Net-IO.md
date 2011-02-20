# AVR-Net-IO
jjf 2011-02-20 <br>
A cheap AVR Board with ATmega32 and ENC28J60 <br>
The ENC28J60 is a Ethernet MAC+PHY, connected serial (spi) to the AVR <br>
4 A/D channels  <br>
4 TTL-inputs <br>
8 TTL-outputs
### Ethernet response time test with ping

:<pre>
jjf@nb8:~$ ping -c 20 192.168.1.92
PING 192.168.1.92 (192.168.1.92) 56(84) bytes of data.
64 bytes from 192.168.1.92: icmp_req=1 ttl=64 time=1.07 ms
...
64 bytes from 192.168.1.92: icmp_req=19 ttl=64 time=1.11 ms
64 bytes from 192.168.1.92: icmp_req=20 ttl=64 time=1.09 ms
--- 192.168.1.92 ping statistics ---
20 packets transmitted, 20 received, 0% packet loss, time 19024ms
rtt min/avg/max/mdev = 1.075/1.087/1.114/0.041 ms
</pre>
The picture shows the timing <br>
yellow: eth-rx, green eth-tx <br>
blue: spi-clk, magenta:spi-cs <br>
![netio1.png]({{ site.baseurl }}/images/netio1.png) <br>
End-tx to start-rx: 770µs  <br>
Spi-cs high: 44µs (calculation of ping response) <br>
Spi-clk: 4MHz <br>

Conclusion:  <br>
Spi connected eth maybe to slow for realtime ethernet. <br>

### Communication
With the original firmware telnet <ip> 50290 works (see link 3) <br>
Commands: getip, getmask getgw, getport 1, etc. <br>
## Links
    [1] [http://www.pollin.de/shop/downloads/D810058B.PDF](http://www.pollin.de/shop/downloads/D810058B.PDF) (schematics on page 7) <br>
    [2] [http://www.pollin.de/shop/dt/MTQ5OTgxOTk-/Bausaetze_Module/Bausaetze/Bausatz_AVR_NET_IO.html](http://www.pollin.de/shop/dt/MTQ5OTgxOTk-/Bausaetze_Module/Bausaetze/Bausatz_AVR_NET_IO.html) <br>
    [3] [http://www.gtkdb.de/index_18_1032.html](http://www.gtkdb.de/index_18_1032.html) <br>
