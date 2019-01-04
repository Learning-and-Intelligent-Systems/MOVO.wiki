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

# etc/network/interfaces

<code>
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
  address 10.66.171.1
  netmask 255.255.255.0
  gateway 10.66.171.10

auto wlan0
iface wlan0 inet dhcp
  wpa-ssid "ROUTER-SSID"
  wpa-psk "ROUTER-PASSWORD"

</code>




