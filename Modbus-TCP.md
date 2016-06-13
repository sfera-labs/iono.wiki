This sketch implements a fully functional standard Modbus TCP server to monitor and control all I/O lines of the Iono module. The network parameters initial configuration requires the USB Serial Adapter and any serial communication application.

You can find it [here](../blob/master/Iono/examples/IonoModbusTcp/IonoModbusTcp.ino).

**Relays**

|Address (decimal)|Size [bit]|Description|R/W|Functions|
|----------------:|:--------:|-----------|:-:|:--------|
|**1**|**6**|**command of output relays**|**r/w**|**1,5,15**|
|1|1|command relay 1|r/w|1,5,15|
|2|1|command relay 1|r/w|1,5,15|
|3|1|command relay 1|r/w|1,5,15|
|4|1|command relay 1|r/w|1,5,15|
|5|1|command relay 1|r/w|1,5,15|
|6|1|command relay 1|r/w|1,5,15|

**Analog (PWM) Output**

|Address (decimal)|Size [word]|Description|R/W|Functions|Type|Range|Unit|
|----------------:|:---------:|-----------|:-:|---------|----|-----|----|
|601|1|write analog voltage output AO1|r/w|3,6|unsigned short|0 - 10000|V/1000|

**Digital Inputs**

|Address (decimal)|Size [bit]|Description|R/W|Functions|
|----------------:|:--------:|-----------|:-:|---------|
|**101**|6|**read digital inputs (with de-bounce)**|**r**|**2**|
|101|1|read digital input DI1 (with de-bounce)|r|2|
|102|1|read digital input DI2 (with de-bounce)|r|2|
|103|1|read digital input DI3 (with de-bounce)|r|2|
|104|1|read digital input DI4 (with de-bounce)|r|2|
|105|1|read digital input DI5 (with de-bounce)|r|2|
|106|1|read digital input DI6 (with de-bounce)|r|2|
|**111**|**6**|**read digital inputs (no de-bounce)**|**r**|**2**|
|111|1|read digital input DI1 (no de-bounce)|r|2|
|112|1|read digital input DI2 (no de-bounce)|r|2|
|113|1|read digital input DI3 (no de-bounce)|r|2|
|114|1|read digital input DI4 (no de-bounce)|r|2|
|115|1|read digital input DI5 (no de-bounce)|r|2|
|116|1|read digital input DI6 (no de-bounce)|r|2|

**Analog Inputs and Digital Counters**

|Address (decimal)|Size [word]|Description|R/W|Functions|Type|Range|Unit|
|----------------:|:--------:|------------|:-:|---------|----|-----|----|
|**201**|**4**|**read analog voltage inputs**|**r**|**4**| | | |
|201|1|read analog voltage input AV1|r|4|unsigned short|0-10000|V/1000|
|202|1|read analog voltage input AV2|r|4|unsigned short|0-10000|V/1000|
|203|1|read analog voltage input AV3|r|4|unsigned short|0-10000|V/1000|
|204|1|read analog voltage input AV4|r|4|unsigned short|0-10000|V/1000|
|**301**|**4**|**read analog current inputs**|**r**|**4**| | | |
|301|1|read analog current input AI1|r|4|unsigned short|0-20000|mA/1000|
|302|1|read analog current input AI2|r|4|unsigned short|0-20000|mA/1000|
|303|1|read analog current input AI3|r|4|unsigned short|0-20000|mA/1000|
|304|1|read analog current input AI4|r|4|unsigned short|0-20000|mA/1000|
|**1001**|**6**|**read digital inputs counters**|**r**|**4**| | | |
|1001|1|read digital input DI1 counter|r|4|unsigned short|0-65535|n/a|
|1002|1|read digital input DI2 counter|r|4|unsigned short|0-65535|n/a|
|1003|1|read digital input DI3 counter|r|4|unsigned short|0-65535|n/a|
|1004|1|read digital input DI4 counter|r|4|unsigned short|0-65535|n/a|
|1005|1|read digital input DI5 counter|r|4|unsigned short|0-65535|n/a|
|1006|1|read digital input DI6 counter|r|4|unsigned short|0-65535|n/a|