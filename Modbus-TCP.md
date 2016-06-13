This sketch implements a fully functional standard Modbus TCP server to monitor and control all I/O lines of the Iono module. The network parameters initial configuration requires the USB Serial Adapter and any serial communication application.

Relays

|Address (decimal)|Dimension [bit]|Description|Read/Write|Functions|
|----------------:|---------------|-----------|----------|---------|
|1|6|Command of output relays|r/w|1,5,15|

You can find it [here](../blob/master/Iono/examples/IonoModbusTcp/IonoModbusTcp.ino).