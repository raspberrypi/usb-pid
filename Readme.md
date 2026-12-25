# Raspberry Pi USB product ID list

## Allocation
The USB-IF have given Raspberry Pi permission to sub-license the USB product ID values for its vendor ID (0x2E8A) since they are to be used on a common silicon component which will be used within a customer's product (the RP2040 silicon).  For each of the allocations we (Raspberry Pi) will have to apply to the USB-IF to agree this use.  This document then contains the full list of product IDs we have approved.

## Use of the IDs
Before filling in the form, please think about why you would like a separate ProductID.  In general, the only reason to require one is because Windows uses the product ID to select a vendor-specific driver for a USB device.  If you are not using a vendor specific driver and instead using a standard interface driver, such as the CDC interface (for serial devices) or a HID driver (keyboards, mice and touchscreens among others).  Please put that information into the form and we can create a standard PID to cover devices with that particular interface combination.

If you are using the standard VID/PID combination, you can still use the iManufacturer, iProduct and iSerial strings to determine and identify your particular device.  To see these on a Linux console just do 'lsusb -v' when your device is attached.

This is a common way of identifying a particular interface device (For example, the ARM CMSIS-DAP specification includes the ability to have 'CMSIS-DAP' in the product name).  This can then be used inside a udev script to control the product, here's an example from the OpenOCD sources:

```
# CMSIS-DAP compatible adapters
ATTRS{product}=="*CMSIS-DAP*", MODE="660", GROUP="plugdev", TAG+="uaccess"
```

So you can do really useful things like run your own scripts:
```
ATTRS{product}=="*MY-AWESOME-TOY*", MODE="660", GROUP="plugdev", TAG+="uaccess", RUN+="/usr/local/bin/my_script.sh"
```

Note, udev will be blocked during the running of the script, if you want to start some background process, your script should do something like `systemctl start my_service.service` to start a systemd service.

## Assignment

To create an assignment, go to the [application form](https://docs.google.com/forms/d/e/1FAIpQLSeaAkcxVD5xSgf-vFdZe7URqDeUhAo9Vx-17YZgtpXpeTHpVQ/viewform?usp=sf_link) filling in the relevant information.  If you would like to reserve an allocation before making a new product public, select that option and submit a pull request to change this document, adding your product when you are ready to go public (failure to do this will mean losing the allocation).

Vendor-ID = 0x2E8A

| Product ID | Company | Product Description | Product link |
| --- | --- | --- | --- |
| **Internal** | | | |
| 0x0003 | Raspberry Pi | Raspberry Pi RP2040 boot | [RP2040](https://www.raspberrypi.com/documentation/microcontrollers/microcontroller-chips.html#rp2040) |
| 0x0004 | Raspberry Pi | Raspberry Pi PicoProbe | Obsolete, see Debug Probe |
| 0x0005 | Raspberry Pi | Raspberry Pi Pico MicroPython firmware (CDC) | [MicroPython Firmware](https://micropython.org/download/?vendor=Raspberry%20Pi) |
| 0x0009 | Raspberry Pi | Raspberry Pi Pico SDK CDC UART | [Raspberry Pi Pico SDK](https://www.raspberrypi.com/documentation/pico-sdk/) |
| 0x000A | Raspberry Pi | Raspberry Pi Pico SDK CDC UART (RP2040) | [Raspberry Pi Pico SDK](https://www.raspberrypi.com/documentation/pico-sdk/) |
| 0x000B | Raspberry Pi | Raspberry Pi Pico CircuitPython firmware | [CircuitPython Downloads](https://circuitpython.org/downloads?q=Raspberry+Pi+Pico) |
| 0x000C | Raspberry Pi | Raspberry Pi Debug Probe | [Debug Probe](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html) |
| 0x000D | Raspberry Pi | Raspberry Pi USB3HUB ( USB2 hub part) | [USB 3 Hub](https://www.raspberrypi.com/documentation/accessories/usb.html#hub) |
| 0x000E | Raspberry Pi | Raspberry Pi USB3HUB ( USB3 hub part) | [USB 3 Hub](https://www.raspberrypi.com/documentation/accessories/usb.html#hub) |
| 0x000F | Raspberry Pi | Raspberry Pi RP2350 boot | [RP2350](https://www.raspberrypi.com/documentation/microcontrollers/microcontroller-chips.html#rp2350) |
| 0x0010 | Raspberry Pi | Raspberry Pi 500 QMK keyboard firmware | https://github.com/raspberrypi/vial-qmk |
| 0x0011 | Raspberry Pi | Raspberry Pi 500+ QMK keyboard firmware | https://github.com/raspberrypi/vial-qmk |
| 0x0012 | Raspberry Pi | | |
| 0x0013 | Raspberry Pi | Raspberry Pi USB Ethernet gadget | |
| 0x0014 | Raspberry Pi | | |
| 0x0015 | Raspberry Pi | | |
| 0x0030 | Raspberry Pi | Raspberry Pi USB 3.0 Flash Drive | [Flash Drive](https://www.raspberrypi.com/documentation/accessories/usb.html#flashdrive) |
| **Commercial** ||||
| **0x1000 - 0x1fff** ||||
| 0x1000 | Cytron Technologies | Cytron Maker Pi RP2040 | https://www.cytron.io/p-maker-pi-rp2040 |
| 0x1001 | Pimoroni | Picade 2040 | http://pimoroni.com/picade2040 |
| 0x1002 | Pimoroni | Pimoroni Pico Lipo (4MB) | https://shop.pimoroni.com/products/pimoroni-pico-lipo |
| 0x1003 | Pimoroni | Pimoroni Pico Lipo (16MB) | https://shop.pimoroni.com/products/pimoroni-pico-lipo |
| 0x1004 | Reserved 2 ||| 
| 0x1005 | Melopero S.r.l.s. | Melopero Shake RP2040 | https://www.melopero.com/melopero-shake-rp2040 | 
| 0x1006 | Invector Labs AB | Challenger 2040 | https://site.invector.se/produkt/challenger-2040/ |
| 0x1008 | Pimoroni | Pimoroni PGA2040 | https://shop.pimoroni.com/products/pga2040 | 
| 0x1009 | Pimoroni | Pimoroni Interstate 75 | https://pimoroni.com/i75 |
| 0x100a | Pimoroni | Pimoroni Plasma 2040 | https://pimoroni.com/plasma2040 |
| 0x100b | Invector Labs AB | Challenger RP2040 LTE | https://ilabs.se/product/challenger-rp2040-lte/ |
| 0x100c | Tranquility IT Inc. | CNC Control Pendant | https://www.madewithcnc.com/products/hand-held-console-for-tormach-path-pilot-cnc-machines |
| 0x100d | Invector Labs AB | Challenger NB RP2040 WiFi | https://ilabs.se/product/challenger-nb-rp2040-wifi/ |
| 0x100E | Adafruit Industries LLC | Raspberry Pi Zero | https://circuitpython.org/board/raspberrypi_zero/ |
| 0x100f | Cytron Technologies | Cytron Maker Nano RP2040 | https://www.cytron.io/p-maker-nano-rp2040 |
| 0x1010 | Invector Labs AB | RPICO32 | |
| 0x1011 | Melopero S.r.l. | Melopero Cookie RP2040 | https://melopero.com/melopero-cookie-rp2040 |
| 0x1012 | Adafruit Industries LLC | Raspberry Pi CM4 IO | https://circuitpython.org/board/raspberrypi_cm4io |
| 0x1013 | Adafruit Industries LLC | Raspberry Pi 4 | https://circuitpython.org/board/raspberrypi_pi4b |
| 0x1014 | Adafruit Industries LLC | Raspberry Pi CM4 | https://circuitpython.org/board/raspberrypi_cm4 |
| 0x1015 | Adafruit Industries LLC | Raspberry Pi Zero 2W | https://circuitpython.org/board/raspberrypi_zero2w |
| 0x1016 | Pimoroni Ltd | Pimoroni Tiny 2040 (2MB) | https://pimoroni.com/tiny2040 |
| 0x1017 | Pimoroni Ltd | Pimoroni Automation 2040 W | https://pimoroni.com/automation2040w |
| 0x1018 | Pimoroni Ltd | Pimoroni Inky Frame 5.7" | https://shop.pimoroni.com/products/inky-frame-5-7 |
| 0x1019 | Pimoroni Ltd | Pimoroni Motor 2040 | https://pimoroni.com/motor2040 |
| 0x101A | Pimoroni Ltd | Pimoroni Servo 2040 | https://pimoroni.com/servo2040 |
| 0x101B | Pimoroni Ltd | Pimoroni Badger 2040 | https://pimoroni.com/badger2040 |
| 0x101E | Adafruit Industries | Raspberry Pi Zero W | https://circuitpython.org/board/raspberrypi_zero_w/ |
| 0x101F | Waveshare Electronics | RP2040-Zero | https://www.waveshare.com/rp2040-zero.htm |
| 0x1020 | Waveshare Electronics | RP2040-Plus | https://www.waveshare.com/rp2040-plus.htm |
| 0x1021 | Waveshare Electronics | RP2040-LCD-0.96 | https://www.waveshare.com/rp2040-lcd-0.96.htm |
| 0x1022 | Reserved | | |
| 0x1023 | Invector Labs AB | Challenger RP2040 LoRa | https://ilabs.se/product/challenger-rp2040-lora/ |
| 0x1025 | Lone Dynamics Corporation | M?sli USB Pmod | https://machdyne.com/product/musli-usb-pmod/ |
| 0x1026 | ELECFREAKS TECHNOLOGY | Pico:ed | https://www.elecfreaks.com/picoed.html |
| 0x1027 | WIZnet Co., Ltd. | W5100S-EVB-Pico | https://docs.wiznet.io/Product/iEthernet/W5100S/w5100s-evb-pico |
| 0x1028 | WIZnet Co., Ltd. | WizFi360-EVB-Pico | https://docs.wiznet.io/Product/Open-Source-Hardware/wizfi360-evb-pico |
| 0x1029 | WIZnet Co., Ltd. | W5500-EVB-Pico | https://docs.wiznet.io/Product/iEthernet/W5500/w5500-evb-pico |
| 0x102A | Input Integrity | Lossless Adapter | https://www.input-integrity.com/ |
| 0x102B | Input Integrity | Slippi latency tester | https://www.input-integrity.com/ |
| 0x102C | Invector Labs AB | Challenger RP2040 WiFi/BLE | https://ilabs.se/challenger-rp2040-wifi-ble-datasheet/ |
| 0x102D | Invector Labs AB | Challenger RP2040 SD/RTC | https://ilabs.se/challenger-rp2040-sd-rtc-datasheet/ |
| 0x102E | Jinan  Yuandi Instrument Equlpment Co.,Ltd | YD-RP2040 | https://www.aliexpress.com/item/1005004004120604.html?spm=5261.ProductManageOnline.0.0.25234edfWXVdRg |
| 0x102F | 20XX Corp | B0XX | https://b0xx.com |
| 0x1030 | maxsol gmbh | RF-ID Reader | www.maxsol.de |
| 0x1031 | maxsol gmbh | RF-ID Reader | www.maxsol.de |
| 0x1032 | Invector Labs AB | Challenger RP2040 SubGHz | https://ilabs.se/challenger-rp2040-subghz-rfm69hcw-datasheet/ |
| 0x1035 | LightWare Optoelectronics (Pty) Ltd | LightWare Lidar | https://lightwarelidar.com/collections/lidar-rangefinders |
| 0x1037 | Electronic Cats | Hunter Cat NFC | https://github.com/ElectronicCats/BomberCat |
| 0x1038 | i4M technologies GmbH | nemi Link USB Receiver | https://nemi.one/en/products.html |
| 0x1039 | Waveshare Electronics | RP2040-LCD-1.28 | https://www.waveshare.com/rp2040-lcd-1.28.htm |
| 0x103A | Waveshare Electronics | RP2040-One | https://www.waveshare.com/rp2040-one.htm |
| 0x103B | FAST Pinball, LLC | FAST Pinball Controller | https://fastpinball.com/products/controllers/neuron/ |
| 0x103C | FAST Pinball, LLC | FAST Pinball Audio | https://fastpinball.com/products/audio/audio-interface/ |
| 0x103D | FAST Pinball, LLC | FAST Pinball Expansion | https://fastpinball.com/products/expansion/71/ |
| 0x103E | FAST Pinball, LLC | FAST Pinball Display | https://fastpinball.com/products/display/rgb-dmd/ |
| 0x103F | Electronic Cats | BomberCat | https://electroniccats.com/store/bombercat/ |
| 0x1040 | Invector Labs AB | Challenger RP2040 NFC | https://ilabs.se/challenger-rp2040-nfc-datasheet/ |
| 0x1041 | BridgeTek Pte Ltd | IDM2040-7A | https://brtchip.com/ic-module/product/idm2040-7a/ |
| 0x1042 | Interact Labs | TACT | https://www.interact-labs.com/ |
| 0x1043 | Newsan | Archi | [Archi kids](https://archikids.com.ar/documentacion) |
| 0x1044 | Waveshare Electronics | Power Management HAT (B) | https://www.waveshare.com/power-management-hat-b.htm |
| 0x1045 | Velocitronics Motion Systems, Inc. | Vms LX4e Laser Controller | Not assigned yet |
| 0x1046 | WIZnet Co., Ltd. | W6100-EVB-Pico | https://docs.wiznet.io/Product/iEthernet/W6100/w6100-evb-pico |
| 0x1048 | NULLBITS LLC | nullbits Bit-C PRO RP2040 | nullbits.co/bit-c-pro |
| 0x1049 | HondaRulez's Garage | ECUTamer MicroEMU | ecutamer.com |
| 0x104A | boardsrc | Blok | https://boardsource.xyz/store/628b95b494dfa308a6581622 |
| 0x104B | Datanoise UG (haftungsbeschr?nkt) | PicoADK | https://github.com/DatanoiseTV/PicoADK-Firmware-Template |
| 0x104C |  Advanced Design Technology co.,ltd. | COSMO-Pico | https://pico.cosmo-edtech.jp/ |
| 0x104D |  MaxxStick Controllers | MaxxStick R3 | https://maxxstick.com |
| 0x104E | Spectra GmbH & Co. KG | CDC / HID device |  |
| 0x104F | Pimoroni Ltd | Pimoroni Badger 2040 W | https://shop.pimoroni.com/products/badger-2040-w |
| 0x1050 | Open Gadgets LLC | Pixelcade | http://pixelcade.org |
| 0x1051 | SOELPEC TEKNOLOJI LTD. STI. | SOELPEC - Spectra XR |  |
| 0x1052 | Invector Labs AB | Challenger RP2040 UWB | https://ilabs.se/challenger-rp2040-uwb-datasheet/ |
| 0x1053 | Dahl Design | DDC controller software | https://github.com/andreasdahl1987/DahlDesignDDC |
| 0x1054 | SOELPEC TEKNOLOJI LTD. STI. | SOELPEC - XR-5 Display |  |
| 0x1055 | Waveshare Electronics | RP2040-ETH | https://www.waveshare.com/rp2040-eth.htm |
| 0x1056 | Waveshare Electronics | RP2040-GEEK | https://www.waveshare.com/rp2040-geek.htm |
| 0x1057 | Waveshare Electronics | RP2040-Touch-LCD-1.28 | https://www.waveshare.com/product/rp2040-touch-lcd-1.28.htm |
| 0x1058 | Pimoroni Ltd | Pimoroni Plasma Stick 2040 W | https://shop.pimoroni.com/products/plasma-stick-2040-w |
| 0x1059 | Pimoroni Ltd | Pimoroni Pico DV Demo Base for Pico | https://shop.pimoroni.com/products/pimoroni-pico-dv-demo-base |
| 0x105A | Pimoroni Ltd | Pimoroni Pico DV Demo Base for Pico W | https://shop.pimoroni.com/products/pimoroni-pico-dv-demo-base |
| 0x105B | Pimoroni Ltd | Pimoroni Yukon | pimoroni.com/yukon |
| 0x105D | AND!XOR LLC | DC31 5N4CK3Y 7R | Github to be released late August due to sensitivity |
| 0x105E | Breadstick Innovations | Raspberry Breadstick | https://github.com/mrangen/RP2040-Breadstick |
| 0x105F | Invector Labs AB | Challenger RP2040 WiFi6/BLE | https://ilabs.se/challenger-rp2040-wifi6-ble-datasheet/ |
| 0x1060 | splitkb.com | Liatris | https://splitkb.com/products/liatris |
| 0x1061 | Robins Tools | Pixel Pump | https://robins-tools.com |
| 0x1063 | Pajenicko s.r.o. | Picopad / Picopad Wifi | picopad.eu |
| 0x1064 | Union Dynamic | Jackal | https://jtagjackal.io |
| 0x1065 | WallyWare, inc | MICROpi |  |
| 0x1067 | WisdPi | Ardu2040M | https://www.wisdpi.com/products/ardu2040m-rp2040-arduino-style-dev-board |
| 0x1069 | Zoid Technology | Matrix | https://zoid.com.au/matrix/ |
| 0x106A | WisdPi | WisdPi Tiny RP2040 | https://www.wisdpi.com/products/wisdpi-tiny-rp2040-a-tiny-cool-rp2040-dev-board-with-4mb-flash |
| 0x106B | Protexa SA de CV | XLAB CoreControl | https://xlabhq.com/2021/10/12/core-control/ |
| 0x106C | Protexa  |  | https://xlabhq.com/2021/10/12/core-control/ |
| 0x106D | SEKISUI KINZOKU CO., LTD | KATO EC-1 | https://www.kato-special.com/ec-1 |
| 0x106E | Life Imaging Services GmbH | MFC-DAQ01 | https://www.lifeimagingservices.com/products/ |
| 0x106F | L'atelier d'Arnoz | DudesCab |  |
| 0x1071 | Cytron Technologies | Cytron Maker Uno RP2040 | https://www.cytron.io/p-maker-uno-rp2040 |
| 0x1072 | Maple Computing, LLC | Elite-Pi | https://keeb.io/products/elite-pi-usb-c-pro-micro-replacement-rp2040 |
| 0x1073 | Brad?n Lane STUDIO | DCKids Badge | Gitlab - The hardware will released August 2024 |
| 0x1074 | Cytron Technologies | Cytron EDU PICO | https://www.cytron.io/p-edu-project-and-innovation-kit-for-pico-w |
| 0x1075 | ACustomArcade LLC | PicoCTR | https://acustomarcade.com |
| 0x1076 | Hel-Wacht Holding GmbH | Lift eye-P Mini | https://www.lifteyep.com/ |
| 0x1077 | Incredivation LLC | IncrediDAQ 100 | Not active yet but will be a sub-page of https://incredivation.com/ |
| 0x1078 | Hel-Wacht Holding GmbH | Stella Mini | https://www.my-stella.com/ |
| 0x1079 | GermanGamingSupplies | VPinIO |  |
| 0x107B | Invector Labs AB | Connectivity RP2040 LTE/WIFI/BLE | https://ilabs.se/connectivity-rp2040-lte-wifi-ble-datasheet/ |
| 0x107C | Hrvoje Cavrak | DeskHop | https://github.com/hrvach/deskhop |
| 0x107D | Haute ?cole d'ing?nierie et d'architecture | Picomo | https://go.heia-fr.ch/picomo |
| 0x107E | Cytron Technologies | Cytron EDU PICO 2 | https://www.cytron.io/p-edu-pico2 |
| 0x107F | x-pantion | Croco Gameboy Cartridge | https://github.com/shilga/rp2040-gameboy-cartridge-firmware |
| 0x1080 | PiKVM LTD | PiKVM Switch Multiport Extender | https://pikvm.org/products/#pikvm-switch |
| 0x1081 | Pimoroni Ltd | Inky Frame 7.3" | https://shop.pimoroni.com/products/inky-frame-7-3 |
| 0x1082 | Lost Cause Photographic, LLC | GPI Controller Mk. 1 | https://lostcause.photo/projects/controlroom/ |
| 0x1083 | Waveshare Electronics | RP2040-PiZero | https://www.waveshare.com/RP2040-PiZero.htm |
| 0x1084 | Waveshare Electronics | RP2040-Tiny | https://www.waveshare.com/RP2040-Tiny.htm |
| 0x1085 | Waveshare Electronics | RP2040-Matrix | https://www.waveshare.com/RP2040-Matrix.htm |
| 0x1086 | Waveshare Electronics | RP2040-BLE | https://www.waveshare.com/rp2040-ble.htm |
| 0x1087 | Waveshare Electronics | PICO-Cam-A | https://www.waveshare.com/pico-cam-a.htm |
| 0x1088 | Supercritical Ltd | Redshift 6 | https://supercriticalsynthesizers.com/redshift6/ |
| 0x1089 | FH Aachen University of Applied Sciences | RP2040 Lauchpad | https://github.com/Terstegge/rp2040-launchpad-PCB |
| 0x108A | SOELPEC TEKNOLOJI LTD. STI. | SOELPEC - Spectra LT | www.soelpec.com |
| 0x108B | YNO Engineering Ltd | Late Mate | https://late-mate.com/ |
| 0x108D | Phase Sim Racing | ICD62 Board | No website yet |
| 0x108E | Velocitas Imperium | VI-CWBB | https://velocitasimperium.com/products/vi-cwbb-project |
| 0x108F | ACustomArcade LLC | AGC-4P | https://acustomarcade.com |
| 0x1090 | Wee Noise Makers | Noise Nugget 2040 |  |
| 0x1091 | Bridgetek Pte Ltd | IDM2040-43A | https://brtchip.com/product/idm2040-43a/ |
| 0x1092 | Limit Labs | Glyph | https://www.satisfye.com/products/glyph-base?variant=43804156199074 |
| 0x1093 | Cytron Technologies | Cytron IRIV IO Controller | https://www.cytron.io/p-iriv-io-controller |
| 0x1094 | Velocitas Imperium | NOVA Evo | https://velocitasimperium.com/products/nova-evo-project |
| 0x1095 | Udo Munk |  | https://github.com/udo-munk/RP2040-GEEK-80 |
| 0x1096 | Cytron Technologies | Cytron MOTION 2350 Pro | https://www.cytron.io/p-motion-2350-pro |
| 0x1098 | Pimoroni Ltd | Picade Max Input | https://shop.pimoroni.com/products/picade-max |
| 0x1099 | Pimoroni Ltd | Picade Max Audio | https://shop.pimoroni.com/products/picade-max |
| 0x109C | Cytron Technologies | Cytron SUMO:BIT | https://www.cytron.io/p-sumo-bit |
| 0x109D | Velocitas Imperium | VI-LAPTIMER | https://velocitasimperium.com/products/vi-laptimer |
| 0x109E | WIZnet Co., Ltd. | W5100S-EVB-Pico2 | https://wiznet.io/products/evaluation-boards/w5100s-evb-pico2 |
| 0x109F | WIZnet Co., Ltd. | W5500-EVB-Pico2 | https://wiznet.io/products/evaluation-boards/w5500-evb-pico2 |
| 0x10A0 | WIZnet Co., Ltd. | W6100-EVB-Pico2 | https://wiznet.io/products/evaluation-boards/w6100-evb-pico2 |
| 0x10A1 | GRAMCTRL LLC | GRAM Slim Smash | https://gramctrl.com/products/gram-slim-smash |
| 0x10A2 | Pimoroni Ltd | Pimoroni Tiny FX | https://shop.pimoroni.com/products/tinyfx |
| 0x10A3 | Pimoroni Ltd | Pimoroni Pico Plus 2 | https://shop.pimoroni.com/products/pimoroni-pico-plus-2 |
| 0x10A4 | Pimoroni Ltd | Pimoroni Tiny 2350 | https://shop.pimoroni.com/products/tiny-2350 |
| 0x10A5 | Pimoroni Ltd | Pimoroni Plasma 2350 | https://shop.pimoroni.com/products/plasma-2350 |
| 0x10A6 | Pimoroni Ltd | Pimoroni PGA2350 | https://shop.pimoroni.com/products/pga2350 |
| 0x10A8 | icedragon.io | snek board | https://icedragon.io/snek/ |
| 0x10A9 | COMFILE Technology, Inc. | CFHEADER | https://comfiletech.com/field-i-o/cfheader-cfnet-header-module/ |
| 0x10AA | KeyForge | Macropad device | https://keyforge.tech/product/macropad-mk-01/ |
| 0x10AB | Velocitas Imperium | B5-DDU | https://velocitasimperium.com/products/b5-ddu-project |
| 0x10AC | Velocitas Imperium | B7-DDU | https://velocitasimperium.com/products/b7-ddu-project |
| 0x10AD | ZELLMECHANIK DRESDEN GmbH | AcCellerator | https://zellmechanik.com |
| 0x10AE | Datanoise | PicoADK v2 (RP2350) | https://datanoise.shop/products/picoadk-v2 |
| 0x10AF | Sting Alleman |  | There's none - this is a small batch of custom made products |
| 0x10B0 | Waveshare Electronics | RP2350-Zero | https://www.waveshare.com/rp2350-pizero.htm |
| 0x10B1 | Waveshare Electronics | RP2350-Plus | https://www.waveshare.com/rp2350-plus.htm |
| 0x10B2 | Waveshare Electronics | RP2350-Tiny | https://www.waveshare.com/rp2350-tiny.htm |
| 0x10B3 | Waveshare Electronics | RP2350-LCD-1.28 | https://www.waveshare.com/rp2350-lcd-1.28.htm |
| 0x10B4 | Waveshare Electronics | RP2350-Touch-LCD-1.28 | https://www.waveshare.com/rp2350-touch-lcd-1.28.htm |
| 0x10B5 | Waveshare Electronics | RP2350-One | https://www.waveshare.com/rp2350-one.htm |
| 0x10B6 | Waveshare Electronics | RP2350-GEEK | https://www.waveshare.com/rp2350-geek.htm |
| 0x10B7 | Waveshare Electronics | RP2350-LCD-0.96 | https://www.waveshare.com/rp2350-lcd-0.96.htm |
| 0x10B8 | ALS | PROG-001-3300 | - |
| 0x10B9 | PicoScratch | PicoScratch MINT | https://www.picoscratch.de/mint |
| 0x10BA | StratoRise Ltd | SRGS | https://stratorise.com |
| 0x10BB | StratoRise Ltd | SRFCS | https://stratorise.com |
| 0x10BC | Velocitas Imperium | VI-296BB | https://velocitasimperium.com/products/bb-296 |
| 0x10BD | Pimoroni Ltd | Pimoroni Pico Plus 2 W | https://shop.pimoroni.com/products/pimoroni-pico-plus-2-w |
| 0x10BE | Pimoroni Ltd | Pimoroni Tiny FX W | https://shop.pimoroni.com/products/tiny-fx-w |
| 0x10BF | Pimoroni Ltd | Pimoroni Plasma 2350 W | https://shop.pimoroni.com/products/plasma-2350-w |
| 0x10C0 | Pimoroni Ltd | Pimoroni Explorer | https://shop.pimoroni.com/products/explorer |
| 0x10C1 | Music Thing modular  | Workshop Computer | https://www.musicthing.co.uk/workshopsystem/ |
| 0x10C2 | CND Enginnering | CND Engineering Porsche RSR | - |
| 0x10C3 | Waveshare Electronics | RP2350-ETH | https://www.waveshare.com/RP2350-ETH.htm |
| 0x10C4 | Haute ?cole d'ing?nierie et d'architecture | Picomo V3 | go.heia-fr.ch/picomo |
| 0x10C6 | Hand Held Legend, LLC | Hoja Gamepad | |
| 0x10C7 | Wings Systems Monoprosopi EPE | StitchPort | www.wingssystems.com/stitchport |
| 0x10C8 | KoJackCustoms | JackBoard |  |
| 0x10C9 | Velocitas Imperium | VI-LMDH | https://velocitasimperium.com/products/vi-lmdh |
| 0x10CA | MM WORKSHOP | GP2040-CE Combat Unit Board P1 | https://mmwork.shop/boutique/combat-unit-board/ |
| 0x10CB | MM WORKSHOP | GP2040-CE Combat Unit Board P2 | https://mmwork.shop/boutique/combat-unit-board/ |
| 0x10CC | Halibut Electronics | HaliKey MIDI | https://electronics.halibut.com/product/halikey/ |
| 0x10CD | Halibut Electronics | HaliKey Pro | https://electronics.halibut.com/product/halikey/ |
| 0x10CE | 25keys | ALETH42 | https://25keys.com/aleth42/ |
| 0x10CF | Velocitas Imperium | Equus 296 GTX | https://velocitasimperium.com/products/equus-296-gt3 |
| 0x10D0 | The Hack Foundation, DBA Hack Club | Orpheus Pico | orpheuspico.hackclub.com |
| 0x10D2 | Simracing-PC | SPC Button Plate | https://simracing-pc.de/en/2025/03/17/diy-project-super-budget-button-plate-with-leds/ |
| 0x10D4 | WIZnet Co., Ltd. | W55RP20 | https://wiznet.io/products/ionic-chips/w55rp20 |
| 0x10D5 | Bastl s.r.o. | Kastle 2 | https://bastl-instruments.com/instruments |
| 0x10D6 | Marvin Kross ma.kro Software | I4E Flight Sim Interface | no link yet, estimated to be released Q3-2025 to Q1-2026 |
| 0x10D7 | Rabbit Hole Computing |  | https://zuluscsi.com |
| 0x10D8 | Music Thing Ltd  | Music Thing Radio Music  | https://www.musicthing.co.uk/Radio-Music/ (page will be upgraded when the RP2040 version is launched, replacing this Teensy version)  |
| 0x10D9 | icedragon.io | stac2  | https://icedragon.io/stac2/ |
| 0x10DA | ACustomArcade LLC | AGC2P-Coleco | https://acustomarcade.com |
| 0x10DB | Velocitas Imperium | P8W-DDU | https://velocitasimperium.com/products/p8w-ddu |
| 0x10DC | Velocitas Imperium | VI-RSR | https://velocitasimperium.com/products/vi-rsr |
| 0x10DD | Hand Held Legend | 1. GC Ultimate| https://handheldlegend.com/products/gc-ultimate-controller |
| 0x10DF | Hand Held Legend, LLC | ProGCC | https://handheldlegend.com/products/progcc-kit-wireless-wired-bundle |
| 0x10E0 | Bonziri/BZL | FireBird | https://booth.pm/ja/items/4934916 |
| 0x10E1 | TwentyOne Performance | 21R-P1X | https://twentyoneperformance.com |
| 0x10E2 | KODAI Racing | KODAI - MF1 | https://kodairacing.com |
| 0x10E3 | WallyWare, inc. | CROSSplate | https://pi-plates.com/product/crossplate/ |
| 0x10E5 | AndGAMER Inc. | PS4 FireBird | https://voidgaming.jp/products/ps4firebird |
| 0x10E4 | un-Creatrix | OHIS Kiss Modules | https://ohis-radio-kiss-adapter.readthedocs.io/en/latest/# (This will soon be an available product for sale just pending Release Candidate Validation) |
| 0x10E6 | Witine Limited | USB HSM | Custom products |
| 0x10E7 | WIZnet Co., Ltd. | W6300-EVB-Pico | https://wiznet.io/products/evaluation-boards/w6300-evb-pico |
| 0x10E8 | WIZnet Co., Ltd. | W6300-EVB-Pico2 | https://wiznet.io/products/evaluation-boards/w6300-evb-pico2 |
| 0x10EA | H. Diebold GmbH & Co. | Digital Pullforcegauge | https://www.hsk.com/produkte/messtechnik/ |
| 0x10EB | SOELPEC TEKNOLOJI LTD. STI. | SOELPEC - Terra LX |  |
| 0x10EC | Soldered Electronics d.o.o. | Soldered NULA Max RP2350 | We are still working on it! It should be https://soldered.com/product/nula-max-rp2350/ |
| 0x10ED | OGMAVision LLC | OpenOGMA Filter Wheel | https://getogma.com/products/OFW52i |
| 0x10EE | Amken LLC. | Crea8  |  |
| 0x10EF | SOELPEC TEKNOLOJI LTD. STI. | SOELPEC - XR-7 Display |  |
| 0x10F0 | Kage Games Limited | Ant64-ICP | http://ant64.com/icp |
| 0x10F1 | Dark Bio AG | Ark I | |
| 0x10F2 | simplexion GmbH | FADEC | https://continentaldiesel.com/cd-135/ |
| 0x10F4 | Canarin | Canarin Fub | in fabrication yet |
| 0x10F5 | Kinoshita Laboratory | Kinoshita Lab's products | ONE OF THE EXAMPLE: https://github.com/kinoshita-lab/StemsMIDI |
| 0x10F7 | Flight Deck DIY | G1000 NXi | https://flightdeckdiy.com/products/g1000-nxi-plug-and-play-glass-cockpit-for-msfs-2024?variant=45056364839110 |
| 0x10F8 | Svalboard LLC | Svalboard Lightly | www.svalboard.com |
| 0x10F9 | Nominalogic | AM Dongle | |
| 0x10FC | Daniel Ritchie | Reachy Mini Eyes | http://brainwavecollective.ai/~reachymini/eyes |
| 0x10FD | Pico Keys | pico-hsm | https://www.picokeys.com |
| 0x10FE | Pico Keys | pico-fido | https://www.picokeys.com |
| 0x10FF | Pico Keys | pico-openpgp | https://www.picokeys.com |
| 0x1100 | Pimoroni Ltd | Badger 2350 (Badgeware) | https://shop.pimoroni.com/products/badger-2350 |
| 0x1101 | Pimoroni Ltd | Tufty 2350 (Badgeware) | https://shop.pimoroni.com/products/tufty-2350 |
| 0x1102 | Pimoroni Ltd | Blinky 2350 (Badgeware) | https://shop.pimoroni.com/products/blinky-2350 |
| 0x1103 | Abrantix.com | axusbio | https://www.abrantix.com |
| 0x1104 | Wiens Synefex GmbH | SynConnect SmartCable | synefex.de |
| 0x1105 | 5z6p Instruments | 5z6p's human interface devices | Example: https://5z6p.com/products/meias/ |
| 0x1106 | VibeMic | VibeMic | https://vibemic.io |
| 0x1107 | Texas Instruments | USB-TMC SCPI Interface (RP2040) |  |
| 0x1108 | Icebound Flame LLC | Rotatrix Trackball | https://rotatrix.com |
| 0x1109 | Hayden Hansson | Consofy | https://github.com/features-not-bugs/consofy  (private until first release) |
| 0x110B | DIOPTIC GmbH | DIOPTIC USB DEVICE | https://www.dioptic.de/ |
| 0x110C | KODAI Racing | KODAI - AM2 | https://kodairacing.com |
| 0x110D | Invector Labs AB | Challenger+ RP2350 NB-IoT | https://ilabs.se/product/challenger-rp2350-nb-iot |
| 0x110E | Piedoux bv | Translational Joystick | www.icarusgear.com |
| 0x110F | DarrenMC | DarrenMC System Infomation Display | No website yet |
| 0x1110 | Outer Plane Solutions B.V. | Conex audio | t.b.d. |
| 0x1111 | Grayze Dynamics | GD Round DDU Display |  |
| 0x1112 | M2D2 Ltd | Midulate Mini | https://m2d2.co.uk/products/midulate-mini |
| 0x1113 | Apodemus B.V. | Apodemus BatMic |  |
| 0x1114 | Apodemus B.V. | Apodemus BatRecorder |  |
| 0x1115 | Optimized Robotics LLC. | DeltaTrack | https://www.kickstarter.com/projects/deltatrackv1/discrete-mechatronic-delta-track |
| 0x1116 | SecuringHardware.com | Xiaomao | https://github.com/tigard-tools/xiaomao |
| 0x1117 | SecuringHardware.com | OpenTaxus | https://github.com/OpenTaxus/opentaxus |
| 0x1119 | KODAI Racing | KODAI - GZ | https://kodairacing.com/ |
| 0x111A | Apodemus B.V. | Apodemus Griff |  |
| 0x111B | SebiTronik |  | sebitronik.de |
| 0x111C | magic multi media GmbH | Remote Bridge MiniKey |  |
| 0x111D | Self | Bat Detector 384 | https://www.pippyg.com |
| 0x111E | Hubei Quanrong E-Commerce Co., Ltd. |  |  |
| 0x1120 | Sundial Labs | TLM-110 | https://www.sundiallabs.tech/products/tlm-110-light-flicker-meter?variant=44431835496534 |
| 0x1121 | KEEB LABORATORY | omni kbd | https://mass-work.github.io/omni_kbd_hp/ |
| 0x1123 | PCB Cupid | Glyph Mini 2040 | https://shop.pcbcupid.com/product/gdm001 |
| 0x1124 | VoicAs | DeskPressor | https://voicas.audio/ |
| 0x1125 | TEILE Elektronik MIB GmbH | Schwarzonator |  |
| 0x1126 | Audio System Germany | IQ-Series | still in development, will be published later this year |
| 0x1127 | Ocean Dreams Instruments | 2Step | https://oceandreaming.com/modules/2step |
| 0x1128 | PCBCupid | Glyph 2040 | https://shop.pcbcupid.com/ |
| 0x112A | McNetic GmbH & Co. KG | Alpha | mcnetix.de |
| 0x112B | Flake & Blade Robotics Design Inc. | ProtoV MINI | https://protov.app |
| 0x112C | ZebbeBa | Crafted Unique Simracing Products |  |
| 0x112D | medion GmbH | Iconic Arcade | https://www.iconicarcade.com |
| 0x112F | Cytron Technologies | Maker Sumo RP2350 Controller | Will send through email later |
| 0x1130 | Certificate Services LLC | Marquee SAS Interface |  |
| 0x1131 | Certificate Services LLC | Marquee Cabinet Board |  |
| 0x1132 | Household Labs LLC | Household Range | https://householdrange.com/ |
| 0x1133 | Yuki Sato (individual developer) | OctGear |  https://studio-juh.github.io/octgear/ |
| 0x1134 | COMFILE Technology | CUBLOC2 | TBD |
| 0x1135 | Yawn Labs UG | doppio | wwwn.yawn-labs.com |
| 0x1137 | Robins Tools | Pixel Pump 2 | https://robins-tools.com |
| 0x1136 | Lightmix DMX | Lightmix L1 |  |
| 0x1138 | Orange Music Electronic Co Ltd | ODAC-1 | TBD - Update when released |
| 0x1139 | IKALOGIC | AT1000 | https://ikalogic.com/test-sequencers/at1000/intro/ |
| 0x113A | Kelo Guo (individual developer) |  magicKey63 | https://github.com/keloGuo/magicKey63FW |
| 0x113B | AB-Tools GmbH | KeyNub USB-C License Dongle | https://www.keynub.com |
| 0x113C | InteliWEAR LLC | SidePulse | https://sidepulse.io |
| 0x113D | Bastl s.r.o. | Neo Trinity 1999 MIDI Expander | https://bastl-instruments.com/instruments |
| 0x113F | Solu??es e Instrumenta??es Avan?adas | TupanexOne | https://www.gaugit.com.br/rid.html |
| 0x1141 | Fortresspay Technology Ltd | Oculex Lock Controller | www.fortresspaytech.com |
| 0x1144 | TKSLOTTY | RP2040 PC Fan & ARGB Controller | https://tkslotty.github.io/TKSLOTTY-WaterCoolingDevice/ |
| 0x1145 | Intech Studio kft | Grid | https://intech.studio/us/products/grid |
| 0x1146 | WallyWare, inc. | ETHERplate | https://wp.me/P79mRF-3jk |
| 0x1147 | ColdStart Cockpits | Flight Sim Panel | https://coldstartcockpits.com/ <-- webiste, im currently developing the product and doing testing, i want to actually test the implementation before i ship products therefore no products are currently live |
| 0x1148 | Fade Audio LLC | FADE | www.fade.audio |
| 0x1149 | CardToolz | Q_ACK | [NFC/ISO7816 SmartCard emulation and tracing research tool](https://github.com/CardToolz) |
| 0x114A | MASAO??? | MASAO LAB Truck Wheel Controller | https://www.youtube.com/@masao0015 |
| 0x114B | AB-Tools GmbH | KeyNub USB-C HSM | https://www.keynub.com/hsm/ |
| 0x114D | CB Developments Limited (T/A Opito) | Mini Sign |  |
| 0x114E | RaceLYNQ | WheelBridge Racing Adapter | https://racelynq.com |
| 0x1150 | Vibz-it | Vibz Wristband | https://vibz.show/ |
| 0x1151 | FORCE EFFECT LIMITED | Rao | Www.forceeffect.co.uk/products/rao |
| 0x1152 | WallyWare, inc. | BRIDGEplate2 | https://pi-plates.com/bridgeplate |
| 0x1155 | Velocitas Imperium | VI-LMP2 | https://velocitasimperium.com |
| 0x1154 | GETAIL DESIGN S.R.L.S. | G3 |  |
| 0x1157 | Charles Breedlove | Night Owl m1 |  |
| 0x1158 | WallyWare, inc. | MODplate | https://wp.me/P79mRF-3jC
| 0x115C | Forward Education Inc. | Breakout Board V3 | https://forwardedu.com/breakoutboardv3 |
| 0x115B | JG3PUP | Si473x Radio Ver6 | https://github.com/jg3pup/Si473xRadio_Ver6 |
| 0x115D | zxkmm | Pinquisitor | https://pinquisitor.zxkmm.com |
| 0x115F | Strive Project | Equinox | https://moonyard.dev |
| 0x1160 | Elehobica | S/PDIF USB Capture | https://www.tindie.com/products/elehobica/spdif-usb-capture-hi-res-96-khz24-bit-toslink/ |
| 0x1163 | Gimson Robotics Ltd | GR-SYNC2 | https://gimsonrobotics.co.uk/gr-sync2 |
| 0x1164 | Scout Recorder | Scout R1 | https://scoutrecorder.com/ |
| 0x1166 | Horesh Studios LLC | OpenSkyhawk Gateway | https://openskyhawk.github.io/OpenSkyhawk/hardware/base-boards/ |
| 0x1167 | Cryptic Squid Two Ltd | Strata | https://fenlandpedals.com |
| 0x116B | djwinter |  | https://github.com/djwinter29-oss/PicoUart |
| 0x116C | djwinter | PicoPWM | https://github.com/djwinter29-oss/PicoPWM |
| 0x116D | NGrav Beschriftungssysteme GmbH | ngrav engraving system | https://ngrav.eu/de/produkte/ |
| 0x1170 | monode-sign | QUADRA | https://monode-sign.com/quadra |
| 0x1172 | wonkystuff ltd. | fluxMEMORY | https://wonkystuff.co.uk/fluxmemory-h.html and https://wonkystuff.co.uk/fluxmemory.html |
| 0x1175 | AlphaElements Inc. | Pochi-DIO |  |
| 0x1178 | 3D Printed Controller Systems | 3DPCS Controller | https://threepieces.net/ |
| 0x1179 | Taptile | Dialect | https://trytaptile.com |
| 0x117A | TR Fight Stick LLC | Kraken Arcade Spinner | https://www.trfightstick.com/store/kraken-arcade |
| 0x117B | SOELPEC TEKNOLOJI LTD. STI. | SOELPEC - ARCHE Control Module |  |
| 0x117C | THD-Labs | Tangerine Automation Interface | https://thd-labs.ca/shop/products/tangerine-automation-interface-for-ssl-e-g |
| 0x117D | THD-Labs | METERZ | https://thd-labs.ca/shop/products/tangerine-automation-interface-for-ssl-e-g#/products/tangerine-meterz-for-ssl |
| 0x117E | DILETTA | Control Board |  |
| 0x1180 | DMX Pro Sales, LLC | DMX Core Pico 2 | https://dmxcore.com/pico |
| 0x1181 | Opito | Multiprotocol Adapter |  |
| 0x1184 | Microelectronica | KB Buzz Adapter |  |
| 0x1185 | Vector 3D Ltd | AD5 | https://vector3d.shop |
| 0x1186 | COMFILE Technology, Inc. | SADARI |  |
| 0x1187 | Codeminders Limited | tinyTiming Go | https://tinytiming.com |
| 0x1188 | Codeminders Limited | tinyLoop USB | https://tinytiming.com |
| 0x1189 | UNIT ELECTRONICS SERVICES MX S.A. DE C.V. | UNIT Pulsar RP2350A Sense | https://uelectronics.com/producto/pulsar-rp2350a-sense-imu-microfono-unit-devlab/ |
| 0x118A | Sygnov | Sygnov RC Decoder | https://sygnov.jp |
| 0x118E | Nerd-Sniped | Masso CNC Wireless MPG Controller | https://nerd-sniped.com |
| 0x118F | IBL Core | Zeitgeist |  |
| 0x1191 | TNK LAB CO., LTD. | TNK Scope | https://tnklab.co.th/products/product_tnk_scope.html |
| 0x1192 | Learnweaver Pty Ltd | USB HID game controller / keyboard / MIDI with a CDC serial config interface (4 PIDs, one per USB mode) |  |
| 0x1194 | Slick Development, Inc. | valdo Patch | https://valdoaudio.com |
| 0x1196 | D&T inc. | LM-S100 | Not available yet. We will provide the product link by email once it is published. |
| 0x1197 | Goney Global Industries Oy | Undertow | https://www.ferryislandmodular.com/products/undertow |
| 0x1199 | Flighthouse Engineering LLC | High Frequency Magnet Controller | https://github.com/rohanFHE/HFMC |
| 0x119A | James O'Hare | FS-2 | https://dubresearch.github.io/?product=fs2 |
| 0x119F | AutomataNexus LLC | NexusTap USB | NexusTap.AutomataNexus.com |
| 0x119B | Out of Sim (Trgovina po internetu, Luka Bizjak Out of Marbles, s.p.) | Out of Sim Collective X1 | https://outofsim.com/product/collective-x1-head/ |
| 0x11A2 | Retro Frog | PICOPAK SMS |  |
| 0x11A3 | XingJue | OneGrid | https://onegrid.506173.com/ |
| 0x11A4 | HAITrace LAB | USB to multi-protocol device |  |
| 0x11A7 | Anastasios Kaltakis | PlugnPwn | https://plugnpwn.io |
| 0x11A8 | Sensory Electronics Limited | Companion LTE | https://www.sensoryelectronics.com |
| 0x11AA | WolfSmart.IO LLC | WolfKeyHID | https://hid.wolfsmart.io |
| 0x11B2 | number025 | QuizPad |  |
| 0x11B4 | edge-records | Super PadLink V - Multitap-compatible SNES Controller USB Adapter | https://gitlab.com/edge-records/super-padlink-v
| 0x11B5 | Tracesense | Tracesense Data Logger | https://tracesense.io/ |
| 0x11B7 | FibreCode GmbH | FC450 |  |
| 0x11B8 | Yuri Tominaga(individual developer) | Pico2UltraHiResUSBDDC | https://github.com/ArqAlice/Pico2UltraHiResUSBDDC |
| 0x11BB | Tevrik Nigeria Limited (RC 9838023) | Tevrik | https://tevrik.org |
| 0x11BC | Scitus Solutions Ltd. | Scitus Post-Quantum Key | https://scitus.ca/services/post-quantum/key |
| 0x11BD | Prodical Solutions & Consulting LLC | ALICE |  |
 |
