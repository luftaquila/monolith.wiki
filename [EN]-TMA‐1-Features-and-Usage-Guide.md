# 0. Specification
## Electrical Characteristics
|Parameter|Min|Typ|Max|Unit|
|:--------|:-:|:-:|:-:|:--:|
|Supply Voltage|4.5|12|28|V|
|Power Consumption||||W|
|DIN input Voltage|||50|V|
|AIN Input Voltage|||*|V|
|PIN Input Voltage||**|36|V|

\* Specified by resistors in ANALOG section<br>
\*\* Specified by resistors in PULSE section

Type C USB of the ESP32 can also power the entire TMA-1 unit. If the device malfunctions while powered by the Type C USB, it means the power is insufficient. Power the device via VIN connector instead.

## Mechanical Characteristics
<img src='https://github.com/luftaquila/monolith/assets/17094868/0893c5a5-b3e7-49ed-b4df-6bdedbebff38' width='700px'>

* Mounting Hole Diameter: 3mm
* Mounting Hole Pad Diameter: 6mm

# 1. Features
## 1-1. SD Card
TMA-1 datalogger can record all logs on a Micro SD card. The SD card slot is at the STM32F4 development board.

<img src='https://github.com/luftaquila/monolith/assets/17094868/a9211c7f-8b50-46db-afc1-8eb6c070dc79' width='500px'>

If the SD card is recognized properly, the `SD` LED on TMA-1 will light up, and it will turn off when the SD card is disconnected or malfunctioning.

To convert binary format logs into human-readable files according to the [log protocol](https://github.com/luftaquila/monolith/wiki/%5BEN%5D-Log-Protocol), please refer to the [TMA‐3 Data Analysis Tool Guide](https://github.com/luftaquila/monolith/wiki/%5BEN%5D-TMA%E2%80%903-Data-Analysis-Tool-Guide).

* You must synchronize the RTC time at least once and reboot the device to properly save log file names in actual time.
* The log file name is saved in `YYYY-MM-DD-HH-mm-ss.log` format. Since TMA-3 uses the name in the calculation, it should not be changed.

<br>

## 1-2. RTC Real-Time Tracking
TMA-1 datalogger can store actual time information using the RTC(Real-Time Clock), even when the powered off.

The small coin battery on the STM32 development board powers the RTC clock. If you remove the battery, the time will be reset to May 12, 2023, 00:00:00.

The RTC unit can be synchronized in two ways.
* When using telemetry, the time is automatically synchronized with the TMA-2 relay server when connected.
* If you do not use telemetry, you can synchronize it with the computer's system time using the [TMA‐1 Configuration Tool](https://github.com/luftaquila/monolith/wiki/%5BEN%5D-TMA%E2%80%901-Configuration-Tool-Guide).

<br>

## 1-3. Telemetry
The TMA-1 can wirelessly transmit logs in real time for remote monitoring. The component in the `TELEMETRY` area of the PCB is required for this function to work.

It connects to the internet via the driver's smartphone hotspot network and transmits logs to the TMA-2 relay server.

When TMA-1 is connected to the server, the `TELEMETRY` LED on the board lights up, and it turns off when the connection is lost. Right after the boot, the LED will blink three times if the communication between STM32 and ESP32 is successfully initialized.

* In practice, Samsung smartphones have the best compatibility with ESP32. iPhone's hotspot networks are the worst.
* Even if the telemetry is interrupted due to network issues, all logs will be saved to the SD card without loss.
* If you do not use this feature, you must turn off the *Datalogging - Output - Telemetry* option in the TMA-1 Configuration Tool. In this case, you do not need to install components in the `TELEMETRY` area of the PCB.

<br>

## 1-4. Log Output (UART/I2C)
TMA-1 can re-output the collected logs via UART and I2C for the other MCUs onboard(driver displays, etc.).

### 1-4-1. UART

Logs are transmitted via 115200bps 3.3V UART through the LTX and RTX pins of the Main I/O connector. (Only LTX is used.)

The logs transmitted over UART have an additional 2 bytes header (0x05, 0x12) in front of the 16 bytes of the [log protocol](https://github.com/luftaquila/monolith/wiki/%5BEN%5D-Log-Protocol).

The *Datalogging - Output - Serial* option in the TMA-1 Configuration Tool must be enabled for this feature to be active. If not used, it should be disabled for the better performance.

* The theoretical maximum throughput is 640 logs per second.


### 1-4-2. I2C
The STM32 transmits the logs to ESP32 through the I2C. It sends the logs to the I2C General Call Address `0x0`.

Therefore, if there is another node on the I2C bus listening to the general call address, it could receive log packets too.

* Logs are transmitted to the I2C port only when telemetry is active and the ESP32 is connected to the server.
* It can be received via the SDA and SCL pins of the Main I/O connector, but due to I2C bus limitations, long distances are not recommended.

<br>

## 1-5. CAN 트래픽 모니터링
CAN 통신 버스의 모든 트래픽을 모니터링합니다. PCB의 CAN 영역에 부품을 장착해야 사용할 수 있습니다.

125 kbit/s, 250 kbit/s, 500 kbit/s, 1 Mbit/s 의 CAN baud rate를 지원합니다.

* CAN 버스 에러를 감지하면 보드의 `CAN` LED가 꺼집니다.
* TMA-1 설정 도구의 *Datalogging - Sensors - CAN* 옵션을 켜야 활성화됩니다.
* CAN baud rate는 TMA-1 설정 도구에서 설정할 수 있습니다.

### CAN Message
CAN 2.0A(standard)는 11개, CAN 2.0B(extended format)는 29개 비트를 사용하여 CAN 메시지 ID를 표현합니다.

한편, TMA-1은 [로그 프로토콜](https://github.com/luftaquila/monolith/wiki/%EB%A1%9C%EA%B7%B8-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C) 규격상 CAN ID를 저장하는 key 필드에 8개 비트만 사용할 수 있습니다.

따라서, 모든 CAN 메시지는 ID를 `0xFF`와 AND 연산한 하위 8개 비트만 로그에 KEY로 기록됩니다.

즉 `0b11110000(0xF0)`과 `0b11011110000(0x6F0)`은 로그에서 동일한 메시지 ID로 취급받아 key 값에 `0xF0`이 저장됩니다.

### 종단 저항
CAN 버스에는 버스 양 끝단에 120Ω 종단 저항이 하나씩, 총 2개 존재해야 합니다.

TMA-1의 CAN 트랜시버에는 기본적으로 120Ω 저항이 장착되어 있습니다. 차량 설계 시 이를 고려하여 CAN 버스를 구성해야 합니다.

다른 장비에 이미 종단 저항이 2개 있다면, 트랜시버의 120Ω 종단저항은 제거합니다.

<br>

## 1-6. 디지털 신호
8개의 DIN 채널의 디지털 HIGH/LOW를 기록하는 기능입니다. PCB의 DIGITAL 영역에 부품을 장착해야 사용할 수 있습니다.

0V면 LOW, 1V 이상이 입력되면 HIGH로 인식합니다. 50V까지 입력할 수 있습니다.

* 100ms마다 기록됩니다.
* TMA-1 설정 도구의 *Datalogging - Sensors - Digital* 옵션을 켜야 활성화됩니다.

<br>


## 1-7. 아날로그 신호
4개의 AIN 채널을 통해 아날로그 전압을 기록하는 기능입니다. PCB의 ANALOG 영역에 부품을 장착해야 사용할 수 있습니다.

ANALOG 영역의 전압 분배 회로를 거쳐 STM32의 3.3V ADC에 입력되므로, 전압 분배 저항을 적절히 설정하면 다양한 아날로그 전압을 입력받을 수 있습니다.

전압 분배 저항값 설정은 [TMA-1 DIY 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-DIY-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고합니다.

* 100ms마다 기록됩니다.
* TMA-1 설정 도구의 *Datalogging - Sensors - Analog* 옵션을 켜야 활성화됩니다.

<br>

## 1-8. 휠 스피드(디지털 파형 주기)
4개의 PIN 채널을 통해 rising edge를 검출하여 디지털 신호의 주기를 측정하는 기능입니다. PCB의 PULSE 영역에 부품을 장착해야 사용할 수 있습니다.

4개의 입력 채널에서 모두 rising edge가 2회 검출되었을 때, 각 채널에서의 rising edge 간 시간차로 기록됩니다.

대부분의 휠 스피드 센서는 자석을 이용해 다음과 같은 사각 파형을 출력합니다.

<img src='https://github.com/luftaquila/monolith/assets/17094868/45ac56dc-e8fc-429e-ab6e-c0ee886a90a7' width='500px'>

PULSE 영역의 전압 분배 저항을 적절히 설정하여 디지털 파형의 HIGH/LOW를 구분하는 기준 전압을 설정할 수 있습니다.

휠 스피드 센서 스펙에 맞게 [TMA-1 DIY 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-DIY-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하여 전압 분배 저항을 설정합니다.

* 측정은 100ms마다 활성화됩니다. 
* rising edge 간의 시간차가 1초를 넘어가는 경우 timer가 reload되며 정확한 시간을 측정할 수 없습니다.
* TMA-1 설정 도구의 *Datalogging - Sensors - Pulse* 옵션을 켜야 활성화됩니다.

<br>

## 1-9. 3축 가속도
3축 가속도를 100ms마다 측정하고 기록합니다. PCB의 ACCELEROMETER 영역에 부품을 장착해야 사용할 수 있습니다.

* 측정 범위는 ±4g입니다.
* TMA-1 설정 도구의 *Datalogging - Sensors - Accelerometer* 옵션을 켜야 활성화됩니다.

<br>

## 1-10. GPS 위치 정보
GPS 위치 정보를 100ms마다 수신하고 기록합니다. PCB의 GPS 영역에 부품을 장착하고, 외장 안테나를 부착해야 합니다.

GPS 모듈로부터 수신한 NMEA GPRMC 메시지를 해석하여 위치 정보를 기록합니다.

* TMA-1 설정 도구의 *Datalogging - Sensors - GPS* 옵션을 켜야 활성화됩니다.
* 모듈과 함께 제공되는 기본 안테나를 사용해도 무방하지만, 수신 감도가 떨어질 수 있습니다.

<br>

## 1-11. 전원 전압 / CPU 온도
1s마다 전원 전압과 STM32F4 코어 온도를 기록합니다. 기본 기능으로 비활성화할 수 없습니다.

TMA-1의 최대 공급 전압은 28V이나, 26.4V를 초과하는 전원 전압은 26.4V로 기록됩니다.

<br>

# 2. 커넥터
## 2-1. Main I/O 커넥터(J1)

* Model: Molex Mini-Fit Jr. 5569-24A
* Mate: Molex Mini-Fit Jr. 5557-24R
* Mate Terminal: Molex 5556T

<img src='https://github.com/luftaquila/monolith/assets/17094868/3e62f3f1-1a9a-41de-8a18-ce63da74c93a' width='500px'>
<br>
<img src='https://github.com/luftaquila/monolith/assets/17094868/3eda404b-f739-45ef-89c3-db1bfa0d5ccc' width='500px'>

|VIN|DIN0|DIN2|DIN4|DIN6|AIN0|AIN2|PIN0|PIN2|LOG_TX|SDA|CAN_H|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1|2|3|4|5|6|7|8|9|10|11|12|
|13|14|15|16|17|18|19|20|21|22|23|24|
|GND|DIN1|DIN3|DIN5|DIN7|AIN1|AIN3|PIN1|PIN3|LOG_RX|SCL|CAN_L|


## 2-2. UART DEBUG 커넥터(J2)
* Model: 2.54mm Pin Header

<img src='https://github.com/luftaquila/monolith/assets/17094868/4330e2b7-a4c7-4dcc-913e-9efba5c6c1c0' width='400px'>

|1|TX|
|:-:|:-:|
|2|RX|
|3|GND|
