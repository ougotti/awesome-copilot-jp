# skills.sh — Agent Skills ディスカバリーサイト

> **対象ツール**: ツール横断（Claude Code・Codex・Cursor・OpenCode ほか） ｜ **実行環境**: CLI（ターミナル） ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-12-30

> [skills.sh](https://skills.sh/) は、Agent Skills を検索・発見・導入するための公開ポータルサイトです。[vercel-labs/skills](https://github.com/vercel-labs/skills) が提供する `npx skills` CLI と連携しており、個人・企業・コミュニティが公開したスキル集を一元的に参照できます。

> **発見ポータルであると同時に、ベンダー公式スキルの導入経路にもなっています。** AWS・Google・Microsoft が公開している公式スキル集は、いずれも README で `npx skills add` を導入手順として案内しています（[Skills 最新動向 8 節](../trends.md#ベンダー公式スキルの登場2026-09-時点)）。CLI の提供元が Vercel であることは変わりませんが、「コミュニティ向けのツール」という理解だけでは実態と合いません。宣言的に環境を再現したい場合は [APM](../trends.md#7-4-apm--宣言でチームの環境を再現する) という選択肢もあります。

> [!WARNING]
> **2026-12-21、人気の Skill と同じ名前の悪意のある Skill が、人気順の上位に大量に並んでいたことが公表されました。** 一覧から外されても、手元に入れたものは残ります。12 月に Skill を入れた方は [入れた Skill が悪意のあるものだったとき](malicious-skill-response.md) で入手元を確かめてください。これから入れるときも、人気順ではなく提供元の README のコマンドを使います。

## skills.sh とは

| 項目 | 内容 |
|------|------|
| **サイト** | [https://skills.sh/](https://skills.sh/) |
| **CLI** | `npx skills` （[vercel-labs/skills](https://github.com/vercel-labs/skills)） |
| **対応エージェント** | Claude Code、Codex、Cursor、OpenCode、Gemini CLI など。ツール別の配置先は[対応エージェント一覧](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)を参照 |
| **スキル形式** | `SKILL.md`（YAML フロントマター + Markdown 指示） |
| **ライセンス** | スキルごとに異なる（MIT が多数） |

Agent Skills とは `SKILL.md` ファイルを核とした、エージェントが動的に読み込む指示セットです。特定ツールへの統合手順、コーディング規約、ワークフロー、外部サービス連携など、エージェントの行動をタスク単位で拡張します。

---

## CLI の基本操作

```powershell
# スキルを検索する
npx skills find react

# リポジトリからスキルをインストールする
npx skills add vercel-labs/agent-skills

# 特定のスキルだけを選んでインストールする
npx skills add mattpocock/skills --skill grill-me --skill to-spec

# インストール済みスキルを確認する
npx skills list

# スキルを更新する
npx skills update

# スキルを削除する
npx skills remove web-design-guidelines
```

### エージェントとスコープを指定してインストール

```powershell
# Claude Code と Cursor にのみインストール
npx skills add vercel-labs/agent-skills -a claude-code -a cursor

# グローバル（全プロジェクト共通）にインストール
npx skills add mattpocock/skills -g

# インストールせず一時利用して Claude Code を起動する
npx skills use vercel-labs/agent-skills --skill web-design-guidelines --agent claude-code
```

> **2026-08 時点の CLI の変更**: スキル選択画面に**一括選択**が追加され、`--skill '*'` のワイルドカード指定では内部用スキルが除外されるようになりました。skills.sh のパックから導入する場合は、対象スキルが**あらかじめ選択された状態**で表示されます。`npx skills update` は、upstream に新しく追加されたスキルを提示します。対応エージェントには **Posit Assistant** と **MiniMax Code** が加わり、プライベートリポジトリの認証も強化されています。

> **2026-09 の CLI の変更（1.5.24〜1.7.0）**: CI やスクリプトから使うときの前提に関わる変更が続きました。
>
> - 確認プロンプトが必要なのに TTY がない環境では、**0 以外の終了コードで終わる**ようになりました（1.5.25）。CI ではプロンプトが出ないよう、`-y` と、`--skill`・`-a` による対象の指定を明示します
> - `npx skills add` に `--json` が加わり、結果を機械可読な形式で受け取れます（1.5.26）
> - GitLab や一般の git URL でも、**コミット SHA を ref に指定して導入**できるようになりました（1.5.24）。GitHub では従来から、tree URL（`https://github.com/<owner>/<repo>/tree/<ref>/...`）の ref で指定できます
> - Azure Repos の `/_git/` URL を git の取得元として解釈する修正が入りました（1.6.0）
>
> 現在の CLI は、プロジェクトに入れた Git のスキルの commit を `skills-lock.json` に記録し、`npx skills install` はその commit を取得します。`npx skills update` は記録を新しい commit へ進めます（2026-12-30 に[公式の説明](https://github.com/vercel-labs/skills#lock-file-content-hash)を確認）。**更新の対象から外して固定したい場合は、`gh skill` の `--pin` や APM の lock ファイル**を使います（[Skills 最新動向「5 つの仕組みの比較」](../trends.md#5-つの仕組みの比較)）。

### インストール先パス（代表例）

| スコープ | Claude Code | Codex |
|----------|------------|-------|
| プロジェクト | `.claude/skills/` | `.codex/skills/` |
| グローバル | `~/.claude/skills/` | `~/.codex/skills/` |

---

## 用途から選ぶ定番スキル

skills.sh のランキングは短期間で入れ替わります。ここでは**順位ではなく用途**で整理しています。掲載順に意味はありません。インストール数・順位・掲載件数といった変動値は本文に書かないため、「いま何が伸びているか」は [skills.sh](https://skills.sh/) で直接確認してください。

> 各スキルの説明は、**提供元リポジトリの README と `SKILL.md`**に基づきます（2026-08-22 確認。Vercel 公式スキル集のみ 2026-09-03 に再確認）。収録スキルは追加・削除されることがあります。

### 開発プロセスを整える

要件整理から実装・レビューまでの進め方を、エージェントに規律として与えるスキルです。**まとめて導入して流れごと変える**使い方が前提になります。

| 目的 | スキル | 提供元 | 導入 |
|------|-------|-------|------|
| 着手前に要件の抜けを潰す | `grill-me` | mattpocock/skills | `npx skills add mattpocock/skills --skill grill-me` |
| 会話を仕様にして Issue へ出す | `to-spec` | mattpocock/skills | `npx skills add mattpocock/skills --skill to-spec` |
| 仕様を依存関係付きのチケットへ分解する | `to-tickets` | mattpocock/skills | `npx skills add mattpocock/skills --skill to-tickets` |
| 仕様どおりに実装させる（TDD とレビューを内包） | `implement` | mattpocock/skills | `npx skills add mattpocock/skills --skill implement` |
| red-green-refactor を徹底する | `tdd` / `test-driven-development` | mattpocock/skills ／ obra/superpowers | `npx skills add mattpocock/skills --skill tdd` |
| 規約と仕様準拠を分けてレビューする | `code-review` | mattpocock/skills | `npx skills add mattpocock/skills --skill code-review` |
| 1 セッションに収まらない作業を地図にする | `wayfinder` | mattpocock/skills | `npx skills add mattpocock/skills --skill wayfinder` |
| 設計を質問で深掘りしてから実装させる | `brainstorming` | obra/superpowers | `npx skills add obra/superpowers` |
| 推測での修正をやめさせる | `systematic-debugging` | obra/superpowers | `npx skills add obra/superpowers` |

**→ 個々の解説は [mattpocock/skills](mattpocock-skills.md) ／ [superpowers](superpowers.md) を参照**

### Web・モバイルの品質を上げ、デプロイまでつなぐ

Vercel 公式の [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) は、まとめて導入して必要なものだけ残す使い方が向いています。

```powershell
npx skills add vercel-labs/agent-skills
```

| 目的 | スキル | 内容 |
|------|-------|------|
| React / Next.js の性能を直す | `react-best-practices` | ウォーターフォール排除・バンドルサイズ・再レンダリング最適化を 8 カテゴリで指導 |
| UI のアクセシビリティと UX を監査する | `web-design-guidelines` | aria-label・フォームバリデーション・アニメーション・ダークモードなどを点検 |
| デプロイ済みプロジェクトのコストを下げる | `vercel-optimize` | メトリクスを取得してから、指し示されたルートとファイルだけを調査する |
| 文書の書き方を揃える | `writing-guidelines` | Vercel の文書規約（ボイス・構造・コード例・タイポグラフィ） |
| ページ遷移アニメーションを実装する | `react-view-transitions` | `<ViewTransition>` / `addTransitionType` と App Router 統合 |
| boolean prop の増殖を止める | `composition-patterns` | Compound Components / State Lifting / 内部 Composition |
| React Native / Expo の性能を直す | `react-native-skills` | FlashList による仮想化・アニメーション・ネイティブナビゲーションなどを優先度付きの規約で指導 |
| 会話からそのままデプロイする | `deploy-to-vercel` | git 連携と CLI 認証の状態を判定してデプロイ経路を選び、プレビュー URL を返す |
| トークン認証で CLI を運用する | `vercel-cli-with-tokens` | `VERCEL_TOKEN` を環境変数から読み、デプロイ・環境変数・ログ・ドメインを操作する |

> **デプロイ系の 2 つは Vercel アカウントと認証情報が必要です。** `deploy-to-vercel` は対話ログイン、`vercel-cli-with-tokens` はアクセストークンを前提にした運用向けで、いずれも既定はプレビュー配信です。**本番へ反映する指示になっていないか**を実行前に確認してください。

> upstream の README では、`react-native-skills`・`deploy-to-vercel` が旧名の `react-native-guidelines`・`vercel-deploy-claimable` として紹介されています（2026-09-03 時点）。収録は入れ替わるため、導入時は `npx skills add vercel-labs/agent-skills` の選択画面か[リポジトリ](https://github.com/vercel-labs/agent-skills)で最新の一覧を確認してください。

### 文書・データを扱う

| 目的 | スキル | 提供元 | 導入 |
|------|-------|-------|------|
| Word・PDF・PowerPoint・Excel を生成／編集する | `docx` / `pdf` / `pptx` / `xlsx` | anthropics/skills | `/plugin install document-skills@anthropic-agent-skills` |
| Web 検索・スクレイピング・構造化抽出を足す | Firecrawl 公式プラグイン | Firecrawl | `npx -y firecrawl-cli@latest init --all --browser` |

**→ 文書処理スキルの詳細は [Anthropic 公式スキル](../claude-code/official-skills.md) を参照**

### 選ぶときの注意

- **入れるほど良いわけではありません。** カタログが膨らむとコンテキストを圧迫し、意図しないスキルが選ばれることもあります。使う分だけ有効にしてください
- **導入前に中身を読む。** `SKILL.md` はエージェントの振る舞いを書き換える指示です（[Skill / Plugin のセキュリティ](skill-security.md)）

---

## スキル形式（SKILL.md の構造）

```yaml
---
name: my-skill
description: このスキルが何をするか、いつ使うかを記述する
---
# スキルタイトル

エージェントへの指示をここに書く。

## 手順
1. まず〇〇を確認する
2. 次に〇〇を実行する

## 制約
- 〇〇はしない
- 必ず〇〇を確認してから進む
```

YAML フロントマターに `name` と `description` を設定するだけで、`npx skills` で発見・インストール可能なスキルになります。

---

## 自分でスキルを作る

```powershell
# カレントディレクトリに SKILL.md テンプレートを生成する
npx skills init

# サブディレクトリに新しいスキルを作成する
npx skills init my-custom-skill
```

チームのコーディング規約・デプロイ手順・レビュー基準などを `SKILL.md` に書き、リポジトリで管理することで、チーム全員が同じスキルを使えます。

---

## 他のスキル集との比較

| | **skills.sh 掲載スキル全般** | **[mattpocock/skills](mattpocock-skills.md)** | **[obra/superpowers](superpowers.md)** |
|--|--------------------------|-----------------------------------------------|----------------------------------------|
| 主眼 | 用途別に特化した単機能スキル | 開発プロセス全体を小さなSkillで構成 | SDLCの規律を自動強制するフレームワーク |
| 選び方 | 目的に応じて個別インストール | 開発フロー改善にまとめて導入 | 強制的な規律が必要な場合に導入 |
| カスタマイズ | コピーして自由に改変できる | コピーして改変しやすい | Iron Lawで動作を制約する |

---

## 参考リンク

- [skills.sh](https://skills.sh/) — スキルの検索・発見ポータル
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — `npx skills` CLI リポジトリ
- [vercel-labs/skills releases](https://github.com/vercel-labs/skills/releases) ／ [#1439](https://github.com/vercel-labs/skills/pull/1439) — 1.5.24〜1.7.0 の変更と、コミット SHA 指定での導入（2026-09-06〜09-17）
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — Vercel 公式スキル集
- [mattpocock/skills 日本語解説](mattpocock-skills.md) — 実務エンジニア向け開発プロセス Skills
- [obra/superpowers 日本語解説](superpowers.md) — SDLC フレームワーク
- [Anthropic 公式スキル](../claude-code/official-skills.md) — docx / pdf / pptx / xlsx 等の文書作成スキル
- [Skill / Plugin のセキュリティ](skill-security.md) — 導入前に何を確認するか
- [Skills 最新動向](../trends.md) — skills.sh を含む Agent Skills エコシステムの概要

---

> **注意**: 本ページに記載のスキルは、各リポジトリのオーナーが提供するものです。Anthropic・Vercel・OpenAI・GitHub がすべてのスキルの動作やセキュリティを保証するものではありません。導入前に各スキルの内容を必ず確認してください。
