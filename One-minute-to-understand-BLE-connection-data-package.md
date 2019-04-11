### One minute to understand BLE connection data package

1.Profile
   During connection procedure of BLE, there are three packages: SCAN_REQ, SCAN_RSP and CONNECT_REQ.
   
**SCAN_REQ:** Scan request, issued by MASTER DEVICE, send to SLAVE DEVICE，sent by the Link Layer in the Scanning State, received by a Link Layer in the Advertising State.
   
**SCAN_RSP:** Sent by the Link Layer in the Advertising State, received by a Link Layer in the Scanning State, it's Sanother function is as a complement of advertising data, slave device could transfer more advertising data to master device, for example, device name could be inside this package instead of advertising package.
  
**CONNECT_REQ:** Issued by master device. This PDU is sent by the Link Layer in the Initiating State and received by the Link Layer in the Advertising State. Once slave device received this PDU, the connection will be set immediately and enter connection state (master device and slave device will exchange effective PDU or empty PDU.

Detail description see below.

2.Keywords：Hollong BLE Sniffer，BLE analyzer，BLE data acquiring, BLE Data Analyzer，BLE Capture

3.Preparation before capturing BLE data 
  * Hardware：One BLE device (as slave device) and one master device(such as lightblue or redwoods app in iOS or Android)；
           One HOLLONG BLE SNIFFER 
  * Software：Hollong BLE sniffer and protocol analyzer
        download link：

http://www.viewtool.com/index.ph ... hollong-4-0-4-1-ble

4. SCAN_REQ PDU
   1）Complete data
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170159e23b3ffd6d429b9e.png)


  2) Access Address:  for advertising PDU, it is fixed length (4 bytes) and fixed contents（0x8e89bed6) which master and slave device could be addressed. 
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170156a0c8326666ab59cc.png)

  3)  Header Info: fxied (2 bytes)：used as 16 bites
   BIT[0:3]：advertising PDU type：

        PDU Type
        b3b2b1b0 Packet Name
        0000 ADV_IND： connectable undirected advertising event
        0001 ADV_DIRECT_IND：connectable directed advertising event
        0010 ADV_NONCONN_IND：non-connectable undirected advertising event
        0011 SCAN_REQ：scan request
        0100 SCAN_RSP: scan response
        0101 CONNECT_REQ：connection request
        0110 ADV_SCAN_IND：scannable undirected advertising event
        0111-1111 Reserved


   BIT[4:5]：Reserved
   BIT[6]：RxAdd
   BIT[7]：TxAdd
   BIT[8:13]：advertising data length （Maximum 37 bytes)
   BIT[14:15]：Reserved

![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091701562451ac541be4b016.png)
  4) Master device address

![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/170917015684c93b0d7bac3f1b.png)
  5） Slave device address
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091701566248a2d3c754f8cb.png)

  6）CRC

![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/170917015685357a0296ef7725.png)

4. SCAN_RSP PDU
    1）Access Address
          same definition as above
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170202763123a6d4920122.png)
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170202763123a6d4920122.png)
    2）Header Info
          same definition as above

![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702025ecfad3d5f5ecc65.png)
    3）Slave device address
         MAC ADDRESS: fixed 6 bytes.
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170202ea6eddf472833fb0.png)

    4）Response data（complement of advertising data）
        same format as advertising data, detail please see: 

http://www.viewtool.com/forum/vi ... &extra=page%3D1
        in this example, there is no data for complement of advertising data
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170202c43ab11a9d93d6d0.png)


    5）CRC
    Fixed 3 bytes
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702021be02def90377d65.png)

5. CONNECT_REQ PDU
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702053d15d9a97bf7fd2f.png)

     1）Access Address
      Fixed length (4 bytes) and contents (0x8e89bed6).

![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170205cfc85a5f957a696a.png)
    2）Header Info
          same definition as above
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702054b66b0422b4ceba4.png)

    3）Master device address
   ![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170205a3f186c4f78644bb.png)

     4）Slave device address
   
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/170917020528aac58d7060142e.png)
     5）Access Address
          used after connection setup（BLE data channel），this address has been assigned by master device, fixed length(4 bytes) but not fixed address (not like advertising PDU access address has fixed address(0x8e89bed6))
     
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170205c749c4cc9f556d10.png)
     6）CRC INIT
          CRC value for initializatoin，used for CRC data verification
     ![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702058b3a66d435be86d0.png)

     7）Window Size
          The WinSize field shall be set to indicate the transmitWindowSize value, as defined in Section 4.5.3 in the following manner: transmitWindowSize = Win-Size * 1.25 ms.
         ![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702058d03aae9a8719d9a.png)

     8) Window offset
          The WinOffset field shall be set to indicate the transmitWindowOffsetvalue,as defined in Section 4.5.3 in the following manner:.transmitWindowOffset = WinOffset * 1.25 ms.
         
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702050f2cb1e82cfb4d14.png)
     9）CONNECTION INTERVAL
          The Interval field shall be set to indicate the connInterval as defined in Section 4.5.1 in the following manner:connInterval = Interval * 1.25 ms
         ![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170205b3c9ae1493fec6d5.png)

      10）Latency
           The Latency field shall be set to indicate the connSlaveLatencyvalue, as defined in Section 4.5.1 in the following manner: connSlaveLatency = Latency.
     
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170205cb60aaed0a5313fd.png)
       11) Maximum Connection Time Out
           The Timeout field shall be set to indicate the connSupervisionTimeoutvalue,as defined in Section 4.5.2, in the following manner: connSupervisionTime- out = Timeout * 10 ms
          Either of master or slave not receive data (include empty data) over above timeout，device will turn connection to non-connection state（master device is available scan device again, slave device is also available to do advertising again, all up to application).
          The timeout = TIME_OUT * 10MS， here it is：72 （0X48) * 10 = 720 MS， that means, either master or slave not receive data over 0.72s, then connection state will be terminated.
         
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/17091702059e2e2bfb347ce834.png)
       12）CHANNEL MAP
         The ChM field shall contain the channel map indicating Used and Unused data channels. Every channel is represented with a bit positioned as per the data channel index as defined in Section 1.4.1. The LSB represents data channel index 0 and the bit in position 36 represents data channel index 36. A bit value of ‘0’ indicates that the channel is Unused. A bit value of ‘1’ indicates that the channel is Used. The bits in positions 37, 38 and 39 are Reserved for Future Use. Note: When mapping from RF Channels to data channel index, care should be taken to remember that there is a gap where the second advertising channel is placed.
         The Hop field shall be set to indicate the hopIncrement used in the data channel selection algorithm as defined in Section 4.5.8.2. It shall have a random value in the range of 5 to 16。
     
![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/170917020515e7c79474aab772.png)
      13） HOP 及CLOCK
       0xAF (10101111)
       HOP:　10101
　　CLOCK: 111 => the crystal precision is 为0-20PPm  
       The first 5 bits is used for HOP algorithm（HOPINCREMENT)，another 3 bits is for crystal accuracy（how many PPM）
       SCA masterSCA， 
       000： 251 ppm to 500 ppm
       001： 151 ppm to 250 ppm
       010： 101 ppm to 150 ppm
       011： 76 ppm to 100 ppm
       100： 51 ppm to 75 ppm
       101： 31 ppm to 50 ppm 
       110： 21 ppm to 30 ppm
       111： 0 ppm to 20 ppm
      

![](http://www.viewtool.com/forum_bak(20171017)/attachments/month_1709/1709170205f792a2a834bc8b7b.png)
     14）CRC 
      Fixed 3 bytes
Get complete Hollong BLE Sniffer captured data file:

Get BLE4.0 specification:

Article source:
learn more:http://www.viewtool.com/index.php/en/