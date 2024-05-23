Monolith is a DIY datalogger project where each user needs to build their own hardware.

This guide explains how to build the hardware and upload the firmware of the TMA-1 datalogger.

# 1. PCB
The PCB of the TMA-1 is designed with the KiCAD 7.0 and is a key component to build your hardware.

If you want to use the modified PCB of your own, you can download the circuit diagram and PCB artwork at [device/hardware](https://github.com/luftaquila/monolith/tree/main/device/hardware).

Download the [PCB gerber file](https://github.com/luftaquila/monolith/blob/main/device/hardware/gerber/gerber.zip) and order the sample PCB.

* [PCBWay](https://www.pcbway.com/QuickOrderOnline.aspx) (MOQ 5, $39.72)
* [JLCPCB](https://jlcpcb.com/) (MOQ 5, $11.00)

These sites support online order placement by uploading the gerber file. Just choose your PCB color and order it.

> The prototype of the Monolith TMA-1 was sponsored by PCBWay.

<br>

## Overview
![image](https://raw.githubusercontent.com/wiki/luftaquila/monolith/main/kicad/TMA-1.svg)

![image](https://github.com/luftaquila/monolith/assets/17094868/12549aa7-956e-427c-8acb-b95493dd59a4)

![image](https://github.com/luftaquila/monolith/assets/17094868/062e846b-619e-4b5e-a784-63690c4cd73f)

### Feature Areas
TMA-1 can activate each feature individually to reduce the build cost.

Each area of the feature is marked on the PCB. (**TELEMETRY**, **CAN**, **DIGITAL**, **ANALOG**, **PULSE**, **ACCELEROMETER**, **GPS**)

For not using features, you don't need to install the components on the PCB. You can just disable the feature in the TMA-1 Configuration Tool.

### Resistors
The predefined resistance values are marked on the footprint of each resistor. If there is no value on the footprint, it means that you should calculate your proper resistance.

These resistors that need your calculations are only on the **ANALOG** section(R25-R32) and the **PULSE** section(R35, R36).

<br>

# 2. BOM (Bill of Materials)
This is a list of components that need to be installed on the PCB.

* Marked quantity is the minimal quantity for the build.
* Marked price is the approximate value at the point of this guide was written.

I'm from South Korea and have no idea which sites other countries are using to purchase electronic components. I found out that some modules popular in our country are not popular in other countries.

Hence, I attached the exact product links from eBay and Aliexpress. Popular components such as resistors, capacitors and comparators(LM393) are not linked.

It costs approximately $75 to build one TMA-1 in South Korea. I have no idea about other countries.

<br>

## 2-1. Essential Components

This is a list of essential components to run the TMA-1.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|PCB|-|1|[JLCPCB](https://jlcpcb.com/) ($18)|Price of 5 PCBs, which is MOQ.|
|STM32F407VET6 DEV board|U1|1|[eBay](https://www.ebay.com/itm/192632387359) ($19.87)<br>[Aliexpress](https://aliexpress.com/item/1005001579853052.html?sourceType=620) ($9.99)|If you have coins, you can purchase the Aliexpress one at about $8.2! (This is a coin shop link. You can take 18% additional discount when you click "Buy Now", instead of adding it to the cart.)|
|2*40 2.54mm pin header socket|U1|2|[eBay](https://www.ebay.com/itm/223639906407) ($3.42)|This is for install STM32 dev board on the PCB without soldering.<br>Actually it needs 2*24 pins only, so cut it to fit the dev board.|
|MP1584EN 3.3V DC-DC converter|U3|1|[eBay 1](https://www.ebay.com/itm/234848653579) ($9.99 / 10)<br>[eBay 2](https://www.ebay.com/itm/385792557193) ($3.53)<br>[Aliexpress 1](https://ko.aliexpress.com/item/32341006065.html) ($1.5)<br>[Aliexpress 2](https://ko.aliexpress.com/item/1005004374742315.html) ($3.55 / 5)|There are two types of the converter: adjustable and fixed output voltage.<br>We need 3.3V output. So, please purchase 3.3V fixed type or set the adjustable type to output 3.3V using DMM.<br>⚠️Please keep in mind that if the output voltage is not 3.3V, the boards may destroyed.⚠️|
|MOLEX 5569-24A Main I/O connector|J1|1||You can use 5566-24A too.|
|MOLEX 5557-24R Main I/O connector plug||1|||
|MOLEX 5557-24R Main I/O connector plug terminal||30|||
|5mm LED|D1-D6|6|-|Choose the color at your preference.|
|1/4W LED series resistors|R1-R6|6|-|Supply voltage of D1-D6 LEDs is 3.3V.<br>Choose the proper resistance per LED color.<br>[LED Series Resistor Calculator](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-led-series-resistor)<br>Approximately 100 ~ 330Ω will fit.|
|1/4W power voltage measure resistors<br>9.1kΩ, 1.3kΩ|R23, R24|2|-|These are 1/8 voltage dividers to measure the LV voltage.<br>One 9.1k and one 1.3k resistor is needed.|
|1*3 2.54mm pin header|J2|1||This is a UART header for DEBUG output.|
|STLink v2||1|[eBay](https://www.ebay.com/itm/381374717427) ($3.85)<br>[Aliexpress](https://ko.aliexpress.com/item/32860702733.html) ($2.19)|This is a hardware debugger used to upload the firmware to the TMA-1.|
|UART to USB converter||1|[eBay](https://www.ebay.com/itm/394202095590) $(2.25)<br>[Aliexpress](https://ko.aliexpress.com/item/32805174179.html) ($2.35)|This is used for reading DEBUG UART output and synchronizing RTC of the TMA-1.|

Refer to the image of the TMA-1 at the top of the guide and install MP1584EN 3.3V converter in the proper direction.

STM32 Dev board should be installed in the direction of the SD card slot heads top.

<br>

## 2-2. TELEMETRY section
This is a list of components to activate the telemetry feature.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|NodeMCU-32S ESP32 Dev Board|U2|1|[eBay](https://www.ebay.com/itm/145157025095) ($5.32)<br>[Aliexpress](https://ko.aliexpress.com/item/1005001636295529.html) ($4.3)|Choose `Type C` in eBay and `ESP32 CP2102 TYPE-C` option in Aliexpress.<br>This is a product without mounting holes at the corner of the PCB. Watch out the similar products like ESP32-devkit.|
|1/4W 2.7kΩ I2C pull-up resistors|R41, R42|2|-||
|1*40 2.54mm pin header socket|U2|1~2||This is for install ESP32 dev board on the PCB without soldering.<br>Dev board has 38 pins, so you can cut one socket into 2 pieces.|
|EN 10uF capacitor|C1|-|-|This is a capacitor for ESP32 firmware upload without pressing EN button.|

ESP32 Dev board must be installed in the direction of the USB port heads upward. Also, watch out for the polarity of the `C1` cap.

<br>

## 2-3. CAN section
This is a list of components to activate the CAN bus traffic monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|SN65HVD230 CAN Transceiver Module|U8|1|[eBay](https://www.ebay.com/itm/311976212040) ($2.71 / 2)<br>[Aliexpress](https://ko.aliexpress.com/item/1005001868558551.html) ($1.86)|Module must be installed in the direction of IC to face downward of the PCB.<br>Please be aware of the pre-installed 120Ω termination resistor. If there are already all termination resistors present on the bus, you must remove the module's one.|
|CAN bus toggle switch|SW1|1개|[eBay](https://www.ebay.co.uk/itm/184680998969) ($5.7 / 3)<br>[Aliexpress](https://ko.aliexpress.com/item/1877637567.html) ($31.4 / 100)|This is a toggle switch to detach the TMA-1 from the CAN bus.<br>This is a small version of MTS-202, which is SMTS-202.<br>If you don't need this, short the middle and bottom pins of each column to skip it.|

The product image of TMA-1 has a CAN transceiver with the wrong silkscreen printed. Ignore the silkscreen text of the transceiver and focus on the chip direction.

<br>

## 2-4. DIGITAL section
This is a list of components to activate the 8-channel digital signal monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|2N3904 general purpose NPN TR|Q1-Q8|8||This is a Wide TO-92 footprint which has 2.54mm pin pitch, instead of 1.27mm of TO-92.|
|1/4W 1kΩ current-limit and pull-up resistors|R7-R22|16|-||

<br>

## 2-5. ANALOG section
This is a list of components to activate the 4-channel analog signal monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|1/4W voltage divide resistors|R25-R32|8|-|Calculate your own resistor values.|

Maximum input voltage of the STM32's ADC is 3.3V. Set the proper resistance to divide the input signal voltage level.

If you are using 5V analog signal, set 470Ω on the odd number marked resistors and 910Ω on the even number marked resistors.

If you are using somewhat else voltage, set the divide resistors that makes max voltage to 3.3V.

You can decide it by `Max input voltage * (even number resistor value) / (odd number resistor value + even number resistor value) = 3.3`.

<br>

## 2-5. PULSE section
This is a list of components to activate the 4-channel wheel speed sensor(digital pulse period) monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|LM393P/N Comparator(DIP-8)|U4, U5|2||Note that this component has a 8-pin through-hole(DIP-8) footprint.|
|1/4W reference voltage divide resistors|R35, R36|2|-|This resistors set the reference voltage to LM393 comparator's - pole.<br>Calculate your own values refers to your sensor's reference voltage.|
|1/4W 1kΩ pull-up resistors|R33-R38|4|-||

This is a comparator circuit that can make various voltage pulse signals to 0V / 3.3V for STM32.

The reference voltage for LM393 that distinguishes the HIGH / LOW is set by `R35` and `R36`.

If you want to set the reference voltage to 1V~1.1V, set R35 to 680Ω and R36 to 330Ω.

If you want to decide your own, use `reference voltage = 3.3 * R36 / (R35 + R36)`.

<br>

## 2-6. ACCELEROMETER section
This is a list of components to activate the ADXL345 3-axis acceleration monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|ADXL345 accelerometer module|U6|1개|[eBay](https://www.ebay.com/itm/403091466221) ($1.99)<br>[Aliexpress](https://ko.aliexpress.com/item/32914311980.html) ($1.5)|This is a long, both-sided 10 pins module.<br>Watch out not to confused with the GY-291, which as one-sided 6-8 pins.|
|1/4W 2.7kΩ I2C pull-up resistors|R39, R40|2|-||

Install the accelerometer in the direction that the pin name silkscreens on the PCB match with the sensor's silkscreens.

<br>

## 2-7. GPS section
This is a list of components to activate the NEO-6/7M GPS monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|NEO-6M/7M GPS Module|U7|1개|[eBay](https://www.ebay.com/itm/394159061487) ($3.41)<br>[Aliexpress](https://ko.aliexpress.com/item/4000552089963.html) ($2.05)|Both NEO-6M and NEO-7M are ok.<br>But you cannot use products that have antenna *attached* below the module.<br>The stock antenna provided with the module will not be used.|
|SMA to UMCC cable|-|1개|[Adafruit](https://www.adafruit.com/product/851) ($3.95)|This is a cable to use standard GPS/GNSS antennas instead of the stock NEO-6/7M antennas.|
|external GPS antenna|-|1개|[eBay](https://www.ebay.com/itm/182584625174) ($3.44)|This is a replacement of stock NEO-6/7M antenna.<br>You can use any GPS/GNSS antenna with SMA male connector.|

<br>

# 3. Firmware Upload
If you finished building the hardware, the next step is uploading firmware to your TMA-1.

You can refer to the [TMA‐1 Configuration Tool Guide](https://github.com/luftaquila/monolith/wiki/%5BEN%5D-TMA%E2%80%901-Configuration-Tool-Guide) to build and upload the firmware to the TMA-1.