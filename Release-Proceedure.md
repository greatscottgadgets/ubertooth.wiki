An Ubertooth release is not as simple as a standard GitHub release, there are a few extra tasks, as listed below.

 * Tag both libbtbb and ubertooth with their project name and release version so that the archives have different names. e.g.
  * libbtbb-yyyy-mm-R1
  * ubertooth-yyyy-mm-R1
 * Build binary firmware images for all board revs and all common firmware images. At time of writing, this is only bluetooth_rxtx for Ubertooth One.
  * Adjust the GIT_REVISION variable in firmware/common.mk to match the release number
  * Build the bluetooth_rxtx firmware and rename bluetooth_rxtx.dfu to ubertooth-one-bin-firmware.dfu
  * Attach ubertooth-one-bin-firmware.dfu to the release via the GitHub interface
 * Write/update the build instructions on the wiki as needed
 * Write release notes, add to the wiki and send to the mailing list (should these be in the source archives?)
 * Perhaps we should branch and do some of this on the branch before tagging, this seems like good practice.