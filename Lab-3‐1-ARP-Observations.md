In this lab, we examined ARP activity through wire shark by pinging different IP addresses including our default gateway, a neighbor's computer, and the Google DNS server. during this lab, I found it tricky at first to find where the exact request and reply were but was able to narrow it down and find them by looking for my computer as the source of the request and then finding my Mac address in the reply info.

You can filter to only ARP protocols in Wire Shark by typing arp in the filter bar.

sudo arp -6 command- erases arp cache data or ip -s -s neigh flush all.

ARP- Address Resolution Protocol. ARP maps out the route that a package will take to get from the source to the destination.