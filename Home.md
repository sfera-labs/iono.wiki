# ![iono](https://www.sferalabs.cc/wp-content/uploads/iono.600-300x88.png)

This repository includes a set of Arduino libraries and examples to be used with Iono Uno, Iono MKR and Iono RP.  
For more details about Iono visit:    
https://www.sferalabs.cc/product/iono-uno/    
https://www.sferalabs.cc/product/iono-mkr/    
https://www.sferalabs.cc/product/iono-rp/    

To install these libraries in your Arduino IDE (version 1.8.13 or newer):
- [Download this repo](https://github.com/sfera-labs/iono/archive/refs/heads/master.zip)
- Open the Arduino IDE
- Go to the menu *Sketch* > *Include Library* > *Add .ZIP Library...*
- Select the downloaded zip file

After installation you will see the example sketches under the menu *File* > *Examples* > *Iono Uno/MKR/RP*.

### Iono RP notes

To use these libraries with Iono RP install the Raspberry Pi RP2040 Arduino core available here:    
https://github.com/earlephilhower/arduino-pico

Once installed, select "Generic RP2040" from the menu *Tools* > *Board* > *Raspberry Pi RP2040 Boards*.    
You will see additional menu entries under *Tools*, set *Flash size* to 16MB (with or without FS) and leave the other entries unchanged.

The first time you upload a sketch, you will need to hold the BOOTSEL button down while plugging the USB cable connected to your computer, then release the BOOTSEL button.    
Hit the Arduino IDE's upload button, the sketch will be transferred and start to run.

After the first upload, the board will appear under the standard *Serial ports* list and will automatically reset and switch to bootloader mode when hitting the IDE's upload button as with any other Arduino boards.
