# 12月1日・2日のCLI更新で変わったレビューとツール実行

> **対象ツール**: GitHub Copilot CLI・Claude Code・Codex CLI ｜ **実行環境**: CLI ｜ **対象読者**: 開発者・リポジトリ管理者 ｜ **最終更新**: 2026-12-03

掲載日は12月3日です。以下の公開日は日本時間で、各製品の正式リリースを対象にしています。

| 公開日（JST） | 製品・バージョン | チームで確認したい変更 |
|---|---|---|
| 12月1日 | [GitHub Copilot CLI 1.0.118](https://github.com/github/copilot-cli/releases/tag/v1.0.118) | 起動前に `COPILOT_ALLOW_PROCESS_SPAWN=0` を設定すると、CLI のランタイムによる子プロセス起動を禁止できる。シェルコマンドや Git の起動も対象になる。 |
| 12月2日 | [Claude Code 2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) | ローカルの `/code-review` が、コミット済みの変更ファイルの上位フォルダにある `REVIEW.md` も読む。 |
| 12月2日 | [Codex CLI 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) | 対応する同期フックでは `onFailure` に `block` を指定できる。`PreToolUse` のチェックに失敗したときは、対象ツールの実行を止める。 |
| 12月2日 | [GitHub Copilot CLI 1.0.119](https://github.com/github/copilot-cli/releases/tag/v1.0.119) | 設定で **Change session directory** ツールを有効にすると、セッション中にツールの作業先を別の既存ディレクトリへ移せる。移動時にはプロジェクト設定を再読込しない。 |

## 手元の開発に当てはめる

**パッケージ別のレビュー基準を使う。** たとえば `packages/payments/REVIEW.md` に「金額計算を変えたら端数処理のテストを確認する」と書くと、その配下のコミット済み変更を Claude Code でローカルレビューするときに参照される。GitHub 上の PR レビューで基準を変更する場合は、利用するサービスがどのブランチの指示を読むかも確認する。[クラウドレビューの指示ファイルと参照元](review-instructions.md)

**チェックを実行できなかったときの扱いを決める。** Codex でツールの実行前に必須チェックを置く場合は、対応する同期コマンドフックまたは同期 MCP ツールフックに `onFailure: "block"` を設定する。導入時は、テスト用のチェックを意図的に失敗させ、後続ツールが実行されないことを確かめる。Copilot CLI の子プロセス起動禁止を使う場合は、必要な Git 操作やテストもそのセッションから起動できなくなる点を先に確認する。

**作業先を切り替える。** Copilot CLI で別リポジトリへ移ったとき、ツールの作業ディレクトリと、セッションが読み込んでいるプロジェクト設定は別々に確認する。移動先の設定を適用して作業したい場合は、そのリポジトリで新しいセッションを開始する。

製品の挙動は上表の公式リリースノートに基づきます。確認例は本ガイドの提案で、実機試験は行っていません。
