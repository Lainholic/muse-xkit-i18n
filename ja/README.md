# muse-xkit-ja — ログインなしでXを読む無料ツール（日本版、Muse用）

> **フォーク案内：** このプロジェクトは [Jonnyhlkw/muse-xkit](https://github.com/Jonnyhlkw/muse-xkit) を日本ユーザー向けに変えたフォークで、韓国版フォーク（muse-xkit-ko）をベースにしている。原本の著作権は原作者Jonnyhlkwにあり、ライセンスはMITである（LICENSEファイルはそのまま維持）。原本の `hot` コマンドが見ていた中国プラットフォーム（微博・知乎・抖音など）を日本プラットフォームに替え、トレンドの既定地域を日本に替え、ドキュメントと出力メッセージを日本語に移した。GitHubには上げていないローカルフォークである。

AIエージェントがXを無料で読む。X APIキーも、アカウントのCookieも不要。投稿の全文読み、返信を見る、アカウントのタイムライン取得、キーワード検索をコマンドひとつずつ使える。すべての機能の背後には複数の公開チャンネルへつながるフォールバックチェーン（FxEmbed、Nitter公開インスタンス、ローカルSearXNG、RSSHub、ブラウザで直接読む）があり、1チャンネルが死んだら自動で次のチャンネルへ進む。`status` コマンドで全チャンネルの状態を一度に確認できる。Python 3標準ライブラリだけを使う。外部依存はない。

## 14つのコマンド

```bash
python3 scripts/xkit.py status                                  # チャンネル状態マトリクス
python3 scripts/xkit.py read <x.com投稿リンク>                  # 投稿の全文を読む
python3 scripts/xkit.py comments <リンク> [--count 20] [--pages 5] [--sentiment] # 返信を読む（ページネーション全体）
python3 scripts/xkit.py scrape <ハンドル> [--count 20] [--json]   # アカウントのタイムラインを取得
python3 scripts/xkit.py search "<検索語>" [--count 10] [--export <path.md>] [--sentiment] # キーワード検索
python3 scripts/xkit.py trends [--region japan] [--count 20] [--export <path.md>] # Xトレンド（順位変動付き、既定地域：日本）
python3 scripts/xkit.py hot [google-trends|yahoo-news|google-news-jp] [--export <path.md>] # 日本プラットフォームのホットリスト
python3 scripts/xkit.py watch <キーワード...> [--count 20] [--export <path.md>] # キーワード急上昇の追跡
python3 scripts/xkit.py watch-add <キーワード...>               # アラート用キーワードを登録（最大20個）
python3 scripts/xkit.py watch-list                              # 登録キーワードの一覧
python3 scripts/xkit.py watch-remove <キーワード...>            # 登録キーワードを削除
python3 scripts/xkit.py watch-check [--count 20] [--export <path.md>] # 登録キーワードをまとめて測定し急上昇をアラートで知らせる
python3 scripts/xkit.py sentiment <x.comリンク|検索キーワード> [--count 20] [--export <path.md>] # コメント／検索結果の感情分析
python3 scripts/xkit.py cache [--clear]                         # ローカルキャッシュの確認／削除
```

すべてのコマンドは最後に `[xkit] channel=... elapsed=...` を出力し、今回実際にどのチャンネルを使い、どれだけ掛かったかを知らせる。

## チャンネルチェーン（無料優先）

| 機能 | チャンネルチェーン（順に試し、失敗したら次へ） |
|---|---|
| read 投稿を読む | FxEmbed v2 status → FxEmbed v1 → 任意のsyndicationヘルパー → ブラウザで直接読む |
| comments 返信を読む | FxEmbed /2/conversation（cursorページネーション）→ ブラウザで直接読む |
| scrape タイムライン | FxEmbed statuses（with_replies=1、ページネーション）→ 任意のRSSHub → 失敗をはっきり知らせる |
| search 検索 | Nitter公開インスタンス（本物のX検索）∥ ローカルSearXNG site:x.com 2系統を並列（Nitterの全単語一致が鮮度と統計を守り、SearXNGは部分一致より優先、6秒の猶予）→ FxEmbed search → 任意のGrok x_search → 任意のWeir → ウェブ検索。Nitter側は状態プローブ＋キャッシュ＋クエリ分解＋ページネーションを使う。SearXNG側はローカルインスタンス自動発見（自動起動可）、クエリ言語自動検出（中／英／日／韓／スペイン語実測済み） |
| trends トレンド | trends24.in 日本ページ（`japan`スラッグ、投稿数付き。JSレンダリングのため解析が空になる場合はFxEmbedグローバルへフォールバック）→ FxEmbed /2/trendsグローバル。毎回スナップショットをステートファイルに保存し、▲/▼/NEWと外れた項目を出力 |
| hot ホットリスト | google-trends：Googleトレンド日本 RSS公開フィード / yahoo-news：Yahoo!ニュース アクセスランキングページ / google-news-jp：Googleニュース日本 主要ニュース RSS公開フィード |
| watch 急上昇の追跡 | 無料検索チェーンで単語ごとの投稿数＋反応量を測り、ステートファイルの移動基準値（履歴の中央値）と比較して倍率を計算し、new／急上昇／維持／下降中に判定。急上昇時は `【アラート】` 行も出す。ステート既定値 `~/.xkit_ja_state.json`（`--state` や `XKIT_STATE` で変更可）。タイマーに掛ければ継続追跡できる |
| watch-add / watch-list / watch-remove / watch-check | アラート用キーワードを登録・一覧・削除し、`watch-check` で登録キーワードをまとめて測定して急上昇だけを `【アラート】` とまとめ行で知らせる（最大20個） |
| sentiment 感情分析 | コメント／検索結果の感情を日本語キーワード方式（外部 API なし）で肯定・否定・中立に集計。`sentiment <リンク\|キーワード>` のほか、`search` / `comments` の `--sentiment` でも付けられる |
| cache キャッシュ | 検索・トレンド・hot の成功結果をローカルに保存（検索30分・トレンド／hot 15分）。全チャンネル失敗時は最近のキャッシュを「キャッシュ」表示付きで返す。`cache` で一覧、`cache --clear` で削除 |
| エクスポート | `search` / `trends` / `hot` / `watch` / `watch-check` / `sentiment` は `--export <path.md>` で結果を Markdown ファイルへ保存できる（拡張子がなければ `.md` を付ける） |

## Museへのインストール

muse-xkit-jaはMuse用スキルパッケージである（原本はMuse実測で使用可）。ほかのスキルディレクトリをサポートするエージェントフレームワークもSKILL.mdどおり使える。スクリプトファイル名は `scripts/xkit.py`、コマンド名はそのままxkitである。

**Museにインストール：**

```bash
cp -r ~/workspace/muse-xkit-ja ~/workspace/custom-skills/muse-xkit-ja
```

日本版はまだGitHubに上げていないローカルフォークなので、原本アドレスでクローンすると日本版ではなく原本（中国ホットリスト）がインストールされる。ローカルフォルダをコピーしてインストールすること。

`~/workspace/custom-skills/` に入れるとMuseがSKILL.mdのfrontmatter（name + description）でこのスキルを認識する。インストール後、コマンドひとつで確認する。

```bash
python3 ~/workspace/custom-skills/muse-xkit-ja/scripts/xkit.py status
```

チャンネルマトリクス（fxembed／nitterなどの行にOK）が見えればインストール完了である。そのあとMuseに「このX投稿を読んで」「Xで人々が何を言っているか」と言えば、スキルルーティングどおりコマンドを呼ぶ。

**任意チャンネルをオンにする（設定しなくても無料チャンネルは動く）：**

- **SearXNG検索**：自分で運用するSearXNGにJSON出力をオンにし、`XKIT_SEARXNG_URL=http://127.0.0.1:8888` を設定する（未設定なら127.0.0.1:8888を自動探索し、`XKIT_SEARXNG_START_CMD` が指す開始スクリプトでプロセスがないときに一度自動起動し、`XKIT_SEARXNG_AUTOSTART=0` で自動起動を切る）。インデックス基準なのでリアルタイムではなく、Nitterと並列の検索2系統のひとつである。エンジングループはduckduckgo,mojeek,startpage,bing,yahooを推奨し、Tor socks5hで出ると地域カバレッジが最も広い。
- **RSSHubフォールバック**：自分で運用するRSSHubに `XKIT_RSSHUB_URL=http://127.0.0.1:1200` を設定する。scrapeの主チャンネルが失敗したら自動でこちらへ進む。
- **Grok x_search**：Grok CLIをインストールしてログインすると自動探索でオンになる。自分のGrokサブスクリプションプールを使う。無料チャンネルが全部死んだときだけ使う。
- **Weir x-search**：自分で用意したWeir CLIとポイントで `XKIT_WEIR_CMD=<パス>` を設定する。同様に最後のフォールバックである。
- **Torリトライ**：自分のマシンにTorがあれば `XKIT_TOR_PROXY=127.0.0.1:9050` を設定する。直接接続が失敗したら経路を変えて一度だけ再試行する。

## クイックスタート（スキルインストールなしでスクリプトだけすぐ実行）

必要なもの：Python 3.8以上、curl。pipでインストールするものはない。

```bash
cd ~/workspace/muse-xkit-ja
python3 scripts/xkit.py status
python3 scripts/xkit.py search "AI agents" --count 5
python3 scripts/xkit.py read https://x.com/jack/status/20
```

任意チャンネルは環境変数でオンにする（設定しなくてもスキップされ、無料チャンネルはそのまま動く）。

| 環境変数 | 役割 |
|---|---|
| `XKIT_SEARXNG_URL` | ローカルSearXNGアドレス（JSON出力が必要）。SearXNG検索をオンにする（未設定なら127.0.0.1:8888を自動探索） |
| `XKIT_SEARXNG_START_CMD` | SearXNG開始スクリプトのパス。プロセスがないときに一度自動起動する（`XKIT_SEARXNG_AUTOSTART=0` で切る） |
| `XKIT_STATE` | trends/watchステートファイルのパス（既定値 `~/.xkit_ja_state.json`） |
| `XKIT_RSSHUB_URL` | RSSHubアドレス。scrapeのRSSHubフォールバックをオンにする |
| `XKIT_TOR_PROXY` | SOCKS5プロキシ（例：127.0.0.1:9050）。直接接続失敗時にもう一度試す |
| `XKIT_NITTER_HOSTS` | ユーザー指定のNitterインスタンス一覧（カンマ区切り）。内蔵の循環一覧を上書きする |
| `XKIT_WEIR_CMD` | Weir CLIのパス（有料ポイントチャンネル、自分で用意） |
| `XKIT_SYNDICATION_CMD` | syndication投稿読みヘルパーのパス（自分で用意） |

Grokチャンネル自動探索：自分のマシンにGrok CLIがインストールされ、ログインされているときだけオンになる。自分のGrokサブスクリプションプールを使う。

## チャンネル事実（2026-12-11実測）

- **FxEmbed** statusesは `with_replies=1` を必ず付けなければならない。付けないと上流から404が来る。たまに瞬間的な404があるので一度リトライする。FxEmbed search上流はかつて503「API limitations」が出た。安定しないので無料チェーンの3番目に置く。
- **Nitter** 公開インスタンスはログインなしで本物のX検索をする。上流zedeus/nitterは2026-10-09にアーカイブ処理された（X法務書簡）。コミュニティインスタンスは毎月変わるので一時チャンネルとみなす。Xゲストインデックスは複数単語／演算子クエリに空の結果を多く返す（単語と中・韓クエリはすぐ通る）。そのためxkitはクエリ分解（単語に分けて検索、単語ごとのカバレッジスコア、全単語一致がfull-match）＋状態プローブキャッシュ＋cursorページネーションを使う。インスタンス一覧は `XKIT_NITTER_HOSTS` で変えられる。
- **SearXNG** site:x.comは検索エンジンインデックス基準なのでリアルタイムではない。話題を把握して投稿を探すのに使い、`read` で深く入る。クエリ言語自動検出（かな→日、ハングル→韓、漢字→中、スペイン語単語帳→スペイン語）が多地域スイッチである。2026-12-11の5言語実測で中／英／日／韓／スペイン語すべて実際の投稿が出た（件あたり7–9秒）。以前の直列チェーンは中国語だけだった。
- **trends24.in 日本ページ**のスラッグは `japan` である（`jp` は404で確認済み）。ページはJSレンダリングのためHTML解析が空になる場合があり、その場合はFxEmbedグローバルトレンドへフォールバックする。
- **hot日本ソース**：Googleトレンド日本 RSSは2026-12-11実測で200応答を出した（公開フィード、10件）。Yahoo!ニュース アクセスランキングはランキングページのHTMLを解析する（ページ構造の変更やボット対策で不安定になる場合がある）。Googleニュース日本 RSSは公開フィードである（30件）。
- **Xゲストトークン検索は死んでいる**：ゲストトークンは有効化されるが検索エンドポイントがすべて404で、ゲスト検索がX上流で塞がれた。チャンネルとして使わない。
- アカウントのCookieが必要なツール（twscrape、twikit、RSSHub keywordパス）は一切使わない。ログイン禁止はこのプロジェクトの絶対ルールである。

## 除外した日本ソース（理由付き）

- **YouTube 日本の急上昇**：Data APIキーが必要で、ウェブページはJSレンダリングにボット対策があるため除外。
- **Yahoo!リアルタイム検索**：Next.jsページで静的なランキング抽出が不安定なため除外。
- **はてなブックマーク ホットエントリー**：RSS 1.0公開フィードは200で取得できることを確認したが、3ソースで十分なため未採用。名前空間付きRSSのため別パーサーが必要になる。
- **原本の中国プラットフォーム**（微博・知乎・抖音など）はnewsnow公開APIで読んだが、日本にはそれに相当する公開ホットリストAPIがないためプラットフォームごとの直接取得に替えた。

## ルール

- 読み取り専用：どんなXアカウントにもログインせず、投稿・いいね・フォロー・Cookieエクスポートをしない。
- 逐次リクエスト。1チャンネルが一度失敗したら次のチャンネルへ進み、リトライループはない。速度を守る。
- 結果には実際のチャンネル名を付ける。チャンネルが全部死んだら明確にエラーを知らせ、代替案を示す。内容をでっち上げない。

## 安定性：キャッシュとフォールバック強化

FxEmbed search は 503 が常態化し、Nitter も間欠的に死ぬ。そのため次の対策を入れた。

- **ローカルキャッシュ**：`search` / `trends` / `hot` の成功結果をステートファイル内に保存する（検索30分、トレンド／hot 15分、全体50件まで）。全チャンネルが失敗したときは最近のキャッシュを「キャッシュ：○分前・出典：…」と明示して返す。キャッシュがないときだけエラーになる。`cache` で一覧、`cache --clear` で削除できる。`status` の末尾にもキャッシュ件数と登録キーワード件数を出す。
- **FxEmbed search の再試行**：`search` と `watch` の FxEmbed search は 503／失敗時に 2 秒待って 1 回だけ再試行する（リトライループではなく 1 回限り）。
- **Nitter プール**：従来どおり状態プローブ＋30分キャッシュ＋健全なインスタンス優先で、死んだインスタンスは次回から後回しにする。

## キーワード watch アラート

```bash
python3 scripts/xkit.py watch-add ミューズ AI        # 登録（最大20個）
python3 scripts/xkit.py watch-list                   # 一覧
python3 scripts/xkit.py watch-check --count 5        # 登録キーワードをまとめて測定
python3 scripts/xkit.py watch-remove AI              # 削除
```

`watch` / `watch-check` は初回を基準値として記録し、2回目以降は基準値の中央値と比較する。投稿数が基準値の 2 倍以上（かつ 5 件以上）などで「急上昇」と判定したときは `【アラート】「キーワード」が急上昇しています：…` 行を出し、`watch-check` の最後にアラートまとめ行も出す。外部への通知（メール・メッセージ送信など）はしない。出力を見て知る方式である。

## Markdown エクスポート

```bash
python3 scripts/xkit.py search "ミューズ" --count 5 --export /tmp/search.md
python3 scripts/xkit.py trends --count 10 --export /tmp/trends.md
python3 scripts/xkit.py hot yahoo-news --export /tmp/hot.md
python3 scripts/xkit.py watch-check --export /tmp/watch.md
python3 scripts/xkit.py sentiment "ミューズ" --export /tmp/sentiment.md
```

取得日時・出典・件数を見出しに付け、結果を Markdown で保存する。親ディレクトリがなければ作る。指定したパスに既存ファイルがあっても確認なしで上書きする。

## 感情分析（日本語キーワード方式・外部 API なし）

```bash
python3 scripts/xkit.py sentiment https://x.com/jack/status/20 --count 20
python3 scripts/xkit.py sentiment "ミューズ" --count 10
python3 scripts/xkit.py search "ミューズ" --count 10 --sentiment
python3 scripts/xkit.py comments https://x.com/jack/status/20 --sentiment
```

引数が x.com リンク／ツイートIDならその投稿への返信を、それ以外ならキーワード検索結果を分析する。日本語の肯定語（好き・最高・ありがとう・感動など）と否定語（最悪・ひどい・残念・炎上など）の出現回数だけで肯定・否定・中立に分け、件数と割合、肯定例・否定例を最大 3 件ずつ出す。長い語から先に数えるため「大好き」を「好き」と二重に数えない。皮肉・文脈は読めないため、あくまで目安である。英語の投稿は日本語キーワードに当たらないため中立になる。

## AIエージェント用

このリポジトリは `SKILL.md`（name + description frontmatter付き）を直接持っている。Museの `~/workspace/custom-skills/muse-xkit-ja` にコピーすればスキルとして認識される（原本はMuse実測で使用可）。エージェントがSKILL.mdを読めば、ルーティング規則どおり14つのコマンドを呼ぶ。

## 安全説明

原本プロジェクトは意味単位の安全監査（単位レビュー＋独立再検査）を経て毎ラウンド修正したと述べており、現在の保護装置は次のとおりである（日本版も同じコードベースである）。

- リダイレクトはhttpsだけを許可し、元のホストへだけ行く。リクエスト前に検証する（SSRFで内部網を突くことを防ぐ）。
- 応答本文5MB上限＋全体時間制限（子プロセスで取得し、ゆっくり流れる応答は殺す）。
- サーバーが返したフィールドはすべて浄化する。投稿本文とチャンネル通過出力は `<untrusted_post>` で信頼できないデータであることを示し、表示自体も抜け出さないよう防ぐ。アカウント名、投稿ID、メディアと結果URLは形式を検証してからだけ出力する。
- Grok検索チャンネル：クエリ単語を文字通りのテキストに限定し、Grokセッションはツールブラックリスト（シェル／ファイル修正／ファイル読み取り／ウェブ取得など禁止）＋既定の権限モードで実行する。残るリスク：ブラックリストはGrok CLIが今後追加するツールをカバーしない。GrokセッションにMCPツールが接続されていれば、注入されたクエリが一覧にないツールに理論上届く場合がある。気になるならGrokチャンネルをオンにしないこと（既定の無料チェーンはGrokに依存しない）。
- trends/hot/watchチャンネル：対象ホストをコードに固定する（api.fxtwitter.com、trends24.in、trends.google.com、news.google.com、news.yahoo.co.jp）。region/platformパラメータはホワイトリスト／形式検証を通し、返されたタイトル・リンク・数字はすべて浄化して形式を検証してからだけ出力する。ステートファイルはトレンド名と件数、watch の履歴、登録キーワード、検索・トレンド・hot のキャッシュ（公開結果のみ）だけを保存し、原子書き込み（一時ファイル＋置換、パーミッション 0600）をし、壊れれば自動で空の状態に落ちる。キャッシュは最大 50 件で、期限切れ（検索30分・トレンド／hot 15分）は使わない。
- `_decode_html()` のフォールバックは日本語向けに `euc-jp` / `shift_jis` を使う（韓国版の名残は修正済み）。

## ライセンス

MIT。原本の著作権はJonnyhlkwにある。チャンネルはすべて外部公開サービス（FxEmbed、Nitterインスタンス、SearXNG、RSSHub、Googleトレンド／ニュース RSS、Yahoo!ニュース）なので可用性は上流の状況によって変わる。各サービスとXの規約を守り、公開内容の読み取りにだけ使うこと。
