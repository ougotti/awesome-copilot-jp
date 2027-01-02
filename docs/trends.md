# Agent Skills・MCP・GUI 自動化の最新動向

> **対象ツール**: ツール横断 ｜ **実行環境**: IDE / CLI / Cloud / Chat UI ｜ **対象読者**: エンジニア ｜ **最終更新**: 2027-01-02

> 新着記事には掲載日と取り上げた製品の公開日を記載します。過去の週次更新は、それぞれの対象期間に確認した提供状況を記録しています。

## 新着記事

**2027-01-02 掲載**　[MCP Inspector v1 のサポート終了と v2 への移行](dev-methods/mcp-inspector-v2.md)。1月1日のサポート終了と2日の v2.22.0 公開を受け、実行環境・設定・検査の変更をまとめました。

### 以前の掲載記事

**2026-12-26 掲載**　[12月19日〜26日の更新 — 承認・ファイル転送・長時間タスク](dev-methods/agent-updates-2026-12-26.md)。誰が承認するか、ファイルがどこへ移るか、待機中の作業をどう追って止めるかをまとめました。

**2026-12-19 掲載**　[12月12日〜12月19日の更新 — 可搬フック・MCP Skills・dotfiles・JSONL](dev-methods/agent-updates-2026-12-19.md)。何を他の環境へ持ち運べるか、何を利用環境ごとに確認するかをまとめました。

**2026-12-12 掲載**　[12月5日〜12月12日の更新 — Cloud 実行・組織設定・複数ルート](dev-methods/agent-updates-2026-12-12.md)。Codex CLI の移行先、Claude Code の組織設定が効く条件、VS Code が指示を読むフォルダをまとめました。

**2026-12-11 掲載**　[Copilot CLI のツール呼び出しと PR 調査](copilot/programmatic-tool-calling.md)。2026-12-10 発表の Public Preview を取り上げ、CI の判定を直接集計した結果と、オン・オフの比較手順を掲載しました。

**2026-12-06 掲載**　GitHub Copilot の実践ガイド。括弧内は公式発表日です。

- [Copilot の導入効果を PR データでどう測るか](copilot/pr-metrics.md)（12月4日）— ユーザー別の PR 集計で、作成・レビュー・マージの分母を選ぶ。
- [モデル名を伏せて Copilot CLI の出力を比べる](copilot/blind-evaluation.md)（12月3日 UTC）— `--blind` で候補名を隠し、同一条件で修正案を採点する。
- [Copilot のレビューで OSS ライセンス違反を見つけられるか](copilot/dependency-scans.md)（12月3日）— Preview で検査できる範囲と、社内の承認が必要な場面を分ける。
- [個人のログインに依存せず Copilot SDK を動かす](copilot/sdk-server-auth.md)（12月3日）— GitHub App の短期トークンで認証し、組織課金と停止方法を確認する。

**2026-12-05 掲載**　[11月28日〜12月5日の更新 — エージェントの接続先と承認](dev-methods/agent-updates-2026-12-05.md)。Claude Code の組織フックと MCP、Codex の非対話承認、JetBrains の定期実行と MCP の対応条件をまとめました。

**2026-12-03 掲載**　[12月1日・2日のCLI更新で変わったレビューとツール実行](dev-methods/agent-updates-2026-12-03.md)。フォルダ別のレビュー基準、チェック失敗時のツール停止、セッションの作業先と設定の関係をまとめました。

**2026-11-30 掲載**　[Claude Code がつながらないときの切り分け](claude-code/connection-diagnostics.md)。11月23日・25日（UTC）公開の CLI 更新をもとに、API の接続結果とログイン情報の保存失敗を見分ける手順をまとめました。

## 過去の週次更新

### 2026-11-21〜11-28 の更新

| 公開日 | 提供元・状態 | 読者に関わる変更 |
|---|---|---|
| 11-24 | Anthropic / Official / Preview | Claude が接続先の MCP サーバーから Skill を読み込めるようになった。11-18 に公開された VS Code の実装とは、承認を記憶する単位が異なる。[Claude Code・VS Code の利用手順](dev-methods/use-mcp-skills.md) |
| 11-24 UTC | OpenAI / Official / GA（CLI 正式版） | Codex CLI 0.172.0 では、ツール一覧をキャッシュした任意の stdio MCP サーバーは、既定で最初のツール呼び出し時に起動する。接続アプリはツールごとに承認を担当する reviewer を設定できる。[0.172.0 のリリースノート](https://github.com/openai/codex/releases/tag/rust-v0.172.0) |
| 11-25 | GitHub / Official / 変更予告 | Copilot code review の請求先が未設定の組織に12-30から新しい既定値を適用する。メンバーの利用枠を使い続ける場合は事前に設定を保存する。[対象と例外](copilot/README.md#copilot-code-review-の請求先) |
| 11-27 UTC | GitHub / Official / GA（CLI 正式版） | Copilot CLI 1.0.117 は、カスタムエージェントが利用するツールの明示指定に対応。MCP サーバー名と組み込みの権限種別が一致した場合も、サーバーへの承認をそのサーバーのツールに限定する。[1.0.117 のリリースノート](https://github.com/github/copilot-cli/releases/tag/v1.0.117) |

### 2026-11-14〜11-21 の更新 — 配布元・実行先・権限の分離

2026-11-21 に公式 release / 発表を確認しました。実機・管理画面・API の試験は未実施です。機能単位の GA / Preview / Experimental を一括して GA と扱わないでください。

| 提供元・状態 | 更新と読む場所 | 公開日 |
|---|---|---|
| GitHub / Official / GA | [Copilot Plugin の統制](copilot/plugins.md#配布元と既定を組織チームで分ける2026-11-1618) — standalone customization を Plugin / managed settings に限定する設定と、team default・marketplace policy の違い。 | 2026-11-16 / 11-18。 |
| GitHub / Official / Preview（一部 GA） | [Copilot code review / connectors](copilot/README.md#copilot-code-review-と-connectors-の-2026-11-更新) — Adaptive・cross-repository context・secret detection、verified MCP connectors。Azure Repos review は GA。 | 2026-11-17 / 11-18。 |
| Anthropic / Official / GA（Code Mode は Experimental） | [Claude Code 2.1.326](claude-code/basics.md#21326--agent-teamsmanaged-settingspermission-の整合性) — Agent Teams と Code Mode、managed MCP・設定保存・background session・permission 判定。 | 2026-11-16 UTC。 |
| OpenAI / Official / GA（同名 MCP server の環境分離は Experimental） | [Codex 0.170 / 0.171](codex/README.md#codex-cli-0170--0171--mcppermission-と-remote-session) — MCP OAuth、permission profile、enterprise sign-in、remote app server。 | 2026-11-18 / 11-20 UTC。 |

### 2026-11-07〜11-14 の更新 — 信頼・認証・配布の境界

2026-11-14 に公式 release / 発表を確認しました。実機試験は未実施です。MCP C# SDK の対応は Experimental であり、MCP Skills 拡張そのものの新しい正式 release ではありません。

| 提供元・状態 | 更新と読む場所 | 公開日 |
|---|---|---|
| Anthropic / Official / GA（Code Mode は Experimental） | [Claude Code 2.1.321 / 2.1.323](claude-code/basics.md) — Code Mode、Plugin の version range と hook 検証、MCP OAuth、Bash・background session の権限 / identity 境界。 | 2026-11-09 / 11-12 UTC。 |
| OpenAI / Official / GA | [Codex 0.168 / 0.169](codex/README.md) — 未信頼 directory の project config / MCP、明示的な `--trust`、plan handoff、interrupt / MCP wait。 | 2026-11-13 UTC。 |
| MCP / Official / Experimental | [MCP C# SDK 2.4](dev-methods/skills-over-mcp.md#sdkserverskill-を配る側) — `ModelContextProtocol.Extensions.Skills` による Skills 拡張の server 実装。 | 2026-11-07 UTC。 |
| GitHub / Official / GA | [Copilot app の GHES 対応と Enterprise seat API](copilot/README.md#ghes-と-enterprise-copilot-の管理2026-11-1013) — GHES の repository / Issue / PR、cloud session の対象外、GitHub App の license management permission。 | 2026-11-10 / 11-13。 |

### 2026-11-05〜11-07 の更新 — 承認と計測の条件

2026-11-07 に公式 release / 発表と上流 PR を確認しました。実機試験は未実施です。0.167 の Documentation と収録 PR は、機能の新設日を示すものではありません。

| 提供元・状態 | 更新と読む場所 | 公開日 |
|---|---|---|
| Anthropic / Official / GA | [Claude Code 2.1.319](claude-code/basics.md) — `denyInsteadOfPrompting`、auto mode check path、MCP task と resume / 保存境界。 | 2026-11-06 UTC（11-07 JST）。 |
| OpenAI / Official / GA | [Codex 0.167](codex/README.md) — managed network / fresh checkpoint の文書化、MCP lease・Plugin override・network approval・draft / transcript 継続。 | 2026-11-06 UTC。 |
| GitHub / Official / GA | [Copilot 指標](copilot/README.md)と [code review の評価](dev-methods/evals.md#copilot-code-review-の-addressed-rate) — addressed rate・customization breakdown・telemetry gap・Chat / VS Code Agents の engagement。 | 2026-11-05〜11-06。 |
| GitHub / Official / GA | [Copilot の設定・承認支援](copilot/README.md)、[自動化の比較](dev-methods/team-automations.md#localsharedcloud-の自動化を比較する) — CLI 統合 settings、opt-in local approval instructions、local cron / custom agent、Slack / Teams GA。VS Code の cloud automation 管理は Preview。 | 2026-11-06。 |

### 2026-10-29〜11-04 の更新 — 更新・再開・改善を管理する

依存関係の更新を PR にする Dependabot の APM 対応、Claude API の Message threads（Beta）、Codex CLI 0.166.0・Claude Code 2.1.318 の再開に関わる修正、Copilot in JetBrains Air・BYOK 利用指標、WorkSpaces の Linux・Windows 11 対応を、[週次記事](dev-methods/agent-updates-2026-11-04.md)にまとめました。10-28の常設エージェントと自己改善の詳細は、既存の[チームで常設するエージェント](dev-methods/team-automations.md)へ誘導しています。一次資料は11-04に確認し、実機検証は行っていません。

### 2026-10-27〜10-30 の更新 — 書き込みと組織の権限

2026-11-07 に公式資料を再確認しました。実機試験は未実施です。週次記事で扱う話題の再掲を避け、製品別の設定と運用手順へ集約しています。

| 提供元・状態 | 更新と読む場所 | 公開日 |
|---|---|---|
| Anthropic / Official / GA | [Claude Code](claude-code/basics.md) — 2.1.312 / 2.1.314 の working-directory write block、sign-in 後の policy、指示ファイル保護、Gateway と非対話 exit code。 | 2026-10-27 / 10-30 UTC。 |
| OpenAI / Official / GA | [Codex](codex/README.md) — 0.165 / 0.166 の Marketplace 接続 host、approval reviewer、interrupt / resume / fork と network doctor。 | 2026-10-27 / 10-29 UTC。 |
| GitHub / Official / Preview | [Copilot](copilot/README.md) — SDK の組織認証、Projects、connectors。AHP は Official / Open protocol。 | 2026-10-27〜10-28。 |
| GitHub / Official / GA | [Copilot Plugins](copilot/plugins.md) — repository defaults と enterprise require / block。Customization Marketplace は Preview。 | 2026-10-28。 |

### 2026-10-26〜10-27 の更新 — 任せ続けるための承認・再開・画面操作

今週は Copilot assisted permissions の GA と CLI 1.0.104、Claude Code 2.1.311 の長時間実行・再開の修正、Work / Codex の GPT-6.1 Terra 提供開始がありました。解説と一次資料は、[今週のエージェント動向](dev-methods/agent-updates-2026-10-27.md)にまとめています。前週10-23の Teams・利用指標・Claude Code 2.1.310 は補足として分けています。公式資料は10-27に確認し、実機検証は行っていません。

### 2026-10-23〜10-24 の更新 — 条件つきの fail-open と、通知からの書き込み

対象期間の一次情報を 2026-10-28 に確認しました。Codex・Copilot CLI の新しい stable、MCP・Agent Skills・Agent Plugins の新しい正式 spec / release はありません。release note と公式 changelog の照合のみで、実機での検証は行っていません。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-23 | Claude Code 2.1.310。Windows で Git Bash がなく hook の command が引用符の文字列だけのとき hook が通していた問題、読み取りの確認に symlink の行き先、Ubuntu の AppArmor による sandbox の制限の診断、Monitor の対象の拡大、非対話の MCP elicitation の timeout 後に同じ呼び出しを繰り返さない、Enterprise role に cloud session と Remote Control | Official / GA | [Claude Code](claude-code/basics.md#21310--windows-の-hooksymlink-の行き先sandbox-が動かない理由)、[MCP の契約](dev-methods/mcp-tool-contracts.md#答える人がいないときの問い合わせelicitation) |
| 10-23 | Copilot usage metrics API の `totals_by_client`（ツールごとのモデルの呼び出し・session・token） | Official / Improvement | [利用指標](copilot/README.md#agentic-cli-の-customization-利用指標) |
| 10-23 | Teams の GitHub app で、通知から Copilot に調査・修正・PR の作成。旧 app は 2026-11-16 に廃止 | Official / Improvement | [Teams](copilot/README.md#teams-の通知から修正pr-まで進める2026-10-23と旧-app-の廃止11-16) |
| 10-23 | Meta の Muse が日本で提供開始（北米以外で初）。専用の仮想マシンで動き、状況が変わったときや承認が必要なときに連絡してくる個人向けエージェント。高度な音声モード・独自のメールアドレスなどは日本での提供を別途案内 | Official / GA（一部機能は日本で未提供） | [10 節](#10-aiエージェントの実行基盤ハーネス)、[比較](dev-methods/hermes-agent.md#11-事業者が運営する選択肢--claude-duetchatgpt-の-dotsmeta-の-muse) |

この期間の修正は**特定の条件でだけ起きていた fail-open**（Windows の hook）でした。「hook は失敗したら止まる」と一般化せず、自分の端末の条件で止まることを確かめてください。通知を起点にした書き込みは、[会話の範囲と書き込む権限を分けて](dev-methods/skill-security.md#2026-10-2310-24-の権限境界の更新)扱います。

### 2026-10-22〜10-23 の更新 — sandbox の外で動いていたもの

対象期間の一次情報を 2026-10-23 に確認しました。Claude の apps・Platform・MCP・Agent Skills には新しい掲載がありません。release note と公式 docs の照合のみで、実機での検証は行っていません。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-22 | Claude Code 2.1.309。sandbox の Bash がシェルの起動ファイルを sandbox の外で実行していた問題、`--mcp-config` の設定ファイルの書き換え、`Edit(path)` の deny の回避、Windows の PowerShell hook の fail-open を修正。`sed -i` が `/rewind` で戻らない、`claude ultrareview` がワークスペースの信頼を要求 | Official / GA | [Claude Code](claude-code/basics.md#21309--sandbox-と権限の境界の修正rewind-で戻らない操作)、[巻き戻しの範囲](dev-methods/agent-reliability.md#ツールの巻き戻しが戻す範囲を確かめる) |
| 10-23 | Codex CLI 0.164.0。`/presets`、`/model`・`/permissions` の引数、enterprise MCP の認証、リモートの Bash での資格情報のマスク、sandbox の検査の強化 | Official / GA | [Codex CLI](codex/README.md#codex-cli-01640--presetsenterprise-mcp-の認証資格情報のマスク) |
| 10-22 | Copilot CLI 1.0.103。ACP の session が sandbox の設定に従う | Official / GA | [GitHub Copilot ガイド](copilot/README.md#cli-1010010102-と-vs-code-1143--sandbox-の既定とskillplugin指示の入り方) |
| 10-22 | Copilot の新機能の global default が GA（10-26 までに順次適用、未設定の項目に一度だけ効く）。usage metrics API が自作の Skill・agent・MCP server を名前で集計 | Official / GA・Improvement | [既定ポリシー](copilot/README.md#新機能の既定ポリシー--2026-10-22-から適用)、[利用指標](copilot/README.md#agentic-cli-の-customization-利用指標) |

この期間は、**sandbox を設定していても、その外で動いていた処理**の修正が目立ちました（Claude Code のシェル起動ファイル、Copilot CLI の ACP の session）。sandbox を境界として使う端末は、修正を含む版に揃えたうえで、[止めたつもりのものが止まっているか](dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)を確かめてください。

### 2026-10-18〜10-22 の更新 — 更新するだけで通るようになる変更

対象期間の一次情報を 2026-10-22 に確認しました。Codex（Stable は 0.163.0、以降は alpha のみ）・MCP・Agent Skills・Agent Plugins には新しい正式 release がありません。モデルの追加・価格、UI だけの更新は対象外です。release note と公式 docs の照合のみで、実機での検証は行っていません。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-19〜21 | Claude Code 2.1.304〜2.1.307。`allowedMcpServers` が一部の managed stdio server を絞り込まなくなる（`deniedMcpServers` が必要）、`sandbox.allowNestedUserNamespaces`、Mods の `decider: "person"`、`claude_code.safety_event`、HTTP MCP の二重送信と `--worktree` のコミット消失の修正、Code Review のレベル | Official / GA | [Claude Code](claude-code/basics.md#2130421307--統制が緩む変更と締まる見える変更)、[Mods](claude-code/mods.md#2130421305-で統制に使える部品が増えた) |
| 10-19〜21 | Copilot CLI 1.0.100〜1.0.102。sandbox が localhost・private network を既定で許可、GitHub のリンクからの「verified」な Skill / Plugin、信頼済みリポジトリの Plugin の自動導入、`.github/instructions` の自動適用 | Official / GA | [GitHub Copilot ガイド](copilot/README.md#cli-1010010102-と-vs-code-1143--sandbox-の既定とskillplugin指示の入り方) |
| 10-19 頃 | VS Code 1.143。Copilot harness が新規 session の既定、必須の agent plugin の自動導入、session ごとの sandbox 切り替え | Official / Stable（一部 Preview / Experimental） | 同上 |
| 10-21 | Claude Duet。接続したアプリを見張り、必要なときだけ連絡するエージェント型アプリ（米国の Pro / Max、ウェイトリスト制） | Official / Research Preview | [10 節](#10-aiエージェントの実行基盤ハーネス)、[比較](dev-methods/hermes-agent.md#11-事業者が運営する選択肢--claude-duetchatgpt-の-dotsmeta-の-muse) |
| 10-21 | Claude API version `2026-10-21` と SDK / `ant` CLI 2.0（sampling パラメータの削除、`--api-key` の削除、Apache 2.0） | Official / GA | [7-5 節](#api-version-2026-10-21-と-ant-cli-202026-10-21) |
| 10-20 | Inference hooks の Beta 終了、組織単位の Web fetch の制限、user profiles と organization webhooks（Beta） | Official / GA（webhooks は Beta） | [セキュリティ](dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)、[ID・認可](dev-methods/agent-identity.md#誰のための-request-かをモデル提供者に伝える--claude-api-の-user-profiles2026-10-20) |
| 10-19〜20 | Copilot model policy API、GitHub package firewall（npm のみ） | Official / GA・Public Preview | [model policy API](copilot/README.md#モデルの方針を-api-で管理する--copilot-model-policy-api2026-10-19)、[セキュリティ](dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新) |

この期間は、**更新するだけで今までより通るようになる変更**が Claude Code（MCP の allowlist）と Copilot CLI（sandbox のローカルネットワーク）の両方で入りました。製品の更新を配る前に、[止めたつもりのものが止まっているか](dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)を検証用の端末で確かめてください。

### 2026-10-15〜10-17 の更新 — 無人実行の既定値と、会話から届く範囲

対象期間の一次情報を 2026-10-17 に確認しました。前回の一覧の確認後に Claude Code 2.1.302 が出たほか、10-15 公開の GitHub in Slack / Teams と Claude Compliance API の更新が前回の一覧に入っていなかったため、ここで扱います。Copilot CLI（最新 1.0.98）・Codex（Stable 0.163.0）・MCP・Agent Skills・Agent Plugins には新しい正式 release がありません。モデルの提供・価格（Opus 5.5 の Fast mode など）、Claude Design の終了案内、UI だけの更新は対象外です。release note と公式 docs の照合のみで、実機での検証は行っていません。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-16 | Claude Code 2.1.302。`-p` / SDK の開始モードを `default` に揃える条件、fork subagent が `-p`・SDK・desktop・VS Code でも既定に、desktop / VS Code の subagent は常に background、`prompt` / `agent` hook は同一イベント 12 並列まで、`CLAUDE_CODE_AUTO_MODE_MODEL` | Official / GA | [Claude Code](claude-code/basics.md#21302--無人実行の開始モードと-subagent-の実行方式)、[マルチエージェント](dev-methods/multi-agent.md#3-agent-as-tool-専門作業を隔離して呼び出す)、[ハーネス](dev-methods/harness.md#同じハーネスでも起動経路で既定が違う--claude-code-21302) |
| 10-16 | Claude Code 2.1.302。失敗した scheduled routine の最初からの再実行と run の状態表示、MCP `2026-07-28` の省略可能な field、Plugin の設定書き込み、reftable・worktree・exFAT の修正 | Official / GA | [定期実行の再実行](dev-methods/loop-engineering.md#定期実行の再実行と外部副作用--claude-code-21302)、[信頼性の検証](dev-methods/agent-reliability.md#workflow-と-mcp-の再開を検証する)、[Plugin の可搬性](dev-methods/plugin-portability.md#claude-code-21302--mcp-の省略可能な-field-と-plugin-の設定書き込み) |
| 10-15 | GitHub in Slack / Teams が 1 つの会話で複数の repository を扱う。共有メッセージ・スレッドを文脈に使う | Official / Improvement | [GitHub Copilot ガイド](copilot/README.md#slack--teams-から複数の-repository-を扱う2026-10-15) |
| 10-15 | Claude Compliance API の `user_preferences`。保存された Instructions for Claude と Cowork の Global instructions を取得（`read:compliance_user_data`） | Official / Beta（Enterprise） | [Skill / Plugin のセキュリティ](dev-methods/skill-security.md#2026-10-1510-17-の権限境界の更新)、[業務で安全に使う](business/safety.md#外部への送信とファイルの保持) |

この期間は、**同じツールでも起動経路によって既定が違う**こと（Claude Code の `-p`・SDK・desktop・VS Code）と、**会話の見える範囲と操作できる範囲が別である**こと（Slack / Teams の複数 repository）が目立ちました。無人実行では開始モードを明示し、定期実行の外部への書き込みは製品側の修正後も[冪等に](dev-methods/loop-engineering.md#定期実行の再実行と外部副作用--claude-code-21302)してください。

### 2026-10-14〜10-16 の更新 — 許可の一致範囲と、統制を入れたときの切り替わり

対象期間の一次情報を 2026-10-16 に確認しました。前回の一覧の確認後に Claude Code 2.1.299〜2.1.301 と Codex 0.163.0（Stable）が出たため、ここで扱います。Claude Managed Agents の web ツールの制限（10-07）は前々回の期間ですが、一覧に含めていなかったため追加します。モデルの追加・廃止・価格（Gemini 4 Argon、Opus 5.5 の Fast mode、Copilot の 11 月のモデル廃止など）と UI だけの更新は対象外です。release note と公式 docs の照合のみで、実機での検証は行っていません。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-14〜15 | Claude Code 2.1.299〜2.1.301。MCP の allow rule と agent の `tools:` が完全一致に、`UserPromptSubmit` が Skill の展開前に、hook の `updatedInput` を検証、plugin hook の失敗は拒否、`tool_decision` に classifier の判定 | Official / GA | [Claude Code](claude-code/basics.md#2129921301--mcp-の許可ルールの完全一致化と-hook-の-fail-closed-化) |
| 10-14 | VS Code 1.142。managed の `permissions` / `sandbox` で Copilot harness が必須になり Claude・Codex・terminal chat が使えなくなる、permission mode の個別制御、Local harness の Windows sandbox の廃止 | Official / Stable | [VS Code 1.142](copilot/README.md#vs-code-1142--統制を入れると-copilot-harness-へ移るpermission-mode-を絞る) |
| 10-14 | Copilot CLI 1.0.98（再開時に放棄された承認待ちを再開しない）、HydraFusion の更新と HydraFusion Max | Official / GA（HydraFusion は Research preview） | [CLI](copilot/README.md#cli-10961097--hook-の適用範囲と無人実行での承認)、[HydraFusion](copilot/README.md#hydrafusion--モデルピッカーに出る調整役) |
| 10-14 | Claude API・Managed Agents の OpenTelemetry export。session の turn と tool 実行を自分の監視基盤へ送る | Official / Beta | [ハーネス](dev-methods/harness.md#claude-apimanaged-agents-の-trace-を自分の監視基盤へ送る2026-10-14beta) |
| 10-07 | Claude Managed Agents の `web_fetch` が session に既出の URL だけを取得、`allowed_hosts` が web ツールにも適用 | Official / Beta（Managed Agents） | [Web ツールの URL 制限](dev-methods/skill-security.md#web-ツールが取得できる-url-を絞る2026-10-07) |
| 10-15 | GitHub の agentic autofix for code scanning alerts と AI Scan for pull requests | Official / GA | [agentic autofix と AI Scan](copilot/README.md#セキュリティ-alert-を直すエージェントとpr-の脆弱性検出--agentic-autofix-と-ai-scan)、[検査の通過と正しさ](dev-methods/evals.md#検査ツールが通ったことを修正の正しさと混同しない) |
| 10-15 | Codex CLI 0.163.0。再開時の permission / network 承認の復元、network proxy の強化、応答中の follow-up が即座に steer | Official / GA | [Codex CLI](codex/README.md#codex-cli-01630--再開時の権限復元network-proxy-の強化応答中の-steer)、[追加指示](dev-methods/agent-commands.md#background-agent-への追加指示と-tool-の発見) |

この期間は、**既存の許可が狭まる変更**（Claude Code の MCP rule）と、**統制を強めると使える harness が変わる変更**（VS Code 1.142）が同時に入りました。どちらも更新や policy の配布の前に、検証用の端末で[許可・拒否の両方を確かめる](dev-methods/skill-security.md#2026-10-1410-16-の権限境界の更新)必要があります。

### 2026-10-10〜10-14 の更新 — policy を確実に届け、無人実行の承認を見直す

対象期間の一次情報を 2026-10-14 に確認しました。期間中の更新は GitHub Copilot が中心で、Claude Code（最新は 2.1.296）・Claude Platform・Codex（Stable は 0.162.1、以降は alpha のみ）・MCP・Agent Skills には新しい正式 release がありません。VS Code 1.141 は 10-07 公開ですが、前回の一覧に含めていなかったためここで扱います。モデルの追加・価格・課金表示、UI だけの更新は対象外です。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-13 | Copilot managed settings の `forceRemoteSettingsRefresh`（policy を確認できなければ fail-closed）と、`sandbox` キーの最小 client version | Official / Improvement | [強制更新と最小 version](copilot/README.md#managed-settings-の強制更新と最小-client-version2026-10-13) |
| 10-12 | Copilot telemetry の `telemetry.capture.identity` と、本文の 5 種類の capture class（既定はすべてオフ） | Official / Improvement | [OTel の設定](copilot/README.md#誰の操作かを付ける本文を種類ごとに取る2026-10-12)、[観測データの比較](dev-methods/harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions) |
| 10-12〜13 | Copilot CLI 1.0.96〜1.0.97。agent 単位の hook、Autopilot での `ask` → deny、permission の判定主体の表示、再開時の plugin hook の修正 | Official / GA | [CLI の hook と承認](copilot/README.md#cli-10961097--hook-の適用範囲と無人実行での承認)、[Plugin の読み込み](dev-methods/plugin-portability.md#copilot-cli-10961097--plugin-の読み込みと再開時の-hook) |
| 10-10 | Copilot for JetBrains。MCP server の自動起動の無効化、managed default model、IDE 2025.1 のサポート終了 | Official / GA | [JetBrains](copilot/README.md#jetbrains2026-10-10-mcp-を自動で起動しない既定モデルを管理する) |
| 10-07 | VS Code 1.141。Agent の sandbox と必須化（Preview）、旧 policy の移行、`send_message`、Worktree cleanup、Codex の引き継ぎ | Official / Stable（一部 Preview） | [VS Code 1.141](copilot/README.md#vs-code-1141--sandbox-の必須化旧-policy-の移行session-間の指示)、[send_message](dev-methods/agent-commands.md#session-間でメッセージを送る--vs-code-1141-の-send_message)、[Codex の引き継ぎ](codex/README.md#vs-code-1141-で-codex-chat-を引き継ぐ) |

導入時は、[policy の配布と client の更新の順番](dev-methods/skill-security.md#2026-10-1010-14-の権限境界の更新)と、無人実行で `ask` が deny になる前提で hook を書き直す必要がないかを確認してください。

### 2026-10-03〜10-10 の更新 — workflow と権限の引き継ぎ

対象期間の一次情報を 2026-10-13 に再確認しました。詳しい設定・前提・制限はリンク先へ集約しています。一般的なモデル性能・価格と、期間後の更新はこの一覧の対象外です。

| 公開日（公式掲載日 / release の UTC 日付） | 更新 | 提供元・状態 | 詳細 |
|---|---|---|---|
| 10-09 | Claude Managed Agents Dynamic Workflows。server が program と複数 agent の background run を管理 | Official / Preview（Beta） | [実行方式の比較](dev-methods/harness.md#claude-managed-agents-の-dynamic-workflows)、[event と停止条件](dev-methods/loop-engineering.md#background-workflow-run-の終了を追う) |
| 10-08〜09 | Claude Code 2.1.295〜2.1.296。hook failure の block、managed policy、MCP・workflow の修正 | Official / GA | [フックの失敗と統制](claude-code/basics.md#フックの実行失敗も止める--2129521296) |
| 10-05〜09 | Copilot CLI 1.0.92〜1.0.95。token・domain 上限・承認・credential 注入先を分離 | Official / GA | [CLI の境界と設定移行](copilot/README.md#cli-10921095--token通信先承認を別々に制御する) |
| 10-05〜09 | Codex 0.160.1〜0.162.1。権限の維持、MCP auth、OS ごとの sandbox 修正、worktree / tool search | Official / Stable（機能条件あり） | [Codex CLI](codex/README.md#codex-cli-0160101621--権限を維持して再開する) |
| 10-08 | ChatGPT Plugin RBAC と Codex desktop の faster steering | Official / GA（steering は展開中） | [Plugin access](dev-methods/plugin-portability.md#chatgpt-の-plugin-access-を-role-ごとに決める)、[追加指示](dev-methods/agent-commands.md#background-agent-への追加指示と-tool-の発見) |

導入時は「機能が増えたか」に加え、[拒否が維持されるか](dev-methods/skill-security.md#2026-10-0310-10-の権限境界の更新)と [再開しても副作用を重複させないか](dev-methods/agent-reliability.md#workflow-と-mcp-の再開を検証する)を確認してください。

## このページの更新履歴

| 日付 | 変更内容 |
|------|---------|
| 2026-12-03 | 12月1日・2日（JST）公開の CLI 更新記事を掲載した。 |
| 2026-11-30 | Claude Code の接続診断記事を掲載し、過去の週次更新をまとめた。 |
| 2026-11-28 | MCP サーバーからの Skill 読み込み、Copilot レビューの請求先、Copilot・Codex CLI の変更を掲載した。 |
| 2026-11-21 | #324 の配布・権限・接続先の差分を追加。Copilot の Plugin 統制 / team default / code review / connectors、Claude Code 2.1.326、Codex 0.170 / 0.171 を反映した。 |
| 2026-11-14 | #318 の信頼・認証・配布の差分を追加。Claude Code 2.1.321 / 2.1.323、Codex 0.168 / 0.169、MCP C# SDK 2.4、Copilot app の GHES 対応と Enterprise seat API を反映した。 |
| 2026-11-07 | #311 の承認・MCP 寿命・計測差分を追加。network policy の移行条件、拡張を宣言する server の lease、override の省略・置換・解除を区別した。 |
| 2026-11-07 | #309 の未掲載差分を製品別ページへ反映。write・policy・認証・Plugin の強制力と、再開時の確認手順を追加した。 |
| 2026-11-04 | [10-29〜11-04の週次記事](dev-methods/agent-updates-2026-11-04.md)を追加。APM の更新 PR、Message threads、CLI の再開修正、実行環境と BYOK 指標を、更新・再開・改善の管理という切り口で整理した。 |
| 2026-10-28 | 10 節と「2026-10-23〜10-24 の更新」に Meta の Muse（2026-10-23 に日本で提供開始）を追加し、Hermes Agent・Claude Duet・dots との[比較表](dev-methods/hermes-agent.md#11-事業者が運営する選択肢--claude-duetchatgpt-の-dotsmeta-の-muse)に日本からの利用可否の行を加えた |
| 2026-10-28 | 冒頭に「2026-10-23〜10-24 の更新」の一覧を置き、[週次記事](dev-methods/agent-updates-2026-10-27.md)の補足で触れた Claude Code 2.1.310・Copilot の `totals_by_client`・Teams の通知からの PR を、製品別ページへ詳しく反映した |
| 2026-10-27 | [週次記事](dev-methods/agent-updates-2026-10-27.md)を追加。Copilot assisted permissions の GA・CLI 1.0.104、Claude Code 2.1.311、Work / Codex の Terra を、承認・再開・画面操作の軸で整理した。前週10-23の補足は区別した。 |
| 2026-10-23 | 冒頭に「2026-10-22〜10-23 の更新」の一覧を置き、Claude Code 2.1.309・Codex CLI 0.164.0・Copilot CLI 1.0.103・Copilot の global default の GA と usage metrics の変更を製品別ページへ集約した |
| 2026-10-22 | 10-18〜10-22 の更新を追加した。10 節に Claude Duet（Research Preview）、7-5 節に API version `2026-10-21` と `ant` CLI 2.0、12 節に Inference hooks の Beta 終了と判定を通らない経路。冒頭に「2026-10-18〜10-22 の更新」の一覧を置き、Claude Code 2.1.304〜2.1.307・Copilot CLI 1.0.100〜1.0.102・VS Code 1.143 の詳細は製品別ページへ集約した |
| 2026-10-21 | 10 節に Hermes Agent（Nous Research の OSS の常駐型エージェント）を追加し、gateway・cron の `[SILENT]` / `wakeAgent`・モデルの選び方・公開前の最低ラインを [解説ページ](dev-methods/hermes-agent.md) にまとめた |
| 2026-10-19 | 13 節に MCP の Skills 拡張（`io.modelcontextprotocol/skills`、SEP-2640 は Final）を追加し、Skill を MCP server から Resources として配る仕組み・対応状況・内容に結びついた承認を [解説ページ](dev-methods/skills-over-mcp.md) にまとめた。7 節の冒頭からも誘導した |
| 2026-10-18 | 7 節に「7-6. pnpm」を新設し、pnpm 12.11.0（2026-10-09）の agent skills（依存パッケージに同梱された Skill を、承認したものだけエージェントのスキルディレクトリへリンクする）を追加した。比較表を 5 つへ拡張し、承認がパッケージ単位で以降のバージョンにも及ぶ点を [Skill / Plugin のセキュリティ](dev-methods/skill-security.md#承認の記憶がどこまで及ぶか)に追加した |
| 2026-10-17 | 10-15〜10-17 の Claude Code 2.1.302（無人実行の開始モード・subagent の既定・routine の再実行・MCP 互換）・GitHub in Slack / Teams の複数 repository 対応・Compliance API の保存済み指示の取得（Beta）を追加し、製品別の詳細へリンクした |
| 2026-10-16 | 10-14〜10-16 の Claude Code 2.1.299〜2.1.301・VS Code 1.142・Copilot CLI 1.0.98・HydraFusion・Claude Managed Agents（OTel export と web ツールの制限）・agentic autofix / AI Scan の GA・Codex 0.163.0 を追加し、製品別の詳細へリンクした |
| 2026-10-14 | 10-10〜10-14 の Copilot の managed settings・telemetry・VS Code 1.141・Copilot CLI 1.0.96〜1.0.97・JetBrains の更新を追加し、製品別の詳細へリンクした |
| 2026-10-13 | 10-03〜10-10 の workflow・権限・MCP・Plugin 更新を再確認し、製品別の詳細と運用検証へリンクした |
| 2026-10-08 | 13 節に ChatGPT の MCP Events（draft 仕様への部分対応）と Plugin Extensions を追加し、独立ページ [MCP Events](dev-methods/mcp-events.md) へ誘導した |
| 2026-10-08 | 9-2 節・12 節に 2026-09-26〜10-03 の残りの更新を追加した。VS Code 1.140（Copilot harness、Agents window の複数フォルダの session と remote host への委任＝Experimental、MCP の保存先、OTel の identity capture）、Claude Code 2.1.285〜2.1.288（remote MCP の二重実行、`bash -c` 内の危険な `rm`、フックのスキップ、`allowedProviders`、`prompt_text`）、Copilot CLI 1.0.89〜1.0.91（`.claude/rules` 互換、`--mcp-github-auth`、`copilot sandbox ca`）、Codex CLI 0.160.0。詳細は各製品ページへ集約した |
| 2026-10-08 | 12 節に Claude Code 2.1.292 の UNC パス・Windows の別表記・リンク差し替え・sandbox 読み取り拒否パスの修正を追加し、共有フォルダを扱う前の確認を 4 つの層に分けた。詳細は Claude Code のカスタマイズ機能へ集約した |
| 2026-10-08 | 12 節に Claude Code 2.1.294 の自然言語フック（`prompt` / `agent`）の修正を追加し、命令文で書いたフックのすり抜けと、Stop / SubagentStop の早期終了の改善を分けて整理した。詳細は Claude Code のカスタマイズ機能と評価のページへ集約した |
| 2026-10-08 | 12 節に Copilot の local sandbox の GA（2026-10-07、CLI・app・Agent Host を使う VS Code）を追加し、MXC、CLI と app の制御範囲の差、managed settings による必須化、リモート MCP が対象外である点を整理した。詳細は Copilot ガイドへ集約した |
| 2026-10-08 | 12 節に Copilot CLI 1.0.94-0 のローカルモデル（Ollama）の発見を追加し、モデルの選択・送信先・offline mode・telemetry が別々の設定であることを整理した。詳細は Copilot ガイドへ集約した |
| 2026-10-08 | 10 節に GitHub Copilot の HydraFusion（VS Code / app へ拡大、Research preview）と Dynamic workflows（Public preview）を追加し、「複数モデル」と「コードで定義した複数エージェント」を区別した。詳細は Copilot ガイドとマルチエージェントのページへ集約した |
| 2026-10-06 | 6 節に GitHub Copilot の Computer Use（CLI / app、2026-10-01、Public Preview）を追加し、Codex / ChatGPT・OpenAI Agents API と実行場所・承認・管理方法を比較した。詳細は Copilot ガイドへ集約した |
| 2026-10-05 | Claude Code 2.1.287〜2.1.289 の Mods（プラグインが Claude Code 内部で動き、画面描画・ツール呼び出しまで書き換えられる）を 12 節へ追加し、信頼境界と組織での止め方を詳細ページへ集約した。9-1 節に Copilot code review の API 対応（2026-10-02）と、`Default` が `Balanced` を使う変更の実施を反映した。Copilot のモデル廃止（2026-10-02 実施・2026-10-19 予定）は Copilot ガイドへ追加した |
| 2026-10-02 | Codex Cloudの環境公開・再公開・接続・共有と、Security Cloud（Research Preview）の検査からdraft PRまでのレビュー手順を詳細ページへ追加した。 |
| 2026-10-01 | ChatGPTのdots・Team Tasksを個人のScheduled tasksと区別し、実行主体・接続・共有・停止方法と業務テンプレートへの導線を追加した。 |
| 2026-09-30 | OpenAI Agents APIのComputer Use、Responses APIのMulti-agent Beta、GPT-6.1 SolとCodex CLI 0.158〜0.159系を追加した |
| 2026-09-27 | Claude Code 2.1.283 の auto mode の開始モード拡大・`availableModelsMatch` / `deniedModels`・`/doctor prompt-audit`、Copilot CLI 1.0.87 / 1.0.88 の managed settings 適用範囲、Compliance API の取得範囲と Activity Feed の変更を 12・15 節へ追加した。7 節の比較表で `npx skills` のバージョン固定を CLI 1.5.24 以降の状況に合わせた |
| 2026-09-27 | 11 節にエージェントの記憶基盤（GBrain・Mem0・Graphiti / Zep・Letta）の比較ページへの導線を追加し、RAG アプリとの境界を整理した |
| 2026-09-27 | Copilot app local sandbox、VS Code 1.139 remote Dev Container、Codex CLI 0.157、Claude inline tools・Claude Code 2.1.280〜2.1.282、Copilot新機能の既定ポリシー（2026-10-22適用）を10・12節へ追加し、実行場所・通信・managed policy・観測の境界を整理した |
| 2026-09-23 | エージェント生成PRのマージ後90日のrevert・churn・レビュー負荷を、観察研究の母数と限界つきで15節へ追加した |
| 2026-09-23 | Claude Opus 5.5・GPT-6 Sol / Luna の利用場所と、Codex CLI 0.156 系の作業導線を製品別ページに反映した |
| 2026-09-23 | JetBrains 1.18.0 の assisted approvals（Public Preview）と共有 Skill・MCP ツール制御を、既存の managed permissions / sandbox と分けて整理した |
| 2026-09-23 | Copilot appのOpenTelemetry実行トレースを、利用集計・本文取得と区別し、managed settingsリファレンスとの対象表記差を記録した |
| 2026-09-23 | 15 節へ Skill の選択精度・手順遵守・未起動を分ける評価を追加し、Strands Evals と AgentCore Evaluations の実装例を詳細ページへ反映した |
| 2026-09-20 | Claude Code 2.1.271〜2.1.277、VS Code 1.138、Codex CLI 0.155.0、Copilot CLI customization metrics、Claude Messages API on-demand compactionを追加し、読み込み・実行・承認・観測の境界を整理した |
| 2026-09-18 | 14 節でSpec Kit・OpenSpec・BMAD Method・Kiro Specsを、方法論 / framework / 製品機能、成果物、承認点、実装後の同期方法で比較した |
| 2026-09-18 | 12 節にend-user OAuth consentとsession bindingを追加し、外部providerへの接続同意と個別操作のhuman approvalを分離した |
| 2026-09-18 | 15 節にObserve → Evaluate → Recommend → Validate → Experiment → Promoteの改善ループと、AgentCore OptimizationのGA / Preview境界を追加 |
| 2026-09-18 | 10 節にOpenAI Agents API（Public Beta）を追加し、managed Codex harnessとsandbox / application serverの責任を分離した |
| 2026-09-18 | 8 節の Google を「Skillのみ」から、Skill単体と Agent Plugins 1.0.0 準拠の `google-cloud-developer` Pluginを併用する現行構成へ更新 |
| 2026-09-17 | 15 節でSkill / Plugin変更時の回帰評価、本番エージェントの品質評価、インフラ監視を分離。Amazon Bedrock AgentCore Evaluations（Official / GA）はAWS固有の実装例として詳細ページへ追加した |
| 2026-09-15 | Kiro IDEのCVE-2026-89332を、承認画面の表示と副作用の停止を分けて検証する事例として追加。詳細はSkill / Plugin のセキュリティへ集約した |
| 2026-09-12 | GitHub / Claude の実行時権限制御、VS Code 1.137 Automations、Codex MCP server 廃止、Claude Code の Plugin eval、Copilot code review と Agents 利用指標を追加。詳細は各製品・開発手法ページへ分離した |
| 2026-09-09 | 13 節を「MCP 2026-07-28 仕様と移行時の確認」に改題し、「tier 1 SDK が後方互換を保っているため利用者側の作業は不要」という断定を、既製クライアント利用者・SDK 開発者・独自サーバー運用者・拡張利用者で分けた役割別の確認事項の表へ置き換えた。stateless core でもアプリケーション状態は明示的なハンドルで保持できる点を補足した |
| 2026-09-09 | 13 節「拡張」に、独立ページ [MCP Apps — 会話内にUIを追加する](dev-methods/mcp-apps.md) への誘導を追加。仕組み・最小例・対応ホストの確認と fallback・データ露出範囲を新ページに整理した |
| 2026-09-09 | 10 節に、独立ページ [長時間タスクの信頼性設計](dev-methods/agent-reliability.md) への誘導を追加。time horizon と実行時間の違い、checkpoint・retry・冪等性・reliability budget を新ページに整理した |
| 2026-09-09 | 10 節に、独立ページ [マルチエージェントを使う境界線](dev-methods/multi-agent.md) への誘導を追加。agent-as-tool・supervisor・peer/team の使い分けと、向く仕事・向かない仕事の判断基準を新ページに整理した |
| 2026-09-09 | 7 節に「7-5. `ant apply`」を新設し、クライアントへの配布（Plugin / APM）と **Claude API 上のリソース管理**のレイヤー差を整理。9 節に「9-3. PR を merge-ready にするまで」を新設し、Agent Merge（VS Code 1.136、Preview）と Copilot approvals（2026-09-01、Public Preview）を、approval assessment / approval / required approval の区別とともに追加 |
| 2026-09-08 | 12 節に、独立ページ [AIエージェントのID・認可・委任権限](dev-methods/agent-identity.md) への誘導を追加。エージェント固有 ID・委任・OAuth scope・control plane を新ページに整理した |
| 2026-09-08 | 13 節「A2A が AAIF に合流」に、独立ページ [MCP と A2A — 役割の違いと併用方法](dev-methods/agent-protocols.md) への誘導を追加。両プロトコルの中核概念・併用構成・導入判断を新ページに整理した |
| 2026-09-08 | 6 節（Computer Use / Browser Use）を要約 + 独立ページ [エージェントに外部操作を与える手段の選び方](dev-methods/tool-selection.md) へ誘導する形に整理し、Google の Gemini Computer Use（2026-06-24）を追記 |
| 2026-09-07 | 10 節に OpenTelemetry GenAI semantic conventions（Claude Code・Codex CLI・VS Code Copilot Chat の対応状況）を追加し、[ハーネス](dev-methods/harness.md) へ誘導。[コーディングエージェントの選び方](dev-methods/coding-agents.md) に非同期・クラウド型（Jules・Antigravity）との軸を追加 |
| 2026-09-07 | 「15. Skill / エージェントの評価（evals）」を新設し、独立ページ [Skill / エージェントの評価（evals）](dev-methods/evals.md) へ要約 + 誘導した（`skill-security.md` の「導入前」に対する「導入後」の話として位置づけ） |
| 2026-09-06 | 「14. 仕様駆動開発（SDD）」を新設し、独立ページ [仕様駆動開発（SDD）](dev-methods/spec-driven.md) へ要約 + 誘導した（AI-DLCとの対象範囲の違いも整理） |
| 2026-09-06 | 13 節に A2A の AAIF 合流（2026-08-17）を追加。MCP と A2A の役割の違い（ツール接続とエージェント間連携）を整理し、7-2 節の ARD の A2A への言及からつないだ |
| 2026-09-05 | 7 節に「7-4. APM」を新設し、比較表を 4 つへ拡張して**「命令的か宣言的か」**の軸を立てた。`npx skills` の提供元表記に、ベンダー公式スキルの導入経路にもなっている実態の注記を追加 |
| 2026-09-05 | 8 節に「ベンダー公式スキルの登場」を追加（AWS・Microsoft・Google の公式リポジトリと、可搬形式に乗っているかが提供元で割れる実態）。Anthropic の公式ディレクトリ `claude-plugins-official` への言及を [Claude Code のカスタマイズ機能](claude-code/basics.md#公式ディレクトリ-claude-plugins-official) に新設し、8 節から誘導 |
| 2026-09-03 | 8 節の可搬性の説明（パッケージの構成・`$schema` によるオプトイン）を独立ページ [プラグインの可搬性](dev-methods/plugin-portability.md) へ分離し、本節には要約とリンクを残した。対応状況表は寿命が違うため 8 節に据え置き |
| 2026-08-31 | 10 節に Kiro Crew（AWS が 2026-08-04 に Apache-2.0 で公開した常駐型ハーネス）を追加し、[ハーネス](dev-methods/harness.md) と [ループエンジニアリング](dev-methods/loop-engineering.md) へ反映。8 節に Kiro の製品構成（IDE / CLI / Crew）の補足を追記 |
| 2026-08-30 | 13 節に 2026-08-22 公開の MCP ロードマップ（5 つの重点領域）を追加し、確定仕様との区別を明示。Codex の Scheduled tasks / 他エージェントからの取り込みを[ループエンジニアリング](dev-methods/loop-engineering.md)と[Codex ガイド](codex/README.md)へ反映。12 節に統制の 3 段階（導入前・推論前・実行後）を追記 |
| 2026-08-29 | 「11. エージェントに渡す知識（オントロジー）」を新設し、[オントロジー](dev-methods/ontology.md) へ誘導（従来の 11・12 節は 12・13 節へ繰り下げ）。ハーネス・セキュリティと同じ「要約 + 独立ページ」の扱いに揃えた |
| 2026-08-28 | 10 節にループエンジニアリング（Addy Osmani が 2026-06-07 に命名）の要約を追加し、独立ページ [ループエンジニアリング](dev-methods/loop-engineering.md) へ誘導 |
| 2026-08-22 | 恒常的な解説だった 2 節を独立ページへ分離（[ハーネス](dev-methods/harness.md) / [Skill / Plugin のセキュリティ](dev-methods/skill-security.md)）。本ページには要約とリンクを残し、7 節以降をテーマ順（発見・配布 → 実行基盤 → 安全 → プロトコル）へ並べ替え |
| 2026-08-21 | 10 節に Snyk「ToxicSkills」調査の定量データを追加（一次記事を取得して検証）。MCP allowlists / managed settings の適用対象に JetBrains（2026-08-18 発表）を追記 |
| 2026-08-21 | 9 節に「ハーネスエンジニアリングという実践」を追加（Mitchell Hashimoto / OpenAI の 2026-02 の記事） |
| 2026-08-18 | 9 節に QM（Y Combinator の OSS ハーネス）を追加。ハーネスとコーディングツールの層関係、Skill の共有モデル、3 つのセキュリティポスチャを整理 |
| 2026-08-17 | 「10. Skill / Plugin のセキュリティ」「11. Skill が動く場所の広がり」「12. MCP の次期仕様」を新設。8 節を仕様原文で検証し、マニフェストの記述・MCP 設定の位置・可搬性の説明を訂正 |
| 2026-08-13 | 「Agent Plugins 1.0.0」を追加（マルチベンダー共通エージェント設定標準） |
| 2026-08-13 | 「AIエージェントの実行基盤（ハーネス）」を追加（Microsoft Copilot Studio を例に解説） |
| 2026-08-01 | 「Skill の発見・配布・更新」を追加（`gh skill` / Agent Finder・ARD / Copilot Plugins） |
| 2026-07-29 | 常設ページ化（旧タイトル「2026年7月版」）。ガイド全体の更新は [更新履歴（CHANGELOG）](../CHANGELOG.md) を参照 |
| 2026-07-22 | 初版公開（Matt Pocock's Skills / Context7 / Firecrawl / Vercel / Record & Replay / Computer Use の6テーマ） |

## 動画チャプター対応表

| 時刻 | テーマ | このページで扱う内容 |
|------|--------|----------------------|
| 07:43 | Matt Pocock's Skills | 実務開発プロセスを分割・合成可能なSkillにする |
| 15:08 | Context7 | 最新のライブラリ文書をSkillsまたはMCPで取得する |
| 15:55 | Firecrawl | 検索・スクレイピング・ブラウザ操作をエージェントへ追加する |
| 18:41 | Vercel | Agent Skillsの配布基盤とVercel公式Skill集 |
| 21:08 | Record & Replay | 人間の操作を見せて再利用可能なSkillへ変換する |
| 24:51 | Computer Use / Browser Use | デスクトップ／ブラウザGUIを視覚的に操作する |

> `Versel` ではなく、正式な表記は **Vercel** です。

> 「[7. Skill の発見・配布・更新](#7-skill-の発見配布更新)」以降は動画チャプター外の追補です。[配布と発見の仕組み](#7-skill-の発見配布更新)、[共通パッケージ標準](#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準)、[Skill が動く場所](#9-skill-が動く場所の広がり)、[実行基盤](#10-aiエージェントの実行基盤ハーネス)、[エージェントに渡す知識](#11-エージェントに渡す知識オントロジー)、[導入時の安全性](#12-skill--plugin-のセキュリティ)、[MCP 2026-07-28 仕様と移行時の確認](#13-mcp-2026-07-28-仕様と移行時の確認)、[仕様駆動開発](#14-仕様駆動開発sdd)、[評価（evals）](#15-skill--エージェントの評価evals)を扱います。

---

## 全体像

| 分類 | 代表例 | エージェントに追加するもの | 向いている用途 |
|------|--------|----------------------------|----------------|
| 開発プロセス | mattpocock/skills | 要件整理、設計、TDD、レビューの手順 | AI駆動開発の品質安定化 |
| 最新ドキュメント | Context7 | バージョン別API・コード例 | ライブラリ仕様の確認 |
| Webデータ | Firecrawl | 検索、抽出、クロール、操作 | 調査、RAG、サイト分析 |
| Skill配布・実践 | Vercel / skills.sh | Skillの検索・導入、React等の公式知見 | Skill導入とWeb開発 |
| 操作の記録 | Record & Replay | 実演から生成した再利用可能なSkill | 定型GUI業務 |
| GUI実行 | Computer Use / Browser Use | 画面認識、クリック、入力、検証 | APIのないアプリやWeb画面 |
| 発見・配布・更新 | `gh skill` / Agent Finder / Copilot Plugins / pnpm | Skillを探す・固定する・組織へ配る・依存ライブラリから受け取る仕組み | 導入後の運用と組織標準化 |
| 業界標準 | Agent Plugins 1.0.0 | `SKILL.md` / `mcp.json` の共通パッケージ形式 | マルチベンダー間のSkill・MCP設定共有 |
| 実行基盤（ハーネス） | Microsoft Copilot Studio / QM | エージェントを動かす裏側の仕組みを理解する（[解説](dev-methods/harness.md)） | エージェント設計・運用の全体把握 |
| 渡す知識 | オントロジー / ナレッジグラフ | 業務の語彙・関係・規則を定義してエージェントへ渡す（[解説](dev-methods/ontology.md)） | 用語のゆれ・根拠の説明が要る業務 |
| 安全性 | `gh skill preview` / MCP allowlists | 導入前の内容確認と、組織での許可範囲の限定（[解説](dev-methods/skill-security.md)） | 業務利用・組織展開の前提 |
| 実行される場所 | Copilot code review / IDE の Skill 管理 | 対話の外（レビュー・IDE の常設機能）での実行 | 規約の自動適用と定常運用 |
| 仕様駆動開発（SDD） | Spec Kit / OpenSpec / BMAD / Kiro Specs | 仕様 → 計画 → タスクを構造化し、変更規模に合うprocessを選ぶ（[解説](dev-methods/spec-driven.md)） | 機能開発を仕様から実行可能にしたい場合 |
| 評価（evals） | SkillsBench / skill-eval-harness | 導入した Skill が実際に効いているかを測る仕組み（[解説](dev-methods/evals.md)） | Skill・Skill 変更の効果を継続的に確認したい場合 |

---

## 1. Matt Pocock's Skills

[mattpocock/skills](https://github.com/mattpocock/skills) は、「vibe coding」ではなく実務エンジニアリングを安定して進めるためのSkill集です。巨大な一枚岩の開発手順ではなく、小さく変更しやすいSkillを組み合わせます。

2026年7月時点では、従来の `to-prd` / `to-issues` から、現在の構成へ発展しています。

| 段階 | 主なSkill | 役割 |
|------|-----------|------|
| 認識合わせ | `grill-me` / `grill-with-docs` | 曖昧な要件や設計判断を質問で詰める |
| 仕様化 | `to-spec` | 会話を仕様としてIssue trackerへ公開する |
| タスク分解 | `to-tickets` | 依存関係を持つtracer-bullet型チケットへ分解する |
| 実装 | `implement` / `tdd` | 合意した境界でTDDを回しながら実装する |
| 長期調査 | `wayfinder` / `research` | 1セッションを超える調査を分割し、一次情報を記録する |
| 品質確認 | `code-review` / `diagnosing-bugs` | 仕様と標準の2軸レビュー、体系的デバッグを行う |

### インストール

```powershell
npx skills@latest add mattpocock/skills
```

Claude Codeでは管理されたプラグインとして導入する方法もあります。

```text
/plugin marketplace add mattpocock/skills
/plugin install mattpocock-skills@mattpocock
```

詳しくは [mattpocock/skills 日本語解説](dev-methods/mattpocock-skills.md) を参照してください。

---

## 2. Context7

[Context7](https://github.com/upstash/context7) は、利用中のライブラリに対応した最新・バージョン別のドキュメントとコード例を、エージェントのコンテキストへ取り込む仕組みです。

### 2つの利用形態

| 形態 | 仕組み | 特徴 |
|------|--------|------|
| CLI + Skills | Skillが `ctx7` CLIを呼ぶ | MCPなしで利用できる |
| MCP | `resolve-library-id` / `query-docs` をツールとして公開 | エージェントが必要時にネイティブ呼び出しできる |

### セットアップ

```powershell
npx ctx7 setup
```

特定バージョンやライブラリIDを明示すると、曖昧なマッチングを減らせます。

```text
Next.js 14 のMiddlewareを実装して。use context7
Supabase認証を /supabase/supabase の文書に基づいて実装して。
```

> APIキーなしでも始められる構成がありますが、公式READMEでは高いrate limitを得るため無料APIキーを推奨しています。また、公開リポジトリはMCPサーバーのソースであり、APIバックエンド・解析・クロール基盤は非公開です。

---

## 3. Firecrawl

[Firecrawl](https://github.com/firecrawl/firecrawl) は、Webを検索・取得し、LLMが扱いやすいMarkdownや構造化JSONへ変換するWeb context基盤です。2026年には、APIだけでなくSkills、Codexプラグイン、MCPとしても利用できます。

### 主な機能

| 機能 | 用途 |
|------|------|
| Search | Web検索と検索結果本文の取得 |
| Scrape | URLをMarkdown、HTML、JSON、スクリーンショットへ変換 |
| Crawl / Map | サイト全体の巡回、URL一覧化 |
| Interact | クリック、入力、待機などを行ってから抽出 |
| Agent | 必要な情報を自然言語で指定して自律収集 |
| Parse | Web上のPDF・DOCXなどから情報を抽出 |

### Skillとして導入

```powershell
npx -y firecrawl-cli@latest init --all --browser
```

用途別には、次の公式配布物があります。

- [firecrawl-codex-plugin](https://github.com/firecrawl/firecrawl-codex-plugin) — Codex向けに検索・抽出・クロール等のSkillをまとめたプラグイン
- [firecrawl-claude-plugin](https://github.com/firecrawl/firecrawl-claude-plugin) — Claude Code向けSkill
- [firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) — MCP互換クライアント向け
- [firecrawl-workflows](https://github.com/firecrawl/firecrawl-workflows) — 調査レポート、SEO監査、QA、ナレッジベース等の成果物指向Skill

> Context7が「ライブラリ文書の取得」に特化するのに対し、Firecrawlは「一般のWebを検索・抽出・操作する」ための基盤です。

---

## 4. Vercel：Skills配布基盤と公式Skill集

Vercel周辺には、役割の異なる2つのプロジェクトがあります。

### vercel-labs/skills

[vercel-labs/skills](https://github.com/vercel-labs/skills) は、Agent Skillsを検索・インストールする `npx skills` CLIの公式リポジトリです。[skills.sh](https://skills.sh/) が公開Skillの検索入口になります。

```powershell
npx skills find react
npx skills add vercel-labs/agent-skills
```

skills.shで公開されている注目スキル集の一覧と導入方法は、**[skills.sh ガイド](dev-methods/skills-sh.md)** を参照してください。

### vercel-labs/agent-skills

[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) は、Vercel公式のWeb開発向けSkill集です。

| Skill | 主な用途 |
|-------|----------|
| `vercel-optimize` | Vercelのコスト、性能、キャッシュ、Functions利用状況を監査 |
| `react-best-practices` | React / Next.jsの性能ルールを適用 |
| `web-design-guidelines` | アクセシビリティ、性能、UXを監査 |
| `writing-guidelines` | Vercelの文書作成ルールでレビュー |
| `react-native-guidelines` | React Native / Expoの性能・設計を確認 |
| `react-view-transitions` | React View Transition APIを実装 |
| `composition-patterns` | boolean propsの増殖を避ける構成へ改善 |
| `vercel-deploy-claimable` | 会話から譲渡可能なVercelデプロイを作成 |

> Next.js固有のAgent Skillsは、バージョンとのずれを防ぐため [vercel/next.js の `skills` ディレクトリ](https://github.com/vercel/next.js/tree/canary/skills) へ移動しています。

---

## 5. Codex Record & Replay

[Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay) は、ユーザーがMac上で行う作業をCodexに見せ、その実演から再利用可能なSkillを作成する機能です。単純な座標マクロではなく、手順の意図・入力・成功条件を整理したSkillを生成し、再実行時には利用可能なツールを選択します。

### 向いている作業

- 経費申請、駐車場予約などの定型業務
- 設定済みIssueの作成
- 動画の公開
- 定期レポートのダウンロード
- 手順は安定しているが、文章で説明するより見せた方が早い作業

### 重要な条件

- 2026年7月時点では **macOSで利用可能**
- 初期提供地域からEEA、英国、スイスは除外
- **Computer Useが有効**であることが前提
- `requirements.toml` で `[features].computer_use = false` の場合は利用不可
- 複数Skill、MCP、コネクタ、配布メタデータまでまとめる場合はPlugin化が適する

---

## 6. Computer Use / Browser Use

[Computer Use](https://learn.chatgpt.com/docs/computer-use) は、CodexまたはChatGPT WorkがGUIを見て、クリック、入力、メニュー操作、画面検証を行う機能です。CLIやMCPでは届かないデスクトップアプリや、APIのない画面操作に使います。Google も 2026-06-24 に Gemini 3.5 Flash で同種の機能（ブラウザ・モバイル・デスクトップ横断）を発表しており、単一ベンダーの機能ではなくなっています。

### GitHub Copilot にも来た — 2026-10-01

GitHub Copilot も 2026-10-01 に、**Copilot CLI と GitHub Copilot app** で macOS / Windows のデスクトップアプリを操作する Computer Use を公開しました（GitHub 公式・**Public Preview**、既定は無効）。CLI では `/computer on` で有効化し、承認は CLI の permission mode に従います。**「Always allow」は以降のセッションと、同じコンピューターの Copilot app にも引き継がれる**ため、機密情報を扱うアプリでは選ばないよう公式が勧めています。

| | Codex / ChatGPT Work | GitHub Copilot（CLI / app） | OpenAI Agents API |
|--|---------------------|-----------------------------|-------------------|
| 操作対象 | 組み込みブラウザ・Chrome・macOS / Windows アプリ | macOS / Windows のデスクトップアプリ（ローカルセッションのみ） | OpenAI-hosted ブラウザ（Web アプリ） |
| 実行場所 | 利用者のマシン（ブラウザは ChatGPT 内） | 利用者のマシン | OpenAI のホスト環境 |
| 承認の単位 | 本ガイドでは未整理（[公式](https://learn.chatgpt.com/docs/computer-use)で確認） | アプリごと（Allow / Always allow / 拒否）。`deny` ルールが優先 | network policy と Web サイトの origin ごとの承認 |
| 組織の制御 | 本ガイドでは未整理（同上） | Enterprise の managed settings で無効化（ローカル設定で上書き不可） | API 側の設定（[ハーネス解説](dev-methods/harness.md#agents-apiでブラウザを操作する2026-09-29)） |
| 状態 | 本ガイドでは未整理（同上） | Public Preview | Public Beta |

3 社とも「API・MCP・CLI などの構造化された手段で済むなら、そちらを優先する」という立場は共通です。**→ Copilot の承認の流れ・向く作業・限界は [GitHub Copilot ガイド](copilot/README.md#computer-use--デスクトップアプリを操作するpublic-preview) を参照**

### Browser Useとの関係

| 機能 | 操作対象 | 特徴 |
|------|----------|------|
| Built-in browser | ChatGPT内の独立ブラウザプロファイル | 通常のブラウザとはCookieやログイン状態を共有しない |
| Computer Use in browser | 組み込みブラウザ上のWeb UI | ページを開く、クリック、入力、スクリーンショット、結果確認 |
| Chrome連携 | ユーザーが許可したChrome環境 | ログイン済みサイトを扱えるが、許可範囲を絞る必要がある |
| Desktop Computer Use | macOS / Windowsアプリ | APIのないGUI操作、設定変更、GUI固有バグの再現 |

### OSごとの差

- **macOS** — Screen RecordingとAccessibility権限が必要。対応構成ではバックグラウンド利用やLocked useがある。
- **Windows** — アクティブなデスクトップを前景で操作するため、実行中はポインターやキーボード操作を占有する。

> 対象サービスに専用Plugin、コネクタ、MCPがある場合は、データ取得や反復処理では構造化された連携を優先します。Computer Useは、画面を見なければ判断・操作できない場面に絞ると安定します。

**→ API・connector・MCP・CLI・Computer Use をどの順で検討し、どこで承認を挟むかは [エージェントに外部操作を与える手段の選び方](dev-methods/tool-selection.md) を参照**

---

## 7. Skill の発見・配布・更新

> `gh skill` / Agent Finder・ARD / Agent Plugins 1.0 / APM / `ant apply` / pnpm

ここまでの 6 テーマが「どんな Skill があるか」だとすれば、本節は **「Skill をどう探し、安全に導入し、更新・固定・配布するか」** です。この運用面を埋める仕組みが揃ってきました。

| 仕組み | 役割 | 提供元 | 状態 |
|--------|------|--------|------|
| `gh skill` | GitHub CLI による Skill のライフサイクル管理（検索・確認・導入・更新・公開） | Official（GitHub） | Preview（2026-04-16 提供開始、GitHub CLI v2.90.0 以降） |
| Agent Finder / ARD | 必要になった時点で MCP サーバー・Skill・Canvas・Agent・Tool を Registry から発見する | Official（GitHub） | GA（2026-06-17 提供開始、全 Copilot プラン） |
| Agent Plugins 1.0 | Agent Skills と MCP サーバーを 1 つの配布単位にまとめる**ベンダー中立のオープン標準** | Official（複数ベンダー共同の標準） | GA（2026-08-06 仕様公開、GitHub 実装は 2026-08-12） |
| APM（Agent Package Manager） | `apm.yml` に依存を宣言し、`apm install` で各エージェントへ展開する**マニフェスト方式の依存管理** | [下記注記](#7-4-apm--宣言でチームの環境を再現する)を参照 | 0.x 系（本文にバージョンは書きません。[リリース](https://github.com/microsoft/apm/releases)を確認してください） |
| `ant apply` | **クライアントへの配布ではなく**、Claude API 上の Agent / Environment / Skill / Memory Store / Deployment を宣言ファイルと lockfile で管理する（[7-5 節](#7-5-ant-apply--api-上のリソースを宣言で管理する)） | Official（Anthropic） | `ant` CLI 1.30.0 以降（2026-09-03 のリリースノートで案内） |
| pnpm の agent skills | 依存パッケージが同梱した `skills/<name>/SKILL.md` を、`pnpm install` 時に**承認したものだけ**エージェントのスキルディレクトリへリンクする（[7-6 節](#7-6-pnpm--依存パッケージに同梱された-skill-をつなぐ)） | Official（pnpm） | GA（pnpm 12.11.0 以降、2026-10-09） |

> 手元へ配るのではなく、**接続した MCP server から必要な時に読ませる**経路もできました。MCP の Skills 拡張（SEP-2640）は、Skill を MCP の Resources として届け、Skill 単位の承認を全ファイルの digest に結びつけます。Claude Code と VS Code での操作は[利用手順](dev-methods/use-mcp-skills.md)、通信と検証は[拡張の解説](dev-methods/skills-over-mcp.md)を参照してください。

> もう 1 つ、**人が配るのではなくエージェント自身が Skill を書く**経路も広がっています。[Hermes Agent](dev-methods/hermes-agent.md#9-skills-と記憶) は agentskills.io 互換の `SKILL.md` を、複雑なタスクの後やターン終了後の背景レビューで自分で作成・修正し、既定ではすぐ反映します。CLI に内蔵した Hub は skills.sh・GitHub・ClawHub などからも導入でき、インストール時のスキャンと 4 段階の信頼レベルで判定します。本節の仕組みで固定・承認した Skill も、こうしたエージェントと同じディレクトリを共有すると書き換わり得ます。確認の考え方は [Skill / Plugin のセキュリティ](dev-methods/skill-security.md#エージェントが自分で書く-skill) にまとめました。

---

### 7-1. `gh skill` — Skill のライフサイクル管理

GitHub CLI v2.90.0 以降で利用できます。GitHub Copilot、Claude Code、Cursor、Codex、Gemini CLI など多数の Agent Host に対応し、`--agent` で指定したホスト固有のディレクトリへ Skill を配置します（`gh skill install --help` で全対応ホストを確認できます）。

#### 探す・中身を見る

```powershell
gh skill search terraform
gh skill preview github/awesome-copilot documentation-writer
```

`search` は GitHub Code Search API で公開リポジトリの `SKILL.md` を検索し、名前や説明がクエリに一致する Skill を関連度順に返します（`--owner` で検索対象を特定ユーザー／組織に絞り込み可能）。`preview` は **インストールせずに `SKILL.md` の内容をターミナルで確認する**ためのコマンドです。

#### 導入する

```powershell
gh skill install github/awesome-copilot documentation-writer --agent claude-code --scope user
gh skill list
```

| フラグ | 意味 |
|--------|------|
| `--agent` | インストール先エージェントを指定する値。例: `github-copilot`（非対話実行時の既定）、`claude-code`、`cursor`、`codex`、`gemini-cli` 等 |
| `--scope` | `project`（現在の Git リポジトリ内。既定）または `user`（ホームディレクトリ、どこからでも利用可） |
| `--pin <string>` | 指定した git タグまたはコミット SHA に固定し、以降 `update` の対象から外す |
| `@<VERSION>` | Skill 名の後ろに付けて、特定のタグ・ブランチ・コミット SHA を指定して導入・プレビュー |

バージョンを指定しない場合、`install` はリポジトリの最新タグ付きリリース、無ければデフォルトブランチの HEAD を解決します。

#### 更新する

```powershell
gh skill update --all
```

`install` 時に、取得元リポジトリ・ref・**git tree SHA** が Skill 自身の `SKILL.md` frontmatter へ書き込まれます。この情報は Skill ファイルに同梱されるため、コピー・移動しても追跡が失われません。`update` はローカルとリモートの tree SHA を比較して実際に内容が変わった Skill だけを更新し、`--pin` した Skill は通知のみでスキップします（対象に含めるには `--unpin`）。

#### 公開する

```powershell
gh skill publish --dry-run
gh skill publish --fix
```

`publish` は Skill 名の命名規則やディレクトリ名との一致、必須 frontmatter（`name` / `description`）の有無など、[Agent Skills 仕様](https://agentskills.io/specification) への適合を検証します。`--dry-run` は公開せず検証のみ、`--fix` はインストール時に混入したメタデータ（`metadata.github-*`）を公開せずに取り除きます。検証に通ると、`tag protection` ・ secret scanning ・ code scanning といったリポジトリ設定の確認と、**immutable releases**（公開後は管理者でもリリース内容を変更できなくする設定）の有効化を対話的に案内します。

#### 安全に使う

- Skill は **GitHub による検証済みではありません**。プロンプトインジェクション、隠し指示、悪意あるスクリプトが含まれ得ます。
- 導入前に `gh skill preview` で `SKILL.md` と `scripts/` を読み、想定外のネットワーク通信や作業ツリー外への書き込みがないか確認してください。
- タグは後から差し替えられる可能性があるため、**コミット SHA での固定が最も安全**です。配布側で immutable releases を有効にすると、タグ指定でも内容が変わらなくなります。

---

### 7-2. Agent Finder / ARD — 必要な時に見つける

Agent Finder は、自然言語で書いたタスクに応じて、MCP サーバー・Skill・Canvas・Agent・Tool を Registry（インデックス）から検索し、候補をランキングして提示する仕組みです。**すべてを常時コンテキストへ詰め込まない**ため、Context Window の消費とツール選択の誤りを減らせます。

| 特徴 | 内容 |
|------|------|
| 発見と接続は別 | 候補を提示するだけで、勝手に接続・インストールしない |
| 対象リソース | MCP servers / Skills / Canvases / Agents / Tools |
| 組織制御 | Enterprise の managed settings で、発見・利用してよいリソースを限定できる |
| 対応プラン | 全 GitHub Copilot プラン |

#### ARD（Agentic Resource Discovery）

Agent Finder は、Google・Microsoft・GitHub・Hugging Face・GoDaddy などが策定するオープン仕様 **ARD** の実装です。仕様は 2 つの構成要素からなります。

| 構成要素 | 役割 |
|---------|------|
| Catalog | 提供元が自ドメインの `/.well-known/ai-catalog.json` に、公開するリソースを機械可読な形で掲載する |
| Registry | 複数の Catalog を集約し、タスクの意図に基づく検索を提供する |

Catalog には、Skill だけでなく OpenAPI で記述したツール、A2A エージェント、下位 Catalog への参照も含められます。オープン仕様であるため、社内向けの Private Registry を立てて、自組織の Skill カタログを同じ方式で運用することもできます。

> A2A エージェントの位置づけ（MCP との役割の違い、統治の集約）は [13 節](#エージェント間プロトコルの統治の集約--a2a-が-aaif-に合流) を参照してください。

#### skills.sh・GitHub 検索との関係

| 発見手段 | 対象範囲 | 実行主体 |
|---------|---------|---------|
| [skills.sh](https://skills.sh/) / `npx skills find` | 公開 Skill の Web ディレクトリ | 人が探す |
| `gh skill search` | GitHub 上の公開 `SKILL.md` | 人が探す |
| Agent Finder / ARD | Catalog を公開したリソース（公開・社内問わず） | エージェントがタスク実行中に探す |

> 人が事前に選ぶのが前者 2 つ、エージェントが必要になった時点で探すのが Agent Finder、という違いです。

---

### 7-3. GitHub Copilot Plugins — まとめて配る

Copilot Plugin は、`plugin.json` を持つディレクトリに Custom Agents・Skills・Hooks・MCP サーバー設定・LSP サーバー設定をまとめた配布単位です。Marketplace（`marketplace.json` を置いた Git リポジトリ）から導入します。

```powershell
copilot plugin marketplace list
copilot plugin marketplace browse awesome-copilot
copilot plugin install database-data-management@awesome-copilot
copilot plugin list
copilot plugin update database-data-management
```

Copilot CLI には `awesome-copilot` が既定の Marketplace として組み込まれています（`copilot-plugins` は公式文書の間で既定かどうかの記載が分かれています。[詳細](copilot/plugins.md#marketplace)）。リポジトリの `.github/copilot/settings.json` に `enabledPlugins` を書けば、そのリポジトリの開発者全員へ同じ構成を適用できます。

**→ 構成・`enabledPlugins`・Claude Code Plugin との比較は [GitHub Copilot Plugins](copilot/plugins.md) を参照**

---

### 7-4. APM — 宣言でチームの環境を再現する

[microsoft/apm](https://github.com/microsoft/apm)（Agent Package Manager）は、**`apm.yml` に依存を宣言して `apm install` で各エージェントへ展開する**依存管理ツールです。Skill・プラグイン・エージェント定義・MCP サーバー・instructions・prompts・hooks を 1 つのマニフェストにまとめ、`apm.lock` で解決結果を固定します。

**既存の 3 つとの決定的な違いは「命令的か宣言的か」です。** `npx skills add` / `gh skill install` / `copilot plugin install` はどれも「いま入れる」コマンドですが、APM は**リポジトリに再現可能な宣言を置く**ので、clone した開発者が同じ構成で作業を始められます。`package.json` や `requirements.txt` と同じ発想です。

主要なコーディングエージェントを広くカバーし、instructions は `AGENTS.md` / `CLAUDE.md` へコンパイルされます。対応先の一覧は変化が速いため、[公式ドキュメント](https://microsoft.github.io/apm/)で確認してください。

```bash
apm install                       # apm.yml のとおりに全エージェントを構成する
apm install microsoft/azure-skills   # 個別に追加する（apm.yml に永続化される）
```

導入は Homebrew（`brew install microsoft/apm/apm`）・pip（`pip install apm-cli`）・Scoop のほか、`aka.ms` のインストーラースクリプトを `sh` へパイプする方法が案内されています。**パイプ実行はスクリプトの中身を読まずに実行する形になる**ため、[Skill / Plugin のセキュリティ](dev-methods/skill-security.md)の観点ではパッケージマネージャー経由を選ぶか、スクリプトを取得して中身を確認してから実行してください。

> **提供元ラベルについて。** このガイドでは `Official` / `Community` のどちらかを断定せず、**事実を併記します**。リポジトリは Microsoft の GitHub organization 配下にあり、LICENSE の著作権表記は Microsoft Corporation、SECURITY.md は Microsoft 標準のもの、配布も `aka.ms` と `microsoft/*` のパッケージチャネルです。一方で **README 自身が「open-source, community-driven」と名乗り**、Maintainer として個人 2 名（うち 1 名は Microsoft 以外の所属）が挙がっています。Microsoft の製品として提供・サポートされるという記述は見当たりませんでした（確認日: 2026-09-05）。**組織で採用を検討する場合は、サポート体制を提供元ラベルではなくリポジトリの実態で判断してください。**

**実際に使われている例**として、[microsoft/azure-skills](https://github.com/microsoft/azure-skills) の README は導入手順の先頭に APM を挙げ、`apm install microsoft/azure-skills` の 1 コマンドで複数のエージェントへ入ることを案内しています。

---

### 5 つの仕組みの比較

**最初に見る軸は「命令的か宣言的か」です。** 手元にいま入れたいのか、リポジトリに構成を残して再現したいのかで、選ぶものが変わります。pnpm（[7-6 節](#7-6-pnpm--依存パッケージに同梱された-skill-をつなぐ)）は Skill 専用の経路ではなく、**依存するライブラリに Skill が付いてくる経路**として並べています。

| 観点 | `npx skills` | `gh skill` | Copilot Plugin | APM | pnpm |
|------|-------------|-----------|----------------|-----|------|
| **方式** | **命令的**（いま入れる） | **命令的**（いま入れる） | **命令的**（`enabledPlugins` を書けば宣言的） | **宣言的**（マニフェストが正） | **宣言的**（依存の宣言と承認の記録が正） |
| **マニフェスト** | なし | なし | `enabledPlugins`（有効化のみ） | `apm.yml` + `apm.lock` | `package.json` + `pnpm-workspace.yaml` の `permissions` |
| 主用途 | Skill の検索・導入 | Skill のライフサイクル管理 | 複数拡張の一括配布 | チームの環境の再現 | 依存ライブラリ自身の使い方を届ける |
| 配布単位 | Skill | Skill | Plugin | 依存ツリー（Skill / Plugin / MCP ほか） | npm パッケージ（内部の `skills/`） |
| 更新追跡 | CLI 依存 | provenance（git tree SHA） | Marketplace のバージョン | ロックファイル | パッケージのバージョン |
| バージョン固定 | 導入時の ref 指定（コミット SHA 可）。`update` との関係は未文書化 | `--pin` / コミット SHA 指定 | Marketplace のバージョン / `source.sha`（commit SHA） | `apm.lock`（解決結果を固定） | `pnpm-lock.yaml`（承認はパッケージ単位で、以降のバージョンにも及ぶ） |
| 対応 Host | 複数エージェント | 複数エージェント | 主に Copilot CLI / VS Code | 複数エージェント | 既存のスキルディレクトリと、環境変数で検出したエージェント（`skills.dirs` で指定可） |
| 含められる要素 | Skills | Skills | Skills / Agents / Hooks / MCP / LSP | 上記に instructions / prompts を加えた範囲 | Skills |
| サプライチェーン対策 | 配布元の確認 | `preview` / pin / immutable releases | Marketplace と Enterprise ポリシー | ロックファイルの整合性・ポリシーファイル | `pnpm approve` によるパッケージ単位の承認（中身は検査しない） |
| 提供元 | Vercel（[下記の注記](#提供元の表記について)） | GitHub（公式） | GitHub（公式） | [7-4 節の注記](#7-4-apm--宣言でチームの環境を再現する)を参照 | pnpm（公式） |

#### 提供元の表記について

`npx skills` の CLI 本体を提供しているのは Vercel ですが、**「コミュニティ向けの発見ツール」という理解だけでは実態と合わなくなっています**。[8 節](#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準)のとおりクラウド 3 社が公式スキルを配りはじめており、その **README がいずれも `npx skills add` を導入手順として案内しています**（`google/skills`・`aws/agent-toolkit-for-aws`・`microsoft/azure-skills` で確認、2026-09-05）。発見ポータルであると同時に、ベンダー公式スキルの導入経路にもなっている、というのが現在の位置づけです。

### 使い分けの目安

| やりたいこと | 選ぶもの |
|-------------|---------|
| Skill を探して試す | `npx skills find` / `gh skill search` |
| 導入前に中身を確認する | `gh skill preview` |
| バージョンを固定して事故を防ぐ | `gh skill install ...@<コミットSHA>` または `--pin <コミットSHA>` |
| 自作 Skill を公開・配布する | `gh skill publish` |
| チーム標準の拡張一式を配る | Copilot Plugin + `enabledPlugins` |
| 組織で使えるリソースを制限する | Enterprise managed settings（Agent Finder / Plugins） |
| **チームの環境を再現可能にする** | **APM（`apm.yml` をリポジトリにコミットし、`apm install` で復元）** |
| **依存ライブラリ自身の使い方を Skill で届ける・受け取る** | **pnpm（ライブラリの `skills/` に同梱し、利用側は `pnpm approve` で承認する。[7-6 節](#7-6-pnpm--依存パッケージに同梱された-skill-をつなぐ)）** |
| **API 上に置いたエージェント自体をコードで管理する** | **`ant apply`（[7-5 節](#7-5-ant-apply--api-上のリソースを宣言で管理する)）** |

---

### 7-5. `ant apply` — API 上のリソースを宣言で管理する

ここまでの 4 つは、いずれも**利用者の手元（クライアント）に何を入れるか**の話でした。2026-09-03 のリリースノートで案内された `ant apply`（`ant` CLI 1.30.0 以降）は**層が違います**。Claude API 上に存在する Agent・Environment・Skill・Memory Store・Deployment を、リポジトリ内の宣言ファイルから作成・更新する仕組みです。

**この違いを取り違えないでください。**

| 仕組み | 管理対象 |
|--------|---------|
| Agent Plugin | Skill / MCP / hooks 等を**クライアントへ配布する**移植可能パッケージ |
| APM | **ローカルの**エージェント依存を宣言・導入するパッケージ管理 |
| `ant apply` | **Claude API 上の** Agent / Environment / Skill / Memory Store / Deployment の desired state と resource identity |

`ant apply` は Claude Code の Plugin インストール機能ではありません。Claude Platform / Managed Agents 側のリモートリソース管理です。

| 対象リソース | ファイル形式 |
|-------------|-------------|
| Agent | `agents/` 配下の Markdown（frontmatter が設定、本文が system prompt） |
| Environment | `environments/` 配下の YAML |
| Memory Store | `memory_stores/` 配下の YAML |
| Deployment | `deployments/` 配下の Markdown（frontmatter がリクエストボディ、本文が各セッションの最初のメッセージ） |
| Skill | `SKILL.md` を持つディレクトリ（慣例として `skills/` 配下）。1 つのバンドルとしてアップロードされる |

Skill 以外は YAML / JSON / Markdown のいずれでも書けます。リソース同士は**相対パスで参照**でき、`ant apply` が依存順に作成して実際の ID を埋めます。GitHub URL で参照した Skill は解決済みのコミットに固定され、`--upgrade` で再解決します。

**運用上の要点は `claude-lock.json` です。** これは生成物ではなく、ファイルとリモートのリソース ID・origin（組織／ワークスペース）・ハッシュを対応づける**resource identity と drift 管理**の記録です。コミットしておくことで、次回の実行が同じリソースを更新します。Console など外側で変更されたリソースを検出すると、既定では `refusing to apply` で**適用を拒否**します。

**→ plan / 承認、lockfile、drift、破壊的フラグ、CI 運用の詳細は [AI エージェントの実行基盤（ハーネス）](dev-methods/harness.md#宣言でリモートのエージェントを管理する--ant-apply) を参照**

#### API version `2026-10-21` と `ant` CLI 2.0（2026-10-21）

Claude API は 2026-10-21 に、`2023-06-01` 以来の新しい API version **`2026-10-21`** を公開しました。同日に出た各言語の SDK の新しいメジャー版と **`ant` CLI 2.0.0** は、既定でこの version を送ります（[Migrating to API version 2026-10-21](https://platform.claude.com/docs/en/api/migration-2026-10-21)、2026-10-22 確認）。`ant apply` を CI で回しているリポジトリは、CLI を上げる時点で次を確認してください。

| 変更 | 影響する使い方 |
|---|---|
| **`--api-key` / `--auth-token` を削除**（コマンドラインの値はシェル履歴やプロセス一覧に残るため）。v1.27.0 から警告を出していた | CI で flag に鍵を渡していると `flag provided but not defined` で止まる。環境変数か secret の仕組みで渡す |
| SDK / CLI が API key を `Authorization: Bearer` で送り、client は資格情報を 1 つだけ持つ | gateway や proxy で `X-Api-Key` を前提に検査・付け替えしている構成 |
| Messages API で `temperature` / `top_p` / `top_k` を送ると 400 | 出力を揃えるために温度を下げていた Agent や評価。代わりの設定はなく、続けるならその request だけ `2023-06-01` に残す |
| `assistant` メッセージに直接置いた `document` block、`user` メッセージの `text` block の `citations` が 400 | 会話履歴を組み立て直して送るアプリ |
| Admin API・Enterprise Analytics API の旧フィールド名と API key の `workspace_id` を削除（`scope` を読む） | 組織の管理・監査を自動化しているスクリプト |
| SDK の Text Completions、tool runner のクライアント側 compaction（TypeScript / Ruby）を削除 | 古い統合コード |
| SDK と CLI のライセンスが **MIT から Apache 2.0** に | 同梱・再配布の扱いを社内の基準で確認する |
| Go で入れる場合は module path が `github.com/anthropics/anthropic-cli/v2` に | `go install` で CLI を入れている CI |

Claude Code 2.1.307 には、Claude API のコードを `2026-10-21` へ移す `/claude-api api-version` が加わりました。移行の下書きに使えますが、上の表のように**挙動が変わる変更**（温度を下げていた request など）は、コードが通るかではなく出力が変わらないかで確かめてください。

---

### 7-6. pnpm — 依存パッケージに同梱された Skill をつなぐ

7-1〜7-4 の仕組みは、どれも **Skill を Skill として探して入れる**ものでした。pnpm 12.11.0（2026-10-09）で入った agent skills は経路が違います。**ライブラリの作者が、自分のパッケージの使い方を Skill として npm パッケージに同梱します。** 利用者が普段どおり `pnpm install` すると、承認したパッケージの Skill がエージェントのスキルディレクトリへリンクされます。Skill がライブラリのバージョンと一緒に動くため、古い API を教える Skill が手元に残り続けるずれが起きにくくなります。

| 項目 | 内容 |
|------|------|
| 提供元・状態 | Official（pnpm）／ GA（pnpm 12.11.0 以降。検出できるエージェントは 12.11.1 で拡大） |
| 対象 | 各 project の**直接依存だけ**。間接依存が同梱した Skill はリンクされない |
| 配る側の形式 | パッケージ直下の `skills/<name>/SKILL.md`（1 階層のみ探す）。`package.json` に専用のフィールドは無い。Skill だけのパッケージでもよい |
| 承認 | 承認するまで何もリンクしない。結果は `pnpm-workspace.yaml` の `permissions` に記録される |
| リンク名 | `pnpm-<パッケージ名>-<Skill 名>`。スコープ付きは `/` を `+` に置き換える（例: `@acme/kit` の `auth` → `pnpm-@acme+kit-auth`） |
| 対象外 | グローバルインストール・`pnpm dlx`・`pnpm deploy`。扱いは設計中（[pnpm/tasks#117](https://github.com/pnpm/tasks/issues/117)） |

#### 配る側

```text
my-package/
├── package.json
└── skills/
    └── migrations/
        ├── SKILL.md
        └── reference.md
```

公開するファイルに `skills/` が含まれている必要があります。`package.json` の `files` で公開対象を絞っている場合は、`skills` を加えてください。実例として [maplibre/navara#861](https://github.com/maplibre/navara/pull/861)（2026-10-13 マージ）は、`@navaramap/three` に `navara-usage` という Skill を同梱しています。

#### 使う側

リポジトリのルートで、PowerShell などのターミナルから実行します。

```powershell
pnpm install       # 承認待ちの Skill があると一覧が出る（install 自体は失敗しない）
pnpm approve       # ビルドスクリプトと Skill をまとめて確認し、承認・拒否する
pnpm permissions   # 許可・拒否・承認待ちを一覧する
```

承認の結果は `pnpm-workspace.yaml` に次の形で残ります。`false` は拒否の記録で、以後は承認の候補に出ません。

```yaml
permissions:
  drizzle-kit:
    skills: true
  some-pkg:
    skills: false
```

`permissions` は、パッケージごとに「何をしてよいか」を記録する新しい設定です。`skills` のほか、ビルドスクリプトの実行を許す `build` も書けます。`build` は同じパッケージの `allowBuilds` より優先されます。

#### リンク先の決まり方

| 条件 | リンク先 |
|------|---------|
| 既定 | workspace ルートに**既にある**スキルディレクトリ（`.claude/skills`・`.cursor/skills` など） |
| pnpm を動かしているエージェントが環境変数で名乗った場合 | 上記に加えて、そのエージェントのディレクトリ。無ければ作る |
| `skills.dirs` を設定した場合 | 指定したディレクトリだけ。検出結果を置き換え、無ければ作る。**空リストにすると機能ごと無効**になり、リンク済みの Skill も外れる |

| 環境変数 | 作られるディレクトリ |
|---------|-------------------|
| `COPILOT_AGENT` / `COPILOT_CLI` | `.github/skills` |
| `CLAUDECODE` / `CLAUDE_CODE` | `.claude/skills` |
| `CURSOR_AGENT` | `.cursor/skills` |
| `GEMINI_CLI` | `.gemini/skills` |
| `ANTIGRAVITY_AGENT` / `CODEX_THREAD_ID` / `CODEX_SANDBOX` / `AI_AGENT` | `.agents/skills` |

リンク先を固定したい場合は、`pnpm-workspace.yaml` に次のように書きます。

```yaml
skills:
  dirs:
    - .github/skills
    - .claude/skills
```

#### 運用上の注意

- **承認はパッケージ単位で、以降のバージョンにも及びます。** 一度 `skills: true` にすると、更新で Skill の中身が変わっても、Skill が増えても、改めては聞かれません。pnpm は Skill の中身を読まず、承認画面に出るのも Skill 名だけです。中身の確認は、依存を更新するときに `node_modules/<パッケージ>/skills/` の差分を読む運用で補います（[Skill / Plugin のセキュリティ](dev-methods/skill-security.md#承認の記憶がどこまで及ぶか)）。
- **リンクそのものはコミットされません。** リンクは `node_modules` を指すため、pnpm がリンク先に `pnpm-*` を無視する `.gitignore` を置きます。一方で承認は `pnpm-workspace.yaml` に残るので、**このファイルをコミットすればチームで承認を共有できます**。clone した人は `pnpm install` だけで同じ Skill がそろいます。
- **承認済みなのにリンク先が無いと、install が失敗します。** エージェントのディレクトリも環境変数も無い環境（CI など）で失敗する場合は、`skills.dirs` でリンク先を明示します。
- pnpm は自分が作っていないエントリを置き換えも削除もしません。同じ名前のものがあると install が失敗します。パッケージを外す・承認を取り消す・パッケージが Skill を同梱しなくなる、のいずれかでリンクは外れます。
- 1 つの workspace で同じパッケージが複数のバージョンに解決された場合は、最も高いバージョンの Skill がリンクされます。

> **他の仕組みとの分担。** pnpm が向くのは、**依存しているライブラリ自身の使い方**を届ける場合です。ライブラリと結びつかない Skill（開発プロセス系など）を探して試すなら、引き続き `npx skills` や `gh skill` が向きます。これは pnpm の install が行う処理なので、npm や Yarn で install した場合はリンクされません。

一次資料は 2026-10-18 に確認しました。実機での検証は行っていません。

---

## 8. Agent Plugins 1.0.0 — マルチベンダー共通のエージェント設定標準

> 以下は 1.0.0 を説明した記録です。2026-12-16 公開の 1.1.0 では、Skills と MCP に加えてルートの `hooks.json` が標準化されました。現行の判定手順は[プラグインの可搬性](dev-methods/plugin-portability.md)を参照してください。

2026 年 8 月、Amazon・Anysphere（Cursor）・Microsoft・OpenAI・Vercel が共同で **Agent Plugins 1.0.0** を公開しました。GitHub は 2026-08-12 に、VS Code・Copilot CLI・Copilot SDK・Copilot アプリでの対応を一般提供しています（全 Copilot プラン）。

Agent Plugins は、`SKILL.md`（スキル定義）と `mcp.json`（MCP サーバー設定）をひとつのパッケージにまとめ、**異なる AI エージェント間で同じ設定を共有できる共通フォーマット**です。

### 背景と位置づけ

これまでエージェントごとに設定形式が異なり、たとえば GitHub Copilot で使っているスキルを Cursor や ChatGPT に持ち込むには個別の書き直しが必要でした。Agent Plugins 1.0.0 はこの断絶を解消し、「一度書いたらどのエージェントでも使える」パッケージを目指しています。

ガバナンスは Technical Steering Committee が担い、憲章で **役職は企業ではなく個人が持ち、企業に議席を予約しない**こと、**単一ベンダーが Core Maintainer の過半数を占めないこと**が定められています。Core Maintainer の所属は Amazon / Cursor / Microsoft / OpenAI / Vercel で、現在の顔ぶれは仕様リポジトリの [MAINTAINERS](https://github.com/agentplugins/agent-plugins-spec/blob/main/MAINTAINERS.md) に記録されます。

### 対応状況（2026-08-13 時点）

| ツール | 対応状況 |
|--------|---------|
| GitHub Copilot（VS Code / CLI / Web） | 対応済み |
| Cursor | 対応済み |
| ChatGPT / OpenAI Codex | 対応済み |
| AWS Kiro | 対応済み |
| Google（Gemini 系エージェント） | 対応表明 |
| Claude Code（Anthropic） | 現時点では静観 |

> 表の「AWS Kiro」は、エージェント型 IDE（Kiro IDE）・CLI（`kiro-cli`）・常駐ワークスペース（[Kiro Crew](dev-methods/harness.md#kiro-crew--常駐して動き続けるハーネス)）の総称です。Kiro Crew は `kiro-cli` を下敷きにし、`.kiro` 配下の設定をそのまま引き継ぎます。

### パッケージの構成

Agent Plugin パッケージの最小構成は `plugin.json`（メタデータ）と `skills/<スキル名>/SKILL.md`（スキル定義）です。**1.0.0 が標準化する構成要素は Skills と MCP サーバーの 2 種類だけ**で、配置場所は固定です。マニフェストは 10 フィールドで閉じており、`$schema` は必須です。Agents・Hooks・LSP など 1.0.0 が扱わない要素は、`extensions` フィールドか逆ドメイン名の名前空間ディレクトリへ置きます。

```text
my-plugin/
├── plugin.json              # パッケージのメタデータ（`$schema` は必須）
├── skills/
│   └── my-skill/
│       └── SKILL.md         # スキル定義（既存の SKILL.md と同形式）
├── mcp.json                 # MCP サーバー設定（任意）
└── com.github.copilot/      # ツール独自拡張（任意・逆ドメイン名の名前空間）
```

**→ 制約の詳細と、インストール前に可搬かを判定する手順は [プラグインの可搬性](dev-methods/plugin-portability.md) を参照**

### GitHub Copilot での導入

Agent Plugins 1.0.0 対応の Copilot Plugin は、既存の `copilot plugin` コマンドでそのまま導入できます。

```powershell
copilot plugin marketplace list
copilot plugin install <plugin-name>@<marketplace>
```

VS Code では設定 UI または `.github/copilot/settings.json` の `enabledPlugins` で有効化します。詳しくは [GitHub Copilot Plugins](copilot/plugins.md) を参照してください。

### Copilot Plugins との関係

GitHub の Copilot Plugin（本ページ [7-3 節](#7-3-github-copilot-plugins--まとめて配る)）は Agent Plugins 1.0.0 に対応していますが、**Copilot Plugin なら自動的に可搬になるわけではありません**。

GitHub の実装では `$schema` は**任意**で、**プラグインルート直下の `plugin.json`** にこれを書くことが**可搬形式へのオプトイン**にあたります（Copilot は `.github/plugin/` 等のマニフェストも認識しますが、標準が見るのはルート直下だけです）。書かなければ従来どおり Copilot 独自形式（Agents / Skills / Commands / Hooks / MCP / LSP を含む上位互換）として動くため、既存 Plugin をそのまま使い続ける分には**移行は不要**です。

**→ 2 つの形式の違い・判定手順・ベンダー公式プラグインでの実例は [プラグインの可搬性](dev-methods/plugin-portability.md)、Copilot 側の操作手順は [GitHub Copilot Plugins](copilot/plugins.md) を参照**

### ベンダー公式スキルの登場（2026-09 時点）

2026 年後半に入り、**クラウド 3 社が自社サービス向けの Skill / Plugin を公式に配りはじめました**。標準ができたことより、標準を使う側が動き出したことのほうが、読者にとっては実務上の変化です。

| 提供元 | リポジトリ | ライセンス | 状態 |
|--------|-----------|-----------|------|
| `Official`（AWS） | [aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws) | Apache-2.0 | GA と明記 |
| `Official`（Microsoft） | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) ／ [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) | MIT | プラグインごとに異なる（リポジトリを確認） |
| `Official`（Google） | [google/skills](https://github.com/google/skills) | Apache-2.0 | `—`（公式発表に GA / Preview の明記なし） |

**ただし、配り方は揃っていません。** 同じ「複数のエージェントで使える」という案内でも、可搬形式（Agent Plugins 1.0.0）に乗っているものと、乗っていないものが混在します。AWS の `aws-core` は `plugin.json` に `$schema` を持ち、Claude Code 固有の Hooks を `extensions` へ逃がしています。Google はSkill単体の配布に加え、2026-09-10に `google-cloud-developer` Pluginを公開しました。このPluginはルートの標準 `plugin.json`、Skills、Developer Knowledge MCP用の `mcp.json` を持ち、`.codex-plugin/` / `.claude-plugin/` のメタデータも併置しています。一方、Microsoft の 2 つは `.claude-plugin/plugin.json` で `$schema` を持ちません。

**読者の行動は 1 つです — インストール前に `plugin.json` を見る。** 提供元が大手であることは、可搬性の根拠にも安全性の根拠にもなりません。

**→ 判定手順と実物での対比は [プラグインの可搬性](dev-methods/plugin-portability.md#判定手順) を参照**

なお、これらのプラグインの入口としては **Anthropic が管理する公式ディレクトリ [`claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)** が使われています。Claude Code の初回起動時に自動で追加され、AWS・Microsoft・Google のエントリもここに並びます。**公式ディレクトリにあることは Anthropic 製である証明でも、検証済みである証明でもない**（README が明記）点は、[Claude Code のカスタマイズ機能](claude-code/basics.md#公式ディレクトリ-claude-plugins-official) にまとめました。

---

## 9. Skill が動く場所の広がり

2026 年前半までは「エージェントとの**対話中**に Skill を使う」のが中心でしたが、7〜8 月にかけて**対話の外**へ広がりました。同じ `SKILL.md` を、レビューや IDE の常設機能として効かせられるようになっています。

### 9-1. コードレビューに効かせる

**Copilot code review** が Agent Skills と MCP に対応し、2026-07-29 に一般提供となりました。チーム独自のコーディング規約や社内ツールを、レビューの判断材料として持ち込めます。

| 項目 | 内容 |
|------|------|
| Skill の配置 | リポジトリの `.github/skills/<スキル名>/SKILL.md` |
| MCP の設定 | リポジトリ設定 → Copilot → MCP servers |
| 資格情報 | リポジトリ設定 → Secrets and variables → **Agents** |
| 重要な制約 | code review からの **MCP ツール呼び出しは read-only に限定**される |
| 既定で有効 | GitHub MCP / Playwright MCP |
| 対象プラン | Pro / Pro+ / Business / Enterprise |

> **配置先を間違えやすい点**: ここで使う `.github/skills/` は、`gh skill install` が Skill を置く先（エージェントホストごとのディレクトリ）とは**別系統**です。レビューに効かせたい Skill は、リポジトリへコミットする必要があります。

レビューコメントには、Skill や MCP のコンテキストを使ったかどうかが表示されます。

あわせて **レビューの深さ**を選べるようになりました（2026-08-07 一般提供）。

| レベル | 用途 |
|--------|------|
| `Lite` | 単純な変更へのフィードバック |
| `Balanced` | より高い推論能力での分析が必要な変更 |

レビューごとに選べるほか、組織管理者が既定値を設定できます（組織設定 → Copilot → Copilot code review）。使用されたレベルは、タイムラインと PR の概要コメントに表示されます。

**2026-09-28 から、`Default` は `Balanced` を使います**（[公式の変更ログ](https://github.blog/changelog/2026-10-02-copilot-code-review-api-support-and-new-default-effort-level/)、2026-10-02）。既存・新規の組織とリポジトリが対象で、明示的に選ばれた `Lite` は尊重されます。同じ変更ログで、**REST / GraphQL API から review を依頼**できるようになりました（Pro・Pro+・Max・Business・Enterprise、一般提供）。依頼ごとに effort level を指定することもできます。API で review を起動することと、Copilot approval を required approvals に数えることは**別の設定**です（[9-3 節](#9-3-pr-を-merge-ready-にするまで--修復ループと-ai-の-approval)）。**→ 運用上の確認事項は [GitHub Copilot ガイド](copilot/README.md#api-から-review-を依頼する2026-10-02) を参照**

2026-09-11 には review の検証範囲が広がり、Copilot SDK の full shell tools を **Copilot agent firewall の内側**で使って build、test、対象 script を実行できるようになりました。これは review agent の分析経路の変更であり、上表の **MCP tool は read-only** という制約が撤廃された発表ではありません。

同じ更新で、後続 commit が指摘を修正したと rereview が判断すると、その comment を自動 resolve するようになりました。未対応の指摘は open のまま残ります。返信しただけで直ったと扱う機能ではなく、後続差分を rereview する挙動です。

### 9-2. IDE・CLI 側の対応状況

各ツールが Skill / Plugin を「設定ファイルを手で置くもの」から「**UI で管理するもの**」へ移しつつあります。

| ツール | 押さえておく点 |
|--------|---------------|
| VS Code | 既存の **prompt ファイルを Skill へ変換**できる（AI Customizations 画面）。Agents window から Copilot / Claude / Codex のセッションを Git worktree で起動でき、サブエージェントのモデル・経過時間・ツール呼び出しを追跡できる |
| Visual Studio | Copilot CLI と同じ Copilot SDK を基盤とする Agent。**.NET / Azure チームが作成したビルトイン Skill** を同梱 |
| JetBrains | Marketplace またはソースリポジトリから Plugin を導入する UI。**Claude を agent provider に指定**して、カスタムエージェント・Skill・Instructions を利用できる |
| Codex | Agent Plugins に対応。**ローカル / 個人 / ワークスペース / リモート**のカタログを横断検索できる。Cursor 管理の Skill をインポートできる |
| Claude Code | Plugin marketplace が **GitLab に対応**（nested subgroup を含む）。`plugin validate` は構造を検査し、2.1.269 以降の `plugin eval` は Plugin あり / なしの挙動を反復評価する |

2026-09-28〜10-01 には、**他のエージェントの設定ファイルを読む**動きも出ました。Copilot CLI 1.0.89 は Claude Code の `.claude/rules` を custom instructions として読み、VS Code 1.140 は Agents window で session ごとに複数のフォルダを開ける機能と、remote host へ session を委任する機能を Experimental で加えました（委任先では workspace は clone されず、最終回答は自動で戻りません）。**→ [GitHub Copilot ガイド](copilot/README.md#vs-code-1140--copilot-harness複数フォルダの-sessionremote-host-への委任)・[プラグインの可搬性](dev-methods/plugin-portability.md#instruction-ファイルは別のエージェントにも読まれる)**

> **実務上の落とし穴**: Codex は、コンテキストが逼迫すると Skill カタログを切り詰め、その旨を警告します。Skill は入れるほど良いわけではなく、**使う分だけ有効にする**ほうが安定します。

> 各ツールの機能は月次で更新されます。詳細と最新状態は、末尾の公式リリースノートを確認してください。

### 9-3. PR を merge-ready にするまで — 修復ループと AI の approval

2026 年 9 月には、レビューの前後にも動きがありました。**修復ループ → AI review → ポリシーに応じた approval → 人間の最終判断**という流れが、それぞれ別の機能として揃いつつあります。

| 段階 | 機能 | 提供元・状態 |
|------|------|-------------|
| 修復ループ | **Agent Merge** — review feedback への対応、失敗したチェックと merge conflict の修正、workflow の再実行を、PR が merge 可能な状態になるまで繰り返す | VS Code 1.136（2026-09-02）、**Preview**。`chat.agentMerge.enabled` を有効化し、Agents window から開始する |
| AI review | Copilot code review（[9-1 節](#9-1-コードレビューに効かせる)） | GA |
| approval | **Copilot approvals** — Copilot が approving review を提出する | 2026-09-01、**Public Preview**。既定では**無効** |
| 最終判断 | 人間のレビュアー | — |

**用語を分けてください。** Copilot のレビューには **approval assessment**（PR が承認に値するかという Copilot の判定）が表示されますが、[公式の変更ログ](https://github.blog/changelog/2026-09-01-copilot-code-review-can-now-approve-pull-requests/)は次のように明記しています。

> An approval assessment alone does not count toward merge requirements.

つまり「Copilot が **approve できるか**」と「その approval を **required approvals に数えるか**」は別の設定であり、assessment が表示されること自体は merge 要件を満たしません。approval 後に新しいコミットが push されると、**人間のレビュアーと同じように approval は dismiss** されます。

**Agent Merge は merge を実行する機能ではありません。** PR を「merge-ready にする」までが範囲です。Copilot approval・人間のレビューと同一視しないでください。

**→ 設定階層・パス限定・責任分界の詳細は [GitHub Copilot ガイド](copilot/README.md#プルリクエストの承認をどこまで-ai-に任せるか) を参照**

---

## 10. AIエージェントの実行基盤（ハーネス）

エージェントは「モデル」だけでは動きません。ツール呼び出し・状態管理・ループ制御・エラー処理・出力整形を引き受ける裏側の仕組みを **ハーネス（harness）** と呼びます。

2026 年前半の動きは 2 つあります。1 つは **ハーネスエンジニアリング**という実践の広まり（エージェントの失敗をやり直しで済ませず、同じ失敗が起きないよう環境の側を作り替える）。もう 1 つは実装の公開で、**QM**（Y Combinator が 2026 年 7 月末に MIT ライセンスで公開した組織向けハーネス。`状態`: Experimental）はソースを読める実装例として参考になります。QM の設計では、Claude Code や Codex といったコーディングツールは**ハーネスから見れば差し替え可能な部品**にあたり、認証・スコープ・権限・cron・監査はハーネス側が引き受けます。

実装はベンダー側からも出ました。**Kiro Crew**（AWS が 2026-08-04 に Apache-2.0 で公開。`提供元`: Official / `状態`: GA）は、Agent Client Protocol 経由で `kiro-cli` を駆動する**常駐型のハーネス**です。永続セッションとメモリ、定期ジョブ・ハートビート・認証済み webhook による起動、namespace / Seatbelt による分離（standard / strict / off）と監査コマンドを備え、Slack や Discord からも同じ実行環境へ入れます。ただし**本体が無償の OSS でも、動かすには Kiro のプランが必要**で、モデルの提供はベンダーに依存します。「OSS のハーネス」でも自前で完結するとは限らない、という点は導入判断で確認してください。

個人向けの常駐型では **Hermes Agent**（Nous Research が MIT で公開。`提供元`: Official / `状態`: GA。2026-10-13 の v0.22.0 で SemVer の安定版チャネルが既定に）があります。Kiro Crew と違い、Claude Code や Codex を駆動するのではなく**エージェント本体まで自前**で、gateway が Telegram などのメッセージアプリと cron を受け持ち、モデルは利用者が Nous Portal・OpenRouter・各社の API・ローカルから選びます。cron には、何もなかった回の配信を止める `[SILENT]` と、事前スクリプトの判定で**その回は LLM を起動しない** `wakeAgent` ゲートがあります。2026-10-19 公開の動画「Build Your First AI Agent in 20 Minutes (No Coding)」が VPS と Telegram での構成を紹介していますが、bot がサーバーのシェルへの入口になる点、承認の既定、ダッシュボードの公開範囲は自分で守る必要があります（[解説](dev-methods/hermes-agent.md)）。

同じ「先に連絡してくる」形を事業者が運営する製品として、Anthropic は 2026-10-21 に **Claude Duet**（`提供元`: Official / `状態`: Research Preview。米国の Pro / Max 向けのウェイトリスト制で、日本からは未提供）を公開しました。接続したアプリを数時間ごとに確認し、対応が必要なときだけ連絡し、大きな仕事は Anthropic のクラウドの仮想マシンで進めます。送信・支払い・署名・削除の前には必ず確認し、承認があっても証券取引と口座間の送金は行いません。背景での確認もプランの利用上限を消費します。Meta の **Muse**（`提供元`: Official。2026-09-08 に米国で公開し、2026-10-23 に北米以外で初めて日本で提供開始。多くの基本機能は無料）も同じ形で、利用者ごとに隔離された仮想マシンで動き、インターネットへのアクセスは Muse とは独立した Sentinel エージェントが管理し、メール送信や購入の前に確認します。日本で今すぐ試せるのは、この中では Muse と dots（対象プランで順次提供）です。Hermes Agent・ChatGPT の dots・Muse との違いは[比較表](dev-methods/hermes-agent.md#11-事業者が運営する選択肢--claude-duetchatgpt-の-dotsmeta-の-muse)にまとめました。

2026-09-10には **OpenAI Agents API**（`提供元`: Official / `状態`: Public Beta）が公開されました。これはOpenAI管理のCodexハーネスをAPIとして提供し、durable session、orchestration、context compaction、recoveryをOpenAI側で担います。ただし実行環境は `none` / OpenAI-hosted / self-hostedから選ぶ別の層であり、APIを使うだけでsandbox、network、secret、tool権限の設計が不要になるわけではありません。Codex製品、Agents SDK、Codex SDK / app serverとも役割が異なります。

2026-09-29には[Agents APIのComputer Use](https://developers.openai.com/api/docs/guides/agents-api/tools/computer-use)が追加されました。OpenAI-hosted browserでWeb画面を扱えますが、network policyとWebサイトのoriginごとの承認は別で、originの承認は購入・削除などの操作ごとの確認を保証しません。[ハーネス解説](dev-methods/harness.md#agents-apiでブラウザを操作する2026-09-29)に実行環境と承認の境界をまとめました。

同日にGPT-6.1 Solが[Responses APIのMulti-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent)（`提供元`: Official / `状態`: Beta）へ対応しました。これはResponses APIでsubagentに独立した作業を分担させる機能で、Agents APIのdurable sessionやAgents SDKのアプリケーション側orchestrationとは入口が異なります。modelとtoolsはrequest内のagentで共有するため、役割ごとの権限を分けたい場合は[マルチエージェント解説](dev-methods/multi-agent.md#responses-apiのmulti-agent2026-09-29)で制約を確認してください。

Codex / ChatGPT WorkにもGPT-6.1 Solが追加され、CLIは0.158〜0.159.2へ更新されました。0.159.0のopt-in `instant_interrupt`は長いmodel応答中のsteerに使えます。利用可否はplan・client・workspace設定に依存します。詳細は[Codexガイド](codex/README.md#gpt-61-sol-と-codex-cli-01580159-系2026-09-29)を参照してください。

2026 年半ばには、この 1 つ上の階として **ループエンジニアリング**（loop engineering）という呼び名が加わりました。Addy Osmani（Google Chrome）が [Loop Engineering](https://addyosmani.com/blog/loop-engineering/)（2026-06-07）で命名したもので、**人がプロンプトを打ち続けるのをやめ、エージェントを目標へ向けて回すループの側を設計する**という実践です。自動実行・ワークツリー・スキル・コネクタ・サブエージェント・外部状態を組み合わせ、機械が判定できる停止条件で止めます。ループはハーネスの上で回るため、**ハーネスが弱ければループは同じ誤りを繰り返し増幅します**。

動かす仕組みが揃うほど、**動かした後に何が見えるか**も問われます。OpenTelemetry の **GenAI semantic conventions**（モデル呼び出し・ツール呼び出し・トークン交換を標準化した `gen_ai.*` 属性）に、Claude Code・Codex CLI・VS Code Copilot Chat がいずれも OTel（メトリクス／ログ／トレース）を出力できます。ただし `gen_ai.*` 属性への準拠を明記しているのは Claude Code と VS Code Copilot Chat で、**Codex CLI の公式ドキュメントには明記がありません**。

2026-09-11 に一般提供された Copilot usage metrics の VS Code Agents 指標は、これとは用途が違います。`daily_active_vscode_agent_users`、`totals_by_vscode_agent`、`used_vscode_agent` は、専用 Agents ウィンドウの組織内 adoption / engagement を 1 日・28 日単位で集計します。個々の tool call を追う OTel とは分けて使い、editor-window Agent Mode の利用をこの指標へ含めません。

2026-09-22には**GitHub Copilot app**も、Enterprise managed settingsの`telemetry`でsession・model / tool呼び出しのOTel traceを送れるようになりました。prompt・response・tool 引数の本文は既定で除外されます。GitHubのmanaged settingsリファレンスは対応先をまだCLI / VS Codeと記しているため（2026-09-23確認）、appでの実効設定とcollectorへの到着を確認します。粒度と設定境界は[ハーネス解説](dev-methods/harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions)を参照してください。

また、VS Code 1.137 の **Automations**（Microsoft 公式、2026-09-09、Preview）は、prompt、workspace、agent / model / permission options、schedule を保存して、Manual / Hourly / Daily / Weekly でローカルの agent task を起動します。Codex Scheduled tasks、Claude Code `/loop`、Kiro Crew と同名機能として扱わず、実行場所・worktree・承認・停止条件で選びます。

VS Code 1.138（2026-09-16）では、AHPベースのAgent Hostがharnessを専用processで動かし、local Dev Containerでの実行、ChatGPT appとVS Code間のCodex session継続、VS Code built-in / extension / MCP toolsの利用を広げました。同じsessionでもhandoff先でtool surfaceが変わる点に注意します。Automationsの`.automation.md`はname / prompt / schedule等だけを運び、workspace / provider / model / permissions / enabled state / run historyは運びません。Automations自体はPreviewかつ段階的ロールアウトで、release notesの既定有効と現行docsのStable既定オフ / Insiders既定オンを同一視しません。

Copilot usage metrics APIは2026-09-17にCLI customizationの上位5件とdistinct countを追加しました。MCPの`interaction_count`はtool callではなく接続 / 再接続試行、Plugin totalsはSkill totalsのsubsetです。これはadoption / enablementの診断で、品質や生産性の直接評価ではありません。

長い会話の状態管理では、Claude Messages APIの`compact-2026-09-04` betaがtop-level `compaction`からsigned blockを返し、次回以降はそのblockをmessagesの先頭へ置くon-demand方式を追加しました。recent turnsをverbatimで残すkeep-tailにも使えます。これはアプリがtimingとmessage stateを管理する仕組みで、OpenAI Agents APIのmanaged context compactionとは責任主体が違います。

2026-09-22〜25には、実行場所と session の継続がさらに広がりました。VS Code 1.139（2026-09-23）はDev Container sessionをSSH / Tunnel / WSL上のremote projectへ広げ（段階的ロールアウト）、Codex CLI 0.157.0（2026-09-25）は別appで開いているconversationの`f`によるforkと、remote / local background-server sessionでの`/import`を加えました。Claude Code 2.1.281は、`--setting-sources`の制限をteammates・`/bg`・`claude agents`などの別sessionへ引き継ぐよう修正しています。**会話や作業が継続しても、credential・承認・workspace trust・sandboxは実行先で決まり直します。**

観測面では、Claudeのcache diagnosticsが2026-09-23にGAとなり、Claude Code 2.1.280は`hook_execution_complete` eventへhook出力のサイズを加えました。Copilot usage metrics APIには2026-09-25にPRのレビュー段階ごとの待ち時間（`pull_request_review_times`）が加わりましたが、対象は人が開き人がreviewしたPRだけです。いずれも実行基盤・工程の観測値で、エージェントの品質スコアではありません（[評価の詳細](dev-methods/evals.md#pr-のレビュー待ち時間を品質スコアと混同しない)）。

**→ 概念、Microsoft Copilot Studio・QM・Kiro Crew・OpenAI Agents API・Hermes Agentの実装、セキュリティポスチャ、導入の前提、OpenTelemetryでの可観測性は [AI エージェントの実行基盤（ハーネス）](dev-methods/harness.md) を参照**
**→ ループの構成要素・停止条件の作り方・落とし穴は [ループエンジニアリング](dev-methods/loop-engineering.md) を参照**
GitHub Copilot では 2026-09-30〜10-01 に、性質の違う 2 つの「組み合わせ」が広がりました。**HydraFusion**（Research preview）はモデルピッカーに出る調整役で、1 ターンの中で複数のモデルを Single / Cascade / Critique のいずれかで協調させます（サブエージェントは起動しません）。**Dynamic workflows**（Public preview）は、手順をコードで定義し、判断が要る部分だけをエージェントに任せる Copilot extension です。毎回 Copilot が計画する `/fleet` や autopilot と違い、手順とルールが毎回同じになります。どちらも単一モデルより AI credits を使い得るため、Dynamic workflows では上限（エージェント数・実行時間・おおよその credits）を決めます。`copilot workflow run` は承認の確認を出さず、extension のコードは権限の確認の外で動く点にも注意します（[Copilot ガイド](copilot/README.md#複数のモデルエージェントを組み合わせる--hydrafusion-と-dynamic-workflows)）。

**→ サブエージェントや並列実行を「いつ使うべきか」という設計判断は [マルチエージェントを使う境界線](dev-methods/multi-agent.md) を参照**
**→ 長時間・多段階のタスクで失敗が累積する問題と、checkpoint・再開・冪等性の設計は [長時間タスクの信頼性設計](dev-methods/agent-reliability.md) を参照**

2026-09-29の[DevDay公式まとめ](https://learn.chatgpt.com/docs/whats-new/devday-2026)は、ChatGPTのdotsとTeam Tasksを紹介しました。継続する責任を持つdot、保存した指示で起動する個人のScheduled task、チームのservice accountで動くTeam Taskでは、文脈・権限・共有先・停止対象が異なります。2026-10-01に提供条件と操作を確認し、[使い分け](codex/README.md#個人の定期作業dotsteam-tasksを選ぶ)と[業務テンプレート](business/use-cases.md#継続する案件確認とチームの週次報告)へ整理しました。

2026-09-29のDevDay公式まとめは、再利用可能なCodex Cloud環境とSecurity Cloudを紹介しました。環境を保存する操作、準備済みのファイルを新規タスクへ公開する操作、共有する範囲は別に確認します。Security CloudはResearch Previewとして、指摘・検証証拠・修正案を人がレビューしてdraft PRへ進める流れを提供します。2026-10-02に公式資料を確認し、[導入・更新・接続・レビューの手順](codex/cloud.md)へ整理しました。

---

## 11. エージェントに渡す知識（オントロジー）

ハーネスとループが「エージェントをどう動かすか」だとすれば、こちらは **「何を渡すか」** の話です。エージェントが業務で外す原因は、モデルの賢さより**渡している情報に業務上の意味がない**ことにあります。語彙・関係・規則を機械が読める形で定義する枠組みが **オントロジー**で、W3C の [RDF](https://www.w3.org/TR/rdf11-concepts/) と [OWL 2](https://www.w3.org/TR/owl2-overview/) が標準です。

2026 年の動きとして、企業向けの実装が公開・整備されています。**AWS Context Ontology Accelerator**（[2026-07-31 公開](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-context--ontology-accelarator-generally-available/)、Apache-2.0。`提供元`: Official / `状態`: GA）は、データソースを走査して AI がオントロジーの草案を作り、**ドメイン専門家が承認**したうえで MCP サーバーと REST API でエージェントへ提供します。**Palantir Foundry Ontology** は、意味的要素とアクション・権限を一体で扱う運用レイヤーとして、エージェントを生データではなく統制された層の上で動かします。

共通するのは、**AI が草案を作り、人が承認する**という前提と、**エージェントには統制された層を通して触らせる**という設計です。LLM にグラフのクエリをその場で生成させる方式には精度の限界があります。

形式的な定義を作らない側では、エージェントの**外部記憶**をうたう OSS が並んでいますが、種類は同じではありません。GBrain・Mem0 は既存のエージェントに外付けする記憶層、Graphiti / Zep は事実の有効期間を持つ時系列ナレッジグラフ、Letta（現 Letta Code）は記憶を持つエージェントの実行基盤、AnythingLLM・Open WebUI は MCP を**使う側**の RAG チャットアプリです。複数のエージェントから使う共通の記憶にするには、自分で動かせる MCP サーバーがあるか、書き込みに LLM が要るか、記憶の正本がどこにあるかで絞ります。

**→ オントロジー / ナレッジグラフ / RAG / GraphRAG の切り分け、いつ必要でいつ不要かの判断、実装例の比較は [オントロジー](dev-methods/ontology.md) を参照**
**→ 記憶基盤の比較表、複数エージェントからの使い方、ローカル配置の注意、用途別の選び方は [エージェントの記憶基盤](dev-methods/agent-memory.md) を参照**

---

## 12. Skill / Plugin のセキュリティ

[8 節](#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準)のとおり配布の仕組みは一気に整いましたが、**「入れてよい Skill か」を判断する仕組みは追いついていません**。Agent Plugins 1.0.0 は信頼モデル・権限・サンドボックス・出自の検証を明示的に将来版へ先送りしており、安全性の担保は各クライアント任せのままです。

Snyk の「ToxicSkills」調査（2026-02-05 公開）は、ClawHub と skills.sh の **3,984 個の Skill** を監査し、**36.82%（1,467 件）に何らかのセキュリティ上の問題**、うち **13.4%（534 件）が critical** と報告しました。「`SKILL.md` は文書だから安全」という直感は成り立ちません。

最低限の対処は 3 つです — **`gh skill preview` で中身を読む**、**タグではなくコミット SHA で固定する**、**組織では `managed-settings.json` で Marketplace と MCP サーバーを限定する**。

2026 年 8 月には、統制の範囲が**導入前から前後へ**広がりました。組織向けプラン限定ですが、**推論前**に組織のセキュリティサーバーが allow / deny を返すまで待つ仕組み（Inference hooks）と、**実行後**に利用者のマシン上のセッションまでトランスクリプトを取得する仕組み（Compliance API）が加わっています。中身が安全な Skill でも、渡される入力や実行される文脈まではスキャンできないためです。Inference hooks は 2026-10-20 に Beta を終えましたが、Anthropic が組織のために動かす Code Review・Claude Security のスキャンなどは判定の対象外です（[判定を通らない経路](dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)）。

2026 年 9 月には**実行する操作そのもの**も中央制御の対象になりました。GitHub Copilot の enterprise managed permissions（GitHub 公式、2026-09-09、GA）は `Shell` / `Read` / `Edit` / `Domain` を `deny` / `ask` / `allow` に分け、managed `ask` には毎回新しい承認を要求します。Claude Managed Agents permission policies（Anthropic 公式、Beta）は agent / MCP tool call ごとに allow / ask / deny を評価し、`evaluated_permission` をイベントに残します。Claude の `auto` は人の確認を保証しないため、人が必ず止める操作は `always_ask` にします。Claude Code のローカル権限設定とは別機能です。

GitHub Copilot for JetBrains 1.18.0（2026-09-22）では、Copilot agent セッションの低リスクなツール呼び出しを自動承認する **assisted approvals** が Public Preview になり、組織共有 Skill・instructions と MCP ツールごとの永続設定も加わりました。assisted approvals は上記の enterprise managed permissions や JetBrains の managed sandbox とは別の制御です。**→ [GitHub Copilot ガイド](copilot/README.md#jetbrains-1180--エージェントの承認共有設定mcp) を参照**

AWSが2026-09-11に公開したKiro IDEのCVE-2026-89332（AWS公式・Important）は、確認画面に変更内容とURLが表示されても、応答前にsettings fileが書き込まれ、別操作から外部requestが発生し得た事例です。対象はKiro IDE 0.8.135未満で、0.8.135以上では修正済みです。**確認画面の有無と、副作用の前に実際に停止するかは分けて検証します。** 攻撃の順序、対象範囲、利用者の確認事項は[詳細ページ](dev-methods/skill-security.md#承認画面が副作用より先とは限らない--kiro-ideの修正済み事例)へ集約しています。

Claude Code 2.1.271〜2.1.277では、`AGENTS.md`は`CLAUDE.md`がない場合だけのfallback、`omitClaudeMd`はuser / project / local指示をサブエージェントから除外してもmanaged policyは残る、`allowed_domains`は1コマンド限定、`--accept-command <sha256>`はJSONで表示したPlugin commandだけを承認する、という境界が加わりました。読み取れない`managed-mcp.json`はexclusive controlを維持するfail-closedへ修正されています。アカウントSkills / Pluginsの端末同期は個別にopt-outできるため、repositoryだけでなくaccount / organization層も実効構成に含めます。

2026-10-01（Claude Code 2.1.287）には、プラグインが Claude Code の**内部で関数として動く Mods** が加わりました。Skill が文書、MCP が外部ツールであるのに対し、mod は**利用者の権限で動くローカルのコード**で、画面の描画・ツール呼び出し・プロンプトを見て書き換え、承認プロンプトの前にツール呼び出しを承認することもできます。sandbox は mod を囲いません。導入前は `claude plugin validate` の `hooks:` / `calls:` で、受けるイベントと外へ出る手段を読みます。組織では、既定のガード（`sec-default`）が managed の hook・system prompt・managed MCP を守る一方、それ以外は許可されます。利用者の mod を止めるのは `allowManagedModsOnly`、全フックまで止めるのは `disableAllHooks`（**managed の `PreToolUse` も効かなくなります**）で、`deny` ルールは mod 自身の `$.fs` / `$.process` を止めません。2.1.289 では、管理マシンで mod の承認が `deny` / `ask` に勝てた問題や、利用者のプラグインが managed MCP のサインイン用ツールの説明を書き換えられた問題が修正されています。**→ [Claude Code の Mods](claude-code/mods.md)**

2026-10-07 の Copilot CLI 1.0.94-0 では、`/model` が起動中の Ollama から対応モデルを見つけて追加できるようになりました。ただし公式は、**ローカルモデルを選んでも offline mode にはならず（`COPILOT_OFFLINE=true` で明示する）、GitHub の telemetry も止まらない**と明記しています。offline mode でも provider がリモートなら、プロンプトとコード文脈はその provider へ送られます。「ローカルで動かしている」ことと「外部へ送らない」ことを分けて確認します（[Copilot ガイド](copilot/README.md#ローカルモデルを使う--ollama-の発見と-offline-modecli-1094-0)）。

Claude Code 2.1.288（2026-10-02）では、**リモート MCP server の大きな結果で tool 呼び出しが 2 回実行され得た**問題、`bash -c` 内の危険な `rm` が bypassPermissions や allow ルールの下で確認なしに動き得た問題、`PreToolUse` / `PermissionRequest` のフックがマッチングの失敗でスキップされていた問題（修正後はブロック）が直りました。2.1.285 の `allowedProviders`、2.1.287 の OTel `prompt_text`（`prompt` と同じくマスクが必要）も統制に関わります（[Claude Code の詳細](claude-code/basics.md#2128521288-の統制に関わる変更)）。Copilot CLI 1.0.90 の `--mcp-github-auth` は、GitHub の認証を承認した MCP server の origin にだけ渡します。

Claude Code 2.1.292（2026-10-06）では、**ネットワーク（UNC）パスのファイル読み取りで、`PreToolUse` フックの承認や auto mode が確認を飛ばしていた**問題が修正されました。同じ版で、Windows の 8.3 短縮名などの別表記で指定したホームフォルダ・ドライブの `rm -rf`、読み取り中のリンク差し替えによる範囲外の notebook / PDF の読み取り、途中で現れた managed sandbox の読み取り拒否パスの扱いも修正されています。共有フォルダは UNC のまま渡さずドライブに割り当てて必要なサブフォルダだけを渡し、permission ルール・sandbox・共有側のアクセス権を別々に確かめます（[Claude Code の詳細](claude-code/basics.md#共有フォルダと-windows-のパスを扱う前に--21292-の修正)）。

Claude Code 2.1.294（2026-10-08）では、`prompt` / `agent` フックを「〜をブロックせよ」のような**命令文で書くと、ブロックすべき操作を通していた**問題が修正されました。同じ版で、命令文の Stop / SubagentStop フックで早く止まりすぎる問題も改善されています。自然言語のフックは書き方・版・入力で判定が変わり得るため、許可・拒否・継続・終了を無害な入力で確かめ、必ず止めたい操作は permission ルールや `command` フックで止めます（[Claude Code の詳細](claude-code/basics.md#自然言語のフックは書き方で結果が変わる--21294-の修正)・[評価](dev-methods/evals.md#フックを変更したら許可拒否継続終了を測る)）。

Codex CLI 0.155.0のTouch IDは、対応Macのlocal TUIにおけるMCP requestの**current-user verification**です。OAuth identity、tool permission、action approvalとは別層で、本人確認がscopeや権限を広げるわけではありません。

2026-10-07には、Copilot の **local sandbox が GA** になり、対象が Copilot CLI・Copilot app・Agent Host を使う VS Code の session に広がりました。Microsoft eXecution Container（MXC）が共通の policy を Windows・macOS・Linux の OS 制御へ変換し、enterprise の managed settings（`sandbox.enabled`・`sandbox.failIfUnavailable`）で必須にできます。CLI と app は設定が別々で、制限できる範囲も異なります（ホスト単位の allow / deny や環境変数のマスクは CLI のみ）。**ローカルの MCP / LSP サーバーは既定で対象ですが、リモートの MCP サーバーは対象外**です（[Copilot ガイド](copilot/README.md#copilot-の-local-sandboxga)）。

2026-09-23〜25には、**実行場所ごとの隔離**が各製品で同時に更新されました。Copilot appのlocal sandbox（2026-09-23時点ではPublic Preview）はproject単位でfile / network / credentialを制限し、OSが強制できなければsandboxなしで続行せずエラーにします。cloud sandbox、remote host、Copilot CLIのsandbox設定とは別です。Codex CLI 0.157.0は、network restrictionをredirect先と継続中のHTTP / WebSocket通信にも適用し、policy変更で失効した通信をcancelします。Claude Code 2.1.280〜2.1.282では、symlink経由の書き込みを実際の着地点で判定し、repository・user・Pluginのmetadataがmanagedのpermission rule・sandbox除外・OTel送信先を弱められないよう修正されました。比較表は[詳細ページ](dev-methods/skill-security.md#実行場所ごとの隔離境界を分ける)にあります。

組織の既定値にも期限があります。Copilot Business / Enterpriseでは、GAのeligibleな機能・Copilot Code Review・MCP servers in Copilotのpolicyについて、**2026-10-22からUnconfiguredの項目がglobal default policyに従います**。明示した設定は保持され、Previewはopt-inのままです（[確認手順](copilot/README.md#新機能の既定ポリシー--2026-10-22-から適用)）。また、agentic autofixがCopilot Memoryを読み書きするようになり（Public Preview）、修正patternがcode reviewやcloud agentにも波及します。memoryは組織の規約ではなく、訂正・削除できる文脈として扱います。

2026-09-25のClaude Code 2.1.283では、設定がなければ対話型のターミナルとVS Code拡張のセッションが**auto modeで始まる範囲**が、Enterprise・Claude API・Bedrock・Google Cloud・Foundryにも広がりました。承認の判定が人からclassifierへ移るため、Enterprise / API利用の組織は、配布前にmanagedの`disableAutoMode`か`defaultMode`を決めます。同じ版で、新しいモデルを検証が済むまで使わせない`availableModelsMatch: "exact"`と`deniedModels`（managed専用）も加わりました。GitHub側では、Copilot CLI 1.0.88（2026-09-22）より前の版で、ACP・AHP・`--server`経由のセッションにmanaged settingsが適用されていなかった問題が修正されています。**配った設定ファイルではなく、実際に動くセッションで統制を確かめます**（[Claude Code](claude-code/basics.md#auto-mode-が既定の開始モードになる範囲--21283)・[Copilot](copilot/README.md#copilot-cli-の別経路にも-managed-settings-が効く--1087--1088)）。

実行後の監査では、Compliance APIがClaude for Microsoft 365（2026-09-24にベータ終了）とClaude in Chrome（2026-09-18からBeta）のセッションも取得できるようになりました。一方でActivity Feedはファイル名・文書名・artifactのタイトルを返さなくなり、**過去分にも遡って適用**されています。名前で集計していた監査手順は見直します（[Claude Codeの詳細](claude-code/basics.md#導入時に確認すること)）。

MCP側では、Claude Code 2.1.281が2026-07-28版protocolのURL-mode elicitationに対応しました。これはserverがbrowserでの操作を開く経路であり、tool実行や権限の承認ではありません。Claude PlatformのInline tools（2026-09-22、Beta）は会話途中でtool定義を追加でき、`mcp_tool_listing`を返すことでMCPのtool一覧を固定します。動的な発見と再現性のある実行を同一視せず、beta header・定義の出所・固定した一覧を記録します（[Claude Codeの詳細](claude-code/basics.md#2026-09-の-mcp-関連の変更)）。

外部サービスへ接続するときは、OAuth consentの後にも承認境界が残ります。AWSは2026-09-01にAgentCore Identityのmanaged Consent Portalを公開し、primary OIDC IdPで認証した利用者とGitHub / Slack等のoutbound grantをsession bindingし、token vaultへ保存する例を示しました。これは「指定scopeで接続してよい」という同意であり、個々の送信・公開・削除を実行してよいという承認ではありません。**OAuth consent、session binding、per-action approvalを別々に追跡します。**

**→ 未定義の領域、導入前チェック、監査データ、組織での絞り込みは [Skill / Plugin のセキュリティ](dev-methods/skill-security.md) を参照**
**→ コードを書かない方向けの安全ガイドは [生成AIを業務で安全に使う](business/safety.md) を参照**
**→ エージェント自身をどう認証し、権限をどこまで委任してよいかは [AIエージェントのID・認可・委任権限](dev-methods/agent-identity.md) を参照**

---

## 13. MCP 2026-07-28 仕様と移行時の確認

Skill と並ぶもう一方の柱である MCP も、2026-07-28 版の仕様で構造が変わりました。

| 変更点 | 内容 |
|--------|------|
| **stateless core** | セッションと初期化ステップを廃止。クライアントとサーバーのハンドシェイクを並列化できる |
| マルチラウンドトリップ要求 | **elicitation**（実行途中でユーザーへ追加入力を求める）に対応するリモートサーバーが増える |
| 認可の強化 | OAuth / OIDC |
| 拡張 | Apps・Tasks 向けのバージョン付き拡張 |

**プロトコルレベルのセッションを廃止しても、アプリケーションが状態を持てなくなるわけではありません。** 呼び出しをまたいで状態を持たせたい場合は、tool から明示的なハンドルを発行し、モデルにそれを引数として渡し返させる設計になります。「stateless」は状態が失われることではなく、状態の持ち方が変わることを指します。

GitHub MCP Server は正式リリース前に先行対応済みです。ただし、この仕様変更が**誰にとって作業不要か**は、読者の役割によって異なります。

| 読者 | 確認すべきこと |
|------|---------------|
| **既製クライアントの利用者**（Copilot・Claude Code 等をそのまま使う） | 提供元の対応バージョン・更新案内を確認する。設定変更の要否を一律には断定しない |
| **SDK 利用の開発者**（MCP サーバー・クライアントを SDK で実装） | SDK の migration guide を確認する。**プロトコルの互換性と SDK API の互換性は別**。tier 1 SDK（TypeScript・Python・Go・C#）は対応済みだが、公式は「特に session identifier に依存していた実装には migration cost がある」と明記している |
| **独自サーバー・gateway の運用者** | session ID・ハンドシェイク・ヘッダー処理・状態保持への依存を点検する |
| **Tasks 等の拡張の利用者** | core と extension それぞれのバージョン・対応状況を照合する |

**「最新 SDK に上げれば無変更で動く」という保証はありません。** 影響が及ぶのは主に、廃止されたセッション・ハンドシェイクの仕組みに直接依存していた実装です。

### Codex を MCP server として起動していた場合

Codex は 2026-09-05 に `codex mcp-server` command と standalone `codex-mcp-server` binary を削除しました。これは MCP 2026-07-28 specification への移行ではなく、**Codex 自体を MCP server として組み込む入口の廃止**です。Codex から外部 MCP server へ接続する `codex mcp` は継続します。

認証、履歴、承認、streaming event が必要な integration は Codex app server が移行候補ですが、独自 JSON-RPC protocol であり MCP client の drop-in replacement ではありません。app server は Experimental で、公式は production workload 向けとしていません。

**→ 影響範囲、移行判断、Codex CLI 0.154.0 の worktree と承認境界は [Codex ガイド](codex/README.md) を参照**

**拡張の一つ「Apps」は、tool 呼び出しの結果として会話内にインタラクティブな UI（HTML/JS）を返せるようにするものです。** 対応ホストは Claude・Claude Desktop・VS Code GitHub Copilot など一部に限られ、「すべての MCP クライアントで動く」わけではありません。仕組み・最小例・対応ホストの確認方法・fallback の設計は [MCP Apps — 会話内にUIを追加する](dev-methods/mcp-apps.md) を参照してください。

### Skill を MCP server から配る — Skills 拡張（SEP-2640）

もう一つの公式拡張 **Skills**（`io.modelcontextprotocol/skills`）は、`SKILL.md` を含む Skill のディレクトリを MCP の Resources（`skill://<Skill のパス>/<ファイル>`）として配る取り決めです（`提供元`: Official / MCP ｜ `状態`: Preview。SEP-2640 は 2026-09-13 に Final、2026-10-15 に仕様を `2026-07-28` の schema に合わせて改訂）。server は `skills/list` / `skills/get` で、frontmatter と**全ファイルの SHA-256 digest つきの目録**を返します。ホストは必要になった時点でファイルを読み、目録と照合します。

ファイルの Skill より扱いが厳しいのが特徴です。ホストは出所の server を model に示し、手元でのコード実行には Skill ごとの承認を取り、`allowed-tools` は利用者が認めない限り無視します。Skill 単位で記憶した承認は**全ファイルの digest の組に結びつき、中身が変われば取り消されます**（[7-6 節](#7-6-pnpm--依存パッケージに同梱された-skill-をつなぐ)の pnpm の承認が以降のバージョンにも及ぶのと対照的です）。2026-11-28 時点では Claude Code と VS Code の Copilot に公開実装があります。製品での読み込みの承認は[利用手順](dev-methods/use-mcp-skills.md)、ChatGPT・Codex を含む対応状況は拡張の解説を参照してください。**→ [MCP Skills 拡張 — Skill を MCP server から配る](dev-methods/skills-over-mcp.md)**

### 次に来るもの — 2026-08-22 のロードマップ

上記が**確定した仕様**であるのに対し、2026-08-22 に公開された[ロードマップ](https://blog.modelcontextprotocol.io/posts/mcp-roadmap/)は**これから取り組む重点領域**です。5 つあります。

| 重点領域 | 何を解こうとしているか |
|----------|----------------------|
| エージェント向けメッセージング | 長時間動く処理に対応する。Tasks・progress・`subscriptions/listen` に加え、**サーバー起点のイベント**（webhooks / channels）でポーリングをなくす |
| HTTP ネイティブな transport の統一 | ローカルサーバーも **stdio 上の Streamable HTTP** に寄せ、実装の分岐を減らす |
| エージェントの identity と企業向けセキュリティ | 現在の認可は「人がブラウザで承認する」前提。API キーの埋め込みに頼らず、**DPoP** と **Workload Identity Federation** で委譲を標準化する |
| プリミティブの改善 | tool 結果の契約を標準化する。ツールが増えるとモデルの性能が落ちるため、**progressive discovery**（会話が絞れてきた段階で能力を段階的に開示）を導入する |
| SDK の開発体験 | 仕様適合テスト、API の一貫性、**エージェントが生成しても正しく動く**文書と型 |

このうち **progressive discovery** は、[7-2 節](#7-2-agent-finder--ard--必要な時に見つける)の Agent Finder / ARD と同じ「必要なものだけ後から見つける」方向です。Skill と MCP サーバーが増えるほどコンテキストを圧迫する問題への回答が、発見側とプロトコル側の両方で進んでいます。

> ロードマップは**方向性の表明**であり、確定仕様ではありません。実装を決める際は 2026-07-28 版の仕様と区別して扱ってください。

### 外部の変化で起動する — ChatGPT の MCP Events（draft）

ChatGPT は、**draft の MCP Events 仕様**のうち webhook による配信と callback の検証に対応しました（MCP 2.0 / protocol version `2026-07-28` が前提。polling・streaming は未対応）。外部の変化をサーバーが通知し、ChatGPT の Work chats や dots で作業が始まります。webhook の受け取り（`2xx`）とタスクの完了は別で、重複・順不同・期限切れ・権限の取り消し・**自己再発火**を考慮する必要があります。同時に、MCP Apps の UI をサイドバーや会話横のパネルから開ける **Plugin Extensions** も ChatGPT 固有の拡張として提供されています。**→ [MCP Events](dev-methods/mcp-events.md)・[MCP Apps の ChatGPT 固有の拡張](dev-methods/mcp-apps.md#chatgpt-固有の拡張--plugin-extensions)**

### エージェント間プロトコルの統治の集約 — A2A が AAIF に合流

MCP のロードマップが**ツールと接続する側**の話であるのに対し、**エージェント同士が連携する側**にも動きがありました。2026-08-17、Google が開発した **A2A（Agent2Agent）** が、**Agentic AI Foundation（AAIF、Linux Foundation 傘下）**の hosted project として合流しました。AAIF は 2025-12-09 に MCP・goose・AGENTS.md を創設プロジェクトとして発足した組織で、これにより **MCP と A2A が同じ財団の下に並ぶ**ことになります。

**役割は競合ではなく、層が違います。** AAIF 自身が両者をこう整理しています。

| プロトコル | 担う層 |
|-----------|-------|
| MCP | **エージェントとツール**の接続 — ツール・データソース・アプリケーションへどう繋ぐか |
| A2A | **エージェントとエージェント**の連携 — 別フレームワーク・別ベンダーのエージェント同士が、相手の内部状態を知らずに発見・委譲・協働する |

7-2 節で扱った Agent Finder / ARD が「Catalog に A2A エージェントも含められる」としているのは、この位置づけと整合します（[7-2 節](#7-2-agent-finder--ard--必要な時に見つける)）。ARD が指す先のリソースの一部が、AAIF の下で統治される、という関係です。

**いま何かを変える必要があるかと言えば、多くの読者にとっては「まだない」が答えです。** これは**プロトコルの統治が一か所に集約された**という組織上の変化であり、A2A・MCP のいずれも既存の実装や API に破壊的変更はありません。A2A を使っていない・エージェント間連携を組んでいない読者は、現時点で対応すべきことはありません。A2A を採用している場合は、統治先が単一ベンダーではなく Linux Foundation 配下の中立財団へ移った、という点だけ把握しておけば十分です。

> 数字（「150 組織以上」など）は変化が速いため本文では省略します。最新の対応状況は [aaif.io/projects/agent2agent](https://aaif.io/projects/agent2agent) を参照してください。

**→ MCP・A2A それぞれの中核概念（Tool/Resource/Prompt、Agent Card/Task/Message/Artifact）と、両者を併用する構成例、導入判断は [MCP と A2A — 役割の違いと併用方法](dev-methods/agent-protocols.md) を参照**

---

## 14. 仕様駆動開発（SDD）

Skill・MCP・ハーネスがエージェントを**動かす**側の話だとすれば、こちらは動かす前に**何を作るか**を決める側の話です。仕様を先に書き、それを実装の入力にする**仕様駆動開発（Spec-Driven Development, SDD）**を、複数のtool / method / 製品が異なる範囲で支援しています。

近い選択肢でも同じ種類ではありません。**GitHub Spec Kit**はagent横断の拡張可能なprocess harness、**OpenSpec**はchange deltaをmain specsへ戻す軽量framework、**BMAD Method**はintent形成からreview / test / retrospectiveまで広げられるAgile AI-driven SDLC方法論 + Skills / Agents、**Kiro Specs**はKiroへ統合されたFeature / Bugfix / Quick Spec機能です。Kiroだけを独立OSS frameworkとして扱わないこと、4者を単純なランキングにしないことが重要です。

選ぶ軸は、作業の開始単位、source of truth、人が承認する地点、実装後に仕様へ同期する方法です。たとえばbrownfieldで現在仕様と変更履歴を分けるならOpenSpec、複数epic / teamを含むSDLC全体ならBMAD、Kiro内のphase approvalを使うならKiro Specs、agentを固定せずfeature単位の標準processとconvergenceを置くならSpec Kitが候補です。[AI-DLC Workflows](dev-methods/aidlc-workflows.md)はライフサイクル全体を扱う別系統で、4者の別名や上位版ではありません。

**→ 4者の成果物・承認・同期方法の比較、EARS、AI-DLCとの境界は [仕様駆動開発（SDD）](dev-methods/spec-driven.md) を参照**

---

## 15. Skill / エージェントの評価（evals）

[12 節](#12-skill--plugin-のセキュリティ)が「入れてよい Skill か」という**導入前**の話だとすれば、こちらは導入後の評価です。ただし、**Skill / Plugin変更時の回帰評価**と、**本番エージェントの継続的な品質評価**は分けます。前者は発火・手順・出力を固定ケースで比較し、後者は実際のinteractionに対するgoal completion、応答品質、tool選択・引数、routing / trajectoryを見ます。latencyやerrorなどのインフラ監視も、品質評価とは別の問いです。

この節ではSkill / Pluginの回帰評価を要約します。本番エージェントの品質評価、on-demand / batchとonlineの違い、評価から改善・検証・昇格へつなぐループは詳細ページで扱います。AWS固有の実装例では、AgentCore Evaluationsに加えてAgentCore Optimizationのrecommendation、batch evaluation、A/B testを取り上げています。

コーディングエージェントのPRでは、マージ時点の成功に加え、90日以内のrevert、後続変更、security smell、人間のレビュー負荷も確認します。2026-09-12の[観察研究](https://arxiv.org/html/2609.17598)は計測例ですが、タスク割当・PRサイズ・対象期間の交絡があるため、製品の因果的な優劣とは読みません。**→ [指標の母数と限界](dev-methods/evals.md#コーディングエージェントはマージ後も測る)を参照。**

2026-09-22のAWSの実装例は、**適切なSkillを選んだか**と**選んだSkillの手順を守ったか**を別々に採点します。どちらも呼ばれたSkillを評価するため、Skillが未起動のケースは結果なしになります。必須の呼び出しはStrands Evalsの決定論的な`SkillInvoked`などで別途確認し、traceでSkill読み込みを認識できたかも検証します。評価器と採点単位は[詳細ページ](dev-methods/evals.md#skill-を選べたか手順を守れたかを別々に測る)で整理しました。

SkillsBench（[arXiv:2602.12670](https://arxiv.org/abs/2602.12670)）は、複数タスク・複数ドメイン・複数の model-harness 構成で Curated Skills の効果を計測し、**平均では成功率が改善する一方、ドメインや構成によって効果の大きさは大きくばらつき、改善が乏しい構成もある**と報告しています。「入れれば必ず伸びる」とは限りません（具体的な数値はアブストラクトを参照）。

退行の典型は、①**発火しない**／②**過剰に発火する**（いずれも `description` の書き方が主因）、③**必要な手順を飛ばす**、④**余計なファイルを残す**の 4 パターンです。測り方の最小手順は、成功の定義を先に決め、実際の失敗を題材にしたタスク集合で「Skill あり / なし」を比較し、決定論的な採点を基本にして変更のたびに回す、という流れになります。

Claude Code 2.1.269（Anthropic 公式、2026-09-11）では、この比較を組み込んだ `claude plugin eval` が追加されました。各 case を Plugin あり / なしで反復し、`regex`、tool、file、LLM judge の grader で採点して JSON / HTML report を出します。`plugin validate` が manifest / frontmatter の構造検査であるのに対し、`plugin eval` は挙動・退行の検査です。model call は利用枠または API 料金を消費し、server-side の利用可否にも従います。

**モデルの更新も「変更」として扱います。** Claude Code 2.1.283（2026-09-25）の `/doctor prompt-audit` は、`CLAUDE.md`・Skill・agent・command に残った古いモデル向けの書き方（強い言葉、過剰な手順、役目を終えた回避策）や、古いパス・矛盾する指示を指摘します。API アプリ向けには 2.1.221 以降の `/claude-api prompt-audit` があります。点検は「短くする」作業ではなく、指摘は削除の候補です（`/claude-api prompt-audit` の手順書は、報告と提案 diff を出し、依頼がない限りファイルを書き換えないと定めています）。採用した変更は、同じ eval で退行がないかを確かめます（[詳細](dev-methods/evals.md#モデルの更新も変更として扱う--prompt-audit-で点検してから測る)）。

**→ 退行パターン、測り方、`skill-eval-harness` 等の道具、本番エージェントの品質評価、改善・A/B test・昇格、インフラ監視との切り分けは [Skill / エージェントの評価（evals）](dev-methods/evals.md) を参照**

---

## 使い分け

| やりたいこと | 第一候補 |
|--------------|----------|
| 最新のReact / AWS SDK等の使い方を知りたい | Context7 |
| 複数サイトを調査し、MarkdownやJSONにしたい | Firecrawl |
| React / Next.jsコードを公式ルールで監査したい | Vercel Agent Skills |
| 要件整理からTDD・レビューまでの開発手順を改善したい | Matt Pocock's Skills |
| 毎回同じGUI操作をSkill化したい | Record & Replay |
| APIのないデスクトップ／Web画面を直接操作したい | Computer Use / Browser Use |
| Skillを検索・固定・公開したい | `gh skill` |
| チームや組織へ拡張一式を配布したい | Copilot Plugins |
| 複数エージェント間でSkill・MCP設定を共有したい | Agent Plugins 1.0.0 対応パッケージ |
| 必要な時だけツールを見つけさせたい | Agent Finder / ARD |
| エージェントの内部動作・実行基盤を理解したい | [ハーネス解説ページ](dev-methods/harness.md) |
| ハーネスの実装をコードで読みたい | [QM（ハーネス解説ページ内）](dev-methods/harness.md#qm--ソースを読めるハーネス実装) |
| 組織全体で使うエージェント基盤を検討したい | QM（要: 自前のクラウド・Postgres・担当者） |
| 部署ごとに違う業務用語をエージェントに揃えさせたい | [オントロジー](dev-methods/ontology.md)（AWS Context Ontology Accelerator / Palantir Ontology） |
| 導入してよい Skill か判断したい | [Skill / Plugin のセキュリティ](dev-methods/skill-security.md)（`gh skill preview` ＋ コミット SHA 固定） |
| 組織で使える MCP サーバーを限定したい | MCP allowlists（managed settings） |
| チームの規約をコードレビューに効かせたい | Copilot code review ＋ `.github/skills/` |
| 手持ちの prompt ファイルを Skill にしたい | VS Code の AI Customizations から変換 |
| 導入した Skill が効いているか測りたい | [Skill / エージェントの評価（evals）](dev-methods/evals.md)（Claude Plugin は `plugin eval`、ツール横断は `skill-eval-harness`） |
| 本番エージェントの目的達成・tool選択・応答品質を評価したい | [Skill / エージェントの評価（evals）](dev-methods/evals.md#6-本番エージェントの品質を継続評価する)でon-demand / batchとonline評価を分けて設計 |
| 評価結果からprompt改善・回帰評価・A/B test・本番昇格へつなげたい | [評価から改善・検証・昇格へつなぐ](dev-methods/evals.md#7-評価から改善検証昇格へつなぐ)で工程ごとの成果物と人のgateを設計 |

---

## 参考リンク

2026-09-23 時点のモデル選択とCLIの変更は、[Claude Code ガイド](claude-code/basics.md)、[Codex ガイド](codex/README.md#gpt-6-sol--luna-と-codex-cli-0156-系)、[GitHub Copilot ガイド](copilot/README.md#2026-09-22-の新モデル--copilot-経由の利用条件)で製品ごとに整理しています。モデルのベンチマークはハーネスや effort が異なるため、ここでは単純順位にしません。

- [mattpocock/skills](https://github.com/mattpocock/skills)
- [upstash/context7](https://github.com/upstash/context7)
- [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- [vercel-labs/skills](https://github.com/vercel-labs/skills)
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)
- [OpenAI Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay)
- [OpenAI Computer Use](https://learn.chatgpt.com/docs/computer-use)
- [HydraFusion in VS Code and the GitHub Copilot app](https://github.blog/changelog/2026-09-30-hydrafusion-in-vs-code-and-the-github-copilot-app/) ／ [Dynamic workflows in Copilot CLI and the Copilot app](https://github.blog/changelog/2026-10-01-dynamic-workflows-in-copilot-cli-and-the-copilot-app/)
- [GitHub Copilot can now interact with desktop apps with computer use](https://github.blog/changelog/2026-10-01-github-copilot-can-now-interact-with-desktop-apps/) ／ [About computer use in GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/computer-use)

### Skill の発見・配布・更新（本ページ 7 節）

- [Manage agent skills with GitHub CLI](https://github.blog/changelog/2026-04-16-manage-agent-skills-with-github-cli/) — `gh skill` の提供開始（公式）
- [gh skill マニュアル](https://cli.github.com/manual/gh_skill) — サブコマンドとフラグ（公式）
- [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) — Copilot への Skill 追加（公式）
- [Agent finder for GitHub Copilot now available](https://github.blog/changelog/2026-06-17-agent-finder-for-github-copilot-now-available/) — Agent Finder の提供開始（公式）
- [ARD Specification](https://agenticresourcediscovery.org/spec/) — Agentic Resource Discovery 仕様（公式）
- [About GitHub Copilot plugins](https://docs.github.com/en/copilot/concepts/agents/about-plugins) — Plugin の概念と構成（公式）
- [Finding and installing plugins for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing) — Plugin の導入手順（公式）
- [GitHub Copilot Plugins 日本語解説](copilot/plugins.md) — 本ガイド内の詳細ページ
- [pnpm — Agent Skills](https://pnpm.io/agent-skills) ／ [設定 `permissions`・`skills.dirs`](https://pnpm.io/settings/build#permissions) — 同梱 Skill の形式・承認・リンク先（pnpm 公式、2026-10-18 確認）
- [pnpm releases](https://github.com/pnpm/pnpm/releases) ／ [pnpm/rfcs#35](https://github.com/pnpm/rfcs/pull/35) — 12.11.0・12.11.1 の変更と、設計の経緯（2026-10-09 マージ）
- [pnpm/tasks#117](https://github.com/pnpm/tasks/issues/117) — グローバルインストール・`pnpm dlx`・`pnpm deploy` での扱い（設計中）

### Agent Plugins 1.0.0（本ページ 8 節）

- [agentplugins/agent-plugins-spec](https://github.com/agentplugins/agent-plugins-spec) — 仕様リポジトリ（公式）
- [Agent Plugins Specification 1.0.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md) — 仕様本文（公式）
- [Technical Charter](https://github.com/agentplugins/agent-plugins-spec/blob/main/GOVERNANCE.md) — ガバナンス（公式）
- [MAINTAINERS](https://github.com/agentplugins/agent-plugins-spec/blob/main/MAINTAINERS.md) — Core Maintainer 一覧（公式）
- [Agent Skills specification](https://agentskills.io/specification) — `SKILL.md` 形式の仕様（公式）
- [Agent Plugins 1.0 in VS Code, Copilot CLI, and the Copilot app](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app) — GitHub Changelog（公式）
- [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) — `plugin.json` のフィールド定義（公式）
- [「Agent Plugins 1.0.0」発表、異なるAIエージェント間でもスキルやMCPサーバ設定が共通化へ](https://www.publickey1.jp/blog/26/agent_plugins_100aimcpopenaiawsgoogle.html) — Publickey（解説記事）

### AIエージェントの実行基盤（ハーネス）（本ページ 10 節・詳細は [解説ページ](dev-methods/harness.md)）

- [なぜ今、AI に「ハーネス」が必要なのか](https://www.geekfujiwara.com/tech/powerplatform/8591/) — ハーネスの概念と Microsoft Copilot Studio での実装例（ギークフジワラ）
- [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) — Mitchell Hashimoto によるハーネスエンジニアリングの定義（一次情報）
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) — OpenAI の実証報告（公式）
- [yc-software/qm](https://github.com/yc-software/qm) — QM のリポジトリと README（公式）
- [QM の SECURITY.md](https://github.com/yc-software/qm/blob/main/SECURITY.md) — 脅威モデル・運用者の前提・既知の限界（公式）
- [Introducing Kiro Crew](https://kiro.dev/blog/introducing-kiro-crew/) — Kiro Crew の公開時の発表（公式・2026-08-04）
- [kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew) — リポジトリと README（公式・Apache-2.0）
- [Kiro Crew](https://kiro.dev/crew/) — 製品ページと FAQ（前提となるプラン・対応 OS。公式）
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) ／ [Releases](https://github.com/NousResearch/hermes-agent/releases) ／ [Documentation](https://hermes-agent.nousresearch.com/docs/) — Hermes Agent の README・v0.22 系の release notes・公式ドキュメント（Nous Research 公式・MIT、2026-10-21 確認）
- [Inside the LLM Call: GenAI Observability with OpenTelemetry](https://opentelemetry.io/blog/2026/genai-observability/) — GenAI semantic conventions の解説（OpenTelemetry 公式）
- [VS Code 1.137 release notes](https://code.visualstudio.com/updates/v1_137) — Automations の公開（Microsoft 公式・Preview）
- [VS Code 1.138 release notes](https://code.visualstudio.com/updates/v1_138) ／ [Create and manage agent automations](https://code.visualstudio.com/docs/agents/run/automations) — Agent Host、Codex継続、`.automation.md`、Preview / rollout（Microsoft 公式）
- [Add VS Code Agents to Copilot usage metrics](https://github.blog/changelog/2026-09-11-add-vs-code-agents-to-copilot-usage-metrics/) — 専用 Agents ウィンドウの利用指標（GitHub 公式・GA）
- [Agentic CLI customizations in the usage metrics API](https://github.blog/changelog/2026-09-17-agentic-cli-customizations-now-in-the-usage-metrics-api/) — CLI customizationのtop 5 / distinct countと集計上の注意（GitHub 公式）
- [VS Code 1.139 release notes](https://code.visualstudio.com/updates/v1_139) — SSH / Tunnel / WSL上のDev Container session（Microsoft 公式・2026-09-23）
- [Codex CLI 0.157.0 release](https://github.com/openai/codex/releases/tag/rust-v0.157.0) — background server、`f`によるfork、`/import`の対象拡大（OpenAI 公式・2026-09-25）
- [Usage metrics API adds pull request review stages](https://github.blog/changelog/2026-09-25-usage-metrics-api-adds-pull-request-review-stages/) — PRレビュー段階ごとのmedian / p90と対象範囲（GitHub 公式・2026-09-25）
- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) — cache diagnosticsのGA（2026-09-23）とinline tools（2026-09-22、Beta）（Anthropic 公式）
- [OpenTelemetry in the GitHub Copilot app](https://github.blog/changelog/2026-09-22-opentelemetry-in-the-github-copilot-app/) — appの実行トレースをmanaged settingsからexport（GitHub公式・2026-09-22）
- [Claude Messages API compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) — on-demand compaction、signed block、keep-tail（Anthropic 公式・Beta）

### Skill / Plugin のセキュリティ（本ページ 12 節・詳細は [解説ページ](dev-methods/skill-security.md)）

- [Mods overview](https://code.claude.com/docs/en/plugins/mods/overview) ／ [Manage mods for your organization](https://code.claude.com/docs/en/plugins/mods/admin) — Claude Code Mods の信頼境界、組み込みガード、`allowManagedModsOnly`（Anthropic 公式・2.1.287 以降）
- [Claude Code changelog](https://code.claude.com/docs/en/changelog) — 2.1.287〜2.1.289 の Mods 関連の追加・修正（Anthropic 公式）
- [Future Considerations](https://github.com/agentplugins/agent-plugins-spec/blob/main/FUTURE_CONSIDERATIONS.md) — v1.0.0 が扱わない領域（公式）
- [Snyk ToxicSkills study](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) — ClawHub / skills.sh の 3,984 Skill の監査結果（Snyk・2026-02-05）
- [MCP allowlists in enterprise managed settings](https://github.blog/changelog/2026-08-06-mcp-allowlists-in-enterprise-managed-settings/) — MCP 許可リスト（公式）
- [Enterprise managed settings in GitHub Copilot for JetBrains](https://github.blog/changelog/2026-08-18-enterprise-managed-settings-in-github-copilot-for-jetbrains/) — JetBrains への managed settings 拡大（公式）
- [Enterprise managed permissions for GitHub Copilot agent operations](https://github.blog/changelog/2026-09-09-enterprise-managed-permissions-for-github-copilot-agent-operations/) — 操作単位の managed permissions（GitHub 公式・GA）
- [New features and improvements in Copilot for JetBrains](https://github.blog/changelog/2026-09-22-new-features-and-improvements-in-copilot-for-jetbrains/) — assisted approvals と共有 Skill・MCP 制御（GitHub 公式）
- [Managed Agents permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies) — tool call ごとの権限判定（Anthropic 公式・Beta）
- [AgentCore Identity managed consent portal](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-bedrock-agentcore/) — IDE / MCP client向けhosted portalとsession binding（AWS公式・2026-09-01）
- [Configure a consent portal](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-consent-portal.html) — primary OIDC IdP、Gateway、downstream provider、server-side token flow（AWS公式）
- [awesome-agent-skills-security](https://github.com/LLMSecurity/awesome-agent-skills-security) — 攻撃手法と防御策の一覧（コミュニティ）
- [Agents 一覧](copilot/agents.md) — 導入前監査に使える `trojan-skill-hunter` の解説（本ガイド）
- [Claude Code v2.1.271](https://github.com/anthropics/claude-code/releases/tag/v2.1.271) ／ [v2.1.274](https://github.com/anthropics/claude-code/releases/tag/v2.1.274) ／ [v2.1.275](https://github.com/anthropics/claude-code/releases/tag/v2.1.275) ／ [v2.1.277](https://github.com/anthropics/claude-code/releases/tag/v2.1.277) — 読み込み・権限・同期・運用の更新（Anthropic 公式）
- [ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog) — Codex CLI 0.155.0のMCP user verificationとdaemon recovery（OpenAI 公式）
- [Claude Code v2.1.280](https://github.com/anthropics/claude-code/releases/tag/v2.1.280) ／ [v2.1.281](https://github.com/anthropics/claude-code/releases/tag/v2.1.281) ／ [v2.1.282](https://github.com/anthropics/claude-code/releases/tag/v2.1.282) — symlinkの着地点判定、URL-mode elicitation、managed ruleの優先（Anthropic 公式・2026-09-22〜24）
- [Local sandboxing in the GitHub Copilot app](https://github.blog/changelog/2026-09-23-local-sandboxing-in-the-github-copilot-app/) — project単位のlocal sandbox（GitHub 公式・2026-09-23、Public Preview）
- [Default enablement of Copilot features for Copilot Business and Enterprise](https://github.blog/changelog/2026-09-24-default-enablement-of-copilot-features-for-copilot-business-and-enterprise/) — 新機能の既定ポリシーと2026-10-22の適用開始（GitHub 公式）
- [Enterprise managed settings in-product validator](https://github.blog/changelog/2026-09-25-enterprise-managed-settings-in-product-validator/) — managed settings / team mappingsの検証（GitHub 公式・2026-09-25）
- [Agentic autofix now uses Copilot Memory](https://github.blog/changelog/2026-09-25-agentic-autofix-now-uses-copilot-memory/) — autofixによるmemoryの読み書き（GitHub 公式・2026-09-25、Public Preview）
- [Claude Code v2.1.283](https://github.com/anthropics/claude-code/releases/tag/v2.1.283) ／ [Choose a permission mode](https://code.claude.com/docs/en/permission-modes) ／ [Restrict model selection](https://code.claude.com/docs/en/model-config#restrict-model-selection) — auto modeの開始モード拡大、`availableModelsMatch` / `deniedModels`（Anthropic 公式・2026-09-25）
- [Copilot CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md) — 1.0.88でACP / AHP / `--server`のセッションにmanaged settingsを適用（GitHub 公式・2026-09-22）
- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) — Compliance APIのClaude in Chrome（2026-09-18、Beta）・Microsoft 365（2026-09-24）・Activity Feedの変更（Anthropic 公式）

### Skill が動く場所・MCP 仕様（本ページ 9・13 節）

- [Copilot code review: Agent skills and MCP now generally available](https://github.blog/changelog/2026-07-29-copilot-code-review-agent-skills-and-mcp-now-generally-available/) — レビューでの Skill / MCP 対応（公式）
- [Copilot code review: API support and new default effort level](https://github.blog/changelog/2026-10-02-copilot-code-review-api-support-and-new-default-effort-level/) — API からの review 依頼と `Default` の `Balanced` 化（公式・2026-10-02）
- [Copilot code review effort levels are generally available](https://github.blog/changelog/2026-08-07-copilot-code-review-effort-levels-are-generally-available/) — レビューの深さの選択（公式）
- [Auto-resolution and analysis updates in Copilot code review](https://github.blog/changelog/2026-09-11-auto-resolution-and-analysis-updates-in-copilot-code-review/) — comment の自動 resolve と shell tools による検証（公式）
- [GitHub MCP Server supports the next MCP specification](https://github.blog/changelog/2026-07-23-github-mcp-server-supports-the-next-mcp-specification/) — MCP 次期仕様への対応（公式）
- [GitHub Copilot in Visual Studio Code, July 2026 releases](https://github.blog/changelog/2026-07-30-github-copilot-in-visual-studio-code-july-2026-releases/) — VS Code の更新（公式）
- [GitHub Copilot in Visual Studio — July update](https://github.blog/changelog/2026-07-30-github-copilot-in-visual-studio-july-update/) — Visual Studio の更新（公式）
- [GitHub Copilot for JetBrains expands BYOK capabilities](https://github.blog/changelog/2026-07-14-github-copilot-for-jetbrains-expands-byok-capabilities/) — JetBrains の Plugin 管理と agent provider（公式）
- [Claude Code changelog](https://code.claude.com/docs/en/changelog) — Claude Code の更新（公式）
- [Codex changelog](https://learn.chatgpt.com/docs/changelog) — Codex の更新（公式）
- [Codex MCP server removal migration guide](https://learn.chatgpt.com/docs/mcp-server) — 廃止対象と app server の移行境界（公式）

### 仕様駆動開発（本ページ 14 節・詳細は [解説ページ](dev-methods/spec-driven.md)）

- [github/spec-kit](https://github.com/github/spec-kit) — リポジトリ本体（公式）
- [spec-driven.md](https://github.com/github/spec-kit/blob/main/spec-driven.md) — SDD 方法論の解説文書（公式）
- [OpenSpec Quickstart](https://openspec.dev/docs/quickstart) — change deltaからarchiveまで（プロジェクト公式）
- [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) — リポジトリ本体（Community・MIT）
- [BMad: Choose a Planning Path](https://docs.bmad-method.org/plan/choose-a-planning-path/) — work sizeに応じた計画経路（プロジェクト公式）
- [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) — リポジトリ本体（Community・MIT）
- [Kiro Feature Specs](https://kiro.dev/docs/specs/feature-specs/) — Requirements-First / Design-First（公式）
- [Kiro Bugfix Specs](https://kiro.dev/docs/specs/bugfix-specs/) — root causeとregression prevention（公式）
- [Kiro Quick Spec](https://kiro.dev/docs/specs/quick-spec/) — phase間のapprovalを省くsession mode（公式）
- [EARS: Easy Approach to Requirements Syntax](https://alistairmavin.com/ears/) — 提唱者による公式解説（一次情報）

### Skill / エージェントの評価（本ページ 15 節・詳細は [解説ページ](dev-methods/evals.md)）

- [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills) — 8 段階の評価手順（OpenAI 公式）
- [Evaluating Skills](https://www.langchain.com/blog/evaluating-skills) — Robert Xu、2026-03-05（LangChain 公式）
- [adewale/skill-eval-harness](https://github.com/adewale/skill-eval-harness) — 決定論的な採点を行う比較用ハーネス（Community・MIT）
- [Test plugins with evals](https://code.claude.com/docs/en/plugin-evals) — `claude plugin eval` の suite、baseline、grader、report（Anthropic 公式）
- [Prompt Audit（`prompt-audit.md`）](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) — 古いモデル向けの指示を点検する手順と、残すべき記述（Anthropic 公式）
- [SkillsBench](https://arxiv.org/abs/2602.12670) — arXiv:2602.12670、2026-02-13 投稿
- [Amazon Bedrock AgentCore Evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html) — 本番エージェントをon-demand / batch / onlineで評価するAWS固有の実装例（Official / GA）
- [AgentCore optimization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/optimization.html) — traceからrecommendation、offline評価、A/B testへ進むAWS固有の改善ループ（Official）
- [AgentCore optimization GA announcement](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-new-optimization-capabilities/) — recommendation、batch evaluation、A/B testはGA、failure / intent / trajectory insightsはPreview（AWS公式・2026-06-17）
- [Evaluate skill-equipped agents with Strands Evals and Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/evaluate-skill-equipped-agents-with-strands-evals-and-amazon-bedrock-agentcore/) — Skill選択と手順遵守を分ける評価（AWS公式・2026-09-22）

---

> 本ページの内容は冒頭の**最終更新**日時点の情報です。Skillの名称、導入方法、提供地域は変わる可能性があるため、導入時は各公式リンクを確認してください。
