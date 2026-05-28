# 운영, CI/CD, OCR, 백업

## Jenkins CI/CD

Jenkins는 GitHub main 브랜치 변경을 기준으로 앱 서버에 배포합니다.

```text
GitHub push
  -> Jenkins checkout
  -> SSH to app server
  -> git fetch/reset
  -> docker compose config
  -> docker compose up -d --build backend frontend
```

주의:

- SSH private key는 Jenkins 서버 로컬에만 둡니다.
- Wiki와 README에는 실제 Jenkins 주소, 서버 IP, private key 경로를 기록하지 않습니다.
- Docker 권한은 배포 사용자 기준으로 사전에 설정합니다.

## OCI 서버 구성

운영은 앱 서버와 데이터 서버를 분리합니다.

| 서버 | 역할 |
| --- | --- |
| 앱 서버 | Backend, Frontend, Nginx 연동, 앱 배포 |
| 데이터 서버 | MariaDB, MinIO, Redis, 백업 대상 데이터 |

실제 서버 이름, IP, 포트는 환경변수와 서버 로컬 문서로만 관리합니다.

## OCR/AI 서버

OCR/AI 서버는 별도 Windows PC에서 운영합니다.

구성:

- Python 가상환경
- FastAPI OCR 서버
- PaddleOCR
- Ollama Gemma 계열 모델
- 선택적으로 n8n 워크플로

Backend는 다음 방식으로 호출합니다.

```text
Frontend
  -> Backend /api/ledger/ocr/analyze
  -> OCR/AI server or n8n workflow
  -> OCR text + structured result
  -> Frontend preview
```

운영 환경변수 예시:

```env
LEDGER_OCR_ENABLED=true
LEDGER_OCR_BASE_URL=http://<ocr-private-host>:8765
LEDGER_OCR_WORKFLOW_URL=http://<n8n-private-host>:5678/webhook/<workflow>
LEDGER_OCR_API_KEY=<server-only-secret>
```

OCR 서버가 꺼져 있어도 일반 가계부 기능이 동작해야 합니다.

## Redis

Redis는 캐시와 상태 저장에 사용합니다. 현재 인프라 구성에 따라 단일 Redis 또는 캐시/상태 분리 Redis를 선택할 수 있습니다.

운영 방향:

- 불필요한 Redis 인스턴스는 정리
- 데이터 서버 쪽 Redis로 연결
- Redis 장애가 전체 서비스 장애로 번지지 않도록 애플리케이션 fallback 확인

## 백업

백업은 DB와 MinIO 파일을 Google Drive로 전송하는 구조입니다.

운영 원칙:

- 백업 파일 생성
- Google Drive 업로드
- 업로드 성공 후 로컬 백업 산출물 삭제
- 오래된 임시 파일 정리
- 백업 로그 확인

로컬 백업 파일이 계속 누적되면 서버 디스크가 가득 찰 수 있으므로, 백업 스크립트와 cron 로그를 주기적으로 확인합니다.

## 민감정보 금지

다음 정보는 GitHub README/Wiki/커밋에 포함하지 않습니다.

- 실제 서버 IP와 비공개 접속 정보
- SSH private key
- DB/Redis/MinIO/OCR API key
- `.env` 파일
- 실제 영수증, 결제 캡처, 개인 사진 원본
- OCR 모델 캐시와 가상환경
