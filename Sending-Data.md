Sending data to central controller
Just call the function `send_data(int16 MBXnbr, char data_index, union CAN_DATA_UNION *data)`
This is a simple example to send LED_STATUS to BeagleBoneBlack:

```c
    union CAN_DATA_UNION can_data;
    union CAN_DATA_UNION *data = &can_data;
    data->f = LED_STATUS();
    send_data(BIC_ID_INDEX, LED_INDEX, data);
```

The first parameter is used by BeagleBoneBlack which used for identifying where the message come from.

The second one is the data index which define in the spreadsheet
`Dropbox/documents/EIRP-4/Jianfang/EMS/Information to be exchanged in SCADA/`

Last and also the most important one is the data that used to send to BeagleBoneBlack.
