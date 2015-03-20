     tcpdump -s 1500 -e -vvv dst port 68 and not ether src [real dhcpd mac]

This will show any responses from machines that do not have the real DHCP server's MAC address. The -s switch makes tcpdump consider a larger portion of the packet and parse it. The -e switch makes tcpdump print the source/destination info and the -vvv switch jacks up verbosity to the max.

Source: [http://www.linuxquestions.org/questions/linux-networking-3/sniffing-out-rogue-dhcp-servers-105390/](http://www.linuxquestions.org/questions/linux-networking-3/sniffing-out-rogue-dhcp-servers-105390/#post544431)