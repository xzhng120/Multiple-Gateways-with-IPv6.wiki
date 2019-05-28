Welcome to the Multiple-Gateways-with-IPv6 wiki!

# Background

I have been running a home FreeBSD server for a few years. My initial choice of FreeBSD over Linux was due to the lack of ZFS support. I believe there is still no native ZFS support on Linux to date.

My FreeBSD server started out as only a file server and I picked a configuration with limited CPU power (an old 2010 AMD low-power CPU) because it needed to run 24/7.

But over the years I have added additional tasks to the machine. Had I had a more powerful one I would've replaced my crappy home router with the FreeBSD machine.
##### Table of Contents  
* [Topology](#Topology)
* [Traffic splitting](#Traffic-splitting)
* * [Routing](#Routing)
* [VPN with StrongSwan](#VPN-with-StrongSwan)


# Topology
![](https://github.com/xzhng120/Multiple-Gateways-with-IPv6/blob/master/topo.png)

There is nothing special about this setup. The original one was the same except without the red link, so everything went through the home router (NAT'd of course). And then I bought an I350-T4. so now there are a total of 5 GBE ports on the FreeBSD. Right now I am only using 2 ports, I still haven't figured out what I am going to do with the rest. Maybe I will run link aggregation between it and a Desktop, if I buy one.

You might ask how you can get 2 upstream links from your ISP. The thing is, it looks to me that most ISPs don't limit you with just 1 public IPv4 (My ISP still doesn't announce IPv6 prefix btw). If you turn your gateway (DOCSIS in my case) to bridge mode, you'll get a many IPs are you want. Good news! now we have an unNAT'd machine that is the FreeBSD. This gives us much more freedom to do things. I thought about migrating the majority of the functionalities such as switching, DHCP and NAT (except wireless AP) of the home router to the FreeBSD but I realized there could be many things gone wrong and I didn't want to lose my internet while configuring. Plus, the FreeBSD server has a weak CPU. I don't want to burden it further.

# Traffic splitting
Currently, all public traffic except to/from the FreeBSD goes through the home router with the that of the FreeBSD through the red link. Great! We have not changed too many things.

## Routing
Unfortunately there is no proper way of propagating IPv4 gateways to end hosts (Other than manual configuration or DHCP, to my knowledge) and the home router is the default gateway in most cases. I turned my attention to IPv6 because I was aware of the dual-stack network. As it turns out, IPv6 is a lot more amazing than I have thought.

There are a few things you need to know about IPv6 before trying this. They are Router Solicitation/Advertisement and Prefix Information (part of Neighbor Discovery Protocol, which in turn is part of ICMPv6). By the way, I think DHCPv6 is completely useless. It looks like FreeBSD comes with router advertisement daemon pre-installed, so all you need to do is modify /etc/rtadvd.conf and start the service.

A router (or gateway) can send out router advertisement with 2 options
* Routes Information:    what subnets can be reached through this router?
* Prefix Information:    what prefix should this LAN have?

Note: The prefix information contains some flags, which are, On-link, Autonomous address-configuration(autoconf)
* If autoconfig is set, hosts that receive such a RA message will auto-generate an IPv6 address within the prefix. (This is also why I think DHCPv6 is pointless)
* If On-link is set, the hosts also consider all of the peers inside the same prefix directly reachable (Layer2)

# VPN with StrongSwan
To follow what we have learned in **Routing**. We now need to set up two sides
* LAN side:     this is all of the on-link hosts at home. They should be in the same prefix and on-link
* Remote Side:  this is your road warriors (to borrow a term from strongSwan)

The number of available IPv6 addresses is so huge you can practically choose any, but I limit it to fc00::/7 which is Unique-local addresses. It seems to be the equivalent of 10.0.0.0/172.168.0.0/192.168.0.0 in IPv4

* On the LAN side, I want to assign fc00::/64
* For road warriors, I want to use  fc01::/64

(Warning: assigning a prefix <64 might not work, because hosts might reject such announcement. I went through a lot of pain to figure this out)

So in the rtadvd.conf, we should have the following
* :rtprefix="fc01::":rtplen#64:rtltime#900:\
* :addr="fc00::":prefixlen#64:pinfoflags="la":\

For strongSwan, I borrowed a script from the official website.


# PF
# Jail
# IPv6 internet access via tunnel broker
TBD
