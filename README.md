# 🌴 오아단 (OADAN)

> **"공복은 사막이 아니라, 나를 쉬게 하는 오아시스."**  
> 간헐적 단식 타이머와 단식 후 첫 끼(보식)를 한국형 자연식·유기농 식단으로 안내하는 **100% 무료 · 무광고 · Local-First 웰니스 간헐적 단식 Android 앱**입니다.

![Platform](https://img.shields.io/badge/Platform-Android%20(API%2026%2B)-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.0.0%20(v1.5%20Spec)-0F6E56)
![License](https://img.shields.io/badge/Policy-100%25%20Free%20%C2%B7%20No%20Ads%20%C2%B7%20Offline%20First-E8875B)

---

## ✨ 서비스 소개

**오아단(OADAN)**은 *Organic + 아름다운 + 단식*이자 *오아시스(Oasis) + 단식*을 뜻합니다.  
기존 단식 앱들의 '참는 고통·경고·칼로리 압박' 중심의 UI에서 벗어나, 공복 시간이 쌓일수록 **사막이 오아시스로 채워지는 힐링 경험**과 단식 이후 폭식·혈당 스파이크를 예방하는 **오가닉 보식 가이드**를 결합했습니다.

- **전면 무료 · 무광고 · 무가입**: 결제(Paywall), 광고 SDK, 외부 트래커 없이 설치 직후 3탭 만에 첫 단식을 시작할 수 있습니다.
- **Local-First 완전 오프라인**: `INTERNET` 권한 없이 모든 기록이 기기 내 Room DB와 DataStore에 안전하게 저장되며, JSON 로컬 백업/복원 및 전체 데이터 즉시 삭제를 지원합니다.
- **의학적 안전 최우선**: 의료기기 면책 고지, 어지러움/두통 입력 시 즉시 중단 안내 바텀시트, 72시간 초과 방치 감지 안전 팝업을 기본 내장했습니다.

---

## 📱 주요 화면 미리보기 (Screenshots)

### 1. 홈 타이머 & 단식 시간 관리
| 단식 대기 (웰니스 인체 실루엣) | 단식 진행 중 (오아시스 타이머) | 단식 시간 수정 (리스트·프리셋) |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01_home_idle.png" width="240" alt="홈 단식 대기 화면"/> | <img src="docs/screenshots/02_home_fasting.png" width="240" alt="홈 단식 진행 중 화면"/> | <img src="docs/screenshots/03_time_edit_dialog.png" width="240" alt="단식 시간 수정 다이얼로그"/> |
| 건강한 인체 실루엣·코어 활력 펄스 애니메이션과 원탭 공복 시작 | 5단계 대사 상태, 오아시스 수위 변화, 격려 카드, 선셋 코랄 `공복 마치기`, 원터치 수분 기록 | 텍스트 입력 없이 빠른 프리셋 칩 및 날짜·시·분·목표시간 드롭다운 선택 |

### 2. 공복 플랜 · 알림 센터 · 오가닉 보식
| 공복 리듬(플랜) 선택 | 알림 센터 (알림함) | 오늘의 오아시스 한 끼 (보식) |
| :---: | :---: | :---: |
| <img src="docs/screenshots/05_plan_select.png" width="240" alt="공복 리듬 선택 화면"/> | <img src="docs/screenshots/04_notifications.png" width="240" alt="알림 센터 화면"/> | <img src="docs/screenshots/06_breakfast_home.png" width="240" alt="오가닉 보식 홈 화면"/> |
| `14:10`~`20:4`, `OMAD`, `5:2`, `직접 설정(1~72h)` 및 요일별 스케줄 | 공복 시작·수분 기록·목표 달성 타임라인, 미확인 뱃지, 일괄 읽음/삭제 | 단식 시간별 4단계 맞춤 자연식 추천, 식단 필터, 채소→단백질→탄수화물 순서 가이드 |

### 3. 신체 기록 · 리포트 캘린더 · 설정 & 홈 위젯
| 신체 & 컨디션 기록 | 리포트 (캘린더 & 현장 수정) | 마이 설정 (테마 · 알림 · 백업) | 홈 화면 위젯 안내 (2×2 · 4×2) |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/07_record_body.png" width="210" alt="신체 및 컨디션 기록 화면"/> | <img src="docs/screenshots/08_report_calendar.png" width="210" alt="리포트 캘린더 화면"/> | <img src="docs/screenshots/09_my_settings.png" width="210" alt="마이 설정 화면"/> | <img src="docs/screenshots/10_widget_guide.png" width="210" alt="홈 화면 위젯 안내 시트"/> |
| 키·체중 기반 **Deurenberg 공식** BMI·골격근량·체지방률 자동 추정 및 컨디션 칩 | 주간/월간 캘린더, 연속 달성(Streak), **일자별 단식·수분·체중 수정/소급 추가/삭제** | 라이트/다크(Night Oasis)/시스템 테마, 알림 토글, JSON 백업/복원 | 2×2 미니 / 4×2 와이드 위젯 프리뷰 및 원클릭 홈 화면 핀 추가 |

---

## 🚀 핵심 기능 요약

### 1. 오아시스 단식 타이머 & 5단계 생체 대사 가이드 (`FR-01~03`, `OA-07`, `OA-12`, `OA-13`)
- **오차 0초 타임스탬프 엔진 (`FastTimerEngine`)**: 백그라운드 카운트다운 대신 UTC 타임스탬프 Delta 연산으로 OS 절전(Doze)·재부팅·타임존 변경 시에도 정확한 경과 시간을 유지합니다.
- **5단계 생체 대사 시각화 (`MetabolicStage`)**: 🏜️ 모래(0~4h) → 🌬️ 바람(4~8h) → 💧 샘물(8~12h) → 🌴 야자수(12~16h) → ✨ 오아시스(16h+, 오토파지) 단계별 과학적 설명과 바텀시트 제공.
- **지능형 공복 응원 & 초과 달성 가이드**: 진행 중 탭하여 새로고침할 수 있는 격려 카드, 목표 50% 시점 응원 알람, 목표 초과 달성 시 Sunset Coral 보너스 링 및 안전 보식 안내 제공.
- **포기 방어 모달 & 리스트 시간 수정**: 중도 종료 시 '실패' 대신 '부분 달성'으로 기록하며, 시작·목표 시간은 빠른 프리셋 칩과 드롭다운 리스트로 간편하게 소급 수정할 수 있습니다.

### 2. 오가닉 보식 추천 & `#오아단인증` 카드 (`OA-01~03`)
- **단식 시간별 4단계 보식 매칭**: 일반(`~14h`), 부드러운(`14~18h`), 순한(`18~24h`), 회복(`24h+`) 보식 강도에 맞춰 비건·저탄수·글루텐프리 필터와 한국형 자연식 레시피·장보기 체크리스트를 추천합니다.
- **오가닉 스코어 (`OrganicScoreCalculator`)**: 채소 먼저 먹기, 비가공식품, 20분 이상 천천히 먹기 등 5대 자연식 습관을 3등급(🌱 새싹 / 🌿 잎새 / 🌳 오아시스)과 긍정 피드백으로 안내합니다.
- **`#오아단인증` 공유 카드 (`CertificationCardGenerator`)**: 1:1 / 9:16(스토리 안전 영역 보정) 비율의 3종 템플릿 인증 카드를 오프라인 Canvas로 생성하고 체중 비노출 기본값(Privacy-first)으로 Android Sharesheet에 공유합니다.

### 3. 신체 · 수분 트래킹 & 체성분 자동 추정 (`FR-04`, `OA-08`)
- **원터치 수분 기록 (`WaterFabButton`)**: 짧은 탭(`+250ml`) 및 길게 눌러 용량 선택(`150/250/500ml/직접 입력`).
- **Deurenberg / Janssen 공식 체성분 추정 (`BodyCompositionEstimator`)**: 인바디 없이 키·체중·성별만으로 BMI, 추정 골격근량(kg), 추정 체지방률(%)을 즉시 산출합니다.
- **건강 안전 시트 (`SafetyBottomSheet`)**: `🤕 두통` 또는 `💫 어지러움` 선택 시 즉각적인 대처 가이드와 `[지금 공복 마치기]` 액션을 노출합니다.

### 4. 인터랙티브 리포트 & 현장 기록 관리 (`FR-06`, `OA-15`)
- **주간 / 월간 캘린더 & 복합 차트**: 달성(오아시스 틸), 부분 달성(민트), 휴식(점선 테두리)의 색각 이상 대응 캘린더와 최근 7일 공복 시간 막대 · 체중 추이 꺾은선 이중축 차트를 제공합니다.
- **과거 기록 수정 · 소급 추가 · 삭제 (`ReportEditDialogs`)**: 캘린더에서 원하는 날짜를 탭해 단식 기록을 소급 추가·수정(목표시간 자동 맞춤 포함)·삭제하고, 해당 일자의 수분 섭취량과 체중·컨디션도 현장에서 즉시 수정할 수 있습니다.

### 5. 알림 센터 · 홈 화면 위젯 · 테마 · 계층형 Back 내비게이션 (`FR-05`, `FR-07`, `OA-09~11`, `OA-14`)
- **전용 알림 센터 (`NotificationListScreen`)**: 홈 우측 상단 종(🔔) 아이콘과 미확인 뱃지(Dot)로 공복·수분·성취 알림 타임라인을 조회하고 인앱 알림 토글을 관리합니다.
- **홈 화면 위젯 2종 (`FastingAppWidgetProvider`)**: 2×2 미니 위젯 및 4×2 확장 위젯(수분 `+250ml` / 공복 마치기 원클릭 제어)과 `AppWidgetManager.requestPinAppWidget` 원클릭 추가 가이드를 지원합니다.
- **테마 & 내비게이션**: 기본 라이트(오아시스 샌드) · 다크(Night Oasis) · 시스템 동기화 테마와, 서브화면/시트 닫기 → 이전 탭 복귀 → 홈 2회 뒤로가기 종료의 계층형 `BackHandler`를 제공합니다.

---

## 🛠 기술 스택 & 아키텍처

### Tech Stack
| 구분 | 기술 및 라이브러리 |
| :--- | :--- |
| **Language** | Kotlin `2.1.0` (JVM Target 21) |
| **UI Framework** | Jetpack Compose (BOM `2024.12.01`), Material Design 3, Custom Canvas 그래픽 |
| **Architecture** | MVVM + Unidirectional Data Flow (StateFlow / Coroutines) |
| **Local Storage** | Room Database `2.6.1` (KSP), Jetpack DataStore Preferences `1.1.2` |
| **Background / Alarm** | `AlarmManager` (`setExactAndAllowWhileIdle`), `BroadcastReceiver` (`BOOT_COMPLETED` 복구) |
| **App Widget** | Android AppWidgetProvider + Jetpack Glance `1.1.1` |
| **Serialization / Image** | Gson `2.11.0` (JSON 백업/복원), Coil Compose `2.7.0` |
| **Build & Test** | Android Gradle Plugin `8.8.2`, Gradle `8.14.6`, JUnit 4, `kotlinx-coroutines-test` |

### 프로젝트 구조
```text
oadan/
├── app/src/main/java/kr/co/oadan/
│   ├── MainActivity.kt                  # 테마 적용, 계층형 BackHandler, 탭/서브화면 라우팅
│   ├── OadanApplication.kt              # Room DB 및 Repository 의존성 초기화
│   ├── data/
│   │   ├── local/                       # OadanDatabase, DAO 5종 (Fast, Water, Condition, Meal, Recipe)
│   │   ├── model/                       # Room Entity & 알림 모델 (FastSession, WaterLog, ConditionLog 등)
│   │   └── repository/                  # Fasting, Water, Condition, Meal, Notification, Backup, Preferences
│   ├── domain/                          # 순수 비즈니스 로직 (FastTimerEngine, MetabolicStage, BodyCompositionEstimator 등)
│   ├── service/                         # FastingNotificationManager, AlarmReceiver, ActionReceiver, BootReceiver
│   ├── widget/                          # FastingAppWidgetProvider (2×2 / 4×2 홈 위젯)
│   └── ui/
│       ├── OadanViewModel.kt            # 앱 전역 StateFlow 및 유즈케이스 오케스트레이션
│       ├── components/                  # OasisTimer, HealthyBodyIllustration, FastingTimeEditDialog, ReportEditDialogs 등
│       ├── screens/                     # Home, PlanSelect, BreakFast, Record, Report, NotificationList, MySettings 등 12개 화면
│       └── theme/                       # Oasis Sand Light & Night Oasis Dark ColorScheme, Typography(tnum)
├── app/src/test/java/kr/co/oadan/       # JUnit 단위/통합 테스트 스위트 (5개 테스트 클래스)
├── docs/                                # 기획서(v1.5), 디자인가이드(v1.5), 테스트계획서, 결과보고서, 스크린샷
└── code_artifact.md                     # 초기 요구사항 명세서 (SRS)
```

---

## ⚙️ 빌드 및 실행 방법

### 사전 요구사항
- **JDK**: Java 21 (OpenJDK 21)
- **Android SDK**: `compileSdk 35` / `minSdk 26` / `targetSdk 35`
- **Gradle**: `8.14+`

### 명령어
```bash
# 1. 저장소 클론
git clone https://github.com/yunchanglee/oadan.git
cd oadan

# 2. 단위 및 통합 테스트 실행
gradle testDebugUnitTest

# 3. 정적 분석 (Android Lint) 실행
gradle lintDebug

# 4. Debug APK 빌드
gradle assembleDebug

# 5. 서명된 Release APK 빌드 (v2 서명 포함)
gradle assembleRelease
# 산출물: app/build/outputs/apk/release/app-release.apk
```

---

## 📚 프로젝트 문서

| 문서 | 버전 | 설명 |
| :--- | :---: | :--- |
| [01_OADAN_기획문서.md](docs/01_OADAN_기획문서.md) | **v1.5** | 서비스 비전, 기능 명세(`FR-01~07`, `OA-01~15`), 화면 목록(`SC-00~52`), 사용자 플로우 |
| [02_OADAN_디자인가이드.md](docs/02_OADAN_디자인가이드.md) | **v1.5** | 오아시스 컬러 시스템(라이트/다크), 타이포그래피, 위젯·알림·리포트 컴포넌트 디자인 토큰 |
| [03_OADAN_테스트계획서.md](docs/03_OADAN_테스트계획서.md) | **v1.0** | 기능·비기능(Doze/타임존/오프라인/보안) 마스터 테스트 전략 및 디바이스 매트릭스 |
| [04_OADAN_테스트결과보고서.md](docs/04_OADAN_테스트결과보고서.md) | **v1.0** | 자동화 테스트 스위트 100% 통과 결과 및 결함 11건 조치 리포트 |
| [code_artifact.md](code_artifact.md) | **SRS** | 간헐적 단식 앱 초기 요구사항 명세서 |

---

## 📝 주요 개발 이력 (Changelog)

- **v1.5 (2026-11-12)**: 리포트 캘린더 단식 기록 수정·소급 추가·삭제 및 수분·체중/컨디션 현장 수정 모달(`OA-15`) 구현
- **v1.4 (2026-11-11)**: 알림 센터(`NotificationListScreen`) 신설, 홈 헤더 `플랜 변경 ▾` 칩 분리(`OA-14`), `공복 마치기` 버튼 선셋 코랄 솔리드 컬러 적용
- **v1.3 (2026-11-10)**: 단식 시간 수정 다이얼로그 리스트·프리셋 선택 전면 개편(`OA-13`), 4×2 위젯 액션 행 분리 최적화
- **v1.2 (2026-11-10)**: 웰니스 인체 실루엣 대기 그래픽(`OA-12`), 라이트/다크/시스템 테마 시스템(`OA-10`), 계층형 Back 내비게이션(`OA-11`), Release APK v2 서명 체계 구축
- **v1.1 (2026-11-10)**: 체성분 자동 추정(`OA-08`), 지능형 공복 응원·초과 달성 알림(`OA-07`), 홈 화면 위젯 2종 및 원클릭 핀 가이드(`OA-09`) 추가
- **v1.0 (2026-11-10)**: 오아시스 타이머, 5단계 대사 가이드, 오가닉 보식 추천·기록·오가닉 스코어, `#오아단인증` 카드, 로컬 백업·복원 MVP 구현
