---
name: muse-xkit-ko
description: 로그인 없이 X(트위터)를 읽는 무료 도구 — API 키나 계정 쿠키 없이 글 읽기, 답글 읽기, 계정 타임라인 가져오기, 5개 언어로 X 검색, X 트렌드(기본값 한국)와 키워드 급상승 추적(키워드 등록·알림 포함), 한국 플랫폼 핫리스트(구글 트렌드 한국·네이버 많이 본 뉴스·구글 뉴스 한국·네이트 많이 본 뉴스) 보기, 답글 분위기(긍정/부정) 분석, 검색·트렌드·핫리스트 결과 마크다운 내보내기. 무료 공개 채널(FxEmbed, Nitter 인스턴스, 선택 SearXNG/RSSHub)을 쓴다. 사용자가 x.com 링크를 공유하거나, X에서 사람들이 어떤 이야기를 하는지 묻거나, 글의 답글, 계정의 최근 글, 지금 뜨는 것이 무엇인지 물을 때 사용한다. 원본 muse-xkit(Jonnyhlkw, MIT)의 한국판 포크.
---

# muse-xkit-ko — X 도구 모음 (한국판, Muse 스킬)

로그인 없이 X를 무료로 읽는다. X API 키도, 계정 쿠키도 필요 없다. 통합 진입점 `scripts/xkit.py`, 아홉 개 명령은 각각 주 채널과 폴백 체인이 코드에 박혀 있다. 모든 명령은 마지막에 `[xkit] channel=... elapsed=...`를 출력하니, 결과를 보고할 때 실제 채널을 함께 밝혀라. 검색·트렌드·핫리스트 결과는 로컬 파일(`~/.xkit_ko_cache.json`, 0600)에 캐시돼 채널이 전부 죽으면 `[캐시된 결과]` 표시와 함께 최근 캐시를 보여준다.

원본: [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) (MIT 라이선스). 이 한국판은 원본을 포크해 hot 명령을 한국 플랫폼으로 바꾸고, 트렌드 기본 지역을 한국으로 바꾸고, 문서와 출력 문구를 한국어로 옮긴 것이다.

## 설치

Python 3.8 이상과 curl이 필요하다. 외부 의존성은 없다.

```bash
cp -r ~/workspace/muse-xkit-ko ~/workspace/custom-skills/muse-xkit-ko   # 한국판은 GitHub에 없는 로컬 포크이므로 원본 주소로 클론하지 말 것
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py status   # 먼저 채널 상태 행렬 확인
```

선택 채널 환경 변수: `XKIT_SEARXNG_URL`(로컬 SearXNG, JSON 출력 필요. 설정하지 않으면 127.0.0.1:8888을 자동 탐색하고, `XKIT_SEARXNG_START_CMD`가 가리키는 시작 스크립트로 자동 시작할 수 있으며, `XKIT_SEARXNG_AUTOSTART=0`으로 자동 시작을 끈다), `XKIT_RSSHUB_URL`(RSSHub), `XKIT_TOR_PROXY`(SOCKS5 재시도), `XKIT_NITTER_HOSTS`(사용자 지정 Nitter 인스턴스 목록), `XKIT_STATE`(trends/watch 상태 파일, 기본값 ~/.xkit_ko_state.json, 0600), `XKIT_CACHE`(검색·트렌드·핫리스트 결과 캐시 파일, 기본값 ~/.xkit_ko_cache.json, 0600), `XKIT_WEIR_CMD` / `XKIT_SYNDICATION_CMD`(직접 준비하는 유료/도우미 채널). 설정하지 않으면 건너뛰고 무료 채널은 그대로 동작한다.

## 아홉 개 명령과 폴백 체인

```bash
python3 scripts/xkit.py status    # 채널 상태 행렬
python3 scripts/xkit.py read <url>
python3 scripts/xkit.py comments <url> [--count 20] [--pages 5] [--sentiment]
python3 scripts/xkit.py scrape <handle> [--count 20] [--json] [--include-replies]
python3 scripts/xkit.py search "<검색어>" [--count 10] [--sentiment] [--export <파일.md>] [--no-cache]
python3 scripts/xkit.py trends [--region korea] [--count 20] [--export <파일.md>] [--no-cache]   # X 트렌드 + 순위 변동 (기본 지역: 한국)
python3 scripts/xkit.py hot [google-trends|naver-news|google-news-kr|nate-news] [--export <파일.md>]  # 한국 플랫폼 핫리스트 (기본값: google-trends)
python3 scripts/xkit.py watch <키워드...> [--count 20]          # 키워드 급상승 추적
python3 scripts/xkit.py watch --add <키워드...> / --list / --remove <키워드...> / --check  # 키워드 등록·일괄 확인
python3 scripts/xkit.py sentiment <url> [--count 20] [--pages 5]  # 답글 분위기(긍정/부정) 분석
```

| 기능 | 채널 체인 (실패하면 다음으로) |
|---|---|
| read 글 읽기 | FxEmbed v2 status → FxEmbed v1 → 선택 syndication 도우미 → 브라우저에서 직접 읽기 |
| comments 답글 읽기 | FxEmbed /2/conversation (cursor 페이지네이션, 전체 답글 가능) → 브라우저에서 직접 읽기 |
| scrape 타임라인 | FxEmbed statuses?with_replies=1 (페이지네이션, 기본값은 남에게 단 답글 제외) → 선택 RSSHub /twitter/user → 실패를 분명히 알림 |
| search 검색 | Nitter 공개 인스턴스 (진짜 X 검색, 상태 탐침 + 쿼리 분해 + 페이지네이션) ∥ 로컬 SearXNG site:x.com (언어 자동 감지) 두 갈래 병렬 → FxEmbed /2/search → 선택 Grok x_search → 선택 Weir → site:x.com 웹 검색 |
| trends 트렌드 | trends24.in 한국 페이지 (`korea` 슬러그, 게시물 수 포함. JS 렌더링이라 파싱이 비면 FxEmbed 글로벌로 폴백) → FxEmbed /2/trends 글로벌; 매번 스냅샷을 상태 파일에 저장하고 ▲/▼/NEW와 빠진 항목 출력. 채널이 죽으면 최근 캐시를 `[캐시된 결과]` 표시와 함께 보여준다 |
| hot 핫리스트 | google-trends: 구글 트렌드 한국 RSS 공개 피드 / naver-news: 네이버 많이 본 뉴스 일간 랭킹 페이지 / google-news-kr: 구글 뉴스 한국 주요 뉴스 RSS 공개 피드 / nate-news: 네이트 많이 본 뉴스 일간 랭킹 페이지. 소스가 죽으면 최근 캐시를 `[캐시된 결과]` 표시와 함께 보여준다 |
| watch 급상승 | 무료 검색 체인으로 단어별 글 수 + 반응량을 재고, 상태 파일의 이동 기준값(역사 중앙값)과 비교해 배수를 계산하고 new/급상승/유지/하락 중으로 판정. 급상승이면 `[알림]` 줄을 출력한다. `--add`로 키워드를 등록해 두면 `watch --check`로 등록된 키워드를 한 번에 측정한다. 타이머에 걸면 지속 추적 가능 |
| sentiment 분위기 분석 | FxEmbed 대화 API로 답글을 가져와 한국어 키워드 기반(외부 API 없음)으로 긍정/부정/중립을 가볍게 센다. 반어·문맥은 못 잡는 참고용 요약이다. `comments`/`search`의 `--sentiment`로 요약만 붙일 수도 있다 |
| 내보내기 | `search`/`trends`/`hot`의 `--export <파일.md>`로 결과를 마크다운 파일로 저장한다. 파일 머리말에 외부 데이터 주의 문구를 함께 적는다. 단, `search`의 `--export`/`--sentiment`는 Nitter·SearXNG·FxEmbed 채널에서만 적용되고, Grok·Weir 채널에서는 적용되지 않는다(경고만 stderr로 출력한다) |

어떤 X 작업이든 실행하기 전에 `status`로 채널 행렬을 먼저 확인할 수 있다.

## 라우팅 규칙 (입력으로 판단하고 추측하지 말 것)

1. 사용자가 x.com 링크를 붙이면 → `read`. 답글을 원하면 → `comments`. 작성자의 최근 글을 원하면 → `scrape`.
2. 사용자가 「X에서 사람들이 뭐라고 해」라고 물으면 → `search` (무료 우선 체인. 출력에 실제 채널과 사용한 풀을 표기). 스크립트 채널이 전부 죽었으면 사실을 알리고 site:x.com 웹 검색으로 보충하고 출처를 표기한다.
3. 찾은 글을 더 깊이 볼 때: `search`에서 나온 글 링크를 `read`/`comments`로 열어 전체 글과 답글을 읽는다.
4. 사용자가 「지금 뭐가 뜨는지 / X 트렌드 / 핫한 것」을 물으면 → `trends` (기본값 한국). 한국 플랫폼 핫리스트 → `hot`. 「이 단어가 뜨고 있어 / 오르고 있어」 → `watch` (연속으로 실행해야 급상승이 보인다. 상태는 ~/.xkit_ko_state.json). 자주 보는 키워드는 `watch --add`로 등록해 두고 `watch --check`로 한 번에 확인한다. 「댓글 분위기가 어때 / 반응이 좋아?」 → `sentiment <링크>` 또는 `comments <링크> --sentiment`.

## 채널 사실 (2026-12-11 실측, 한국판 기준)

- FxEmbed statuses는 `with_replies=1`을 반드시 붙여야 한다. 안 붙이면 상류에서 404가 온다. 가끔 순간적인 404 흔들림이 있어 한 번 재시도하고 폴백한다.
- FxEmbed search 상류는 한때 503「API limitations」이 났다. 오락가락해서 무료 체인 세 번째에 둔다.
- Nitter 공개 인스턴스는 로그인 없이 진짜 X 검색을 한다. 상류 zedeus/nitter는 2026-10-09에 보관 처리됐다(X 법무 서한). 커뮤니티 인스턴스는 매달 바뀌니 임시 채널로 본다. X 방문자 인덱스는 여러 단어/연산자 쿼리에 빈 결과를 많이 낸다(단어와 중·한 쿼리는 바로 통한다). 그래서 xkit은 쿼리 분해(단어로 쪼개 검색, 단어별 커버리지 점수, 전체 단어 일치를 full-match로 판정) + 상태 탐침 캐시(30분) + cursor 페이지네이션을 쓴다. 인스턴스 목록은 `XKIT_NITTER_HOSTS`로 덮어쓸 수 있다.
- SearXNG site:x.com: 엔진 그룹 duckduckgo,mojeek,startpage,bing,yahoo에서 x.com 실제 글을 가져온다. 인덱스 기준이라 실시간이 아니다. 쿼리 언어 자동 감지(가나→ja, 한글→ko, 한자→zh, 스페인어 단어장→es)가 다지역 스위치다. 한/스페인어는 언어 파라미터 없이는 0건이다. 로컬 인스턴스 자동 발견(127.0.0.1:8888/healthz 탐침), 자동 시작 가능. 2026-12-11 5개 언어 실측에서 중/영/일/한/스페인어 모두 실제 글이 나왔다(건당 7–9초). 예전 직렬 체인은 중국어만 됐다.
- trends24.in 한국 페이지 슬러그는 `korea`이다(`south-korea`는 404). 페이지는 JS 렌더링이라 HTML 파싱이 비는 경우가 있어, 그럴 때는 FxEmbed 글로벌 트렌드로 폴백한다.
- hot 한국 소스: 구글 트렌드 한국 RSS(`trends.google.com/trending/rss?geo=KR`, 공개 피드, 10건)는 2026-08 실측에서 200 응답을 냈다. 네이버 많이 본 뉴스는 일간 랭킹 페이지 HTML을 파싱한다(봇 차단에 따라 불안정할 수 있다). 구글 뉴스 한국 RSS는 공개 피드다. 네이트 많이 본 뉴스는 2026-12-11 고도화 때 추가했다(`news.nate.com/rank/interest?sc=all&p=day` 공개 페이지, 5건 실측 통과. 앵커에 출처·본문 일부가 섞여 제목이 길게 나올 수 있다). 제외한 소스: 네이버 데이터랩(API 키 필요), 다음 랭킹(확인한 공개 URL 3개 모두 404), 유튜브 한국 인기 급상승(Data API 키 필요, 웹 페이지는 JS 렌더링 + 봇 차단), Zum 이슈(핫리스트 공개 URL 미확인).
- X 게스트 토큰 검색은 죽었다(adaptive/GraphQL 검색 엔드포인트 전부 404). 채널로 쓰지 않는다.
- X 계정 쿠키가 필요한 도구(twscrape, twikit, RSSHub keyword 경로)는 로그인 금지 규칙과 충돌하므로 쓰지 않는다.

## 경계

- X 계정에 절대 로그인하지 않고, 게시·쿠키 내보내기를 하지 않는다. 공개 채널만 쓰고 읽기 전용이다.
- Grok / Weir는 선택 유료 풀 채널이다. 켜면 출력에 실제 채널과 사용한 풀을 표기하고 조용히 대체하지 않는다.
- 대량 가져오기는 속도를 지킨다. 순차 요청, 페이지 간격, 한 채널이 한 번 실패하면 다음 채널로 넘어가고 재시도 루프는 없다.
- 채널이 전부 죽으면 분명히 오류를 알리고 대안을 제시한다. 글 내용을 지어내지 않는다.

## 되돌리기

xkit은 단일 파일 스크립트다. 저장소 디렉터리를 지우면 완전히 제거되고 시스템 설정은 건드리지 않는다. 선택 채널은 환경 변수만 읽는다. 파일은 trends/watch만 쓴다(기본값 ~/.xkit_ko_state.json, 트렌드 이름·개수, watch 측정 이력, 등록한 watch 키워드만 저장하고 지우면 초기화된다. 상태·캐시 파일은 0600 권한으로 저장된다). 검색·트렌드·핫리스트 결과 캐시는 ~/.xkit_ko_cache.json(지우면 초기화된다). 나머지 명령은 파일을 쓰지 않는다. 안전 세부 사항은 README 「안전 설명」을 본다(명시된 잔여 위험 하나: Grok 채널 도구 블랙리스트는 MCP 도구를 커버하지 못한다. 신경 쓰이면 Grok 채널을 켜지 말 것).
