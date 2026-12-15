# 쌈빡해유 Android 앱 프로젝트

현재 공개 웹 앱을 Android WebView 앱으로 실행하는 프로젝트입니다.
기존 웹 앱을 새로 작성하거나 Supabase 데이터 구조를 변경하지 않습니다.

- 앱 표시 이름: 쌈빡해유
- 앱 ID: `com.ssambbakhayu.app`
- 시작 주소: `https://0810yis-bit.github.io/ssambbakhayu/`
- Android 최소 버전: Android 6.0 (API 23)
- 사진 선택: 갤러리 다중 선택 및 카메라 촬영 인텐트
- 백업 복원: 파일 선택기에서 JSON 선택 지원

## APK 빌드

1. PC에 Android Studio 최신 안정판을 설치합니다.
2. Android Studio에서 `Open`을 누르고 이 폴더를 선택합니다.
3. Android Studio가 Gradle 및 Android SDK 설치를 요청하면 안내대로 설치합니다.
4. 상단 메뉴 `Build > Build Bundle(s) / APK(s) > Build APK(s)`를 선택합니다.
5. 빌드가 끝나면 `app/build/outputs/apk/debug/app-debug.apk`가 생성됩니다.
6. APK를 갤럭시로 옮겨 설치합니다. 처음 설치할 때 Android에서 이 출처의 앱 설치를 허용해야 할 수 있습니다.

## 중요한 데이터 안내

- 앱은 기존 GitHub Pages 웹 앱을 불러옵니다. 앱을 실행할 때 인터넷 연결이 필요합니다.
- 기존 Supabase 계정으로 앱 안에서 로그인해야 클라우드에 저장된 고객/예약/매출 데이터가 동기화됩니다.
- Android 앱의 WebView 저장공간은 Chrome과 별개입니다. Chrome에만 남아 있고 Supabase에 동기화되지 않은 기기 전용 데이터는 자동으로 옮겨지지 않습니다. APK 설치 전 웹 앱에서 클라우드 동기화가 완료됐는지 확인하고, 별도 백업도 보관하세요.
- 이 프로젝트는 기본 디버그 APK를 생성합니다. 개인용 설치에 쓸 수 있지만, 배포용 서명키를 이용한 릴리스 APK와 자동 업데이트 체계는 별도 설정이 필요합니다.
- 웹 앱의 최신 변경 사항은 공개 웹 주소에 반영되면 앱에도 그대로 표시됩니다.
