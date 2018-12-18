# Raspberry pi
## Prerequisites
* Install raspbian in the raspberry pi
  * Download [rasbpian os stretch lite](https://www.raspberrypi.org/downloads/raspbian/) 
  * Use [etcher](https://www.balena.io/etcher/) for install raspbian in sd card
### Configure raspbian
#### Change options in raspi-config
`$ sudo raspi-config`

Select "Interfacing" options and enable:
* I2C
* SSH

Select "Update" for update OS 

## Environment 
### Install openbox
```
$ sudo apt-get install --no-install-recommends xserver-xorg x11-xserver-utils xinit openbox
```
### Install firefox and chromium (chromium will used only for the tests) 
```
$ sudo apt-get install firefox chromium-browser
```
### Install supervisor
```
$ sudo apt install supervisor
```
### Install python 3 
```
$ sudo apt install python3.5

```
