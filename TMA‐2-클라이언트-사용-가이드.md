# TMA-2 실시간 원격 계측 모니터
TMA-1이 전송한 데이터를 실시간으로 모니터링하기 위한 웹 클라이언트입니다.

https://monolith.luftaquila.io/live/ 에서 서비스됩니다.

사용자가 직접 UI를 원하는 대로 커스터마이징 가능하며, UI 설정 파일을 내보내고 불러올 수 있습니다.

<br>

![image](https://github.com/luftaquila/monolith/assets/17094868/d52c743d-400a-4a79-9cdb-e7f19066146d)

<br>

# 1. 차량 ID 설정
우선 `차량 ID 설정` 버튼을 눌러 사용자 등록 시 정한 차량 ID와 key를 입력합니다.

차량 ID와 key는 여러 명이 공통으로 사용하는 TMA-2 서버에서 각 팀을 구분하기 위한 용도입니다.

ID와 key를 입력하고 확인을 누르면 페이지가 새로고침되고 설정이 반영됩니다.

![image](https://github.com/luftaquila/monolith/assets/17094868/d9d91bb7-99cc-4235-a75a-6b1ad751e486)

* 설정한 차량 ID와 key는 해당 브라우저에 저장됩니다. 다른 브라우저로 페이지에 접속하면 다시 설정해야 합니다.

<br>

# 2. UI 설정
각 사용자는 자신의 필요에 따라 직접 UI를 구성할 수 있습니다.

`UI 설정` 버튼을 누르면 설정 창이 표시됩니다.

UI는 여러 데이터를 묶는 데이터그룹과, 데이터그룹에 속한 데이터로 구성됩니다.

## 2-1. 데이터그룹

<br>

## 2-2. 데이터

### 디스플레이 종류

### 데이터 종류

<br>

## 2-3. UI export/import

<details>
<summary> ui_config.json 예시</summary>

```json
[
  {
    "name": "디지털",
    "icon": "wand-magic-sparkles",
    "data": [
      {
        "name": "DIN0",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN0"
      },
      {
        "name": "DIN1",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN1"
      },
      {
        "name": "DIN2",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN2"
      },
      {
        "name": "DIN3",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN3"
      },
      {
        "name": "DIN4",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN4"
      },
      {
        "name": "DIN5",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN5"
      },
      {
        "name": "DIN6",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN6"
      },
      {
        "name": "DIN7",
        "icon": "database",
        "display": "digital",
        "type": "standard",
        "source": "DIGITAL / DIN7"
      },
      {
        "name": "PIN0",
        "icon": "wave-square",
        "display": "value",
        "type": "standard",
        "source": "PULSE / PIN0",
        "scale": 1,
        "unit": ""
      },
      {
        "name": "PIN1",
        "icon": "wave-square",
        "display": "value",
        "type": "standard",
        "source": "PULSE / PIN1",
        "scale": 1,
        "unit": ""
      },
      {
        "name": "PIN2",
        "icon": "wave-square",
        "display": "value",
        "type": "standard",
        "source": "PULSE / PIN2",
        "scale": 1,
        "unit": ""
      },
      {
        "name": "PIN3",
        "icon": "wave-square",
        "display": "value",
        "type": "standard",
        "source": "PULSE / PIN3",
        "scale": 1,
        "unit": ""
      }
    ]
  },
  {
    "name": "아날로그",
    "icon": "gauge-simple-high",
    "data": [
      {
        "name": "AIN0",
        "icon": "0",
        "display": "value",
        "type": "standard",
        "source": "ANALOG / AIN0",
        "scale": 5,
        "unit": "V"
      },
      {
        "name": "AIN1",
        "icon": "1",
        "display": "value",
        "type": "standard",
        "source": "ANALOG / AIN1",
        "scale": 5,
        "unit": "V"
      },
      {
        "name": "AIN2",
        "icon": "2",
        "display": "value",
        "type": "standard",
        "source": "ANALOG / AIN2",
        "scale": 5,
        "unit": "V"
      },
      {
        "name": "AIN3",
        "icon": "3",
        "display": "value",
        "type": "standard",
        "source": "ANALOG / AIN3",
        "scale": 5,
        "unit": "V"
      },
      {
        "name": "CPU 온도",
        "icon": "temperature-three-quarters",
        "display": "graph",
        "type": "standard",
        "source": "ANALOG / CPU_TEMP",
        "scale": 1,
        "unit": "°C"
      },
      {
        "name": "LV 전압",
        "icon": "bolt",
        "display": "graph",
        "type": "standard",
        "source": "ANALOG / INPUT_VOLTAGE",
        "scale": 1,
        "unit": "V"
      }
    ]
  },
  {
    "name": "가속도",
    "icon": "car-on",
    "data": [
      {
        "name": "X-axis",
        "icon": "x",
        "display": "graph",
        "type": "standard",
        "source": "ACCELEROMETER / x",
        "scale": 1,
        "unit": "G"
      },
      {
        "name": "Y-axis",
        "icon": "y",
        "display": "graph",
        "type": "standard",
        "source": "ACCELEROMETER / y",
        "scale": 1,
        "unit": "G"
      },
      {
        "name": "Z-axis",
        "icon": "z",
        "display": "graph",
        "type": "standard",
        "source": "ACCELEROMETER / z",
        "scale": 1,
        "unit": "G"
      }
    ]
  },
  {
    "name": "GPS",
    "icon": "satellite",
    "data": [
      {
        "name": "map",
        "icon": "map-location-dot",
        "display": "gps"
      },
      {
        "name": "위도",
        "icon": "map-location-dot",
        "display": "value",
        "type": "standard",
        "source": "GPS / lat",
        "scale": 1,
        "unit": "°"
      },
      {
        "name": "경도",
        "icon": "map-location-dot",
        "display": "value",
        "type": "standard",
        "source": "GPS / lon",
        "scale": 1,
        "unit": "°"
      },
      {
        "name": "GPS 속도",
        "icon": "plane",
        "display": "graph",
        "type": "standard",
        "source": "GPS / speed",
        "scale": 1,
        "unit": "km/h"
      },
      {
        "name": "진행 방향",
        "icon": "location-arrow",
        "display": "value",
        "type": "standard",
        "source": "GPS / speed",
        "scale": 1,
        "unit": "°"
      }
    ]
  }
]
```

</details>