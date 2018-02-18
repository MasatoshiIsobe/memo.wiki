# Intall Ros Kinetic on Ubuntu MATE on RaspberryPi3

## Referenced URLs:
* https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/
* https://ubuntu-mate.org/raspberry-pi/

## How to

1. Download Ubuntu MATE image

* https://ubuntu-mate.org/raspberry-pi/

2. Install tools

### Graphical User Interface
* sudo apt-get install gnome-disk-utility

### Character-based User Interface
* sudo apt-get install gddrescue xz-utils

3. Extract and write image into a microSD by gnome-disk-utility

### Graphical User Interface (Did not work...)
* Choose drive to be restored.
* "Restore Disk Image" from barger menu.
* Select disk image to be restored.

### Character-based User Interface
* unxz ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz
* sudo ddrescue -D --force ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img /dev/sdx

4. Boot RaspberryPi with Ubuntu MATE



