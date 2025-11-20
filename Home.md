# Iono Uno / Iono MKR / Iono RP - Arduino IDE libraries and examples

This repository includes a set of Arduino libraries and examples to be used with Iono Uno, Iono MKR and Iono RP.

For more details about Iono visit:    
https://www.sferalabs.cc/product/iono-uno/    
https://www.sferalabs.cc/product/iono-mkr/    
https://www.sferalabs.cc/product/iono-rp/    

## Installation

Search `Iono` in the Library Manager of the Arduino IDE or install it manually:

- [Download this repo](https://github.com/sfera-labs/iono/archive/refs/heads/master.zip)
- Open the Arduino IDE
- Go to the menu *Sketch* > *Include Library* > *Add .ZIP Library...*
- Select the downloaded zip file

Install its dependencies:
- [arduino-modbus-rtu-slave](https://github.com/sfera-labs/arduino-modbus-rtu-slave)
- [arduino-wiegand](https://github.com/sfera-labs/arduino-wiegand)
- [OneWire](https://www.arduino.cc/reference/en/libraries/onewire/)
- [DallasTemperature](https://www.arduino.cc/reference/en/libraries/dallastemperature/)

### Iono RP notes

To use these libraries with Iono RP install the Raspberry Pi RP2040 Arduino core available here:    
https://github.com/earlephilhower/arduino-pico

Once installed, go to the menu *Tools* > *Board* > *Raspberry Pi RP2040 Boards* and select "Generic RP2040" (end of the list).    
You will see additional menu entries under the *Tools* menu, set:
- *Flash size* to 16MB (with or without FS);
- *Boot Stage 2* to "W25Q128JV QSPI /4";
- leave the other entries unchanged.

The first time you upload a sketch, you will need to hold the BOOTSEL button down while plugging the USB cable connected to your computer, then release the BOOTSEL button.    
Select "UF2 Board" as upload Port then hit the Arduino IDE's upload button, the sketch will be transferred and start to run.

After the first upload, the board will appear under the standard *Serial ports* list and will automatically reset and switch to bootloader mode when hitting the IDE's upload button as with any other Arduino boards.

## Usage

### Examples and applications

After installation you will find the below listed examples and ready-to-use applications under Arduino IDE's menu *File* > *Examples* > *Iono Uno/MKR/RP*.

- [IonoIO](https://github.com/sfera-labs/iono/tree/master/examples/IonoIO): example showing how to configure and use Iono's I/O
- [RS485Echo](https://github.com/sfera-labs/iono/tree/master/examples/RS485Echo): example showing how to read and write data on the RS-485 interface
- [OneWireTempSens](https://github.com/sfera-labs/iono/tree/master/examples/OneWireTempSens): example showing how to read data from Dallas 1-Wire temperature sensors connected to Iono's TTL lines
- [ModbusRtuSlaveSimple](https://github.com/sfera-labs/iono/tree/master/examples/ModbusRtuSlaveSimple): example showing the simplest usage of the [IonoModbusRtu](IonoModbusRtu) library
- [ModbusRtuApp](https://github.com/sfera-labs/iono/tree/master/examples/ModbusRtuApp): ready-to-use application, based on the [IonoModbusRtu](IonoModbusRtu) library, to use Iono as a standard, configurable Modbus RTU slave device with gateway functionalities for 1-Wire sensors and Wiegand devices ([Documentation here](Modbus-RTU-Slave))
- [ModbusTcpServer](https://github.com/sfera-labs/iono/tree/master/examples/ModbusTcpServer): ready-to-use standard, configurable Modbus TCP server for Iono Uno/MKR with Arduino Ethernet/WiFi ([Documentation here](Modbus-TCP))
- [ModbusTcpServerYun](https://github.com/sfera-labs/iono/tree/master/examples/ModbusTcpServerYun): ready-to-use standard, configurable Modbus TCP server for Iono Uno with Arduino Yun ([Documentation here](Modbus-TCP-Server-Yun))
- [IonoMkrMQTT](https://github.com/sfera-labs/iono/tree/master/examples/IonoMkrMQTT): ready-to-use application for Iono MKR with Arduino MKR WiFi to be used as a standard, configurable MQTT client ([Documentation here](Iono-MKR-MQTT))
- [IonoMkrLoRaWAN](https://github.com/sfera-labs/iono/tree/master/examples/IonoMkrLoRaWAN): ready-to-use application for Iono MKR with Arduino MKR WAN to be used as a standard, configurable LoRaWAN device ([Documentation here](Iono-MKR-LoRaWAN))
- [WebAPI](https://github.com/sfera-labs/iono/tree/master/examples/WebAPI): simple example showing how to setup the [Web API](IonoWeb#http-api) of the [IonoWeb](IonoWeb) library on Iono Uno with Arduino Ethernet
- [WebSubscribe](https://github.com/sfera-labs/iono/tree/master/examples/WebSubscribe): simple example showing the usage of the subscribe functionality of the [IonoWeb](IonoWeb) library to receive HTTP calls upon I/O's changes on Iono Uno with Arduino Ethernet
- [WebApp](https://github.com/sfera-labs/iono/tree/master/examples/WebApp): complete Web application, hosted ono Iono itself, to control, monitor and configure Iono Uno with Arduino Ethernet ([Documentation here](WebApp))
- [UDPSimple](https://github.com/sfera-labs/iono/tree/master/examples/UDPSimple): simple example showing how to setup the UDP-based protocol  of the [IonoUDP](IonoUDP) library on Iono Uno with Arduino Ethernet

### Documentation

Refer to the below pages for details on each library:

- [Iono](Iono): Iono's core functionalities
- [IonoModbusRtu](IonoModbusRtu): Modbus RTU utility
- [IonoWeb](IonoWeb): Iono Ethernet Web API utility
- [IonoUDP](IonoUDP): Iono Ethernet UDP protocol utility

## Other resources

- [iono-mkr-lora-net](https://github.com/sfera-labs/iono-mkr-lora-net): LoRa-based network framework for Iono MKR
- [LoRaBus](https://github.com/sfera-labs/lorabus-arduino): LoRa-to-Modbus architecture for Iono MKR
