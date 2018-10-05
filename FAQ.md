## General FAQs

* [What is the latest release?](#release)
* [I run Windows or Mac OS X. What's the best way to use Ubertooth?](#nonlinux)
* [How do I update firmware?](#flash)
* [Can I use my Ubertooth with a VM?](#VM)
* [What can the Ubertooth capture?](#capture)
* [Can I listen to my phone calls?](#phone)

***

###  General

#### <a name="release">Q:</a> What is the latest release?

**A.** The latest release is 2018-08-R1: the DEFCON release, but you should check [this repo's releases](https://github.com/greatscottgadgets/ubertooth/releases) for the most up to date information. See the [[Build Guide]] for instructions on how to download and build the software.

#### <a name="nonlinux">Q:</a> I run Windows or Mac OS X. What's the best way to use Ubertooth?

**A.** The best way to use Ubertooth is from a native Linux install. If you don't normally run Linux, we recommend you boot Linux from USB using a distro such as [Kali](https://www.kali.org) or [Pentoo](http://pentoo.ch).

It **may** be possible to use Ubertooth from within a virtual machine. However, people have reported issues with USB throughput and requests timing out. If you're a newbie, booting directly into Linux is the recommended method.

#### <a name="flash">Q:</a> How do I update firmware?

**A.** Refer to the wiki page [[Firmware]]

#### <a name="VM">Q:</a> Can I use my Ubertooth with a VM?

**A.** Yes.  Many people have reported successfully using their Ubertooth with host
tools installed in a virtual machine.  There are, as always, some things to be
aware of when attempting this.
 * The Ubertooth uses USB2.0, which requires the
<a href="https://www.virtualbox.org/wiki/Downloads">VirtualBox extension pack</a>
to be downloaded and installed.
 * The Ubertooth also uses different vendor and
product identifiers when in normal operation and firmware upload mode, so rules for
both of these will need to be added to the virtual machine for full operation.

Other virtual machine environments may differ and therefore present different
issues.  If you successfully use the Ubertooth with a different virtualisation
system, please let us know so that we can help future users.


#### <a name="capture">Q:</a> What can the Ubertooth capture?

**A.** The Ubertooth is able to capture and demodulate signals in the 2.4GHz ISM
band with a bandwidth of 1MHz using a modulation scheme of Frequency Shift
Keying or related methods.

This includes, but is not limited to:
 * Bluetooth Basic Rate packets
 * Bluetooth Low Energy (Bluetooth Smart)

The following may be possible:
 * 802.11 FHSS (1MBit)
 * Some proprietary 2.4GHz wireless devices

#### <a name="phone">Q:</a> Can I listen to my phone calls?

**A.** Not yet, this will require full frequency hopping support and possibly
require breaking encryption by sniffing the connection process.  It's on the
todo list, but there's a lot of hard work to go before we get there.  If you're
interested in making it happen, you can get involved in the project.
