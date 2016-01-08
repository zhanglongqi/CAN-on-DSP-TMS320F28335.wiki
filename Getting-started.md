### Introduction

This is the DSP part of a demo which controlling a LED on the DSP board.

The base [CAN protocol][CAN protocol] we use here is [2.0B][2.0B]

### How to
1. Copy the `CanBus.c` and `CanBus.h` to your own project
2. Include the `DSP2833x_ECan.c` that provided by TI to your project library (I'm using device_support package v141)
3. Put `configureEcanB();` at the proper location of main program to make sure it will be executed once before using relevant functions
4. Put `#include "CanBus.h"` to the head of the file that you want to **send** data by CAN bus
5. **Receiving** data by CAN bus: You can find the interrupt function `ecan1_intb_isr` in `CanBus.c`.


[CAN protocol]: https://en.wikipedia.org/wiki/CAN_bus
[2.0B]: http://www.mi.fu-berlin.de/inf/groups/ag-tech/projects/Z_Finished_Projects/ScatterWeb/moduleComponents/CanBus_canover.pdf