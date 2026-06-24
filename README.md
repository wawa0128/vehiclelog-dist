# 차량운행일지 — 배포 채널 (vehiclelog-dist)

안드로이드 **차량 운행일지 자동 기록** 앱의 APK 배포 + 인앱 자동 업데이트 채널입니다.
(소스코드는 비공개 저장소에서 관리)

## 설치
1. [최신 릴리스](https://github.com/wawa0128/vehiclelog-dist/releases/latest)에서 `app-release.apk` 다운로드
2. "이 출처의 앱 설치 허용" → 설치 (안드로이드 8.0+)

## 자동 업데이트
앱이 시작될 때 이 저장소의 `releases/latest`를 확인합니다.
릴리스 태그 `vN`(N=versionCode)이 설치된 버전보다 높으면 **앱 안에서 바로 업데이트** 다이얼로그가 뜹니다.

## 새 버전 배포 방법 (개발자)
소스 저장소에서 `app/build.gradle.kts`의 `versionCode`/`versionName`을 올린 뒤:

```powershell
powershell -ExecutionPolicy Bypass -File .\release.ps1 -Notes "이번 변경 내용"
```

→ 서명된 릴리스 빌드 + 이 저장소에 `vN` 릴리스 자동 생성.

> ⚠️ 반드시 **같은 릴리스 키스토어**로 빌드해야 폰에서 인플레이스 업데이트가 됩니다.

## 주요 기능
- 차량 블루투스 연결로 운행 자동 감지·기록 (포그라운드 서비스)
- 등록 장소 기반 업무/출퇴근/개인 자동 분류, 사업장 간 고정거리
- 여비교통비(C~K) 데이터 출력
- **주차 위치 찾기**: 블루투스가 끊긴 지점을 주차 위치로 저장 → 차량까지 도보 길안내
