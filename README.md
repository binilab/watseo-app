# 왔어

집에 도착하면 QR을 찍어서 가족이나 친구에게 알려주는 귀가 확인 앱입니다. 실시간 위치나 이동 경로는 공유하지 않고, 도착했는지만 알려줍니다.

<p align="center">
  <img width="220" alt="홈 화면" src="./docs/readme/04-home.png" />
  <img width="220" alt="귀가 중 화면" src="./docs/readme/09-active-trip.png" />
  <img width="220" alt="QR 도착 확인 화면" src="./docs/readme/10-qr-arrival.png" />
</p>

## 사용 방법

1. 초대 코드로 알림을 받을 사람과 연결합니다.
2. 집이나 학교 같은 장소를 등록하고, 나온 QR을 그 장소에 붙여 둡니다.
3. 출발할 때 장소, 알릴 사람, 예상 도착 시간을 고릅니다.
4. 도착해서 QR을 찍으면 연결된 사람에게 도착했다고 표시됩니다.

늦을 것 같으면 시간을 늘릴 수 있고, 도움 요청도 보낼 수 있습니다. 카메라를 못 쓰면 코드를 직접 입력해도 됩니다. 나머지 화면은 [여기](docs/readme)에서 볼 수 있습니다.

## 아직 안 된 것

지금은 앱을 열어야 상태가 보입니다. 푸시 알림은 `feature/final-release-flow` 브랜치에서 만들고 있고 main에는 아직 없습니다. 안드로이드 폰에서 테스트했고 스토어에는 올리지 않았습니다.

## 실행

Expo(React Native)와 TypeScript로 만들었고 로그인과 DB는 Supabase를 씁니다. 카메라를 쓰기 때문에 Expo Go가 아니라 개발 빌드로 실행해야 합니다.

```bash
npm install
cp .env.example .env      # Supabase URL과 anon key 입력
npx expo run:ios          # 실제 폰은 --device
npx expo start --dev-client -c
```

DB 구조는 `supabase/migrations/`에 있습니다.

`google-services.json`은 안드로이드 빌드에 들어가는 Firebase 설정 파일입니다. 안에 있는 API 키는 앱에 그대로 들어가는 값이라 비밀 키가 아니고, 쓸 수 있는 API도 제한해 뒀습니다. 서버용 키는 저장소에 없습니다.
