# ガジェログスタジオ！ for Gemini CLI

白い座卓で仕事をしたい。幅120cmの机にモニター2台を置いてゲームをしたい。この拡張は [ガジェログスタジオ！](https://studio.gadgelog.org/) の読み取り専用MCPに接続します。日本語で希望を伝えると、部屋や手持ちの機器を含む配置案をブラウザで開けます。

Get a 3D desk plan, compare monitor layouts, check desk clearances and find products by size and color. This Gemini CLI extension connects to a read-only MCP server and returns links to 3D previews.

ガジェログ編集部 ｜ [接続テスト](https://studio.gadgelog.org/ai/#trial) ｜ [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=gadgelog) ｜ [接続先](https://studio.gadgelog.org/mcp/)

## 1.2.0 で机全体を3Dにする

> 座卓で白に統一したデスク構成が見たい。モニターは1台。候補と3Dリンクも教えて。

[3Dで完成した配置を確認できます](https://studio.gadgelog.org/editor/#plan-1~floor,1000,600,380,16,f4f4f2,plain,401,0,30,790,0,0,0~3200,3200,2400,160,f1eee7,bdbb86,plaster,tatami,none,600,600~monitor,611.6,60.5,358.8,0,-180,efefec,302,0,desk,stand,340,5.5,100~keyboard,447.7,136,31.6,-40,167,f4f4f2,202,0,desk~mouse,56,98,34.3,260,186,efefec,102,0,desk)。幅120cmで黒いゲーム環境にしたいときは、[モニター2台の配置](https://studio.gadgelog.org/editor/#plan-1~chair,1200,700,720,25,242424,plain,0,0,530,1190,101,0,0~3200,3200,2400,160,999da1,80776e,plaster,oak,none,600,600~monitor,531,57,345.2,-270.5,-230,242424,101,0,desk,stand,400,3.9,100~monitor,531,57,345.2,270.5,-230,242424,101,0,desk,stand,400,3.9,100~keyboard,447.7,136,31.6,-40,217,242424,201,0,desk~mouse,56,98,34.3,260,236,242424,101,0,desk~gamepad,148,105,60.2,-486,232.5,313237,201,0,desk~desktop,211,490.4,414,775.5,0,27282c,201,0,floor)も試せます。どちらも `suggest_desk_layout` の実行例です。

手持ちの機器は `owned_items` に指定し、購入候補から外せます。登録IDは `search_desk_products` が返す `model_id` を使います。型番が分からなければ種類や実測寸法を伝えます。条件を満たす商品がないときの汎用3Dモデルは、購入候補を示すものではありません。

### HTTP API から同じ配置を開く

```sh
curl -sS https://studio.gadgelog.org/mcp/suggest.php -H 'Content-Type: application/json' -d '{"mode":"floor","color":"white","monitor_count":1}'
```

JSONの `studio_url` を開きます。未指定条件の仮定は `assumptions`、要確認事項は `questions`、設置の目安は `fit`、購入候補は `purchase_candidates` に入ります。[全4ツールの入力と結果](https://studio.gadgelog.org/ai/tools.json) ｜ [OpenAPI](https://studio.gadgelog.org/mcp/openapi.php)

## 3Dで比べる

> 奥行き60cmの机に、幅610mm・高さ360mmのモニターを2台、10mm離して置きたい。机幅120cmと140cmで、横並びの余白を比べて。120cmで右を縦にした場合も見せて。

| 机幅と配置 | 必要幅 | 天板の中央に置いたとき | 3Dプレビュー |
| --- | ---: | --- | --- |
| 120cm・横並び | 1,230mm | 左右各15mmはみ出す | [120cmで開く](https://studio.gadgelog.org/editor/#layout-1200x600-610-610-10-360-360-0) |
| 140cm・横並び | 1,230mm | 左右各85mm余る | [140cmで開く](https://studio.gadgelog.org/editor/#layout-1400x600-610-610-10-360-360-0) |
| 120cm・右を縦に | 980mm | 左右各110mm余る | [縦置きで開く](https://studio.gadgelog.org/editor/#layout-1200x600-610-610-10-360-360-1) |

横並びの必要幅は610＋10＋610＝1,230mmです。120cmの机では合計30mm不足し、140cmでは170mm余ります。モニターの枠を含む本体寸法で計算しています。台座が収まるかどうかは別途確認してください。

## Gemini CLIにインストール

Googleは[Antigravity CLIへの移行](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)を案内しています。以下はGemini CLIを引き続き利用でき、拡張とStreamable HTTPに対応する環境向けです。スマホのGeminiアプリにはインストールできません。

[拡張の設定](./gemini-extension.json)で接続先と権限を確認し、ターミナルで実行します。

```sh
gemini extensions install https://github.com/matuhanu-collab/gadgelog-studio-gemini
```

[配布ZIP](https://studio.gadgelog.org/ai/gemini.zip) から導入する場合は、展開先で `gemini extensions install ./gadgelog-gemini` を実行します。どちらか一方を選びます。

再起動後に `/extensions list` で拡張、`/mcp` でツールを確認します。拡張を削除する場合は `gemini extensions uninstall gadgelog-gemini` を実行します。

### 既存の接続を更新する

接続先とサーバー名は同じです。MCPに直接接続済みなら再登録は不要です。再接続または再起動後にツール一覧を読み直し、`suggest_desk_layout` を含む4件が表示されるか確認します。ブラウザのサイトツールは対応環境でページを再読み込みしてください。

GitHubからインストールした拡張自体を更新する場合は、次を実行してGemini CLIを再起動します。ZIPから導入した場合は、導入時に指定したフォルダを新版に入れ替えてから更新します。

```sh
gemini extensions update gadgelog-gemini
```

## MCPに直接接続する

拡張を導入済みの環境では、同じ接続先を二重に追加する必要はありません。使用するCLIのコマンドだけを実行してください。接続先は `https://studio.gadgelog.org/mcp/` です。スタジオの接続は無料で、専用APIキーは不要です。各CLIやAIサービスの料金・利用条件は提供元にご確認ください。

### [Codex CLI](https://developers.openai.com/codex/mcp/)

```sh
codex mcp add gadgelog-studio --url https://studio.gadgelog.org/mcp/
codex mcp get gadgelog-studio
```

### [Claude Code](https://code.claude.com/docs/en/mcp)

```sh
claude mcp add --transport http gadgelog-studio https://studio.gadgelog.org/mcp/
claude mcp list
```

### [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/)

```sh
gemini mcp add --transport http gadgelog-studio https://studio.gadgelog.org/mcp/
gemini mcp list
```

### [Antigravity CLI](https://antigravity.google/docs/mcp/)

```sh
agy mcp add --type http gadgelog-studio https://studio.gadgelog.org/mcp/
agy mcp list
```

2027年1月1日に各社の公式手順と[Gemini拡張の導入方法](https://geminicli.com/docs/extensions/)を確認しました。Codex CLI 0.154.0では一時環境で設定の追加・取得・削除まで確認しました。ほかのCLIのコマンド実行と、各CLIからの実際のツール呼び出しは未確認です。

## 4つのツールの使い分け

- `suggest_desk_layout` は椅子・座卓・立ち作業・ベッド・ソファなどの条件に合う配置を提案し、全体を復元できるURLを返します。
- `compare_monitor_layouts` は2台の横並び、右または左の縦置き、上下2段を比較します。高さを省略すると16対9で推定します。3D表示に対応しない条件では `blocked_reason` を確認してください。
- `check_desk_space` は天板の左奥を原点として、1〜12点の長方形の余白・重なり・はみ出しを調べます。幅120cm・奥行き60cmの机の左奥に幅60cm・奥行き30cmの台座を置くと、手前の余白は30cmです。高さ方向の干渉は判定できません。
- `search_desk_products` は登録商品を比較します。たとえば白い27型を探すときは、`kind` に `monitor`、`color` に `白`、希望の本体幅 `width_mm` に `610`、上限 `max_width_mm` に `620` を指定できます。27型は画面の対角寸法です。候補には色違いも含まれるため、型番・画面サイズ・色・スタンド寸法をメーカー仕様で確認してください。

## 結果の読み方とプライバシー

幅が収まっても、回転の可否、耐荷重、アームの固定条件、配線の余裕は未確認です。3Dの台座やアームは仮のモデルで、実物と形状や色が異なる場合があります。必要な寸法が分からない場合は実測値かメーカーの仕様を確認してください。

配置リンクには寸法や手持ちの区別が含まれ、リンクを知る人は復元できます。公開ギャラリーへの自動登録はありません。ツールは寸法・位置や検索条件をスタジオへ送信します。氏名・住所・保存コード・認証情報を入力しないでください。価格・在庫の確認、注文、決済、保存内容の書き換えは扱いません。ブラウザで開く商品画面には広告リンクが含まれる場合があります。

[利用条件とプライバシー](https://studio.gadgelog.org/privacy/) ｜ [お問い合わせ](https://studio.gadgelog.org/contact/)
