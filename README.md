# 토목공사 시방서 작성기

[Windows x64 설치 파일 다운로드](https://github.com/mmmc06/civil-spec-studio-releases/releases/latest/download/CivilSpecStudio-win-Setup.exe) · [버전별 배포 내역](https://github.com/mmmc06/civil-spec-studio-releases/releases)

## 처음 설치할 때

**CivilSpecStudio-win-Setup.exe**를 내려받아 실행하세요. GitHub 로그인은 필요 없습니다. HWP와 PDF를 만들려면 자동화 기능이 있는 Windows용 한글과 본인의 KCSC 인증키가 필요합니다. 한글 뷰어만 설치된 환경에서는 문서를 생성할 수 없습니다.

## 업데이트

앱을 열면 새 버전을 확인합니다. 상단 **업데이트**를 누르고 **업데이트 및 재시작**을 선택하세요. 재시작 후 KCSC 인증키는 다시 입력해야 합니다.

### 기존 1.1.0~1.1.3 사용자

설정(톱니바퀴)에서 **업데이트 위치**에 아래 주소를 붙여 넣고 **저장 및 확인**을 누르세요. 기존 비공개 주소를 쓰던 PC에서 한 번만 설정하면 됩니다.

```
https://github.com/mmmc06/civil-spec-studio-releases/releases/latest/download
```

또는 작업을 마치고 앱을 종료한 뒤 최신 설치 파일을 실행하세요. 일반 종료 시 입력 중인 내용은 저장되지 않습니다.

## 배포 파일 안내

설치에는 EXE 파일만 필요합니다. 앱은 `channel.json`의 전자서명을 확인하고 버전별 `.nupkg` 파일의 SHA-256을 검증합니다. 이 검증은 Windows 설치 프로그램의 코드 서명과 별개입니다. 현재 설치 프로그램에는 Windows 공인 코드 서명이 없습니다.
