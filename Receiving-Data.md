The received data will be processed by the interrupt service routine
`interrupt void ecan1_intb_isr(void)`

`new_data` will be set to be `True` after receiving new data.

New data will be saved to global variable `can_data` which can be accessed
anywhere in the whole program.

```c
if (new_data) { // check if new data come
			if (can_data.id == BIC_ID) { //

				switch (can_data.index) {
				case LED_GROUP_INDEX:
					if (can_data.data0 % 2 == 0)
						LED_ON();
					else
						LED_OFF();
				}
			}
			new_data = FALSE;
		}
```
The most significant bit is the sign of the 
