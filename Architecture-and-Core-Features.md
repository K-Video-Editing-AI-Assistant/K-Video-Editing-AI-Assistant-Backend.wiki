# 🏗️ Architecture & Core Features

## 1. 시스템 구성

```mermaid
flowchart TD
  F[React / Vercel] --> A[FastAPI]
  A --> S[Application Service]
  S --> J[Job Scheduler]
  J --> W[faster-whisper]
  W --> P[Transcript Preprocessor]
  P --> G[Gemini Analysis]
  G --> D[(File Storage)]
  S --> R[Topic-based Recommendation]
  D --> R
  R --> F
  F --> A
  J --> E[FFmpeg Render]
  E --> D
```

- React는 영상 업로드, 주제 선택, 편집 및 다운로드 UI를 제공합니다.
- FastAPI는 HTTP 요청 검증, 응답, 작업 접수를 담당합니다.
- Application Service가 AI 및 영상 처리 모듈을 연결합니다.
- 내부 작업 스케줄러가 장시간 작업을 처리하며, 프론트엔드는 jobId로 상태를 조회합니다.
- 파일 기반 저장소에 원본 영상, 자막, 분석 결과, 추천 구간, 최종 MP4를 관리합니다.

## 2. 기술 선정 이유

| 기술 | 선정 이유 |
| --- | --- |
| FastAPI | Python AI 라이브러리와 연동이 용이하고 Pydantic 기반 API 검증 및 Swagger 문서화 지원 |
| faster-whisper | 음성 인식 결과와 타임스탬프를 추출하며, 모델 크기 및 연산 정밀도 조절 가능 |
| Gemini | 발언 문맥 기반 자막 교정, 주제 분석 및 자연어 기반 추천 |
| FFmpeg / FFprobe | 영상 정보 검증, 구간 추출·병합·자막 및 제목 합성 |
| AWS EC2 / Nginx | 무료 호스팅의 자원 제한을 보완하기 위해 배포 환경을 실험하고 리버스 프록시 구성 |

## 3. 핵심 기능

### 영상 분석

영상 업로드 시 FFprobe로 유효성을 검사하고 작업을 접수합니다. Whisper로 자막과 시간을 추출한 후 전처리와 Gemini 분석을 수행합니다. 원본 자막 ID를 유지하여 교정 결과의 위치를 추적합니다.

### 추천 및 편집

추천 주제 또는 자연어 요청을 기준으로 관련 구간을 반환합니다. 기존 자막 및 분석 결과를 재사용하며, 사용자는 원하는 구간과 순서, 제목 및 자막 스타일을 수정할 수 있습니다.

### 최종 영상 생성

FFmpeg가 선택한 영상 구간을 병합하고 사용자가 지정한 스타일 및 키워드 강조를 반영하여 MP4를 생성합니다.

## 4. API 목록

| Method | Endpoint | 기능 |
| --- | --- | --- |
| GET | /api/v1/health | 서버 상태 |
| POST | /api/videos | 영상 업로드 (202 Accepted) |
| GET | /api/jobs/{jobId} | 작업 상태 |
| GET | /api/videos/{videoId}/transcript | 자막 조회 |
| GET | /api/videos/{videoId}/analysis | 분석 결과 |
| POST | /api/videos/{videoId}/recommendations | 추천 생성 |
| GET | /api/videos/{videoId}/recommendations/{recommendationId} | 추천 조회 |
| POST | /api/videos/{videoId}/renders | 영상 생성 (202 Accepted) |
| GET | /api/videos/{videoId}/renders/{renderId} | 생성 결과 |
| GET | /api/videos/{videoId}/renders/{renderId}/file | 영상 다운로드 |

## 5. 운영 및 개발 가이드

Python 3.11 및 FFmpeg/FFprobe 설치 후 저장소 README의 방법으로 가상환경 및 환경 변수를 구성합니다. 백엔드 로컬 실행 시 Swagger UI는 http://localhost:8000/docs 에서 확인할 수 있습니다.

현재 구현은 단일 프로세스 및 로컬 파일 저장을 사용하므로 다중 워커 실행, 자동 작업 복구, 확장형 분산 저장은 별도 설계가 필요합니다.

- [README 및 로컬 실행](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend)
- [Home](Home)
- [Troubleshooting](Troubleshooting)