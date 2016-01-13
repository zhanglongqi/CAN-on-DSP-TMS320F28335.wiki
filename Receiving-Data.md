The received data will be processed by the interrupt service routine
`interrupt void ecan1_intb_isr(void)`

`new_data` will be set to be `True` after receiving new data.

New data will be saved to global variable `can_data` which can be accessed
anywhere in the whole program.
