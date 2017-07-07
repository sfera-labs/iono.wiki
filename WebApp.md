This sketch implements a complete Web application to control, monitor and configure Iono Ethernet. It includes the [HTTP API](IonoWeb#http-api) for remote control.

You can find it [here](../blob/master/IonoWeb/examples/WebApp/WebApp.ino).

To access the Web interface, open a browser and go to http://192.168.0.100/

The six switches DO1 ... DO6 control the corresponding Iono's relays; the table shows the current state of its inputs and the AO1 field can be used to change the voltage of the analog output.

![iono webapp main](https://sferalabs.cc/files/iono/images/iono-webapp-main.png)

To access the configuration panel, click on the icon on the top-right corner. Here it will be possible to modify Iono's configuration (IP, DNS, Gateway, Subnet, MAC address and password to access the Web interface).

![iono webapp config](https://sferalabs.cc/files/iono/images/iono-webapp-config.png)

Moreover, this sketch provides for a procedure to reset Iono's configuration. To this end, power it off, short-circuit pins RX and TX and power it back on. Now go to http://192.168.0.100/, set the new configuration and save, wait for the process to complete and remove the short-circuit.