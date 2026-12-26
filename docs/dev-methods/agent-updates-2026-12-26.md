# 12月19日〜26日の更新 — 承認・ファイル転送・長時間タスク

> **対象ツール**: Codex・Claude Code・GitHub Copilot ｜ **実行環境**: CLI / IDE / Chat UI（Claude デスクトップアプリの発表範囲のみ） ｜ **対象読者**: エンジニア・組織の導入担当 ｜ **最終更新**: 2026-12-26

CLI や IDE から外部の処理を任せるときに見直したい更新です。特に、**操作を許す条件、誰が承認を判断するか、処理が完了したか**は別々に確認します。

| 公開日 | 提供元・状態 | 変更点 |
|---|---|---|
| 2026-12-23 | OpenAI / Official / GA（Codex CLI 0.180.0） | 対象の `workspace-write` セッションで、承認要求のレビュー担当の既定が自動レビューになる。 |
| 2026-12-22 JST（12-21 UTC） | Anthropic / Official / Preview（公式ガイドでは Beta。送信機能） | Claude Code 2.1.354 のリリースノートにコネクタとのファイル送受信が掲載された。送信の条件は公式ガイドで別途確認する。 |
| 2026-12-23 | OpenAI / Official / GA（Codex CLI 0.180.0） | 対応する MCP サーバーの長時間タスクを追跡し、進捗を表示する。 |
| 2026-12-24 | GitHub / Official / Preview（Automations）、GA（Assisted approvals） | Copilot for JetBrains で cron 起動と実行停止を追加。承認支援の GA は別の変更。 |

## P0: 承認の担当と、外部に送るファイルを確認する

- **Codex の承認レビュー担当**: 0.180.0 では、担当を明示しておらず、OpenAI の既定または認識対象の API エンドポイントを使い、Guardian が有効で、承認ポリシーが Guardian に対応し、実効権限が `workspace-write` の場合に自動レビューが既定になります。明示した担当や管理ポリシーは引き続き尊重されます。人の判断が必要なローカルの `codex exec` では、管理ポリシーを確認したうえで `--approvals-reviewer user` を指定できます。担当の変更は、サンドボックスの範囲や、すべての操作を無条件で許可する設定とは別です。[リリースノート](https://github.com/openai/codex/releases/tag/rust-v0.180.0) ／ [既定の条件](https://github.com/openai/codex/pull/68884) ／ [CLI の指定](https://github.com/openai/codex/pull/68935)
- **Claude Code のコネクタ転送**: 公式ガイドが説明する送信の対象は、CLI または VS Code の対話型ローカルセッションと対応コネクタです。組織プランでは通常、Owner の設定が必要です。コネクタごとの初回送信には確認が出ますが、Google Drive・Gmail・Microsoft 365 は独自のファイルツールを使い、この初回確認と組織のアップロード設定の例外です。2 回目以降も毎回この確認が出るとは限りません。実ファイルを扱う前に、送信先と対象ファイルを確認します。2.1.354 のリリースノートにはデスクトップでの送受信もありますが、送信ガイドの対象と一律には扱いません。[リリースノート](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) ／ [送信の条件と初回確認](https://code.claude.com/docs/en/mcp#file-transfer-requirements)

## P1: 進捗・完了・停止を区別する

- **Codex の MCP Tasks**: MCP 接続で Tasks 対応を確認できた場合、Codex はタスクを返すツール呼び出しを追跡し、完了結果を返します。TUI と `codex exec` で進捗が見えますが、途中経過や入力待ちは成功の印ではありません。連携側の記録でも、進捗、最終結果、タイムアウトや中止を区別します。[リリースノート](https://github.com/openai/codex/releases/tag/rust-v0.180.0) ／ [タスクの実装](https://github.com/openai/codex/pull/68372) ／ [進捗通知](https://github.com/openai/codex/pull/68972)
- **Copilot for JetBrains**: Preview の Automations で cron による定刻起動と、実行詳細からの停止が可能になりました。これは JetBrains 向けの発表で、GitHub.com のリポジトリ共有型 Automations と同じ実行環境や設定を前提にしません。初回は無害なタスクで、予定時刻・実行先・停止の反映を確認します。同日の Assisted approvals の GA と、MCP サーバーがフォームや URL で追加の入力を求める機能（elicitation）は、Automations の GA やツール実行の自動許可を意味しません。[GitHub の発表](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)

Claude の組織プランで MCP サーバーの Skill の既定が変わる件は、[別の記事](../claude-code/default-changes-2027-01.md)にまとめています。上記の公式資料は 2026-12-26 に確認しました。各製品の実機試験は行っていません。
