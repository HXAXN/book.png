# ★D:\책장★

반투명 파란 책꽂이에 꽂힌 책등을 고르면, 책이 앞으로 나와 표지·책등·뒤표지·펼침면을 돌려 볼 수 있는 도서 디자인 페이지입니다. 빌드 과정 없이 이 폴더를 그대로 올리면 동작합니다.

## 구성

```
index.html                    페이지, 스타일, 스크립트, 책 데이터 전부
favicon.png                   탭 아이콘 (파란 음표 큐빅)
apple-touch-icon.png          아이폰 홈 화면 아이콘
assets/rack_back.webp         책꽂이 뒤쪽 (책 뒤에 깔림, 그림자 포함)
assets/rack_front.webp        책꽂이 바닥 앞 턱 (책 앞에 겹침)
assets/DOSSaemmul-shelf.woff2 도스샘물 (페이지에 쓰인 글자만 남긴 서브셋)
licenses/                     폰트 라이선스
```

갈무리11은 jsDelivr CDN, 책 표지 글씨(Noto Serif KR)는 Google Fonts에서 불러옵니다.

## GitHub Pages로 올리기

1. 새 저장소를 만들고 이 폴더 안의 파일을 저장소 맨 위에 올립니다. index.html이 저장소 최상단에 있어야 합니다.
2. Settings → Pages에서 Source를 Deploy from a branch, 브랜치를 main, 폴더를 / (root)로 정하고 저장합니다.
3. 몇 분 뒤 `https://<아이디>.github.io/<저장소이름>/` 에서 열립니다.

## 내용 바꾸기

- 책 목록은 index.html 스크립트의 `B`에 있고, 칸마다 어떤 책을 꽂을지는 `GROUPS`에 있습니다. 지금은 전부 샘플입니다.
- 칸 하나에 4권 정도 들어갑니다.
- 글을 바꾸면 새로 쓰인 글자가 도스샘물 서브셋에 없을 수 있어서, 그 글자는 갈무리로 보입니다. 이때는 원본 도스샘물로 서브셋을 다시 만들어야 합니다.

## 폰트 출처

- 글꼴(폰트)로 도스샘물체(leedheo 제작)를 사용하였습니다. 원출처: https://github.com/hurss/fonts (MIT). 웹용으로 글자를 줄인 서브셋이며, 내부 폰트 이름은 InsoSaemmulSub로 바꿨습니다.
- 갈무리11, Lee Minseo. https://github.com/quiple/galmuri (SIL OFL 1.1, CDN 로드)
- Noto Serif KR, Google Fonts (SIL OFL 1.1)
