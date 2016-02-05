# Spice up Raspbian for the IoT

## Overview

## Install useful tools and packages

* useful tools when using the terminal
```
sudo apt install vim screen htop
```

* basic C/C++ build environment
```
sudo apt install build-essential cmake dh-autoreconf automake
```

## Auto-init lowpan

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

## Python packages