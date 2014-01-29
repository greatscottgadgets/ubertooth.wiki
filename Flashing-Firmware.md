How To Flash Firmware
=====================

First, grab the latest firmware from the Ubertooth release page. At the time of this writing, this is [version 2014-02-R1](https://github.com/greatscottgadgets/ubertooth/releases/download/2014-02-R1/ubertooth-one-bin-firmware.dfu).

You may then run the `ubertooth-dfu` command like so:

<pre>
$ ubertooth-dfu --write ubertooth-one-bin-firmware.dfu 
Checking firmware signature
No DFU devices found - attempting to find Ubertooth devices

1) Found 'Ubertooth One' with address 0x1d50 0x6002

Select a device to flash (default:1, exit:0):
</pre>

Press enter, and the device will automatically enter DFU mode and flash the firmware. When done, you can return it into regular operation mode by unplugging and replugging it, or running `ubertooth-dfu --detach`.

What Version Am I Running?
--------------------------

In non-DFU mode, you can obtain firmware information with `ubertooth-util -v`. The latest release (2014-02-R1) will appear like this:

<pre>
$ ubertooth-util -v
Firmware revision: git-4412704
$ ubertooth-util -V
ubertooth git-4412704 (dominicgs@mercury) Wed Jan 29 20:38:22 GMT 2014
</pre>