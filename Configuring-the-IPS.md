To configure our Security@Home to run an inline IPS based on Snort we need the following things:

o	Raspberry Pi 2

o	A Belkin F4U047bt USB to RJ45 to use as a second NIC (Or any other USB RJ45 adapter)

o	Snort

First we are going to make a bridged connection so that traffic will flow correctly from the LAN and from the internet.

To make sure everything will work we have to plug eth0 into the router and eth1 (2nd NIC) into a switch or directly into your device. The second option is not recommended because the IPS would only work for only that device. With a switch you make sure that it will affect the entire network.


After the physical setup has been completed we will SSH into the Raspberry Pi.

1)	Check that your USB to RJ45 is recognized with lsusb.
![lsusb](http://s14.postimg.org/wfhmwqic1/lsusb.png)

2)	Next we have to setup the network bridge.

Sudo apt-get update

Sudo apt-get install bridge-utils –y


Open the file /etc/network/interfaces and delete the content. After that we add the next lines of text:

Auto lo

Iface lo inet loopback

Iface eth0 inet manual

Iface eth1 inet manual

Auto br0

Iface br0 inet dhcp

  Bridge_ports eth0 eth1

3)	Reboot the system with sudo reboot to make sure the changes have been made.

4)	Ifconfig should look like this.

![ifconfig](http://s14.postimg.org/786qwhf81/ifconfig.png)

Notice we have created a third interface called br0. This one bridges the two physical interfaces eth0 and eth1 so that network can flow through the Raspberry Pi running Snort. Br0 also received an ip address. This way the device stays manageable instead of it being hidden from the network.

 
Next thing we have to do is configure Snort the right way.

1)	Sudo nano /etc/snort/snort.debian.conf
 
![debianconf](http://s14.postimg.org/9mymgwvgx/debianconf.png)

Make sure the configuration file looks like this. The HOME_NET is something that may differ from your own. This is easy to find out. Just ifconfig and copy your ip all the way up to the last digits. Replace these digits with 0/24. This way the HOME_NET will cover that subnet on the network.

Example: Ip adress 192.168.1.108 => HOME_NET 192.168.1.0/24

Actually, if you use the Security@Home installation, this will be done automatically for you at startup. 

2)	Sudo nano /etc/snort/snort.conf

Make sure you setup the same configurations as below. This is necessary to let Snort work correctly.

![snortconf](http://s14.postimg.org/l4ez8dbgx/snortconf.png)

At the bottom of this file a lot of standard rules are being used. You can disable these rules by prefixing it with an #. When a ruleset is already disabled, you can enable it by removing the #.

Right now Snort is configured to run as an IPS in the network. Let’s test it.
Let’s begin by adding a simple rule to a file in /etc/snort/rules. Make sure this file is enabled in the snort.conf file.

Alert icmp $HOME_NET any -> $EXTERNAL_NET any (msg:”PING EX”; sid:1234;) 

Before we can test this we have to start Snort.

sudo snort -d -l /usr/local/log/snort/ -c /etc/snort/snort.conf -i eth0:eth1

The above command starts an instance of snort in deamon (-d) mode. It logs (-l) alerts to the directory of /usr/local/log/snort (you can change this by the way to a directory that you like more). The instance uses config file (-c) /etc/snort/snort.conf on the interface (-i) eth0 and eth1.

![ping](http://s14.postimg.org/cibpnrzgx/ping.png)


 
Now let us block facebook!

Reject tcp $HOME_NET any -> $EXTERNAL_NET any (msg:”Facebook alert”; sid:12345;)

Stop snort and run it again to make sure the new rule is enabled.

*Notice the reject, it prevents packages to continue the flow.

![fb alert](http://s14.postimg.org/97ira5k5t/fbalert.png)

![fb alert web](http://s14.postimg.org/j68badiz5/fbalert2.png)
 
 

That’s it! 