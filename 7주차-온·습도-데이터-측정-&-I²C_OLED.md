# 1. 학습 목표

- Raspberry Pi의 GPIO를 이용한 센서 데이터 수집
- DHT22 센서의 동작 원리 이해
- Python을 이용한 온·습도 측정 및 예외 처리
- SSD1306 OLED 화면 제어

---

# 2. 실습준비물


| 구분 | 구성 요소 |
|---|---|
| 메인 보드 | Raspberry Pi 4 |
| 온·습도 센서 | DHT22 |
| 디스플레이 | SSD1306 OLED (128×64, I²C) |
| 회로 구성 | 브레드보드, 점퍼선 |
| 개발 언어 | Python 3 |
| 라이브러리 | Adafruit DHT, SSD1306, Blinka, Pillow |

---


# 3. 센서

## 3-1 센서의 개념

센서(Sensor)는 온도, 습도, 조도, 거리 등 물리적 환경의 변화를 감지하여 전기 신호 또는 디지털 데이터로 변환하는 장치이다.

| 측정 대상 | 센서 예시 | 출력 데이터 |
|---|---|---|
| 온도 | DHT22 | ℃ |
| 습도 | DHT22 | %RH |
| 조도 | 조도 센서 | 아날로그 또는 디지털 값 |
| 거리 | 초음파 센서 | cm |
| 압력 | 기압 센서 | hPa |


## 3-2 아날로그와 디지털 신호

<img width="980" height="466" alt="image" src="https://github.com/user-attachments/assets/b702cd0f-9d80-49d6-9257-4bd5b7b2c4a1" />

---

# 4. I²C 통신

## 4-1 I²C란

 - I²C(Inter-Integrated Circuit)는 SDA와 SCL 두 신호선을 사용하여 여러 장치를 연결하는 직렬 통신 방식이다.

```
       Raspberry Pi
            |
       +----+----+
       |         |
      SDA       SCL
       |         |
       +----+----+
            |
         I2C Bus
            |
       +----+----+
       |         |
      OLED    I2C Sensor
      0x3C      0x48

```

## 4-2 SDA와 SCL

<img width="840" height="409" alt="image" src="https://github.com/user-attachments/assets/e0c49280-c0fa-4053-9e98-f7b643d8ae93" />

- SDA : 데이터와 주소를 전송하는 신호선
- SCL : 데이터 전송 타이밍을 맞추는 클록 신호

## 4-3 I²C의 특징

- 두 개의 신호선을 사용하여 배선을 줄일 수 있다.

- 여러 장치가 하나의 버스를 공유할 수 있다.

- 각 장치는 주소를 통해 구분한다.

- 일반적으로 7비트 장치 주소를 사용한다.

- SDA와 SCL에는 풀업 저항이 필요하다.

---


# 5. 하드웨어 연결

## 5-1 DHT 실습

<img width="1000" height="650" alt="KakaoTalk_20261025_165755627" src="https://github.com/user-attachments/assets/23e8bef0-cdde-415b-83a5-592587b0d6a5" />



| DHT22 핀 | Raspberry Pi |
|---|---|
| VCC | 센서 사양에 맞는 전원 |
| DATA | GPIO17 (물리 핀 11) |
| GND | GND |



## 5-2  I²C_OLED 실습

> MF 점퍼선이 부족함으로 추후 추가예정


| OLED 핀 | Raspberry Pi | 물리 핀 |
|---|---|---|
| VCC | 모듈 사양에 맞는 전원 | 모듈별 확인 |
| GND | GND | 6번 등 |
| SDA | GPIO2 | 3번 |
| SCL | GPIO3 | 5번 |


---

# 6. 실습

## 6-1 DHT 실습 1

- 회로

<img width="1000" height="650" alt="KakaoTalk_20261025_165755627" src="https://github.com/user-attachments/assets/bc217d3e-1772-4478-89da-9fd8f04ed67d" />

- 코드

```py
import board  # Raspberry Pi의 핀 이름 제공
import adafruit_dht  # DHT 센서 드라이버
sensor = adafruit_dht.DHT22(  # 사용할 센서 모델 지정
    board.D17, use_pulseio=False  # BCM 17번, 비트뱅 방식
)
temperature = sensor.temperature  # 온도(섭씨) 읽기
humidity = sensor.humidity  # 상대습도(%RH) 읽기
print(f"온도: {temperature:.1f} ℃")  # 소수 첫째 자리로 표시
print(f"습도: {humidity:.1f} %RH")  # 값과 단위를 함께 출력
sensor.exit()  # 정상 실행 경로의 센서 자원 정리
```

- 결과
<img width="400" height="108" alt="첫번째" src="https://github.com/user-attachments/assets/7fdfc6c4-42db-49ca-807e-3671ccd4389e" />


## 6-2 DHT 실습 2

- 회로

> 6-1과 상동

- 코드

```py
import time  # 측정 사이 대기
from datetime import datetime  # 측정 시각 기록
# sensor 초기화 후 실행하며, exit()는 반복 종료 뒤에 배치
for count in range(1, 11):  # 1부터 10까지 총 10회
    temperature = sensor.temperature  # 온도 읽기
    humidity = sensor.humidity  # 습도 읽기
    now = datetime.now().strftime("%H:%M:%S")  # 시:분:초
    print(f"{count:02d} {now} | "  # 순번을 01~10으로 표시
          f"{temperature:.1f} ℃ | "  # 소수 첫째 자리 온도
          f"{humidity:.1f} %RH")  # 습도와 단위
    time.sleep(2.0)  # 처리 후 2초 기다리고 다음 측정
```

- 결과
<img width="548" height="138" alt="2" src="https://github.com/user-attachments/assets/263ef964-7944-44fb-baec-400d66b27b2f" />


## 6-3 DHT 실습 3

- 회로

> 6-1과 상동

- 코드

```py

import time  # 측정 사이 대기
from datetime import datetime  # 측정 시각 기록
import board  # Raspberry Pi의 핀 이름 제공
import adafruit_dht  # DHT 센서 드라이버

# 기존 실습 환경 유지 (BCM 17번)
sensor = adafruit_dht.DHT22(
    board.D17, use_pulseio=False
)

# 성공 및 실패 횟수 초기화
success = failure = 0

try:
    for count in range(1, 11):  # 총 10회 측정
        now = datetime.now().strftime("%H:%M:%S")

        try:
            t = sensor.temperature  # 온도(℃)
            h = sensor.humidity  # 상대습도(%RH)

            # 값이 없는 경우
            if t is None or h is None:
                raise ValueError("값 없음")

            # 정상 범위 검사
            if not (-40 <= t <= 80 and 0 <= h <= 100):
                raise ValueError("범위 초과")

            # 정상 측정
            success += 1
            print(
                f"{count:02d} {now} | 정상 | "
                f"{t:.1f} ℃ | {h:.1f} %RH"
            )

        except RuntimeError as error:
            failure += 1
            print(f"{count:02d} {now} | 재시도 | {error}")

        except ValueError as error:
            failure += 1
            print(f"{count:02d} {now} | 제외 | {error}")

        time.sleep(2.0)  # 2초 대기

finally:
    sensor.exit()  # 센서 자원 정리

# 최종 측정 결과
print("-" * 45)
print(f"총 측정 횟수 : {success + failure}회")
print(f"정상 측정   : {success}회")
print(f"실패 측정   : {failure}회")
```

- 결과 

<img width="445" height="235" alt="3" src="https://github.com/user-attachments/assets/af021d9d-cdcc-4c6f-9ece-d043224015b0" />


## 6-4 I²C통신 실습

- 회로

<img width="900" height="550" alt="KakaoTalk_20261026_235627528_03" src="https://github.com/user-attachments/assets/9d89cfa1-0921-4518-9ec4-c0d25557cd08" />

- 결과

<img width="350" height="600" alt="KakaoTalk_20261026_235627528_02" src="https://github.com/user-attachments/assets/6035507f-c2c3-4d51-bbbe-9f0cf8bc9fbe" />


## 6-5 I²C통신 실습2

- 회로

> 6-4와 상동

- 결과

<img width="900" height="550" alt="KakaoTalk_20261026_235627528_01" src="https://github.com/user-attachments/assets/80cd3320-abfa-4606-9dfd-4eb50e3ffa5b" />


## 6-6 DHT + I²C통신 실습

- 회로

<img width="1000" height="650" alt="KakaoTalk_20261026_235644677" src="https://github.com/user-attachments/assets/2a7c2371-c734-408d-bccd-f7460e988b37" />

- 결과

<img width="900" height="550" alt="KakaoTalk_20261026_235627528" src="https://github.com/user-attachments/assets/61dc4702-ae64-41f8-9398-8d6d53c331cc" />




<video controls width="600">
  <source src="https://github.com/user-attachments/assets/11b1b674-5207-4119-b704-f6de8c28259a" type="video/mp4">
</video>


 