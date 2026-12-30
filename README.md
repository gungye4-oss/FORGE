# FORGE v8.8 — Performance Rank Edition (PWA)

GitHub Pages로 바로 배포할 수 있는 **FORGE v8.8** PWA 패키지입니다.

## 포함된 파일
- `index.html`: 운동 기록, 루틴 에디터, 원판 계산기, 1RM 성장 그래프, 12주 추정 1RM 기반 랭크·부위별 티어 앱
- `manifest.json`: PWA 설치 메타데이터 및 테마 설정
- `sw.js`: 오프라인 캐싱 및 업데이트 관리를 위한 Service Worker
- `README.md`: 배포 및 사용 안내

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소(Repository)를 만듭니다.
2. ZIP 압축을 푼 뒤 `index.html`, `manifest.json`, `sw.js`, `README.md`를 저장소 루트에 업로드합니다.
3. **Settings → Pages**에서 Branch를 `main` (또는 기본 브랜치), 폴더를 `/ (root)`로 선택하고 저장합니다.
4. 배포된 `https://<사용자명>.github.io/<저장소명>/` 주소로 접속한 뒤 브라우저 메뉴에서 **홈 화면에 추가 / 앱 설치**를 선택합니다.

## 랭크 산정 기준 (v8.8)
- **전체 랭크 & RP:** 최근 12주(84일) 최고 추정 1RM을 체중·성별·키 지렛대 보정·슬롯 보정계수와 비교해 산정합니다. (3종목 미만 시 `잠정 랭크` 표시)
- **부위별 티어:** 가슴·등·어깨·하체·팔·코어 모두 최근 12주 수행능력(추정 1RM) 기준으로 통일되어 있습니다.
- **누적 볼륨·세트수·출석:** 레벨(XP), 퀘스트, 업적 배지, 개인 절대평가에 반영됩니다.
