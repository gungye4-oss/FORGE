# FORGE v8.8 — Performance Rank & Upgraded Coach (PWA)

바로 정적 호스팅(GitHub Pages, Netlify, Vercel, Cloudflare Pages 등)에 업로드해 사용할 수 있는 **FORGE v8.8 PWA 패키지**입니다.

## 포함된 파일
- `index.html` — FORGE v8.8 메인 앱 (원본 코드 그대로 보존)
- `manifest.json` — 웹 앱 매니페스트 (`standalone` 모드, 테마 컬러 `#0B0F14`)
- `sw.js` — 오프라인 지원 및 캐시 자동 업데이트용 Service Worker
- `icon.svg` — 앱 설치 시 표시되는 벡터 아이콘 (`manifest.json`에 연결됨)
- `README.md` — 배포 및 사용 가이드

## 빠른 배포 방법

### 1. GitHub Pages
1. 압축을 푼 파일들(`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`)을 저장소 루트에 업로드합니다.
2. 저장소 **Settings → Pages → Build and deployment**에서 Branch를 `main` / `/ (root)`로 설정하고 저장합니다.
3. 발급된 `https://<아이디>.github.io/<저장소명>/` 주소로 접속합니다.

### 2. Netlify / Cloudflare Pages / Vercel
- 압축을 푼 폴더를 그대로 드래그 앤 드롭(Netlify Drop 등)하거나 저장소를 연결해 배포하면 별도 빌드 과정 없이 즉시 실행됩니다.

## 모바일 홈 화면에 앱으로 설치하기
- **Android (Chrome)**: 배포 주소 접속 → 우측 상단 메뉴(`⋮`) → **홈 화면에 추가** 또는 **앱 설치**
- **iOS (Safari)**: 배포 주소 접속 → 하단 **공유 버튼** → **홈 화면에 추가**

## 참고 사항
- Service Worker(`sw.js`)는 `https://` 환경(또는 `localhost`)에서만 동작합니다.
- 모든 운동 기록, 루틴, 체중 데이터는 브라우저의 `localStorage`에 저장됩니다. 기기 변경이나 브라우저 데이터 삭제 전에는 앱 내 **더보기 → 백업 내보내기**로 JSON 파일을 저장하세요.
- 추후 앱을 업데이트할 때는 `sw.js` 상단의 `CACHE_NAME` 버전(예: `forge-v8.8-cache-v2`)을 변경하면 사용자 기기 캐시가 자동으로 갱신됩니다.
