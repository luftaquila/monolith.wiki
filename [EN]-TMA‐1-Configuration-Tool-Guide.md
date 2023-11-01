This is a GUI tool for enabling/disabling the features of the TMA-1 and building firmware to upload to the device.

During firmware operations, the GUI may become unresponsive.

# 0. Prerequisites
TMA-1 Configuration Tool requires at least 5.5GB storage space and will download about 1.2GB from the Internet for the first run.

# 1. Install
> The security warnings are due to the [pyinstaller](https://github.com/pyinstaller/pyinstaller), which the monolith is using to pack the Python scripts into the executable. ([Related Issue](https://github.com/pyinstaller/pyinstaller/issues/6754))
> * The installer downloads the latest Monolith installation file (`monolith-installer-<version>.exe`) from the release page and extracts it to *C:/monolith*. Administrator permission is required to create a new directory in the path *C:/*.
> * Monolith will be installed in *C:/monolith* because a long path may cause a failure while building ESP32 firmware. ([Windows Command-line string limitation](https://learn.microsoft.com/en-US/troubleshoot/windows-client/shell-experience/command-line-string-limitation))

1. Download the latest Monolith installer (`monolith-installer-<version>.exe`) from the [release](https://github.com/luftaquila/monolith/releases/latest).
1. When you download or run the installation file, you'll see security warnings like the following:
    * Chrome SafeBrowsing<br><img src='https://github.com/luftaquila/monolith/assets/17094868/359a87ca-0c6e-4e96-90e1-4a1f05fcadc2' width='400px'><br>Click the `▸` button on the right, then select `Download suspicious file`.<br><br>
    * Windows Defender SmartScreen<br><img src='https://github.com/luftaquila/monolith/assets/17094868/0e9d7835-b0e2-420c-9761-ebbce3888600' width='400px'><br>Click "More info" then select "Run anyway"<br><br>
    * Other antiviruses<br>Allow the downloaded installation file in your antivirus software.<br><br>
3. Run the installer and Monolith will be installed in the *C:/monolith* directory.
4. When you see the message "*Installation complete!*" displayed, you can close the installer.

# 2. Run
1. 파일 탐색기를 열어 *C:/monolith/builder* 경로로 이동합니다.
1. `main.exe` 파일을 실행해 TMA-1 설정 도구를 실행합니다.

<img src='https://github.com/luftaquila/monolith/assets/17094868/2350a23e-c4a7-4766-830a-d4313ee9fbee' width='700px'>

<br>

# 3. STM32
TMA-1의 주요 기능은 모두 STM32F4 개발보드가 담당합니다. 보드에 펌웨어를 업로드해야 정상적으로 작동합니다.

## Options
[TMA‐1 기능 및 사용 가이드](https://github.com/luftaquila/monolith/wiki/TMA%E2%80%901-%EA%B8%B0%EB%8A%A5-%EB%B0%8F-%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)를 참고하여 사용할 기능을 활성화합니다.

* Datalogging
  * Output
    * SD Card<br>Micro SD 카드에 로그를 저장합니다. 기본 기능으로 비활성화할 수 없습니다.
    * Telemetry<br>무선 실시간 모니터링 기능을 활성화합니다.
    * Serial<br>LTX 핀에서 115200bps 3.3V UART로 로그를 출력합니다. 사용하지 않는다면 비활성화해야 성능이 향상됩니다.
  * Sensors<br>각 측정 기능의 활성화 여부를 선택합니다. 입력 전압과 CPU 온도 모니터링은 기본 기능으로 비활성화할 수 없습니다.

* Upload
  * Debug Mode<br>TMA-1의 디버그 메시지를 DEBUG UART 포트로 출력합니다.<br>활성화 시 데이터로깅 성능을 심각하게 저해하므로 작동 확인 시에만 사용해야 합니다.<br>Debug Mode를 비활성화해도 DEBUG UART 포트를 통한 RTC 동기화 기능은 정상적으로 작동합니다.

  * Release Build<br>빌드 시 릴리즈 옵션(`-O2`)으로 컴파일합니다. 비활성화하면 `-g -gdwarf-2` 옵션으로 빌드합니다.<br>STLink 런타임 디버깅을 사용할 것이 아니라면 항상 활성화된 상태로 둡니다.


## 펌웨어 업로드
STLink는 [이 제품](https://smartstore.naver.com/misoparts/products/5263743411)을 사용합니다. 다른 것도 무방합니다.

먼저 STLink를 컴퓨터에 연결하기 전에 [STLink Driver](https://www.st.com/en/development-tools/stsw-link009.html)를 설치합니다.

STM32F4 개발보드와 STLink의 `SWDIO`, `SWCLK`, `GND`를 서로 연결하고, STLink를 컴퓨터와 연결합니다.

![image](https://github.com/luftaquila/monolith/assets/17094868/a483f51e-0b09-4d7f-8b6a-e2e56ce44483)

![image](https://github.com/luftaquila/monolith/assets/17094868/cf3326a7-1c13-4814-8dfb-94a49735bc97)


장비에 전원을 공급하고 `FLASH TMA-1` 버튼을 누르면 자동으로 펌웨어를 빌드하고 장비에 업로드합니다.

작업이 실패했다면 콘솔에 출력되는 메시지를 복사하여 [Discussions](https://github.com/luftaquila/monolith/discussions)에 Q&A로 올리면 됩니다.

## RTC 동기화
TMA-1의 RTC 시계를 수동으로 컴퓨터와 동기화합니다.

1. TMA-1의 DEBUG UART 핀 헤더를 UART to USB 컨버터를 통해 연결합니다.
1. TMA-1의 `TX` 핀은 컨버터의 `RX`에, TMA-1의 `RX`는 컨버터의 `TX`에 연결합니다.
1. `Sync RTC` 버튼을 누르고, UART to USB 컨버터의 COM 포트를 선택하면 동기화가 진행됩니다.

* 동기화에 여러 번 실패한다면 TMA-1 전원을 껐다 켠 후 재시도합니다.
* 텔레메트리 기능을 사용한다면 서버와 연결할 때 자동으로 시간을 동기화하므로 수동 RTC 동기화를 진행할 필요가 없습니다.

<br>

# 4. ESP32
텔레메트리 기능을 사용하려면 ESP32에도 펌웨어를 업로드해야 합니다.

## Options
ESP32가 연결할 Wi-Fi Hotspot과 텔레메트리 채널 등을 설정합니다.

ESP32는 차량에 탑승하는 드라이버의 스마트폰 핫스팟 네트워크와 연결하여 인터넷에 접속합니다.

* Wi-Fi Hotspot SSID<br>ESP32가 연결할 Wi-Fi 핫스팟 네트워크의 이름입니다.
* Wi-Fi Hotspot Password<br>핫스팟 네트워크의 비밀번호입니다.
* Channel Name<br>서버 사용자 등록 시 설정한 채널 이름입니다.
* Channel key<br>서버 사용자 등록 시 설정한 passkey입니다.
* Server Name<br>사용할 TMA-2 텔레메트리 서버 주소입니다.<br>별도로 구축하지 않았다면 기본값인 `monolith.luftaquila.io`로 둡니다.
* COM Port<br>펌웨어 업로드 시 사용할 시리얼 포트입니다.<br>공란으로 두면 자동으로 CP2102 UART 칩셋을 찾아 업로드를 시도합니다.<br>업로드가 잘 되지 않는다면 장치 관리자에서 정확한 시리얼 포트를 찾아 포트 이름을 입력합니다.

## 펌웨어 업로드
ESP32의 C타입 USB 단자와 컴퓨터를 연결하고 `Flash ESP32` 버튼을 누르기만 하면 모든 과정을 자동으로 진행합니다.

단, ESP32는 프로그램 업로드 시 `DOWNLOAD_BOOT` 모드로 진입해야 합니다. 여기에는 두 가지 방법이 있습니다.

![KakaoTalk_20231020_154304966](https://github.com/luftaquila/monolith/assets/17094868/24f2b458-d78a-4b75-8f11-99fbb5eae06b)

### 1. 10uF capacitor
ESP32를 TMA-1 보드에 장착하고, 보드에 `C1` 10uF 커패시터를 장착했다면 자동으로 ESP32가 업로드 모드로 진입합니다.

ESP32를 TMA-1 보드에서 분리한 상태로 펌웨어를 업로드하려면 2번 방법을 사용해야 합니다.

### 2. EN
ESP32 개발보드에는 EN 버튼이 있습니다. `Flash ESP32` 버튼을 누르고 조금 기다리면 콘솔에 다음과 같은 메시지가 표시됩니다.

```
INFO: flashing TMA-1 ESP32 binary...
esptool.py v4.5.1
Serial port COM #
```

이 때, ESP32의 EN 버튼을 누르면 펌웨어 업로드가 진행됩니다.

`Writing at 0x########... (## %)` 메시지가 표시될 때까지 버튼을 계속 누르고 있다가, 메시지가 표시되면 뗍니다.

<br>

# 5. Uninstall
1. *C:/monolith* 디렉터리를 삭제합니다.
