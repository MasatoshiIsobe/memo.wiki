# Intall Ros Kinetic on Ubuntu MATE on RaspberryPi3

Referenced URLs:
* https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/
* https://ubuntu-mate.org/raspberry-pi/

1. Download Ubuntu MATE image

* https://ubuntu-mate.org/raspberry-pi/

2. Install tools

* sudo apt-get install gnome-disk-utility

* sudo apt-get install gddrescue xz-utils
* unxz ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz
* sudo ddrescue -D --force ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img /dev/sdx

3. Extract and write image into a microSD by gnome-disk-utility

* Choose drive to be restored.
* "Restore Disk Image" from barger menu.
* Select disk image to be restored.

4. Boot RaspberryPi with Ubuntu MATE



