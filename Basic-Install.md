# Initial installation and configuration
------------------------------------------------------------------------------------------------------------------------

## Raspberry PI operating system
I'm using Raspbian (stretch NOT compatible? needs testing) as it have full support for Raspberry PI, simple package manager and it's pretty stable I'm using this; http://downloads.raspberrypi.org/raspbian/images/raspbian-2017-07-05/ (needs alsamixer)

```
sudo passwd root
```
 (here because I'm lazy, copy pasta ftw)

```
sudo raspi-config 
```
( Interfacing Options) enable ssh

## Required packages and software

```
sudo apt-get update
sudo apt-get upgrade
sudo reboot
```

### WXToIMG for ARM

```
sudo apt-get install predict python-setuptools ntp cmake libusb-1.0 git sox at nginx
```

------------------------------------------------------------------------------------------------------------------------

## Install rtl_sdr

```
sudo vi /etc/modprobe.d/rtlsdr.conf
```

copy:

```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
blacklist rtl2830
```

esc Shift-z-z

------------------------------------------------------------------------------------------------------------------------

clone rlt-sdr git repo:

```
cd /tmp/
git clone https://github.com/osmocom/rtl-sdr
cd rtl-sdr/
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON
make
sudo make install
sudo ldconfig
cd /tmp/
sudo cp ./rtl-sdr/rtl-sdr.rules /etc/udev/rules.d/
```

------------------------------------------------------------------------------------------------------------------------

## Install WXToIMG

```
cd ~
wget https://wxtoimgrestored.xyz/beta/wxtoimg-armhf-2.11.2-beta.deb
sudo dpkg -i wxtoimg-armhf-2.11.2-beta.deb
```

------------------------------------------------------------------------------------------------------------------------

> REBOOT DEVICE! (changes need to take effect)

```
rtl_test
```

confirm radio is working.

------------------------------------------------------------------------------------------------------------------------

set ground position in predict; https://gps-coordinates.org/ (need North and west, enter the non decimal version as it is too stupid to accept negatives)

```
predict
```

### wxtoimg must be run once;

```
wxtoimg
```

exit, now run

```
xwxtoimg
```

set ground position in predict; https://gps-coordinates.org/ (need North and east)
mess with xwxtoimg settings. remind users to update and enter product code.

2018 Professional Edition Upgrade Key
Given that the original dev seems to have wanted to make the full version available to everyone before disappearing, I'm putting a valid license key/info here - if someone wants this removed, feel free to get in touch and I'll take it down. 

```
Full Name: Kevin Schuchmann
Email Address: your email address 
Upgrade Key: CGHZ-PP9G-EAJZ-AWKK-NDNX
```

make the directories

```
cd ~
mkdir weather
cd weather
mkdir predict
cd predict
```

### install Twython
Twitter upload

```
sudo pip install -U pip 
```
(this will uninstall pip and replace it with a version that works).

```
sudo pip install twython
```

--------------------------------------------------------------------------------------------------------------
## scripts
--------------------------------------------------------------------------------------------------------------


I need to do more testing from this part forward :) 