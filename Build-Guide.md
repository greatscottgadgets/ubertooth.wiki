Release 2014-02-R2
==================

Prerequisites
-------------
There are some prerequisites that need to be installed before building libbtbb and the Ubertooth tools.  Many of these are available from your operating system's package repositories, for example:

Debian / Ubuntu
```
sudo apt-get install cmake libusb-1.0-0-dev make gcc g++ libbluetooth-dev \
pkg-config libpcap-dev python-numpy python-pyside python-qt4
```
Fedora / Red Hat
```
su -c "yum install libusb1-devel make gcc pyusb wget tar libbluetooth-devel"
```
Mac OS X users can use either MacPorts or Homebrew to install the required packages:
```
sudo port install libusb wget py-pyusb-devel cmake python27 py27-numpy py27-pyside
or
brew install libusb wget cmake pkg-config
```

If using MacPorts and you see this error: ```ImportError: No module named usb.core```, try setting your python version with ```port select --set python python27```

PyUSB 1.0 is not yet available from the Debian, Ubuntu or Homebrew repositories, if you don't already have it installed you will need to fetch and build it as follows:
```
wget https://github.com/walac/pyusb/archive/1.0.0b1.tar.gz -O pyusb-1.0.0b1.tar.gz
tar xvf pyusb-1.0.0b1.tar.gz
cd pyusb-1.0.0b1
sudo python setup.py install
```

Next the Bluetooth baseband library (libbtbb) needs to be built for the Ubertooth tools to decode Bluetooth packets:
```
wget https://github.com/greatscottgadgets/libbtbb/archive/2014-02-R4.tar.gz -O libbtbb-2014-02-R4.tar.gz
tar xf libbtbb-2014-02-R4.tar.gz
cd libbtbb-2014-02-R4
mkdir build
cd build
cmake ..
make
sudo make install
```

Ubertooth tools
---------------
The Ubertooth repository contains host code for sniffing Bluetooth packets, configuring the Ubertooth and updating firmware. All three are built and installed by default using the following method:
```
wget https://github.com/greatscottgadgets/ubertooth/releases/download/2014-04-R1/ubertooth-2014-04-R1.tar.xz -O ubertooth-2014-04-R1.tar.xz
tar xf ubertooth-2014-04-R1.tar.xz
cd ubertooth-2014-04-R1/host
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

Kismet
------
The version if kismet provided by Debian/Ubuntu is 2008-05-R1, which is too old to support the Ubertooth plugin. In order to use Ubertooth with Kismet it is necessary to compile Kismet from source:
```
sudo apt-get install libpcap0.8-dev libcap-dev pkg-config build-essential libnl-dev libncurses-dev libpcre3-dev libpcap-dev libcap-dev
wget https://kismetwireless.net/code/kismet-2013-03-R1b.tar.xz
tar xf kismet-2013-03-R1b.tar.xz
cd kismet-2013-03-R1b
ln -s ../ubertooth-2014-04-R1/host/kismet/plugin-ubertooth .
./configure
make && make plugins
sudo make suidinstall
sudo make plugins-install
Add "pcapbtbb" to the "logtypes=..." line in kismet.conf
```

Wireshark
---------
The Wireshark plugin allows Bluetooth baseband traffic that has been captured using Kismet to be analysed and disected within the Wireshark GUI. It is built separately from the rest of the Ubertooth and libbtbb software.  The directory passed to cmake as ```MAKE_INSTALL_LIBDIR``` varies from system to system, but it should be the location of existing Wireshark plugins, such as ```asn1.so``` and ```ethercat.so```
```
sudo apt-get install wireshark wireshark-dev libwireshark-dev cmake
cd libbtbb-2014-02-R2/wireshark/plugins/btbb
mkdir build
cd build
cmake -DCMAKE_INSTALL_LIBDIR=/usr/lib/x86_64-linux-gnu/wireshark/libwireshark3/plugins ..
make
sudo make install
```

This completes the install of the Ubertooth tools, the next step is to look at the getting started guide. It may also be useful to [update the firmware](https://github.com/greatscottgadgets/ubertooth/wiki/Firmware) on the Ubertooth.