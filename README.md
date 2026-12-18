# 젤르헤어 (ZELE HAIR) 공식 원페이지 웹사이트

서울 송파구 문정동 헤어살롱 **젤르헤어(ZELE HAIR)** 공식 원페이지 웹사이트입니다.
GitHub Pages로 배포됩니다: <https://hyeonjin790927-ship-it.github.io/zele-hair/>

## 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 단일 페이지 (HTML + 내장 CSS + 최소 JS, `HairSalon`·`FAQPage`·`WebSite` JSON-LD 포함) |
| `robots.txt` | 전 크롤러 및 AI 크롤러(GPTBot·OAI-SearchBot·ClaudeBot·PerplexityBot 등) 허용 |
| `sitemap.xml` | 사이트맵 (이미지 사이트맵 포함) |
| `assets/` | 로고 마크·파비콘·OG 이미지·매장/시술/디자이너 사진 |

## 매장 정보 (NAP — 모든 채널 공통)

- 상호: **젤르헤어 (ZELE HAIR)**
- 주소: **서울 송파구 송이로36길 62-19 1층** (문정고 후문 · 문정역 2번 출구 도보 8분 584m · 매장 앞 무료 주차)
- 전화: **02-431-1525** (`tel:+8224311525`)
- 영업시간: **월·화·목·금·토 10:00 ~ 20:00 (수·일 휴무)**
- 좌표: `37.484283, 127.126665`
- 경력 표기: **`20년차`**만 사용 (개업 연도 미기재)

## 수정 방법

1. `index.html`의 해당 문구/가격을 고칩니다. (NAP·전화·영업시간은 머리글·본문·푸터·JSON-LD에 모두 들어 있으니 함께 맞춰 주세요.)
2. 이미지를 바꿀 때는 `assets/`에 넣고 `index.html`의 `src`·`alt`·`width`/`height`를 맞춥니다. OG 이미지는 1200×630을 유지합니다.
3. 커밋 후 `main` 브랜치에 푸시하면 GitHub Pages가 자동으로 다시 배포합니다.

```bash
git add -A && git commit -m "사이트 내용 수정" && git push origin main
```

## 공식 채널

- 네이버 예약: <https://naver.me/GhEgFLyt>
- 네이버 플레이스: <https://m.place.naver.com/hairshop/38729463/home>
- 인스타그램: <https://www.instagram.com/zelehair._.official/>
- 유튜브: <https://www.youtube.com/@zelehair>
- 스레드: <https://www.threads.com/@zelehair._.official>
- 카카오톡 채널: <https://pf.kakao.com/_hsCdG>
- 네이버 블로그: <https://blog.naver.com/nomari79>
- 구글 리뷰: <https://g.page/r/CSsCJd5ziJMhECE/review>

## 참고

- 가격은 2026-12-16 기준 네이버 플레이스·네이버 예약 메뉴에서 확인된 값이며, 페이지에도 "2026년 12월 기준"으로 표기했습니다.
- 시술 사진은 젤르헤어에서 실제로 시술한 사례(레이어드컷·아이롱 뿌리펌·앞머리 모류교정)이며, 프로필은 조현진 원장·현 실장 사진입니다.
- `FAQPage` JSON-LD는 본문 FAQ와 동일한 문항·답변을 담고 있습니다. (구글 FAQ 리치 결과는 종료되었지만 AI 검색·엔티티 이해를 위해 유지합니다.)
