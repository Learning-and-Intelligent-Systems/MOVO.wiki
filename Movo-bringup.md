# Set up the movo_ws catkin workspace 

Download the lis custom `movo_ws` here and folllow the installation instructions:

[movo_ws](https://github.com/Learning-and-Intelligent-Systems/movo_ws)


------------
# Connect to the LIS router

Connect using wifi to `LIS` or `LIS_5G` network or connect directly via ethernet to the router.  


----------


# update your ~/.bashrc

Add the following lines to the end of your `.bashrc`:

```
usepr2(){
    echo "setting robot to pr2"
    export ROS_MASTER_URI=http://pr2mm1.csail.mit.edu:11311
    export ROBOT=pr2
    }

usesim(){
    echo "setting robot to simulator"
    export ROS_MASTER_URI=http://localhost:11311
    export ROBOT=sim
    }

usemovo(){
    echo "setting robot to simulator"
    export ROS_MASTER_URI=http://10.66.171.1:11311
    export ROBOT=MOVO
    }

```


Add the following to `/etc/hosts`:

```
10.66.171.1 MOVO2
10.66.171.2 MOVO1
```

With this you can type `usemovo` to connect with the robot or `usesim` to use gazebo on your local computer.


--------

# Turn on the movo

For extra information on turning on the robot look at the following movo resources:

*  [how to](https://github.com/Kinovarobotics/kinova-movo/wiki/2.-How-Tos)
*  [movo docs](https://kinovarobotics.github.io/kinova-movo/)




-------

# Test connection to the robot and log in

`ping 10.66.171.1`

If you have updated your `/etc/hosts` file you should be able to do:

`ping movo1`

or 
`ping movo2`.


If this didn't work ask ari for help.


### SSH into the robot

Connect to the robot using ssh.

First set up your ssh keys:

```
ssh-keygen -t rsa
ssh-copy-id movo@movo2
ssh-copy-id movo@movo1
ssh movo@movo2
```
You should now be able to connect to the movo without using the password.


------

# Launch movo bringup

Use `movostart` to launch the bringup scripts and `movostop` to stop the robot bringup scripts.  To look at errors you can use `movochk`.


You can also use

`roslaunch movo_bringup movo_system.launch`

 


### I turned on the robot but it didn't move through the startup procedure

I had this weird issue where the robot was not recalibrating and I got many error messages about the kinect bridge.

To fix this, I did:

1. ```movostop``` on movo1 and movo2
2. ```sudo pkill -9 python``` on movo1 and movo2
3. Wait about 10 seconds or so
3. Restarted movo-core with ```movostart``` on movo2


-----

# View robot information on your computer

On your personal computer do:

`roslaunch lis_movo_pkg view_robot.launch `

This should launch an rviz window that shows the robot in its current position.

----




