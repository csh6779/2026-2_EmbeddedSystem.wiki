# 1. 학습 목표

- Raspberry Pi 4에 Raspberry Pi OS를 설치하고, SSH와 VS Code Remote-SSH를 이용해 원격 개발 환경을 구축한다. 이후 Python 파일을 원격에서 실행하고 GitHub에 업로드한다.

# 2. 실습 환경

| 항목 | 내용 |
|---|---|
| 보드 | Raspberry Pi 4 |
| 저장장치 | microSD 16GB |
| OS | Raspberry Pi OS 64-bit |
| 사용자 이름 | sh |
| 호스트 이름 | sh |
| 최종 유선 IP | 172.30.1.100 |
| 개발 도구 | VS Code Remote-SSH |
| 주요 언어 | Python |

# 3. Raspberry Pi OS 설치

Raspberry Pi Imager를 사용해 microSD 카드에 Raspberry Pi OS를 설치한다.

설정 항목은 다음과 같다.

- 장치: Raspberry Pi 4
- OS: Raspberry Pi OS 64-bit
- 저장소: microSD 카드
- 호스트 이름: sh
- 사용자 이름: sh
- 지역: Seoul / Asia-Seoul
- Wi-Fi 정보 입력
- SSH 활성화
- 비밀번호 인증 사용

> **팁:** 사용자 이름과 호스트 이름은 서로 다른 개념이다. SSH 접속 시에는 사용자 이름을 정확히 입력해야 한다.

# 4. 첫 부팅과 IP 확인

microSD 카드를 Raspberry Pi에 장착한 뒤 전원을 연결한다.  
첫 부팅 후 노트북에서 IP 주소를 확인한다.

사용한 명령어:

```bash
ping -4 sh.local
arp -a
Test-NetConnection 172.30.1.100 -Port 22
```

# 5. SSH 접속

Windows PowerShell에서 다음 명령으로 접속한다.

```bash
ssh sh@172.30.1.100
```
# 6. Vscode Remote-SSH 연결

1. Vscode 확장 메뉴에서 ``Remote-SSH``설치
2. ``Ctrl + Shift + P ``
3. ``Remote-SSH : Connect to Host ...`` 선택
4. 접속 대상 입력
``` bash
sh@172.30.1.100
```
5. 운영체제는 Linux 선택
6. 원격 폴더 ``/home/sg/projects/week02``열기


# 6. Python 원격 실행 확인

> 9-3 Python 실행 - 실습 항목에 적어놓음

https://github.com/csh6779/2026-2_EmbeddedSystem/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD#9-%EC%8B%A4%EC%8A%B5

# 7. Python 가상환경 설정

> 9-5 가상환경 - 실습 항목에 적어놓음

https://github.com/csh6779/2026-2_EmbeddedSystem/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD#9-%EC%8B%A4%EC%8A%B5


# 8. Git과 GitHub업로드

> 9-6 Git 연동 - 실습 항목에 적어놓음

https://github.com/csh6779/2026-2_EmbeddedSystem/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD#9-%EC%8B%A4%EC%8A%B5

# 10. 실습

> 9. 실습 - 전체적인 내용을 해당 항목에 적어놓음

https://github.com/csh6779/2026-2_EmbeddedSystem/wiki/2%EC%A3%BC%EC%B0%A8-%EC%9B%90%EA%B2%A9-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD#9-%EC%8B%A4%EC%8A%B5










