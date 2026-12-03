# Gen5W Climate Mini v2.1

**지도 화면을 벗어나지 않고, 공조부터 공기청정·핸들열선·열선 및 통풍시트까지.**

![Version](https://img.shields.io/badge/Version-2.0-087e9f) ![Platform](https://img.shields.io/badge/Platform-Gen5W-374151) ![NEMESIS](https://img.shields.io/badge/Requires-NEMESIS-087e9f)

[최신 버전 다운로드](https://github.com/yong1045-code/gen5w-climate-mini/releases/latest) · [NEMESIS](https://github.com/xwtk/hmg_nemesis) · [English](#english)

Gen5W Climate Mini는 현대 아이오닉 5·아이오닉 6 초기형의 Gen5W 인포테인먼트에서 사용하는 NEMESIS 기반 플로팅 위젯입니다. 순정 내비게이션 지도 위에서 차량의 공조 및 편의 기능을 확인하고 간편하게 조작할 수 있습니다. 순정 내비게이션과 공조 기능은 그대로 사용할 수 있습니다.

![야간 테마와 정사각형 시트 위젯](docs/images/night-combined.png)

*야간 지도 화면. 하단에는 공조 위젯, 왼쪽에는 통합형 열선·통풍시트 위젯이 표시됩니다.*

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 공조 | 공기청정, 핸들열선, DRIVER ONLY, A/C, HEAT, SYNC |
| 시트 | 운전석·조수석 열선 및 통풍시트 단계 제어 |
| 배치 | 공조 가로·세로, 시트 통합형·좌우 분리형 |
| 테마 | 시스템 자동 연동, 주간 고정, 야간 고정 |
| 개인화 | 버튼 선택, 순서 변경, 위치 이동, 개별 위젯 닫기 |
| 화면 연동 | 지도 화면 자동 표시, 다른 화면에서 숨김, 분할화면 자동 이동 |
| 자동 복원 | 재부팅 후 위젯 위치 및 설정 복원, 차량 상태 동기화 |

## 1. 공조 위젯

공조 위젯에는 총 6개의 버튼을 배치할 수 있습니다. 원하는 버튼만 표시하거나 순서를 변경할 수 있으며, 가로와 세로 배치를 지원합니다.

| 버튼 | 기능 |
| --- | --- |
| **AIR CLEAN** | 공기청정 켜기·끄기 및 공기질 색상 표시 |
| **STEERING HEAT** | 핸들 열선 켜기·끄기 |
| **DRIVER ONLY** | 운전석 중심 개별 공조 켜기·끄기 |
| **A/C** | 에어컨 켜기·끄기 |
| **HEAT** | 실내 난방 켜기·끄기 |
| **SYNC** | 운전석과 조수석 공조 설정 동기화 켜기·끄기 |

### 버튼 작동 및 상태 표시

- 원하는 버튼을 짧게 터치하면 해당 기능을 제어합니다.
- 작동 중인 기능은 굵은 색상 테두리로 강조됩니다. 일반 공조 기능은 파란색, 난방과 핸들열선은 주황색으로 구분되며 비활성화된 일반 버튼은 회색으로 표시됩니다.
- 공조 버튼을 터치하면 피드백을 제공하며 차량에서 수신한 상태에 맞춰 표시를 갱신합니다.
- 순정 공조 화면이나 차량 버튼으로 기능을 변경해도 차량 상태에 맞춰 위젯이 갱신됩니다.

### AIR CLEAN — 공기청정

공기청정의 작동 상태와 실내 공기질을 하나의 버튼에서 확인할 수 있습니다.

| 공기질 표시 | 의미 |
| --- | --- |
| 🔵 파란색 | 순정 공기질 표시 1단계 |
| 🟢 녹색 | 순정 공기질 표시 2단계 |
| 🟠 주황색 | 순정 공기질 표시 3단계 |
| 🔴 빨간색 | 순정 공기질 표시 4단계 |
| ⚪ 회색 | 공기질 정보가 없거나 확인되지 않은 상태 |

- **작동 상태:** 버튼을 짧게 누르면 공기청정을 켜거나 끌 수 있습니다. 활성화된 상태는 굵은 테두리로 구분됩니다.
- **공기질 표시:** 공기청정을 꺼도 공조가 켜져 있고 유효한 공기질 정보가 수신되면 공기질 색상을 계속 표시합니다. 색상만으로 공기청정의 ON/OFF를 판단하지 마세요.
- **초기 상태 자동 동기화:** 앱 실행, 업데이트 및 내비게이션 재부팅 후 순정 차량의 현재 공기청정 상태를 표시합니다. 공기청정이 자동으로 켜지는 기능은 아닙니다.
- **내기·외기 전환 대응:** 공기청정 작동 중 내기순환에서 외기순환으로 바뀌더라도 실제 기능이 켜져 있으면 ON 표시를 유지합니다.
- **순정 공조 연동:** 순정 공조 화면에서 공기청정을 켜거나 끄면 위젯에도 반영됩니다.

> 공기질은 순정 시스템의 색상 정보를 표시하며 미세먼지 농도 수치(µg/m³)를 직접 표시하지 않습니다. 공조가 꺼져 있거나 차량 상태를 확인할 수 없는 경우 공기청정 제어가 제한될 수 있습니다. 빨간색 표시의 실제 작동 여부는 추가 확인이 필요합니다.

### STEERING HEAT — 핸들열선

핸들열선 버튼을 한 번 터치하여 켜거나 끌 수 있습니다. 작동 중에는 주황색으로 강조되며, 순정 핸들열선 버튼을 사용해 상태를 변경한 경우에도 위젯에서 확인할 수 있습니다. 차량이 해당 기능을 지원해야 합니다.

## 2. 열선·통풍시트 위젯

운전석과 조수석의 열선 및 통풍 기능을 각각 독립적으로 제어할 수 있습니다. 공조 위젯과는 별도로 사용 여부와 배치를 설정할 수 있습니다.

| 버튼 | 기능 | 활성 색상 |
| --- | --- | --- |
| **L HEAT** | 운전석 열선시트 | 주황색 |
| **L VENT** | 운전석 통풍시트 | 파란색 |
| **R HEAT** | 조수석 열선시트 | 주황색 |
| **R VENT** | 조수석 통풍시트 | 파란색 |

### 단계 조절

3단계를 지원하는 시트에서는 버튼을 누를 때마다 다음 순서로 작동합니다.

**OFF → 3단 → 2단 → 1단 → OFF**

| 버튼 하단 표시 | 작동 단계 |
| --- | --- |
| ▪ ▪ ▪ | OFF — 모두 회색 |
| ■ ▪ ▪ | 1단 — 한 칸 점등 |
| ■ ■ ▪ | 2단 — 두 칸 점등 |
| ■ ■ ■ | 3단 — 세 칸 점등 |

- 버튼 하단의 세 칸을 통해 현재 작동 단계를 확인할 수 있습니다.
- 열선은 주황색, 통풍은 파란색으로 표시되므로 기능과 단계를 쉽게 구분할 수 있습니다.
- 빠르게 연속 터치하여 원하는 단계로 변경할 수 있습니다. 터치음과 단계 표시로 입력을 확인하고, 최종 상태는 차량의 실제 응답에 맞춰 갱신됩니다.
- 순정 시트 버튼을 사용해도 위젯 표시가 연동됩니다. 열선과 통풍 간 전환은 차량의 순정 작동 방식을 따릅니다.
- 차량에 없는 기능은 설정에서 숨길 수 있습니다. 지원 단계는 차량 사양에 따라 달라질 수 있습니다.

### 통합형 및 좌우 분리형 배치

| 모드 | 배치 | 설명 |
| --- | --- | --- |
| 통합형 | **정사각형** | 위쪽 열선, 아래쪽 통풍, 왼쪽 운전석, 오른쪽 조수석. 좌우 구분선으로 쉽게 구분 |
| 통합형 | 가로 | 시트 버튼을 가로 한 줄로 표시 |
| 통합형 | 세로 | 시트 버튼을 세로 한 줄로 표시 |
| 좌우 분리형 | 가로 또는 세로 | 운전석과 조수석 위젯을 분리해 각자 원하는 위치에 배치 |

신규 설치 시 시트 위젯은 기본적으로 활성화되어 있으며 통합형 정사각형으로 배치됩니다. 기존 설정이 있는 경우 해당 설정을 유지합니다.

![운전석과 조수석 좌우 분리형 배치](docs/images/night-split.png)

*좌우 분리형: 운전석 위젯은 화면 왼쪽, 조수석 위젯은 화면 오른쪽에 배치한 예시입니다.*

## 3. 주야간 테마

공조 위젯과 시트 위젯의 배경, 글자, 아이콘 및 강조색을 주간·야간 환경에 맞게 변경할 수 있습니다.

| 테마 | 기능 |
| --- | --- |
| **자동 (시스템)** | 차량 인포테인먼트의 주간·야간 모드에 맞춰 자동 전환 |
| **주간 고정** | 밝은 배경과 진한 강조색을 항상 사용 |
| **야간 고정** | 어두운 배경과 밝은 강조색을 항상 사용 |

![주간 테마](docs/images/day-combined.png)

*주간 지도 화면. 밝은 위젯 배경과 진한 강조색이 적용됩니다.*

## 4. 위젯 설정 및 개인화

앱의 통합 설정 화면에서 공조 위젯과 열선·통풍시트 위젯을 각각 설정할 수 있습니다.

![위젯 설정 화면](docs/images/settings.png)

### 위젯 사용 및 버튼 선택

공조와 시트 위젯의 **위젯 사용** 스위치를 각각 켜거나 끌 수 있습니다. 버튼 목록에서 사용할 항목을 체크하고 불필요한 항목은 체크 해제하세요. 표시하는 버튼 수에 따라 위젯 전체 크기가 조절되며 개별 버튼 크기는 유지됩니다.

### 버튼 순서 변경

설정 화면의 버튼 목록 오른쪽에 있는 `≡` 손잡이를 길게 누른 후 원하는 순서로 끌어다 놓으세요. 공조 버튼과 시트 버튼을 각각 변경할 수 있습니다.

### 위젯 위치 이동 및 닫기

1. 지도 화면에서 이동할 위젯을 길게 누릅니다.
2. 위젯을 원하는 위치로 끌어다 놓습니다. 이동 중에는 테두리와 투명도 변화로 이동 상태를 확인할 수 있습니다.
3. 위젯을 닫으려면 길게 누른 상태에서 화면에 나타나는 **여기에 놓으면 닫기** 영역으로 옮겨 손을 뗍니다.

좌우 분리형 시트 위젯은 한쪽만 이동하거나 닫을 수 있습니다. 닫은 위젯은 앱 설정에서 다시 표시할 수 있습니다. 위젯을 닫아도 차량의 실제 공조·열선·통풍 기능은 꺼지지 않습니다.

### 기본값 복원 및 모든 위젯 끄기

- **기본값 복원:** 저장된 위치와 버튼 순서를 기본값으로 초기화하고 시트 통합형 정사각형 배치를 복원합니다. 차량의 실제 공조 상태는 변경하지 않습니다.
- **모든 위젯 끄기:** 공조 및 시트 위젯을 모두 화면에서 숨깁니다. 차량의 기능을 끄는 버튼이 아닙니다.
- **설정 자동 저장:** 위젯 위치와 버튼 순서, 배치 등의 사용자 설정이 저장됩니다. 위젯 사용이 켜져 있으면 재부팅 후 자동으로 복원되며 별도 실행 버튼을 누를 필요가 없습니다.

## 5. 순정 내비게이션 및 분할화면 연동

| 화면 | 위젯 동작 |
| --- | --- |
| 지도 및 경로 안내 | 자동 표시 |
| 목적지 검색 및 경로 미리보기 | 자동 숨김 |
| 순정 공조·미디어·설정 화면 | 자동 숨김 |
| 지도 드래그 탐색 | 자동 숨김 지원 |
| 지도 화면으로 복귀 | 자동 표시 |

**분할화면 시 위젯 자동 이동** 옵션은 기본적으로 켜져 있습니다. 순정 분할화면을 열었을 때 겹치는 위젯을 이동시켜 화면 가림을 줄이고, 분할화면을 닫으면 기존 위치로 돌아갑니다. 원하지 않는 경우 설정에서 끌 수 있습니다. 일부 자동 팝업은 감지되지 않을 수 있습니다.

## 6. 설치 및 업데이트

### NEMESIS Store 설치

1. 호환되는 차량에 [NEMESIS](https://github.com/xwtk/hmg_nemesis)가 설치되어 있어야 합니다.
2. NEMESIS Store에서 **Gen5W Climate Mini**를 찾아 호환성을 확인하고 설치합니다.
3. 앱을 열어 공조 및 시트 위젯의 사용 스위치, 버튼, 배치를 설정합니다. 다른 앱 위에 표시 권한을 요청하면 허용합니다.
4. 순정 지도 화면으로 돌아가 위젯과 각 기능의 작동 여부를 확인합니다.

### USB 설치

1. [GitHub Releases](https://github.com/yong1045-code/gen5w-climate-mini/releases/latest)에서 USB 설치용 ZIP 파일을 다운로드합니다.
2. 압축을 한 번 해제하여 `NEMESIS.data`와 `packages/` 폴더가 USB 최상위에 위치하도록 복사합니다.
3. 차량에 USB를 연결하고 NEMESIS 설치 확인창에서 승인합니다.
4. 설치 후 앱 설정과 순정 지도 화면에서 작동을 확인합니다.

기존 사용자는 동일한 서명의 업데이트 파일을 이용하면 앱을 삭제할 필요 없이 업데이트할 수 있습니다. 앱 데이터가 유지되면 기존 사용자 설정도 보존됩니다. 다운로드 및 스토어 제공 여부는 각 배포 페이지에서 확인하세요.

## 7. 지원 차량 및 호환성

| 차량 및 시스템 | 지원 안내 |
| --- | --- |
| 아이오닉 5 초기형 (한국형 Gen5W V039) | 주요 지원 환경 |
| 아이오닉 6 초기형 (한국형 Gen5W V039) | 설치 호환 대상. 차량 및 펌웨어에 따라 일부 신규 기능은 다를 수 있음 |
| 기타 Gen5W 차량 및 펌웨어 | 호환성 확인 필요 |
| ccNC 인포테인먼트 | 지원하지 않음 |

지원 대상 펌웨어는 `NEEV.KOR.0000.V039.*` 및 `CEEV.KOR.0000.V039.*` 계열입니다. 아이오닉 6의 v2.0 전체 기능은 아직 확인되지 않았으며, 스토어의 호환성 표시는 모든 기능의 작동을 보장하지 않습니다. 차량에 장착된 기능과 펌웨어에 따라 사용할 수 있는 버튼이나 작동 단계가 다를 수 있습니다.

## 8. 자주 묻는 질문

| 질문 | 확인 방법 |
| --- | --- |
| 위젯이 표시되지 않아요. | 위젯 사용 스위치와 오버레이 권한을 확인하고 순정 지도 화면으로 돌아가세요. |
| 버튼 일부만 표시하고 싶어요. | 설정의 버튼 목록에서 필요한 버튼만 체크하세요. |
| 위젯을 숨기면 열선이나 공조도 꺼지나요? | 아니요. 위젯 표시만 변경되며 차량의 실제 작동 상태는 유지됩니다. |
| 공기청정 색상이 있는데 OFF 상태예요. | 공기질 표시와 공기청정 작동 여부는 별개입니다. 활성 테두리로 작동 여부를 확인하세요. |
| 버튼이 `?`로 표시돼요. | 차량 상태를 확인하지 못한 상태입니다. 순정 공조 상태와 차량 호환성을 확인하세요. |
| 위젯 위치나 순서를 초기화하고 싶어요. | 앱 설정에서 기본값 복원을 선택하세요. |
| 다른 차량에서도 설치할 수 있나요? | Gen5W 시스템과 지원 펌웨어를 확인하세요. 미확인 차량의 기능 작동은 보장되지 않습니다. |

문제가 발생하면 [GitHub Issues](https://github.com/yong1045-code/gen5w-climate-mini/issues)에 차량 모델·연식, 펌웨어, 앱 버전, 증상 및 재현 방법을 남겨주세요. 로그나 화면을 첨부할 때는 개인정보와 위치 정보가 포함되어 있는지 확인해 주세요.

> **안전 안내:** Gen5W Climate Mini는 제조사의 공식 앱이 아닌 NEMESIS 기반 비공식 앱입니다. 설치, 설정 및 기능 확인은 반드시 안전하게 정차한 상태에서 진행하세요. 운전 중에는 안전을 우선하며 순정 차량 조작 기능을 우선 사용하세요.

---

## English

### Gen5W Climate Mini v2.0

Climate, air cleaning, steering-wheel heating and heated/ventilated seat controls — directly on the original Gen5W navigation map.

Gen5W Climate Mini is a NEMESIS-based floating widget for pre-facelift Hyundai IONIQ 5 and IONIQ 6 Gen5W head units. It adds convenient controls without replacing the original navigation or climate application.

![Night theme with combined square seat widget](docs/images/night-combined.png)

### 1. Climate widget

| Button | Function |
| --- | --- |
| **AIR CLEAN** | Air-cleaning ON/OFF and air-quality color indicator |
| **STEERING HEAT** | Steering-wheel heating ON/OFF |
| **DRIVER ONLY** | Driver-only climate ON/OFF |
| **A/C** | Air conditioning ON/OFF |
| **HEAT** | Cabin heating ON/OFF |
| **SYNC** | Driver/passenger climate synchronization ON/OFF |

Tap a button to control its function. Active buttons have a thick colored outline: blue for ordinary climate functions and orange for cabin and steering-wheel heating. Inactive ordinary controls are gray. The widget updates according to vehicle-reported status, including changes made using the stock climate controls. Choose visible buttons, change their order and select a horizontal or vertical layout.

**Air cleaning:** Tap AIR CLEAN to switch the vehicle's air-cleaning function on or off. The highlighted outline indicates activation, while the icon color reflects the OEM air-quality level (blue, green, orange or red; gray if unavailable). Red indication still requires in-vehicle confirmation. Air-quality information can remain visible with air cleaning off, as long as HVAC is active and a valid signal is available. The widget shows the current air-cleaning state after startup, update and reboot without automatically switching air cleaning on. Recirculation/fresh-air and animation changes do not alter the displayed ON/OFF state unless the actual function changes. This is a color indicator, not a numerical particulate concentration meter. Control may be restricted if HVAC is off or the current state is unavailable.

**Steering-wheel heating:** Tap to toggle heating. Orange highlighting indicates active heating. The widget also reflects changes made using the stock steering-wheel heater control, where supported.

### 2. Heated and ventilated seat widget

| Button | Function | Active color |
| --- | --- | --- |
| **L HEAT** | Driver seat heating | Orange |
| **L VENT** | Driver seat ventilation | Blue |
| **R HEAT** | Passenger seat heating | Orange |
| **R VENT** | Passenger seat ventilation | Blue |

On supported three-level seats, each tap cycles through **OFF → 3 → 2 → 1 → OFF**. Three segments at the bottom of each button show the current level. Tap repeatedly to change levels quickly; touch sound and level feedback acknowledge input, while the final display follows vehicle-reported status. Driver and passenger controls are independent. Changes made using the stock seat controls are reflected in the widget. Switching between heating and ventilation follows the vehicle's original behavior. Available controls and levels depend on the vehicle's equipment.

| Mode | Layout |
| --- | --- |
| Combined square | Heating on top, ventilation below; driver on the left, passenger on the right |
| Combined horizontal | All seat buttons in one row |
| Combined vertical | All seat buttons in one column |
| Split | Separate driver and passenger panels, each with horizontal or vertical layout |

New installations enable the seat widget with the combined square layout by default. Existing preferences are retained during a normal update.

![Independent driver and passenger seat panels](docs/images/night-split.png)

*Example: separate driver and passenger seat widgets on opposite sides of the map.*

### 3. Day and night themes

| Theme | Behavior |
| --- | --- |
| Automatic (system) | Follows the head unit's day/night mode |
| Fixed day | Always uses the light theme |
| Fixed night | Always uses the dark theme |

Both climate and seat widgets use the selected theme. The light theme uses dark text and accents, while the dark theme uses brighter accents on a dark background.

![Day theme](docs/images/day-combined.png)

### 4. Widget customization

![Widget settings](docs/images/settings.png)

- Enable climate and seat widgets independently. Select only the buttons you need; individual button size stays consistent as the widget changes size.
- Hold and drag the `≡` handle in the settings list to reorder buttons.
- Long-press a widget on the map and drag it to the desired position. The border and opacity change while moving.
- To close a widget, drag it into the displayed close area and release. Split seat panels can be closed or moved independently. Re-enable closed widgets in settings.
- **Restore defaults** resets stored positions and button order and restores the combined square seat layout.
- **Turn off all widgets** hides the climate and seat widgets without turning off vehicle functions.
- Positions, layout and button settings are saved. Enabled widgets automatically return after reboot without a separate launch button.

### 5. Navigation and split-screen integration

Widgets appear on the stock map and route guidance screen. They automatically hide on destination search, route preview, stock climate, media and settings screens, and return when the map is shown again. Map-drag detection helps reduce obstruction while exploring the map.

Automatic split-screen repositioning is enabled by default. Overlapping widgets move away from the split-screen panel and return to their saved positions when it closes. Disable this option in settings if preferred. Some automatically displayed popups may not be detected.

### 6. Installation and updates

**NEMESIS Store:** Install [NEMESIS](https://github.com/xwtk/hmg_nemesis) on a compatible head unit, locate Gen5W Climate Mini in the Store, check compatibility and install. Open the app, enable the desired widgets, select buttons and layout, and grant overlay permission if requested. Return to the stock map and check the controls.

**USB:** Download the USB installation ZIP from [GitHub Releases](https://github.com/yong1045-code/gen5w-climate-mini/releases/latest). Extract the outer archive once, placing `NEMESIS.data` and `packages/` at the root of the USB drive. Connect it to the vehicle, approve installation and check the app after installation.

Updates signed with the same key can be installed over the existing app without uninstalling. Settings are retained when app data is preserved. Check Releases and the NEMESIS Store for availability.

### 7. Compatibility

| Vehicle/system | Support |
| --- | --- |
| Korean pre-facelift IONIQ 5, Gen5W V039 | Main supported environment |
| Korean pre-facelift IONIQ 6, Gen5W V039 | Eligible for installation; some new functions may vary by vehicle and firmware |
| Other Gen5W vehicles and firmware | Compatibility requires confirmation |
| ccNC infotainment | Not supported |

Supported firmware families: `NEEV.KOR.0000.V039.*` and `CEEV.KOR.0000.V039.*`. Not all v2.0 functions have been confirmed on IONIQ 6. Store compatibility does not guarantee that every feature works; available controls and levels depend on the vehicle's equipment and firmware.

### 8. Frequently asked questions

| Question | Answer |
| --- | --- |
| Widget not visible? | Check the widget enable switch, overlay permission and stock map screen. |
| Want fewer buttons? | Uncheck unwanted controls in settings. |
| Does hiding a widget turn off heating or climate? | No. It only hides the widget. |
| Air-quality color is visible while air cleaning is off? | Air quality and air-cleaning activation are separate indicators. Check the active outline. |
| Button displays `?`? | The vehicle state is unavailable. Check the stock controls and firmware compatibility. |
| Want to reset positions or button order? | Select Restore defaults in the app. |

Report issues with vehicle model/year, firmware, app version, symptoms and reproduction steps at [GitHub Issues](https://github.com/yong1045-code/gen5w-climate-mini/issues). Check screenshots and logs for personal or location information before sharing.

**Safety:** This is an unofficial NEMESIS-based application, not a manufacturer-endorsed product. Install, configure and check features only while safely parked. Prioritize safe driving and use the vehicle's stock controls when necessary.

---

[Download / 다운로드](https://github.com/yong1045-code/gen5w-climate-mini/releases/latest) · [Issues](https://github.com/yong1045-code/gen5w-climate-mini/issues) · [NEMESIS](https://github.com/xwtk/hmg_nemesis)
