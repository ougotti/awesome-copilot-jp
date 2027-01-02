# MCP Inspector v1 のサポート終了と v2 への移行

> **対象ツール**: MCP Inspector ｜ **実行環境**: CLI（Web クライアントでの表示にも言及） ｜ **対象読者**: MCP サーバー開発者・CI 運用者 ｜ **最終更新**: 2027-01-02

MCP Inspector の起動コマンドが同じでも、v1 と v2 では設定ファイルと終了判定が違います。古い手順を移す際は、**Node.js、接続先を選ぶ設定、失敗時の終了コード**の順で確認してください。

| 日付 | 提供元・状態 | 変更点 |
|---|---|---|
| 2027-01-01（終了日） | MCP プロジェクト / Official / サポート終了 | v1 のセキュリティ修正も終了。最終版 [1.0.11](https://github.com/modelcontextprotocol/inspector/releases/tag/1.0.11) は 1月1日 UTC（日本時間1月2日）公開。`v1-latest` で取得できてもサポート対象ではない。 |
| 2027-01-02 | MCP プロジェクト / Official / GA（正式版） | [2.22.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.22.0) で HTTP 応答を読み込む上限と、Web クライアントが JSON を展開して表示する深さの上限を追加。 |

## P0: v2 で最初に確認すること

| 確認箇所 | v2 の扱い |
|---|---|
| Node.js | 2.22.0 の要件は `^22.23.4`、`^24.22.1`、`>=26.12.1` のいずれか。先に `node --version` と [package.json の要件](https://github.com/modelcontextprotocol/inspector/blob/2.22.0/package.json)を照合する。 |
| サーバーの定義 | 既存の設定を変更せず検証するなら `--config`、Inspector が編集する一覧を指定するなら `--catalog`。CLI では `--server` で対象の定義を選べる。 |
| CI の終了判定 | たとえばツールの `isError: true` は v2 の CLI では終了コード `5`。単に接続できたこととテストが成功したことを分ける。Skills 検証の終了コードは[別表](skills-over-mcp.md#5-server-を作る側の最小の確認)を参照。 |

開発環境の PowerShell で、既存の `mcp.json` に `dev-server` という信頼できる開発用の定義がある場合、まずツール一覧で接続先を確認できます。`dev-server` は例なので、自分の定義名に置き換えてください。

```powershell
npx @modelcontextprotocol/inspector@2.22.0 --cli --config ./mcp.json --server dev-server --method tools/list
```

モード・引数順・その他の終了コードは[公式移行ガイド](https://github.com/modelcontextprotocol/inspector/blob/main/docs/v1-to-v2-migration.md)と[CLI リファレンス](https://github.com/modelcontextprotocol/inspector/blob/2.22.0/clients/cli/README.md)を参照してください。

## P1: Inspector の上限とサーバーの失敗を切り分ける

2.22.0 では、HTTP の成功応答やストリームの各イベントは既定で 16 MB、エラー応答などは既定で 4 MB までです（[リリースノート](https://github.com/modelcontextprotocol/inspector/releases/tag/2.22.0)の表記、展開後）。また Web クライアントで入れ子が深い結果が省略表示される場合があります。表示が短くなったことと、MCP サーバーが短い結果を返したことは区別します。大きな応答が業務上必要なら、まず開発環境で応答の内訳を確認し、必要に応じてサーバー側で結果を分割できるか検討します。

信頼できる開発用サーバーで大きな応答が想定どおりの場合は、Web の **Server Settings → Max Response Size**、または CLI・TUI の `--max-response-size <mb>` で必要な分だけ上限を変更できます。CLI の指定範囲は 1〜256 MB です。この設定は応答の読み込み用で、Web の JSON 表示の深さとは別です。

公式資料は 2027-01-02 に確認しました。Inspector を起動した実機試験は行っていません。
