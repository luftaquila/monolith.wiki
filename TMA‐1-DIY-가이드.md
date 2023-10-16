모노리스는 직접 하드웨어를 제작하여 사용하는 DIY 데이터로거 프로젝트입니다.

TMA-1 데이터로거 하드웨어를 제작하고, 펌웨어를 업로드하여 사용하는 방법을 설명합니다.

# 1. PCB
TMA-1을 제작하려면 먼저 기판이 있어야 합니다. TMA-1의 회로와 PCB는 KiCAD 7.0으로 설계되었습니다.

[PCB 거버 파일](https://github.com/luftaquila/monolith/blob/main/device/hardware/gerber/gerber.zip)을 다운받은 후, PCB 업체에 샘플 PCB를 주문할 수 있습니다.

* [PCBWay](https://www.pcbway.com/QuickOrderOnline.aspx) (최소 5장, $39.72)
* [JLCPCB](https://jlcpcb.com/) (최소 5장, $11.00)

위 업체들은 사이트에 거버 파일을 업로드하면 자동으로 견적이 나오고 온라인으로 주문이 가능합니다. 세부 설정은 건드릴 필요 없이 PCB 색상만 골라서 주문하면 됩니다.

또는 이미 제작된 PCB를 [여기](https://smartstore.naver.com/luftaquila/products/9276108157)에서 구매할 수 있습니다.

직접 기판을 수정해 사용하고 싶다면 [device/hardware](https://github.com/luftaquila/monolith/tree/main/device/hardware)에서 설계 파일을 다운받을 수 있습니다.

## 1.1 기판 둘러보기
![image](https://github.com/luftaquila/monolith/assets/17094868/12549aa7-956e-427c-8acb-b95493dd59a4)

### 1.1.1 기능별 영역
모노리스는 제작 비용을 최소화하기 위해 기능을 선택적으로 활성화할 수 있도록 개발되었습니다.

각 기능을 담당하는 영역이 PCB에 표시되어 있습니다. (**TELEMETRY**, **CAN**, **DIGITAL**, **ANALOG**, **PULSE**, **ACCELEROMETER**, **GPS**)

사용하지 않는 기능은 부품을 장착할 필요가 없으며 설정 도구에서 해당 기능을 비활성화하기만 하면 됩니다.

### 1.1.2 저항
저항값이 정해져 있는 저항은 기판 풋프린트에 해당 저항값이 적혀 있습니다. 풋프린트에 숫자가 없다면 각자 설계에 맞는 적절한 저항값을 정해 장착하면 됩니다.

값을 직접 정해야 하는 저항들은 **ANALOG** 영역(R25-R32)과 **PULSE** 영역(R35, R36) 에만 있습니다.


# 2. BOM (Bill of Materials)
TMA-1 기판에 사용되는 부품 목록입니다.

* 표시된 수량은 제작에 필요한 최소 수량입니다. 실제로는 보다 여유롭게 구매하세요
* 가격은 글 작성 시점의 대략적인 가격입니다. 제작 비용을 가늠하기 위한 용도로만 사용하세요.
* 알리익스프레스 제품만 배송비를 포함한 가격입니다.

## 2-0. BOM 리스트
아래 모든 부품들을 담아놓은 BOM 리스트입니다.

최대한 많은 부품을 엘레파츠에서 담고, 일부 없는 부품은 디바이스마트에서 담았습니다.

가격차가 2배 이상인 부품은 다른 곳에서 담았습니다.

|항목|판매처|가격|배송비|계|링크|
|:--:|:---:|:--:|:---|:---:|:---:|
|PCB|JLCPCB|$11.00|$6.98 (E-express)|$18 (약 ₩24,000)|[JLCPCB](https://jlcpcb.com/)|
|STM32F407 개발보드|Aliexpress|₩16,500|₩0|₩16,500|[Aliexpress](https://ko.aliexpress.com/item/4000311704641.html?gatewayAdapt=glo2kor)|
|여러 부품|엘레파츠|₩25,000|₩2,700|₩27,700|[엘레파츠 BOM 리스트](https://www.eleparts.co.kr/bom/share?pj_seq=E3L8J7VG6&hseq=XYUE4BI3)|
|여러 부품|디바이스마트|₩14,740|₩2,700|₩17,440|[가속도 센서 1개](https://www.devicemart.co.kr/goods/view?no=1279459)<br>[GPS 안테나 1개](https://www.devicemart.co.kr/goods/view?no=14870400)<br>[메인 커넥터 1개](https://www.devicemart.co.kr/goods/view?no=26951)<br>[커넥터 플러그 1개](https://www.devicemart.co.kr/goods/view?no=22713)<br>[커넥터 터미널 30개](https://www.devicemart.co.kr/goods/view?no=3938)|
|여러 부품|알파마이크로|₩9,280|₩3,000|₩12,280|[DC-DC 컨버터](https://smartstore.naver.com/misoparts/products/5356716694)<br>[CAN 트랜시버](https://smartstore.naver.com/misoparts/products/5262031124)<br>[GPS 모듈](https://smartstore.naver.com/misoparts/products/5533550162)<br>[STLink v2](https://smartstore.naver.com/misoparts/products/5263743411)<br>[UART to USB 컨버터](https://smartstore.naver.com/misoparts/products/5832238977)|

최저가 부품 구성 합계: **약 ₩80,000**  
(PCB 기판 스마트스토어, NodeMCU-32S Aliexpress 구매 시)

## 2-1. 필수 부품

TMA-1을 구성하는 필수 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|STM32F407VET6 개발보드|U1|1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1326905) (₩40,700)<br>[Aliexpress 1](https://ko.aliexpress.com/item/1005002761029797.html?gatewayAdapt=glo2kor) (₩18,000)<br>[Aliexpress 2](https://ko.aliexpress.com/item/4000311704641.html?gatewayAdapt=glo2kor) (₩16,500)|Aliexpress 2번은 신규 가입 할인 시 ₩11,300<br>국내와 해외 가격차가 2배가 넘으니 해외에서 미리 사 둡시다.|
|2열 80핀 핀헤더 소켓|U1|2개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=8948) (₩950)|STM32 개발보드를 PCB에 장착하는데 필요합니다.<br>실제로는 2*24핀만 필요하니 잘라서 사용하세요|
|MP1584EN 3.3V DC-DC 컨버터|U3|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=4105031) (₩4,200)<br>[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1321132) (₩2,200)<br>[알파마이크로](https://smartstore.naver.com/misoparts/products/5356716694) (₩580)<br>[Aliexpress](https://ko.aliexpress.com/item/1005003880292594.html?gatewayAdapt=glo2kor) (₩700)|디바이스마트와 알파마이크로 제품은 3.3V 고정이 아닌 가변 타입입니다.<br>가변저항 돌리면서 멀티미터로 3.3V 맞춰 놓고 사용하면 됩니다.|
|MOLEX 5569-24A Main I/O 커넥터|J1|1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=26951) (₩1,500)|[5566-24A](https://www.devicemart.co.kr/goods/view?no=358)를 사용해도 됩니다.|
|MOLEX 5557-24R Main I/O 커넥터 플러그||1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=22713) (₩550)||
|MOLEX 5557-24R Main I/O 커넥터 터미널||30개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=3938) (₩1,650)||
|5mm LED|D1-D6|6개|아무데서 아무거나|색깔은 취향에 맞게 골라 저항값만 맞춰 사용하면 됩니다.<br>개인적으로 [확산형 5mm 고휘도 LED](https://www.eleparts.co.kr/goods/brand?brand_code=3195)를 좋아합니다.|
|1/4W LED 전류제한 저항<br>100Ω|R1-R6|6개|아무데서 아무거나|D1-D6 LED 공급 전압은 3.3V입니다.<br>LED 색깔별 전압강하에 맞게 적절한 저항값을 선정합니다.<br>[LED 직렬 저항 계산기](https://www.digikey.kr/ko/resources/conversion-calculators/conversion-calculator-led-series-resistor) / 대충 100Ω 박으면 얼추 됩니다.|
|1/4W 전원 전압 측정 저항<br>9.1kΩ, 1.3kΩ|R23, R24|총 2개|아무데서 아무거나|LV 전압을 측정하는 전압 분배 저항입니다.<br>1/8 전압 분배 회로로, 각각 9.1k, 1.3k 저항을 사용해야 합니다.<br>STM32가 3.3V MCU이므로, 최대 26.4V까지 측정할 수 있습니다.|
|2.54mm 헤더 핀|J2|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=4767) (₩150)|DEBUG 출력이 나오는 UART 헤더핀입니다.<br>3핀만 잘라서 쓰면 됩니다.|
|STLink v2||1개|[알파마이크로](https://smartstore.naver.com/misoparts/products/5263743411) (₩2,490)|TMA-1에 펌웨어를 업로드하는데 사용되는 하드웨어 디버거입니다.|
|UART to USB 컨버터||1개|[알파마이크로](https://smartstore.naver.com/misoparts/products/5832238977) (₩1,330)|TMA-1의 DEBUG UART 출력을 읽고, RTC를 동기화하는데 사용되는 컨버터입니다.|

## 2-2. TELEMETRY 영역 부품
텔레메트리 실시간 무선 계측 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|NodeMCU-32S Lua ESP32 개발보드|U2|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=12788080) (₩11,550)<br>[Aliexpress](https://ko.aliexpress.com/item/1005001636295529.html?gatewayAdapt=glo2kor) (₩6,100)|기왕 사는거 C타입으로 구매합시다.<br>알리에서는 `ESP32 CP2102 TYPE-C` 옵션을 선택해야 합니다.<br>PCB 모서리에 마운팅 홀이 없는 제품입니다.<br>ESP32-devkit 등 비슷한 제품이 많으니 주의합니다.|
|1/4W 2.7kΩ I2C 풀업 저항|R41, R42|2개|아무데서 아무거나||
|1열 40핀 핀헤더 소켓|U2|1~2개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=8942) (₩530)|ESP32를 PCB에 장착하는데 필요합니다.<br>개발보드가 38핀이므로 1개를 잘라서도 사용할 수 있으나, 여유분을 두는 것을 추천합니다.<br>ESP32에 펌웨어를 업로드하려면 반드시 PCB에서 분리해야 합니다.<br>분리할 수 있도록 ESP32를 바로 납땜하지 말고 핀헤더로 PCB에 장착하세요.|
|EN 10uF 커패시터|C1|-|-|EN 버튼을 누르지 않고 업로드가 가능하게 해주는 커패시터입니다. 장착하지 않아도 됩니다.|

## 2-3. CAN 영역 부품
CAN 버스 트래픽 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|SN65HVD230 CAN Transceiver 모듈|U8|1개|[알파마이크로](https://smartstore.naver.com/misoparts/products/5262031124) (₩1,380)<br>[Aliexpress](https://ko.aliexpress.com/item/1005005900120480.html) (₩2,500)|모듈 윗면과 아랫면의 핀 이름이 다른 경우가 있습니다.<br>IC칩이 있는 부분이 아래를 향하도록 장착하면 됩니다.<br>120Ω 종단 저항이 붙어 있습니다. 유의하여 사용합니다.<br>종단저항이 버스의 다른 곳에 구성되어 있다면 인두로 제거합니다.|
|CAN 버스 토글 스위치|SW1|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=2689929) (₩660)|데이터로거를 차량 CAN 버스에서 분리할 수 있도록 하는 스위치입니다.<br>CAN 버스에 문제가 있을 경우 원인 파악이 쉬워질 수 있습니다. (경험담)<br>사용하지 않을 경우, 각 열의 가운데와 아래쪽 핀을 합선시키면 됩니다.|

## 2-4. DIGITAL 영역 부품
8채널 디지털 신호 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|2N3904 범용 NPN 트랜지스터|Q1-Q8|8개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1609) (₩50)<br>[엘레파츠](https://www.eleparts.co.kr/goods/view?no=72335) (₩40)|핀 피치가 1.27mm이 아니라 2.54mm인 Wide TO-92 풋프린트입니다.|
|1/4W 1kΩ 입력전류제한 및 풀업 저항|R7-R22|16개|아무데서 아무거나||

## 2-5. ANALOG 영역 부품
4채널 아날로그 신호 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|1/4W 전압 분배 저항|R25-R32|8개|아무데서 아무거나|STM32의 ADC 최대 입력 전압은 3.3V입니다.<br>입력할 신호의 전압에 따라 적절한 저항값을 선정하세요.<br>5V 아날로그 신호를 입력하는 경우 홀수 번호 저항에 470Ω,<br>짝수 번호 저항에 910Ω을 사용하면 됩니다.|

## 2-5. PULSE 영역 부품
4채널 디지털 파형 주기 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|LM393P/LM393N 비교기(DIP-8)|U4, U5|2개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=9650188) (₩230)<br>[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1058886) (₩550)|8핀 스루홀(DIP-8) 풋프린트입니다.<br>다양한 입력 파형을 0V/3.3V 신호로 변환합니다.|
|1/4W 레퍼런스 전압 분배 저항|R35, R36|2개|아무데서 아무거나|LM393 비교기의 -단자에 입력되는 레퍼런스 전압 분배기입니다.<br>각자 입력할 신호의 구분 전압에 맞게 계산하여 사용합니다.<br>기준 전압을 1V~1.1V로 하려는 경우 R35에 680Ω, R36에 330Ω 저항을 사용합니다.|
|1/4W 1kΩ 풀업 저항|R33-R38|4개|아무데서 아무거나||

## 2-6. ACCELEROMETER 영역 부품
ADXL345 3축 가속도 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|ADXL345 가속도 센서 모듈|U6|1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=1279459) (₩2,200)<br>[엘레파츠](https://www.eleparts.co.kr/goods/view?no=3039995) (₩6,500)|길쭉하고 양쪽에 핀이 달린 모듈을 사야 합니다.<br>한쪽에만 6-8개의 핀이 있는 GY-291과 헷갈리지 않도록 주의합니다.|
|1/4W 2.7kΩ I2C 풀업 저항|R39, R40|2개|아무데서 아무거나||

## 2-6. GPS 영역 부품
NEO-6M/7M GPS 위치 정보 모니터링 기능을 사용하려면 장착해야 하는 부품 목록입니다.

|부품명|번호|수량|가격 및 구매처|비고|
|:---:|:-:|:-:|:----|:-----:|
|NEO-6M/7M GPS 모듈|U7|1개|[알파마이크로 NEO-6M](https://smartstore.naver.com/misoparts/products/5533550162) (₩3,500)<br>[디바이스마트 NEO-6M](https://www.devicemart.co.kr/goods/view?no=1321968) (₩5,000)<br>[디바이스마트 NEO-7M](https://www.devicemart.co.kr/goods/view?no=10895400) (₩13,000)|NEO-6M이나 NEO-7M이나 거의 차이가 없습니다.<br>둘 다 사용 가능합니다.<br>외장 안테나가 달린 모듈만 사용 가능합니다.<br>모듈에 안테나가 부착된 부품은 사용할 수 없습니다.<br>기본 제공되는 외장 안테나는 사용하지 않습니다.|
|SMA to UMCC 케이블|-|1개|[엘레파츠](https://www.eleparts.co.kr/goods/view?no=3821400) (₩6,600)|NEO-7M 모듈의 기본 안테나 대신 외장 안테나를 사용하기 위한 케이블입니다.|
|외장 GPS 안테나|-|1개|[디바이스마트](https://www.devicemart.co.kr/goods/view?no=14870400) (₩8,800)||

# 3. 펌웨어 업로드
## 3-1. TMA-1 펌웨어
하드웨어를 다 제작했다면 [TMA-1 설정 도구](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-%EC%84%A4%EC%A0%95-%EB%8F%84%EA%B5%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)를 통해 기능을 설정하고 펌웨어를 빌드해 업로드합니다.

## 3-2. ESP32 펌웨어
텔레메트리 기능을 사용하는 경우, PCB의 TELEMETRY 영역에 장착한 ESP32에도 펌웨어를 업로드해야 합니다. 

### 3-2-1. 아두이노 IDE 설치
ESP32 펌웨어는 개발 편의를 위하여 아두이노 IDE로 개발되었습니다. 

[아두이노 IDE](https://www.arduino.cc/en/software)를 다운로드하여 설치합니다.

### 3-2-2. ESP32 보드 패키지 설치
*파일 - 환경설정 - 추가 보드 관리자 URL* 에 다음을 추가합니다.
> https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

`Ctrl + Shift + B` 를 눌러 보드 관리자를 연 후, esp32를 검색해 *esp32* by Espressif Systems 보드(사진 아래쪽)를 설치합니다.

![image](https://github.com/luftaquila/monolith/assets/17094868/a1b83159-3a42-4ba7-b9a1-bf0107b05f63)

### 3-2-3. 라이브러리 설치
`Ctrl + Shift + I`를 눌러 라이브러리 관리자를 엽니다.

다음 라이브러리를 모두 설치합니다. 비슷한 이름의 다른 라이브러리를 설치하지 않도록 주의합니다.

* [ArduinoJson](https://github.com/bblanchon/ArduinoJson)
* [RingBuffer](https://github.com/Locoduino/RingBuffer)
* [arduinoWebSockets](https://github.com/Links2004/arduinoWebSockets)

![image](https://github.com/luftaquila/monolith/assets/17094868/f1b760d6-fec1-4120-a8e1-6e8f1cf5990c)

### 3-2-4. ESP32 설정
*도구* 를 눌러 ESP32 코어를 다음과 같이 설정합니다.

* Board: *ESP32 Dev Module*
* CPU Frequency: 240MHz(WiFi/BT)
* Core Debug Level: None
* Events Run on: Core 1
* Arduino Runs on: Core 0

다른 설정값은 모두 기본값으로 둡니다.

![image](https://github.com/luftaquila/monolith/assets/17094868/3a53a352-ecf1-4567-9422-6d57a7bb0e5f)

### 3-2-5. 업로드
이 프로젝트의 [device/telemetry/telemetry.ino](https://github.com/luftaquila/monolith/blob/main/device/telemetry/telemetry.ino) 경로에 있는 ESP32 펌웨어 소스코드를 아두이노 IDE로 엽니다.

* ***ESP32는 USB와 3.3V 전원을 동시에 연결할 수 없습니다. 반드시 펌웨어 업로드 시 ESP32 보드를 TMA-1에서 분리하고 진행하세요.***

ESP32를 컴퓨터와 연결하고 시리얼 포트를 선택합니다. 연결된 포트는 **장치 관리자 (devmgmt.msc)** 에서 확인할 수 있습니다.

업로드 버튼 또는 `Ctrl + U` 를 눌러 프로그램을 업로드합니다.

ESP32는 업로드 시 EN 버튼을 수동으로 눌러주어야 합니다. 빌드 시 

> Connecting.........

문구가 나오면 보드의 EN 버튼(오른쪽)을 꾹 누릅니다.

> Writing at 0x########

문구가 나오기 시작하면 버튼을 떼도 됩니다.