# 12月5日〜12月12日の更新 — Cloud 実行・組織設定・複数ルート

> **対象ツール**: Codex CLI・Claude Code・GitHub Copilot（VS Code） ｜ **実行環境**: CLI / Cloud / IDE ｜ **対象読者**: 開発者・組織管理者 ｜ **最終更新**: 2026-12-12

2026年12月12日時点で、無人実行の停止条件、組織設定が読み込まれなかった場合の扱い、複数フォルダの指示の読み込み元に関わる更新を選びました。CLI 版の公開日は UTC、IDE は発表ページの表記です。

| 公開日 | 提供元・状態 | 運用で確認すること |
|---|---|---|
| 12月8日 UTC | Anthropic / Official / [Claude Code 2.1.340 正式版](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) | Gateway の `managed.require_loaded_settings` を有効にすると、組織設定を読み込んでいない Claude Code からのリクエストを拒否します。組織設定の配布と、Gateway がリクエストを受け付ける条件は別です。 |
| 12月9日 UTC | OpenAI / Official / [Codex CLI 0.175.0 正式版](https://github.com/openai/codex/releases/tag/rust-v0.175.0) | `codex exec --cloud` で Cloud タスクの開始・再開と JSON イベント出力ができます。旧 `codex cloud` と `codex apply` は削除されました。[Cloud 実行の移行先と停止条件](../codex/cloud.md) |
| 12月9日 UTC | OpenAI / Official / Codex CLI 0.175.0 正式版 | Codex は、Agent Plugin のルートの `plugin.json` にある OpenAI 固有の `extensions.com.openai.hooks` からフックを読み込み、既存のフック承認フローを適用します。Agent Plugins の共通項目になったわけではありません。[OpenAI の実装 PR](https://github.com/openai/codex/pull/65316) ／ [プラグインの可搬性](plugin-portability.md) |
| 12月9日 | Microsoft / Official / Experimental（[VS Code 1.150](https://code.visualstudio.com/updates/v1_150#_multi-root-workspace-support-experimental)） | ローカルの Agents window で複数フォルダ・Git リポジトリを扱えます。カスタム指示はワークスペースの既定フォルダからのみ読み込みます。[Editor Chat との違い](../copilot/multi-root.md) |
| 12月10日 UTC | Anthropic / Official / [Claude Code 2.1.345 正式版](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) | 組織管理の `sandbox` 設定に無効な値があっても無視する、という挙動ではなくなりました。値によってコマンドが制限されたり、起動が止まったりします。`claude doctor` はそのような値の多くを報告します。 |

本ガイドの提案として、組織設定はまずテスト端末で受信と起動を確認し、Gateway 側の拒否条件も別に検証します。複数リポジトリを開く場合は、各リポジトリの指示が全部読み込まれると想定せず、既定フォルダと差分を確認します。前週の更新は[11月28日〜12月5日の記事](agent-updates-2026-12-05.md)、Copilot CLI の programmatic tool calling は[12月11日掲載の記事](../copilot/programmatic-tool-calling.md)を参照してください。

製品の挙動は公式資料と照合しました。実機・管理画面は未検証です。
