### I turned on the robot but it didn't move through the startup procedure

I had this weird issue where the robot was not recalibrating and I got many error messages about the kinect bridge.

To fix this, I did:

1. ```movostop``` on movo1 and movo2
2. ```sudo pkill -9 python``` on movo1 and movo2
3. Restarted movo-core with ```movostart``` on movo2

-----------------



### After installing MOVO software on a new Ubuntu desktop, we could not reboot the computer. 

**Solution**: We followed [this link](https://askubuntu.com/questions/503704/ubuntu-14-04-cannot-start-after-upgrade) to reinstall ubuntu-desktop that eventually fixed this problem.

### Shakey does not support Wifi. 

**Solution**: We purchased [TP-Link Archer T9UH AC1900 High Gain Dual Band USB Wireless WiFi Network Adapter for PC](https://www.amazon.com/dp/B01GE9QS0G/ref=twister_B078HCN1YG?_encoding=UTF8&psc=1). Shakey is on Ubuntu 14.04.5, kernel 4.4.0-130-generic and it did not recognize the Wifi adapter automatically. A driver is needed for such an adapter and it is available [here](https://www.tp-link.com/en/download/Archer-T9UH_V1.html#Driver). After installing the driver, the Wifi adapter worked smoothly with MoVoWifi.

### catkin_make in movo_ws reports missing eigen3 package despite that libeigen3-dev was installed. 

**Solution**: first download package
`hg clone https://bitbucket.org/eigen/eigen/`, then follow this [link](https://askubuntu.com/questions/860207/how-to-install-eigen-3-3-in-ubuntu-14-04) to install it.

> You might encounter the following error during the make process: Could not find a package configuration file provided by "Eigen3" with any of the following names: Eigen3Config.cmake eigen3-config.cmake

> Make sure the FindEigen3.cmake file is in your cmake folder. The Eigen3 installer assumes the system uses cmake-2.8: sudo cp /usr/share/cmake-2.8/Modules/FindEigen3.cmake /usr/share/<cmake-your_version>/Modules/

### CMake error on opencv_xphoto. 
```CMake Error in movo_common/movo_third_party/iai_kinect2/kinect2_viewer/CMakeLists.txt:
    Imported target "opencv_xphoto" includes non-existent path
      "/usr/include/opencv-3.1.0-dev/opencv"
    in its INTERFACE_INCLUDE_DIRECTORIES.  Possible reasons include:
    * The path was deleted, renamed, or moved to another location.
    * An install or uninstall procedure did not complete successfully.
    * The installation package was faulty and references files it does not provide.
```    

**Solution**: 

`sudo ln -s /opt/ros/indigo/include/opencv-3.1.0-dev/ /usr/include/opencv-3.1.0-dev`

### During catkin_make at movo_ws, a warning of cuda 9.0 shows up and "make -j48 -l48" failed.

**Solution**: Uninstall Cuda 9.0 by something like 

`sudo apt-get remove cuda*`

and install Cuda 8.0 with the following code from [this link](https://devtalk.nvidia.com/default/topic/969319/cuda-setup-and-installation/ubuntu-14-04-cuda-8-driver-repo-does-not-support-pascal-/).
```
wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_8.0.44-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu1404_8.0.44-1_amd64.deb
sudo apt-get update
sudo apt-get install cuda
```
