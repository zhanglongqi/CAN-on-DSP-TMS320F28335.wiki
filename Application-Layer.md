![29 Bit Identifier][29-Bit-Identifier]

Every message begins with the 29-bit identifier shown in above figure, that a
system designer can use to identify the source of sender, such as bidirectional
converter or battery converter. In this way, we can process the data in
different way in the application.


| Byte |   6   |     5,4     |     3,2     |     1,0     |
|------|-------|-------------|-------------|-------------|
| Data | Index |    data 2   |    data 1   |    data 0   |


Every data frame in a message consist of one index and one 3 uint16 data as
shown in above table.


All the data are defined by the DSP firmware developer based on the device requirement in a
fixed format.

The corresponding index value is located in chapter Message-Table.


One 32bits float value can be sent at one call of function `void send_data(int16 MBXnbr, struct CAN_DATA can_data)`

The detail of operation is introduced in the chapter
[Sending Data][Sending-Data].

[29-Bit-Identifier]:http://ww2.sinaimg.cn/large/64820d0dgw1ezruzdsjtaj20mg02ydg9.jpg
[Sending-Data]:https://github.com/zhanglongqi/CAN-on-DSP-TMS320F28335/wiki/Sending-Data
[32bits float]:https://en.wikipedia.org/wiki/Single-precision_floating-point_format
