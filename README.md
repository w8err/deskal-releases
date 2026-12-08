# Deskal 설치 파일

Deskal은 구글 캘린더 일정을 바탕화면에 월간 달력으로 띄워 주는 Windows 프로그램입니다.
이 저장소에는 설치 파일만 있습니다(코드는 없음).

## 받기

[최신 버전 받기](https://github.com/w8err/deskal-releases/releases/latest) 에서 `Deskal-Setup-<버전>.exe`를 받아 실행하세요.

- 'Windows의 PC 보호' 창이 나오면 [추가 정보] → [실행]을 누르세요. (서명이 없는 개인 프로그램이라 나오는 안내예요.)
- 관리자 권한 없이 내 계정에만 설치돼요.
- 구글 계정으로 쓰려면 먼저 만든 사람에게 Gmail 주소를 보내 테스트 사용자로 등록해 달라고 하세요.

## 업데이트

1.1.0부터는 Deskal이 켜질 때와 하루에 한 번쯤 이곳의 최신 릴리스를 확인하고, 새 버전이 있으면 "새 버전 X.Y.Z가 있어요. 업데이트할까요?"라고 물어요.
[업데이트]를 누르면 설치 파일을 받아 SHA256을 확인한 뒤 조용히 설치하고 다시 켜져요. 설정과 구글 연결은 그대로예요.

## 파일 확인

각 릴리스에는 `Deskal-Setup-<버전>.exe.sha256` 파일이 함께 있어요. 직접 확인하려면 PowerShell에서:

```powershell
Get-FileHash .\Deskal-Setup-1.1.0.exe -Algorithm SHA256
```

나온 값이 .sha256 파일의 값과 같아야 해요.
