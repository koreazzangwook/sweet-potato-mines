# 고구마 밭 두더지 피하기 — Microsoft Store용 PWA 패키지

## 1단계. 무료 웹 주소(GitHub Pages) 만들기
1. https://github.com 로그인 후 새 저장소(Repository) 생성 (이름 예: `sweet-potato-mines`, **Public** 선택)
2. 이 폴더 안의 파일 전부(`index.html`, `manifest.json`, `sw.js`, `icons/` 폴더)를 업로드 (**Add file → Upload files → Commit changes**)
3. 저장소 상단 **Settings → Pages → Build and deployment → Branch**에서 `main` 선택 후 **Save**
4. 1~2분 뒤 상단에 무료 `https://아이디.github.io/sweet-potato-mines/` 주소가 생깁니다!

## 2단계. Partner Center에서 앱 이름 예약
1. https://partner.microsoft.com/dashboard 접속
2. **Apps and games → New product → MSIX or PWA app**
3. 이름 예약: `고구마 밭 두더지 피하기`
4. **Product management → Product Identity**에서 아래 3가지를 복사해 두세요:
   - `Package ID` (Name)
   - `Publisher ID` (CN=...)
   - `Publisher display name` (`김용욱`)

## 3단계. PWA 패키지(.msixbundle) 받기
1. https://www.pwabuilder.com 접속 → 1단계의 `https://...` 주소 입력
2. **Package for stores → Windows → Generate Package**에 2단계에서 복사한 3가지 값 입력 후 다운로드!
3. 받은 `.msixbundle` 파일을 Partner Center 제출 화면의 **Packages**에 업로드!

## 4단계. 제출 정보 & 연령별 등급(IARC)
- 가격: 무료
- 연령별 등급: IARC 설문 작성 → 전체이용가
- Store 목록: 로고·스크린샷 등록 후 **인증 제출**!
- 출시되면 게임물관리위원회(https://www.grac.or.kr) **`자체등급분류 게임물 조회`**에서 등급분류번호 확인 → 토스 앱인토스 3단계에 입력하면 끝!
