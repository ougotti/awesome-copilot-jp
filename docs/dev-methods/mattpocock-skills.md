# mattpocock/skills - 実務エンジニア向け Agent Skills

> **対象ツール**: ツール横断（Claude Code ほか Agent Skills 対応ツール） ｜ **実行環境**: CLI（ターミナル） ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-12-01

> [mattpocock/skills](https://github.com/mattpocock/skills) は、TypeScript教育者として知られる **Matt Pocock** 氏が実務で使うAgent Skills集です。「vibe coding」ではなく、要件の認識合わせ、仕様化、TDD、デバッグ、設計、レビューといったソフトウェア開発の基本を、小さく組み合わせ可能なSkillとしてエージェントへ与えます。

## このリポジトリの特徴

- Claude Code、Codexなど、Agent Skills形式に対応するコーディングエージェントで利用できる
- 巨大な開発フレームワークではなく、目的ごとに分割されたSkillを組み合わせる
- **ユーザー呼び出し**のSkillが処理を編成し、**モデル呼び出し**のSkillが再利用可能な規律を提供する
- `skills.sh` から編集可能なコピーとして導入する方法と、Claude Codeの管理プラグインとして購読する方法がある

> [!NOTE]
> 2026年7月時点では、以前の `to-prd` / `to-issues` を中心とした構成から、`to-spec` / `to-tickets` / `implement` / `wayfinder` などへ発展しています。

---

## インストール

### Agent Skills対応エージェント

```powershell
npx skills@latest add mattpocock/skills
```

導入時に `setup-matt-pocock-skills` を選択し、対象リポジトリで一度実行します。Issue tracker、トリアージ用ラベル、文書の保存先を設定します。

### Claude Codeプラグイン

Claude Code の公式マーケットプレイスに収録されているため、**マーケットプレイスの追加は不要**です。

```text
/plugin install mattpocock-skills@claude-plugins-official
```

シェルから導入する場合：

```powershell
claude plugin install mattpocock-skills@claude-plugins-official
```

| 導入方法 | 特徴 |
|----------|------|
| `npx skills` | プロジェクトへコピーされ、自分向けに編集できる。Codexなどにも導入可能。更新は `npx skills update` で任意のタイミングに取り込む |
| Claude Codeプラグイン | 読み取り専用の管理された一式として更新を自動で追従する |

### Codex プラグイン

```powershell
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

プラグインは Codex の起動時に更新されます。同じエージェントに `npx skills` でも導入するとスキルが重複するので、導入方法を一つ選びます。[作者の導入手順](https://github.com/mattpocock/skills#installation-30-second-setup)

---

## 設計思想：4つの失敗モード

| 失敗モード | 問題 | 対応 |
|------------|------|------|
| **Misalignment** | 開発者の意図とエージェントの理解がずれる | `grill-me` / `grill-with-docs` で着手前に質問を重ねる |
| **Excessive Verbosity** | 用語が揃わず説明が長くなる | `CONTEXT.md` とドメインモデルで共通言語を作る |
| **Broken Code** | 実行時のフィードバックがなく壊れたコードを作る | `tdd` / `diagnosing-bugs` で検証ループを回す |
| **Architectural Decay** | 高速な変更で設計の劣化も加速する | `to-spec` / `codebase-design` / `improve-codebase-architecture` を使う |

---

## Engineering Skills

### ユーザー呼び出し

ユーザーが明示的に起動し、複数の作業を編成するSkillです。

| Skill | 用途 |
|-------|------|
| **ask-matt** | 現在の状況に適したSkillや進め方を案内する |
| **grill-with-docs** | 深掘り質問を行い、用語集、`CONTEXT.md`、ADRも更新する |
| **triage** | Issueを役割ベースの状態機械でトリアージする |
| **improve-codebase-architecture** | コードベースの改善候補をHTMLレポートで示し、対象を深掘りする |
| **setup-matt-pocock-skills** | Issue tracker、ラベル、文書構成をリポジトリへ設定する |
| **to-spec** | 現在の会話を仕様へ整理し、Issue trackerへ公開する |
| **to-tickets** | 計画や仕様を、依存関係を持つtracer-bullet型チケットへ分解する |
| **implement** | 仕様やチケットを実装し、合意した境界でTDDとコードレビューを回す |
| **implement-spec** | 仕様全体を1本の**統合ブランチ**へ実装する。チケットを依存関係のタスクグラフとして扱い、着手可能なチケット（frontier）ごとに実装用サブエージェントを並列に動かし、最後に `code-review` で仕上げる |
| **wayfinder** | 1セッションでは収まらない大規模作業を調査チケットの地図にする |
| **retro** | コーディングセッションを振り返り、エージェントの**環境**（ファイルへの案内、自動チェック、コーディング規約、AGENTS.md などの指示ファイル、ツールの効率、情報へのアクセス）の改善候補を重大な順に示す |

### モデル呼び出し

ユーザーからの明示指定に加え、タスクに合えばモデルが自動選択できるSkillです。

| Skill | 用途 |
|-------|------|
| **prototype** | 設計上の問いに答えるため、使い捨ての実行可能プロトタイプを作る |
| **diagnosing-bugs** | 再現→最小化→仮説→計測→修正→回帰テストの順で診断する |
| **research** | 信頼度の高い一次情報を調査し、引用付きMarkdownとして記録する |
| **tdd** | red-green-refactorを垂直スライス単位で進める |
| **domain-modeling** | 用語、境界条件、エッジケースを通してドメインモデルを更新する |
| **codebase-design** | 小さなインターフェースの背後に多くの振る舞いを持つ深いモジュールを設計する |
| **code-review** | StandardsとSpecの2軸を別々にレビューする |
| **pr** | PR本文の型。変更を伝える最小の図（疑似コード・呼び出しツリー・ファイルツリー・Mermaid・diff）による Summary、Before / After の Evidence、Merge Danger（一方通行か引き返せるか、影響範囲）の3節で書く |
| ~~**resolving-merge-conflicts**~~ | **2026-09-24 に削除**（v1.3.0 でアーカイブ、後継なし）。以前は merge / rebase の競合を、両側の意図と一次情報から hunk 単位で解決していた。説明は [docs/engineering](https://github.com/mattpocock/skills/blob/main/docs/engineering/resolving-merge-conflicts.md) に参考として残っている |
| **wizard** | 人手でしかできない手順（インフラ準備、資格情報やCIシークレットの設定、1回限りの移行）を対話型のbashウィザードとして生成する |

---

## Productivity Skills

### ユーザー呼び出し

| Skill | 用途 |
|-------|------|
| **grill-me** | 計画や設計の意思決定を、分岐が解決するまで質問で詰める |
| **handoff** | 現在の会話を、別エージェントが継続できるhandoff文書へ圧縮する |
| **teach** | ディレクトリを状態保存に使い、複数セッションで概念を教える |
| **to-questionnaire** | 自分だけでは決められない判断を、答えられる相手へ渡すMarkdownの質問票にする |
| **wait-what** | 相手の説明が腑に落ちなかった瞬間に使い、`CONTEXT.md` の語彙で噛み砕いて言い直させる |

### モデル呼び出し

| Skill | 用途 |
|-------|------|
| **grilling** | `grill-me` / `grill-with-docs` / `triage` / `wayfinder` / `improve-codebase-architecture` が共通利用する深掘り質問ループ |
| **writing-for-agents** | Skill・AGENTS.md / CLAUDE.md など、エージェントが読む文書の書き方 |

---

## 推奨ワークフロー

```text
grill-with-docs
  ↓ 要件・用語・判断を整理
to-spec
  ↓ 会話を仕様化
to-tickets
  ↓ 依存関係を持つ実装単位へ分解
implement（1件ずつ） / implement-spec（仕様全体を並列に）
  ├─ tdd
  ├─ diagnosing-bugs
  └─ code-review
  ↓
pr
  ↓ PR本文を Summary / Evidence / Merge Danger で書く
retro
  ↓ セッション後に、次回のための環境の改善点を洗い出す
```

### 新規 Skill の使い分け（2026-10-05 追加分）

| Skill | 呼び出し | 使う場面 | 注意点 |
|-------|---------|---------|-------|
| **implement-spec** | ユーザー | `to-spec` と `to-tickets` で作った仕様とチケットを、まとめて実装したい | Issue tracker の設定（`setup-matt-pocock-skills`）が前提。チケットごとに**別の worktree・別ブランチ**で実装用サブエージェントを動かし、終わったものから統合ブランチへマージする。サブエージェント間のやり取りは、仕様・チケット・調査メモ・コミットへの**参照（ポインタ）**で行う。終了後に worktree を片付ける |
| **pr** | モデル | PR本文を書くとき | 冗長な前置きを避け、`GLOSSARY.md` の用語で簡潔に書く。Merge Danger では、元に戻せない変更（one-way door）かどうかと影響範囲を明記する |
| **retro** | ユーザー | セッションが終わった後、同じ失敗を繰り返さない環境に直したい | 指摘は「規約を書く」より「**機械的に検査できるものは自動チェックにする**」を優先する。`CLAUDE.md` / `AGENTS.md` は案内のポインタに絞り、判断を要する規約はレビュー時に読む `CODING_STANDARDS.md` に置く、という考え方 |

`implement` と `implement-spec` の違いは、**1件ずつ自分で実装するか、仕様全体をタスクグラフとして並列に進めるか**です。並列化は速い一方、サブエージェント・worktree・マージの管理が増えます。複数エージェントにすべきかの判断は [マルチエージェントを使う境界線](multi-agent.md) を参照してください。

大規模で不確実性が高い作業では、最初に `wayfinder` を使い、`research` で調査結果を一次情報付きで蓄積します。

---

## 他のSkill集との違い

| | **mattpocock/skills** | **[anthropics/skills](../claude-code/official-skills.md)** | **[superpowers](superpowers.md)** |
|--|----------------------|----------------------------------------------|-----------------------------------|
| 主眼 | 実務開発プロセスを小さなSkillとして構成 | 文書・表計算・デザイン等の成果物作成 | SDLC全体に規律を強制するフレームワーク |
| 代表例 | grill-with-docs / to-spec / implement / code-review | docx / pdf / pptx / xlsx | brainstorming / TDD / systematic-debugging |
| カスタマイズ | コピーして改変しやすい | 公式Skillを用途別に利用 | 定められた開発フローを強く適用 |
| 対応 | skills.sh対応エージェント、Claude Codeプラグイン | 主にClaude環境 | Claude Code、Codex、Copilot CLI等 |

---

## 参考リンク

- [mattpocock/skills](https://github.com/mattpocock/skills) — 公式リポジトリ
- [skills.sh: mattpocock/skills](https://skills.sh/mattpocock/skills) — Skill一覧と導入
- [Matt Pocock](https://www.mattpocock.com/) — 作者
- [Skills 最新動向](../trends.md)
- [Anthropic公式Skills](../claude-code/official-skills.md) / [superpowers](superpowers.md)

---

> 本ページは公式リポジトリのREADMEとSkill定義を元にした日本語解説です。
