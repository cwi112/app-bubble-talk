<img src="assets/icon/icon.png" width="88" align="right" alt="버블톡 아이콘"/>

# 버블톡

GetX로 만든 1:1 채팅 앱입니다. 지금은 서버 없이 예시 데이터로 동작합니다.

## 주요 기능

- 친구 목록과 프로필, 1:1 채팅 시작
- 채팅 목록: 최근 대화 순 정렬, 안 읽은 수 표시
- 채팅방: 읽음 표시, 입력 중 표시, 상대 자동 답장
- 다른 화면을 보고 있을 때 답장 알림, 누르면 그 채팅방으로 이동

## 사용 기술

Flutter, GetX, [getx-starter-kit](https://github.com/cwi112/getx-starter-kit), flutter_local_notifications

## 구조

```
화면(View) → Controller → ChatRepository
                          ├─ MockChatRepository      지금
                          └─ FirebaseChatRepository  예정
```

화면은 `ChatRepository`만 알기 때문에, 서버를 붙일 때 저장소 구현만 바꾸면 됩니다.

## 실행

```bash
fvm flutter pub get
fvm flutter run
```

설계와 테스트, 아이콘 만들기는 [개발 기록](docs/DEVELOPMENT.md)에 있습니다.
