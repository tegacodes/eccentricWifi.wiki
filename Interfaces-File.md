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