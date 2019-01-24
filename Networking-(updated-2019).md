## Changes overview

**TLDR:  We set up a private router in the robot room. The robot is connected via ethernet and internal wifi to the router.  We removed the pseudo-router from the robot (virtual bridge and dchcp server)**

Main reason for changing the set up:  the robot was connected to the world wide web using a wifi-usb adapter and our private router. This method was clunky and too slow for perception on a gpu server. We also did not have a static ip for the robot to easily connect with the lab computers.  

Pros for the new solution:  
*  Networking challenges offloaded to an actual router
*  System is simpler and faster

Cons
*  Need to change bring-up scripts to stop looking for virtual bridge br0
*  Require router to be located in room with robot.  The robot is now less mobile.

-----------------------------------------------------

##  Router Configuration

We have a router set up in our lab.  We configured the router to assign static IPs to movo1 and movo2 that are consistent with the movo's original IP addresses.

1. LAN Configuration
  *  IP Address:  10.66.171.10
  *  Subnet Mask:  255.255.255.0
  *  DHCP: On

2. DHCP Server
  * IP Address pool:  10.66.171.105 - 10.66.171.199
  * Default gateway: 10.66.171.10

3.  Address reservation
  * 10.66.171.2 movo1 (ethernet mac address)
  * 10.66.171.1 movo2 (ethernet mac address)
  * 10.66.171.102 movo1 (wifi mac address)
  * 10.66.171.101 movo2 (wifi mac address)

4. NAT Forwarding Virtual server
  * Router port 22 forwarding to 10.66.171.1 and set up with an static ip address for easy log-in from desktop computers in the lab.

------------------------------------------------

## Removing the pseudo-router and telling the robot to use the new router

The robot is currently configured to broadcast a wireless network rather than connect to one.  I removed this feature and set the robot to connect to the room router.


I logged onto movo2 using using a mouse, keyboard, and monitor plugged into the back of the machine.  Then, I modified the network by editing the network interfaces file for both movo1 and movo2.  By modifying the network interfaces file, I was able to reset them to have their ip's set by the router's dhcp server. Originally I did option 1 listed below, but settled upon option 2 so that the robots could communicate when not connected to the router.

### /etc/network/interfaces
```
auto lo
iface lo inet loopback

#OPTION 1: automatically set ip from server 
auto eth0
allow-hotplug eth0
iface eth0 inet dhcp


#OPTION 2: Set IP directly
auto eth0
iface eth0 inet static
  address 10.66.171.1
  netmask 255.255.255.0
  gateway 10.66.171.10

auto wlan0
iface wlan0 inet dhcp
  wpa-ssid "ROUTER-SSID"
  wpa-psk "ROUTER-PASSWORD"
```

Note: the first time I did this, I was lost movo1 because its address was automatically set by the router.  To recover movo1's IP, I had to log into my router and look at what devices were connected to it.  Oops!  In retrospect, I should have logged the mac addresses first - then told the router which IP addresses to assign them to. :)


I don't recall the exact order of these operations, but I modified the network interfaces file, removed the bridge, and then removed the dhcp-server.  The following shows how to remove the bridge and dhcp-server.


First, I removed the the bridge:

```
sudo ifdown br0
sudo brctl delbr br0
```

Then remove the dhcp-server:

```
 apt-get remove isc-dhcp-server
```

-------------------------


### Some lingering weirdness

> So movo1 has some program called rfkill that sets a software block for using wlan0.  You can see it is blocked by running
> ```sudo rfkill list all ```

> You can also unblock it with:
> ``` sudo rfkill unblock all```

It looks like the network manager was disabling the wifi.  To fix this, I used `nmcli nm wifi on ` to enable the wifi.  I added this to the bootup script `/etc/rc.local` to always enable the wifi.  

On movo2, I was having trouble automatically connecting to the wifi so I ended removing the network manager and wpasupplicant:

```
sudo apt-get remove wpasupplicant
sudo apt-get remove network-manager
``` 

-----

# Modifications to movo bringup

 There is a networking bash script that is run that checks for the bridge located at ```kinova-movo/movo_network/movo_network_config.bash```.

I modified ```export ROBOT_NETWORK=br0``` to ```export ROBOT_NETWORK=eth0```.


This change does not propogate to the ```movo-core``` service!   To fix the ```movo-core``` service, you have to reinstall movo-core.  Prior to doing that, resource your ```.bashrc``` file and make sure there is no "device br0 not found" error.  Then, use the following to update the movo-core service.


In ```kinova-movo/movo_robot/movo_bringup/scripts/``` there is an ```uninstall_movo_core``` and ```install_movo_core``` script.  

First, uninstall movo-core:
```./uninstall_movo_core```

Then install movo-core:
```install_movo_core```.

--------


### Using wifi for internet access and ethernet for robot only stuff
I added to the rc.local init scripts in `/etc/rc.local` to 

1.  Use eth0 to only access 10.66.171.{1,2,5,8,9,15,16} 
2.  Use wlan0 for everything else

Movo1 and movo2 have different ip address, thus the rc scripts are slightly different.  You can find their init scripts here:

* [rc.local.movo1](https://github.com/Learning-and-Intelligent-Systems/MOVO/blob/master/system_admin/rc.local.movo1)
* [rc.local.movo2](https://github.com/Learning-and-Intelligent-Systems/MOVO/blob/master/system_admin/rc.local.movo2)

I also created some helper scripts to reset the networking to use the [ethernet](https://github.com/Learning-and-Intelligent-Systems/MOVO/blob/master/system_admin/use_ethernet) or just use [wifi](https://github.com/Learning-and-Intelligent-Systems/MOVO/blob/master/system_admin/use_wifi).


----------
### Kinect2 Speed via ethernet

With a desktop computer connected to the router and the robot still physically connected to the router I tested the speed I received messages from the kinect 2. I am getting around 30hz for the SD image and 15 hz for the SD point cloud data from the kinect2. See rostopic hz messages below:

```
ari@ariadne:~$ rostopic hz /kinect2/sd/image_color_rect
subscribed to [/kinect2/sd/image_color_rect]
average rate: 28.559
	min: 0.027s max: 0.061s std dev: 0.00700s window: 19
average rate: 29.373
	min: 0.027s max: 0.061s std dev: 0.00470s window: 49
average rate: 29.644
	min: 0.027s max: 0.061s std dev: 0.00406s window: 79
average rate: 29.728
	min: 0.027s max: 0.061s std dev: 0.00362s window: 109


ari@ariadne:~$ 
ari@ariadne:~$ rostopic hz /kinect2/sd/points
subscribed to [/kinect2/sd/points]
average rate: 16.421
	min: 0.059s max: 0.063s std dev: 0.00139s window: 6
average rate: 16.675
	min: 0.058s max: 0.063s std dev: 0.00117s window: 23
average rate: 16.679
	min: 0.058s max: 0.063s std dev: 0.00114s window: 39
average rate: 16.680
	min: 0.058s max: 0.063s std dev: 0.00109s window: 56
```


-----

### Kinect2 Speed via wifi

With a desktop computer connected to the router and the robot connected to the router over 5G wifi, I got around 30hz for the SD image and 6 hz for the SD point cloud data from the kinect2. See rostopic hz messages below:

```
ari@ariadne:~$ rostopic hz /kinect2/sd/points
subscribed to [/kinect2/sd/points]
average rate: 6.022
    min: 0.151s max: 0.191s std dev: 0.01265s window: 7
average rate: 6.454
    min: 0.139s max: 0.191s std dev: 0.01424s window: 14
average rate: 6.481
    min: 0.139s max: 0.191s std dev: 0.01190s window: 21
average rate: 6.543
    min: 0.139s max: 0.191s std dev: 0.01086s window: 27

ari@ariadne:~$
ari@ariadne:~$ rostopic hz /kinect2/sd/image_color_rect/compressed
subscribed to [/kinect2/sd/image_color_rect/compressed]
average rate: 29.344
    min: 0.026s max: 0.044s std dev: 0.00483s window: 17
average rate: 30.019
    min: 0.016s max: 0.044s std dev: 0.00497s window: 47
average rate: 29.972
    min: 0.016s max: 0.045s std dev: 0.00469s window: 77

```

-----

### What I tried to do, but it failed

Initially I set up movo1 and movo2 to receive a static IP from our building.  This is the way our pr2 is configured.    This worked - in the sense that I could ssh into the separate machines fine.  What doesn't work is that the peripherals (lidars, vector, and arms) are set to communicate on some 10.66.171.* ip number.  I do not know how to reconfigure them to use a different ip address so I could not go further in this route. 

-------



Acknowledgements:
Thanks for the hacking support and company Ilia! @ http://ilia.hackartscience.com/

