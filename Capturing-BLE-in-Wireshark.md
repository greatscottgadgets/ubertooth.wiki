You can capture BLE in Wireshark with standard Wireshark builds. This guide assumes Linux.

Wireshark has two versions out there: a "legacy" version and a newer version.  Wireshark must be started differently for BLE packet capture depending on which version you have.

Setup for "legacy" Wireshark:

1. Run the command: `mkfifo /tmp/pipe`
2. Open Wireshark
3. Click Capture -> Options
4. Click "Manage Interfaces" button on the right side of the window
5. Click the "New" button
6. In the "Pipe" text box, type "/tmp/pipe"
7. Click Save, then click Close
8. Click "Start"

Setup for newer versions of Wireshark (Ubuntu Linux):

1. Run the command: `mkfifo /tmp/pipe`
2. Start Wireshark with the command: `sudo wireshark -k -i /tmp/pipe`

For both versions of Wireshark, run ubertooth-btle in a terminal window:

    ubertooth-btle -f -c /tmp/pipe

In the Wireshark window you should see packets scrolling by.

Useful filters for all Wireshark versions:

    btle.data_header.length > 0 || btle.advertising_header.pdu_type == 0x05

Connection requests and non-zero data packets.

Note: If you get [User encapsulation not handled: DLT=147, check your Preferences->Protocols->DLT_USER](../issues/61) the steps you want are:

1. Click Edit -> Preferences
2. Click Protocols -> DLT_USER
3. Click Edit (Encapsulations Table)
4. Click New
5. Under DLT, select "User 0 (DLT=147)" (adjust this selection as appropriate if the error message showed a different DLT number than 147)
6. Under Payload Protocol, enter: btle
7. Click OK
8. Click OK