# 현재 시스템 개요

TravelLedger는 가계부, 여행 기록, 사진 지도, 파일 드라이브를 하나의 계정 기반 서비스로 묶은 개인 생활 기록 플랫폼입니다.

## 핵심 영역

| 영역 | 설명 |
| --- | --- |
| 메인 대시보드 | 가계부, 여행, 드라이브 요약을 한 화면에서 확인합니다. 팔레트/카드 기반 UI와 다크/라이트 모드를 지원합니다. |
| 가계부 | 달력, 빠른 거래 입력, 검색, 통계, 엑셀 가져오기, OCR 자동입력, 변경 이력 복구를 제공합니다. |
| 여행 | 여행 계획, 예산, 지출, 사진, 경로, 내 사진 지도, 공개/제한 공유를 제공합니다. |
| CalenDrive | 파일/폴더, 업로드/다운로드, 공유, 휴지통, 받은 파일 저장을 제공합니다. |
| 관리자 | 초대 링크와 운영용 기능을 일반 사용자 화면에서 분리합니다. |

## 기술 스택

Frontend:

- Vue 3
- JavaScript
- Vite
- Pinia
- GridStack
- Leaflet

Backend:

- Java 17
- Spring Boot 3.5
- Spring Security
- Spring Data JPA
- MariaDB
- Redis
- MinIO
- Apache POI

OCR/AI:

- Windows 1060 PC
- FastAPI
- PaddleOCR
- Ollama Gemma 계열 모델 또는 n8n 워크플로

Infra:

- Docker Compose
- OCI 앱 서버/데이터 서버 분리
- Jenkins 배포
- Nginx HTTPS
- rclone Google Drive 백업

## 운영 분리

```text
사용자 브라우저
  -> Nginx HTTPS
  -> Frontend / Backend
  -> MariaDB / MinIO / Redis
  -> 필요할 때만 OCR/AI 서버
```

OCR/AI 서버는 브라우저에 직접 노출하지 않습니다. Backend가 인증된 요청만 받아 OCR 서버 또는 n8n 워크플로로 전달합니다.

## 민감정보 처리

GitHub README와 Wiki에는 실제 운영 주소, private key, API key, DB password, Redis password, MinIO key를 기록하지 않습니다. 운영값은 서버 환경변수 또는 서버 로컬 env 파일로만 관리합니다.
