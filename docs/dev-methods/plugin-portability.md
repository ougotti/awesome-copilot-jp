# プラグインの可搬性 — インストール前に `plugin.json` を見る

> **対象ツール**: ツール横断（GitHub Copilot・Claude Code・Codex・Cursor・Kiro ほか） ｜ **実行環境**: IDE / CLI / Chat UI ｜ **対象読者**: エンジニア・組織の導入担当 ｜ **最終更新**: 2026-12-19

> 「マルチエージェント対応」と書かれた Plugin が、実際に他のエージェントへ持っていけるとは限りません。ベンダー中立のオープン標準 **Agent Plugins** を対象にしているかは、まずルートの `plugin.json` を見ます。このページでは、標準の版と、実際に持ち運べる構成要素を確認します。1.0.0 の経緯は [Skills 最新動向 8 節](../trends.md#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準)、Copilot での操作手順は [GitHub Copilot Plugins](../copilot/plugins.md) を参照してください。

自作 Skill を配布するための構成例と Codex の登録・導入・更新手順は [Skill の公開・共有](skill-publishing.md)を参照してください。

---

## なぜ気にするのか

Plugin を入れる場面で、可搬性が問題になるのは次の 2 つのときです。

| 状況 | 可搬でないと起きること |
|------|----------------------|
| **エージェントを乗り換える** | Copilot から Cursor へ、Claude Code から Codex へ移るときに、Plugin の中身を書き直すことになる |
| **複数のエージェントを併用する** | 同じチーム標準を、エージェントごとに別々のリポジトリで維持することになる |

逆に、**1 つのエージェントを使い続けるなら可搬性は要りません**。ツール独自形式のほうが機能は多く、既存の Plugin をそのまま使い続ける分に移行は不要です。判定する意味があるのは、乗り換えや併用を検討している場合に限られます。

## `$schema` が切り替えスイッチ

Agent Plugins では、`plugin.json` の `$schema` フィールドが**必須**です。値には対象バージョンの正式な識別子を指定します（以下は 1.0.0 の例）。

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "my-skill-pack"
}
```

一方 GitHub Copilot の実装では `$schema` は**任意**で、書かなければ従来どおり Copilot 独自形式として動きます。つまり **`$schema` を書くことが可搬形式へのオプトイン**にあたります。Claude Code の `.claude-plugin/plugin.json` も同様に、標準とは別系統の独自形式です。

**`$schema` を書くと機能が増えるのではなく、制約を受け入れる代わりに可搬になります。** 次節の制約を飲めるかどうかが、オプトインするかの判断になります。

## 可搬形式が課す 3 つの制約

### 1. 構成要素と配置場所は仕様の版で決まる

標準の構成要素は配置場所が固定です。`plugin.json` で場所を上書きすることはできません。

| 構成要素・付属素材 | 固定の配置場所 |
|---------|---------------|
| Skills | `skills/` **直下**の各サブディレクトリの `SKILL.md` |
| MCP サーバー | プラグインルートの `mcp.json` |
| 可搬フック（1.1.0 で追加） | プラグインルートの `hooks.json` |
| 可搬アイコン（1.1.0 で追加、任意） | `assets/icon.png` など、ルートの `assets/` 直下。表示はクライアント次第。 |

`skills/` の直下より深い階層は探索されません。MCP 設定を `plugin.json` へ直接書くことも、`.mcp.json` のような別パスから標準機能として読ませることもできません。1.0.0 は Skills と MCP のみ、1.1.0 は可搬フックも対象です。Agents・Commands・LSP は可搬な構成要素ではありません。

アイコンを表示するクライアントでは PNG に対応するため、同梱するなら `assets/icon.png` を用意します。SVG など他の形式はクライアントの対応次第です。[仕様 §4.3](https://agent-plugins.org/specification)

### 2. マニフェストのフィールドにも版がある

1.0.0 の最上位フィールドは `$schema` / `name` / `version` / `description` / `author` / `homepage` / `repository` / `license` / `keywords` / `extensions` の 10 個です。1.1.0 は `displayName`、`privacyPolicyUrl`、`termsOfServiceUrl` を追加しました。**必須はどちらも `$schema` と `name` の 2 つ**です。

`skills` や `mcpServers` のような構成要素を指すフィールドは**仕様に存在しません**。未知の最上位フィールドを書いた場合、クライアントはそれを報告したうえで無視し、読み込み自体は続行します（致命的エラーにはなりません）。一方、既定フィールドの型違反など、それ以外のスキーマ違反はプラグイン全体の拒否につながります。

### 3. マニフェストの場所も固定

クライアントは**プラグインルートの `plugin.json`** を見ます。仕様は「可搬なマニフェストはプラグインごとに 1 つだけ」と定め、他のファイルがこれを置き換えたり補ったりすることを認めていません。

したがって `.claude-plugin/plugin.json` や `.github/plugin/plugin.json` **しか**持たないパッケージは、ルートに `plugin.json` がない時点で可搬形式のプラグインとして読み込まれません。

## 標準が用意した逃げ道

制約の外にあるものを捨てる必要はありません。仕様は、クライアント固有のものを置く場所を 2 つ定めています。**どちらも逆ドメイン名の名前空間**を使います。

| 置きたいもの | 置き場所 | 例 |
|---|---|---|
| クライアント固有の**設定値** | `plugin.json` の `extensions` フィールド配下 | `"extensions": { "com.anthropic.claude-code": { … } }` |
| クライアント固有の**ファイル** | 同名の最上位ディレクトリ | `com.github.copilot/` |

> **名前の似た別物に注意**: ChatGPT の **Plugin Extensions**（サイドバー・会話横のパネル・ファイルビューアなどの UI の入口）は、この `extensions` フィールドとは別の機能です。MCP App の tool の `_meta` で宣言する ChatGPT 固有の拡張で、他のホストへ持ち出せる保証はありません（[MCP Apps](mcp-apps.md#chatgpt-固有の拡張--plugin-extensions)）。

クライアントは、自分が実装していない名前空間の中身を**検証せずに無視**します。つまり Copilot 向けの Hooks を `extensions` に書き足しても、Cursor 側でエラーにはなりません。**可搬な部分だけが各クライアントで読まれる**、というのが標準の設計です。

## 判定手順

インストールしようとしている Plugin のリポジトリで、上から順に確認します。

| # | 見るもの | 可搬形式なら | 独自形式なら |
|---|---------|-------------|-------------|
| 1 | `plugin.json` の**場所** | プラグインルート直下にある | `.claude-plugin/` や `.github/plugin/` の下にしかない |
| 2 | `$schema` フィールド | 対象版の正式な識別子（例: `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json`） | ない、または標準とは別の値 |
| 3 | 最上位フィールド | 宣言した版のスキーマに従っている | `skills` / `mcpServers` など構成要素の場所を指定する |
| 4 | MCP 設定のパス | ルートの `mcp.json` | `.mcp.json` や `.github/mcp.json` |
| 5 | フックの設定 | 1.1.0 のルート `hooks.json` がフック用スキーマに従っている | `plugin.json` の `hooks` やクライアント固有の定義で指定する |

**1 と 2 で決まり、3 〜 5 は裏づけ**です。1 か 2 のどちらかを満たさない時点で、そのパッケージは可搬形式ではありません。

> README の「Claude Code and GitHub Copilot 向け」「マルチエージェント対応」といった記述は、**この判定の代わりになりません**。複数エージェント向けに配っていても、実装は各エージェント独自形式の並置であることがあります（次節）。

## 実物で見る

いずれもクラウドベンダー公式のプラグイン集で、複数のエージェント向けに配っていますが、可搬性の結果は割れます（確認日: 2026-09-18）。

| | [aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws) の `aws-core` | [google/skills](https://github.com/google/skills/tree/main/plugins/cloud/google-cloud-developer) の `google-cloud-developer` | [microsoft/azure-skills](https://github.com/microsoft/azure-skills) の `azure` | [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) の `power-pages` |
|---|---|---|---|---|
| 提供元 | `Official`（Amazon Web Services） | `Official`（Google） | `Official`（Microsoft） | `Official`（Microsoft） |
| 状態 | `GA` | `—`（公式発表に GA / Preview の明記なし） | プラグインごとに確認 | プラグインごとに確認 |
| `plugin.json` の場所 | プラグインルート直下 | プラグインルート直下 | `.claude-plugin/` の下のみ | `.claude-plugin/` の下のみ |
| `$schema` | **あり**（1.0.0 の正式な識別子） | **あり**（1.0.0 の正式な識別子） | **なし** | **なし** |
| 最上位フィールド | 10 個の範囲に収まっている | 10 個の範囲に収まっている | `skills` / `mcpServers` / `hooks` で場所を指定 | 10 個の範囲だが `$schema` を欠く |
| MCP 設定 | `mcp.json`（ルート） | `mcp.json`（ルート、Developer Knowledge MCP） | `.mcp.json`（`mcpServers` で指定） | `.mcp.json` |
| クライアント固有の対応 | `extensions` と `.claude-plugin/` / `.codex-plugin/` / `.cursor-plugin/` | `.claude-plugin/` / `.codex-plugin/` 等を標準マニフェストと併置 | `hooks` フィールドで `hooks/claude-hooks.json` を指す | `hooks/` にそのまま |
| 判定 | **可搬形式** | **可搬形式** | 可搬形式ではない | 可搬形式ではない |

`aws-core` は、逃げ道の使い方の実例になっています。Claude Code 固有の Hooks を捨てるのでも、標準の外側に置くのでもなく、`extensions` の逆ドメイン名の下へ寄せることで、**マニフェスト本体は 10 フィールドの範囲に収めたまま**です。あわせて `.claude-plugin/` / `.codex-plugin/` / `.cursor-plugin/` の互換シムも併置しており、標準に未対応のクライアントからも読める形にしています。

`google-cloud-developer` も、ルートの `plugin.json` と `mcp.json` を Agent Plugins 1.0.0 に合わせた可搬形式です。Skillsに加えて、公式ドキュメントを検索する **Developer Knowledge MCP** の設定を束ねています。一方、`.codex-plugin/plugin.json` と `.claude-plugin/plugin.json` は各クライアント向けのメタデータです。これらを併置していても、可搬性を判定する入口はあくまで**ルートの標準マニフェスト**です。

Microsoft の 2 つは、README に Claude Code と GitHub Copilot の両方が挙がっていても、パッケージとしては Claude Code 独自形式です。とくに `azure` の `skills` / `mcpServers` / `hooks` は、**仕様が「構成要素を指すフィールドは存在しない」と定めているもの**にあたります（判定手順の 3）。

**これは欠陥ではなく選択です** — 1.1.0 でも、既存の独自フックが自動変換されたり、custom agent が標準で配布できたりするわけではありません。読者にとって重要なのは優劣ではなく、**「両対応」と書いてあっても可搬とは限らない**という事実のほうです。

> [google/skills](https://github.com/google/skills) には、従来どおり `skills/` 配下で `SKILL.md` を直接配る入口と、`plugins/` 配下で SkillsとMCPを束ねる入口の**両方**があります。前者のSkill単体にはこの判定表を使いません。後者は各プラグインのルート `plugin.json` を個別に確認します。

## 可搬にしても解決しないこと

**可搬形式にしても、安全性が標準側で担保されるわけではありません。** Agent Plugins 1.0.0 は、信頼モデル・権限・サンドボックス・出自の検証（暗号署名）・シークレットの扱い・組織ポリシー・監査ログを、いずれも明示的に将来版へ先送りしています。

仕様が定めるパスの封じ込め規則（パッケージ内のパスはプラグインルート外へ解決してはならない）も、**プラグインが起動したプロセスをサンドボックス化するものではない**と仕様自身が明示しています。

`$schema` があることは「持ち出せる」ことの根拠であって、「入れてよい」ことの根拠ではありません。

### 配布形式と「いま有効な拡張」を分ける

Plugin が可搬でも、実行時の拡張セットまで端末間で同じになるとは限りません。Claude Code 2.1.275 以降は、claude.ai アカウントで有効にした Skills / Plugins もサインイン済みターミナルへ同期されます（`syncClaudeAiSkills: false` / `syncClaudeAiPlugins: false` で opt-out）。したがって、実効構成は次の層を分けて棚卸しします。

| 層 | 確認するもの |
|----|-------------|
| 配布物 | 標準 `plugin.json`、Skills、`mcp.json`、クライアント固有拡張 |
| 端末 / リポジトリ | ローカルに導入した Skill / Plugin、固定したバージョン |
| アカウント | クラウド側で有効化され、端末へ同期された Skill / Plugin |
| 組織 | managed settings、許可された Marketplace / MCP、強制ポリシー |

また、Claude Code の Plugin install / update で外部コマンドの承認が必要な場合、2.1.271 以降の `--accept-command <sha256>` は `--json` で表示した**そのコマンドだけ**を受け入れます。可搬性とは別の、インストール時の supply-chain 境界として扱います。

### instruction ファイルは別のエージェントにも読まれる

Copilot CLI 1.0.89（2026-09-28）は、**Claude Code の `.claude/rules` のルールファイルを custom instructions として読む**ようになりました。可搬性の観点では便利ですが、Claude Code 向けに書いたルール（Claude Code 固有のツール名やコマンドを前提にしたものなど）が、**意図せず Copilot CLI にも効く**ことになります。リポジトリに置いた instruction ファイルは、どのエージェントが読むのかを確認し、エージェント固有の内容は分けて書きます。逆に、Claude Code 2.1.288 では path を限定した `.claude/rules` が Write / Edit 時にも読まれるよう修正されており、同じファイルでもエージェントや版によって**読まれるタイミング**が違います。**→ [GitHub Copilot ガイド](../copilot/README.md#copilot-cli-10891091--instruction-の互換mcp-認証sandbox)**

### tool 一覧の固定と構成の検証はクライアントごとに違う

Agent Plugins 1.0.0 が標準化しているのは、Plugin に**何を同梱するか**（Skills と MCP 設定）までです。同梱した MCP server から**実行時にどの tool 一覧を取得して使うか**、読み込めない設定をどう検出するかは、各クライアントの実装に残ります。2026-09 下旬の Anthropic の更新が、その具体例です。

| 変更 | 可搬な部分 | クライアント固有の部分 |
|------|-----------|----------------------|
| Claude Platform inline tools（2026-09-22、Beta）と `mcp_tool_listing` | MCP server と tool の定義そのもの | `inline-tools-2026-09-15` / `mcp-client-2026-09-15` beta header、response の `mcp_tool_listing` を次の request に返して tool 一覧を固定する手順 |
| `claude plugin validate` の MCP 検査（Claude Code 2.1.281） | Plugin に含めた MCP 設定 | load 時に黙って捨てられる `.mcp.json` entry、未宣言の `${user_config.*}`、insecure URL を報告する検査 |

同じ Plugin を別のクライアントへ持ち込んでも、tool 一覧を固定する手段や、設定を事前に検証する手段は同じではありません。**可搬形式で配ることと、実行時の tool 一覧を再現できることは別**です。クライアントごとに、固定・検証の手段と記録の残し方を確認してください。Claude 側の手順は [Claude Code のカスタマイズ機能](../claude-code/basics.md#2026-09-の-mcp-関連の変更) にまとめています。

**→ 導入前に何を確認するか、組織でどう絞り込むかは [Skill / Plugin のセキュリティ](skill-security.md) を参照**

---

### ChatGPT の Plugin access を role ごとに決める

**提供元: Official / 状態: GA（2026-10-08）**。RBAC を有効にした ChatGPT Enterprise / Edu では、workspace owner / admin が Plugin access の既定を `Available` / `Install` / `Disabled` に設定できます。custom role では個別の値、または workspace の既定を継承する `Default` を選びます。

Admin console で ChatGPT workspace → Plugins → 対象 Plugin を開き、Plugin access と対応する required-app permission を一緒に確認・保存します。ただし、**app action setting・操作の承認・provider authorization は引き続き別に適用**されます。Plugin を導入できることと、その Plugin が外部データを変更できることは同じではありません。

Copilot CLI でも、1.0.94 の discovery 前の MCP enable / disable、1.0.95 の managed plugin setup 再試行の変更があります。配布形式だけで動作を判断せず、client の policy 適用・有効な server・認証を確認してください。出典: [OpenAI release notes（Manage plugin access by role）](https://openai.com/products/release-notes/)、[Copilot CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md)（2026-10-13 確認。管理画面の実操作は未検証）。

### Copilot CLI 1.0.96〜1.0.97 — Plugin の読み込みと再開時の hook

2026-10-12〜13 の Copilot CLI の更新には、「Plugin を入れたのに、中身の一部が効いていない」ことにつながる不具合の修正が含まれます。古い版で Plugin の動作を確かめた結果を、新しい版にそのまま当てはめないでください。

| 版 | 修正・変更 | 確認すること |
|---|---|---|
| 1.0.97 | `--plugin-dir` で読み込んだ Plugin の Skill と custom agent が、autocomplete と呼び出しに出てこなかった問題を修正 | 開発中の Plugin を `--plugin-dir` で試す場合は 1.0.97 以降で確認する |
| 1.0.97 | `--resume` で plugin の hook を誤った一覧から組み立てていた問題を修正。repository-local marketplace の hook は再開後も動き、無効にした plugin の hook は戻らない | 再開の前後で、動く hook が変わらないか |
| 1.0.97 | remote の marketplace と plugin の取得は、HTTPS 認証に失敗すると、sign-in 済みの GitHub token で 1 回だけ再試行する | private な marketplace に、どの token で接続しているか |
| 1.0.97 | custom agent が 100 件を超える、または深い階層にある場合も、すべて見つけるよう修正 | agent の数が多い repository で一覧を確認する |
| 1.0.97 | MCP の tool 一覧が並行して更新され catalog が変わった場合、cache した tool 呼び出しが定義を確認し直す | tool の定義が変わる MCP server では、呼び出し時の定義を記録する |
| 1.0.97 | custom agent の frontmatter に hook を書ける（agent-scoped hooks、CLI 限定） | Plugin で配る custom agent に hook を書いても、**他のクライアントでは動かない**。可搬な部分（Skills と MCP）とは分けて扱う |

出典: [Copilot CLI v1.0.97](https://github.com/github/copilot-cli/releases/tag/v1.0.97)、[Hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference)（2026-10-14 確認。実機での再現は未検証）。

### Claude Code 2.1.302 — MCP の省略可能な field と Plugin の設定書き込み

**提供元: Official / 状態: GA**。Claude Code 2.1.302（2026-10-16 UTC）にも、「同じ Plugin・MCP server なのに、client の版や端末の git 設定で動き方が変わる」不具合の修正が含まれます。

| 修正 | 可搬性の観点 |
|---|---|
| MCP protocol `2026-07-28` を negotiate した server が `resultType`・`ttlMs`・`cacheScope` を省略すると、tool が出ない・すべての呼び出しが失敗した | 省略した server を誤りとして直す必要はなく、client 側の修正。同梱する MCP server を 2026-07-28 へ移行した Plugin は、利用者の client の版を確認する |
| `claude plugin` などの subcommand が、設定の書き込みの完了前に終了し、変更が失われる・`.tmp` が残ることがあった | スクリプトで導入・設定を自動化している場合、導入後の設定が実際に保存されたかを確認する |
| git の既定の ref format が reftable のとき、marketplace が毎回 clone され、git plugin の version が unknown と表示された | 配布側ではなく利用者の git 設定に依存する差。version で導入状況を棚卸ししている組織は、unknown の行を再確認する |
| PowerShell tool が Plugin の `bin/` のコマンドを見つけられなかった | Windows の利用者がいる Plugin で、同梱コマンドの呼び出しを確認する |

出典: [Claude Code 2.1.302](https://github.com/anthropics/claude-code/releases/tag/v2.1.302)（2026-10-17 確認、実機での再現は未検証）。ほかの修正は [Claude Code のカスタマイズ機能](../claude-code/basics.md#21302--無人実行の開始モードと-subagent-の実行方式)へ。

## 配布元と強制設定を引き継ぐ前に

2026-11-07 確認。[Codex 0.165](https://github.com/openai/codex/releases/tag/rust-v0.165.0)（Official / GA）は許可 pattern に合う Marketplace URL と Git の接続 host が異なる gap を修正しました。[Copilot Plugin controls](https://github.blog/changelog/2026-10-28-repository-plugin-defaults-and-enterprise-plugin-controls-generally-available/)（Official / GA）では repository の推奨既定と enterprise の強制を分けます。client 移行後に承認済み source と required / blocked Plugin の適用を確認します。詳細は [Copilot Plugins](../copilot/plugins.md)へ集約しています。実機試験は未実施です。

## refresh 時の override と診断情報

2026-11-07 確認、実機試験は未実施です。[Codex の MCP config refresh](https://github.com/openai/codex/pull/57974) は session `plugins` を省略・指定・空 map で保持・置換・解除します。他の override や user settings の保持と、managed policy の強制を分けます。[bundle URL の除外](https://github.com/openai/codex/pull/58165)は署名 token を含み得る URL を debug / error に残さず host などの診断情報を残す修正です（0.167 収録、Official / GA）。一般的な全ログの秘密情報除去の保証ではありません。

導入・更新後は tools / hooks の revoke・復元、有効な設定元、診断出力を確認します。Copilot CLI の [統合 `/settings`](../copilot/plugins.md)でも、設定画面が一つであることと policy の優先順位を分けます。

## 関連ドキュメント

- [Skills 最新動向 8 節](../trends.md#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準) — 標準の成り立ち・ガバナンス・各ツールの対応状況
- [GitHub Copilot Plugins](../copilot/plugins.md) — Copilot 独自形式の構成要素と、`copilot plugin` コマンド・Marketplace・`enabledPlugins` の操作手順
- [Claude Code のカスタマイズ機能](../claude-code/basics.md#agent-plugins-100-との関係) — Claude Code 側の状況と、`SKILL.md` 単位で共有するという代替案
- [Skill / Plugin のセキュリティ](skill-security.md) — 標準が定義していない権限・承認・サンドボックスをどう埋めるか
- [コーディングエージェントの選び方](coding-agents.md#乗り換えるときに見る軸) — 乗り換えを検討するときの、可搬性以外の軸

## 参考リンク

- [Agent Plugins Specification 1.1.0](https://agent-plugins.org/specification) — 2026-12-16 公開（Published）。可搬フックと版ごとのマニフェストを規定
- [Agent Plugins Specification 1.0.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md) — 仕様本文。マニフェスト・固定配置・クライアント拡張の規定（公式）
- [agentplugins/agent-plugins-spec](https://github.com/agentplugins/agent-plugins-spec) — 仕様リポジトリ（公式）
- [Future Considerations](https://github.com/agentplugins/agent-plugins-spec/blob/main/FUTURE_CONSIDERATIONS.md) — v1.0.0 が扱わない領域（公式）
- [Agent Skills specification](https://agentskills.io/specification) — `SKILL.md` 形式の仕様（公式）
- [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) — Copilot 独自形式のマニフェスト項目（公式）
- [aws/agent-toolkit-for-aws](https://github.com/aws/agent-toolkit-for-aws) — 可搬形式の実例（公式・Apache-2.0）
- [microsoft/azure-skills](https://github.com/microsoft/azure-skills) ／ [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills) — 独自形式の実例（公式・MIT）
- [Google Cloud Developer Plugin](https://github.com/google/skills/tree/main/plugins/cloud/google-cloud-developer) ／ [Google Cloud公式発表](https://cloud.google.com/blog/topics/developers-practitioners/introducing-the-google-cloud-developer-plugin-for-ai-coding-agents) — Skill単体と可搬Pluginを同じリポジトリで配る例（公式・Apache-2.0）
- [Claude Code v2.1.271](https://github.com/anthropics/claude-code/releases/tag/v2.1.271) ／ [v2.1.275](https://github.com/anthropics/claude-code/releases/tag/v2.1.275) — Plugin コマンドのハッシュ承認と、アカウント Skills / Plugins の端末同期（公式）
- [Claude Code v2.1.281](https://github.com/anthropics/claude-code/releases/tag/v2.1.281) — `claude plugin validate` の MCP 設定検査（公式・2026-09-23）
- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) — inline tools と `mcp_tool_listing` による tool 一覧の固定（公式・2026-09-22、Beta）
