# Weekly Reflection

This week helped me understand how the TCP/IP model connects to real network communication.

Before now, I understood IP addresses, MAC addresses, Ethernet frames, and switches as separate concepts.

The biggest breakthrough was understanding how ARP connects them.

If the destination is on the same network, ARP discovers the destination device's MAC address. If the destination is on a remote network, ARP discovers the MAC address of the default gateway instead.

I also learned that the destination IP address continues to identify the final destination, while the destination MAC address identifies the next device that must receive the frame on the current local link.

Another important realization was that switches learn from the source MAC address but make forwarding decisions using the destination MAC address.

Comparing OSI and TCP/IP also became clearer. OSI separates network functions into seven detailed layers, while TCP/IP groups those functions into four practical layers used to describe real network communication.

Linux navigation practice also helped me become more comfortable using commands such as `pwd`, `ls`, and `cd`.

Overall, Week 2 helped me see TCP/IP, Ethernet, MAC addressing, switching, and ARP as connected parts of one communication process rather than isolated networking terms.
