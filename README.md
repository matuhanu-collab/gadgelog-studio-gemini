# ガジェログスタジオ！ for Gemini CLI

机と機器の寸法から、モニターの向き、机の余白、希望のサイズに近い商品を比べられる [ガジェログスタジオ！](https://studio.gadgelog.org/ai/) の拡張機能です。日本語で質問できます。

## インストール

Gemini CLI のターミナルで実行します。

```sh
gemini extensions install https://github.com/matuhanu-collab/gadgelog-studio-gemini
```

接続先と権限を確認し、インストール後に Gemini CLI を再起動します。`/extensions` で拡張機能、`/mcp` で接続を確認できます。スマホ向け Gemini アプリは対象外です。

## 質問例

- 「幅120cm、奥行き60cmの机に、幅61cm、高さ36cmの画面2台を1cm離して置きたい。横並びと片方を縦にした配置を3Dで見せて」
- 「幅120cm、奥行き60cmの机の左奥に、幅60cm、奥行き30cmの台座を置くと手前に何cm残る？」
- 「幅62cm以下で幅61cmに近い白いモニターを探して。寸法の差も知りたい」

1つ目の例では横並びは3cm足りず、片方を縦にすると22cm余ります。スタンドの幅や固定具、耐荷重は実物の仕様を確認してください。

## できること

| ツール | 結果 |
|---|---|
| `compare_monitor_layouts` | モニター2台の4通りの配置と、対応する3Dリンク |
| `check_desk_space` | 机の四辺の余白、機器の重なり、はみ出し |
| `search_desk_products` | 登録商品の寸法・色・形状、希望値との差、スタジオの確認リンク |

## 通信とプライバシー

接続先は `https://studio.gadgelog.org/mcp/` です。読み取り専用です。機器の寸法・位置と商品の検索条件を使い、スタジオのデータベースに入力内容を保存しません。氏名、住所、保存コードは送らないでください。

スタジオの接続は無料で、専用 API キーは不要です。Gemini CLI 自体の利用条件はご使用のアカウントでご確認ください。商品比較は価格、在庫、購入を扱いません。ブラウザで開くスタジオの商品画面には広告リンクを含む場合があります。

[接続テスト](https://studio.gadgelog.org/ai/#trial) ・ [利用条件とプライバシー](https://studio.gadgelog.org/privacy/) ・ [お問い合わせ](https://studio.gadgelog.org/contact/)

## アンインストール

```sh
gemini extensions uninstall gadgelog-gemini
```
