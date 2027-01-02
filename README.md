# Awesome AI Skills JP

[![CI](https://github.com/ougotti/awesome-copilot-jp/actions/workflows/ci.yml/badge.svg)](https://github.com/ougotti/awesome-copilot-jp/actions/workflows/ci.yml)

> GitHub Copilot・Claude Code・Codex の **スキル／エージェント／カスタマイズ機能**を、日本語で体系的に解説するガイドです。
> GitHub・OpenAI・Anthropic・AWS の公式リポジトリに加えて、mattpocock/skills・superpowers・skills.sh といった**コミュニティ資源**も対象にしています。
> コードを書かない**事務・経理・金融・バックオフィス**向けの活用ガイドも収録しています。

---

## 🆕 最近の更新

- **2027-01-02** [デスクトップアプリが手元のデータを送っていたとき](docs/dev-methods/desktop-app-data-sent.md)を追加。分析をオフにした Codex のコードの差分と、Claude のチャットのタイトルが送られていた件について、該当するかの判断、対象になりえたファイルを調べるスクリプト、鍵の替え方、設定ごとに止まるものの違いをまとめた。
- **2027-01-02** [MCP Inspector v1 のサポート終了と v2 への移行](docs/dev-methods/mcp-inspector-v2.md)を追加。対応する Node.js、設定ファイルの違い、CLI の終了判定を整理した。
- **2026-12-30** [Kiro Crew 0.17 への移行時に、無人実行の権限を見直す](docs/dev-methods/kiro-crew-upgrade.md)を追加。認証・拒否ルール・承認・無人実行の変更と安全な段階移行を整理した。
- **2026-12-30** [GitHub Apps の Workload Federation — CI・AIエージェントの長期鍵を減らす](docs/dev-methods/workload-federation-ci.md)を追加。12-18 の Public Preview、信頼条件・短期トークン・他クラウドとの認証境界を整理した。
- **2026-12-30** [会話ログを肥大化させない定期 AI タスク](docs/dev-methods/agent-cli-scheduled-tasks.md)を追加。Codex・Claude Code の非永続実行、終了判定・最小監査・異常通知と合成試験 20 ケースを整理した。

<!--
  メンテナ向けの注記

  この欄は「毎週更新されている生きたガイド」であることを README だけで伝えるためのものです。
  CHANGELOG.md に追記したら、ここにも 1 行追加し、**最大 5 行**になるよう古い行を落としてください。
  書式は「- **YYYY-MM-DD** 変更内容（該当ページへのリンク）」です。
-->

**→ すべての更新は [更新履歴（CHANGELOG）](CHANGELOG.md) を参照**

---

## 30 秒で選ぶ

「何を読めばいいか分からない」方は、この表から入口を決めてください。

<!--
  メンテナ向けの注記（レビュー時は削除提案をしないでください）

  この表の Chat UI 行（事務・ビジネス活用ガイド / シナリオ別ユースケース集 /
  金融サービス向けスキル）は、Issue #85 P0「非エンジニア向け導線と CLI 向け導線の分離」
  の成果物です。本ガイドの読者には非エンジニアが含まれるため、
  「最初の 30 秒で自分の入口を選べる」ことが表の目的であり、
  CLI 行だけを残すと非エンジニアが入口を失います。

  経緯: PR #87 で追加 → PR #89 のマージ時に 4 行が 1 行へ置き換わり消失 → 復旧。
  表を短くする目的での削除・統合は行わないでください。
  行を減らす必要が生じた場合は、CLI 行と Chat UI 行の双方を残したうえで検討してください。
-->

| やりたいこと | 使う環境 | 最初に読むページ |
|------------|---------|----------------|
| コードを書かずに文書・表・スライドを作る | Chat UI | [事務・ビジネス活用ガイド](docs/business/README.md) |
| 業務シーン別に「使える例」を眺める | Chat UI | [シナリオ別ユースケース集](docs/business/use-cases.md) |
| 継続する仕事の進捗確認・フォローを任せる | Chat UI / Cloud | [dots・個人の定期作業・Team Tasksの選び方](docs/codex/README.md#個人の定期作業dotsteam-tasksを選ぶ) |
| 業務で使ってよい情報の線引きを知る | Chat UI / IDE / CLI | [生成AIを業務で安全に使う](docs/business/safety.md) |
| 決算・経理・金融業務を効率化する | Chat UI | [金融サービス向けスキル](docs/business/financial-services.md) |
| **AI駆動開発とは何かを知りたい** | Chat UI（練習） | [今すぐ知りたい、AI駆動開発](docs/dev-methods/ai-driven-development.md) |
| IDE でのコーディングを支援する | IDE | [GitHub Copilot ガイド](docs/copilot/README.md) |
| ターミナルから開発作業を任せる | CLI | [Claude Code ガイド](docs/claude-code/README.md) ／ [Codex ガイド](docs/codex/README.md) |
| **どのコーディングエージェントを使うか決める** | CLI / デスクトップ | [コーディングエージェントの選び方](docs/dev-methods/coding-agents.md) |
| Skill を探して導入・更新する | CLI | [skills.sh ガイド](docs/dev-methods/skills-sh.md) ／ [Skills 最新動向](docs/trends.md) |
| 自作 Skill を公開・共有する | CLI / Chat UI | [Skill の公開・共有](docs/dev-methods/skill-publishing.md) |
| 開発プロセス（要件整理〜TDD〜レビュー）を改善する | CLI / IDE | [AI駆動開発のフレームワークとスキル集の選び方](docs/dev-methods/ai-development-workflows.md) |
| チーム・組織の標準を作る | Repository / Enterprise | [Instructions 一覧](docs/copilot/instructions.md) ／ [Plugins](docs/copilot/plugins.md) |
| 導入してよい Skill かを見極める | IDE / CLI | [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) |
| Plugin を他のエージェントへ持ち出せるか調べる | IDE / CLI | [プラグインの可搬性](docs/dev-methods/plugin-portability.md) |

> **はじめての方へ**: コードを書かない方は [非エンジニア向けクイックスタート](#非エンジニア向けクイックスタート)（ターミナル不要）から始めてください。

> **用語で迷ったら**: 「Skills」「Agents」はツールごとに指すものが違います。[ツール間の用語対照表](#ツール間の用語対照表) を確認してください。

---

## このガイドで扱う範囲

| | 内容 |
|---|---|
| **扱う** | 公式・コミュニティのスキル／エージェント／カスタマイズ機能の日本語解説、比較と選び方、業務での活用例 |
| **扱わない** | スキル本体の配布（各 upstream リポジトリを参照）、契約・課金手続きの案内、生成AIの一般論やモデル性能比較 |

新しいスキルそのものの追加提案は、対象となる upstream リポジトリへお願いします。本リポジトリでは日本語解説の改善を受け付けています（[CONTRIBUTING.md](CONTRIBUTING.md)）。

---

## 情報ラベルの読み方

一覧表には、判断に必要な次のラベルを付けています。

| ラベル | 値と意味 |
|-------|---------|
| **提供元** | `Official` = GitHub / OpenAI / Anthropic / AWS などベンダー公式 ｜ `Community` = 有志・企業ラボによる公開物 ｜ `本ガイド` = 本リポジトリで書き起こした解説 |
| **状態** | `GA` = 一般提供 ｜ `Preview` = 公開プレビュー ｜ `Experimental` = 実験的（仕様変更あり） ｜ `—` = 該当なし（ページ自体の状態を持たない／複数状態が混在） |
| **環境** | `Chat UI` = ブラウザ／アプリのチャット ｜ `IDE` = VS Code などエディタ内 ｜ `CLI` = ターミナル ｜ `Cloud` = クラウド上のエージェント ｜ `—` = 該当なし（索引ページなど） |

> ラベルは各ページ冒頭の「最終更新」日時点の情報です。`Preview` / `Experimental` の機能は、名称・コマンド・提供条件が変わることがあります。導入前に各公式リンクを確認してください。

---

## 非エンジニア向けクイックスタート

**コードを書かない方向けの入口です。ターミナルやコマンドの知識は必要ありません。**

1. **[Claude.ai](https://claude.ai) に登録し、ファイル作成を有効にする** — 「コード実行とファイル作成」で Word／Excel／PowerPoint／PDF を作れます。**無料プランでも利用でき**、個人プランと Team は既定でオンです。オフになっていたら設定 → Capabilities（機能）でオンにします（Team / Enterprise は組織のオーナーが無効にできます）。
2. **ファイルを添付して、日本語で頼むだけ** — 例：「この議事録メモを、決定事項と ToDo に分けた Word にして」
3. **出力をダウンロードして確認・微修正** — 生成されたファイルはダウンロードするか Google Drive へ保存できます。数値や固有名詞は必ず自分で確認しましょう。

> 次に読むなら [シナリオ別ユースケース集](docs/business/use-cases.md) です。ターミナルを使う自動化まで進みたくなったら、[Claude Code ガイド](docs/claude-code/README.md)（CLI）へ移ってください。

---

## ドキュメント一覧

本ガイドの全ページの索引です。各ページの詳しい導入は、上の [30 秒で選ぶ](#30-秒で選ぶ) から辿ってください。

### GitHub Copilot

| ドキュメント | 提供元 | 状態 | 環境 | 内容 | 件数 |
|-------------|-------|------|------|------|------|
| **[Instructions 一覧](docs/copilot/instructions.md)** | Official | GA | IDE | ファイルパターン別に規約を自動適用するルール | 197 件 |
| **[Agents 一覧](docs/copilot/agents.md)** | Official | GA | IDE | 特定ドメインの専門家ペルソナ定義 | 226 件 |
| **[Prompts / Skills 一覧](docs/copilot/prompts.md)** | Official | GA | IDE / CLI | `/` から呼ぶタスクテンプレートと Skills | 128 件 |
| **[Plugins](docs/copilot/plugins.md)** | Official | GA | CLI / IDE | 拡張一式をまとめて配布する単位と Marketplace | — |
| **[VS Code エディタウィンドウでの複数ルート運用](docs/copilot/multi-root.md)** | 本ガイド | Experimental | IDE | 複数フォルダ（multi-root workspace）を横断するエージェントセッションの設定・hooks の読み込み元 | — |
| **[利用指標の数え方が変わるとき](docs/copilot/metrics-definition-changes.md)** | 本ガイド | — | Cloud | 2026-12-10 の usage metrics の修正（過去の日は直さない）と 1 月の adoption phase の `v2`。報告・比較の区切りと保存のしかた | — |

### Claude Code

| ドキュメント | 提供元 | 状態 | 環境 | 内容 |
|-------------|-------|------|------|------|
| **[Claude Code の接続診断](docs/claude-code/connection-diagnostics.md)** | 本ガイド | — | CLI | API の応答と claude.ai のログイン情報の保存結果を確認する手順 |
| **[Claude の組織プランで既定がオンに変わるとき](docs/claude-code/default-changes-2027-01.md)** | 本ガイド | — | Chat UI / CLI / IDE | 2027 年 1 月に既定が変わる 4 機能の期限、オフのまま残す操作、残すかどうかの決め方 |
| **[Claude Code のカスタマイズ機能](docs/claude-code/basics.md)** | Official | GA | CLI / Chat UI | CLAUDE.md、Agent Skills、フック、MCP と使い分け |
| **[Claude Code の Mods](docs/claude-code/mods.md)** | Official | — | CLI | Claude Code の内部で動くプラグイン。フックとの違い、導入前の確認、組織での止め方 |
| **[コマンド一覧（付録）](docs/claude-code/commands.md)** | Official | GA | CLI / Chat UI | 組み込みコマンドとショートカットのスナップショット |
| **[Anthropic 公式スキル](docs/claude-code/official-skills.md)** | Official | GA | Chat UI / CLI | [anthropics/skills](https://github.com/anthropics/skills) のドキュメント処理スキル等 |

### Codex

| ドキュメント | 提供元 | 状態 | 環境 | 内容 |
|-------------|-------|------|------|------|
| **[Codex ガイド](docs/codex/README.md)** | Official | GA | CLI | Plugin と Skill の導入手順、最初に試すもの、定期実行・委任 |
| **[Agent Skills カタログ](docs/codex/catalog.md)** | Official | GA | CLI | 現行の [openai/plugins](https://github.com/openai/plugins) への入口と、deprecated になった [openai/skills](https://github.com/openai/skills) の一覧（2026-06 時点）・作り方 |
| **[Codex Cloudガイド](docs/codex/cloud.md)** | 本ガイド | —（Daybreak Defense Factory: Preview） | Chat UI / Cloud | 環境の公開・更新、secret・共有、コード検査と修正案レビュー。 |

### ツール横断の開発手法

| ドキュメント | 提供元 | 状態 | 環境 | 内容 |
|-------------|-------|------|------|------|
| **[今すぐ知りたい、AI駆動開発](docs/dev-methods/ai-driven-development.md)** | 本ガイド | — | Chat UI | 申請画面の改善を例に、AIに任せる作業と人が決めることを初心者向けに解説 |
| **[AI駆動開発のフレームワークとスキル集の選び方](docs/dev-methods/ai-development-workflows.md)** | 本ガイド | — | CLI / IDE | pstack・gstack・Superpowers・Spec Kit・AI-DLC などの使い分けと、CSV出力の依頼で比べる成果物・検証方法 |
| **[デジタル庁「AI駆動開発実践ガイドブック」の読み方](docs/dev-methods/digital-agency-guidebook-reading.md)** | 本ガイド | — | — | DS-930 の原本を読む順番、文の重さと似た言葉の読み分け、民間での読み替え |
| **[デジタル庁「AI駆動開発実践ガイドブック」を自分のチームで使う](docs/dev-methods/digital-agency-ai-dev-guidebook.md)** | 本ガイド | — | CLI / IDE / Cloud | DS-930 の要点、先に決めること、テストの守り方、Claude Code の設定例の注意点、AI が読める文書の条件、委託・受託で合意する項目 |
| **[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md)** | 本ガイド | — | CLI / デスクトップ / IDE / Cloud | Claude Code・Codex・Qwen Code・OpenCode・Bionic の比較と選定軸。Jules（2026-12-31 終了）・Antigravity との同期/非同期の軸 |
| **[skills.sh ガイド](docs/dev-methods/skills-sh.md)** | Community | GA | CLI | Agent Skills の検索・導入ポータルと用途別の定番スキル |
| **[mattpocock/skills](docs/dev-methods/mattpocock-skills.md)** | Community | GA | CLI | 要件整理〜仕様化〜TDD〜レビューの手順スキル |
| **[superpowers](docs/dev-methods/superpowers.md)** | Community | GA | CLI | SDLC スキルフレームワーク（複数ツール対応） |
| **[AI-DLC Workflows](docs/dev-methods/aidlc-workflows.md)** | Official（AWS Labs） | GA | CLI / IDE | 5 フェーズを対話で進める AI 駆動開発ライフサイクルと日本語での試し方 |
| **[AI-DLC の成果物を要件からテストまで追う](docs/dev-methods/aidlc-artifacts.md)** | 本ガイド | — | CLI / IDE | 公式の成果物の所在と生成条件を整理し、経費精算の要件を設計・実装・テストと照合するレビュー例を載せる。 |
| **[AI-DLC で既存システムを改修する](docs/dev-methods/aidlc-brownfield.md)** | 本ガイド | — | CLI / IDE | 古い設計書と現行コードの差を調べ、仕様を業務担当者に確認してから変更範囲と回帰テストを決める例を掲載する。 |
| **[AI-DLC 2.12 で複数チーム・複数リポジトリの開発を進める](docs/dev-methods/aidlc-teams.md)** | 本ガイド | — | CLI / IDE | 経費精算の例で、Unitの依存関係、計画共有、引き受け、統合テスト、2.11系からの移行条件を説明する。 |
| **[Power Apps Plans と AI-DLC の比較](docs/dev-methods/ai-dlc-power-platform.md)** | 本ガイド | — | Cloud / CLI / IDE | Microsoft Power Platform の Plans と AI-DLC の役割、併用案、選び方 |
| **[AI-DLC・AI-PDLC・AI BPR の用語整理](docs/dev-methods/ai-driven-lifecycle-terms.md)** | 本ガイド | — | CLI / IDE | AWS が公開する 3 つの取り組みの提供形態と対象範囲を分離 |
| **[仕様駆動開発（SDD）](docs/dev-methods/spec-driven.md)** | 本ガイド | — | CLI / IDE | Spec Kit・OpenSpec・BMAD・Kiro Specsの違い、EARS、AI-DLCとの境界 |
| **[AI エージェントの実行基盤（ハーネス）](docs/dev-methods/harness.md)** | 本ガイド | — | CLI / Cloud | エージェントを動かす裏側の仕組みと実装例（Copilot Studio / QM / Kiro Crew / OpenAI Agents API / Hermes Agent）、OpenTelemetry による可観測性 |
| **[AI 導入の効果をどう測るか](docs/dev-methods/ai-adoption-metrics.md)** | 本ガイド | — | — | 採用・活動・成果の 3 層、DORA と METR が示す傾向と限界、指標の落とし穴、製品の指標が測るもの |
| **[エージェントが働きやすいリポジトリ](docs/dev-methods/agent-ready-repo.md)** | 本ガイド | — | CLI / IDE / Cloud | `AGENTS.md`・`CLAUDE.md` の効果の研究、何を指示ファイルに書き何をテスト・Skill・CI に移すか、自分で確かめる仕組み |
| **[月額プランのAPIクレジット比較](docs/dev-methods/subscription-api-credits.md)** | 本ガイド | — | Chat UI / Cloud | ChatGPT・Claude・GeminiのAPI特典とChatGPT Proでの有効化 |
| **[エージェントの費用管理](docs/dev-methods/agent-costs.md)** | 本ガイド | — | — | 費用が膨らむ仕組み、Copilot の予算の階層・Claude Code の上限と `/usage`・Codex の利用枠、チームでの配分 |
| **[人の仕事はどこに移るか](docs/dev-methods/human-role.md)** | 本ガイド | — | — | レビューが律速になる理由と対策、人が持ち続ける仕事、経験の浅い開発者の育成 |
| **[レガシーのモダナイゼーション](docs/dev-methods/legacy-modernization.md)** | 本ガイド | — | CLI / IDE / Cloud | 理解 → 振る舞いの固定 → 変換 → 検証の段階、Microsoft・GitHub・AWS Transform の手順、失敗しやすい点 |
| **[Hermes Agent](docs/dev-methods/hermes-agent.md)** | 本ガイド | — | CLI / Cloud / Chat UI | 常駐して Telegram などへ連絡してくる OSS エージェント。置き場所・モデルの選び方・「変化があったときだけ知らせる」cron・費用の構造・公開前の最低ライン |
| **[チームで常設するエージェント](docs/dev-methods/team-automations.md)** | 本ガイド | — | Cloud | Copilot Automations の personal / shared（名義・課金・承認）、Agentic Workflows との選び方、trigger と入力の信頼、費用の上限の止まり方、自己改善の改善案の判断、Agent Merge |
| **[エージェントの周辺ツールが終わるとき](docs/dev-methods/tool-exit-plan.md)** | 本ガイド | — | CLI / Cloud | Conductor の終了を例に、期限までの書き出し・Git での持ち出し・認証の片づけ、周辺ツールに預けているものの層、退出しやすいツールの選び方 |
| **[Jules が終わるとき](docs/dev-methods/jules-migration.md)** | 本ガイド | — | Cloud / CLI | 12-31 の終了までの書き出しと片づけ、Antigravity で置き換えがない機能、Copilot・Codex・Claude Code のクラウドで動くエージェントの始め方・動く場所・人が確かめる時点の比較 |
| **[Claude Managed Agents をどこで動かすか](docs/dev-methods/managed-agents-hosting.md)** | 本ガイド | — | Cloud | Claude API・Claude Platform on AWS・Amazon Bedrock・self-hosted の運営・請求・記録の置き場所・ID・使えない機能、選ぶ前に決めること |
| **[使っているモデルが廃止されるとき](docs/dev-methods/model-retirement.md)** | 本ガイド | — | IDE / CLI / Cloud | Copilot・Claude・OpenAI の廃止の告知期間、custom agent・設定・CI に書いたモデル名の探し方、版の固定と alias の使い分け、代替モデルで確かめること |
| **[エージェントが作業を断る・別のモデルに替わるとき](docs/dev-methods/agent-refusals.md)** | 本ガイド | — | CLI / IDE / Cloud | 安全の自動判定による拒否とモデルの切り替えの見分け方、Claude Code の設定、CI・API での検出、Codex・Copilot の扱い、申請制度、チームで先に決めること |
| **[ループエンジニアリング](docs/dev-methods/loop-engineering.md)** | 本ガイド | — | CLI / Cloud | エージェントを目標へ向けて回すループの設計・停止条件・落とし穴 |
| **[作業中のエージェントへの指示の出し分け](docs/dev-methods/agent-commands.md)** | 本ガイド | — | CLI | 実行中の steer / queue、サイドチャット（`/btw`・`/side`・`/ask`）、`/goal` の完了条件の書き方と Claude Code・Codex・Copilot CLI の差分 |
| **[オントロジー](docs/dev-methods/ontology.md)** | 本ガイド | — | CLI / Cloud | 業務の意味（語彙・関係・規則）を定義してエージェントに渡す方法と実装例 |
| **[エージェントの記憶基盤](docs/dev-methods/agent-memory.md)** | 本ガイド | — | CLI / Cloud | GBrain・Mem0・Graphiti / Zep・Letta・RAG アプリの比較、複数エージェントからの使い方、用途別の選び方 |
| **[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md)** | 本ガイド | — | IDE / CLI | 導入前の確認手順、第三者監査の実態、組織での許可範囲の限定 |
| **[入れた Skill が悪意のあるものだったとき](docs/dev-methods/malicious-skill-response.md)** | 本ガイド | — | CLI / IDE | skills.sh の大量登録を例に、入手元の照合、端末・資格情報・リポジトリの片づけ、人気順や監査の印の限界、`npx skills` の検査と待ち時間の設定のすき間 |
| **[デスクトップアプリが手元のデータを送っていたとき](docs/dev-methods/desktop-app-data-sent.md)** | 本ガイド | — | Chat UI / IDE / CLI | 2026 年末の Codex と Claude の送信の件を例に、該当するかの判断、対象になりえたファイルの調べ方、鍵の替え方、学習・分析・計測の設定で止まるものの違い、チームで先に決めること |
| **[エージェントの統制ポリシーを公開する前に確かめること](docs/dev-methods/agent-policy-rollout.md)** | 本ガイド | — | IDE / CLI / Cloud | Kiro Governance Language を例に、強制する場所、規則を足したときの既定の拒否、届くタイミング、変更の記録と適用の確認、Copilot・Claude Code との比較 |
| **[Kiro Crew 0.17 への移行時に、無人実行の権限を見直す](docs/dev-methods/kiro-crew-upgrade.md)** | 本ガイド | — | Chat UI / CLI | 無人実行の権限・認証・クレジットの変更とアップグレード前後の確認 |
| **[エージェントに外部操作を与える手段の選び方](docs/dev-methods/tool-selection.md)** | 本ガイド | — | CLI / IDE / Cloud | API・connector・MCP・CLI・Computer Use の選び方、fallback の昇格条件、承認境界 |
| **[MCP と A2A — 役割の違いと併用方法](docs/dev-methods/agent-protocols.md)** | 本ガイド | — | CLI / IDE / Cloud | 両プロトコルの中核概念比較、併用構成例、A2A の導入判断 |
| **[MCP ツールの契約設計](docs/dev-methods/mcp-tool-contracts.md)** | 本ガイド | — | CLI / IDE / Cloud | Tool の入出力スキーマ、副作用、再試行、エラー、承認と認可、検証手順 |
| **[MCP Inspector v1 のサポート終了と v2 への移行](docs/dev-methods/mcp-inspector-v2.md)** | 本ガイド | — | CLI | Node.js 要件、設定ファイル、終了コード、応答サイズ上限の確認 |
| **[MCP Events — 外部の変化を受けてエージェントを動かす](docs/dev-methods/mcp-events.md)** | 本ガイド | — | Chat UI / Cloud | ChatGPT の MCP Events（draft）の前提、利用者とサーバー開発者の作業、重複・期限・権限喪失・自己再発火のテスト観点 |
| **[MCP Apps — 会話内にUIを追加する](docs/dev-methods/mcp-apps.md)** | 本ガイド | — | CLI / IDE / Cloud / Chat UI | tool 結果として UI を返す仕組み、最小例、対応ホストの確認と fallback、データ露出範囲 |
| **[MCP サーバーの Skill を Claude Code・VS Code で使う](docs/dev-methods/use-mcp-skills.md)** | 本ガイド | — | CLI / IDE | 接続先の Skill の呼び出し方、承認の単位、表示されないときの確認方法 |
| **[MCP Skills 拡張 — Skill を MCP server から配る](docs/dev-methods/skills-over-mcp.md)** | 本ガイド | — | CLI / IDE / Cloud / Chat UI | SEP-2640 の `skill://` と `skills/list`、対応状況、出所表示・内容に結びついた承認などホストの要件、Inspector での検証 |
| **[AIエージェントのID・認可・委任権限](docs/dev-methods/agent-identity.md)** | 本ガイド | — | CLI / IDE / Cloud | エージェント固有ID・OAuth scope/token audience・委任権限・control planeの設計 |
| **[GitHub Apps の Workload Federation — CI・AIエージェントの長期鍵を減らす](docs/dev-methods/workload-federation-ci.md)** | 本ガイド | — | Cloud / CLI | GitHub Actions から長期 App 秘密鍵なしで認証する条件と最小権限 |
| **[マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md)** | 本ガイド | — | CLI / IDE / Cloud | agent-as-tool・supervisor・peer/teamの使い分け、向く仕事・向かない仕事、導入判断フローチャート |
| **[サブエージェントがさらにサブエージェントを起動するとき](docs/dev-methods/nested-subagents.md)** | 本ガイド | — | CLI / IDE | Claude Code・OpenCode・Codex・Copilot CLI の入れ子の委任の深さ、tool・権限・モデルの引き継ぎ、止め方、使う前に決めること |
| **[長時間タスクの信頼性設計](docs/dev-methods/agent-reliability.md)** | 本ガイド | — | CLI / Cloud | time horizonと実行時間の違い、checkpoint・retry・冪等性・reliability budgetの設計、最小テストシナリオ |
| **[会話ログを肥大化させない定期 AI タスク](docs/dev-methods/agent-cli-scheduled-tasks.md)** | 本ガイド | — | CLI / Cloud | 非永続 CLI と終了コード・JSON 検証、最小監査、合成試験 20 ケース |
| **[Skill の公開・共有](docs/dev-methods/skill-publishing.md)** | 本ガイド | — | CLI / Chat UI | 共有方法の選び方、Codex 向け Plugin の作成・GitHub 配布・導入・更新。 |
| **[プラグインの可搬性](docs/dev-methods/plugin-portability.md)** | 本ガイド | — | IDE / CLI | `plugin.json` を見て、他のエージェントへ持ち出せる Plugin かを判定する手順 |
| **[AI コードレビューはどの指示を読むか](docs/dev-methods/review-instructions.md)** | 本ガイド | — | Cloud | Copilot code review（head）と Claude Code Code Review（`CLAUDE.md` は base）の参照元、レビュー基準の更新・検証・CODEOWNERS での承認 |
| **[AI 時代のコードレビュー](docs/dev-methods/ai-code-review.md)** | 本ガイド | — | Cloud / CLI | テストの削除・弱化で検証が減っていないかの点検、ReviewBench の grounded / augmented と AI レビュアーの誤検知・見逃しの測り方 |
| **[AI に PR の承認を任せる前に決めること](docs/dev-methods/ai-pr-approvals.md)** | 本ガイド | — | Cloud / CLI | Claude Ship（Code Review・PR Steward・Claude Approvals）を例に、任せる範囲・方針ファイルの変更権限・ブランチ保護・名義・費用と止め方、Copilot approvals との併用 |
| **[Skill / エージェントの評価（evals）](docs/dev-methods/evals.md)** | 本ガイド | — | CLI / Cloud | Skill / Plugin変更時の回帰評価と、本番エージェントの継続的な品質評価を分けて設計する |

### 共通・事務活用

| ドキュメント | 提供元 | 状態 | 環境 | 内容 |
|-------------|-------|------|------|------|
| **[シナリオ別ユースケース集](docs/business/use-cases.md)** | 本ガイド | — | Chat UI | 役割・業務シーン別の実例とプロンプトのテンプレート |
| **[事務・バックオフィス活用ガイド](docs/business/office-work.md)** | 本ガイド | — | Chat UI | 議事録・帳票・集計・スライド作成の実践 |
| **[生成AIを業務で安全に使う](docs/business/safety.md)** | 本ガイド | — | 共通 | 入力してよい情報、外部送信、出力後に確認する項目 |
| **[共有したダッシュボードは誰のアクセスで動くか](docs/business/shared-data-access.md)** | 本ガイド | — | Chat UI | Claude Data の live sharing・certified queries・組織の既定の設定を、共有の前に決めることとして整理 |
| **[金融サービス向けスキル](docs/business/financial-services.md)** | Official | GA | Chat UI / CLI | 決算照合・月次決算・KYC 等の業務エージェント |
| **[Skills 最新動向](docs/trends.md)** | Official / Community / 本ガイド | GA / Preview / Experimental | Chat UI / IDE / CLI / Cloud | Skill・MCP・GUI 自動化の動向と使い分け（随時更新） |
| **[更新履歴（CHANGELOG）](CHANGELOG.md)** | 本ガイド | — | — | 本ガイドの構成変更・解説追加の時系列記録 |

---

## ツール間の用語対照表

「Skills」「Agents」などの用語は、**ツールによって指すものが異なります**。本ガイドを読んでいて迷ったら、この表に戻ってください。

| 用語 | GitHub Copilot | Claude Code / Claude | Codex（OpenAI） |
|------|----------------|----------------------|------------------|
| **Skills** | `SKILL.md` + 関連リソース同梱の自己完結型ツール（upstream では旧 Prompts の移行先） | Agent Skills。[anthropics/skills](https://github.com/anthropics/skills) の公式スキル（docx / pdf 等）や [mattpocock/skills](https://github.com/mattpocock/skills) 等の手順スキル | Agent Skills。Codex 同梱の System Skill と、Plugin に入った Skill（[openai/plugins](https://github.com/openai/plugins)）。旧カタログの [openai/skills](https://github.com/openai/skills) は 2026-06 に deprecated |
| **Agents** | 専門家ペルソナ定義（`.agent.md`） | サブエージェント（メインの会話から分離して動く補助エージェント） | サブエージェント（並列実行・独立した会話コンテキストへの委任）／カスタムエージェント（`.codex/agents/*.toml`）。[解説](docs/codex/README.md#8-サブエージェントへ作業を委任する) |
| **Instructions** | ファイルパターン別にコーディング規約を自動適用（`.instructions.md`） | `CLAUDE.md` がほぼ同じ役割 | `AGENTS.md` がほぼ同じ役割 |
| **Prompts** | `/` コマンドのタスクテンプレート（`.prompt.md`） | カスタムコマンド（`.claude/commands/`） | カスタムプロンプト（`~/.codex/prompts/`） |
| **Hooks** | コーディングエージェントセッションのイベント駆動スクリプト（`hooks.json`） | `PreToolUse` / `PostToolUse` 等のイベント駆動自動化 | — |
| **Plugins** | Agents / Skills / Hooks / MCP / LSP をまとめた配布単位（`plugin.json`）。Marketplace から導入（[解説](docs/copilot/plugins.md)） | Skills / Commands / Subagents / Hooks / MCP をまとめた配布単位。`/plugin marketplace add` で導入 | Skill・MCP・コネクタ等をまとめた配布単位（例: firecrawl-codex-plugin） |

3 ツールの位置づけは、**Copilot = IDE 内の補完・チャット中心**、**Claude Code = ターミナルからファイル横断の作業**、**Codex = ターミナルから Agent Skills でワークフローを追加**、と整理できます。各ツールの詳細と設定方法・FAQ は、ツール別の入口ページ（[Copilot](docs/copilot/README.md) ／ [Claude Code](docs/claude-code/README.md) ／ [Codex](docs/codex/README.md)）を参照してください。

> 各ドキュメントの冒頭には「**対象ツール**」「**実行環境**」ヘッダーを付けています。どのツールの話か、どこで実行するのかは、ページ先頭とこの表で確認できます。

---

> **注意**: このガイドは [github/awesome-copilot](https://github.com/github/awesome-copilot) をはじめとする各 upstream リポジトリおよび公式ドキュメントを元に作成しています。GitHub・OpenAI・Anthropic はこれらのカスタマイズの機能やセキュリティを保証するものではありません。利用前にカスタマイズの内容を確認してください。
