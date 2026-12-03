변경 이력 (Change log)
======================

.. currentmodule:: espzero

0.1.2 - 2026-12-03
------------------
+ ``audio.py`` 및 ``vision.py`` Wi-Fi HTTP 스트리밍 서버를 논블로킹(Non-blocking) 멀티 클라이언트 브로드캐스트 구조로 업그레이드:
  - ``audio.start_wifi_stream()`` (``8081`` 포트) 및 ``vision.start_wifi_stream()`` (``8080`` 포트) 실행 중에도 최대 3개의 동시 스트리밍 클라이언트(예: 학생의 Python 3 AI 스크립트 + Mu 에디터 실시간 파형/영상 모니터)에 지연 없이 동시 송출 지원
  - 스트리밍 도중에도 동일 포트의 ``/ai?action=...`` 및 ``/ai?x=...&y=...&det=...`` AI 피드백 요청을 블로킹이나 타임아웃 없이 즉시 병렬 수신하도록 개선

0.1.1 - 2026-11-28
------------------
+ ``WiFi`` 클래스(``_wifi.py``)에 무선 AP 핫스팟 및 경량 HTTP 웹 서버 헬퍼 추가:
  - ``WiFi.start_ap(ssid, password=None)`` / ``WiFi.stop_ap()``: 한 줄로 자체 Wi-Fi 핫스팟(``AP_IF``, 기본 ``192.168.4.1``) 개설 및 종료
  - ``WiFi.serve(handler, port=80)`` / ``await WiFi.async_serve(handler, port=80)``: 요청 경로(``path``)와 쿼리 파라미터(``params``)를 자동 파싱하고 HTML/JSON/텍스트 응답 헤더를 자동 생성하는 동기·비동기(``asyncio``) 웹 서버 헬퍼
  - ``WiFi.ip`` 및 ``WiFi.ifconfig`` 속성이 AP 모드 활성화 상태도 자동 인식하도록 개선
+ ``audio.start_ai_receiver(port=8081, background=True)`` 추가: 하드웨어 ``I2SMic`` 없이도 PC 마이크 등에서 보낸 ``/ai?action=...`` 명령을 백그라운드로 수신하여 ``audio.get_ai_result()``\ 로 조회 가능
+ ``RGBLED`` 및 ``NeoPixelLED.blink()``\ 에 ``"red"``, ``"cyan"``, ``"yellow"`` 등 이름 기반 색상 문자열(Named Color String) 지원 추가
+ ``pinout()`` 함수가 현재 보드 프로필에 맞는 전용 핀맵 다이어그램(``ESP32S3DevKit`` 물리 40핀 배열 포함)을 출력하도록 개선

0.1.0 - 2026-11-23
------------------
+ MAX98357A 등 하드웨어 I2S 앰프 및 스피커 구동을 위한 ``I2SSpeaker`` 클래스(``audio.py``) 신설:
  - 하드웨어 ``I2S(1)`` TX 모드로 16-bit PCM 및 8~48kHz WAV 파일 재생 지원 (WAV 헤더 44바이트 자동 감지 및 건너뛰기)
  - ESP32-S3 WROOM CAM(``N16R8``) 보드에서 OV2640 카메라 및 ``I2SMic``(I2S 0 RX)와 충돌 없는 안전한 기본 핀(``BCLK=38, LRC=39, DIN=40``) 자동 매핑
+ ESP32-S3 CAM 보드와 MAX98357A I2S 앰프 + 3W 스피커 간 무교차 직관적 고해상도 SVG 회로 연결도 추가 (``circuit_i2s_speaker.svg``)
+ 3개국어(한국어, 영어, 우즈베크어) 레시피 문서 내 I2S 디지털 스피커 레시피를 **부저 및 스피커 (Buzzer & Speaker)** 섹션으로 일관성 있게 통합 재배치
+ 카메라 스냅샷(``vision.capture()``, ``vision.save_photo()``) 및 I2S 오디오 API 통합 안정화

0.0.10 - 2026-11-23
-------------------
+ 카메라 스트리머 재사용을 지원하는 스냅샷 촬영 헬퍼(``vision.capture()``, ``vision.save_photo()``, ``vision.close()``) 추가
+ 레시피 문서에 독립 **카메라 (Camera)** 메인 섹션 신설(사진 촬영/저장, 타임랩스/데이터셋 수집) 및 API 레퍼런스에 ``espzero.vision`` 문서 추가
+ 내장 터치 센서용 ``InternalTouchSensor`` 별칭(``CapTouch``) 추가 및 외부 디지털 모듈 ``TouchSensor``\ 와의 차이점 명확화
+ 레시피 목차 구조 개선: 내장 터치/내장 온도 센서를 **입력 장치** 하위로 이동, **서보 모터**를 독립 메인 섹션으로 승격, 모터 섹션 명칭을 **DC 모터 및 로봇**으로 변경
+ ReadTheDocs 다국어 문서 빌드를 위한 ``literalinclude`` 경로(``examples/...``) 수정 및 공통 PC 음성 인식 예제 키워드/로케일(``en-US``) 영어 통일

0.0.9 - 2026-11-20
------------------
+ INMP441 및 I2S 디지털 마이크를 지원하는 ``audio.py`` (``I2SMic``) 및 DSP 신호 분석 모듈(FFT 스펙트럼, MFCC 음향 특징 추출) 신설
+ Wi-Fi 실시간 오디오 스트리밍 송수신 서버(``audio.start_wifi_stream``) 및 AI 판단 수신 인터페이스(``audio.get_ai_result``) 도입
+ 5종 신규 고해상도 SVG 회로 연결 다이어그램 추가:
  - INMP441 I2S 마이크 모듈 회로도 (``circuit_inmp441_mic.svg``)
  - 28BYJ-48 5선식 스텝모터 & ULN2003 드라이버 회로도 (``circuit_stepper.svg``)
  - 서보모터·RGB LED·부저 기반 스마트 안심도어락 회로도 (``circuit_smart_doorlock.svg``)
  - 초음파 거리 센서·부저 연동 후방 주차 감지 보조 회로도 (``circuit_parking_assist.svg``)
  - 서보 스캔 초음파 자율 장애물 회피 로봇카 회로도 (``circuit_obstacle_rover.svg``)
+ 레시피 문서 전면 개편 및 실전 활용 **복합 예제 (Combined Examples)** 섹션 신설:
  - 난이도별 8단계 종합 실전 프로젝트 구성 (버튼 조명 제어, 스마트 안심도어락, 포텐셔미터 시선 추적, 아날로그 시계, 자동 블라인드, 스마트 주차 감지, 박수 반응 도어락, 자율 장애물 회피차, 멀티모달 AI 로봇)
  - 초보자를 위한 복합 프로젝트 코드 다이어트 및 핵심 로직 중심 간소화
  - 모든 Wi-Fi AI 실시간 연동 프로젝트의 ESP32 디바이스 코드(``_esp32.py``) 및 PC AI 추론 코드(``_pc.py``) 쌍 구성
+ 하드웨어 센서 섹션 구조 최적화:
  - ``온도 센서`` 섹션을 독립 메인 섹션으로 간소화하여 ``입력 장치`` 직후로 배치
  - ``초음파 거리 센서`` 섹션을 ``온도 센서`` 직후로 재배치하여 센서군 탐색 편의성 향상
  - 마이크 섹션을 부저 및 스피커 직후에 배치하여 오디오 입출력 통합 흐름 제공
+ 데스크톱 테스트 및 개발 편의를 위한 Mock I2S HAL 인터페이스 강화

0.0.8 - 2026-11-20
------------------
+ SSD1306 및 SH1106 I2C 디스플레이를 지원하는 ``OLED`` 클래스 도입
+ OLED 화면에 10종류 감정을 출력하는 로봇 표정(``show_face``) 및 시선 추적(``look_at``) 기능 추가
+ OLED 로봇 표정 8종 벡터 그래픽 다이어그램(``oled_robot_faces.svg``) 제작 및 레시피 반영
+ PC/노트북 마이크로 음성을 인식해 ESP32 스마트카를 무선 제어하는 **AI 음성 (AI Voice)** 섹션 신설
+ Mu 에디터 내장 온라인 플래셔([ESP Online Flasher]) 및 오프라인 플래셔 가이드 보강
+ Mu 에디터 환경과 일반 Python 에디터(VS Code, Thonny, mpremote) 환경을 명확히 구분한 패키지 설치 가이드
+ 초음파(HC-SR04P 3.3V) 및 LCD(PCF8574 레벨 시프터 연동) 회로도를 안전한 3.3V 기준으로 전면 개편
+ ESP32-S3 WROOM CAM (N16R8) 카메라 간섭 방지 안전 핀맵 기준 고해상도 SVG 회로도 제공
+ 문서 인덱스에 PyPI 최신 패키지 버전 배지 및 ReadTheDocs 빌드 상태 배지 연동
+ 한국어, 영어, 우즈베크어 문서에 버전별 히스토리 관리를 위한 ``changelog.rst`` 신설

0.0.7 - 2026-11-17
------------------
+ YOLO 모델 설치 가이드 및 WiFi YOLO 자율주행차 레시피 추가
+ 논블로킹 스트리밍 및 WiFi 지원을 포함한 ``vision.py`` 모듈 고도화
+ 단독 배터리 구동 ``main.py`` 자동 실행 및 야외 핫스팟 연동 팁 추가
+ 한국어 및 우즈베크어 문서 전면 동기화

0.0.6 - 2026-11-16
------------------
+ 카메라 비전 모듈 및 관련 RST 문서 추가
+ ESP32-S3 WROOM CAM 공식 핀 별칭 및 보드 메타데이터 추가
+ ESP32-S3용 NeoPixelLED 색상 설정기(setter) 및 핀 유효성 검증 강화
+ Sphinx 다국어(ko, en, uz) 문서 빌드 환경 구축

0.0.5 - 2026-11-15
------------------
+ CapTouch 정전식 터치 센서 문서 추가
+ ESP32-S3 / ESP32-C3용 내장 온도 센서(``esp_temp_sensor`` / ``mcu_temperature``) 버그 수정
+ ReadTheDocs 설정 및 링크 개선

0.0.3 - 2026-11-14
------------------
+ 스테퍼 모터(``Stepper``) 및 ``I2cLcd`` / ``GpioLcd`` 디스플레이 제어 기능 포팅
+ ``DistanceSensor`` 측정 단위를 센티미터(cm)로 통일
+ ESP32 38핀 NodeMCU 프로필 및 제한 핀(RESTRICTED_PINS) 안전 보호망 추가

0.0.2 - 2026-11-13
------------------
+ 내장 LED 별칭 ``esp_led`` 및 커스텀 소프트웨어 스케줄러 추가
+ NodeMCU V3 Lolin (ESP8266) 보드 프로필 지원 추가
+ MicroPython 호환성 및 패키지 임포트 구조 개선

0.0.1 - 2026-11-12
------------------
+ ESP32 및 ESP8266 피지컬 컴퓨팅을 위한 espzero 라이브러리 최초 릴리즈
