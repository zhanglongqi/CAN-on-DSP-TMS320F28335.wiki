8 bytes in one frame, one byte for index, four bytes for one 32bits float data.

| Byte |  7 |  6 |  5 |   4   |     3     |     2     |     1     |     0     |
|------|----|----|----|-------|-----------|-----------|-----------|-----------|
| Data |0x00|0x00|0x00| Index |Float.byte3|Float.byte2|Float.byte1|Float.byte0|

The index value is located in `Dropbox/documents/EIRP-4/Jianfang/EMS/Information to be exchanged in SCADA/`

One 32bits float value can be sent at one call of function `send_data(int16 MBXnbr, char data_index, union CAN_DATA_UNION *data)`
