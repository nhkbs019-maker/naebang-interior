# 내방 앱 출시 체크리스트 — App Store · Google Play

앱 이름: **내방:나도방이생겼다인테리어시뮬레이션**
출시 방식: **서버 없는 가벼운 출시(선택안 1)** — 백엔드 서버 없음, 다른 사람과 공유하는 피드 없음, 기기 저장 + PNG 이미지 저장·공유만. 서버 비용 0원.
작성 기준일: 2026-12-27

---

## (a) 이미 준비된 것 (이 폴더 안에 있음)

| 파일 | 무엇인가 |
|---|---|
| `www/index.html` | 출시용 독립 버전 앱 화면. 2.5D 방 꾸미기, 확대·이동(최대 300%), 5cm 자석↔1cm 미세 이동, 360° 3D 집들이, 색깔·스타일, 방·문·창문 설정, 첫 진입 닉네임 모달을 모두 유지. `자랑` 탭은 **`앨범`(내 방 기록 · 이 기기에만 저장)** 으로 바꿨고, 다른 사람들의 방을 보는 공개 피드·좋아요 기능과 문구를 모두 없앴음. 앱 내장 예시 배치 2개는 "예시 배치"로 표시. PNG 하단 문구는 `내방:나도방이생겼다인테리어시뮬레이션`으로 교체. 이미지 저장·공유는 Capacitor 파일 저장+공유 시트 → 브라우저 공유 → 다운로드 순으로 자동 시도 |
| `assets/app-icon-1024.png` | 앱 아이콘 1024×1024 RGB PNG (알파 없음, Apple 요건 충족). 따뜻한 테라코타·크림·우드 톤의 2.5D 미니어처 방(소파·러그·화분) |
| `assets/app-icon-512-play.png` | Google Play 등록용 512×512 아이콘 |
| `package.json` | Capacitor 6 프로젝트 설정 (capacitor core/cli/ios/android 6.2.4, share/filesystem 6.0.4) |
| `capacitor.config.json` | 앱 ID `com.naebang.interior`(제안값), 앱 이름, `webDir: www` |
| `codemagic.yaml` | Codemagic 클라우드 빌드 워크플로 2개(iOS `.ipa` / Android `.aab`). 맥 없이 빌드 가능 |
| `privacy-policy.html` | 개인정보 처리방침 (호스팅용 웹페이지, 모바일·다크모드 대응, 문의 이메일 `hanguk1111111@gmail.com`, 시행일 2026-12-27) |
| `privacy-policy.md` | 같은 내용의 마크다운 원본 |
| `store-listing-ko.md` | 양쪽 스토어에 그대로 붙여넣을 한국어 문구 전부(이름·부제·설명·키워드·카테고리·연령 등급·데이터 보안·마이그레이션 체크) |

> 확인 결과: 출시 번들(`www/index.html`, 개인정보 처리방침, 스토어 문구, 설정 파일) 안에 이름·개인 이메일·전화번호 등 개인 정보는 하나도 들어 있지 않습니다. 개인정보 처리방침·스토어 문구·이 안내 문서에는 공개 문의 이메일 `hanguk1111111@gmail.com`만 들어 있습니다.

---

## (b) 직접 해야 할 일 — 순서대로

### 0. 이미 끝난 것
- [x] **Apple Developer Program `계약 검토`(사용권 계약 업데이트) 동의 완료** — 2026-12-27 완료. 멤버십은 2027-07-15까지라 애플 연회비는 새로 낼 필요 없음
- [x] 공개 문의 이메일 확정: `hanguk1111111@gmail.com` (개인정보 처리방침·스토어 문구에 반영됨)
- [x] 앱 이름 확정: `내방:나도방이생겼다인테리어시뮬레이션` (19자, 양쪽 30자 이내)

### 1. 최종 결정 두 가지만 확인
- [ ] **앱 ID(번들 ID) 확정**: 지금은 `com.naebang.interior`로 적혀 있음. 첫 업로드 후에는 바꿀 수 없으니 마음에 들면 그대로 두고, 바꾸려면 `capacitor.config.json`의 `appId`와 `codemagic.yaml`의 `bundle_identifier` 두 곳만 바꾸면 됨
- [ ] **개인정보 처리방침 주소 만들기** (아래 2번)

### 2. 개인정보 처리방침 공개 주소 만들기 (무료, 약 10분)
App Store Connect와 Google Play Console 모두 **개인정보 처리방침 URL**을 꼭 요구합니다.
- [ ] GitHub에 새 저장소(repository) 만들기 — 예: `naebang-app` (공개 Public)
- [ ] 이 폴더(`app-release/my-room/`)의 내용물을 저장소 루트에 그대로 올리기
  (`www/`, `assets/`, `package.json`, `capacitor.config.json`, `codemagic.yaml`, `privacy-policy.html`, `privacy-policy.md`, `store-listing-ko.md`, `README-release-steps.md`)
- [ ] 저장소 **Settings → Pages**에서 Source를 `main` 브랜치 `/ (root)`로 지정 → 몇 분 뒤 주소가 생김
- [ ] 주소 확인: `https://<GitHub아이디>.github.io/naebang-app/privacy-policy.html` 가 열리는지 확인
- [ ] 이 주소를 App Store Connect(앱 정보 → 개인정보 처리방침 URL, 지원 URL)와 Play Console(앱 콘텐츠 → 개인정보처리방침)에 붙여넣기

### 3. 클라우드 빌드 (Codemagic — 맥 없이 빌드)
- [ ] [codemagic.io](https://codemagic.io) 가입 → GitHub 저장소 `naebang-app` 연결
- [ ] **iOS 코드 서명 연동 만들기**: App Store Connect(사용자 및 액세스 → 통합 → App Store Connect API)에서 API 키(역할: 관리자 또는 앱 관리자)를 만들어 Codemagic의 "App Store Connect" 연동에 등록
- [ ] **Android 키스토어(.jks) 준비**: 키스토어를 하나 만들어 Codemagic Team settings → Code signing identities에 `naebang_keystore` 이름으로 올리기. **이 파일과 비밀번호는 평생 보관** (분실하면 같은 앱을 업데이트할 수 없음). 만드는 명령·순서가 필요하면 말씀해 주세요 — 차근차근 안내해 드립니다
- [ ] Codemagic에서 `ios-release` 워크플로 실행 → 아티팩트에서 `.ipa` 받기 (맥이 없으면 App Store Connect 자동 업로드 연동을 켜서 올려도 됨)
- [ ] Codemagic에서 `android-release` 워크플로 실행 → 아티팩트에서 `.aab` 받기
- (선택) Codemagic 무료 요금제는 매달 일정 빌드 시간을 무료로 주고, 넘으면 유료 크레딧이 필요합니다. 빌드 1~2회는 보통 무료 범위 안에서 끝납니다

### 4. App Store Connect 제출 (Apple — 연회비 없음)
- [ ] App Store Connect → **앱 → 새 앱**: 플랫폼 iOS, 이름 `내방:나도방이생겼다인테리어시뮬레이션`, 기본 언어 한국어, 번들 ID `com.naebang.interior`, SKU 아무거나(예: `naebang-001`)
- [ ] **계약·세금 및 은행 업무**에서 무료 앱 계약이 "활성(Active)"인지 확인 (유료 앱 계약·은행 정보는 필요 없음 — 무료 앱이므로)
- [ ] `store-listing-ko.md`의 Apple 항목을 각 칸에 붙여넣기 (이름·부제·프로모션 텍스트·설명·키워드·카테고리·저작권)
- [ ] 스크린샷 올리기: iPhone 6.7인치(1290×2796) 또는 6.9인치(1320×2868) 세로 3~10장 (추천 구성은 `store-listing-ko.md` 3번)
- [ ] **앱 개인정보 보호(App Privacy)**: "데이터 수집 안 함" 선택
- [ ] 연령 등급 설문: 전부 "없음/아니요" → 4+
- [ ] 빌드 선택: Codemagic에서 올라온 빌드(또는 Transporter 앱으로 `.ipa` 업로드)
- [ ] 심사 메모에 "로그인 없음, 서버 없음, 모든 데이터 기기 저장" 한 줄 기재(선택)
- [ ] **심사 제출** → 보통 1~3일

### 5. Google Play Console 제출 (Google — 최초 1회 $25)
- [ ] **Google Play Console 개발자 계정 등록 ($25, 1회성)** — Play Console 가입 → 개발자 이름·주소 확인(신분증·주소 증명, 승인까지 며칠 걸릴 수 있음)
- [ ] 앱 → **새 앱 만들기**: 이름, 기본 언어 한국어, 앱(게임 아님), 무료
- [ ] **앱 콘텐츠** 항목 채우기: 개인정보처리방침 URL(2번에서 만든 주소), 광고 없음, 앱 액세스(제한 없음), 콘텐츠 등급 설문(전부 "아니요" → 전체 이용가), 타깃 연령층(만 13세 이상 권장), **데이터 보안 설문**("수집·공유하는 데이터 없음", 데이터 삭제: "예 — 앱 내 삭제/앱 삭제")
- [ ] **스토어 등록정보**: `store-listing-ko.md`의 Google Play 항목 붙여넣기 (앱 이름·짧은 설명·전체 설명·카테고리 House & Home)
- [ ] 그래픽 올리기: 앱 아이콘 512×512(`assets/app-icon-512-play.png`), **기능 그래픽 1024×500(아직 없음 — 별도 제작 필요)**, 휴대전화 스크린샷 2~8장
- [ ] **내부 테스트 트랙**에 `.aab` 업로드 (먼저 가볍게 검증)
- [ ] **비공개 테스트 요건**: 2023년 11월 이후 만든 **새 개인 개발자 계정**은 프로덕션 출시 전에 테스터 **최소 12명이 14일 연속** 앱을 설치·사용하는 비공개 테스트를 거쳐야 합니다 (계정 유형·정책에 따라 달라질 수 있으니 Play Console 안내를 따르세요). 테스터 이메일 12개를 준비해 비공개 테스트 트랙에 초대하면 됩니다
- [ ] 요건을 채운 뒤 **프로덕션 트랙으로 출시 신청** → 보통 1~7일 내 심사

### 6. 출시 전에 더 준비할 이미지 (직접 캡처)
- [ ] 스크린샷 5장 (위 추천 순서: 2.5D 배치 → 360° 3D → 1cm 미세 이동·확대 → 추천 스타일 → 내 방 앨범)
- [ ] Google Play **기능 그래픽 1024×500 PNG/JPG** (앱 화면 캡처에 제목을 얹어 제작. 필요하면 이미지 제작을 도와드릴 수 있음)

---

## 부록 A. 빌드 없이 먼저 확인하기
- `www/index.html` 파일을 브라우저(크롬/사파리)로 열면 앱 화면을 바로 써 볼 수 있습니다. (PC에서는 세로 화면 모드로 보면 실제 폰과 비슷합니다)
- 브라우저 미리보기에서는 "이미지로 저장·공유"를 누르면 PNG가 **다운로드**되고, 폰 앱(Capacitor 빌드)에서는 **공유 시트**가 열립니다.
- 앱 안 데이터는 브라우저/기기의 로컬 저장소에만 남습니다. 브라우저에서 시험했다면 실제 앱을 처음 켰을 때와 상태가 별개입니다.

## 부록 B. 자주 막히는 곳 / 참고
1. **홈 화면에 앱 이름이 길게 잘려 보임**: 기기 홈 화면 라벨은 길면 `…`로 줄어듭니다. 스토어 이름은 그대로 두고, 홈 화면 라벨만 `내방`처럼 짧게 바꾸고 싶다면 알려 주세요 (`Info.plist`의 `CFBundleDisplayName` / Android `strings.xml`의 `app_name`).
2. **App Store Connect에서 빌드가 안 보임**: 빌드가 올라가고 처리(processing)까지 몇 분~수십 분 걸립니다. 이메일 알림이 오면 다시 확인하세요.
3. **iOS 서명 오류**: Codemagic의 App Store Connect API 키 연동 권한이 "관리자/앱 관리자"인지, `bundle_identifier`가 `capacitor.config.json`의 `appId`와 같은지 확인.
4. **Android keystore 분실 주의**: 한 번 올린 앱의 업로드 키를 잃으면 같은 앱을 업데이트할 수 없습니다. 파일과 비밀번호를 2곳 이상 백업해 두세요. (Google Play 앱 서명을 쓰면 업로드 키만 보관하면 됩니다)
5. **버전 올리기**: 업데이트할 때는 `package.json`의 `"version"`을 올리고, iOS는 Xcode 프로젝트 `MARKETING_VERSION`, Android는 `android/app/build.gradle`의 `versionName`을 같이 바꿉니다. 빌드 번호(빌드 넘버)는 Codemagic이 자동으로 올려 줍니다.
6. **`npm ci` 오류**: 이 폴더에는 아직 `package-lock.json`이 없어서 `codemagic.yaml`은 `npm install`을 씁니다. 처음 빌드가 성공하면 저장소에 생긴 `package-lock.json`을 커밋해 두면 이후 빌드가 빨라집니다.
7. **앱 이름을 바꾸고 싶을 때**: 스토어에 올리기 전에는 바꿀 수 있지만, 올린 뒤에는 앱 이름 변경 신청이 따로 필요합니다. 지금 이름(19자)은 양쪽 제한(30자) 안에 들어갑니다.
8. **iPad 지원**: `codemagic.yaml`의 "iPhone 전용 설정" 단계가 iPad 지원을 꺼서 iPad 스크린샷 요건을 피합니다. iPad도 지원하고 싶으면 그 단계를 지우고 iPad 13인치 스크린샷을 준비하세요.

## 부록 C. 비용 요약 (2026-12-27 기준)
| 항목 | 비용 |
|---|---|
| Apple Developer Program | 이미 활성 (2027-07-15까지) — 추가 0원 |
| Google Play Console | 최초 1회 $25 |
| 서버 | 없음 (서버 없는 오프라인 앱) — 0원 |
| GitHub Pages (개인정보 처리방침 호스팅) | 무료 |
| Codemagic 클라우드 빌드 | 무료 시간 안에서 시작, 초과 시 유료 크레딧 |
