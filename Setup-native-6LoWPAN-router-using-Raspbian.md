# Setup native 6LoWPAN router using Raspbian

## Objectives

In the following we assume that you already gone through initial setup of your Pi and enabled WPAN in the Linux Kernel. If unsure checkout our previous [guides](https://github.com/RIOT-Makers/wpan-raspbian/wiki/home) _before_ proceeding here.

* install router advertisement daemon `radvd`
* configure (and test) Raspbian as 6LoWPAN router

## Install requirements

In order to install latest version of `radvd` we first have to install some dependencies. Though they are likely already installed or available via the _apt repositories_ in raspbian, these version are quite old. So we have to install newer versions manually - its pretty easy, so no worries here!

### flex

Download, build and install a recent version of `flex` as follows (as before, everything goes into `opt`).

* first get latest flex release:
```
cd /opt/src
wget https://sourceforge.net/projects/flex/files/latest/download
tar xjf flex-2.6.0.tar.bz2
cd flex-2.6.0
./configure
```
* if `configure` succeeds without errors and all dependencies are matched, build and install:
```
make
sudo make install
```
* that's it, step 1 done!

### bison

Next on our list is a new version of `bison`, it depends on `flex` so make sure you successfully installed in the previous step!

* again we start by downloading and configuring the latest stable `bison` release:
```
cd /opt/src
wget http://ftp.gnu.org/gnu/bison/bison-3.0.tar.gz
### radvd

## Configure 6LR

