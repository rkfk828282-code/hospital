# 물리치료 해부학 공부 앱

빌드 없이 바로 열리는 정적 웹앱입니다 (`index.html` + `cards.js` + `img/`).

## 파일 구조

| 파일 | 내용 |
|---|---|
| `index.html` | 화면·디자인·동작 전체 |
| `cards.js` | 학습 카드 데이터 (한 줄 = 카드 한 장) |
| `img/` | 카드 그림 |
| `_headers` | Cloudflare Pages 캐시 설정 |

## Cloudflare Pages 배포

1. Cloudflare 대시보드 → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 이 저장소(`hospital`) 선택
3. 설정
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: 비워 두기
   - Build output directory: `/`
4. **Save and Deploy**

이후 `main`에 머지될 때마다 자동으로 다시 배포됩니다.
다른 브랜치나 PR은 미리보기 주소가 따로 만들어집니다.

## 수정 → 머지 흐름

1. 작업 브랜치에서 수정 후 push
2. GitHub에서 `main`으로 Pull Request 생성 (Cloudflare가 PR마다 미리보기 주소를 달아 줌)
3. 미리보기 확인 후 **Merge** → 실제 사이트에 반영

## 카드 추가하기

`cards.js`의 `CARD_ROWS`에 한 줄을 추가합니다.

```js
['용어', '영어 이름', '분류', '뜻', '핵심 포인트', '예시·추가 설명', '단원', 쪽번호, '이미지파일이름'],
```

이미지는 `img/이미지파일이름.jpg`로 넣습니다.
