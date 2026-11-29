# Gen5W Climate Mini

> **v1.0.1 · Gen5W · NEMESIS**

[최신 버전 다운로드 / Download Latest Release](https://github.com/yong1045-code/gen5w-climate-mini/releases/latest)

## 한국어

**Gen5W Climate Mini**는 현대 아이오닉 5·아이오닉 6 초기형의 Gen5W 인포테인먼트를 대상으로 하는 NEMESIS 기반 미니 공조 제어 앱입니다. 순정 내비게이션 지도 위에서 별도의 공조 화면으로 이동하지 않고 공조 기능과 핸들열선을 간편하게 제어할 수 있습니다.

### 지원 기능

| 버튼 | 기능 | 기본 표시 |
| --- | --- | --- |
| DRIVER ONLY | 운전석 개별 공조 ON/OFF | O |
| A/C | 에어컨 ON/OFF | O |
| HEAT | 히터 ON/OFF | O |
| SYNC | 운전석·동승석 공조 설정 동기화 ON/OFF | O |
| STEERING HEAT | 핸들열선 ON/OFF | 선택 사항 |

![핸들열선을 포함한 5개 버튼 위젯의 실차 화면](climate-mini-steering-heat.png)

*개발 중 실제 아이오닉 5 내비게이션에서 채집한 위젯 화면입니다. 지도 및 위치 정보 보호를 위해 위젯 영역만 잘라 표시했습니다. 위 사진은 모든 버튼이 꺼진 상태이며, 최신판도 동일한 버튼 디자인을 사용합니다.*

### 핸들열선 (STEERING HEAT)

- 앱 설정의 **표시할 버튼 · 순서 변경**에서 **핸들열선**을 체크하면 위젯에 추가됩니다. 초기 설정에서는 표시되지 않습니다.
- 핸들열선 아이콘을 짧게 누르면 ON/OFF를 요청합니다. 차량에서 읽은 상태를 위젯에 반영하며, 켜진 상태는 주황색으로 표시합니다.
- 기본 순서는 핸들열선이 맨 왼쪽이며, 설정에서 오른쪽 ≡ 손잡이를 길게 눌러 원하는 순서로 이동할 수 있습니다.
- 핸들열선 상태 조회와 제어 가능 여부는 차량 및 펌웨어에 따라 달라질 수 있습니다.

### 주요 기능 및 사용 방법

- **상태 표시:** 일반 공조 기능은 활성화 시 파란색, HEAT 및 핸들열선은 주황색, 비활성 상태는 회색으로 표시합니다.
- **자동 숨김:** 목적지 검색, 추천경로, 미디어 등 지도 이외의 화면에서 숨겨지고 지도 또는 안내 화면으로 복귀하면 다시 표시됩니다.
- **지도 드래그 감지:** 지도를 이동해 탐색할 때 위젯을 숨기고 현재 위치로 복귀하면 다시 표시합니다. 화면 검사 최적화로 반응속도와 연산량을 개선했습니다.
- **사용자 설정:** 표시할 버튼을 선택하고 순서를 자유롭게 변경할 수 있습니다. 버튼 기본 순서 복원 기능도 제공합니다.
- **위젯 이동:** 위젯 버튼을 길게 누른 후 원하는 위치로 드래그합니다. 위치와 버튼 설정은 저장되어 재부팅 후 복원됩니다.

### 앱 소개

![Gen5W Climate Mini 소개 및 지도 화면 위젯](climate-mini-overview.png)

*초기 공조 미니바 소개 이미지입니다. 현재 버전은 선택형 핸들열선 버튼과 지도 드래그 자동 숨김도 지원합니다.*

### 아이오닉 5 공조 패널 비교

![아이오닉 5 초기형과 페이스리프트 공조 패널 비교](climate-mini-comparison.png)

### 설치 및 업데이트

1. 차량에 NEMESIS가 설치되어 있는지 확인합니다.
2. NEMESIS 스토어에서 Gen5W Climate Mini를 설치하거나 최신 버전으로 업데이트합니다. USB 설치용 파일은 GitHub Releases에서 받을 수 있습니다.
3. 앱에서 원하는 버튼을 선택한 뒤 **공조 미니바 실행**을 누릅니다. 오버레이 권한이 필요한 경우 허용합니다.
4. 순정 지도 화면으로 돌아가 위젯 표시 및 차량 기능 상태를 확인합니다.

### 정상 작동 확인 환경 및 호환성

| 차량 / 시스템 | 검증 상태 |
| --- | --- |
| 아이오닉 5 초기형, 한국형 2022년식 Gen5W V039 | 개발자 실차 검증 (RC36 기반 핵심 기능) |
| 아이오닉 6 초기형, Gen5W | 이전 버전 사용자 정상 작동 제보. 최신 버전 및 정확한 펌웨어는 미검증 |
| 그 외 차량 및 펌웨어 | 미검증 |
| ccNC | 지원 대상 아님 |

- **검증 펌웨어:** `NEEV.KOR.S5W_M.V039.001.260902`
- **설치 환경:** NEMESIS
- **v1.0.1 스토어 호환 범위:** 한국형 아이오닉 5·6 S5W_M V039 계열. 모델 코드만 일치하는 다른 펌웨어는 부분 호환으로 표시될 수 있습니다.

스토어 호환성 표시는 실제 기능 검증을 보장하지 않습니다. 핸들열선을 포함한 각 기능의 작동 여부를 정차 상태에서 확인한 뒤 사용하세요. 설치와 진단은 반드시 정차 상태에서 진행하세요.

---

## English

**Gen5W Climate Mini** is a compact NEMESIS-based climate control app targeting pre-facelift Hyundai IONIQ 5 and IONIQ 6 vehicles with Gen5W infotainment. It provides quick access to climate controls and steering-wheel heating directly from the stock navigation map.

### Supported Controls

| Button | Function | Default visibility |
| --- | --- | --- |
| DRIVER ONLY | Driver-only climate ON/OFF | Shown |
| A/C | Air conditioning ON/OFF | Shown |
| HEAT | Cabin heating ON/OFF | Shown |
| SYNC | Driver/passenger climate synchronization ON/OFF | Shown |
| STEERING HEAT | Steering-wheel heating ON/OFF | Optional |

![Actual in-vehicle five-button widget including steering-wheel heating](climate-mini-steering-heat.png)

*Actual IONIQ 5 head-unit capture from development testing, cropped to the widget to protect location information. All buttons are off in this image. The current release retains the same button design.*

### Steering-Wheel Heating

- Enable the optional steering-wheel heater in the app's button visibility and order settings. It is hidden by default.
- Tap the icon to request ON/OFF. The widget reflects the vehicle-reported state; orange indicates an active heater.
- The default position is leftmost. Hold and drag the ≡ handle in settings to reorder the buttons.
- Heater control and state readback depend on vehicle and firmware support.

### Key Features

- **Color-coded status:** blue for active climate controls, orange for HEAT and steering-wheel heating, gray for inactive controls.
- **Automatic visibility:** hides on destination search, route preview, media and other non-map screens, then returns on the map or guidance screen.
- **Map dragging:** automatically hides while exploring the map and returns when recentered. Optimized screen analysis reduces processing work and improves responsiveness.
- **Customization:** select visible buttons, change their order and restore defaults.
- **Widget positioning:** long-press a widget button and drag to move the bar. Position and button preferences are saved and restored after reboot.

### App Overview

![Gen5W Climate Mini overview](climate-mini-overview.png)

*Original four-control overview. The current release additionally supports optional steering-wheel heating and automatic hiding during map dragging.*

### IONIQ 5 Climate Panel Comparison

![IONIQ 5 pre-facelift and facelift climate panel comparison](climate-mini-comparison.png)

### Installation and Updates

1. Ensure NEMESIS is installed on the head unit.
2. Install or update Gen5W Climate Mini from the NEMESIS Store. USB installation packages are available from GitHub Releases.
3. Select the desired controls and start the mini bar. Grant overlay permission if requested.
4. Return to the stock navigation map and check the widget and vehicle function status.

### Verified Environment and Compatibility

| Vehicle / system | Verification status |
| --- | --- |
| Pre-facelift IONIQ 5, Korean 2022 Gen5W V039 | Developer-tested (RC36-based core functions) |
| Pre-facelift IONIQ 6, Gen5W | User-reported success on an earlier version; exact firmware and current release not verified |
| Other vehicles and firmware | Not verified |
| ccNC | Not supported |

- **Tested firmware:** `NEEV.KOR.S5W_M.V039.001.260902`
- **Installation:** NEMESIS
- **v1.0.1 Store filter:** Korean IONIQ 5 and IONIQ 6 S5W_M V039 firmware families. Other firmware may be partially compatible if the model identifier matches.

A matching Store filter does not guarantee that every function has been tested. Verify all controls, including steering-wheel heating, while parked. Perform installation and diagnostics only while parked.

---

### [Download Latest Release](https://github.com/yong1045-code/gen5w-climate-mini/releases/latest)
