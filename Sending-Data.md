Sending data to central controller
Just call the function `send_data(int16 MBXnbr, struct CAN_DATA can_data)`
This is a simple example to send LED_STATUS to BeagleBoneBlack:

```c
struct CAN_DATA data_to_send;

data_to_send.data0 = 0;
data_to_send.data1 = 1;
data_to_send.data2 = 2;

data_to_send.index = Rectifier_1_ID_Index;

```

The first parameter is used by BeagleBoneBlack which used for identifying where the message come from.

The second one is the data index which define in the spreadsheet
`Dropbox/documents/EIRP-4/Jianfang/EMS/Information to be exchanged in SCADA/`

Last and also the most important one is the data that used to send to BeagleBoneBlack.
