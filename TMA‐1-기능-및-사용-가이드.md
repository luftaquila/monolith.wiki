# 0. Specification
## Electrical Characteristics
|Parameter|Min|Typ|Max|Unit|
|:--------|:-:|:-:|:-:|:--:|
|전원 전압|4.5|12|28|V|

## Mechanical Characteristics
![image](https://github.com/luftaquila/monolith/assets/17094868/0893c5a5-b3e7-49ed-b4df-6bdedbebff38)

* 마운팅 홀 직경: 3mm
* 마운팅 홀 패드 직경: 6mm

# 1. 기능
## 1-1. SD 카드
TMA-1 데이터로거는 기록한 모든 로그를 SD카드에 저장합니다.

로그 파일은 `YYYY-MM-DD-HH-mm-ss.log` 의 형식으로 저장됩니다. 따라서, 파일 이름이 현재 시각으로 제대로 저장되려면 RTC 모듈 시간 동기화를 최소 한 번 먼저 해 주어야 합니다.

기록된 로그는 [로그 프로토콜](https://github.com/luftaquila/monolith/wiki/%EB%A1%9C%EA%B7%B8-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)에 따라 바이너리 형식으로 저장되어 있습니다. [TMA-3 데이터 분석 도구 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%903-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B6%84%EC%84%9D-%EB%8F%84%EA%B5%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참조하여 사람이 읽을 수 있는 JSON 또는 CSV 형식으로 변환하고 데이터를 분석하세요.

SD카드를 정상적으로 인식한 경우, 보드의 `SD` LED가 켜집니다.

## 1-2. RTC 모듈
TMA-1 데이터로거는 RTC(Real-Time Clock)을 이용하여 전원이 꺼져도 동기화된 실제 시간을 계속 추적합니다.

STM32 개발 보드에 있는 작은 코인 배터리가 RTC 시계의 배터리입니다. 배터리를 제거하면 시간이 2023년 5월 12일 00시 00분 00초로 초기화됩니다.

RTC 유닛은 두 가지 방법으로 실제 시간과 동기화할 수 있습니다.
* 텔레메트리 기능을 사용하는 경우, TMA-2 중계 서버와 연결하면 자동으로 서버 시간으로 동기화됩니다.
* 텔레메트리 기능을 사용하지 않는 경우, [TMA-1 설정 도구](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-%EC%84%A4%EC%A0%95-%EB%8F%84%EA%B5%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)를 통해 DEBUG UART 포트를 사용하여 노트북 시간과 동기화할 수 있습니다.

## 1-3. 텔레메트리


## 1-4. 로그 출력(UART/I2C)
## 1-5. 디지털 신호 기록
## 1-6. 아날로그 신호 기록
## 1-7. 디지털 파형 주기 측정
## 1-8. 3축 가속도 측정
## 1-9. GPS 위치 정보 기록

# 2. 커넥터
## 2-1. Main I/O 커넥터(J1)

* Model: Molex Mini-Fit Jr. 5569-24A
* Mate: Molex Mini-Fit Jr. 5557-24R
* Terminal: Molex 5556T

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
