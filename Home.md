# This is the xpcockpit Project 
## by Reto Stockli, supported by Hans Jansen

### Overview

XPCockpit enables you to connect custom hardware to X-Plane by use of a C library which allows to subscribe to X-Plane datarefs and commands. The currently supported hardware encompasses most OpenCockpits cards and Leo Bodnar's BU0836X/A cards, Teensy 4.1, Raspberry Pi and also SISMO Solutions Ethernet cards. The project also includes a glass cockpit software which is a further development of the OpenGC project for Boeing 737 and Airbus 320. The project also includes code to do warping and blending for multi-projector setups on curved screens.

My actual Boeing 737 Cockpit is documented on my [homepage](https://bluemarble.ch/wordpress/category/flight-simulation/) and you will find geeky notes [here in this Wiki as well](https://github.com/retostockli/xpcockpit/wiki/B737-Flight-Simulator-Notes-and-Know-How).

### The project consists of many components
1. xpserver: the plugin to X-Plane which handles dataref/command I/O via TCP/IP
1. xpclient: a sample client software to show how to subscribe and use datarefs
1. xpusb: the actual client which interacts with OpenCockpits
1. xpsismo: support for sismo solutions ethernet-based cards
1. xpopengc: the glass cockpit software client that simulates B737/A320 Gauges
1. xpteensy: the teensy 4.1 client
1. xppi: the Raspberry Pi client
1. xpleo: the Leo Bodnar Joystick controller client
1. warpblend: the projector warp & blend software

### The project is aimed at the following crowd:
* X-Plane users working on Linux or OSX. Windows works, but needs some help from a windows programmer
* People who want to build their own home cockpits
* People with some programming exercise
* Friends of good wine and cheese

### Schematic

![](https://bluemarble.ch/wordpress/wp-content/uploads/2020/01/xpcockpit_schematic-1024x791.png)


### Requirements
* Linux or OSX (Tested on Ubuntu 18.04, not been tested since 2016 on OSX) and Windows through minGW
* c/c++ compiler like gcc
* autoconf / automake
* one of the OpenCockpits or Leo Bodnar's Cards and SISMO Solutions Ethernet Cards
* X-Plane on Linux or OSX
* some C programming experience (entry level)
* some time and fun and wine and cheese

### Wanted
Window Developer and Home Cockpit Builder who would be willing to adapt our code to Windows!

### Status
Supported X-Plane Features:
* Linux, Mac and Windows
* X-Plane 11 and 12
* all datarefs
* all commands
* all native X-Plane data types
* TCP/IP-based dataref I/O btw X-Plane and clients
* Only subscribed and changed datarefs are sent (low network overhead)
* UDP-driven WXR data to the navigation display of xpopengc
* Automatic re-connect after X-Plane restart or client restart
* support for the full ZIBO Mod (and outdated support for x737) and can be modded for any aircraft

Supported Hardware
* OpenCockpits USB Expansion Card with up to 4 master cards
* OpenCockpits USB Keys
* OpenCockpits USB Servos
* OpenCockpits USB DCMotors Plus
* OpenCockpits USB Analog Axes
* Leo Bodnar BU0836X/A
* SISMO Solutions SC-MB Cards through Ethernet
* Teensy 4.1 microcontroller via Ethernet
* Raspberry Pi microcomputer via Ethernet

### Example Imagery
![](https://bluemarble.ch/wordpress/wp-content/uploads/2018/07/IMG_20180406_131338.jpg)
![](https://bluemarble.ch/wordpress/wp-content/uploads/2017/12/IMG_0002-300x225.jpg)
![](https://bluemarble.ch/wordpress/wp-content/uploads/2017/12/IMG_20171209_130619-300x225.jpg)

Examples and more pictures of the cockpit building process can be found on [My Website](http://www.bluemarble.ch)