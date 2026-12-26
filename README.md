# (사)한국디지털광고협회 디지털 콘텐츠 허브

GitHub Pages 공개 정적 사이트입니다.

- 허브: https://mktshin-commits.github.io/koda-apps/
- KODA 26년사: https://mktshin-commits.github.io/koda-apps/koda-26-history/
- 조직개편 동향 레이더: https://mktshin-commits.github.io/koda-apps/org-restructure-radar/
- 디지털광고산업 현황판: https://mktshin-commits.github.io/koda-apps/koda-dashboard/

## 구조

```text
index.html                    콘텐츠 허브
koda-26-history/index.html    (사)한국디지털광고협회 KODA 26년사
org-restructure-radar/index.html  조직개편 동향 레이더
koda-dashboard/index.html     디지털광고산업 현황판
404.html                      잘못된 주소 접속 시 허브로 안내
.nojekyll                     Jekyll 처리 생략
```

## 업데이트 방법

1. 원본 미니앱 파일(`work/koda-history-app/index.html` 등)을 고친다.
2. 같은 내용을 이 저장소의 해당 폴더 `index.html`로 복사한다.
   - 웹 배포본에서는 피클 전용 `prompt:` 링크를 뺀다.
   - 저장해 둔 ★·즐겨찾기 값이 앱끼리 겹치지 않도록 `localStorage` 키 접두사는 앱별로 둔다(`koda26_star_`, `radar_star_`, `fav_`).
3. `main` 브랜치에 커밋·푸시하면 30~90초 뒤 GitHub Pages에 반영된다.
