This library provides functions to control and monitor Iono using the Modbus RTU protocol through its RS-485 port.

To use this library, make sure to install its dependencies too: [arduino-modbus-rtu-slave](https://github.com/sfera-labs/arduino-modbus-rtu-slave), [arduino-wiegand](https://github.com/sfera-labs/arduino-wiegand), [OneWire](https://www.arduino.cc/reference/en/libraries/onewire/), [DallasTemperature](https://www.arduino.cc/reference/en/libraries/dallastemperature/).

The library provides the following methods:

### begin
```C++
IonoModbusRtuSlave.begin(byte unitAddr, unsigned long baud, unsigned long config, unsigned long diDebounceTime)
```
Initialize the Modbus RTU slave:    
`unitAddr`: Modbus unit address to assign to Iono    
`baud`: Baudrate for the serial communication: `1200`, `2400`, `4800`, `9600`, `19200`, `38400`, `57600` or `115200`    
`config`: data, parity and stop bits configuration: `SERIAL_8E1 `, `SERIAL_8O1` or `SERIAL_8N2`    
`diDebounceTime`: debounce time (in milliseconds) for the digital inputs debounced values


### process
```C++
IonoModbusRtuSlave.process()
```
This method must be called periodically (inside the `loop()` function) in order to serve the incoming Modbus requests.

## Modbus address tables and functions
Refer to the [Modbus RTU App documentation](Modbus-RTU-Slave#modbus-address-tables-and-functions).

## Examples
The library folder includes some examples that can be opened directly from the Arduino IDE menu *File* > *Examples* > *IonoModbusRtu*.

- [SimpleRtuSlave](../blob/master/IonoModbusRtu/examples/SimpleRtuSlave/SimpleRtuSlave.ino) simplest use of this library;
- [ModbusRtuApp](../blob/master/IonoModbusRtu/examples/ModbusRtuApp/ModbusRtuApp.ino) implements a complete Modbus slave configurable via serial console. Read [here](Modbus-RTU-Slave) for more details.

