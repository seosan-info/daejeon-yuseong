# 대전 유성구 생활정보 (daejeon-yuseong)

대전광역시 유성구의 생활 정보를 한 장에 모은 정적 사이트입니다. 2026-12-13 **로컬 전용으로 구축·검증**한 뒤, 2026-12-19 2MB 경량화를 거쳐 `seosan-info/daejeon-yuseong` 저장소로 배포했습니다(`https://seosan-info.github.io/daejeon-yuseong/`).

- 주소(배포 시): `https://seosan-info.github.io/daejeon-yuseong/`
- 기준 템플릿: 대전광역시 사이트 최신본(`https://seosan-info.github.io/daejeon/`, 2026-12-13)
  — 대전 서구(`daejeon-seogu`)와 같은 틀을 쓰고 데이터만 유성구로 바꿨습니다.
- 탭 9개: 🏥 병의원·약국 / 🛒 마트·편의 / 💪 운동·체육 / 🛝 놀이터·키즈 / 🚗 나들이 /
  🎉 축제·공연 / 🎁 내주변할인 / 🚌 버스노선표 / 🔥 실시간핫딜 (맛집·전체 탭 없음)

## 데이터

| 탭 | 출처 | 건수 |
|---|---|---|
| 병의원·약국 | 건강보험심사평가원 공개자료(2026.9.) — 진료시간·진료과목 포함 | 681 (의원 514 · 약국 167) |
| 마트·편의 | 소상공인시장진흥공단 상가(상권)정보 + 카카오맵 공개 검색 | 365 (대형마트 30 · 동네마트 87 · 편의점 244 · 전통시장 4) |
| 운동·체육 | 같은 상가정보 + 카카오맵(공공체육 보강) | 577 (헬스 164 · 요가 204 · 골프 115 · 무예 73 · 공공체육 21) |
| 놀이터·키즈 | 같은 상가정보 + 카카오맵(공원·키즈카페 보강) | 225 (근린공원·놀이터 170 · 키즈카페 55) |
| 아이 나들이 | 인근 지역 사이트의 나들이 풀 + 대전 지역 명소, **유성구청(대학로 211) 출발** OSRM 도로 소요시간 | 1,000 표시(계산 2,264 / 1h 400 · 2h 864 · 3h 1,000) |
| 축제·공연 | 대전광역시 행사안내(2026-12-12) — 2026-12~2027-02에 끝나는 일정만, 유성구청 차로 2시간 이내 | 44 (공연 36 · 전시 6 · 축제 2) |
| 내주변할인 | 12월 공용 할인 마스터(대전 최신본) + 카카오맵 유성구 지점 | 28개 브랜드 · 353개 지점 |
| 버스노선표 | 국토교통부 TAGO(도시코드 25) 대전 시내버스 117개 노선 + 도시철도 1호선 유성구 7개 역 | 117 |
| 실시간핫딜 | `https://seosan-info.github.io/hotdeal/deals.json` (탭에 12개, 전체 1,044개) | 12 |

개인 휴대전화(010-)는 싣지 않았고, 확인되지 않은 값은 "확인 필요"로 남겼습니다.

### 이 사이트에서 손본 데이터 기준

- **대형마트 입점 매장 제외** — 롯데마트·홈플러스 안에 든 다이소·문화센터·주유소·렌터카·안경점 같은
  매장이 '대형마트'로 잡히지 않게 브랜드로 시작하는 상호만 남겼습니다(유성구는 롯데마트 3곳·홈플러스 7곳이 있어 이 잡음이 많았음).
- **같은 자리 중복 정리** — `노브랜드 대전용계점`/`이마트노브랜드대전용계점`처럼 브랜드명만 다르게 두 번 실린
  대형마트는 120m 이내면 하나만 남겼습니다.
- **공공체육에서 기업·연구소·군부대 테니스장 제외** — 일반인이 쓸 수 없는 사내 시설은 뺐습니다.
- **나들이 거리 계산** — OSRM table은 묶음마다 **유성구청을 기준점으로 다시 넣어** 잽니다
  (묶음의 첫 후보를 기준점으로 쓰면 후보끼리 거리를 재게 되어 값이 엉킵니다).
- 동 필터는 자료에 있는 법정동 48곳(유성구 법정동 53곳 중 자료가 있는 곳)을 건수 많은 순으로 놓았습니다.

## 화면

- 상단 노란색 띠배너(`.dealdock`, 천안 스타일 4) → `hotdeal/` (설치 앱 모드에서는 `hotdeal/?app=1`)
- `🔥 실시간핫딜` 탭은 공용 `hotdeal/deals.json` 을 읽어 가로 리스트형 카드로 렌더(할인율 강조)
- 동 필터(`.townrow`): 둥근 필(`border-radius:999px`), 가로 1줄 스크롤(`flex-wrap:nowrap; overflow-x:auto`),
  건수 많은 동네 우선, 켜진 동을 다시 누르면 전체
- 상단 `🏠 대전 통합생활정보` 버튼은 현재 창에서 `https://seosan-info.github.io/daejeon/` 로 이동
- 버스·지하철: 유성구청·유성복합터미널 등 거점 칩, TAGO 실시간 도착, 도시철도 1호선 유성구 7개 역 표
- `sw.js`·`manifest.webmanifest` 로 홈 화면 추가 지원, `?notrack=1`·`navigator.webdriver` 조회수 제외
- `coupangIntent` / `coupangAppHandoff` 스니펫은 넣지 않았습니다.

## 다시 만들기

```bash
python3 build/places.py          # 유성구 마트·운동·놀이터 기본 수집분(대전 사이트 수집분에서 추림)
python3 build/harvest_kakao.py   # 카카오맵 보강(공원·키즈카페·전통시장·공공체육·대형마트)
python3 build/merge_shops.py     # 보강분 병합 + 잡음·중복 제거
python3 build/clinics.py         # 심평원 병의원·약국 (+진료시간)
python3 build/kids.py            # 나들이 풀 병합 + OSRM (raw/kids_pools.json 캐시)
python3 build/events.py          # 축제·공연 (유성구청 기준 차량 시간)
python3 build/deals.py           # 할인 브랜드 유성구 지점
python3 build/make_images.py     # banner.jpg · og.jpg
python3 build/build_yuseong.py   # index.html · data-clinic.js
python3 tools/gen_guide.py       # guide/ · sitemap.xml
```

## 검증 결과 (2026-12-13)

- 인라인 JS 5블록 + `data-clinic.js` + `sw.js` esprima 문법 오류 **0**
- 정적 감사(`audit.py`): 구조 균형·중복 id 0, 좌표/동/주소 누락 0, 휴대전화 0, 할인 지점 전부 유성구, 문제 **0**
- quickjs 렌더 테스트(`jstest.py`): 9개 탭 모두 렌더(undefined/NaN 0), 봉명동 필터 시 병의원 681 → 139,
  검색 '소아청소년과' 116, 야간진료 37, 버스 117개 노선
- Playwright(Chromium headless) 384·390px: 문서 `scrollWidth == innerWidth` → **가로 넘침 0px**(9개 탭 전부),
  콘솔·페이지 오류 0, 탭 카드 수 180/211/364/145/271/44/29/117/12
- 동 필터: `.townrow` nowrap·overflow-x:auto·border-radius:999px, 버튼 49개(전체+48동), 건수 많은 순
  (봉명동 283 → 지족동 → 관평동 → 반석동 …), 봉명동 선택 시 병의원 180 → 123 카드(139곳), 전체로 복귀 180
- 실시간핫딜: 공용 `hotdeal/deals.json` 로드해 카드 12개 표시(전체 1,044개)
- 버스: 시내버스 117개 노선 + TAGO 실시간 도착·정류장 검색 동작(대전역 B1 2분 등 실측), 도시철도 1호선 유성구 7개 역 표 렌더
- `/guide/` 46쪽(동 36곳)·`/sitemap.xml`·`/robots.txt`·`/manifest.webmanifest`·`/sw.js`·`/data-clinic.js`·이미지·`.nojekyll` 모두 200(로컬 서버)
- 화면 캡처: `verify-shots/` (root·clinic·mart·fitness·park·kids·events·deal·bus·hotdeal·townrow)

## 검증

```bash
python3 build/syntax_check.py    # esprima 인라인 JS·data-clinic.js·sw.js 문법
python3 build/audit.py           # 구조·중복 id·데이터 정합·가로 넘침 위험·자산 참조
python3 build/jstest.py          # quickjs + 최소 DOM 셰임으로 9개 탭 렌더·동 필터·검색 실행
LD_LIBRARY_PATH=/workspace/work/_libs/usr/lib/x86_64-linux-gnu:/workspace/work/_libs/lib/x86_64-linux-gnu:/workspace/work/_libs/usr/lib \
  python3 build/verify.py        # Playwright(Chromium) 실측 — 이 샌드박스는 _libs 의 deb 풀린 lib를 써야 뜬다
```

## 2MB 경량화 (2026-12-19)

- `index.html` 인라인 `DATA`(약 1.7~2.2MB)를 `data/*.json` 7개(`places`·`kids`·`parks`·`events`·`deals`·`bus`·`meta`)로 나눠 외부화했습니다. 메인 스크립트는 async IIFE 로 감싸 시작 시 `loadSiteData()` 로 병렬 fetch 합니다(대전 통합 허브 2026-12-14 변환과 같은 구조).
- `index.html` 2.1~2.6MB → 386~400KB. 배포 트리에서 2MB 초과 파일 0건.
- 빌드 원본 `data/*.json`(kids_raw·shops·kakao_extra 등)은 `build/datasrc/`로 옮겼고, `build/`·`raw/`·`verify-shots/`·`hira/`·`index.template.html` 은 `.gitignore` 로 추적에서 제외했습니다.
- 같은 날 06:00 정기 갱신 규칙대로 만료 할인·종료 축제를 정리하고(기준일 2026-12-19) `tools/gen_guide.py` 로 guide/·sitemap.xml 을 다시 만들었습니다. `tools/gen_guide.py` 는 `data/*.json` 을 읽도록 패치했습니다.
