# Claude Code ガイド

> **対象ツール**: Claude Code ｜ **実行環境**: CLI（ターミナル） ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-11-30

[Claude Code](https://docs.anthropic.com/ja/docs/claude-code/overview) は Anthropic が提供するターミナルベースのコーディングエージェントです。GitHub Copilot が IDE 内のインライン補完に特化しているのに対し、ファイルシステム全体を横断する複雑なタスクをこなせるエージェントとして設計されています。

## このディレクトリのドキュメント

| ドキュメント | 内容 |
|-------------|------|
| **[接続できないときの切り分け](connection-diagnostics.md)** | API の接続診断と、ログイン情報を保存できなかったときの確認方法。 |
| **[組織プランで既定がオンに変わるとき](default-changes-2027-01.md)** | 2027 年 1 月に Team / Enterprise で既定が変わる 4 機能の期限と、オフのまま残す操作。 |
| **[作業を断る・別のモデルに替わるとき](../dev-methods/agent-refusals.md)** | 安全の自動判定で止まったときの見分け方、`switchModelsOnFlag`、`claude -p` での検出。 |
| **[デスクトップアプリが手元のデータを送っていたとき](../dev-methods/desktop-app-data-sent.md)** | チャットのタイトルなどが外部へ送られていた件の対象（デスクトップアプリ内の Claude Code を含む）と、計測を止める環境変数の違い。 |
| **[カスタマイズ機能](basics.md)** | CLAUDE.md、Agent Skills、カスタムコマンド、サブエージェント、フック、MCP と、その使い分け |
| **[MCP サーバーの Skill を使う](../dev-methods/use-mcp-skills.md)** | 対話型ターミナルでの呼び出し方、版ごとの承認、表示されないときの確認方法。 |
| **[Mods](mods.md)** | 2.1.287 で加わった、Claude Code の内部で動くプラグイン。フックとの違い、動く場所、導入前の確認、`allowManagedModsOnly` などの組織での止め方 |
| **[コマンド一覧（付録）](commands.md)** | 組み込みスラッシュコマンド、バンドルスキル、キーボードショートカットのスナップショット |
| **[Anthropic 公式スキル](official-skills.md)** | [anthropics/skills](https://github.com/anthropics/skills) 収録スキル（docx / pdf / pptx / xlsx 等）の詳細解説 |

---

## 主な機能

| 機能 | 概要 | いつ使うか |
|-----|------|----------|
| **CLAUDE.md** | プロジェクトの前提・規約を記述するファイル | 常に効かせたい前提がある |
| **Agent Skills** | 必要なときに自動で読み込まれる作業手順 | 繰り返す手順を標準化したい |
| **カスタムコマンド** | `.claude/commands/` の Markdown をコマンド化 | 手動で呼ぶ定型処理がある |
| **サブエージェント** | 役割を分離した補助エージェント | 観点を分けて並行作業したい |
| **フック（Hooks）** | `PreToolUse` / `PostToolUse` / `Stop` 等の自動実行 | 必ず挟みたい処理がある |
| **MCP 連携** | GitHub、PostgreSQL、Slack などの外部ツール統合 | 外部サービスへ接続したい |
| **プラグイン** | 上記をまとめて配布・更新する単位（Marketplace 経由） | チーム標準の拡張一式を配りたい |
| **Mods** | プラグインが Claude Code の内部で動き、画面描画やツール呼び出しまで書き換える仕組み（2.1.287〜） | ペイン・独自コマンドを足したい。**入れる前に信頼境界の確認が要る** |

**→ 使い分けの判断表と設定方法は [カスタマイズ機能](basics.md) を参照**
**→ 組み込みコマンドの一覧は [コマンド一覧（付録）](commands.md) を参照**

> **2026-10 時点のトピック**: Claude Code 2.1.287（2026-10-01）で **Mods** が加わりました。Skill・フック・MCP が Claude Code の外側から働くのに対し、mod は**利用者の権限で内側から動くコード**で、sandbox の外にあります。入れる前の確認と組織での止め方は [Mods](mods.md) を参照してください。
>
> **2026-08 時点のトピック**: プラグイン Marketplace が GitLab（nested subgroup を含む）に対応し、`claude plugin validate` が `SKILL.md` の frontmatter エラーを報告するようになりました。サブエージェントの fork も既定で有効です。一方、マルチベンダー共通仕様の [Agent Plugins 1.0.0](../trends.md#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準) に Claude Code は現時点で対応を表明していません（[詳細](basics.md#agent-plugins-100-との関係)）。

---

## Anthropic 公式スキル

[anthropics/skills](https://github.com/anthropics/skills) は Anthropic が公開している Claude 用スキルのリポジトリです。Word・PDF・PowerPoint・Excel などのドキュメント処理スキルや、生成アート・MCP サーバービルドなど 17 種類のスキルが収録されています。

### カテゴリ別スキル一覧

| カテゴリ | スキル | 主な機能 |
|---------|-------|---------|
| **ドキュメント処理** | docx / pdf / pptx / xlsx | Word・PDF・PowerPoint・Excel の自動生成・編集・変換 |
| **クリエイティブ** | algorithmic-art / canvas-design / frontend-design / theme-factory | アート・デザイン・UI の生成 |
| **開発・技術** | claude-api / mcp-builder / webapp-testing / web-artifacts-builder | API 開発・MCP 構築・Web テスト |
| **エンタープライズ** | brand-guidelines / doc-coauthoring / internal-comms / slack-gif-creator / skill-creator | 組織コミュニケーション・カスタムスキル作成 |

### インストール方法（Claude Code）

```bash
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

**→ 全スキルの詳細は [official-skills.md](official-skills.md) を参照**

---

## クイックスタート

```bash
# Claude Code のインストール
npm install -g @anthropic-ai/claude-code

# プロジェクトに CLAUDE.md を生成
claude
/init
```

---

## 参考リンク

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/ja/docs/claude-code/overview) — Claude Code の使い方
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic 公式 Claude スキルリポジトリ

## 関連ドキュメント

- [mattpocock/skills](../dev-methods/mattpocock-skills.md) / [superpowers](../dev-methods/superpowers.md) — Claude Code で使える開発プロセス改善スキル（ツール横断）
- [金融サービス向けスキル](../business/financial-services.md) — Claude 系ツールで使える金融・経理業務向けエージェント
- [ツール間の用語対照表](../../README.md#ツール間の用語対照表) — 「Skills」「Agents」がツールごとに何を指すかの整理
