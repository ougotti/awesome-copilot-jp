# 11月28日〜12月5日の更新 — エージェントの接続先と承認

> **対象ツール**: Claude Code・Codex CLI・GitHub Copilot ｜ **実行環境**: CLI / IDE / Cloud ｜ **対象読者**: 開発者・チーム管理者 ｜ **最終更新**: 2026-12-05

定期実行や無人実行を設定するときは、どこから外部サービスへ接続し、どの設定や承認が効くかを確認します。ここでは2026年12月5日時点の未掲載差分を扱います。公開日は発表ページの表記、CLI リリースは UTC です。[12月1日・2日のCLI更新](agent-updates-2026-12-03.md)は別記事にまとめています。

| 公開日 | 提供元・状態 | 確認する変更 |
|---|---|---|
| 11月30日 | GitHub / Official / 定期実行は Preview、組み込み MCP 連携は GA | Copilot for JetBrains で定期タスクを作成できます。組み込み MCP サーバー連携の GA は JetBrains IDE 2026.1 以降が対象です。[Copilot ガイドの対応条件](../copilot/README.md#jetbrains2026-11-30-定期実行と組み込み-mcp) ／ [GitHub Changelog](https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/) |
| 12月3日 UTC | Anthropic / Official / [Claude Code 2.1.335 正式版](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) | `claude mcp add --web` はリモート MCP を claude.ai 側のコネクタとして登録する入口です。ローカルの Claude Code 設定は変更しません。 |
| 12月3日 UTC | Anthropic / Official / [Claude Code 2.1.336 正式版](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) | Enterprise Admin Console から適用される設定に、既に保存されていたものも含めて hooks と status line が加わりました。また、claude.ai が受け付けない `bin/` 内のファイルについて、`claude plugin validate` は警告し、`--strict` では失敗します。 |
| 12月4日 UTC | OpenAI / Official / [Codex CLI 0.174.0 正式版](https://github.com/openai/codex/releases/tag/rust-v0.174.0) | `codex exec` は新規セッションで構成済みの承認設定を使い、再開・fork では保存された承認ポリシーと承認の担当を引き継ぎます。対話による承認が必要な要求は拒否します。また、署名付きのリモート Plugin アーカイブは、インストール・更新時にダイジェストと署名を確認してから展開します。 |
| 12月4日 UTC | Anthropic / Official / [Claude Code 2.1.337 正式版](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) | 対話型ターミナルの `/plugin install` に Git アドレスを直接指定して導入できるようになりました。組織で使う場合は、配布元を事前に確認してください。 |

## 運用に当てはめる

- **MCP の登録先を選ぶ。** `--web` は対応プランで claude.ai にサインインし、HTTPS のサーバーを登録する場合に使います。接続元は Anthropic 側です。Team / Enterprise では所有者が組織に追加し、メンバーが接続します。端末側の設定に追加する、またはスコープ・ヘッダー・OAuth オプションを指定するなら `--transport http` を使います。[Anthropic の登録手順と提供条件](https://code.claude.com/docs/en/mcp#add-a-connector-from-your-terminal)
- **既存設定と無人実行を点検する。** Enterprise Admin Console に保存済みの hooks は、CLI の更新後に適用される点を踏まえ、対象のテスト端末で確認します。Codex の定期処理では、新規実行と再開を分けて試し、人の承認を必要とする操作が拒否された場合に処理結果を見落とさないようにします。
- **Plugin の導入経路を分けて確認する。** Git アドレスから直接導入できること、claude.ai に配布できること、署名済みアーカイブが検証に通ることは別の条件です。配布先での検証に加え、提供元と同梱の hooks・MCP を確認します。[Skill / Plugin のセキュリティ](skill-security.md)

機能の説明は公式資料に基づきます。確認手順は本ガイドの提案で、実機・管理画面では検証していません。
