# Hardware

## Overview

The core of the device is an Espressif ESP32 SoC. This is a low cost, extremely versatile microcontroller with Bluetooth/Bluetooth LE, WiFi and 512k of RAM.

A generic ILI9341 based SPI LCD is used for the display with a resolution of 320x240. 

A STMicroelectronics L9637D Monolithic bus driver is used for communication with the bike via its K-Line.

There is also support for a DHT22 Temperature/Humidity sensor, and a NMEA compatible GPS module.

Power is drawn from the bike's HDS port, which supplies +12V and GND. This is then stepped down to +5V and +3.3V for the microcontroller and is peripherals using a pair of LM2575 switching regulators.

## Schematic

<image here>

Please see the <folder> for the EAGLE CAD schematic and board files.

This is the current revision, there are many improvments I would like to make to it, and if you have ideas I'd love to hear them.

## Bill of Materials (BOM)

|Quantity|Part|Value|Package|RS Part Number|
|--------|----|-----|-------|--------------|
|1|Resistor|510 Ohm|0805||
|2|Resistor|1k Ohm|0805||
|1|Resistor|1.7k Ohm|0805||
|1|Resistor|3.1k Ohm|0805||
|1|Resistor|10k Ohm|0805||
|3|Capacitor|100 NF|0805||
|2|Capacitor|10 UF|0805||
|2|Capacitor|100 UF|SV-E/F||
|2|Capacitor|330 UF|SV-D||
|2|Diode|TBC|SOD-123||
|2|Switching Reg|LM2575S|TO263-5||
|2|Inductor|330 uH|MS85||
|1|ISO 9141 Interface|L9637D|ESP32||
|1|Microcontroller|ESP32|SO08||
|2|Pin header|1x4/90|2.54mm||
|2|Pin header|1x4/90|2.54mm||
|1|Pin header|1x2/90|2.54mm||
|1|Pin header|1x3/90|2.54mm||
|1|Pin header|1x9/90|2.54mm||
|1|Pin socket|1x8|2.54mm||

## Planned improvements

* Fix the hole spacing!
* Flip the GPS and LCD pin headers so to mount the GPS on the front of the PCB and the LCD on the back to save space
* Switch to using one 5V switching regulator and then a 3.3V linear regulator to save complexity and cost.
* Breakout the TX, RX and GPIO0 directly on to the DB9 header
* Breakout an additional GPIO to the DB9 header and remove the expansion header
* Change the inductor footprint to match the inductors I am able to get
* Add power and status LEDs



 

