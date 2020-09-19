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

I've includes RS Components part numbers to make it easy to find/order components. Of course you can find them at many other retailers and can substiture parts for equlvilants. 

For some components its cheaper/easier to order from other places like Amazon. A good example of this is the ESP32 Module, which I was able to get four from Amazon for the price of one from RS. It pays to shop around but this list will help you get started.

|Quantity|Part|Value|Package|RS Part Number|
|--------|----|-----|-------|--------------|
|1|Resistor|510 Ohm|0805|8280728|
|2|Resistor|1k Ohm|0805|7217741|
|1|Resistor|1.7k Ohm|0805|7086196|
|1|Resistor|3.1k Ohm|0805|8405217|
|1|Resistor|10k Ohm|0805|7217016|
|3|Capacitor|100 NF|0805|6480957|
|2|Capacitor|10 UF|0805|6911161|
|2|Capacitor|100 UF|SV-E/F|8675536|
|2|Capacitor|330 UF|SV-D|8675573|
|2|Diode|1N5819|SOD-123|7082197|
|2|Switching Reg|LM2575S|TO263-5|7737686|
|2|Inductor|330 uH|MS85|7272047|
|1|ISO 9141 Interface|L9637D|SO08|6864857|
|1|Microcontroller|ESP32|ESP32|1697594|
|2|Pin header|1x4/90|2.54mm|2518654|
|2|Pin header|1x4/90|2.54mm|2518654|
|1|Pin header|1x2/90|2.54mm|2518654|
|1|Pin header|1x3/90|2.54mm|2518654|
|1|Pin header|1x9/90|2.54mm|2518654|
|1|Pin socket|1x8|2.54mm|2518193|
|1|DB9 Male|Male|DB9|7873767|
|1|DB9 Female|Female|DB9|7873776 |

This list matches the current revision of the board, and is like to change in future revisions.


## Planned improvements

* Fix the hole spacing!
* Flip the GPS and LCD pin headers so to mount the GPS on the front of the PCB and the LCD on the back to save space
* Switch to using one 5V switching regulator and then a 3.3V linear regulator to save complexity and cost.
* Breakout the TX, RX and GPIO0 directly on to the DB9 header
* Breakout an additional GPIO to the DB9 header and remove the expansion header
* Change the inductor footprint to match the inductors I am able to get
* Add power and status LEDs



 

