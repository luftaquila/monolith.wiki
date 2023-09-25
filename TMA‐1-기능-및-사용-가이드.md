# 0. Specification
|Parameter|Min|Typ|Max|Unit|
|:--------|:-:|:-:|:-:|:--:|
|전원 전압|4.5|12|28|V|
|기판 가로 길이||143.8||mm|
|마운팅 홀 가로 길이||131.6||mm|
|기판 세로 길이||129.5||mm|
|마운팅 홀 세로 길이||117.3||mm|
|마운팅 홀 직경||3||mm|
|마운팅 홀 패드 직경||6||mm|

# 1. 기능


# 2. 커넥터
## 2-1. Main I/O 커넥터(J1)

* Model: Molex Mini-Fit Jr. 5569-24A
* Mate: Molex Mini-Fit Jr. 5557-24R
* Terminal: Molex 5556T

<img src='https://github.com/luftaquila/monolith/assets/17094868/3e62f3f1-1a9a-41de-8a18-ce63da74c93a' width='500px'>
<br>
<img src='https://github.com/luftaquila/monolith/assets/17094868/ef333354-bb7b-4050-aae2-bf8f45b6b79b' width='500px'>

|VIN|DIN0|DIN2|DIN4|DIN6|AIN0|AIN2|PIN0|PIN2|DEBUG_TX|LOG_TX|CAN_H|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1|2|3|4|5|6|7|8|9|10|11|12|
|13|14|15|16|17|18|19|20|21|22|23|24|
|GND|DIN1|DIN3|DIN5|DIN7|AIN1|AIN3|PIN1|PIN3|DEBUG_RX|LOG_RX|CAN_L|


## 2-2. I2C log output 커넥터(J2)

* Model: Molex Mini-SPOX 5267-02A
* Mate: Molex Mini-SPOX 5264-02
* Terminal: Molex 5263PBT

<img src='https://github.com/luftaquila/monolith/assets/17094868/5b52ead9-cdb5-4bb8-9a0d-7683b89c67ec' width='400px'>
<br>
<img src='https://github.com/luftaquila/monolith/assets/17094868/7a04cb40-9e7b-4bf0-8056-304535a864fe' width='400px'>

|2|SCL|
|:-:|:-:|
|1|SDA|
