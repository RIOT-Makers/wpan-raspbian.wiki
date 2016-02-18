# Create a generic Raspbian image with 6LoWPAN support

##1.  Objectives

This guide shows how to create a modified Raspbian Image that supports 6LoWPAN and runs on any variant of the Raspberry Pi, namely B, B+, and 2B. Step-by-step we will do the following:

* prepare an initial Raspbian image for any Raspberry Pi
* configure and build Linux Kernels for Pi B,B+, and 2B
* install these WPAN capable Kernels into Raspbian
* install WPAN tools and configure 6LoWPAN devices

##2 Prepare Raspbian Image

###2.1 Get and install Raspbian
* First, we need the latest Raspbian Image, downlowd [here](https://www.raspberrypi.org/downloads/raspbian/)
* there are 2 variants, namely _Raspbian Jessie_ and _Raspbian Jessie Lite_, choose wisely:
  * if your Pi will be a server and a shell is all you need, go for the _lite_ version
  * if you need a full fledged desktop GUI, e.g. with web browser, take standard Raspian
* under the hood they are basically the same, no worries here!
* Second, we need to write the Image to a SDcard, OS specific guides are available [here](https://www.raspberrypi.org/documentation/installation/installing-images/)
* for the impatient, it boils down to this:
```
# OSX, use diskutil to find right disk
sudo dd if=<path/to/raspbian.img> of=/dev/rdisk<N> bs=1m
# Linux, check 'ls /dev' for any new '/dev/sdX' 
sudo dd if=<path/to/raspbian.img> of=/dev/sdX bs=4M 
```

* but a take a look at the guides!

###2.2 Preconfigure Raspbian

* plug the SDcard into your Pi and boot
  * login into the Pi with _user_ `pi` and password `raspberry`
  * desktop GUI should login automatically
  * _Note_: standard keyboard layout is _english_ so beware `y` and `z`!
* first some initial configurations, run `sudo rasps-config` (open terminal in desktop GUI), and:
  * expand filesystem
  * change default password
  * fix keyboard layout, locals and timezone
  *  if you need [help](https://www.raspberrypi.org/documentation/configuration/raspi-config.md)
* reboot and login again to resize root filesystem
* if you have Internet connectivity, update Raspbian 
```
sudo apt-get update && sudo apt-get upgrade
```
* done, you may proceed ...

##3 Enable support for IEEE 802.15.4/LoWPAN devices

###3.1 requirements

* install device tree compiler `dtc`:
```
sudo apt install device-tree-compiler
```

###3.2 transceiver specific device tree overlays 

**openlabs (AT86RF233)**

* create file `at86rf233-overlay.dts`
```
/dts-v1/;
/plugin/;

/* Overlay for Atmel AT86RF233 IEEE 802.15.4 WPAN transceiver on spi0.0 */

/ {
	compatible = "brcm,bcm2835", "brcm,bcm2836", "brcm,bcm2708", "brcm,bcm2709";

	fragment@0 {
		target = <&spi0>;
		__overlay__ {
			#address-cells = <1>;
			#size-cells = <0>;

			status = "okay";

			spidev@0{
				status = "disabled";
			};

			lowpan0: at86rf233@0 {
				compatible = "atmel,at86rf233";
				reg = <0>;
				interrupt-parent = <&gpio>;
				interrupts = <23 4>; /* active high */
				reset-gpio = <&gpio 24 1>;
				sleep-gpio = <&gpio 25 1>;
				spi-max-frequency = <3000000>;
				xtal-trim = /bits/ 8 <0xf>;
			};
		};
	};

	fragment@1 {
		target = <&gpio>;
		__overlay__ {
			lowpan0_pins: lowpan0_pins {
				brcm,pins = <23 24 25>;
				brcm,function = <0 1 1>; /* in out out */
			};
		};
	};

	__overrides__ {
		interrupt = <&lowpan0>, "interrupts:0",
			<&lowpan0_pins>, "brcm,pins:0";
		reset     = <&lowpan0>, "reset-gpio:4",
			<&lowpan0_pins>, "brcm,pins:4";
		sleep     = <&lowpan0>, "sleep-gpio:4",
			<&lowpan0_pins>, "brcm,pins:8";
		speed     = <&lowpan0>, "spi-max-frequency:0";
		trim      = <&lowpan0>, "xtal-trim.0";
	};
};
```
* this is a modified version of the [original overlay](https://github.com/raspberrypi/linux/blob/rpi-4.5.y/arch/arm/boot/dts/overlays/at86rf233-overlay.dts), it simply changes the _spi-max-frequency_ from 6MHz to 3MHz
* compile _dst_ file and copy _dtb_ to `/boot/overlays`
```
dtc -@ -O dtb -o at86rf233-overlay.dtb at86rf233-overlay.dts
sudo cp /boot/overlays/at86rf233-overlay.dtb /boot/overlays/at86rf233-overlay.dtb.org
sudo cp at86rf233-overlay.dtb /boot/overlays/.
```
* plug openlabs transceiver onto pinout interface of Raspberry Pi: TODO include image

**microchip (MRF24J40MA)**

* create file `mrf24j40-overlay.dts`
```
/dts-v1/;
/plugin/;

/ {
        compatible = "bcrm,bcm2835", "bcrm,bcm2836", "bcrm,bcm2708", "bcrm,bcm2709";

        fragment@0 {
                target = <&spi0>;
                __overlay__ {
                        #address-cells = <1>;
                        #size-cells = <0>;
                        status = "okay";

                        mrf24j40@0 {
                                compatible = "mrf24j40";
                                reg = <0>;
                                interrupts = <23 8>;
                                interrupt-parent = <&gpio>;
                                spi-max-frequency = <5000000>;
                        };

                        spidev@0 {
                                status = "disabled";
                        };

                        spidev@1 {
                                status = "disabled";
                        };
                };
        };
};
```
* compile _dst_ file and copy to `/boot/overlays`
```
dtc -@ -O dtb -o mrf24j40-overlay.dtb mrf24j40-overlay.dts
sudo cp mrf24j40-overlay.dtb /boot/overlays/.
```
* plug microchip transceiver onto pinout interface of Raspberry Pi: TODO include image

###3.3 enable transceiver

* to enable either one of the transceivers add/uncomment line in `/boot/config.txt`
```
dtoverlay=openlabs_at86rf233
```
* or
```
dtoverlay=microchip_mrf24j40
```
* and reboot, afterwards you should be able to configure a lowpan device using tools see below
* to check run `ifconfig -a`, you should see a `wpan0` device if successful

##4 New Linux Kernels for the Pi

As the Pi has not the fastest CPU we opt for _cross compiling_ a new Linux kernel; so unplug the Pi, eject the SD card and put it into a card reader of a more powerful machine.

###4.1 Download sources

* create a base directory and change owner to your user:
```
sudo mkdir -p /opt/src/rpi_wpan
sudo chown <your-username> /opt/src/rpi_wpan
cd /opt/src/rpi_wpan
```

* clone Raspberry Pi Linux-Kernel version 4.5 from Github:
```
git clone --depth 1 https://github.com/raspberrypi/linux.git \
    --branch rpi-4.5.y --single-branch linux-rpi
```

* we don't want to mix things between Pi B,B+ and Pi 2B, so just do it again
```
git clone --depth 1 https://github.com/raspberrypi/linux.git \
    --branch rpi-4.5.y --single-branch linux-rpi2
```

* we also need latest firmware files
```
git clone --depth 1 https://github.com/raspberrypi/firmware.git \
    --branch next --single-branch firmware
```

* and finally the build tools with the right arm gcc compiler:
```
git clone https://github.com/raspberrypi/tools.git
```

* now we should have 4 directories under `/opt/src/rpi_wpan` namely `firmware`, `linux-rpi`, `linux-rpi2`, and `tools`
* _Note_: to clone a single branch you need `git` with version > 1.7 (check with `git --version`)

###4.2 Configure the Kernel 

#### steps for Raspi B and B+

* change directory to `/opt/src/raspi-wpan/linux-rpi`
* initials Kernel configuration with:
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2835_defconfig
```

#### steps specific to Raspi 2B
* change directory to `/opt/src/raspi-wpan/linux-rpi2`
* initials Kernel configuration with:
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2709_defconfig
```

#### Kernel menuconfig (all Pi variants)

With the previous steps we configured the SPI for the Atmel IEEE 802.15.4 transceiver, now we have add Kernel support for IEEE 802.15.4 and 6LoWPAN.

* run Kernel configuration with
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig
```

* enable general support for 802.15.4 and 6LoWPAN, goto:
```
Networking support
  --> Networking options
    --> IEEE Std 802.15.4 Low-Rate Wireless Personal Area Networks support
```
* check all boxes (submenu too) and set them to `<M>` to build the required Kernel module
* go back to top menu using `<EXIT>` in the bottom menu
* next we add the network driver support, i.e., for the Atmel transceiver; goto:
```
Device Drivers
  --> Network device support
    --> IEEE 802.15.4 drivers
```
* again check all boxes with `<M>`, submenus too and go back to the top menu
* finally we set some boot options, goto:
```
Boot options
  --> () Default kernel command string
```
* in the popup box enter:
```
console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait
```
* go back to the top menu again and exit, saving the configuration with `<OK>``
* do this for both Pi configurations

###4.3 build Kernel and modules (all Pi variants)

* compile the modified Linux Kernels by running the following commands in both directories:
```
CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm make zImage modules dtbs -j4
```
* you can modify parameter `-j` to match number of cpu cores of your system: the more, the better

###4.4 release the Kraken ... aehm Kernels

* plug the SD-card with the prepared Raspbian Image into a card reader of your Linux system
  * likely your system will automount the `boot` and `root` partition somewhere, check where
  * if not, create 2 directories as mount points and mount the partitions, look for new devices named `/dev/sdX{1,2}` likely the one with the highest number, and run:
  ```
  sudo mkdir -p /tmp/mnt/boot
  sudo mkdir -p /tmp/mnt/root
  sudo mount /dev/sdX1 /tmp/mnt/boot
  sudo mount /dev/sdX2 /tmp/mnt/root
  ```
* first we deploy the Kernel for Pi B and B+
```
cd /opt/src/rpi_wpan/linux-rpi
sudo cp arch/arm/boot/dts/*.dtb <path/to/boot-mount>/
sudo cp arch/arm/boot/dts/overlays/*.dtb* <path/to/boot-mount>/overlays
sudo scripts/mkknlimg arch/arm/boot/zImage <path/to/boot-mount>/kernel.img
```
* next install the Kernel modules to the _root_ partition (_not_ boot!):
```
sudo CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm \
  INSTALL_MOD_PATH=<path/to/root-mount> make modules_install
```
* now, we copy the Kernel for Pi 2B:
```
cd /opt/src/rpi_wpan/linux-rpi2
sudo cp arch/arm/boot/dts/*.dtb <path/to/boot-mount>/
sudo cp arch/arm/boot/dts/overlays/*.dtb* <path/to/boot-mount>/overlays
sudo scripts/mkknlimg arch/arm/boot/zImage <path/to/boot-mount>/kernel7.img
```
* _Note_: the Kernel image name is `kernel7.img`!
* next install the Kernel modules again for Pi 2B to the _root_ partition (_not_ boot!):
```
sudo CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm \
  INSTALL_MOD_PATH=<path/to/root-mount> make modules_install
```
* finally we copy the new firmware files to the `root` partition:
```
cd ..
cd /opt/src/rpi_wpan/firmware
sudo rm -rf <path/to/root-mount>/opt/vc
sudo cp -r hardfp/opt/* <path/to/root-mount>/opt
```
* that's it, now unmount both partitions an eject the Raspbian SD-card

###4.5 Cutting edge Kernels

If you want to have (or need) an even newer Linux kernel with the latest 6LoWPAN development state, you have to compile from the `bluetooth-next` Kernel branch. There are already some guides to help you out on that, so we don't want to rewrite this here again. Check the following links, they should get you started:

* for the MRF24J40 transceiver look [here](https://bergzand.net/6lowpan-on-linux-with-raspberry-pis.html)
* and for the openlabs AT86RF233 transceiver [here](http://openlabs.co/blog/archives/1-6LoWPAN-kernel-on-a-Raspberry-Pi)
* also look at the website of the bluetooth-next development [link](http://wpan.cakelab.org)

The drawback with these approaches is, that you likely loose _device tree overlay_ support which the Raspbian bootloader provides. Thus, you have to use _uboot_ and modify and compile full device tree files - no dynamic overlays on boot anymore :(

##5 Install WPAN tools and configure 6LoWPAN devices 

* fire up you Raspberry Pi with the new kernel and login as user `pi` or open a terminal
* clone _wpan-tools_ from Github, we'll put everything into `/opt/src`, todo so:
```
sudo mkdir /opt/src
sudo chown pi /opt/src
cd /opt/src
git clone https://github.com/linux-wpan/wpan-tools 
```
* install some dependencies and packages, _before_ building the span-tools:
```
sudo apt install dh-autoreconf libnl-3-dev libnl-genl-3-dev
```
* next configure 
```
cd /opt/src/wpan-tools
./autogen.sh
./configure CFLAGS='-g -O0' --prefix=/usr --sysconfdir=/etc --libdir=/usr/lib
```
* and afterwards build and install them
```
make
sudo make install
```
* if everything worked fine, run a test command:
```
iwpan list
```
* if any LoWPAN devices are present, they should be listed
* if you haven't attached a device yet, the tool will print nothing - as long as no error occurs, that's fine

* Well done, we are through with the basic steps - however, there is [more](https://github.com/RIOT-Makers/wpan-raspbian/wiki/Spice-up-Raspbian-for-the-IoT)

## Acknowledgments

This guide borrows from and builds upon an older howto, see [here](https://github.com/RIOT-OS/RIOT/wiki/How-to-install-6LoWPAN-Linux-Kernel-on-Raspberry-Pi)