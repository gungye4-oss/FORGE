# FORGE — Performance & Intelligence Edition (PWA)

GitHub Pages로 바로 배포할 수 있는 **FORGE v8.5 PWA 패키지**입니다.

## 포함된 파일
- `index.html` : 앱 본체 (FORGE v8.5 + PWA 메타태그/Service Worker 등록 코드 포함)
- `manifest.json` : 앱 이름, 아이콘, 테마 컬러, standalone 설정
- `sw.js` : 오프라인 캐싱용 Service Worker
- `icons/icon-192.png`, `icons/icon-512.png` : 기존 홈 화면 아이콘 (이번 업데이트에서 변경하지 않음)

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소(예: `forge-workout`)를 생성합니다.
2. 업데이트 파일의 압축을 푼 뒤 `index.html`, `manifest.json`, `sw.js`, `README.md`를 저장소 루트에 덮어씁니다. 기존 `icons/` 폴더는 그대로 유지합니다.
3. 저장소 상단 **Settings → Pages → Build and deployment**로 이동합니다.
4. **Source**를 `Deploy from a branch`, **Branch**를 `main` / `/ (root)`로 선택 후 **Save**를 누릅니다.
5. 잠시 후 표시되는 `https://<아이디>.github.io/<저장소명>/` 주소로 접속합니다.
   - **Android (Chrome):** 메뉴 → **앱 설치** 또는 **홈 화면에 추가**
   - **iPhone (Safari):** 공유 버튼 → **홈 화면에 추가**

## 업데이트 시 참고
`index.html`을 수정한 뒤에는 `sw.js`의 `CACHE_NAME` 버전을 올려야(예: `forge-pwa-v8.5-1`) 기존 기기에 새 버전이 반영됩니다.
