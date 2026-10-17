# 1. 학습 목표
- Python의 gpiozero 라이브러리를 이용해 GPIO 입출력을 제어한다.
- 버튼의 Pull-up, Pull-down 방식과 Rising Edge, Falling Edge의 차이를 이해한다.
- 실제 회로를 구성하고 Python 프로그램으로 동작을 확인한다.

---

# 2. 실습 준비물

<html>
<body>
<!--StartFragment-->
구분 | 내용
-- | --
보드 | Raspberry Pi 4 Model B
언어 | Python 3
라이브러리 | gpiozero
버튼 입력 | GPIO17 (물리 핀 11)
LED 출력 | GPIO18 (물리 핀 12)
GND | 물리 핀 6
부품 | 푸시버튼, LED, 330Ω 저항, 브레드보드, 점퍼선
개발 환경 | SSH 원격 접속, Python 가상환경

<!--EndFragment-->
</body>
</html>

---

# 3. 이론 정리

## 3-1 GPIO 입력과 출력

<img width="1004" height="460" alt="image" src="https://github.com/user-attachments/assets/8dd36e93-497a-45d9-80de-a1befd668607" />

GPIO(General Purpose Input/Output)는 Raspberry Pi에서 외부 전자 장치와 신호를 주고받기 위해 사용하는 범용 입출력 핀이다.


## 3-2 푸쉬버튼 구조

<img width="974" height="509" alt="image" src="https://github.com/user-attachments/assets/9a4f17e7-0ffc-4228-a754-e0584dd1006a" />

- 4핀 택트 스위치는 같은 쪽에 있는 두 핀이 내부적으로 연결되어 있으며, 버튼을 누르면 서로 다른 접점 그룹이 연결된다.
> 평상시: 접점 그룹 사이가 분리되어 전류가 흐르지 않는다.

> 버튼을 누름: 접점 그룹이 연결되어 전류가 흐를 수 있다.

> 버튼을 놓음: 접점이 다시 분리된다.

---

# 4. 회로 구성

## 4-1 버튼 실습 회로

<img width="930" height="503" alt="image" src="https://github.com/user-attachments/assets/59960a08-b2b9-4b84-8177-3d748850fdbb" />

## 4-2 LED 연결 회로 실습

<img width="922" height="483" alt="image" src="https://github.com/user-attachments/assets/5b5720cf-de9a-4cac-b7a4-c4d37c888c2e" />

---

# 5. python 실습

## 5-2 실습 환경

- 실습 폴더 생성

```cmd
mkdir -p ~/project/week05
cd ~/project/week05
```
- python 버전 확인

```cmd
python3 --version
```

## 5-3 실습

### 5-3-1 버튼 실습1

- 회로 구성

<img width="1000" height="650" alt="KakaoTalk_20261017_170253280" src="https://github.com/user-attachments/assets/d78524bc-6694-410d-ad05-57bc7c56d9c5" />

- 실습 결과
<img width="392" height="54" alt="첫번째 실습" src="https://github.com/user-attachments/assets/7072dc9c-98e3-4c57-9896-7697643220a6" />


### 5-3-2 버튼 실습2

- 회로구성

> 5-3-1과 동일

- 실습 결과
<img width="314" height="208" alt="두번째실습" src="https://github.com/user-attachments/assets/2b3ab8e5-8ee5-4ea9-bed6-57d8566ae693" />

--- 

### 5-3-3 이벤트 실습

- 회로구성

> 5-3-1과 동일

- 실습 결과
<img width="457" height="146" alt="세번째" src="https://github.com/user-attachments/assets/fb091187-34e2-4f13-9804-9f60bef9eb21" />

### 5-3-4 이벤트 실습2

- 회로구성

> 5-3-1과 동일

- 실습 결과
<img width="575" height="171" alt="네번째(눌르고 있을 땐 pressed뜨고 때면 released라고 뜸)" src="https://github.com/user-attachments/assets/3d771a81-055b-487e-806a-f586b6777782" />

> 누르고 있는 상황에서는 pressed, 손을 때면 relased라고 출력

---

### 5-3-5 LED 연결 

- 회로구성

<img width="1000" height="650" alt="KakaoTalk_20261017_170253280_03" src="https://github.com/user-attachments/assets/d7d435c3-5bae-4398-b68c-469a212a527e" />

- 실습 결과

<img width="1000" height="650" alt="KakaoTalk_20261017_170253280_02" src="https://github.com/user-attachments/assets/1444ad20-dc08-44b7-8175-255e7dc3cc0e" />

> 버튼을 누르면 LED가 점등하고 때면 LED가 꺼지는 것을 볼 수 있음

### 5-3-6 LED 연결2

- 회로구성

> 5-3-5 동일

- 실습 결과

> 누르기 전
<img width="1000" height="650" alt="KakaoTalk_20261017_170253280_03" src="https://github.com/user-attachments/assets/46a49233-dd4c-4b5c-8079-505bb22a4591" />

> 누른 후
<img width="1000" height="650" alt="KakaoTalk_20261017_170253280_04" src="https://github.com/user-attachments/assets/fc4edf8d-044c-44ed-b1d9-74e79ccbc52b" />

> 출력창
<img width="408" height="118" alt="여섯번째(한번 눌러서 키고 다시 눌러서 끄기" src="https://github.com/user-attachments/assets/cdd9b01b-84bb-4bde-b771-8ba839b8ca46" />

---

### 5-3-7 바운스

- 실습 결과
<img width="430" height="143" alt="일곱번째 바운스타임" src="https://github.com/user-attachments/assets/5cc12adc-2baf-409b-994b-136d967218b7" />


### 5-3-8 바운스2

- 실습 결과
<img width="436" height="143" alt="여덟번째" src="https://github.com/user-attachments/assets/c8457e95-aa05-44a7-9102-ce62906b06b7" />
