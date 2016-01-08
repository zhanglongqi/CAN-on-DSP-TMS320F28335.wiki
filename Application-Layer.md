![29 Bit Identifier][29-Bit-Identifier]

Every message begins with the 29-bit identifier shown in above figure, that a
system designer can use to identify the source of sender, such as bidirectional
converter or battery converter. In this way, we can process the data in
different way in the application.


| Byte |  7 |  6 |  5 |   4   |     3     |     2     |     1     |     0     |
|------|----|----|----|-------|-----------|-----------|-----------|-----------|
| Data |0x00|0x00|0x00| Index |Float.byte3|Float.byte2|Float.byte1|Float.byte0|


Every data frame in a message consist of one index and one 32bits float data as
shown in above table.


All the data are defined by the DSP firmware developer based on the device requirement in a
fixed format.

The corresponding index value is located in `Dropbox/documents/EIRP-4/Jianfang/EMS/Information
 to be exchanged in SCADA/`


One 32bits float value can be sent at one call of function `send_data(int16
  MBXnbr, char data_index, union CAN_DATA_UNION *data)`

The detail of operation is introduced in the chapter
[Sending Data][Sending-Data].

[29-Bit-Identifier]:http://ww2.sinaimg.cn/large/64820d0dgw1ezruzdsjtaj20mg02ydg9.jpg
[Sending-Data]:https://github.com/zhanglongqi/CAN-on-DSP-TMS320F28335/wiki/Sending-Data
