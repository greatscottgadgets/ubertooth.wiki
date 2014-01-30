Prerequisites
-------------
There are some prerequisites that can be installed from the apt repositories on Debian/Ubuntu systems:
```
sudo apt-get install libusb-1.0-0-dev make gcc pyside-tools python-numpy
```

PyUSB is not yet available from the apt repositories, so it must be downloaded and built from sourece as follows:
```
wget http://sourceforge.net/projects/pyusb/files/PyUSB%201.0/1.0.0-alpha-3/pyusb-1.0.0a3.tar.gz/download -O pyusb-1.0.0a3.tar.gz
tar xvf pyusb-1.0.0a3.tar.gz
cd pyusb-1.0.0a3
sudo python setup.py install
```

Next the Bluetooth baseband library (libbtbb) needs to be built for the Ubertooth tools to decode Bluetooth packets:
```
wget http://sourceforge.net/projects/libbtbb/files/libbtbb-2012-10-R3.tar.xz/download -O libbtbb-2012-10-R3.tar.xz
tar xf libbtbb-2012-10-R3.tar.xz
cd libbtbb-2012-10-R3
make
sudo make install
```

Ubertooth tools
---------------
There are three sets of tools that use the Ubertooth - spectrum analyzer, Bluetooth sniffing tools and firmware update. All three are built and installed by default using the following method:
```
wget http://sourceforge.net/projects/ubertooth/files/ubertooth-2012-10-R1.tar.xz/download -O ubertooth-2012-10-R1.tar.xz
tar xf ubertooth-2012-10-R1.tar.xz
cd ubertooth-2012-10-R1/host
make
sudo make install
```

If using the ubertooth-follow tool, the Bluetooth library headers are required and the tools need to be built with the "clock_debug" flag set:
```
sudo apt-get install libbluetooth-dev
cd ubertooth-2012-10-R1/host
make clock_debug=true
sudo make clock_debug=true install
```

Kismet
------
The version if kismet provided by Debian/Ubuntu is 2008-05-R1, which is too old to support the Ubertooth plugin. In order to use Ubertooth with Kismet it is nessecary to compile Kismet from source:
```
sudo apt-get install libpcap0.8-dev libcap-dev pkg-config \
build-essential libnl-dev libncurses-dev libpcre3-dev \
libpcap-dev libcap-dev
wget http://www.kismetwireless.net/code/kismet-2011-03-R2.tar.gz
tar xf kismet-2011-03-R2.tar.gz
cd kismet-2011-03-R2
ln -s ../ubertooth-2012-10-R1/host/kismet/plugin-ubertooth kismet-2011-03-R2/
./configure
make && make plugins
sudo make suidinstall
sudo make plugins-install
Add "pcapbtbb" to the "logtypes=..." line in kismet.conf
```

Wireshark
---------
The Wireshark plugin allows Bluetooth baseband traffic that has been captured using Kismet to be analysed and disected within the Wireshark GUI. It is built separately from the rest of the Ubertooth and libbtbb software:
```
sudo apt-get install wireshark wireshark-dev \
libwireshark1 libwireshark-dev cmake
cd libbtbb-2012-10-R3/wireshark/plugins/btbb
cmake -DCMAKE_INSTALL_LIBDIR=/usr/lib/wireshark/libwireshark1/plugins .
make
sudo make install
```

This completes the install of the Ubertooth tools, the next step is to look at the getting started guide. It may also be useful to update the firmware on the Ubertooth.