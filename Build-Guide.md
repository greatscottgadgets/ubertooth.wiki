Release 2015-10-R1
==================

Prerequisites
-------------
There are some prerequisites that need to be installed before building libbtbb and the Ubertooth tools.  Many of these are available from your operating system's package repositories, for example:

**Debian / Ubuntu**
```
sudo apt-get install cmake libusb-1.0-0-dev make gcc g++ libbluetooth-dev \
pkg-config libpcap-dev python-numpy python-pyside python-qt4
```
**Fedora / Red Hat**
```
su -c "yum install libusb1-devel make gcc wget tar libbluetooth-devel"
```
**Mac OS X** users can use either MacPorts or Homebrew to install the required packages:
```
sudo port install libusb wget cmake python27 py27-numpy py27-pyside
or
brew install libusb wget cmake pkg-config homebrew/dupes/libpcap
```

libbtbb
-------
Next the Bluetooth baseband library (libbtbb) needs to be built for the Ubertooth tools to decode Bluetooth packets:
```
wget https://github.com/greatscottgadgets/libbtbb/archive/2015-10-R1.tar.gz -O libbtbb-2015-10-R1.tar.gz
tar xf libbtbb-2015-10-R1.tar.gz
cd libbtbb-2015-10-R1
mkdir build
cd build
cmake ..
make
sudo make install
```
**Linux users:** if you are installing for the first time, or you receive errors about finding the library, you should run:
```
sudo ldconfig
```

Ubertooth tools
---------------
The Ubertooth repository contains host code for sniffing Bluetooth packets, configuring the Ubertooth and updating firmware. All three are built and installed by default using the following method:
```
wget https://github.com/greatscottgadgets/ubertooth/releases/download/2015-10-R1/ubertooth-2015-10-R1.tar.xz -O ubertooth-2015-10-R1.tar.xz
tar xf ubertooth-2015-10-R1.tar.xz
cd ubertooth-2015-10-R1/host
mkdir build
cd build
cmake ..
make
sudo make install
```
**Linux users:** if you are installing for the first time, or you receive errors about finding the library, you should run:
```
sudo ldconfig
```

Kismet
------
The version if kismet provided by Debian/Ubuntu is 2008-05-R1, which is too old to support the Ubertooth plugin. In order to use Ubertooth with Kismet it is necessary to compile Kismet from source:
```
sudo apt-get install libpcap0.8-dev libcap-dev pkg-config build-essential libnl-3-dev libncurses-dev libpcre3-dev libpcap-dev libcap-dev libnl-genl-3-dev
wget https://kismetwireless.net/code/kismet-2013-03-R1b.tar.xz
tar xf kismet-2013-03-R1b.tar.xz
cd kismet-2013-03-R1b
ln -s ../ubertooth-2015-10-R1/host/kismet/plugin-ubertooth .
./configure
make && make plugins
sudo make suidinstall
sudo make plugins-install
Add "pcapbtbb" to the "logtypes=..." line in kismet.conf
```

Wireshark
---------
Wireshark version 1.12 and newer includes the Ubertooth BLE plugin by default. It is also possible to [capture BLE from Ubertooth directly into Wireshark](https://github.com/greatscottgadgets/ubertooth/wiki/Capturing-BLE-in-Wireshark) with a little work.

The Wireshark BTBB and BR/EDR plugins allow Bluetooth baseband traffic that has been captured using Kismet to be analysed and disected within the Wireshark GUI. They are built separately from the rest of the Ubertooth and libbtbb software.  The directory passed to cmake as ```MAKE_INSTALL_LIBDIR``` varies from system to system, but it should be the location of existing Wireshark plugins, such as ```asn1.so``` and ```ethercat.so```
```
sudo apt-get install wireshark wireshark-dev libwireshark-dev cmake
cd libbtbb-2015-10-R1/wireshark/plugins/btbb
mkdir build
cd build
cmake -DCMAKE_INSTALL_LIBDIR=/usr/lib/x86_64-linux-gnu/wireshark/libwireshark3/plugins ..
make
sudo make install
```

Then repeat for the BT BR/EDR plugin:
```
sudo apt-get install wireshark wireshark-dev libwireshark-dev cmake
cd libbtbb-2015-10-R1/wireshark/plugins/btbredr
mkdir build
cd build
cmake -DCMAKE_INSTALL_LIBDIR=/usr/lib/x86_64-linux-gnu/wireshark/libwireshark3/plugins ..
make
sudo make install
```

This completes the install of the Ubertooth tools, the next step is to look at the getting started guide. You should always [update the firmware](https://github.com/greatscottgadgets/ubertooth/wiki/Firmware) on the Ubertooth device.