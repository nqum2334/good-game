# 玄輪 · 현륜 설정 아카이브

게임 「현륜」의 세계관·지역·종족·인물·스토리 설정을 모아 둔 정적 웹사이트입니다. 빌드 도구 없이 `index.html`만 열면 동작합니다.

## 구조
```
index.html        # 페이지 뼈대
css/style.css     # 스타일 (서울한강체 @font-face 포함)
js/data.js        # 데이터(E, STORY, GLOSS_BASE, ART, REFS)
js/app.js         # 라우터 + 화면 구성 + 인트로
js/ost.js         # 음악집 데이터
fonts/            # 서울한강체 L/M/B/EB — 한자 범위(unicode-range)에만 적용
img/              # 원본 콘셉트 아트

```

## 수정 가이드
- 설정 항목 추가·수정: `js/data.js`의 `const E=[...]`
- 스토리: `const STORY`
- 용어집: `GLOSS_BASE` (지명·인물·존재·엔딩은 `E`에서 자동 수집)
- 콘셉트 아트 갤러리: `const ART`
- 레퍼런스: `const REFS` 에 `{cat:'건축 · 공간', src:'img/ref/xxx.jpg', title:'제목', from:'출처'}` 추가
- 결계 이미지: `id:'w-barrier'` 항목에서 `img:null` → 이미지 이름으로 교체

## 배포 (GitHub Pages)
저장소 Settings → Pages → Branch: `main` / `(root)` 선택.

## 참고
- 한글 본문 폰트(Noto Serif KR, Song Myung, East Sea Dokdo)는 Google Fonts에서 불러옵니다.
- 서울한강체 라이선스는 폰트 배포처의 이용 조건을 확인하세요.
