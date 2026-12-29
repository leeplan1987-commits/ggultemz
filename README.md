# 꿀템즈 (@ggul_temz) 링크 모음

인스타그램 `@ggul_temz` 프로필에 거는 링크 페이지.
**공개 주소: https://leeplan1987-commits.github.io/ggultemz/**

- 모바일 미리보기: https://leeplan1987-commits.github.io/ggultemz/preview.html
- 전체 한 장 보기: https://leeplan1987-commits.github.io/ggultemz/preview.html?full=1

## 새 릴스 추가하는 법

1. 상품 사진을 `assets/` 에 넣는다 (예: `assets/ep2-comet-mop.png`).
2. `items.json` 의 `items` 배열 맨 앞에 한 덩어리 추가한다.

```json
{
  "num": 2,
  "id": "EP.2",
  "name": "상품 이름 그대로",
  "summary": "릴스 훅 한 줄 (공감 + 핵심)",
  "price": "6,460원",
  "reviews": "2,639",
  "rating": "5.0",
  "shipping": "로켓배송",
  "image": "assets/ep2-comet-mop.png",
  "link": "https://link.coupang.com/a/...",
  "tags": ["주방정리", "청소"]
}
```

3. 커밋하고 push 하면 1~2분 뒤 사이트에 반영된다.

```bash
cd work/sidehustle/affiliate/ggultemz-site
git add . && git commit -m "Add EP.2" && git push
```

### 묶음 회차(한 편에 3종) 추가하는 법

`items.json` 항목에 `products` 배열을 넣으면 카드에 상품별 버튼이 나온다(묶음 회차 전용). `link`에는 첫 상품 링크를 백업으로 둔다. 카드 이미지는 커버에서 1:1로 잘라 `assets/`에 넣는다.

```json
{
  "num": 24,
  "id": "EP.24",
  "name": "한파 아기 외출 3종 - ...",
  "summary": "...",
  "image": "assets/ep24-winter-outing-top3.jpg",
  "link": "https://link.coupang.com/a/...",
  "products": [
    {"short": "유모차 핸드머프", "name": "상품 이름 그대로", "price": "22,910원", "meta": "리뷰 660개대 · 로켓배송", "link": "https://link.coupang.com/a/..."}
  ],
  "tags": ["출산준비물", "육아꿀템"]
}
```

## 규칙

- 링크는 쿠팡 파트너스 단축 링크(`https://link.coupang.com/a/...`)만. 원본 상품 URL 금지.
- 가격·리뷰 수는 게시 직전 상품 페이지에서 확인한 값.
- 검색은 `EP.2`, `ep2`, `2화`, 상품명 일부, 태그로 걸린다.
- 하단 공정위 문구는 지우지 않는다.
