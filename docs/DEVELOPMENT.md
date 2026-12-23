# 버블톡 개발 기록

README에서 줄인 자세한 설명입니다.

## 아키텍처

[getx_starter_kit](https://github.com/cwi112/getx-starter-kit)의 `BaseView` / `BaseController` / `BaseBinding` / `PageState` 구조를 사용합니다.

```
View (BaseView) ──Obx──▶ Controller (BaseController) ──▶ ChatRepository (추상)
                                                          ├─ MockChatRepository  ← 현재
                                                          └─ FirebaseChatRepository ← 예정
```

- **Repository 인터페이스**: 화면은 `ChatRepository`만 알고, 실제 구현은 `AppBinding`에서 주입합니다. Firebase로 바꿀 때는 구현 클래스를 새로 만들고 그 한 줄만 바꾸면 됩니다.
- **알림도 인터페이스로 분리**: `NotificationService` 뒤에 `flutter_local_notifications` 구현을 두었습니다. 앱 전역 서비스 `ChatNotifier`가 "지금 보고 있는 채팅방"과 앱 상태(포그라운드/백그라운드)를 보고 알림을 띄울지 결정합니다. 나중에 FCM을 붙여도 화면 코드는 그대로입니다.
- **Stream 기반 실시간 갱신**: 채팅방 목록, 메시지, 입력 중 상태를 `Stream`으로 제공합니다. Firestore의 `snapshots()`와 같은 형태라 교체가 쉽습니다.
- **View는 자기 Controller에만 의존**: 다른 화면 Controller를 `Get.find()`로 빌려 쓰지 않습니다(예: 하단 탭 배지는 `HomeController`가 Repository를 구독해 계산). 입력창 같은 하위 위젯은 Controller 대신 필요한 값과 콜백만 받아 재사용할 수 있게 했습니다.
- **화면용 데이터 미리 계산**: `ChatItemBuilder`가 메시지 목록을 날짜 구분선과 말풍선 묶음(프로필·시간 표시 여부)으로 바꿉니다. 위젯은 그리기만 합니다.
- **테스트하기 쉬운 목업**: 현재 시각, 지연 시간, 난수를 주입받아서 테스트에서 시간과 답장을 제어합니다.

```
lib/
├── main.dart                     # 앱 시작, AppBinding(Repository · 알림 주입)
├── app/
│   ├── routes/                   # Routes, AppPages
│   ├── theme/                    # 색상, ThemeData
│   ├── utils/chat_time.dart      # "오후 3:12", "어제", 날짜 구분선 문구
│   ├── services/                 # NotificationService(인터페이스), LocalNotificationService, ChatNotifier
│   └── widgets/                  # UserAvatar, UnreadBadge
├── data/
│   ├── models/                   # ChatUser, ChatRoom, Message
│   ├── repositories/             # ChatRepository (인터페이스)
│   └── mock/                     # MockChatRepository, MockReplyBot, MockData
└── presentation/
    ├── home/                     # 하단 탭(친구 / 채팅)
    ├── friends/                  # 친구 탭 + 프로필 시트
    ├── chat_list/                # 채팅 목록 탭
    └── chat_room/                # 채팅방, ChatItemBuilder, 말풍선 · 입력 중 · 입력창 위젯

tool/                             # 개발 도구 (앱 아이콘 생성, 화면 스크린샷)
```

## 테스트

```bash
fvm flutter test   # 16개
```

| 대상 | 검증 내용 |
| --- | --- |
| `ChatTime` | 오전/오후 표기, 오늘·어제·올해·이전 해 구분, 요일 |
| `ChatItemBuilder` | 날짜 구분선, 같은 사람이 이어 보낸 메시지 묶음(프로필 · 시간 표시 위치) |
| `MockReplyBot` | 키워드 답장, 친구별 기본 답장 |
| `MockChatRepository` | 정렬·안 읽은 수, 읽음 처리, 전송 → 읽음 → 입력 중 → 답장 순서, 빈 메시지 무시, 방 중복 생성 방지 |
| 화면 흐름 | 친구 → 1:1 채팅 → 전송 → 읽음·입력 중 → 답장 / 채팅 목록 배지가 방에 들어가면 사라짐 |
| 알림 | 방을 나온 뒤 답장 → 알림 → 누르면 그 방 열림 / 그 방을 보고 있으면 알림 없음 / 백그라운드면 알림 / 다른 방을 보다가 알림을 누르면 방 전환 |

## 실행

```bash
fvm flutter pub get
fvm flutter run
```

- Flutter 버전은 `.fvmrc`로 `stable`에 고정되어 있습니다.
- Android 빌드 기준: Gradle 9.5, AGP 9.3, Kotlin 2.4, Java 17, compileSdk 37 (flutter_local_notifications 요구), core library desugaring 사용
- 알림 확인 방법: 채팅방에서 메시지를 보내고 바로 뒤로 가거나 홈 버튼을 누르면 1~2초 뒤 알림이 옵니다. 처음 실행할 때 알림 권한을 허용해 주세요.

## 앱 아이콘

<img src="../assets/icon/icon.png" width="96" alt="버블톡 아이콘">

하늘색 배경 위에 비눗방울처럼 반투명하고 테두리가 빛나는 말풍선, 그 안의 "입력 중" 점 세 개, 위로 떠오르는 작은 방울로 "버블 + 채팅"을 표현했습니다. 이미지 파일 대신 코드(`tool/generate_app_icon_test.dart`)로 그려서, 색을 바꾸면 바로 다시 만들 수 있습니다.

```bash
fvm flutter test tool/generate_app_icon_test.dart   # assets/icon/*.png 생성
fvm dart run flutter_launcher_icons                 # Android(적응형 포함) · iOS 아이콘 적용
```

- 알림 표시줄 아이콘은 Android 규칙에 맞춰 같은 말풍선 모양의 흰색 실루엣 벡터(`res/drawable/ic_notification.xml`)를 따로 둡니다.
- `flutter_launcher_icons` 0.14.4는 iOS 프로젝트 파일의 엉뚱한 설정(`ASSETCATALOG_COMPILER_GENERATE_SWIFT_ASSET_SYMBOL_EXTENSIONS`)을 바꿉니다. 아이콘을 다시 만든 뒤 `git checkout -- ios/Runner.xcodeproj/project.pbxproj`로 되돌려 주세요.

## 화면 스크린샷 (디자인 확인용)

```bash
fvm flutter test tool/screenshots_test.dart   # 친구 · 프로필 · 채팅 목록 · 채팅방 → build/screenshots/
```

테스트 렌더러에 맑은 고딕과 Material 아이콘 폰트를 불러와 주요 화면을 PNG로 저장합니다. 에뮬레이터 없이 디자인 변경을 빠르게 확인할 때 씁니다. (Windows 전용, 이모지와 앱바 제목은 실제 기기와 다르게 보일 수 있음)
