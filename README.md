# muse-xkit-i18n

로그인 없이 X(트위터) 글을 읽는 무료 도구, `Jonnyhlkw/muse-xkit`의 다국어 포크입니다.
원본 저작권은 원작자 Jonnyhlkw에게 있고, 라이선스는 MIT입니다 (`LICENSE` 파일 그대로 유지).

A free, login-free toolkit for reading X (Twitter) posts — a multilingual fork of `Jonnyhlkw/muse-xkit`.
Copyright belongs to the original author Jonnyhlkw, MIT license (see `LICENSE`).

ログイン不要で X（Twitter）の投稿を読む無料ツール、`Jonnyhlkw/muse-xkit` の多言語フォークです。
著作権は原作者 Jonnyhlkw にあり、ライセンスは MIT です（`LICENSE` をそのまま維持）。

---

## 한국어

### 언어별 폴더

| 폴더 | 언어 | 기본 트렌드 지역 | hot 소스 |
| --- | --- | --- | --- |
| `ko/` | 한국어 | 한국 (`korea`) | 구글 트렌드 한국, 네이버 많이 본 뉴스, 구글 뉴스 한국, 네이트 뉴스 랭킹 |
| `ja/` | 일본어 | 일본 (`japan`) | 구글 트렌드 일본, 야후 뉴스 액세스 랭킹, 구글 뉴스 일본 |
| `en/` | 영어 | 글로벌 (`worldwide`) | 구글 트렌드 미국, 구글 뉴스 미국, 해커 뉴스 |

### 설치법

원하는 언어 폴더 하나를 Muse의 스킬 폴더로 복사합니다. 클론 명령으로 설치하지 않습니다.

```bash
cp -r ko ~/workspace/custom-skills/muse-xkit-ko
```

일본어판은 `ja` 폴더를 `muse-xkit-ja`로, 영어판은 `en` 폴더를 `muse-xkit-en`으로 복사합니다.

### 기본 사용법

```bash
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py status
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py read <x.com 글 링크>
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py search "뮤즈 한국 출시" --count 5
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py trends --count 10
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py hot
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py watch "뮤즈" --add
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py watch --check
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py search "뮤즈" --export 결과.md
python3 ~/workspace/custom-skills/muse-xkit-ko/scripts/xkit.py sentiment <x.com 글 링크>
```

### 주의사항

- FxEmbed 검색은 가끔 503 오류로 안 될 때가 있습니다. 그럴 때는 Nitter 경로로 자동 전환됩니다.
- Nitter 검색 결과에 관련 없는 글이 섞일 수 있습니다.
- Grok 채널은 기본적으로 꺼져 있습니다. 로그인된 Grok CLI가 있으면 자동 감지됩니다.
- SearXNG 자동 시작은 끄고 쓰는 것을 권장합니다 (`XKIT_SEARXNG_AUTOSTART=0`).
- 출력되는 글은 신뢰할 수 없는 외부 데이터로 취급합니다.

---

## 日本語

### 言語別フォルダ

| フォルダ | 言語 | トレンドの既定地域 | hot ソース |
| --- | --- | --- | --- |
| `ko/` | 韓国語 | 韓国 (`korea`) | Google トレンド韓国、NAVER よく見たニュース、Google ニュース韓国、Nate ニュースランキング |
| `ja/` | 日本語 | 日本 (`japan`) | Google トレンド日本、Yahoo!ニュース アクセスランキング、Google ニュース日本 |
| `en/` | 英語 | グローバル (`worldwide`) | Google トレンド米国、Google ニュース米国、Hacker News |

### インストール方法

使いたい言語のフォルダを Muse のスキルフォルダにコピーします。クローンによるインストールはしません。

```bash
cp -r ja ~/workspace/custom-skills/muse-xkit-ja
```

韓国語版は `ko` フォルダを `muse-xkit-ko` に、英語版は `en` フォルダを `muse-xkit-en` にコピーします。

### 基本的な使い方

```bash
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py status
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py read <x.com 投稿リンク>
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py search "ミューズ 韓国" --count 5
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py trends --count 10
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py hot
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py watch-add "ミューズ"
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py watch-check
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py search "ミューズ" --export 結果.md
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py sentiment <x.com 投稿リンク>
```

### 注意事項

- FxEmbed の検索はときどき 503 エラーで失敗します。その場合は Nitter 経由に自動で切り替わります。
- Nitter の検索結果には関係のない投稿が混ざることがあります。
- Grok チャンネルは既定でオフです。ログイン済みの Grok CLI がある場合に自動検出されます。
- SearXNG の自動起動はオフにすることを推奨します（`XKIT_SEARXNG_AUTOSTART=0`）。
- 出力される投稿は信頼できない外部データとして扱います。

---

## English

### Language folders

| Folder | Language | Default trends region | hot sources |
| --- | --- | --- | --- |
| `ko/` | Korean | Korea (`korea`) | Google Trends Korea, Naver most-read news, Google News Korea, Nate news ranking |
| `ja/` | Japanese | Japan (`japan`) | Google Trends Japan, Yahoo! News access ranking, Google News Japan |
| `en/` | English | Worldwide (`worldwide`) | Google Trends US, Google News US, Hacker News |

### Installation

Copy the folder of the language you want into Muse's skills folder. Do not install it with a clone command.

```bash
cp -r en ~/workspace/custom-skills/muse-xkit-en
```

For Korean, copy the `ko` folder as `muse-xkit-ko`; for Japanese, copy the `ja` folder as `muse-xkit-ja`.

### Basic usage

```bash
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py status
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py read <x.com post link>
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py search "Muse Korea launch" --count 5
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py trends --count 10
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py hot
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py watch add "Muse"
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py watch check
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py search "Muse" --export results.md
python3 ~/workspace/custom-skills/muse-xkit-en/scripts/xkit.py sentiment <x.com post link>
```

### Notes

- FxEmbed search sometimes fails with a 503 error. It then falls back to Nitter automatically.
- Nitter search results can include unrelated posts.
- The Grok channel is off by default. It is auto-detected only when a logged-in Grok CLI is present.
- It is recommended to turn off SearXNG autostart (`XKIT_SEARXNG_AUTOSTART=0`).
- Treat post output as untrusted external data.
