# 1. 학습 목표

- Raspberry Pi의 GPIO 출력을 이용하여 LED를 직접 제어한다.

----

# 2. 실습 준비물

| 준비물 | 용도 |
|---|---|
| Raspberry Pi 4 | GPIO 제어 |
| LED | GPIO 출력 상태 확인 |
| 270~330Ω 저항 | LED 전류 제한 |
| 브레드보드 | 회로 구성 |
| 점퍼선 | GPIO와 회로 연결 |
| Python 3 | GPIO 제어 프로그램 실행 |
| gpiozero | Raspberry Pi GPIO 제어 라이브러리 |

---

# 3. GPIO 출력 원리

GPIO는 General Purpose Input/Output의 약자로, Raspberry Pi에서 외부 장치와 신호를 주고받기 위해 사용하는 핀이다.

## HIGH

```
논리값 : 1
전압 : 약 3.3V
LED : ON
```

GPIO가 HIGH가 되면 약 3.3V가 출력되고 회로에 전류가 흐르면서 LED가 켜진다.

## LOW

``` 
논리값 : 0
전압 : 약 0V
LED : OFF
```

GPIO가 LOW가 되면 출력 전압이 약 0V가 되어 LED가 꺼진다.

---

# 4. LED와 저항

LED는 일반 전구와 달리 극성이 존재한다. 일반적으로 LED는 다음과 같이 구분한다.

```
양극(+) -> GPIO방향 (긴 다리)
음극(-) -> GND방 (짧은 다리)
```

LED에 과도한 전류가 흐르면 LED 또는 GPIO가 손상될 수 있기 때문에 반드시 저항을 직렬로 연결한다.

이번 실습에서는 약 270~330Ω의 저항을 사용하며, 저항값은 음의 법칙으로 이해할 수 있다.

```
V = IR
I = V / R
```

---

# 5. 회로 구성
 
기본 회로의 전류 경로는 다음과 같다.

``` 
GPIO17
   │
   ▼
[ 저항 ]
   │
   ▼
[ LED ]
   │
   ▼
  GND
```

## 5-2 실제 회로 구성

<img width="535" height="216" alt="image" src="https://github.com/user-attachments/assets/2c9a1a11-6112-43ca-b430-cd382af1cd74" />

> 실제 구성한 회로

<img width="1400" height="1050" alt="image" src="https://github.com/user-attachments/assets/7c6a5e47-dfbd-42cc-a274-ddca5d1f44b7" />



---

# 6. python 실습

## 6-1 실습 환경

- 실습 폴더 생성

```cmd
mkdir -p ~/project/week03
cd ~/project/week03
```

- Python 버전 확인

```py
python3 --version
```

- gpiozero 라이브러리 확인

```py
python3 -c "import gpiozero; print(gpiozero.__version__)"
```

- 실습 파일 구조

```
week_3
├── led_on.py
├── blink.py
├── pwm_led.py
└── status_led.py
```

## 6-2 LED 기본 점등

```py
# led_on.py
from gpiozero import LED
from time import sleep

led = LED(17)

led.on()
sleep(2)

led.off()
led.close()
```

> 실습 영상

https://github.com/user-attachments/assets/450eeef2-f912-4b30-8c4c-16673b4ce519




## 6-3 안전한 종료 처리

```py
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    led.on()
    sleep(2)

finally:
    led.off()
    led.close()
```

## 6-4. LED 반복 점멸

```py
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    for count in range(5):
        led.on()
        sleep(1.0)

        led.off()
        sleep(1.0)

        print(count + 1)

finally:
    led.close()
```

> 실습 영상

https://github.com/user-attachments/assets/d593960d-9b93-4e80-a2da-bcd95abd7edc



### 점멸 시간 변경

```py
led.on()
sleep(0.2)

led.off()
sleep(0.8)
```

> 이렇게 수정함으로써 LED는 짧게 켜지고 상대적으로 길게 꺼지는 패턴을 만들 수 있다.


## 6-4 gpiozero의 blink()

- gpiozero에서는 직접 반복문을 작성하지 않고 blink()를

```py
# blink.py
from gpiozero import LED
from signal import pause

led = LED(17)

led.blink(
    on_time=0.2,
    off_time=0.8
)

try:
    pause()

finally:
    led.close()
```

- blink()는 LED 점멸을 간단하게 표현할 수 있으며 백그라운드에서 점멸 동작이 진행된다.
- pause()는 프로그램이 바로 종료되지 않도록 이벤트를 기다리는 역할을 한다.

> 실습 영상

https://github.com/user-attachments/assets/03e084cb-afdf-4479-9d2e-2aad252f0d0b


## 6-5 PWM을 이용한 LED 점등

> PWM은 **Pulse Width Modulation(펄스 폭 변조)**의 약자이다.

- GPIO를 매우 빠르게 HIGH와 LOW로 반복하면서 HIGH 상태가 유지되는 시간의 비율을 변경하며 이러한 비율을 **Duty Cycle(듀티비)** 라고 한다.

```py
# pwm_led.py
from gpiozero import PWMLED
from time import sleep

led = PWMLED(17)

try:
    for value in [0.0, 0.25, 0.5, 0.75, 1.0]:
        led.value = value

        print(f"duty={value:.2f}")
        sleep(2)

    led.pulse(
        fade_in_time=1,
        fade_out_time=1
    )

    sleep(6)

finally:
    led.close()
```

> 실습영상

## 6-6 상태전달

<img width="519" height="290" alt="image" src="https://github.com/user-attachments/assets/38618244-8444-4cb6-a828-c32602f317c6" />


```py
# status_led.py
from gpiozero import LED
from time import sleep

led = LED(17)

def show_ok():
    led.blink(1.0, 1.0)

def show_warning():
    led.blink(0.2, 0.2)

def show_error():
    led.off()

    for _ in range(3):
        led.on()
        sleep(0.1)

        led.off()
        sleep(0.1)

    sleep(1.5)
```

> 실습영상

---

# 7. 문제 해결
<img width="559" height="287" alt="image" src="https://github.com/user-attachments/assets/16f52a1b-3ce9-41c0-9fa7-63a19ccc9467" />















