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

Then there are many things to set up.  
1) Interfaces file    
2) Setup DHCP Server   
3) Setup static wlan0 IP address (if you haven't already)  
4) Configure Access Point  
5) Configure Network Address Translation  
6) Check and fix hostapd  
7) Connect and check  

## Update your software
```sudo apt-get update```
```sudo apt-get install hostapd isc-dhcp-server ```

## The Interfaces File
The interfaces file is located in /etc/networks/interfaces and to open it you should enter:
```
sudo nano /etc/network/interfaces
```
If you get a blank file, check your path as you've probably screwed up the spelling. You should expect some text in this file.
The etc folder in linux is where host-specific system configuration files are stored. In this folder is networks where static information about network names is stored. 

As you may have guessed, the interface file is where all the info is stored on how our Pi can connect to the outside world for eg. via a wireless connection (wlan0), via ethernet (eth0), via something called a bridge (br0) etc. The pi will configure these interfaces up depending on what is in this file (among other things).

If you have set up your wireless network connection, your interfaces file will look like this with your own wifi network name and password:
![](https://github.com/tegacodes/eccentricWifi/blob/master/assets/interfaces1.png)

For what this all means? [Go here.](https://github.com/tegacodes/eccentricWifi/wiki/Interfaces-File)






## Extra tips and notes for troubleshooting
* Get the recommended antenna - there seems to be a whole world of trouble getting linux to read the drivers for other wifi units. It also means you have to go on all sorts of adventures trying to find the right XX to support it. I've never solved this problem and know lots of smart people who also have not, so enlighten me as to why this is such a pain or stick to the one mentioned.

## Linux Help
* [This is a fabulous presentation on Unix/Linux for us noobs.](https://docs.google.com/presentation/d/1TwPjjbmEnmWpIubbhDqdlkzG_B5ONhECBJyJfsR7Uag/edit#slide=id.g2f21ed86_0_16)
* [This really boring looking document](http://www.pathname.com/fhs/pub/fhs-2.3.pdf) is great for learning about file structure, so where the files are and where they should go. 

