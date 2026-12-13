# 🛠️ Troubleshooting

개발 및 운영 과정에서 발생한 문제와 대응 내용을 정리합니다. 해결이 확인된 항목과 실험·추가 검증이 필요한 항목을 구분하였습니다.

## 1. FastAPI Cloud 배포 오류

**문제:** 배포 환경에서 FastAPI CLI 실행 시 fastapi[standard] 설치를 요구하며 애플리케이션이 시작되지 않았습니다.

**원인:** 로컬과 배포 환경의 설치 의존성이 일치하지 않았고, ASGI 진입점 탐지 및 미디어 실행 파일 준비가 필요했습니다.

**해결**
- pyproject.toml에 배포용 FastAPI 의존성을 명시하고 ASGI 진입점을 추가했습니다.
- FFmpeg/FFprobe가 없는 환경을 고려하여 static-ffmpeg 기반 실행 파일 준비 로직을 추가했습니다.
- GitHub Actions에서 Python 3.11, FFmpeg, 테스트 의존성 설치 후 pytest를 실행하도록 구성했습니다.

**관련 변경:** [CLI 의존성](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/d8a99af), [FFmpeg 의존성](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/d61254d)

## 2. Whisper 실행 시 메모리 부족 (OOM)

**문제:** 무료 호스팅 환경에서 Whisper 모델을 로딩하지 못했으며, EC2에서도 영상 처리 중 메모리 부족 문제가 발생했습니다.

**원인:** 웹 API와 음성 인식 모델을 동일한 인스턴스에서 실행하여 모델 로딩 및 추론 시 메모리 사용량이 증가했습니다.

**대응 과정**
- 무료 호스팅의 제약을 확인한 뒤 AWS EC2 환경에서도 배포를 시도했습니다.
- faster-whisper의 모델 크기 및 연산 정밀도를 변경해 처리 시간과 자원 사용량을 비교했습니다. CPU 환경에서는 INT8 연산을 검토했습니다.
- 실행 환경에 따라 Whisper 장치를 선택하도록 구현했습니다.
- Whisper만 별도 작업자로 분리하는 AWS Batch 구조도 실험했으나, 비용과 운영 복잡도로 인해 최종 상시 운영 구조에는 반영하지 않았습니다.

**결과 및 한계:** 로컬에서 faster-whisper base INT8로 약 233초에서 약 81초로 단축한 중간 측정 기록이 있습니다. 메모리 문제가 모든 환경에서 해결되었다는 의미는 아니며, 최종 성능은 로컬 환경 기준으로 평가하였습니다.

**관련 변경:** [Whisper 장치 자동 선택](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/7d1c069)

## 3. Gemini 자막 교정 지연 및 일시적 API 실패

**문제:** 긴 영상에서 자막 교정 요청을 순차적으로 처리하여 대기 시간이 증가했습니다. API 호출 중 429 및 응답 검증 실패도 관측되었습니다.

**원인:** 자막 구간별 반복 호출, 외부 API의 요청 제한 및 응답 형식 불일치 가능성이 있었습니다.

**해결**
- 자막을 구간 수와 문자 수 기준으로 배치하여 LLM에 전달했습니다.
- 배치 병렬 처리와 동시 요청 수 제어를 적용했습니다. 기본 예시는 동시 요청 3개, 배치당 16개 구간 및 6,000자입니다.
- 일시적 오류에 대한 제한된 재시도와 배치별 처리 시간 로그를 추가했습니다.
- AI 분석 결과와 기존 자막을 재사용하도록 처리 흐름을 개선했습니다.

**결과:** 최종 발표의 로컬 실험에서 자막 교정 시간 52.54% 단축을 확인했습니다. 429 및 모든 AI 응답 오류가 완전히 제거된 것은 아니며, 분석 실패의 진단 로그를 추가했습니다.

**관련 변경:** [병렬화](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/7a167ad), [재시도](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/272aeb6), [캐시 재사용](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/78e3976), [분석 실패 로그](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/44431f3)

## 4. React–FastAPI 연동 시 CORS 오류

**문제:** Vercel 프리뷰 배포 주소가 변경될 때 백엔드 API 요청이 브라우저에서 차단되었습니다.

**원인:** 고정 Origin 목록에 새 프리뷰 주소가 포함되지 않았습니다.

**해결:** 로컬 및 운영 Origin 설정을 분리하고, 프로젝트의 지정된 Vercel 프리뷰 호스트 패턴을 허용하도록 CORS 설정을 수정했습니다. 모든 Origin을 무조건 허용하는 방식은 사용하지 않았습니다.

**관련 변경:** [Vercel 프리뷰 CORS](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/f80ac1a)

## 5. 영상 분석 및 렌더링 진행률 고정

**문제:** 작업이 진행 중임에도 화면에서 분석 또는 영상 생성 진행률이 특정 값에 머무는 문제가 있었습니다.

**원인:** 실제 처리 단계의 상태 갱신이 작업 조회 응답에 충분히 반영되지 않았습니다.

**해결:** 작업 상태와 진행률을 갱신하는 로직을 개선하고, jobId 기반으로 프론트엔드가 작업 상태를 확인할 수 있도록 했습니다. 로딩 UI에서도 정확한 진행 상황을 제공하기 어려운 단계는 시각적 로딩 표시를 사용했습니다.

**관련 변경:** [진행률 수정 PR #55](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/pull/55)

## 6. 자막 전처리 결과와 최종 편집 영상 불일치

**문제:** 자막 교정 결과가 생성되었어도 전체 자막 조회나 렌더링에서 원본 자막이 사용되는 문제가 있었습니다. 첫 추천 구간의 자막 싱크 문제도 관측되었습니다.

**해결:** 자막 조회와 렌더링에 전처리된 자막을 우선 적용하도록 변경하고, 원본 자막 ID와 타임스탬프를 유지하는 구조를 사용했습니다. 추천 구간과 자막 시간의 매핑을 별도로 검증할 필요가 있습니다.

**관련 변경:** [전처리 자막 우선 적용](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/0ff967f)

## 7. 미리보기와 렌더링 영상의 제목 및 색상 불일치

**문제:** 편집 화면에서 지정한 템플릿 배경색 및 제목 글자별 색상이 최종 영상에 반영되지 않았습니다. 긴 추천 주제도 쇼츠 제목에서 잘리는 문제가 발생했습니다.

**해결:** 렌더링 입력 모델과 FFmpeg 합성 로직에 사용자 지정 색상을 연동하고, 추천 주제 제목 길이를 백엔드에서 공백 포함 12~20자로 검증하도록 수정했습니다. 표시 단계에서 임의로 문자열을 자르기보다 생성 단계에서 길이를 제한하고 원문을 유지하도록 개선했습니다.

**관련 변경:** [색상 연동](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/9d9d8ac), [제목 검증](https://github.com/K-Video-Editing-AI-Assistant/K-Video-Editing-AI-Assistant-Backend/commit/c8c6de2)

---

[← Home](Home)