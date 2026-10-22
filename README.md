# 김조은 | Embedded Systems & IoT

<img src="profile.jpg" alt="김조은 프로필 사진" width="135" align="right">

**센서에서 서버와 사용자 화면까지, 데이터의 흐름을 연결합니다.**

임베디드시스템을 전공하며 센서 데이터 수집, 장치 제어, 서버 연동과 AI 적용을 경험했습니다. 측정값과 통신 경로를 추적해 문제를 해결하고, 실제 사용 환경에 맞게 시스템을 다듬는 개발에 관심이 있습니다.

[이메일](mailto:eunzobu@gmail.com) · [GitHub](https://github.com/eunzobu)

<br clear="both">

## 주요 역량

| 역량 | 프로젝트에서의 경험 |
| --- | --- |
| 센서 측정과 장치 제어 | 정전용량 측정 안정화, 센서 인터럽트 처리, MCU와 주변 장치 연동 |
| IoT 시스템 통합 | 센서 → 서버 → DB → 앱의 데이터 경로 분석, MQTT 통신 오류 해결 |
| Edge AI와 데이터 분석 | 영상 좌표와 LED 격자 연결, 시계열 특징 설계, 시뮬레이션 비교 실험 |
| 협업과 현장 대응 | 팀 일정 및 실험 관리, 통합 시험, 현장 이용 속도에 맞춘 기능 조정 |

## 대표 프로젝트

### 01. AIRIS · 멀티센서 시약 검사

**센서 원시값부터 서버 저장값까지 추적해 정전용량 측정을 안정화했습니다.**

시약병을 열지 않고 정전용량·근적외선·영상 정보를 수집하는 6슬롯 검사 시스템입니다. 센서 측정 범위와 CAPDAC 설정을 점검하고 자동 조정과 이동평균을 적용했습니다.

<a href="https://github.com/eunzobu/airis-reagent-system"><img src="https://raw.githubusercontent.com/eunzobu/airis-reagent-system/main/airis-device.jpg" alt="6개 슬롯과 터치 화면을 갖춘 AIRIS 검사 장치" width="320"></a>

- **핵심 경험:** 센서 데이터 경로 분석 · 측정 포화 원인 추적 · 반복 측정
- **시스템 구성:** ESP32 · Raspberry Pi · Node-RED · FastAPI · PostgreSQL · React
- [프로젝트 상세 →](https://github.com/eunzobu/airis-reagent-system)

### 02. AI 기반 리퍼컨테이너 · 환경 제어와 정비 지원

**팀장으로 센서·서버·DB·앱의 연동과 통합 시험을 담당했습니다.**

온습도와 장비 상태를 수집하고 내부 영상, 자동 배수, 경고와 정비 안내를 모바일 앱에 연결했습니다. 데이터가 앱에 표시되지 않는 문제를 구간별로 추적해 MQTT Topic 불일치를 해결했습니다.

<a href="https://github.com/eunzobu/smart-reefer-container"><img src="https://raw.githubusercontent.com/eunzobu/smart-reefer-container/main/reefer-prototype.jpg" alt="센서와 냉각·환기 장치를 배치한 리퍼컨테이너 프로토타입" width="480"></a>

- **핵심 경험:** 팀 일정 관리 · 시스템 통합 · MQTT 발행/구독 규칙 정리
- **시스템 구성:** ESP32 · Raspberry Pi · AWS · MQTT · Android · Grafana
- [프로젝트 상세 →](https://github.com/eunzobu/smart-reefer-container)

### 03. Digital 박 터뜨리기 · 체험형 Edge AI 게임

**센서와 영상 판정을 연결하고, 행사 현장에서 운영 방식을 조정했습니다.**

충격 센서로 타격 시점을 감지하고 영상 좌표를 24×24 LED 격자로 변환했습니다. 3인 팀에서 센서·Vision 판정 구조를 개발했으며, 연속 이용이 많은 현장에서는 충격 감지 중심으로 운영해 촬영과 분석 대기를 줄였습니다.

<a href="https://github.com/eunzobu/digital-bak-game"><img src="https://raw.githubusercontent.com/eunzobu/digital-bak-game/main/bak-device.jpg" alt="24×24 LED와 센서로 구성한 Digital 박 터뜨리기 장치" width="480"></a>

- **핵심 경험:** MCU와 AI 추론 역할 분리 · 타격 누락 원인 개선 · 현장 운영
- **시스템 구성:** NUC126 · Raspberry Pi 5 · YOLO · RF/UART · NeoPixel
- [프로젝트 상세 →](https://github.com/eunzobu/digital-bak-game)

## 연구와 데이터 분석

### 04. UAV Predictive RTH · 위치와 에너지 기반 귀환 판단

배터리 비율만 사용하는 귀환 조건을 개선하기 위해, 잔여 에너지로 이동 가능한 거리와 기지점까지의 거리를 비교했습니다. **귀환 로직 구현과 MATLAB 비교 실험, 결과 시각화**를 담당했습니다.

<a href="https://github.com/eunzobu/uav-predictive-rth"><img src="https://raw.githubusercontent.com/eunzobu/uav-predictive-rth/main/rth-margin.png" alt="MATLAB에서 비교한 Safety Margin과 귀환 판단 시점" width="560"></a>

- **비교 결과:** 해당 시뮬레이션에서 고정 20% 임계값 방식보다 27.10초 먼저 귀환 판단
- **사용 도구:** MATLAB · ROS 2 · Gazebo · RViz · QGroundControl
- [실험과 결과 보기 →](https://github.com/eunzobu/uav-predictive-rth)

### 05. LG Aimers · 메뉴별 수요예측

7기에서 **팀장으로 실험 분담과 결과 공유**를 이끌었습니다. 판매량이 높은 요일에 가중치를 주는 가설을 검증했으나 Weighted SMAPE가 악화되어, 시간의 순환성과 시계열 특징을 다시 구성했습니다.

- **핵심 경험:** 가설 수립 → 검증 → 변수 재설계 · 데이터 시각화 기반 협업
- [프로젝트 상세 →](https://github.com/eunzobu/lg-aimers)

## 경험

- **한국전자기술연구원(KETI)** · 메디컬IT융합연구센터 현장실습
- **LG Aimers** · 7기 / 9기 참여

---

IoT · Edge SW · System Integration · AI / Data

**Contact** · [eunzobu@gmail.com](mailto:eunzobu@gmail.com)
