# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09 (Windows 측 `ANTIGRAVITY_MIGRATION.md` 작성: 2026-12-08, 통합 반영: 2026-12-09)
- **대상 레포지토리**: `https://github.com/roboticsware/espzero`
  - **macOS 로컬 경로**: `/Users/comseong/dev/espzero`
  - **Windows 로컬 경로**: `C:\dev\espzero`
- **문서 사이트**: Read the Docs (`https://espzero.readthedocs.io/`)
- **누적 Antigravity 작업 규모**: macOS 기준 총 25개 대화, 6,073 스텝 (멀티 레포 워크스페이스 포함) + Windows 측 연계 대화 (`c8d3a9a4`, `65f7f4bd`, `6f1a4556`, `1d936018`, `5f70298d` 등)
- **최근 작업일**: 2026-12-09 (`git pull`로 커밋 `4e58f98` `ANTIGRAVITY_MIGRATION.md` 반영; 최근 릴리스 커밋 2026-12-03 `c6cce94`, 로컬 파일 타임스탬프 기준 2026-12-06 동기화 파일 존재)

---

## 1. 프로젝트 개요

### 목적
`espzero`는 Raspberry Pi Pico용 교육용 라이브러리 `picozero` / `picozero_rw`와 호환되는 API를 ESP32 계열(WROOM, ESP32-S3, ESP32-C3, M5Stack ATOM, Wemos D1 Mini32, NodeMCU 38-pin, ESP8266 Lolin V3)로 이식한 **단일 MicroPython 물리 컴퓨팅 라이브러리**입니다.
- **"One codebase, many boards"**: 보드 프로필 시스템(`espzero/profiles/`)으로 보드별 핀 배치, ADC 감쇠, 스트래핑 핀, 내장 LED(GPIO vs NeoPixel) 차이를 추상화합니다.
- **제로 셋업 & CPython Mock 지원**: `begin()` 호출 없이도 자동 보드 감지를 지원하며, `_hal.py`의 CPython Mock을 통해 PC IDE에서 자동완성과 헤드리스 동작 확인이 가능합니다.
- **확장 모듈**: `picozero` 기본 입출력 장치 외에도 `WiFi`(STA/AP/HTTP 서버), `CapTouch`(내장 정전식 터치), `OLED`/`I2cLcd`/`GpioLcd`, `vision`(OV2640 카메라 MJPEG 스트리밍·스냅샷·AI 브리지), `audio`(INMP441 I2S 마이크·FFT/MFCC·MAX98357A I2S 스피커·Wi-Fi 스트리밍·AI 수신기)를 포함합니다.

### 기술 스택
- **런타임 타깃**: MicroPython (ESP32 / ESP32-S3 / ESP32-C3 / ESP8266), Python >= 3.7 (개발/IDE/Sphinx 문서 빌드용)
- **패키징·배포**: `setuptools` (`pyproject.toml` → GitHub Release 시 `.github/workflows/workflow.yml`로 PyPI 배포), `mpremote mip` (`package.json`)
- **문서화**: Sphinx (`docs/conf.py`, `sphinx==7.1.2`, `sphinx-rtd-theme==1.3.0`, `sphinx-copybutton==0.5.2`) + ReadTheDocs (`.readthedocs.yaml`, `MY_DOC_LANG` 기반 한국어/영어/우즈베크어 3개국어 빌드)

### 연관 레포지토리 및 환경별 워크스페이스 맥락
Antigravity 이력 중 다수의 대화는 교재·에디터·펌웨어·유사 라이브러리 레포와 멀티 워크스페이스로 함께 진행되었습니다.

#### macOS 환경 (`/Users/comseong/...`)
- `/Users/comseong/n_lm/books/python-esp` (`https://jjlee.gitbook.io/python-esp`): `espzero` 기반 한국어 ESP32 교육 교재. `espzero`의 `OLED`, `vision`, `audio`, `WiFi`, `I2SSpeaker` API 및 회로/예제와 연동됨.
- `/Users/comseong/n_lm/books/gitbook-python-esp` (`https://roboticsware.gitbook.io/python-esp`): 우즈베크어 ESP32 교육 교재. 용어 교정(`editori`, `SI` 등)이 `espzero/docs/uz/`와 맞춰짐.
- `/Users/comseong/dev/picozero_rw` 및 `python-pico` / `gitbook-python-pico`: API 호환 대상(`pico_led`, `Move_to_degree`, `Raw ADC` 등) 및 다국어 문서 구조의 기준 레포.
- `/Users/comseong/dev/esp32s3-tflm-micropython`: ESP32-S3 N16R8 + TFLite Micro(`microlite`) + `ulab` + `camera` 커스텀 MicroPython 펌웨어 레포 (교재 5부·부록의 TinyML/카메라 예제 실행 기반).

#### Windows 환경 (`C:\dev\...`, `Z:\`)
- `C:\dev\mu\mu64\mu\resources\esp32\espzero\`: Mu 에디터 내장 ESP32 번들 (동기화 필요; `mu/logic.py`의 `DEFAULT_ESP32_LIB` 목록 확인 대상).
- `C:\dev\picozero`: Windows 측 기준 API 라이브러리(`picozero-rw`).
- `C:\dev\pico-editor\public\assets\libs\espzero\`: Pico Editor 내장 라이브러리 (최신 `0.1.2` 동기화 필요 시 반영).
- `Z:\`: `oj-project`, `espzero-shim`, ESP 스튜디오(`EspStudioView.vue`) 예제 연동 (`EspStudioView.vue`가 ReadTheDocs 섹션 앵커 Slug를 직접 링크).

---

## 2. 디렉토리 구조 및 핵심 파일

기준 루트: macOS `/Users/comseong/dev/espzero/` / Windows `C:\dev\espzero\`

```text
espzero/ (레포지토리 루트)
├── ANTIGRAVITY_MIGRATION.md    # Windows 측 Antigravity 마이그레이션 문서 (커밋 4e58f98로 추가)
├── CLAUDE.md                   # 본 통합 인수인계 문서
├── pyproject.toml              # PyPI 빌드 설정 (packages = ["espzero", "espzero.profiles"], version = "0.1.2")
├── package.json                # mpremote mip 패키지 매니페스트 (espzero/* 경로 기준, version = "0.2.0")
├── README.md                   # 프로젝트 개요, 빠른 시작, 보드 비교표, 설계 결정 문서
├── audio.py                    # [주의] 루트 위치 파일 (0.1.2 커밋 d6e1c4a가 여기에 반영됨, espzero/audio.py와 내용 상이)
├── vision.py                   # [주의] 루트 위치 파일 (0.1.2 커밋 d6e1c4a가 여기에 반영됨, espzero/vision.py와 내용 상이)
├── .readthedocs.yaml           # RTD pre_build (MY_DOC_LANG=en|uz 시 docs/en/*, docs/uz/*를 docs/ 루트로 복사)
├── .github/workflows/
│   └── workflow.yml            # GitHub Release published 이벤트 시 python -m build + PyPI OIDC 배포
├── espzero/                    # 표준 패키지 디렉토리 (faac1ef 이후 정식 패키지 루트)
│   ├── __init__.py             # 공개 API export, 지연 로딩(__getattr__), begin() 보드 초기화
│   ├── _hal.py                 # Hardware Abstraction Layer + CPython Mock + 안전 경고(ADC2+WiFi, Strapping pin 등)
│   ├── _core.py                # LED/Button/Servo/Motor/Rover/Stepper/LCD/OLED/Digital·Analog 입출력 코어
│   ├── _wifi.py                # WiFi 클래스 (STA connect, start_ap/stop_ap, serve/async_serve HTTP 헬퍼)
│   ├── _touch.py               # CapTouch / InternalTouchSensor (ESP32 하드웨어 정전식 터치)
│   ├── audio.py                # I2SMic, I2SSpeaker, DSP(FFT/MFCC), Wi-Fi 오디오 스트리밍/AI 수신기
│   ├── vision.py               # OV2640 카메라 캡처(capture/save_photo/close), MJPEG Wi-Fi 스트리밍 & /ai 브리지
│   └── profiles/
│       ├── __init__.py
│       ├── _base.py            # BoardProfile 추상 기반 클래스
│       ├── auto.py             # sys.implementation._machine 기반 런타임 보드 자동 감지
│       └── esp32_boards.py     # ESP32DevKitV1, ESP32S3DevKit, ESP32C3Mini, M5StackAtom, WemosD1Mini32, ESP8266LolinV3, ESP32_38Pin_NodeMCU
└── docs/                       # Sphinx 다국어 문서 (루트 = 한국어 기본, en/ = 영어, uz/ = 우즈베크어)
    ├── conf.py                 # Sphinx 설정 (MY_DOC_LANG 기반 ko/en/uz 분기, release = '0.1.1')
    ├── requirements.txt        # sphinx==7.1.2, sphinx-rtd-theme==1.3.0, sphinx-copybutton==0.5.2
    ├── index.rst / gettingstarted.rst / boards.rst / api.rst / recipes.rst / changelog.rst / contributing.rst / license.rst
    ├── en/                     # 영문 RST 문서 세트
    ├── uz/                     # 우즈베크어 RST 문서 세트
    ├── examples/               # 문서 literalinclude용 Python 예제 스크립트 19종
    └── images/                 # 문서 및 SVG 회로 연결도 에셋
```

---

## 3. Antigravity 주요 작업 이력 (macOS + Windows 통합)

### A. 코드·패키지·하드웨어 기능 개발 (git log 및 대화 이력 기반)
1. **비전 초기 구현 및 보드 프로필·코어 정비 (2026-05-07 ~ 2026-11-04, `v0.0.3`, Windows 대화 `c8d3a9a4`, `65f7f4bd`)**
   - `vision.py` 초기 구현(`start_stream_to_pc` JPEG 스트리밍) 및 3개국어 `recipes.rst` AI Vision 섹션 추가 (`c8d3a9a4`).
   - 보드 프로필 시스템(`profiles/`) 및 백그라운드 스케줄링/상태머신 점검(`_core.py`), ESP32-S3-WROOM 실기기 테스트에서 발생한 `esp_temp_sensor`(`NoneType` 및 `esp_temp_sensor` 단일 명명 정책 유지), `CapTouch`, `Button` 인터럽트 이슈 해결 (`65f7f4bd`).
   - `.gitignore`에 `.pyc` 추가 및 `v0.0.3` 태그/GitHub 릴리즈.
2. **코어·비전·오디오·레시피 구축 (2026-11-19 ~ 2026-11-23, `v0.0.9` ~ `v0.1.0`, 대화 `6f1a4556`, `1d936018`, 커밋 `70520df` 등)**
   - `audio.py`(`I2SMic`, FFT/MFCC DSP, INMP441 I2S 디지털 마이크 Wi-Fi WAV 스트리밍 포트 `8081`, `/ai` 수신), `I2SSpeaker`(MAX98357A용 I2S1 TX, WAV 헤더 자동 스킵, ESP32-S3 CAM 무충돌 기본 핀 `BCLK=38, LRC=39, DIN=40`) 구현.
   - `vision.py`에 `capture()`, `save_photo()`, `close()` 스냅샷 헬퍼(기존 스트리머 재사용) 추가.
   - `CapTouch`의 `InternalTouchSensor` 별칭 추가 및 외부 `TouchSensor`와의 차이 문서화.
   - OLED 로봇 감정표현(얼굴 표정) API 및 다이어그램 추가, 메인 브랜치 체리픽 반영.
   - 3개국어 `recipes.rst`에 **AI 비전** 및 **AI 음성** 섹션 추가(PC 마이크만으로 ESP32 자동차 제어, 우즈베크어 음성 명령 예제 포함, 구형 `import camera`를 `vision.capture(framesize="QVGA")`로 통일, `docs/examples/*.py` `literalinclude` 동기화).
   - 5종+ 고해상도 SVG 회로도(`circuit_inmp441_mic.svg`, `circuit_i2s_speaker.svg`, `circuit_stepper.svg` 등) 추가 및 RTD 다국어 빌드를 위한 `literalinclude` 경로(`examples/...`) 정리.
3. **보드 핀맵·RGB 색상·네트워크 헬퍼·패키지 표준화 (2026-11-27 ~ 2026-11-28, `v0.1.1`, 커밋 `96eb425`, `e34ce6e`, `7810c15`, `47ec044`, `2d7d720`, `b971474`, `faac1ef`)**
   - `pinout()`이 보드별 다이어그램(ESP32-S3 우측 40핀 물리 배열 정렬, C3, NodeMCU 38-pin)을 정확히 출력하도록 개선 (`96eb425`, `e34ce6e`).
   - `RGBLED` 및 `NeoPixelLED.blink()`에서 `"red"`, `"cyan"`, `"yellow"` 등 이름 기반 색상 문자열 지원 추가 (`7810c15`, `47ec044`).
   - `WiFi.start_ap()`, `WiFi.stop_ap()`, `WiFi.serve()`, `WiFi.async_serve()` 추가 및 `WiFi.ip`/`ifconfig`가 AP 모드도 인식하도록 개선 (`2d7d720`).
   - `audio.start_ai_receiver(port=8081, background=True)` 추가로 하드웨어 마이크 없이도 `/ai?action=...` 수신 가능하도록 지원 (`2d7d720`, `b971474`).
   - 루트에 있던 모듈들을 표준 패키지 레이아웃 `espzero/` 및 `espzero/profiles/`로 이동하고 `package.json`, `pyproject.toml` 갱신 (`faac1ef`).
4. **인터럽트 폴백·다국어 정비·멀티 스트림 업그레이드 (2026-11-30 ~ 2026-12-03, `0.1.2`, 대화 `5f70298d`, `2bc2ccf2`, 커밋 `fc27200`, `f078790`, `b8a3df0`, `b5969ac`, `d6e1c4a`, `c6cce94`)**
   - `DigitalInputDevice._pin_change`에서 `micropython.schedule` 큐가 가득 찬 경우 직접 콜백 실행으로 폴백하도록 수정 (`fc27200`).
   - 우즈베크어 용어 통일: `muharriri` → `editori` (`f078790`), `AI` → `SI` (`b8a3df0`), `gettingstarted.rst`(ko/uz)에 GitBook 교재(`python-esp`) 안내 `.. tip::` 블록 추가 (`b5969ac`, 대화 `2bc2ccf2`).
   - `d6e1c4a` 커밋에서 Wi-Fi HTTP 스트리밍 서버(카메라 `8080`, I2S 오디오 `8081`) 및 `/ai` 명령 수신을 최대 3개 동시 클라이언트 논블로킹 브로드캐스트 구조로 업그레이드(Mu 에디터 오디오 파형 모니터 + PC AI 스크립트 동시 접속 가능).
   - `c6cce94` 커밋으로 `0.1.2` 버전 태그 및 3개국어 `changelog.rst` 업데이트.
   - 교재 챕터 초안(`ch24.md`, `ch30.md`, `ch31.md`) 작성: 카메라 + I2S + 로봇 7개 서브시스템 무충돌 ESP32-S3 핀맵 설계.
5. **마이그레이션 문서 정리 (2026-12-08 ~ 2026-12-09, 커밋 `4e58f98`)**
   - Windows 측에서 `ANTIGRAVITY_MIGRATION.md` 생성 및 푸시(`4e58f98`), macOS 측 `git pull` 반영 후 `CLAUDE.md`로 양측 인수인계 문서 통합.

### B. 연계 대화(교재·에셋·커스텀 펌웨어) 요약
- `espzero` 워크스페이스가 포함된 주요 대화(`189eaa82` 953스텝, `58ad7fdb` 2,286스텝, `df591c44` 1,349스텝, `0c82b42c` 327스텝 등)는 주로 `python-esp` / `gitbook-python-esp` 교재 집필, 브레드보드 SVG·3D 컷어웨이 이미지 생성, ESP32-S3 TFLM 커스텀 펌웨어 검증(`c5ee13b5`)을 다루었으며, 그 과정에서 도출된 API 요구사항(`WiFi.start_ap/serve`, `audio.start_ai_receiver`, 3-클라이언트 동시 스트리밍, 교재 링크)이 `espzero` 코드와 문서에 반영되었습니다.

---

## 4. 현재 상태 및 이어서 할 작업

### Git 상태 (2026-12-09 확인)
- **현재 브랜치**: `main` (tracking `origin/main`)
- **HEAD 커밋**: `4e58f98` (`docs: add Antigravity to Claude Code migration guide`, 2026-12-09 `git pull`로 `ANTIGRAVITY_MIGRATION.md` 추가 반영)
- **직전 릴리스 태그 커밋**: `c6cce94` (`tag: 0.1.2`, 2026-12-03 — `Bump to 0.1.2 version`)
- **Working tree**: 추적 파일 변경 없음 (본 `CLAUDE.md`만 로컬 미추적/생성 상태; `.DS_Store` 및 `__pycache__/`는 `.gitignore`로 무시됨)

### 발견된 구조적 이슈 및 우선 확인·정리 필요 항목
1. **[중요] 루트 `audio.py` / `vision.py`와 `espzero/audio.py` / `espzero/vision.py` 불일치**
   - `faac1ef`(2026-11-28)에서 패키지를 `espzero/` 하위 디렉토리로 이동했으나, `d6e1c4a`(2026-12-03)의 최대 3-클라이언트 동시 스트리밍 업그레이드 코드가 `espzero/audio.py`, `espzero/vision.py`가 아닌 **루트 `audio.py`, `vision.py`** 로 커밋되어 있습니다(`diff` 결과 두 위치의 파일 내용이 서로 다름; 참고로 루트 `profiles/` 디렉토리는 현재 없음).
   - `pyproject.toml`의 `packages = ["espzero", "espzero.profiles"]`와 `package.json`의 `espzero/audio.py`, `espzero/vision.py`는 모두 `espzero/` 하위 파일을 참조하므로, 현재 상태로 빌드/배포하면 **0.1.2 스트리밍 개선 사항이 실제 패키지(`espzero.audio`, `espzero.vision`)에 포함되지 않습니다.**
   - **다음 단계**: 루트 `audio.py`/`vision.py`의 최신 변경분(3-클라이언트 논블로킹 브로드캐스트 등)을 `espzero/audio.py`/`espzero/vision.py`에 병합·검증한 뒤, 불필요한 루트 중복 파일(`audio.py`, `vision.py`) 정리 여부를 사용자 확인 후 처리하세요.
2. **버전 문자열 불일치 정리 필요**
   - 현재 버전 표기가 파일마다 다릅니다:
     - `pyproject.toml`, `docs/**/changelog.rst`, 최신 git tag: `0.1.2`
     - `package.json`: `"0.2.0"` (커밋 `b971474` 당시 `0.2.0`으로 올렸다가 이후 `0.1.2` 태그가 붙음)
     - `docs/conf.py`: `release = '0.1.1'`
     - git tag 규칙 혼재: `v0.1.1` (`v` 접두사 있음) vs `0.1.2` (`v` 접두사 없음)
   - 다음 릴리스 전 버전을 하나로 통일해야 합니다.
3. **연관 저장소 동기화 체크리스트 (Windows 측)**
   - **Mu 에디터 번들**: `C:\dev\mu\mu64\mu\resources\esp32\espzero\`로 최신 모듈 복사 및 `mu/logic.py`의 `DEFAULT_ESP32_LIB` 목록 확인.
   - **Pico Editor**: `C:\dev\pico-editor\public\assets\libs\espzero\`에 최신 `0.1.2` 동기화 필요 시 반영.
4. **우즈베크어 문서(`docs/uz/recipes.rst`) 및 `docs/en/gettingstarted.rst` 일관성 점검**
   - `b5969ac`에서 `docs/gettingstarted.rst`와 `docs/uz/gettingstarted.rst`에는 교재 링크가 추가되었으나 `docs/en/gettingstarted.rst`에는 추가되지 않았습니다(영문 교재 유무 확인 후 필요 시 정리).

---

## 5. 개발·빌드·테스트·릴리즈 명령어 및 작업 컨벤션

### 개발 및 패키지 빌드

#### macOS (`zsh`, `/Users/comseong/dev/espzero`)
- **패키지 빌드** (`.github/workflows/workflow.yml` 기준):
  ```zsh
  cd /Users/comseong/dev/espzero
  pip install build
  python -m build
  ```
- **로컬 editable 설치 / CPython import 확인**:
  ```zsh
  pip install -e .
  python -c "import espzero; print(espzero.__all__)"
  ```
- **ESP32 보드 배포 (`mpremote`)**:
  ```zsh
  mpremote mip install espzero
  ```

#### Windows (`PowerShell`, `C:\dev\espzero`)
- **패키지 빌드 및 로컬 확인**:
  ```powershell
  cd C:\dev\espzero
  pip install build
  python -m build
  pip install -e .
  python -c "import espzero; print(espzero.__all__)"
  mpremote mip install espzero
  ```
- **PyPI 자동 배포**: GitHub에서 Release를 `published` 하면 `.github/workflows/workflow.yml`이 OIDC(`pypa/gh-action-pypi-publish`)로 자동 업로드합니다.

### Sphinx 다국어 문서 빌드
- **의존성 설치**:
  ```bash
  pip install -r docs/requirements.txt
  ```
- **macOS (`zsh`)**:
  - 기본(한국어): `sphinx-build -b html docs docs/_build/ko` (`MY_DOC_LANG=ko`)
  - 영어/우즈베크어: `.readthedocs.yaml`은 `docs/en/*` 또는 `docs/uz/*`를 `docs/` 루트로 복사한 뒤 Sphinx를 실행하므로, 로컬에서 동일하게 테스트할 때는 임시 복사본에서 실행하거나 `docs/` 루트 덮어쓰기 후 원복에 주의해야 합니다.
- **Windows (`PowerShell`)**:
  ```powershell
  cd C:\dev\espzero
  sphinx-build -b html docs _build
  ```

### 버전 릴리즈 체크리스트 (공통 + Windows 번들 동기화)
1. `pyproject.toml`, `package.json`, `docs/conf.py`(`release`) 버전 동기화.
2. 3개국어 `changelog.rst` (`docs/changelog.rst`, `docs/en/changelog.rst`, `docs/uz/changelog.rst`) 업데이트.
3. Git 태그 생성 및 푸시 → GitHub Release 게시 (`.github/workflows/workflow.yml` 자동 배포 트리거).
4. (Windows) `C:\dev\mu\mu64\mu\resources\esp32\espzero\`로 최신 모듈 복사 및 `mu/logic.py`의 `DEFAULT_ESP32_LIB` 목록 확인.
5. (Windows) 필요 시 `C:\dev\pico-editor\public\assets\libs\espzero\` 동기화.

### 테스트 현황
- 현재 레포지토리 내에 `tests/` 디렉토리나 `pytest` 설정은 없습니다.
- 코드 수정 후 최소한 CPython 환경에서 `espzero` 및 하위 모듈(`_core`, `_wifi`, `_touch`, `audio`, `vision`, `profiles`)의 문법/임포트/Mock 동작을 `python -m py_compile` 및 스모크 스크립트로 검증하세요.

### 설계 주의사항·작업 컨벤션·사용자 규칙
1. **패키지 경로 기준**: 모든 정식 라이브러리 모듈은 `espzero/` 아래에 위치해야 합니다(`pyproject.toml` 및 `package.json` 기준). 루트에 모듈을 추가하거나 수정하지 마세요.
2. **API 명명 규칙 (`picozero-rw` 호환)**: `picozero-rw`와 일관성을 유지합니다. 예: `esp_temp_sensor`만 유지하며 불필요한 임의 별칭(`esp_temp` 등)을 추가하지 마세요.
3. **포트 규약**: 카메라 MJPEG 스트림 `8080`, I2S WAV 오디오 스트림 `8081`.
4. **ESP32-S3 프로필 매핑 설계**: 보드 실크스크린에 `ESP32-S3 WROOM`이라 적혀 있어도 MicroPython 펌웨어 식별 문자열 기준으로 `esp32_s3_devkit` 프로필로 매핑되는 것이 정상 설계입니다.
5. **문서 3개국어 동기화 및 RST 앵커 주의**:
   - API나 레시피를 변경할 때는 `docs/`(한국어), `docs/en/`(영어), `docs/uz/`(우즈베크어)의 `api.rst`, `recipes.rst`, `changelog.rst`를 함께 반영하고 `.rst` 문법 및 `docs/examples/` `literalinclude` 동기화를 엄수하세요.
   - `Z:\`의 `EspStudioView.vue`가 ReadTheDocs 섹션 앵커(Slug)를 직접 링크하므로 목차 제목 변경 시 주의하세요.
6. **우즈베크어 용어 규칙**: 최근 커밋(`f078790`, `b8a3df0`) 및 `gitbook-python-esp` 교정 기준에 따라 우즈베크어 문서에서 `muharriri` 대신 **`editori`**, `AI` 대신 **`SI`** (Sun'iy intellekt) 표기를 사용합니다.
7. **초보자 안전장치 유지**: `_hal.py`의 ADC2+Wi-Fi 동시 사용 경고, Strapping pin 경고, MicroPython `< 1.19`의 `duty_u16()` → `duty()` 폴백 로직을 훼손하지 마세요.
8. **사용자 선호 및 작업 규칙**:
   - **즉시 적용**: Fast 모드에서는 확인 없이 바로 수정합니다(단, 별칭 추가 같은 임의 확장은 지양하고 요청된 범위만 정확히 수정).
   - **최소 변경 원칙**: 기존 호환성을 해치지 않는 최소 변경을 선호합니다.
   - **문서·커밋 관리**: 필요 시 기존 커밋에 `--amend` 또는 기능별 체리픽 요청을 자주 하므로 Git 히스토리를 깔끔하게 유지하세요.
9. **보안**: 현재 레포 및 작업 이력에 시크릿/토큰은 없으며, Wi-Fi 예제에도 플레이스홀더(`"MySSID"`, `"password"`)만 사용합니다. 향후 환경변수가 필요한 테스트를 추가하더라도 민감 시크릿 원문을 코드나 문서에 남기지 마세요.
