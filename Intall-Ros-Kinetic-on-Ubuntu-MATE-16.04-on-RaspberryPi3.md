# Intall Ros Kinetic on Ubuntu MATE 16.04 on RaspberryPi3

## Referenced URLs:
* https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/
* https://ubuntu-mate.org/raspberry-pi/

## Install and configure Ubuntu MATE 16.04

1. Download Ubuntu MATE image  
https://ubuntu-mate.org/raspberry-pi/


2. Install tools  
```
sudo apt-get install gddrescue xz-utils
```

3. Extract and write image into a microSD by gnome-disk-utility  
```
$ unxz ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz
$ sudo ddrescue -D --force ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img /dev/sdx
```

4. Boot RaspberryPi with Ubuntu MATE

5. Setup Ubuntu MATE
```
$ sudo apt update
$ sudo apt upgrade
$ dpkg-reconfigure keyboard-configuration
$ sudo apt-get install ibus-mozc
```

## Install ROS Kinetic (armhf)

