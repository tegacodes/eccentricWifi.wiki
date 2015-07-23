#Guide to setting up RPi as Wifi router

## Before you start:
What do you need?
- ethernet cable with mini usb adapter 
- raspberry pi (and all the power and screen/keyboard adapters to get it going).
- SD card with  fresh install of Raspian. Do [this tutorial](https://learn.adafruit.com/adafruit-raspberry-pi-lesson-1-preparing-and-sd-card-for-your-raspberry-pi/downloading-an-image) to see how to get this.
- Pi wifi antennae - Olimex antennae. (There are lots out there. Many need specific drivers to work and are a pain to get up and running. I say this from experience. Save yourself lots of heartache and get this one).

## What to have set up first:
- make sure you have set up the wifi antennae on your pi and that you can wirelessly connect to the internet from it.

## Big pic overview -> how are we going to do this?

Then there are 3 things to set up.
1) Interfaces file  
2) DHCP   
3)   

## The Interfaces File
The interfaces file is located in /etc/networks/interfaces and to open it you should enter:
```
sudo nano /etc/networks/interfaces
```
If you get a blank file, check your path as you've probably screwed up the spelling. You should expect some text in this file.
The etc folder in linux is where host-specific system configuration files are stored. In this folder is networks where static information about network names is stored. 

As you may have guessed, the interface file is where all the info is stored on how our Pi can connect to the outside world for eg. via a wireless connection (wlan0), via ethernet (eth0), via something called a bridge (br0) etc. The pi will configure these interfaces up depending on what is in this file (among other things).

If you have set up your wireless network connection, your interfaces file will look like this with your own wifi network name and password:
![](https://github.com/tegacodes/eccentricWifi/blob/master/assets/interfaces1.png)

So what does this all mean? Let's start from the start.
Networking happens in layers. 

So our interfaces file deals with a few different interfaces and generally the file layout is divided into stanzas (like in poetry), one for each respective interfaces. So the first line of each stanza is dealing with the [Link Layer](https://en.wikipedia.org/wiki/Link_layer) which is the internet layer.

###The Link Layer

```auto lo```
auto means start at bootup. So this starts an interface called loopback. 

```auto eth0``` starts the ethernet interface at bootup.

This can also be written as:
```allow-auto interface_name``` 

```allow-hotplug interface``` 
Similarly starts the interface when a "hotplug" event is detected. In the real world, this is used in the same situations as auto but the difference is that it will wait for an event like "being detected by udev hotplug api" or "cable linked". [See this tutorial](http://unix.stackexchange.com/questions/128439/good-detailed-explanation-of-etc-network-interfaces-syntax)

###Layer 3
If you don't know about networking layers have [a read of this](https://en.wikipedia.org/wiki/Network_layer). The second line of our stanzas deal with layer 3. 
The second line is defined by a suffix of a defined interface (iface stands for <Interface_family>). Basically the iface eth0 creates a stanza called eth0 on an Ethernet device. iface wlan0 is for the wireless interface. iface ppp0 should create a point-to-point interface and so on. 

The next word ```inet``` defines different ways to acquire addresses like ```inet wvdial``` that will forward the configuration of this interface to wvdialconf script. ```inet``` or ```inet6``` will define the version of the IP protocol that will be used and the way this address will be configured (static, dhcp, scripts...).

Options on Ethernet interfaces:
```inet static``` – Defines a static IP address.
```inet manual``` – Does not define an IP address for an interface. Generally used by interfaces that are bridge or aggregation members, or have a VLAN device configured on them.
```inet dhcp``` – Acquire IP address through DHCP protocol.
```inet6 static``` – Defines a static IPv6 address.

So in our example, we have a few of these lines:
```iface lo inet loopback``` (interface loopback where the address is configured by the loopback)
```iface eth0 inet dhcp``` (interface ethernet where the address is configured by dhcp)
```iface wlan0 inet dhcp``` (interface wireless where the address is configured by dhcp)

The lo refers to the loopback network interface. According to stack overflow this "The loopback networking interface is a virtual network device implemented entirely in software. All traffic sent to it "loops back" and just targets services on your local machine." 
Sounds like we need this so lets keep it in there. 

Here are some very useful definitions of terms that I've taken from (this post)[http://unix.stackexchange.com/questions/128439/good-detailed-explanation-of-etc-network-interfaces-syntax]:

Common options inside an interface stanza:

```address``` – IP address for a static IP configured interface  
```netmask``` – netmask  
```gateway``` – The default gateway of a server. Be careful to use only one of this guy.  
```vlan-raw-device``` – On a VLAN interface, defines its "father".  
```bridge_ports``` – On a bridge interface, define its members.  
```down``` – Use the following command to down the interface instead of ifdown.  
```post-down``` – Actions taken right after the interface is down.  
```pre-up``` – Actions before the interface is up.  
```up``` – Use the following command to up the interface instead of ifup.  
```dns-nameservers``` – IP addresses of nameservers. Requires the resolvconf package. It’s a way to concentrate all the information in /etc/network/interfaces instead of using /etc/resolv.conf for DNS-related configurations. Do not edit the resolv.conf configuration file manually as it will be dynamically changed by programs in the system.  
```wpa-ssid``` – Wireless: Set a wireless WPA SSID.  
```wpa-psk``` – Wireless: Set a hexadecimal encoded PSK for your SSID.  


You can find more good examples of network configuration [here](https://wiki.debian.org/NetworkConfiguration).

## Extra tips and notes for troubleshooting
* Get the recommended antenna - there seems to be a whole world of trouble getting linux to read the drivers for other wifi units. It also means you have to go on all sorts of adventures trying to find the right XX to support it. I've never solved this problem and know lots of smart people who also have not, so enlighten me as to why this is such a pain or stick to the one mentioned.

## Linux Help
* [This is a fabulous presentation on Unix/Linux for us noobs.](https://docs.google.com/presentation/d/1TwPjjbmEnmWpIubbhDqdlkzG_B5ONhECBJyJfsR7Uag/edit#slide=id.g2f21ed86_0_16)
* [This really boring looking document](http://www.pathname.com/fhs/pub/fhs-2.3.pdf) is great for learning about file structure, so where the files are and where they should go. 

