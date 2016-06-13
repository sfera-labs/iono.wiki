This sketch implements a fully functional standard Modbus TCP server to monitor and control all I/O lines of the Iono module. The network parameters initial configuration requires the USB Serial Adapter and any serial communication application.

Relays

|Address (decimal)|Dimension [bit]|Description|Read/Write|Functions|
|----------------:|:-------------:|-----------|:--------:|:--------|
|1|6|command of output relays|r/w|1,5,15|
|1|1|command relay 1|r/w|1,5,15|
|2|1|command relay 1|r/w|1,5,15|
|3|1|command relay 1|r/w|1,5,15|
|4|1|command relay 1|r/w|1,5,15|
|5|1|command relay 1|r/w|1,5,15|
|6|1|command relay 1|r/w|1,5,15|

Analog (PWM) Output

|Address (decimal)|Dimension [word]|Description|Read/Write|Functions|Type|Range|Unit|
|----------------:|:--------------:|-----------|:--------:|---------|----|-----|----|
|601|1|write analog voltage output AO1|r/w|3,6|unsigned short|0 - 10000|V/1000|


You can find it [here](../blob/master/Iono/examples/IonoModbusTcp/IonoModbusTcp.ino).