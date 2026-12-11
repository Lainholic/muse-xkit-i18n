---
name: muse-xkit-ja
description: ログインなしでX（Twitter）を読む無料ツール — APIキーやアカウントのCookieなしで投稿を読む、返信を読む、アカウントのタイムラインを取得する、5言語でX検索、Xトレンド（既定値：日本）とキーワード急上昇の追跡、日本プラットフォームのホットリスト（Googleトレンド日本・Yahoo!ニュース アクセスランキング・Googleニュース日本）を見る。無料の公開チャンネル（FxEmbed、Nitterインスタンス、任意のSearXNG/RSSHub）を使う。登録キーワードの急上昇アラート（watch-add/watch-check）、検索・トレンド・hot結果のMarkdownエクスポート（--export）、コメント／検索結果の感情分析（sentiment・--sentiment、日本語キーワード方式・外部APIなし）、全チャンネル失敗時のローカルキャッシュ表示（cache）もできる。ユーザーがx.comリンクを共有したり、Xで人々が何を話しているか尋ねたり、投稿の返信、アカウントの最近の投稿、今話題のものを尋ねたりしたときに使う。原本muse-xkit（Jonnyhlkw、MIT）の日本版フォーク（韓国版フォークがベース）。
---

# muse-xkit-ja — Xツール集（日本版、Museスキル）

ログインなしでXを無料で読む。X APIキーも、アカウントのCookieも不要。統合エントリーポイント `scripts/xkit.py`、14つのコマンドはそれぞれ主チャンネルとフォールバックチェーンがコードに組み込まれている。すべてのコマンドは最後に `[xkit] channel=... elapsed=...` を出力するので、結果を報告するときは実際に使ったチャンネルも一緒に示すこと。`search` / `trends` / `hot` は成功結果をローカルにキャッシュし（検索30分・トレンド／hot 15分）、全チャンネル失敗時は最近のキャッシュを「キャッシュ」表示付きで返す。

原本：[Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit)（MITライセンス）。この日本版は原本をフォークした韓国版フォーク（muse-xkit-ko）をベースに、hotコマンドを日本プラットフォームに替え、トレンドの既定地域を日本に替え、ドキュメントと出力メッセージを日本語に移したものである。

## インストール

Python 3.8以上とcurlが必要。外部依存はない。

```bash
cp -r ~/workspace/muse-xkit-ja ~/workspace/custom-skills/muse-xkit-ja   # 日本版はGitHubにないローカルフォークなので原本アドレスでクローンしないこと
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py status   # まずチャンネル状態マトリクスを確認
```

任意チャンネルの環境変数：`XKIT_SEARXNG_URL`（ローカルSearXNG、JSON出力が必要。未設定なら127.0.0.1:8888を自動探索し、`XKIT_SEARXNG_START_CMD`が指す開始スクリプトで自動起動でき、`XKIT_SEARXNG_AUTOSTART=0`で自動起動を切る）、`XKIT_RSSHUB_URL`（RSSHub）、`XKIT_TOR_PROXY`（SOCKS5リトライ）、`XKIT_NITTER_HOSTS`（ユーザー指定のNitterインスタンス一覧）、`XKIT_STATE`（trends/watchステートファイル、既定値 ~/.xkit_ja_state.json）、`XKIT_WEIR_CMD` / `XKIT_SYNDICATION_CMD`（自分で用意する有料／ヘルパーチャンネル）。未設定ならスキップされ、無料チャンネルはそのまま動く。

## 14つのコマンドとフォールバックチェーン

```bash
python3 scripts/xkit.py status    # チャンネル状態マトリクス
python3 scripts/xkit.py read <url>
python3 scripts/xkit.py comments <url> [--count 20] [--pages 5] [--sentiment]
python3 scripts/xkit.py scrape <handle> [--count 20] [--json] [--include-replies]
python3 scripts/xkit.py search "<検索語>" [--count 10] [--export <path.md>] [--sentiment]
python3 scripts/xkit.py trends [--region japan] [--count 20] [--export <path.md>]  # Xトレンド + 順位変動（既定地域：日本）
python3 scripts/xkit.py hot [google-trends|yahoo-news|google-news-jp] [--export <path.md>]  # 日本プラットフォームのホットリスト（既定値：google-trends）
python3 scripts/xkit.py watch <キーワード...> [--count 20] [--export <path.md>]  # キーワード急上昇の追跡
python3 scripts/xkit.py watch-add <キーワード...>     # アラート用キーワードを登録（最大20個）
python3 scripts/xkit.py watch-list                  # 登録キーワードの一覧
python3 scripts/xkit.py watch-remove <キーワード...> # 登録キーワードを削除
python3 scripts/xkit.py watch-check [--count 20] [--export <path.md>]  # 登録キーワードをまとめて測定し急上昇をアラートで知らせる
python3 scripts/xkit.py sentiment <x.comリンク|検索キーワード> [--count 20] [--export <path.md>]  # 感情分析
python3 scripts/xkit.py cache [--clear]             # ローカルキャッシュの確認／削除
```

| 機能 | チャンネルチェーン（失敗したら次へ） |
|---|---|
| read 投稿を読む | FxEmbed v2 status → FxEmbed v1 → 任意のsyndicationヘルパー → ブラウザで直接読む |
| comments 返信を読む | FxEmbed /2/conversation（cursorページネーション、全返信可）→ ブラウザで直接読む |
| scrape タイムライン | FxEmbed statuses?with_replies=1（ページネーション、既定値は他者への返信を除外）→ 任意のRSSHub /twitter/user → 失敗をはっきり知らせる |
| search 検索 | Nitter公開インスタンス（本物のX検索、状態プローブ＋クエリ分解＋ページネーション）∥ ローカルSearXNG site:x.com（言語自動検出）2系統を並列 → FxEmbed /2/search → 任意のGrok x_search → 任意のWeir → site:x.comウェブ検索 |
| trends トレンド | trends24.in 日本ページ（`japan`スラッグ、投稿数付き。JSレンダリングのため解析が空になる場合はFxEmbedグローバルへフォールバック）→ FxEmbed /2/trendsグローバル。毎回スナップショットをステートファイルに保存し、▲/▼/NEWと外れた項目を出力 |
| hot ホットリスト | google-trends：Googleトレンド日本 RSS公開フィード / yahoo-news：Yahoo!ニュース アクセスランキングページ / google-news-jp：Googleニュース日本 主要ニュース RSS公開フィード |
| watch 急上昇 | 無料検索チェーンで単語ごとの投稿数＋反応量を測り、ステートファイルの移動基準値（履歴の中央値）と比較して倍率を計算し、new／急上昇／維持／下降中に判定。急上昇時は `【アラート】` 行も出す。タイマーに掛ければ継続追跡できる |
| watch-add / watch-check | アラート用キーワードを登録（最大20個）し、`watch-check` で登録キーワードをまとめて測定して急上昇だけを `【アラート】` とまとめ行で知らせる。外部への通知はしない |
| sentiment 感情分析 | コメント／検索結果の感情を日本語キーワード方式（外部 API なし）で肯定・否定・中立に集計。`sentiment <リンク\|キーワード>` のほか、`search` / `comments` の `--sentiment` でも付けられる。皮肉・文脈は読めないため目安。英語の投稿は中立になる |
| cache / エクスポート | `search` / `trends` / `hot` の成功結果をローカルにキャッシュ（検索30分・トレンド／hot 15分）。全チャンネル失敗時は最近のキャッシュを「キャッシュ」表示付きで返す。`cache` で一覧、`cache --clear` で削除。`search` / `trends` / `hot` / `watch` / `watch-check` / `sentiment` は `--export <path.md>` で Markdown 保存できる |

どんなX作業でも、実行する前に `status` でチャンネルマトリクスをまず確認できる。

## ルーティング規則（入力で判断し、推測しないこと）

1. ユーザーがx.comリンクを貼ったら → `read`。返信が欲しければ → `comments`。投稿者の最近の投稿が欲しければ → `scrape`。
2. ユーザーが「Xで人々が何を言っているか」と尋ねたら → `search`（無料優先チェーン。出力に実際のチャンネルと使ったプールを表記）。スクリプトチャンネルが全部死んでいたら事実を伝え、site:x.comウェブ検索で補い、出典を表記する。
3. 見つけた投稿をさらに深く見るとき：`search` で出た投稿リンクを `read`／`comments` で開き、全文と返信を読む。
4. ユーザーが「今何が話題か／Xトレンド／ホットなもの」と尋ねたら → `trends`（既定値：日本）。日本プラットフォームのホットリスト → `hot`。「この単語が話題になっている／上がっている」→ `watch`（連続で実行しないと急上昇は見えない。状態は ~/.xkit_ja_state.json）。決まったキーワードを繰り返し見守りたい → `watch-add` で登録して `watch-check` でまとめて確認する（急上昇は `【アラート】` 行で知らせる）。
5. ユーザーが投稿への反応の雰囲気（好意的か否定的か）を尋ねたら → `sentiment <リンク|キーワード>`、または `search` / `comments` に `--sentiment` を付ける。日本語キーワード方式の目安であることを伝える。
6. 結果をファイルに残したい → `search` / `trends` / `hot` / `watch` / `watch-check` / `sentiment` に `--export <path.md>` を付ける。

## チャンネル事実（2026-12-11実測、日本版基準）

- FxEmbed statusesは `with_replies=1` を必ず付けなければならない。付けないと上流から404が来る。たまに瞬間的な404の揺れがあるので一度リトライしてフォールバックする。
- FxEmbed search上流はかつて503「API limitations」が出た。安定しないので無料チェーンの3番目に置く。
- Nitter公開インスタンスはログインなしで本物のX検索をする。上流zedeus/nitterは2026-10-09にアーカイブ処理された（X法務書簡）。コミュニティインスタンスは毎月変わるので一時チャンネルとみなす。Xゲストインデックスは複数単語／演算子クエリに空の結果を多く返す（単語と中・韓クエリはすぐ通る）。そのためxkitはクエリ分解（単語に分けて検索、単語ごとのカバレッジスコア、全単語一致をfull-matchと判定）＋状態プローブキャッシュ（30分）＋cursorページネーションを使う。インスタンス一覧は `XKIT_NITTER_HOSTS` で上書きできる。
- SearXNG site:x.com：エンジングループ duckduckgo,mojeek,startpage,bing,yahooからx.comの実際の投稿を取る。インデックス基準なのでリアルタイムではない。クエリ言語自動検出（かな→ja、ハングル→ko、漢字→zh、スペイン語単語帳→es）が多地域スイッチ。韓／スペイン語は言語パラメータなしでは0件。ローカルインスタンス自動発見（127.0.0.1:8888/healthzプローブ）、自動起動可。2026-12-11の5言語実測で中／英／日／韓／スペイン語すべて実際の投稿が出た（件あたり7–9秒）。以前の直列チェーンは中国語だけだった。
- trends24.in 日本ページのスラッグは `japan` である（`jp` は404で確認済み）。ページはJSレンダリングのためHTML解析が空になる場合があり、その場合はFxEmbedグローバルトレンドへフォールバックする。
- hot日本ソース：Googleトレンド日本 RSS（`trends.google.com/trending/rss?geo=JP`、公開フィード、10件）、Yahoo!ニュース アクセスランキング（ランキングページのHTML解析。アンカー内の最長テキストノードをタイトルとする）、Googleニュース日本 RSS（公開フィード、30件）。いずれも2026-12-11にこの環境で実測済み。除外したソース：YouTube 日本の急上昇（Data APIキーが必要、ウェブページはJSレンダリング＋ボット対策）、Yahoo!リアルタイム検索（Next.jsページで静的なランキング抽出が不安定）、はてなブックマーク ホットエントリー（RSS 1.0公開フィードは200で取得可だが3ソースで十分なため未採用。名前空間付きRSSのため別パーサーが必要）。
- Xゲストトークン検索は死んでいる（adaptive／GraphQL検索エンドポイントはすべて404）。チャンネルとして使わない。
- XアカウントのCookieが必要なツール（twscrape、twikit、RSSHub keywordパス）はログイン禁止ルールと衝突するため使わない。

## 境界

- Xアカウントに絶対ログインせず、投稿・Cookieエクスポートをしない。公開チャンネルのみを使い、読み取り専用である。
- Grok／Weirは任意の有料プールチャンネルである。オンにしたら出力に実際のチャンネルと使ったプールを表記し、黙って置き換えない。
- 大量取得は速度を守る。逐次リクエスト、ページ間隔、1チャンネルが一度失敗したら次のチャンネルへ進み、リトライループはない。
- チャンネルが全部死んだら明確にエラーを知らせ、代替案を示す。投稿内容をでっち上げない。

## 巻き戻し

xkitは単一ファイルのスクリプトである。リポジトリディレクトリを消せば完全に除去され、システム設定には触れない。任意チャンネルは環境変数のみ読む。ファイルを使うのはtrends/watchとキャッシュだけ（既定値 ~/.xkit_ja_state.json、トレンド名・件数・watch履歴・登録キーワード・公開結果のキャッシュだけを保存し、パーミッション 0600、消せば初期化される。`cache --clear` でキャッシュだけ消せる）。ほかのコマンドはファイルを書かない（`--export` を付けたときだけ指定した Markdown ファイルを書く）。安全の詳細はREADME「安全説明」を見ること（明記された残存リスクひとつ：GrokチャンネルのツールブラックリストはMCPツールをカバーしない。気になるならGrokチャンネルをオンにしないこと）。
