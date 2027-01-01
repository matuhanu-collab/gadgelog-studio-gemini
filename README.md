# ガジェログスタジオ！ for Gemini CLI

モニターを2台並べると、机の左右に何cm残るでしょうか。[ガジェログスタジオ！](https://studio.gadgelog.org/) の読み取り専用MCPに接続すると、日本語で寸法を伝えて余白を比較し、対応する配置をブラウザで3D表示できます。

Compare monitor layouts, check desk clearances and find products by size and color. This Gemini CLI extension connects to a read-only MCP server and returns links to 3D previews.

ガジェログ編集部 ｜ [接続テスト](https://studio.gadgelog.org/ai/#trial) ｜ [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=gadgelog)

## 3Dで比べる

> 奥行き60cmの机に、幅610mm・高さ360mmのモニターを2台、10mm離して置きたい。机幅120cmと140cmで、横並びの余白を比べて。120cmで右を縦にした場合も見せて。

| 机幅と配置 | 必要幅 | 天板の中央に置いたとき | 3Dプレビュー |
| --- | ---: | --- | --- |
| 120cm・横並び | 1,230mm | 左右各15mmはみ出す | [120cmで開く](https://studio.gadgelog.org/editor/#layout-1200x600-610-610-10-360-360-0) |
| 140cm・横並び | 1,230mm | 左右各85mm余る | [140cmで開く](https://studio.gadgelog.org/editor/#layout-1400x600-610-610-10-360-360-0) |
| 120cm・右を縦に | 980mm | 左右各110mm余る | [縦置きで開く](https://studio.gadgelog.org/editor/#layout-1200x600-610-610-10-360-360-1) |

横並びの必要幅は610＋10＋610＝1,230mmです。120cmの机では合計30mm不足し、140cmでは170mm余ります。枠を含む本体寸法を使ってください。台座の奥行きは別途確認してください。

## Gemini CLIにインストール

Googleは[Antigravity CLIへの移行](https://geminicli.com/)を案内しています。以下はGemini CLIで拡張とStreamable HTTPを利用できる環境向けです。スマホのGeminiアプリにはインストールできません。

[拡張の設定](./gemini-extension.json)で接続先と権限を確認し、ターミナルで実行します。

```sh
gemini extensions install https://github.com/matuhanu-collab/gadgelog-studio-gemini
```

再起動後に `/extensions` で拡張、`/mcp` でツールを確認します。削除には `gemini extensions uninstall gadgelog-gemini` を使います。

## MCPに直接接続する

接続先は `https://studio.gadgelog.org/mcp/` です。スタジオの接続は無料で専用APIキーは不要です。各CLIやAIサービスの利用条件は提供元で確認してください。拡張を導入済みの場合は二重に追加する必要はありません。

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

2027年1月1日に公式手順を確認しました。Codex CLI 0.154.0では一時環境で設定の追加・取得・削除まで確認しました。Claude CodeとGemini CLIの実行、および各CLIからのツール呼び出しは未確認です。

## 3つのツールの使い分け

- `compare_monitor_layouts` は2台の横並び、右または左の縦置き、上下2段を比較します。高さを省略すると16対9で推定します。3D表示できない条件は `blocked_reason` を確認してください。
- `check_desk_space` は天板の左奥を原点として、1〜12点の長方形の余白・重なり・はみ出しを調べます。120×60cmの机の左奥に60×30cmの台座を置くと手前の余白は30cmです。高さ方向の干渉は判定できません。
- `search_desk_products` で白い27型を探す例は `{"kind":"monitor","style":"27インチ","color":"白","width_mm":610,"max_width_mm":620}` です。[候補例を3Dで確認](https://studio.gadgelog.org/editor/#product-monitor-302)。候補には色違いも含まれるため、型番・色・スタンド寸法をメーカー仕様で確認してください。

## 結果の読み方とプライバシー

回転の可否、耐荷重、アームの固定条件、配線の余裕は未確認です。3Dの台座やアームは実物と形状や色が異なる場合があります。必要な寸法が分からない場合は実測値かメーカーの仕様を確認してください。

ツールは寸法・位置や検索条件をスタジオへ送信します。氏名・住所・保存コード・認証情報は入力しないでください。価格・在庫の確認、注文、決済、保存内容の書き換えは扱いません。商品画面には広告リンクが含まれる場合があります。

[利用条件とプライバシー](https://studio.gadgelog.org/privacy/) ｜ [お問い合わせ](https://studio.gadgelog.org/contact/)
