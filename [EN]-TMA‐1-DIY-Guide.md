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

## Overview of the PCB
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
|STM32F407VET6 DEV board|U1|1|[eBay](https://www.ebay.com/itm/192632387359) ($19.87)<br>[Aliexpress 1](https://ko.aliexpress.com/item/1005002761029797.html) ($12.96)<br>[Aliexpress 2](https://ko.aliexpress.com/item/4000311704641.html) ($12.06)||
|2*40 2.54mm pin header socket|U1|2|[eBay](https://www.ebay.com/itm/223639906407) ($3.42)|This is for install STM32 dev board on the PCB without soldering.<br>Actually it needs 2*24 pins only, so cut it to fit the dev board.|
|MP1584EN 3.3V DC-DC converter|U3|1|[eBay 1](https://www.ebay.com/itm/234848653579) ($9.99 / 10)<br>[eBay 2](https://www.ebay.com/itm/385792557193) ($3.53)<br>[Aliexpress 1](https://ko.aliexpress.com/item/32341006065.html) ($1.5)<br>[Aliexpress 2](https://ko.aliexpress.com/item/1005004374742315.html) ($3.55 / 5)|There are two types of the converter: adjustable and fixed output voltage.<br>We need 3.3V output. So, please purchase 3.3V fixed type or set the adjustable type to output 3.3V using DMM.|
|MOLEX 5569-24A Main I/O connector|J1|1||You can use 5566-24A too.|
|MOLEX 5557-24R Main I/O connector plug||1|||
|MOLEX 5557-24R Main I/O connector plug terminal||30|||
|5mm LED|D1-D6|6|-|Choose the color at your preference.|
|1/4W LED series resistor|R1-R6|6|-|Supply voltage of D1-D6 LEDs is 3.3V.<br>Choose the proper resistance per LED color.<br>[LED Series Resistor Calculator](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-led-series-resistor)<br>Approximately 100 ~ 330Ω will fit.|
|1/4W power voltage measure resistor<br>9.1kΩ, 1.3kΩ|R23, R24|2|-|These are 1/8 voltage dividers to measure the LV voltage.<br>One 9.1k and one 1.3k resistor is needed.|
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
|1/4W 2.7kΩ I2C pull-up resistor|R41, R42|2|-||
|1*40 2.54mm pin header socket|U2|1~2||This is for install ESP32 dev board on the PCB without soldering.<br>Dev board has 38 pins, so you can cut one socket into 2 pieces.|
|EN 10uF capacitor|C1|-|-|This is a capacitor for ESP32 firmware upload without pressing EN button.|

ESP32 Dev board must be installed in the direction of the USB port heads upward. Also, watch out for the polarity of the `C1` cap.

<br>

## 2-3. CAN section
This is a list of components to activate the CAN bus traffic monitoring.

|Component|PCB marking|Quantity|Product link|Notes|
|:---:|:-:|:-:|:----|:-----:|
|SN65HVD230 CAN Transceiver 모듈|U8|1개|[알파마이크로](https://smartstore.naver.com/misoparts/products/5262031124) (₩1,380)<br>[Aliexpress](https://ko.aliexpress.com/item/1005005900120480.html) (₩2,500)|모듈 윗면과 아랫면의 핀 이름이 다른 경우가 있습니다.<br>IC칩이 있는 부분이 아래를 향하도록 장착하면 됩니다.<br>120Ω 종단 저항이 붙어 있으니 유의하여 사용합니다.<br>종단저항이 버스의 다른 곳에 이미 구성되어 있다면 인두로 제거합니다.|
|CAN 버스 토글 스위치|SW1|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=2689929) (₩660)|데이터로거를 차량 CAN 버스에서 분리할 수 있도록 하는 스위치입니다.<br>트랜시버의 120Ω 종단 저항을 제거하지 않고 스위치를 끄면 CAN 버스에서 에러가 발생합니다.<br>사용하지 않을 경우, 각 열의 가운데와 아래쪽 핀을 합선시키면 됩니다.|

**CAN 트랜시버는 칩셋이 있는 쪽이 기판 아랫면을 향하도록 장착합니다.** 가끔 트랜시버 앞/뒷면 실크스크린이 잘못 인쇄된 경우가 있으니 유의하여 장착합니다.

(페이지 상단 완성품 이미지의 트랜시버도 사진에 보이는 면의 실크스크린이 잘못 인쇄된 제품입니다.)

<br>

## 2-4. DIGITAL 영역
8채널 디지털 신호 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|2N3904 범용 NPN 트랜지스터|Q1-Q8|8개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1609) (₩50)<br>[엘레파츠](https://www.eleparts.co.kr/goods/view?no=72335) (₩40)|핀 피치가 1.27mm이 아니라 2.54mm인 Wide TO-92 풋프린트입니다.|
|1/4W 1kΩ 입력전류제한 및 풀업 저항|R7-R22|16개|-||

<br>

## 2-5. ANALOG 영역
4채널 아날로그 신호 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|1/4W 전압 분배 저항|R25-R32|8개|-|직접 자신의 차량에 맞게 저항값을 계산하여 장착합니다.|

STM32의 ADC 최대 입력 전압은 3.3V입니다. 입력할 신호의 전압에 따라 적절한 저항값을 선정하세요.

5V 아날로그 신호를 입력하는 경우 홀수 번호 저항에 470Ω, 짝수 번호 저항에 910Ω을 사용하면 됩니다.

다른 전압을 사용하는 경우, 최대 전압이 3.3V가 되도록 저항값을 계산합니다.

`입력 저항 * (짝수 번호 저항값) / (홀수 번호 저항값 + 짝수 번호 저항값) = 3.3` 이 되도록 하면 됩니다.

<br>

## 2-5. PULSE 영역
4채널 휠 스피드 모니터링(디지털 파형 주기 측정) 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|LM393P/LM393N 비교기(DIP-8)|U4, U5|2개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=9650188) (₩230)<br>[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1058886) (₩550)|8핀 스루홀(DIP-8) 풋프린트입니다.|
|1/4W 레퍼런스 전압 분배 저항|R35, R36|2개|-|LM393 비교기의 -단자에 입력되는 레퍼런스 전압 분배기입니다.<br>각자 입력할 신호의 구분 전압에 맞게 계산하여 사용합니다.|
|1/4W 1kΩ 풀업 저항|R33-R38|4개|-||

다양한 전압의 펄스를 0V / 3.3V로 만들어 STM32가 측정할 수 있도록 하는 비교기 회로입니다.

HIGH / LOW를 구분하는 기준 전압을 `R35`와 `R36`으로 전압 분배하여 비교기의 -입력에 사용합니다.

기준 전압을 1V~1.1V로 하려는 경우 R35에 680Ω, R36에 330Ω 저항을 사용합니다.

직접 기준 전압을 설정하려는 경우 `기준 전압 = 3.3 * R36 / (R35 + R36)` 입니다.

<br>

## 2-6. ACCELEROMETER 영역
ADXL345 3축 가속도 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|ADXL345 가속도 센서 모듈|U6|1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1279459) (₩2,200)<br>[엘레파츠](https://www.eleparts.co.kr/goods/view?no=3039995) (₩6,500)|길쭉하고 양쪽에 핀이 달린 모듈을 사야 합니다.<br>한쪽에만 6-8개의 핀이 있는 GY-291과 헷갈리지 않도록 주의합니다.|
|1/4W 2.7kΩ I2C 풀업 저항|R39, R40|2개|-||

가속도 센서는 기판에 적힌 핀 이름과 센서에 적힌 핀 이름이 일치하도록 방향에 유의하여 장착합니다.

<br>

## 2-7. GPS 영역
NEO-6M/7M GPS 위치 정보 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|NEO-6M/7M GPS 모듈|U7|1개|[알파마이크로 NEO-6M](https://smartstore.naver.com/misoparts/products/5533550162) (₩3,500)<br>[디바이스마트 NEO-6M](https://www.devicemart.co.kr/goods/view?no=1321968) (₩5,000)<br>[디바이스마트 NEO-7M](https://www.devicemart.co.kr/goods/view?no=10895400) (₩13,000)|NEO-6M이나 NEO-7M이나 거의 차이가 없어 둘 다 사용 가능니다.<br>모듈 아랫면에 안테나가 부착된 제품은 사용할 수 없습니다.<br>기본 제공되는 외장 안테나는 사용하지 않습니다.|
|SMA to UMCC 케이블|-|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=3821400) (₩6,600)|NEO-6/7M 모듈의 기본 안테나 대신 외장 안테나를 사용하기 위한 케이블입니다.|
|외장 GPS 안테나|-|1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=14870400) (₩8,800)|NEO-6/7M 모듈의 기본 안테나 대신 사용하는 외장 안테나입니다.|

<br>

# 3. 펌웨어 업로드
하드웨어를 모두 제작했다면 장비에 펌웨어를 업로드해야 합니다. 

펌웨어를 빌드하고 업로드하는 방법은 [TMA-1 설정 도구 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-%EC%84%A4%EC%A0%95-%EB%8F%84%EA%B5%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하여 진행합니다.