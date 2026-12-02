# VesselCore

컨테이너 양적하 계획 · 선박 기술 자료 · 관계기관 양식 · 선박 위치를 한 프로그램에서 다루는 Windows 프로그램입니다.

## 내려받기

- **안내 페이지:** https://gmpark-creator.github.io/vesselcore-releases/
- **바로 받기(항상 최신):** https://github.com/gmpark-creator/vesselcore-releases/releases/latest/download/VesselCore-Setup.exe

Windows 10 · 11 (64비트). 관리자 권한 없이 설치됩니다.

## 설치

1. 받은 설치 파일을 실행합니다. Edge가 "일반적으로 다운로드되지 않습니다"라고 하면 `…` → `유지` → `자세히 표시` → `그래도 유지`.
2. 파란 "Windows의 PC 보호" 창이 뜨면 `추가 정보` → `실행`. (서명 인증서가 없는 프로그램이라 처음 설치할 때 한 번 나옵니다.)
3. 설치 대상("현재 사용자만")과 폴더는 그대로 두고 설치합니다.

## 업데이트

자동입니다. 프로그램이 켜져 있으면 시작할 때와 한 시간마다 새 버전을 확인해 내려받고, 프로그램을 닫을 때 설치합니다. 바로 적용하려면 프로그램 안의 `업데이트` → `설치 후 다시 시작`.

## 이 저장소에 대해

새 버전마다 [Releases](https://github.com/gmpark-creator/vesselcore-releases/releases)에 설치 파일(`VesselCore-<버전>-setup.exe`)과 자동 업데이트 정보(`latest.yml`)를 올립니다. 게시되면 [자동 작업](.github/workflows/stable-installer.yml)이 같은 설치 파일을 `VesselCore-Setup.exe` 이름으로 한 벌 더 붙여서, 위의 "바로 받기" 주소가 언제나 최신 버전을 줍니다.
