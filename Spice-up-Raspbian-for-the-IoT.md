# Spice up Raspbian for the IoT

## Overview

## Install useful tools and packages

* useful tools when using the terminal
```
sudo apt install vim screen htop cmake
```
* some Python add ons 
```
sudo apt install virtualenv
```

## Systemd lowpan

* first clone this repository
```
sudo mkdir -p /opt/src
sudo chown pi /opt/src
cd /opt/src
git clone https://github.com/riot-makers/wpan-raspbian
cd wpan-raspbian
```
* next copy some helper (shell) scripts to a well-known location:
```
sudo cp -r usr/local/sbin /usr/local/sbin/.
sudo chmod +x /usr/local/sbin/*
```
* afterwards copy files for _systemd_ integration
```
sudo cp etc/default/lowpan
sudo cp etc/systemd/system/lowpan.service /etc/systemd/system/.
```
* modify _channel_ and _pan id_ in `/etc/default/lowpan` as needed
* and finally activate the low pan autostart in systemd
```
sudo systemctl enable lowpan.service
```
* you can check if everything works as expected by running
```
sudo systemctl start lowpan.service
ifconfig
# ^^^^ you should see a lowpan0 device, and wpan0
sudo systemctl stop low pan.service
ifconfig
# ^^^^ lowpan0 device should be gone, only wpan0 
```

## Install libcoap

* clone _libcoap_ from Github
```
$ cd /opt/src
$ git clone https://github.com/obgm/libcoap.git
```
* configure and build
```
$ cd /opt/src/libcoap
$ ./autogen.sh
$ ./configure --disable-documentation
$ make
$ sudo make install
```