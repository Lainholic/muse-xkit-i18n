# muse-xkit-ko — 로그인 없이 X 읽는 무료 도구 (한국판, Muse용)

> **포크 안내:** 이 프로젝트는 [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit)을 한국 사용자에게 맞게 바꾼 포크입니다. 원본 저작권은 원작자 Jonnyhlkw에게 있고, 라이선스는 MIT입니다(LICENSE 파일 그대로 유지). 원본의 `hot` 명령이 보던 중국 플랫폼(웨이보·즈후·더우인 등)을 한국 플랫폼으로 바꾸고, 트렌드 기본 지역을 한국으로 바꾸고, 문서와 출력 문구를 한국어로 옮겼습니다. GitHub에는 올리지 않은 로컬 포크입니다.

AI 에이전트가 X를 무료로 읽는다. X API 키도, 계정 쿠키도 필요 없다. 글 전문 읽기, 답글 보기, 계정 타임라인 가져오기, 키워드 검색을 한 명령씩 쓸 수 있다. 모든 기능 뒤에는 여러 공개 채널로 이어지는 폴백 체인(FxEmbed, Nitter 공개 인스턴스, 로컬 SearXNG, RSSHub, 브라우저에서 직접 읽기)이 있어, 한 채널이 죽으면 자동으로 다음 채널로 넘어간다. `status` 명령으로 모든 채널 상태를 한 번에 확인할 수 있다. Python 3 표준 라이브러리만 쓴다. 외부 의존성은 없다.

## 아홉 개 명령

```bash
python3 scripts/xkit.py status                                  # 채널 상태 행렬
python3 scripts/xkit.py read <x.com 글 링크>                    # 글 전문 읽기
python3 scripts/xkit.py comments <링크> [--count 20] [--pages 5] # 답글 읽기(페이지네이션 전체)
python3 scripts/xkit.py scrape <핸들> [--count 20] [--json]   # 계정 타임라인 가져오기
python3 scripts/xkit.py search "<검색어>" [--count 10]           # 키워드 검색
python3 scripts/xkit.py trends [--region korea] [--count 20]    # X 트렌드(순위 변동 포함, 기본 지역: 한국)
python3 scripts/xkit.py hot [google-trends|naver-news|google-news-kr|nate-news]  # 한국 플랫폼 핫리스트
python3 scripts/xkit.py watch <키워드...> [--count 20]           # 키워드 급상승 추적
python3 scripts/xkit.py watch --add <키워드...> / --list / --remove <키워드...> / --check  # 키워드 등록·일괄 확인
python3 scripts/xkit.py sentiment <x.com 글 링크> [--count 20]  # 답글 분위기(긍정/부정) 분석
```

모든 명령은 마지막에 `[xkit] channel=... elapsed=...`를 출력해 이번에 실제로 어떤 채널을 썼고 얼마나 걸렸는지 알려준다. `search`/`trends`/`hot`은 `--export <파일.md>`로 결과를 마크다운 파일로 저장할 수 있고, `--no-cache`로 로컬 캐시를 끌 수 있다. `search`/`comments`는 `--sentiment`로 분위기 요약을 함께 볼 수 있다. 단, `search`의 `--export`/`--sentiment`는 Nitter·SearXNG·FxEmbed 채널에서만 적용되고, Grok·Weir 채널에서는 적용되지 않는다(경고만 stderr로 출력한다).

## 채널 체인 (무료 우선)

| 기능 | 채널 체인 (순서대로 시도하고 실패하면 다음으로) |
|---|---|
| read 글 읽기 | FxEmbed v2 status → FxEmbed v1 → 선택 syndication 도우미 → 브라우저에서 직접 읽기 |
| comments 답글 읽기 | FxEmbed /2/conversation (cursor 페이지네이션) → 브라우저에서 직접 읽기 |
| scrape 타임라인 | FxEmbed statuses (with_replies=1, 페이지네이션) → 선택 RSSHub → 실패를 분명히 알림 |
| search 검색 | Nitter 공개 인스턴스 (진짜 X 검색) ∥ 로컬 SearXNG site:x.com 두 갈래 병렬 (Nitter 전체 단어 일치가 신선도와 통계를 지키고, SearXNG은 부분 일치보다 우선, 6초 유예) → FxEmbed search → 선택 Grok x_search → 선택 Weir → 웹 검색. Nitter 쪽은 상태 탐침 + 캐시 + 쿼리 분해 + 페이지네이션을 쓴다. SearXNG 쪽은 로컬 인스턴스 자동 발견(자동 시작 가능), 쿼리 언어 자동 감지(중/영/일/한/스페인어 실측 통과) |
| trends 트렌드 | trends24.in 한국 페이지 (`korea` 슬러그, 게시물 수 포함. JS 렌더링이라 파싱이 비면 FxEmbed 글로벌로 폴백) → FxEmbed /2/trends 글로벌; 매번 스냅샷을 상태 파일에 저장하고 ▲/▼/NEW와 빠진 항목을 출력 |
| hot 핫리스트 | google-trends: 구글 트렌드 한국 RSS 공개 피드 / naver-news: 네이버 많이 본 뉴스 일간 랭킹 페이지 / google-news-kr: 구글 뉴스 한국 주요 뉴스 RSS 공개 피드 / nate-news: 네이트 많이 본 뉴스 일간 랭킹 페이지 |
| watch 급상승 추적 | 무료 검색 체인으로 단어별 글 수 + 반응량을 재고, 상태 파일의 이동 기준값(역사 중앙값)과 비교해 배수를 계산하고 new/급상승/유지/하락 중으로 판정. 급상승이면 `[알림]` 줄을 출력한다. `--add`로 키워드를 등록해 두면 `watch --check`로 등록된 키워드를 한 번에 측정한다. 상태 기본값 `~/.xkit_ko_state.json` (`--state`나 `XKIT_STATE`로 변경 가능). 타이머에 걸면 지속 추적 가능 |
| sentiment 분위기 분석 | FxEmbed 대화 API로 답글을 가져와 한국어 키워드 기반(외부 API 없음)으로 긍정/부정/중립을 가볍게 센다. 반어·문맥은 못 잡는 참고용 요약이다 |
| 캐시·내보내기 | 검색·트렌드·핫리스트 결과를 로컬 파일 `~/.xkit_ko_cache.json`(0600)에 캐시한다. 채널이 전부 죽으면 최근 캐시를 `[캐시된 결과]` 표시와 함께 보여준다(검색 30분·트렌드/핫리스트 15분 이내가 신선, 24시간 안이면 경과 시간과 함께 표시). `search`/`trends`/`hot`의 `--export <파일.md>`로 마크다운 저장. 지정한 경로에 이미 있는 파일은 묻지 않고 덮어쓴다 |

## Muse 설치

muse-xkit-ko는 Muse용 스킬 패키지다(원본은 Muse 실측 사용 가능). 다른 스킬 디렉터리를 지원하는 에이전트 프레임워크도 SKILL.md대로 쓸 수 있다. 스크립트 파일명은 `scripts/xkit.py`, 명령명은 그대로 xkit이다.

**Muse에 설치:**

```bash
cp -r ~/workspace/muse-xkit-ko ~/workspace/custom-skills/muse-xkit-ko
```

한국판은 아직 GitHub에 올리지 않은 로컬 포크이므로, 원본 주소로 클론하면 한국판이 아니라 원본(중국 핫리스트)이 설치된다. 로컬 폴더를 복사해서 설치할 것.

`~/workspace/custom-skills/`에 넣으면 Muse가 SKILL.md의 frontmatter(name + description)로 이 스킬을 인식한다. 설치 후 명령 하나로 확인한다.

```bash
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py status
```

채널 행렬(fxembed / nitter 등 행에 OK)이 보이면 설치 완료다. 그다음 Muse에게 「이 X 글 읽어줘」「X에서 사람들이 뭐라고 해」라고 말하면 스킬 라우팅대로 명령을 호출한다.

**선택 채널 켜기 (설정하지 않아도 무료 채널은 동작):**

- **SearXNG 검색**: 직접 운영하는 SearXNG에 JSON 출력을 켜고 `XKIT_SEARXNG_URL=http://127.0.0.1:8888`을 설정한다(설정하지 않으면 127.0.0.1:8888을 자동 탐색하고, `XKIT_SEARXNG_START_CMD`가 가리키는 시작 스크립트로 프로세스가 없을 때 한 번 자동 시작하며, `XKIT_SEARXNG_AUTOSTART=0`으로 자동 시작을 끈다). 인덱스 기준이라 실시간이 아니고, Nitter와 병렬로 검색 두 갈래 중 하나다. 엔진 그룹은 duckduckgo,mojeek,startpage,bing,yahoo를 권장하고, Tor socks5h로 나가면 지역 커버리지가 가장 넓다.
- **RSSHub 폴백**: 직접 운영하는 RSSHub에 `XKIT_RSSHUB_URL=http://127.0.0.1:1200`을 설정한다. scrape 주 채널이 실패하면 자동으로 여기로 넘어간다.
- **Grok x_search**: Grok CLI를 설치하고 로그인하면 자동 탐색으로 켜진다. 본인 Grok 구독 풀을 쓴다. 무료 채널이 전부 죽었을 때만 쓴다.
- **Weir x-search**: 직접 준비한 Weir CLI와 포인트로 `XKIT_WEIR_CMD=<경로>`를 설정한다. 마찬가지로 맨 뒤 폴백이다.
- **Tor 재시도**: 본 기기에 Tor가 있으면 `XKIT_TOR_PROXY=127.0.0.1:9050`을 설정한다. 직접 연결이 실패하면 경로를 바꿔 한 번 더 시도한다.

## 빠른 시작 (스킬 설치 없이 스크립트만 바로 실행)

필요한 것: Python 3.8 이상, curl. pip으로 설치할 것이 없다.

```bash
cd ~/workspace/muse-xkit-ko
python3 scripts/xkit.py status
python3 scripts/xkit.py search "AI agents" --count 5
python3 scripts/xkit.py read https://x.com/jack/status/20
```

선택 채널은 환경 변수로 켠다(설정하지 않으면 건너뛰고 무료 채널은 그대로 동작한다).

| 환경 변수 | 역할 |
|---|---|
| `XKIT_SEARXNG_URL` | 로컬 SearXNG 주소(JSON 출력 필요). SearXNG 검색을 켠다(설정하지 않으면 127.0.0.1:8888 자동 탐색) |
| `XKIT_SEARXNG_START_CMD` | SearXNG 시작 스크립트 경로. 프로세스가 없을 때 한 번 자동 시작한다(`XKIT_SEARXNG_AUTOSTART=0`으로 끄기) |
| `XKIT_STATE` | trends/watch 상태 파일 경로(기본값 `~/.xkit_ko_state.json`, 0600 권한으로 저장) |
| `XKIT_CACHE` | 검색·트렌드·핫리스트 결과 캐시 파일 경로(기본값 `~/.xkit_ko_cache.json`, 0600 권한으로 저장) |
| `XKIT_RSSHUB_URL` | RSSHub 주소. scrape의 RSSHub 폴백을 켠다 |
| `XKIT_TOR_PROXY` | SOCKS5 프록시(예: 127.0.0.1:9050). 직접 연결 실패 시 한 번 더 시도한다 |
| `XKIT_NITTER_HOSTS` | 사용자 지정 Nitter 인스턴스 목록(쉼표 구분). 내장 순환 목록을 덮어쓴다 |
| `XKIT_WEIR_CMD` | Weir CLI 경로(유료 포인트 채널, 직접 준비) |
| `XKIT_SYNDICATION_CMD` | syndication 글 읽기 도우미 경로(직접 준비) |

Grok 채널 자동 탐색: 본 기기에 Grok CLI가 설치되어 있고 로그인되어 있을 때만 켜진다. 본인 Grok 구독 풀을 쓴다.

## 채널 사실 (2026-12-11 실측)

- **FxEmbed** statuses는 `with_replies=1`을 반드시 붙여야 한다. 안 붙이면 상류에서 404가 온다. 가끔 순간적인 404가 있어 한 번 재시도한다. FxEmbed search 상류는 한때 503「API limitations」이 났다. 오락가락해서 무료 체인 세 번째에 둔다.
- **Nitter** 공개 인스턴스는 로그인 없이 진짜 X 검색을 한다. 상류 zedeus/nitter는 2026-10-09에 보관 처리됐다(X 법무 서한). 커뮤니티 인스턴스는 매달 바뀌니 임시 채널로 본다. X 방문자 인덱스는 여러 단어/연산자 쿼리에 빈 결과를 많이 낸다(단어와 중·한 쿼리는 바로 통한다). 그래서 xkit은 쿼리 분해(단어로 쪼개 검색, 단어별 커버리지 점수, 전체 단어 일치가 full-match) + 상태 탐침 캐시 + cursor 페이지네이션을 쓴다. 인스턴스 목록은 `XKIT_NITTER_HOSTS`로 바꿀 수 있다.
- **SearXNG** site:x.com은 검색 엔진 인덱스 기준이라 실시간이 아니다. 주제를 파악하고 글을 찾는 데 쓰고 `read`로 깊이 들어간다. 쿼리 언어 자동 감지(가나→일, 한글→한, 한자→중, 스페인어 단어장→스페인어)가 다지역 스위치다. 2026-12-11 5개 언어 실측에서 중/영/일/한/스페인어 모두 실제 글이 나왔다(건당 7–9초). 예전 직렬 체인은 중국어만 됐다.
- **trends24.in 한국 페이지** 슬러그는 `korea`다(`south-korea`는 404). 페이지는 JS 렌더링이라 HTML 파싱이 비는 경우가 있어, 그럴 때는 FxEmbed 글로벌 트렌드로 폴백한다.
- **hot 한국 소스**: 구글 트렌드 한국 RSS는 2026-08 실측에서 200 응답을 냈다(공개 피드, 10건). 네이버 많이 본 뉴스는 일간 랭킹 페이지 HTML을 파싱한다(봇 차단에 따라 불안정할 수 있다). 구글 뉴스 한국 RSS는 공개 피드다. 네이트 많이 본 뉴스는 2026-12-11 고도화 때 추가했다(`news.nate.com/rank/interest?sc=all&p=day` 공개 페이지, 5건 실측 통과). 다음 랭킹은 확인한 공개 URL 3개가 모두 404라 제외했다.
- **X 게스트 토큰 검색은 죽었다**: 게스트 토큰은 활성화되지만 검색 엔드포인트가 전부 404라 방문자 검색이 X 상류에서 막혔다. 채널로 쓰지 않는다.
- 계정 쿠키가 필요한 도구(twscrape, twikit, RSSHub keyword 경로)는 일절 쓰지 않는다. 로그인 금지는 이 프로젝트의 절대 규칙이다.

## 제외한 한국 소스 (이유 포함)

- **네이버 데이터랩**: API 키가 필요해서 제외.
- **다음 랭킹**: 랭킹 전용 공개 URL을 확인하지 못해서 제외. `/ranking/popular`, `/ranking`, `/ranking/kkomkkom/news` 모두 404.
- **네이트 랭킹**: 2026-12-11 고도화 때 추가됨. `news.nate.com/rank/interest?sc=all&p=day` 공개 페이지 HTML 파싱. 단, 링크 앵커에 제목 외에 출처·본문 일부가 함께 들어 있어 제목이 길게 나올 수 있다.
- **유튜브 한국 인기 급상승**: Data API 키가 필요하고, 웹 페이지는 JS 렌더링에 봇 차단이 있어 제외.
- **Zum 이슈**: 핫리스트 공개 URL을 확인하지 못해서 제외.
- **원본의 중국 플랫폼**(웨이보·즈후·더우인 등)은 newsnow 공개 API로 읽었지만, 한국에는 그에 준하는 공개 핫리스트 API가 없어 플랫폼별 직접 가져오기로 바꿨다.

## 규칙

- 읽기 전용: 어떤 X 계정에도 로그인하지 않고, 게시·좋아요·팔로우·쿠키 내보내기를 하지 않는다.
- 순차 요청. 한 채널이 한 번 실패하면 다음 채널로 넘어가고 재시도 루프는 없다. 속도를 지킨다.
- 결과에는 실제 채널명을 붙인다. 채널이 전부 죽으면 분명히 오류를 알리고 대안을 제시한다. 내용을 지어내지 않는다.

## AI 에이전트용

이 저장소는 `SKILL.md`(name + description frontmatter 포함)를 직접 들고 있다. Muse의 `~/workspace/custom-skills/muse-xkit-ko`에 복사하면 스킬로 인식된다(원본은 Muse 실측 사용 가능). 에이전트가 SKILL.md를 읽으면 라우팅 규칙대로 아홉 개 명령을 호출한다.

## 안전 설명

원본 프로젝트는 의미 단위 안전 감사(단위 검토 + 독립 복검)를 거쳐 매 라운드 수정했다고 밝히고 있으며, 현재 보호 장치는 다음과 같다(한국판도 동일 코드 기반이다).

- 리다이렉트는 https만 허용하고 원래 호스트로만 간다. 요청 전에 검증한다(SSRF로 내부망을 찌르는 것을 막는다).
- 응답 본문 5MB 상한 + 전체 시간 제한(자식 프로세스로 가져오고, 천천히 흘리는 응답은 죽인다).
- 서버가 돌려준 필드는 전부 정제한다. 글 본문과 채널 통과 출력은 `<untrusted_post>`로 신뢰할 수 없는 데이터임을 표시하고, 표시 자체도 빠져나가지 않게 막는다. 계정명, 글 ID, 미디어와 결과 URL은 형식을 검증한 뒤에만 출력한다.
- Grok 검색 채널: 쿼리 단어를 문자 그대로의 텍스트로 한정하고, Grok 세션은 도구 블랙리스트(셸/파일 수정/파일 읽기/웹 가져오기 등 금지) + 기본 권한 모드로 실행한다. 남은 위험: 블랙리스트는 Grok CLI가 앞으로 추가할 도구를 커버하지 못한다. Grok 세션에 MCP 도구가 연결되어 있으면, 주입된 쿼리가 목록에 없는 도구에 이론상 닿을 수 있다. 신경 쓰이면 Grok 채널을 켜지 말 것(기본 무료 체인은 Grok에 의존하지 않는다).
- trends/hot/watch 채널: 대상 호스트를 코드에 박아둔다(api.fxtwitter.com, trends24.in, trends.google.com, news.naver.com, news.google.com, news.nate.com). region/platform 파라미터는 화이트리스트/형식 검증을 거치고, 돌려받은 제목·링크·숫자는 전부 정제하고 형식을 검증한 뒤에만 출력한다. 상태 파일(`~/.xkit_ko_state.json`)과 결과 캐시 파일(`~/.xkit_ko_cache.json`)은 0600 권한으로 저장하고, 원자 쓰기(임시 파일 + 교체)를 하며, 손상되면 자동으로 빈 상태로 떨어진다. 캐시·내보내기 파일은 로컬에만 쓰고 외부로 보내지 않는다.

## 라이선스

MIT. 원본 저작권은 Jonnyhlkw에게 있다. 채널은 모두 외부 공개 서비스(FxEmbed, Nitter 인스턴스, SearXNG, RSSHub, 구글 트렌드/뉴스 RSS, 네이버 뉴스)라 가용성은 상류 상황에 따라 달라진다. 각 서비스와 X의 약관을 지키고, 공개 내용 읽기에만 쓸 것.
