# 물리치료 해부학 공부 앱

빌드 없이 바로 열리는 정적 웹앱입니다. 사이트 파일은 모두 `public/` 폴더에 있습니다.

## 파일 구조

| 파일 | 내용 |
|---|---|
| `public/index.html` | 화면·디자인·동작 전체 |
| `public/muscles.js` | 근육 계통 카드 (기시·정지·신경), 그림은 `public/img/m/*.svg` |
| `public/cards.js` | 학습 카드 데이터 (한 줄 = 카드 한 장) |
| `public/img/` | 카드 그림 |
| `public/_headers` | 캐시 설정 |
| `wrangler.jsonc` | Cloudflare 배포 설정 (`public/`을 정적 사이트로 배포) |

## Cloudflare 배포 (Workers)

Cloudflare의 **Workers 및 Pages**에서 이 저장소를 연결해 두면 됩니다.

- 빌드 명령: 비워 두기
- 배포 명령: `npx wrangler deploy` (기본값)
- 루트 디렉터리: `/`

`wrangler.jsonc`가 `public/` 폴더를 정적 사이트로 올리도록 설정되어 있어서,
`main`에 머지될 때마다 자동으로 다시 배포됩니다.

## 수정 → 머지 흐름

1. 작업 브랜치에서 수정 후 push
2. GitHub에서 `main`으로 Pull Request 생성
3. 미리보기 확인 후 **Merge** → 실제 사이트에 반영

## 카드 추가하기

`public/cards.js`의 `CARD_ROWS`에 한 줄을 추가합니다.

```js
['용어', '영어 이름', '분류', '뜻', '핵심 포인트', '예시·추가 설명', '단원', 쪽번호, '이미지파일이름'],
```

이미지는 `public/img/이미지파일이름.jpg`로 넣습니다.
