Welcome to the Multiple-Gateways-with-IPv6 wiki!

# Background

I have been running a home FreeBSD server for a few years. My initial choice of FreeBSD over Linux was due to the lack of ZFS support. I believe there is still no native ZFS support on Linux to date.

My FreeBSD server started out as only a file server and I picked a configuration with limited CPU power (an old 2010 AMD low-power CPU) because it needed to run 24/7.

But over the years I have added additional tasks to the machine. Had I had a more powerful one I would've replaced my crappy home router with the FreeBSD machine.

# Topology
![](https://github.com/xzhng120/Multiple-Gateways-with-IPv6/blob/master/topo.png)

There is nothing special about this setup. The original one was the same except without the red link, so everything went through the home router (NAT'd of course). And then I bought an I350-T4. so now there are a total of 5 GBE ports on the FreeBSD. Right now I am only using 2 ports, I still haven't figured out what I am going to do with the rest. Maybe I will run link aggregation between it and a Desktop, if I buy one.

You might ask how you can get 2 upstream links from your ISP. The thing is, it looks to me that most ISPs don't limit you with just 1 public IPv4. If you turn your gateway (DOCSIS in my case) to bridge mode, you'll get a many IPs are you want. Good news! now we have an unNAT'd machine that is the FreeBSD. This gives us much more freedom to do things. I thought about migrating the majority of the functionalities of the home router to the FreeBSD but I realized there could be many things that could go wrong and I don't want to lose my internet while I am configuring.

