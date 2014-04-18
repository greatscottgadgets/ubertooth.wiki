These measurements were taken using Ubertooth firmware revision 2014-02-R2. Zero_Chaos took these measurements using a Centech CT-USB-PW, available via [eBay](http://www.ebay.com/itm/Century-JAPAN-USB-Power-Meter-voltage-measuring-instrument-Centech-CT-USB-PW-/151281911884) and [others](http://store.mcetech.com/Merchant2/merchant.mvc?Screen=PROD&Product_Code=CT-USB-PW&Category_Code=USBPERIPH).

| Command                 | Description      | Power draw (amps) |
| ---                     | ---              | ---               |
|                         | Idle             | 0.09 A            |
| `ubertooth-dump`        | Receive          | 0.13 A            |
| `ubertooth-util -t`     | Transmit         | 0.22 A            |
| `ubertooth-dfu --write` | Firmware upgrade | 0.10 A            |