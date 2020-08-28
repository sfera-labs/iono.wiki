This sketch implements a complete Web application to control, monitor and configure Iono Arduino with Arduino Ethernet. It includes the [HTTP API](IonoWeb#http-api) for remote control.

You can find it [here](../blob/master/IonoWeb/examples/WebApp/WebApp.ino).

To access the Web interface, open a browser and go to http://192.168.0.100/

The six switches DO1 ... DO6 control the corresponding Iono's relays; the table shows the current state of its inputs and the AO1 field can be used to change the voltage of the analog output.

![iono webapp main](https://sferalabs.cc/files/iono/images/iono-webapp-main.png)

To access the configuration panel, click on the icon on the top-right corner. Here it will be possible to modify Iono's configuration (IP, DNS, Gateway, Subnet, MAC address and password to access the Web interface).

![iono webapp config](https://sferalabs.cc/files/iono/images/iono-webapp-config.png)

### Reset

This sketch provides for a procedure to reset Iono's configuration. To this end, power it off, short-circuit pins DI5 and DI6, set the internal jumper (J1 and J2) in bypass position and power it back on; Iono will start with the default configuration.     
Now go to http://192.168.0.100/, set the new configuration and save, wait for the process to complete, remove the short-circuit and put the jumpers back in their original position.

**N.B.** If you are using the WebApp sketch included in version 1.x.x of the library on an older version of Iono without RS-485 interface, then use pins RX and TX instead of DI5 and DI6.