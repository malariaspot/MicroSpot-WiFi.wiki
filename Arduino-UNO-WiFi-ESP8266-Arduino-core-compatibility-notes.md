# SUCCESS

It turns out that the Arduino UNO WiFi is one of the few esp8266 boards that mount a 40MHz crystal instead of 26MHz, so everything timing-related didn't work: Memory reading, Serial transmission, WiFi transmission.

Changing the line [48] = 1 to [48] = 0 in cores/esp8266/core_esp8266_phy.c solves the problem.

There is a [pull request](https://github.com/esp8266/Arduino/pull/3025) that turns this into a -D flag, but for now the Arduino framework doesn't support 40MHz crystals unless you modify it.


# Regarding boot up
* ESP8266 won't boot with any firmware made with the [Arduino ESP8266 Core](https://github.com/esp8266/Arduino)
* However, it will boot with the [Arduino original firmware](https://github.com/arduino-org/Esp-Link) and the [upstream Jeelabs firmware](https://github.com/jeelabs/esp-link)

# Regarding binary files
* These two latter firmwares are 4 binaries. There is little information about them available, and little portion of that information has been thoroughly read.
    * boot_v1.4.bin_rep (or similar name), it seems to contain a propietary bootloader from espressif. 
    * user1.bin, 
    * esp_init_data_default.bin_rep, 
    * blank.bin. Which is just 0xFFs and is somehow related to userspace memory.
* The Arduino Core firmwares are just one binary.
    * Upon inspection of the Arduino Core source code, seems like the firmware has a bootloader called "eboot" appended to the first bytes of the binary.
    * "Eboot" is not capable of booting the esp-link firmware

# Regarding ESP8266 firmware upload process in the Arduino UNO WiFi
## Instructions
* [As arduino states in their guide](http://www.arduino.org/learning/tutorials/advanced-guides/how-to-change-the-firmware-on-an-arduino-uno-wifi), you have to upload [a script that turns the ATMEGA328P into a bridge](https://github.com/arduino-org/arduino-library-arduino-wifi/blob/master/examples/Tools/EspRecovery/EspRecovery.ino) in between the USB-to-serial converter, communicating the stream of the Serial TX and RX pins (0 and 1) and the I2C pins (A4 and A5), so the computer can communicate with the ESP8266 through USB.
* You have to connect the board while pressing the ESP B/L button in order for this to work.
* After all these steps are taken, binaries are uploaded into the SPI flash memory (???) by using [Espressif esptool](https://github.com/espressif/esptool), which [seems to have a variant resource by iggr](https://github.com/igrr/esptool-ck) that is the one used in PlatformIO for esp8266. Arduino instructions don't clarify this, but from the command instructed you can summarize the following settings:
    * 9600 baud connection (-b 9600)
    * 80 MHz of flash frequency (-ff 80m)
    * Quad flash mode (-fm qio)
    * 32 Mbit memory size, that is 4MB (--fs 32m)
* Firmware uploaded with [igrr's esptool-ck](https://github.com/igrr/esptool-ck) doesn't work. Even emulating the very same upload conditions.

## Differences between esptool and esptool-ck. what it's actually happening.
* Comparing both esptools, one can see a curious fact regarding flash mode, flash size, and flash frequency:
    * Esptool asks for these parameters when uploading to the board
    * Esptool-ck ask for these parameters **when linking the binary**.
* It so happens that these values are stored into the first 16 bytes of the SPI flash, and espressif's esptool writes those bytes on upload time. Flash verification against boot.bin confirms this.


# Regarding Arduino UNO WiFi wiring.
* Conclusions in this sections are taken from observation of the [Arduino UNO Wifi schematic](http://download.arduino.org/products/UNOWIFI/Arduino-UNO-WiFi-V4_AF1.pdf).
* Also, there is this ESP B/L button you need to have pressed when you plug in the board for all this to work. This button grounds the SC16IS750IBS's GPIO2 pin, which seems to indicate the SC16IS750IBS to communicate it's I2C pins to it's TX and RX pins. So you have USB-to-Serial, Serial-to-I2C, and I2C-to-Serial, forcibly at 9600 baud.
* There is an alternate upload method [in the arduino guide](http://www.arduino.org/learning/tutorials/advanced-guides/how-to-change-the-firmware-on-an-arduino-uno-wifi) that tells you to wire the TP_GPIOESP to GND, in order to use the USB-to-Serial module. What this [does](http://www.ti.com/lit/ds/symlink/sn74lvc1g125.pdf) is activate the 74LVC1G125DCKR logic converters, that connect ESP8266 UART0 pins (URXD and UTXD) to the 0 and 1 pins in the Arduino. This allows for faster baudrates, but whether the on-board USB-to-serial could be used is not specified. This TP_GPIOESP to GND connection may be necessary for ESP8266 to ATMEGA connection through Serial.

# Regarding ~~crying~~ asking for help
* [Post in Arduino.org forums](http://www.arduino.org/forums/uno/arduino-uno-wifi-custom-firmware-esp8266-core-1291).
* [Post in esp8266.com](http://www.esp8266.com/viewtopic.php?f=13&t=13919&p=0&e=0&sid=8eee9dce05e198366ea16ab26432a548).
* [Issue in esp8266/Arduino](https://github.com/esp8266/Arduino/issues/3004)
* [Issue in esp8266/Arduino about WiFi](https://github.com/esp8266/Arduino/issues/3094)

# FIRST SUCCESS WITH ESP-LINK
* Jumping GND to TP_GPIOESP, Jeelabs ESP-link is capable of communicating the ATMEGA vía serial. at 115200 baud. This doesn't solve the custom firmware boot up issue, but gives a minimum functional checkpoint.
* Good news is that ESP8266's GPIO4 pin is connected to this net, so setting GPIO4 to LOW will activate the 3.3V-5V bridge, and therefore allow for serial commnication. With this setup, the jumper won't be necessary.