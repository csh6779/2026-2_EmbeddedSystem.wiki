# 학습 목표

이번 주차에서는 Raspberry Pi의 기본 구조를 이해하고, 운영체제를 설치한 뒤 정상적으로 부팅하여 기본 개발 환경을 확인한다.

최종적으로는 다음 내용을 수행할 수 있어야 한다.

- Raspberry Pi의 주요 구성 요소 설명
- Raspberry Pi OS 설치 및 초기 설정
- GPIO 사용 시 기본 안전 원칙 이해
- Linux 명령어를 이용한 시스템 정보 확인
- Python 프로그램 실행
- Raspberry Pi 정상 종료

---

# 1. Raspberry Pi란?

Raspberry Pi는 하나의 기판 위에 CPU, 메모리, 네트워크, USB, GPIO 등의 기능을 구성한 SBC(Single Board Computer)​이다.

일반 PC처럼 Linux 운영체제를 실행할 수 있으며, Python을 이용한 프로그램 작성도 가능하다.

또한 GPIO를 통해 센서와 LED, 모터 등의 외부 장치와 연결할 수 있기 때문에 임베디드 시스템과 IoT 학습에 적합하다.

```
Linux + Python + Network 
           + 
         GPIO 
           ↓ 
       Raspberry Pi
```

## 1-1 Raspberry pi의 활용

<img width="568" height="411" alt="image" src="https://github.com/user-attachments/assets/e6f112c9-4609-41af-9a3a-b8eda1839d63" />


---

# 2.Raspberry Pi의 주요 하드웨어

<img width="772" height="424" alt="image" src="https://github.com/user-attachments/assets/0b017ca6-4dca-4c6f-b8aa-103253447b86" />

## 2-1 SoC

SoC(System on Chip)는 여러 기능을 하나의 칩에 통합한 구조이다.

Raspberry Pi에서는 CPU와 GPU 등을 하나의 SoC가 담당한다.

```
SoC
 ├── CPU
 ├── GPU
 └── 주변장치 제어
```

## 2-2 RAM

RAM은 프로그램이 실행되는 동안 필요한 데이터를 임시로 저장한다.

전원이 꺼지면 RAM에 있던 데이터는 사라진다.

```
프로그램 실행
     ↓
    RAM
     ↓
    CPU
```


## 2-3 microSD

Raspberry Pi에서는 일반 PC의 SSD와 비슷한 역할을 microSD가 담당한다.

microSD에는 다음과 같은 내용이 저장된다.

```
microSD
 ├── Raspberry Pi OS
 ├── 사용자 파일
 ├── Python 코드
 ├── 설정 파일
 └── 센서 데이터
```

### 주의할 점

Raspberry Pi 사용 중 전원을 바로 뽑으면 microSD에 기록 중이던 파일이 손상될 수 있다.

따라서 반드시 운영체제를 정상 종료한 후 전원을 분리해야 한다.

---

# 3. Raspberry Pi OS 설치

Raspberry Pi는 운영체제가 설치된 microSD를 이용해 부팅한다.

운영체제를 설치할 때는 보통 Raspberry Pi Imager를 사용한다.

<img width="703" height="131" alt="image" src="https://github.com/user-attachments/assets/2b60173a-9858-410e-9a64-e62e0b20e685" />


---

# 4. 운영체제 종류

<img width="700" height="188" alt="image" src="https://github.com/user-attachments/assets/73f5d560-b3d5-498f-98ba-17004b8b61fd" />

---

# 5. Raspberry Pi 부팅 과정

Raspberry Pi에 전원을 넣으면 내부적으로 여러 단계를 거쳐 Linux 운영체제가 실행된다.

<img width="724" height="336" alt="image" src="https://github.com/user-attachments/assets/1f8a7cb6-cb18-4c11-8134-be4ca5b5abe6" />

---

# 6. GPIO와 사용 시 주의사항

## 6-1 GPIO란?
GPIO(General Purpose Input/Output)​는 Raspberry Pi와 외부 장치를 연결하기 위한 입출력 핀이다.

센서로부터 값을 입력받거나 LED, 모터 등의 장치를 제어하는 데 사용된다.

```Sensor → GPIO → Raspberry Pi → GPIO → Actuator```

## 6-2 주의사항

<img width="715" height="320" alt="image" src="https://github.com/user-attachments/assets/65421a4c-3cd9-4dd8-8a5e-af1b8e442874" />

# 7. 실습

## 7-1 기본 시스템 정보 - 터미널에서 확인하기

```cmd
# 장치 이름과 IP 주소
hostname
hostname -I

# 운영체제와 커널
cat /etc/os-release
uname -a

# CPU, 메모리, 저장공간
lscpu
free -h
df -h

# 날짜와 시간
timedatectl status

# Python
python3 --version
```

### 실습 결과

<img width="850" height="545" alt="image" src="https://github.com/user-attachments/assets/29776401-d963-44dd-8613-cf23a8e94d7d" />

<img width="496" height="833" alt="image" src="https://github.com/user-attachments/assets/9cd2c60a-02fc-4966-b5f2-1cc004e55ebb" />

<img width="727" height="451" alt="image" src="https://github.com/user-attachments/assets/531794e8-1d14-466f-be8d-d4b542d31737" />


## 7-2 첫 python 프로그램으로 실행 환경을 확인하기

```
# hello.py
from datetime import datetime
import platform
import socket

print("Hello, Raspberry Pi!")
print("Host:", socket.gethostname())
print("Python:", platform.python_version())
print("Time:", datetime.now())

# 실행
python3 hello.py

# Hello, Raspberry Pi!
# Host: raspberrypi
# Python: 3.x.x
# Time: 2026-...
```
### 실습결과

- 현재 Rasberry Pi가 없으므로 windows 환경에서 vscode를 통해 실습을 진행함

<img width="458" height="210" alt="image" src="https://github.com/user-attachments/assets/df3bd480-5770-4215-b6b9-45ec95d34939" />

<img width="441" height="89" alt="image" src="https://github.com/user-attachments/assets/190f647f-9ba5-4db6-8e76-6b760bcf9385" />

## 7-3 업데이트 및 안전한 종료

```
 패키지 목록 갱신과 업그레이드
sudo apt update
sudo apt upgrade

# Raspberry Pi 설정
sudo raspi-config

# 재부팅
sudo reboot

# 안전한 종료
sudo shutdown -h now
# 또는
sudo poweroff

# 활동 LED가 멈춘 뒤 전원 분리
```

### 실습결과

- 현재 Rasberry Pi가 없음으로 실습 및 확인 불가.

