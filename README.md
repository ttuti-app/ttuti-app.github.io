# 뚜티 웹 프로필 준비 파일

아직 웹사이트에 게시하지 않은 정적 페이지 초안입니다. `profile.html?u=아이디`는 공개 설정(`search_public = true`)된 프로필만 읽습니다. 개인정보 처리방침은 법률 문구를 만들지 않고 `검토 중` 상태로 두었습니다.

## 게시 전에 정할 값

- GitHub Pages에 사용할 공개 저장소와 웹 주소
- 앱의 `AppLinks.publicProfileBaseURL` 값 (예: 실제 게시한 `profile.html` 주소)
- 개인정보 처리방침의 실제 내용과 공개 주소
- 섭외 문의를 앱으로 여는 실제 앱 링크

이 웹 페이지에는 데이터베이스 비밀번호나 `service_role` 키가 없습니다. Supabase의 브라우저 공개용 publishable 키만 사용합니다. 이 키는 공개 코드로 취급되며, 자료 접근은 데이터베이스의 RLS 정책이 막아야 합니다.

## GitHub Pages 게시 순서

1. 먼저 `public_profiles` 표와 읽기 보호 규칙을 검토하고 적용합니다. 서버에 `search_public = true`인 시험용 공개 프로필이 없으면 페이지는 프로필을 표시하지 않습니다.
2. GitHub에서 저장소의 **Settings → Pages**를 엽니다.
3. 게시할 브랜치와 폴더를 선택합니다. 현재 Pages가 루트 폴더 배포를 지원하도록 `web/` 폴더를 배포 원본으로 직접 고를 수 없다면, Pages용 분기나 워크플로를 별도로 검토하세요. 이번 초안에는 워크플로나 외부 라이브러리를 추가하지 않았습니다.
4. 게시 주소가 생긴 뒤 `profile.html?u=아이디`와 `privacy.html`을 테스트합니다.
5. 앱 링크 주소를 정한 뒤에만 `AppLinks.publicProfileBaseURL`을 채웁니다. 주소를 정하기 전에는 앱의 링크 복사 버튼이 보이지 않습니다.

페이지는 외부 라이브러리·분석·추적 스크립트를 불러오지 않습니다.

## 팀 초대 링크 게시

`join.html`은 초대 코드를 화면에 보여 주고 `ttuti://join?code=...`로 앱을 열어 봅니다. 이 페이지는 서버를 호출하거나 개인정보를 저장하지 않습니다. 앱 설치 주소는 `join.html`의 `appInstallURL` 값이 비어 있어 지금은 “준비 중”으로 표시됩니다.

1. 공개 GitHub 저장소 `ttuti-app.github.io`를 만든 뒤 이 `web/` 폴더 안의 파일과 `assets/` 폴더를 저장소 맨 위에 올립니다. 비밀 값은 없습니다.
2. 저장소의 **Settings → Pages**에서 게시를 켭니다.
3. 게시 후 `https://ttuti-app.github.io/join?c=ABCD1234`를 열어 초대 화면을 확인합니다.
4. `https://ttuti-app.github.io/.well-known/apple-app-site-association`를 열어 JSON 내용이 보이는지 확인합니다. 이 주소가 열리지 않으면 iPhone이 앱 링크를 연결하지 못할 수 있습니다.

이 작업은 파일만 준비합니다. 공개 저장소 생성이나 웹 게시, 도메인 연결은 사용자가 직접 진행합니다.
