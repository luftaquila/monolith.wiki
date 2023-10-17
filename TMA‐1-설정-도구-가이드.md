TMA-1 데이터로거의 기능을 활성화/비활성화하여 펌웨어를 빌드하고 장비에 업로드하는 도구입니다.

<img src='https://github.com/luftaquila/monolith/assets/17094868/9a511364-806c-4d61-9d72-e0326a6888e1' style='width: 700px'>

# 0. Prerequisites
TMA-1 설정 도구는 파이썬으로 작성되어 있습니다.

파이썬이 설치되어 있지 않다면 https://www.python.org/downloads/ 에서 파이썬을 다운로드하여 설치합니다.

설치 방법은 https://coding-factory.tistory.com/953 를 참고합니다.

파이썬을 설치했는데 cmd에서 파이썬이 호출되지 않는다면 파이썬이 PATH에 등록되어 있는지 확인합니다.

# 1. Installation
1. [릴리즈 페이지](https://github.com/luftaquila/monolith/releases)에서 monolith 최신 버전을 다운로드하고 압축을 해제합니다.
1. *monolith* 디렉토리를 C드라이브 아래로 옮깁니다. (`C:\monolith`)
1. *builder* 디렉토리의 `requirements.bat` 을 실행해 dependency를 설치합니다.
1. `run.bat` 을 실행해 설정 도구를 실행합니다. 또는 같은 경로에서 `python main.py` 명령을 실행합니다.

모노리스의 설치 경로가 길면 ESP32 펌웨어 빌드 중 오류가 발생합니다. C드라이브 아래에 monolith 디렉토리를 두는 것을 권장합니다.

# 2. Options
[TMA‐1 기능 및 사용 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-%EA%B8%B0%EB%8A%A5-%EB%B0%8F-%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하여 사용할 기능을 활성화합니다.

* Datalogging
  * Output
로그 출력 채널을 설정합니다.
    *SD Card
Micro SD 카드에 로그를 저장합니다. 기본으로 활성화되어 있으며 비활성화할 수 없습니다.

#### Telemetry
무선 실시간 모니터링 기능을 활성화합니다.

#### Serial
LTX 핀을 이용하여 3.3V 115200bps UART로 로그를 출력합니다. 사용하지 않는다면 비활성화해야 성능을 향상시킬 수 있습니다.

### 2-1-2. Sensors
개별 기능의 활성화 여부를 설정합니다. [TMA‐1 기능 및 사용 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-%EA%B8%B0%EB%8A%A5-%EB%B0%8F-%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하세요.

입력 전압과 CPU 온도 모니터링은 기본으로 활성화되어 있으며 비활성화할 수 없습니다.

## 2-2. Debugging
### Debug Mode
TMA-1의 디버그 메시지를 DEBUG UART 포트로 출력합니다.

활성화 시 데이터로깅 성능을 심각하게 저해하므로 작동 확인 시에만 사용해야 합니다.

Debug Mode를 비활성화해도 DEBUG UART 포트를 통한 RTC 동기화 기능은 정상적으로 작동합니다.

### Release Build
빌드 시 릴리즈 옵션(`-O2`)으로 컴파일합니다. 비활성화 시 `-g -gdwarf-2` 옵션으로 빌드합니다.

STLink를 사용하여 런타임 디버깅을 사용할 것이 아니라면 항상 활성화된 상태로 둡니다.

# 3. Build & Flash
## 3-1. ST-Link Pin Configuration
펌웨어를 업로드하려면 먼저 STLink를 통해 컴퓨터와 TMA-1을 연결해야 합니다.

## 3-2. Flashing
`FLASH TMA-1` 버튼을 누르면 설정한 옵션으로 펌웨어를 빌드하고 장비에 업로드합니다.

최초 1회에 한해 빌드에 필요한 toolchain을 다운로드합니다. 약 1GB를 다운로드하며, 시간이 다소 소요됩니다.

빌드 중에는 설정 도구가 응답 없음 상태가 됩니다. 콘솔 출력 메시지를 보면서 침착하게 기다리면 돌아옵니다.

빌드 또는 플래싱에 실패했다면 콘솔에 출력되는 메시지를 복사하여 [Discussions](https://github.com/luftaquila/monolith/discussions)에 Q&A로 올리면 답변해 드립니다.

`Clean` 버튼을 누르면 프로젝트 빌드 출력물을 모두 삭제합니다. 빌드에 계속 실패한다면 Clean 후 재시도해 보세요.

# 4. RTC synchronization
TMA-1의 RTC 시계를 컴퓨터와 동기화합니다.

먼저 컴퓨터와 TMA-1의 DEBUG UART 핀 헤더를 UART to USB 컨버터를 통해 연결합니다.

TMA-1의 `TX` 핀은 컨버터의 `RX`에, TMA-1의 `RX`는 컨버터의 `TX`에 연결합니다.

`Sync RTC` 버튼을 누르고, UART to USB 컨버터의 COM 포트를 선택합니다.

동기화에 여러 번 실패한다면, TMA-1 전원을 껐다 켠 후 재시도합니다.