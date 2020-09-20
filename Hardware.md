## Overview

The core of the device is an Espressif ESP32 SoC. This is a low cost, extremely versatile microcontroller with Bluetooth/Bluetooth LE, WiFi and 512k of RAM.

A generic ILI9341 based SPI LCD is used for the display with a resolution of 320x240. 

A STMicroelectronics L9637D Monolithic bus driver is used for communication with the bike via its K-Line.

There is also support for a DHT22 Temperature/Humidity sensor, and a NMEA compatible GPS module.

Power is drawn from the bike's HDS port, which supplies +12V and GND. This is then stepped down to +5V and +3.3V for the microcontroller and is peripherals using a pair of LM2575 switching regulators.

## Schematic

![The Schematic](https://raw.githubusercontent.com/mickwheelz/Honda-Motorcycle-Dash/master/img/schematic.png)

Please see [here](https://github.com/mickwheelz/Honda-Motorcycle-Dash/tree/master/pcb/bike-dash) for the EAGLE CAD schematic and board files.

This is the current revision, there are many improvments I would like to make to it, and if you have ideas I'd love to hear them.

## PCB

The PCB is a 2 layer design, 50mm x 86mm to match the footprint of the LCD board. I had them fabricated by PCBWay, however you can of course use any PCB fab you like. I am very happy with the [PCBWay](https://www.pcbway.com/) boards, and I have also used [OSHPark](https://oshpark.com/) in the past. I would recomend either of them.

![The PCB](https://raw.githubusercontent.com/mickwheelz/Honda-Motorcycle-Dash/master/img/pcb.jpg)

I did make an error in the first run of PCBs resulting in a trace needing to be cut for the boards to work. This has been corrected in the EAGLE CAD files in the repo, so won't be an issue if you were to get boards made.

Like anything open source, you should check the files yourself and I would highly encourage submission of improvements to my designs! Just raise a pull request.

## Bill of Materials (BOM)

I've includes RS Components part numbers to make it easy to find/order components. Of course you can find them at many other retailers and can substiture parts for equlvilants. 

For some components its cheaper/easier to order from other places like Amazon. A good example of this is the ESP32 Module, which I was able to get four from [Amazon](https://www.amazon.co.uk/ESPRESSIF-4pcs-ESP32-WROOM-32-ESP32-Module/dp/B07DB9YP7Q/ref=sxts_sxwds-bia-wc-p13n1_0?cv_ct_cx=esp32+wroom&dchild=1&keywords=esp32+wroom&pd_rd_i=B07DB9YP7Q&pd_rd_r=fcf423e8-b64d-4a4a-ae2e-612935c0609e&pd_rd_w=ENfkQ&pd_rd_wg=3mf7Y&pf_rd_p=ba92afbe-09e9-4279-8d35-38afcfcf7154&pf_rd_r=VQH7G5C8T35AJVJTREVK&psc=1&qid=1600508846&sr=1-1-fdbae751-0fa5-4c0f-900b-865654896618) for the just over the price of one from RS. 

The display used is available on Amazon [here](https://www.amazon.co.uk/Digital-Voltage-Display-240%C3%97320-ILI9341/dp/B07QS6BCGK/) and from most chinese retails (e.g Aliexpress, Banggood, etc)

It pays to shop around but this list will help you get started.

### BOM For the display device logic board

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
|1|DB9 Female|Female|DB9|7873776|


### Other items (Cable, Display, Sensors, etc)

|Quantity|Part|Manufatrurer|Part Number|Description|Supplier Used|
|--------|----|------------|-----------|-----------|-------------|
|1|Display Module|Generic|ILI9341|2.8" SPI TFT LCD|[Amazon](https://www.amazon.co.uk/Digital-Voltage-Display-240%C3%97320-ILI9341/dp/B07QS6BCGK/)|
|1|4 Way Connector|Sumitomo|6187-4441|Plug for the HDS port on the bike|[AutoClick](https://www.auto-click.co.uk/6187-4441)|
|1|Temperature Sensor|Generic|DHT22|For measuring ambient temp & humiditiy|[Amazon](https://www.amazon.co.uk/AZDelivery-Temperature-Humidity-Raspberry-including/dp/B078SVZB1X/)|
|1|GPS Module|Generic||GPS for accurate speed, etc|[Amazon](https://www.amazon.co.uk/gp/product/B0783H7BLW/)|





This list matches the current revision of the board, and is like to change in future revisions.


## Planned improvements

* Fix the hole spacing!
* Flip the GPS and LCD pin headers so to mount the GPS on the front of the PCB and the LCD on the back to save space
* Switch to using one 5V switching regulator and then a 3.3V linear regulator to save complexity and cost.
* Breakout the TX, RX and GPIO0 directly on to the DB9 header
* Breakout an additional GPIO to the DB9 header and remove the expansion header
* Change the inductor footprint to match the inductors I am able to get
* Add power and status LEDs



 

