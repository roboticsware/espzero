# Antigravity → Claude Code 마이그레이션 인수인계 문서 (`espzero`)

> 작성일: 2026-12-08  
> 이 문서는 Antigravity 에이전트가 `C:\dev\espzero` 저장소에서 수행한 작업 이력과 컨텍스트를 Claude Code가 이어받아 작업할 수 있도록 정리한 인수인계 문서입니다.

---

## 1. 프로젝트 개요 & 기술 스택
- **프로젝트**: **espzero** (`https://github.com/roboticsware/espzero`) — `picozero-rw`와 호환되는 API를 제공하는 ESP32 / ESP32-S3 / ESP32-C3용 MicroPython 라이브러리
- **로컬 경로**: `C:\dev\espzero` (활성 브랜치: `main`, 현재 버전: `0.1.2`)
- **문서 사이트**: Read the Docs (`https://espzero.readthedocs.io/`, 한국어 `docs/`, 영어 `docs/en/`, 우즈베크어 `docs/uz/` 3개국어 Sphinx `.rst`)
- **연관 저장소**:
  - `C:\dev\mu\mu64\mu\resources\esp32\espzero\` (Mu 에디터 내장 번들 — 동기화 필요)
  - `C:\dev\picozero` (기준 API 라이브러리)
  - `Z:\` (`oj-project`, `espzero-shim` 및 ESP 스튜디오 예제 연동)
- **구조**:
  - `espzero/`: 표준 패키지 디렉토리 레이아웃 (`faac1ef` 리팩터링 이후) — `_core.py`, `vision.py`, `audio.py`, `profiles/` (`_base.py`, `esp32_devkit_v1.py`, `esp32_s3_devkit.py`, `esp32_c3.py` 등)
  - `docs/` (한국어 기본), `docs/en/`, `docs/uz/`, `examples/` (`.. literalinclude::`로 문서와 동기화)
  - `pyproject.toml`, `package.json` (`mip` 설치용)

---

## 2. 빌드·문서·릴리즈 방법 (Windows / PowerShell)
```powershell
cd C:\dev\espzero
sphinx-build -b html docs _build
```
- **버전 릴리즈 체크리스트**:
  1. `pyproject.toml` 및 `package.json` 버전 동기화
  2. 3개국어 `changelog.rst` (`docs/changelog.rst`, `docs/en/changelog.rst`, `docs/uz/changelog.rst`) 업데이트
  3. Git 태그 생성 및 푸시 → GitHub Release 게시
  4. `C:\dev\mu\mu64\mu\resources\esp32\espzero\`로 최신 모듈 복사 및 `mu/logic.py`의 `DEFAULT_ESP32_LIB` 목록 확인

---

## 3. Antigravity 수행 작업 이력

### 2026-05-07 (대화 `c8d3a9a4`)
- `vision.py` 초기 구현 (`start_stream_to_pc` JPEG 스트리밍) 및 3개국어 `recipes.rst` AI Vision 섹션 추가.

### 2026-11-04 (대화 `65f7f4bd`) — 아키텍처 정비 및 `v0.0.3` 릴리즈
- 보드 프로필 시스템(`profiles/`) 및 백그라운드 스케줄링/상태머신 점검 (`_core.py`).
- ESP32-S3-WROOM 보드 실기기 테스트에서 발생한 `esp_temp_sensor` (`NoneType` 및 별칭 정책: `esp_temp_sensor`만 유지), `CapTouch`, `Button` 인터럽트 이슈 해결.
- `.gitignore`에 `.pyc` 추가, `v0.0.3` 태그/GitHub 릴리즈.

### 2026-11-19 ~ 11-28 (대화 `6f1a4556`, `1d936018`, 커밋 `70520df`, `96eb425`, `e34ce6e`, `7810c15`, `47ec044`, `2d7d720`, `b971474`, `faac1ef`)
- **I2S 오디오 & AI 음성/비전 API 구현**:
  - `audio.py` 추가: I2S 디지털 마이크(INMP441) Wi-Fi WAV 스트리밍(포트 `8081`), `audio.start_ai_receiver` 헬퍼.
  - `WiFi.start_ap`, `WiFi.serve`, `WiFi.async_serve` 헬퍼 추가 (`2d7d720`).
  - OLED 로봇 감정표현(얼굴 표정) API 및 다이어그램 추가, 메인 브랜치 체리픽 반영.
  - 3개국어 `recipes.rst`에 **AI 비전** 및 **AI 음성** 섹션 추가 (PC 마이크만으로 ESP32 자동차 제어, 우즈베크어 음성 명령 예제 포함, 구형 `import camera`를 `vision.capture(framesize="QVGA")`로 통일, 18개 예제 `examples/*.py` `literalinclude` 동기화).
- **보드 핀아웃 & RGBLED 개선**:
  - `pinout()`이 보드별(ESP32-S3, C3, NodeMCU 38-pin) 다이어그램을 정확히 표시하도록 수정 및 ESP32-S3 우측 40핀 물리 배열 정렬 (`96eb425`, `e34ce6e`).
  - `RGBLED` 및 `NeoPixelLED.blink()`에 색상 이름 문자열 지원 (`7810c15`, `47ec044`).
- **패키지 구조 표준화 (`faac1ef`)**: 모듈을 표준 `espzero/` 디렉토리 레이아웃으로 이동.

### 2026-11-30 ~ 12-03 (대화 `5f70298d`, 커밋 `fc27200`, `f078790`, `b8a3df0`, `b5969ac`, `d6e1c4a`, `c6cce94`)
- `DigitalInputDevice._pin_change`에서 `micropython.schedule` 큐가 가득 찼을 때 직접 콜백 실행 fallback 추가 (`fc27200`).
- **Wi-Fi 논블로킹 멀티 클라이언트 브로드캐스트 (`d6e1c4a`, `v0.1.2` — `c6cce94`)**:
  - 카메라(`8080`) / I2S 오디오(`8081`) 스트리밍 및 `/ai` 명령 수신을 최대 3개 클라이언트 동시 브로드캐스트 지원하도록 업그레이드 (Mu 에디터 오디오 파형 모니터 + PC AI 스크립트 동시 접속 가능).
- 우즈베크어 용어 교정(`muharriri` → `editori`, `AI` → `SI`) 및 Getting Started 링크 추가.
- 교재 챕터 초안(`ch24.md`, `ch30.md`, `ch31.md`) 작성: 카메라+I2S+로봇 7개 서브시스템 무충돌 ESP32-S3 핀맵 설계.

---

## 4. 주요 설계 결정·주의사항·알려진 이슈
- **API 명명 규칙**: `picozero-rw`와 일관성을 유지합니다 (예: `esp_temp_sensor`만 사용, 불필요한 별칭 `esp_temp` 추가 금지).
- **루트 vs `espzero/` 디렉토리 주의**: `faac1ef` 리팩터링으로 패키지 모듈이 `espzero/` 하위로 이동했으나, 루트에도 `audio.py`, `vision.py`, `profiles/`가 남아 있는지 확인하고 중복 수정되지 않도록 주의하세요 (`C:\dev\espzero\espzero\`가 실제 패키지입니다).
- **포트 규약**: 카메라 MJPEG 스트림 `8080`, I2S WAV 오디오 스트림 `8081`.
- **ESP32-S3 `esp32_s3_devkit` 식별**: 보드 실크스크린에 `ESP32-S3 WROOM`이라 적혀 있어도 MicroPython 펌웨어 식별 문자열 기준으로 `esp32_s3_devkit` 프로필로 매핑되는 것이 정상 설계입니다.
- **Sphinx RST 규칙**: `docs/`는 한국어, `docs/en/`은 영어, `docs/uz/`는 우즈베크어이며 `.rst` 문법을 엄수해야 합니다. 또한 `Z:\`의 `EspStudioView.vue`가 ReadTheDocs 섹션 앵커(Slug)를 직접 링크하므로 목차 제목 변경 시 주의하세요.

---

## 5. 미완료 작업 / 다음 할 일
- 현재 `main` 브랜치 깨끗함 (`v0.1.2`).
- 루트에 잔존한 구형 `audio.py`, `vision.py`, `profiles/` 정리 여부 검토.
- `C:\dev\pico-editor\public\assets\libs\espzero\`에 최신 `0.1.2` 동기화 필요 시 반영.

---

## 6. 사용자 선호 및 작업 규칙
- **즉시 적용**: Fast 모드에서는 확인 없이 바로 수정 (단, 별칭 추가 같은 임의 확장은 지양하고 요청된 범위만 정확히 수정).
- **최소 변경 원칙**: 기존 호환성을 해치지 않는 최소 변경 선호.
- **문서·커밋 관리**: 필요 시 기존 커밋에 `--amend` 또는 기능별 체리픽 요청을 자주 하므로 Git 히스토리를 깔끔하게 유지.
