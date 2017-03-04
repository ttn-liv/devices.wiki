# Overview

This piece is going to take you through sourcing and setting up your PyCom LoPy to send and receive data via The Things Network. 

# Sourcing the LoPy

First off, find yourself a LoPy. The spec. for the device [here](https://www.pycom.io/product/lopy/). Essentially it's a newer flavour of the ESP8266, the ESP32, running [Micropython](http://micropython.org/) with support for [LoRa](https://www.lora-alliance.org/What-Is-LoRa/Technology), WiFi and Bluetooth BLE.

At the time of writing there are a couple of devices available on eBay e.g. [here](http://www.ebay.co.uk/itm/Pycom-Expansion-Board-2-0-with-2-LoPy-1-0-/162411924022?hash=item25d0814a36:g:I1UAAOSwSlBYtEzw) (£20). There are notes on the LoPy site which seem to indicate you can damage your LoPy LoRa radio if you operate it without an antenna so you may wish to ensure you purchase this at the same time. Kit with antenna is available [here](http://www.ebay.co.uk/itm/Pycom-Expansion-Board-2-0-LoPy-1-0-LoRa-Antena-Kit-/272472179128?var=&hash=item3f709b81b8:m:mV5N0JUuQBbHJFUiR7JAT-w) although at £85 it is overpriced so hunt around.

# Connecting things up

This [page](https://www.thethingsnetwork.org/docs/devices/lopy/) over at The Things Network is a good starting point.

Whilst there are a various pages out there telling you to connect up your antenna it's harder to find the details on where exactly you have to connect it (!). There are two connectors on the LoPy and the LoRa antenna connector is beside the RGB LED and the button. The other connector is for the WiFi antenna.

# Upgrading the Firmware

LoRa is a sub-GHz radio technology based on Direct Sequence Spread Spectrum ([DSSS](http://www.semtech.com/images/datasheet/an1200.22.pdf)). It operates on different frequencies in different parts of the world. In the UK we're predominantly on 868MHz for The Things Network although other frequencies such as 433MHz may be supported in the future. For TTN road map see [here](https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies).

LoPy firmware is built for the appropriate frequency in your location, which is why the firmware updater asks you for your location. As this is the TTN-Liv Wiki we're focussed on the EU and thus 868MHz.

Take a look at the [Getting Started](https://docs.pycom.io/pycom_esp32/pycom_esp32/getstarted.html#firmware-upgrades)guide over at PyCom for details on how to upgrade the firmware.
