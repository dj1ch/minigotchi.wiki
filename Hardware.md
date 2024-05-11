# Hardware

[D1 Mini V4 ESP8266](https://www.amazon.com/QCCAN-Internet-ESP8266-Compatible-MicroPython/dp/B0B9XSNZXD/ref=sr_1_3?keywords=QCCAN-Internet-ESP8266-Compatible-MicroPython&sr=8-3)

Keep in mind it comes with two of them. It's best to keep one extra in case a board gets burnt out and/or lost. I don't think I can find a singular one. I believe this is a clone, so be sure to set this as the clone in the Arduino IDE board manager. 

### ESP32 Support

Use this [fork](https://github.com/Pwnagotchi-Unofficial/minigotchi-ESP32)

### Flipper Zero Support

It's 100% possible. We need to do the following:

- Solder pins to the D1 Mini ESP8266.
- We need to get this [adapter](https://www.tindie.com/products/justcallmekoko/flipper-zero-esp32-wemos-d1-mini-adapter/).
- Attach Minigotchi to the adapter then attach this all to the Flipper Zero.
- Read output from there with the USB to Serial bridge, make sure `5V on GPIO` is turned off.

![docs](https://archbee.imgix.net/3StCFqarJkJQZV-7N79yY/SnlXP2zIsJppwcA-JvIlx_monosnap-miro-2023-10-16-12-16-56.jpg)

This assumes that the minigotchi is wired correctly to the Flipper Zero. UART baud rate may need to be set manually.

### Pico Support

We have dropped support for the pico, as it turns out, the ESP8266 is a microcontroller itself. ESP8266's are far more reliable for something such as this. I can make progress in the future for the Pico, but for now, I will stick to the ESP8266. Please do not complain to me that there is no support for it, it's merely your problem that I don't want to support that microcontroller.

Furthermore, the Raspberry Pi Pico doesn't support any sort of low-level frame sending/modification, which is one of the core features of the minigotchi. Please get an ESP8266/ESP32 if you ever plan on building this project