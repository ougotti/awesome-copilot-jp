# 12月12日〜12月19日の更新 — 可搬フック・MCP Skills・dotfiles・JSONL

> **対象ツール**: GitHub Copilot・Claude Code・Codex ｜ **実行環境**: CLI / IDE / Cloud ｜ **対象読者**: エンジニア・組織の導入担当 ｜ **最終更新**: 2026-12-19

Plugin のフックや個人の設定を別の環境へ持ち運べるようになりました。一方、持ち運べる形式と、移行先でどこまで使えるかは別です。CLI の出力を集計する場合も、出力が増えたことと実行権限が広がったことを区別します。

| 公開日 | 提供元・状態 | 変わったこと |
|---|---|---|
| 12-16 | Agent Plugins プロジェクト / Published（仕様）、GitHub / GA（CLI 正式版） | Agent Plugins 1.1.0 が可搬フックを規定。Copilot CLI 1.0.128 が 1.1 に対応。 |
| 12-18 UTC（12-19 JST） | Anthropic / GA（Claude Code の機能） | MCP サーバーが配る Skills が Claude Code 2.1.353 で正式提供。 |
| 12-17 | GitHub / 提供開始（GA・Preview の明記なし） | 個人の Skills・custom agents・instructions を dotfiles 経由で Copilot のクラウドセッションに同期。 |
| 12-15 UTC（12-16 JST） | OpenAI / GA（CLI 正式版） | Codex CLI 0.178.0 の `codex exec --json` が追加の実行イベントと警告の識別情報を出力。 |

## P0: 配布・接続の手順を見直す

- **Agent Plugins 1.1**: Skills と MCP に加えて、ルートの `hooks.json` を使えるようになりました。Copilot CLI 1.0.128 の対応には MCP の profiles と extensions も含まれます。既存のクライアント固有フックが自動で移行するわけではありません。配布側は `plugin.json` の `$schema` を確認し、受け取り側は対象版とイベントの対応、承認・サンドボックスの設定をクライアントごとに確認します。[可搬性の判定手順](plugin-portability.md) ／ [公式仕様](https://agent-plugins.org/specification) ／ [Vercel の発表](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents) ／ [Copilot CLI 1.0.128](https://github.com/github/copilot-cli/releases/tag/v1.0.128)
- **Claude Code の MCP Skills**: GA になったのは Claude Code の製品機能です。MCP 拡張仕様や VS Code の Copilot の提供段階とは別です。利用前にモデル・接続方法・組織設定を確認します。一部のクラウドセッションは対応しますが、`claude -p`、Agent SDK、GitHub Actions は対象外です。[Claude Code・VS Code の利用手順](use-mcp-skills.md) ／ [Claude Code 2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) ／ [公式の対応環境](https://code.claude.com/docs/en/mcp#where-mcp-skills-are-supported)

## P1: クラウドの設定とログ集計を確認する

- **Copilot Cloud の dotfiles**: リポジトリ直下に `.copilot/` を置き、個人の設定で同期を有効にします。クラウドサンドボックスへコピーされるのは `.copilot/` だけでなく**リポジトリ全体**です。リポジトリの選択は Codespaces と共有されますが、Copilot は `install.sh` などを実行しません。秘密情報・ログ・セッションデータを含めず、環境を選べる場合は Actions ではなく Cloud で確認します。[GitHub の発表](https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/) ／ [設定手順](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/personalize-cloud-sessions)
- **Codex CLI の JSONL**: 出力に従来見えなかったツール呼び出し、フックのプロンプト、サブエージェントの動作が追加されます。警告は既存の `error` 型にも `severity: "warning"` が付くため、`type` だけで失敗扱いしていた集計を見直します。開始だけで完了がないツール呼び出しもあり得るので、行数や開始件数をそのまま成功件数にしないでください。[Codex CLI 0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0) ／ [出力の変更内容](https://github.com/openai/codex/pull/66906)

公式仕様・文書・リリースノートを 2026-12-19 に確認しました。各製品の実機試験は行っていません。
