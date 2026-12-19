# GitHub Copilot Plugins

> **対象ツール**: GitHub Copilot（Copilot アプリ / CLI / VS Code） ｜ **実行環境**: Chat UI（Copilot アプリ）／ CLI（ターミナル）／ IDE（VS Code） ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-12-19

Plugin は、Custom Agents・Skills・Hooks・MCP サーバー設定・LSP サーバー設定を **1 つの配布単位** にまとめる仕組みです。Skill を 1 個ずつ配る代わりに、チームやプロジェクトに必要な拡張一式をまとめて配布・更新できます。

> **提供状況**: Copilot CLI・VS Code・Copilot SDK・Copilot アプリで一般提供です（全 Copilot プラン）。名称・コマンドは変わる可能性があるため、導入時は末尾の公式リンクを確認してください。

---

## 2 つの形式：可搬形式とツール独自形式

2026-08-06 に **Agent Plugins 1.0.0** というベンダー中立のオープン標準が公開され、Plugin には**形式が 2 つある**状態になりました。**プラグインルート直下の `plugin.json` に正式な `$schema` を書けば可搬形式（Agent Plugins）**、書かなければ従来の **Copilot 独自形式**（公式の表記は legacy plugins）です。

**場所も条件です。** 標準が見るのは**ルート直下の `plugin.json` だけ**で、Copilot ではこれが他の場所のマニフェストより優先されます。`.plugin/plugin.json` などに置いた場合は、`$schema` を書いても可搬にはなりません。

Copilot CLI が認識する `$schema` は 1.0.0 と 1.1.0 です。[Agent Plugins 1.1.0](https://agent-plugins.org/specification) は 2026-12-16 に正式公開され、[Copilot CLI 1.0.128](https://github.com/github/copilot-cli/releases/tag/v1.0.128) が可搬フックを含む 1.1 に対応しました。**対応していない版を書くとエラーになり、従来形式として読み直してはくれません。**

| | 可搬形式（Agent Plugins） | Copilot 独自形式（legacy） |
|--|-------------------------|---------------------------|
| Skills | `skills/<名前>/SKILL.md`（固定） | 既定は `skills/`。マニフェストで場所を変えられる |
| MCP | ルートの `mcp.json`（`plugin.json` と同じ版の `$schema` が必要） | `.mcp.json` など。マニフェストで変えられる |
| 可搬フック（1.1.0） | ルートの `hooks.json` | 標準の可搬フックではない |
| 可搬アイコン（1.1.0・任意） | `assets/icon.png` など。表示するかはクライアント次第 | Agent Plugins の配置規則は適用されない |
| Copilot 固有の Agents / Commands / Hooks / LSP / rules / extensions | **`com.github.copilot/` の下**に置けば使える（他のツールでは読み込まれない） | ルート直下など。マニフェストで変えられる |
| 配置場所の上書き | できない | できる |

持ち出せる標準の構成要素は、1.0.0 では Skills と MCP、1.1.0 では可搬フックも含みます。1.1.0 では任意のアイコンも同梱できますが、仕様が Copilot での表示を保証するわけではありません。移行先クライアントが宣言した版と必要なイベントに対応しているか確認してください。Copilot 固有の要素を併用する方法は[プラグインの可搬性](../dev-methods/plugin-portability.md#標準が用意した逃げ道)を参照してください。既存の Plugin を一律に移行する必要はありません。

| 判断 | 選ぶ形式 |
|------|---------|
| 新しく作る。配置場所を変える必要がない | 可搬形式（**ルート直下の** `plugin.json` に `$schema` を書く。Copilot 固有の要素は `com.github.copilot/` へ） |
| 既存の Plugin で、配置場所の上書きを使っている | Copilot 独自形式のまま（`$schema` を書かない） |
| Cursor・ChatGPT・Kiro などへ持ち出したい | 可搬形式。持ち出し先で `com.github.copilot/` の中身は使われない点に注意 |

**→ 可搬形式が課す制約・逃げ道（`extensions` と逆ドメイン名の名前空間）・インストール前に可搬かを判定する手順は [プラグインの可搬性](../dev-methods/plugin-portability.md)、標準の成り立ちとガバナンス・各ツールの対応状況は [Skills 最新動向 8 節](../trends.md#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準) を参照**

以降の構成・コマンド・Marketplace の説明は、**Copilot 独自形式**を前提にしています。

---

## Skill 単体と Plugin の使い分け

| 観点 | Skill 単体 | Plugin |
|------|-----------|--------|
| 配布単位 | `SKILL.md` を含む 1 ディレクトリ | `plugin.json` でまとめた複数の拡張 |
| 含められる要素 | 手順とその付随リソース | Agents / Skills / Commands / Hooks / MCP / LSP |
| 導入方法 | `gh skill install`、`npx skills add`、手動配置 | `copilot plugin install`、`enabledPlugins` |
| 向いている場面 | 1 つの作業手順を共有したい | チーム標準の拡張一式を配りたい |
| 更新の追跡 | Skill 単位（tree SHA・pin） | Plugin 単位（Marketplace のバージョン） |

> 単独の手順だけを配るなら Skill、外部連携（MCP）やイベント自動化（Hooks）まで含めて標準化するなら Plugin が適します。

---

## Plugin の構成（Copilot 独自形式）

以下は **`$schema` を書かない場合**の構成です。可搬形式では配置場所が固定になり、Copilot 固有の要素は `com.github.copilot/` の下に置きます（[2 つの形式](#2-つの形式可搬形式とツール独自形式)を参照）。

Plugin の必須要素は `plugin.json` マニフェストの `name` フィールドだけです。従来形式のマニフェストは `.plugin/plugin.json`、`plugin.json`、`.github/plugin/plugin.json`、`.claude-plugin/plugin.json` の**順に**探されます。以下の要素は、必要なものだけを含められます。

| 要素 | 配置場所 | 役割 |
|------|---------|------|
| マニフェスト | `plugin.json`（必須。`name` 以外は任意項目） | Plugin 名、説明、バージョン等のメタデータ |
| Custom Agents | `agents/*.agent.md` | 専門家ペルソナの定義 |
| Skills | `skills/<スキル名>/SKILL.md` | 関連リソース同梱の作業手順 |
| Commands | `commands/` 配下 | スラッシュコマンドの定義 |
| Hooks | ルートまたは `hooks/` の `hooks.json` | エージェントの動作に介入するイベントハンドラー |
| MCP サーバー設定 | ルートの `.mcp.json` または `.github/mcp.json` | 外部サービス連携（Model Context Protocol） |
| LSP サーバー設定 | ルートまたは `.github/` の `lsp.json` | 言語サーバー連携（Language Server Protocol） |

> 各要素の配置場所は `plugin.json` の `agents` / `skills` / `commands` / `hooks` / `extensions` / `mcpServers` / `lspServers` フィールドで上書きできます。詳細なフィールド定義は [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) を参照してください。
>
> これらの上書きフィールドは **Copilot 独自形式だけ**のものです。可搬形式では配置場所を上書きできず、MCP 設定を `plugin.json` へ直接書くこともできません（ルートの `mcp.json` に書く）。

```text
my-plugin/
  plugin.json            # 必須
  agents/
    db-reviewer.agent.md
  skills/
    migration-check/
      SKILL.md
  hooks.json
  .mcp.json
  lsp.json
```

---

## Marketplace

Marketplace は、Plugin の一覧を持つ **Git リポジトリ** です。リポジトリに `marketplace.json` を置くと、Copilot CLI がそのリポジトリを Marketplace として認識します。GitHub.com のほか、他の Git ホスティングサービスやローカル／共有ファイルシステムにも置けます。

既定で登録される Marketplace は、**公式ドキュメントの間で記載が分かれています**（2026-10-16 確認）。

| Marketplace | 内容 | 既定か |
|-------------|------|--------|
| `awesome-copilot` | [github/awesome-copilot](https://github.com/github/awesome-copilot) — カスタマイズ公式リポジトリの Plugin 群 | 既定。runtime に同梱され、削除できない |
| `copilot-plugins` | [github/copilot-plugins](https://github.com/github/copilot-plugins) — GitHub 公式の Plugin コレクション | [CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) は「**既定ではない通常の Marketplace になった**」と記載し、`copilot plugin marketplace add github/copilot-plugins` で登録するよう案内。[概念ページ](https://docs.github.com/en/copilot/concepts/agents/about-plugins)は引き続き既定の 1 つとして記載 |

手元の CLI で `copilot plugin marketplace list` を実行し、`copilot-plugins` が登録されているかを確認してください。`enabledPlugins` で `NAME@copilot-plugins` を指定している場合は、`extraKnownMarketplaces` にも `github/copilot-plugins` を書いておくと、登録の有無に左右されません。また、managed settings の `strictKnownMarketplaces` を**空の allowlist** にすると、組み込みの Marketplace も隠され、使えなくなります（CLI 1.0.87）。

---

## 導入手順

### 1. Marketplace を確認する

```powershell
copilot plugin marketplace list
copilot plugin marketplace browse awesome-copilot
```

### 2. Plugin をインストールする

```powershell
copilot plugin install database-data-management@awesome-copilot
copilot plugin list
```

`install` には、`NAME@MARKETPLACE` のほか、`OWNER/REPO`、`OWNER/REPO:PATH/TO/PLUGIN`（リポジトリ内のサブフォルダ）、Git URL、ローカルパスも指定できます。`list`・`marketplace list`・`marketplace browse` は `--json` で機械可読な出力にできます。`--config-dir` は deprecated で、設定の場所は環境変数 `COPILOT_HOME` で変えます。

Copilot CLI のセッション中は、スラッシュコマンドでも実行できます。`/plugin` の一覧は、upstream に新しい版がある Plugin と Marketplace に印を付け、Update を選べます（1.0.81）。

```text
/plugin install database-data-management@awesome-copilot
```

### 3. 更新・有効/無効・削除する

```powershell
copilot plugin update database-data-management   # 個別に更新
copilot plugin update --all                       # まとめて更新
copilot plugin disable database-data-management   # 無効化（アンインストールせず一時停止）
copilot plugin enable database-data-management    # 再度有効化
copilot plugin uninstall database-data-management
```

> **自動更新する**（2026-08-26 提供開始）: Enterprise の `managed-settings.json` で、`extraKnownMarketplaces` の marketplace ごとに `autoUpdate: true` を指定すると、その marketplace 由来の Plugin が自動更新されます。個人の user settings でも同じ指定ができますが、**repository の設定に書いた `autoUpdate` は受け付けられても無視されます**。**自動更新の対象でも、実効的な `strictKnownMarketplaces` の allowlist で許可されている必要があります。** Copilot Business / Copilot Enterprise で GA、対応する面は Copilot アプリ・Copilot CLI・VS Code です。
>
> 自動更新と[コミット SHA での固定](#インストール先とバージョン固定)は目的が違います。**組織が管理する marketplace を継続的に最新へ保つなら自動更新**、**再現性を優先して意図しない変更を防ぐなら SHA 固定**です。同じ marketplace に両方を求めることはできないため、どちらを優先するかを先に決めてください。

### 4. 独自の Marketplace を登録する

```powershell
copilot plugin marketplace add OWNER/REPO
copilot plugin marketplace update MARKETPLACE-NAME   # カタログを再取得（alias: refresh）
copilot plugin marketplace remove MARKETPLACE-NAME
```

> **注意**: 追加時は Marketplace リポジトリの `OWNER/REPO`（ローカルパスや Git URL も可）を、更新・削除時は登録済み一覧に表示される **Marketplace 名**（`marketplace.json` の `name` フィールドの値）を指定します。Plugin がインストール済みの Marketplace は、`--force` を付けない限り削除されません（`--force` を付けると、その Marketplace 由来の Plugin も削除されます）。組み込みの `awesome-copilot` は削除できません。
>
> Marketplace のマニフェストは `marketplace.json`、`.plugin/marketplace.json`、`.github/plugin/marketplace.json`、`.claude-plugin/marketplace.json` の順に探されます。

### インストール先とバージョン固定

Copilot CLI は Plugin を `~/.copilot/installed-plugins/<marketplace>/<plugin-name>/` に保存します。Marketplace を経由せず Git URL やローカルパスから直接インストールした Plugin は `~/.copilot/installed-plugins/_direct/<source-id>/` に入ります。インストールは **開発者ごと・マシンごと** です。

Marketplace の `marketplace.json` では、各 Plugin の `source` に GitHub リポジトリ（`github`）や Git URL（`url`）を指定でき、`ref`（タグ・ブランチ）に加えて、または代わりに **40 文字のフル commit SHA** を `sha` フィールドで指定すると、force-push やタグ・ブランチの移動に影響されない再現可能なインストールに固定できます。

Marketplace の情報は `~/.cache/copilot/marketplaces/`（Linux）または `~/Library/Caches/copilot/marketplaces/`（macOS）にキャッシュされ、`COPILOT_CACHE_HOME` で場所を変えられます。可搬形式の Plugin の MCP server が書き込める永続ディレクトリは `${PLUGIN_DATA}` で参照します（別名 `${COPILOT_PLUGIN_DATA}`・`${CLAUDE_PLUGIN_DATA}`）。

---

## enabledPlugins による標準化

コマンドで 1 つずつ入れる（命令的）方法のほかに、設定ファイルへ書いて宣言的に有効化する方法があります。

| 設定ファイル | 適用範囲 | 用途 |
|-------------|---------|------|
| `~/.copilot/settings.json` | ユーザー全体 | 個人が常用する Plugin |
| `.github/copilot/settings.json` | リポジトリ | contributor が作業を始めるための Plugin の推奨既定。企業 policy が許せば無効化できる。 |

```json
{
  "enabledPlugins": [
    "database-data-management@awesome-copilot"
  ]
}
```

リポジトリ側の設定ファイルをコミットしておけば、クローンした開発者が同じ Plugin 構成で作業を始められます。Copilot cloud agent（クラウド上のコーディングエージェント）は、この `enabledPlugins` を使う宣言的な方法のみに対応しています。既定で登録されていない Marketplace から導入したい場合は、同じ設定ファイルの `extraKnownMarketplaces` フィールドにも追加してください。

### repository defaults と enterprise controls（2026-10-28）

**提供元: Official / 状態: GA**。VS Code・Copilot CLI・Copilot app が対象です（2026-11-07 確認、実機試験は未実施）。[公式発表](https://github.blog/changelog/2026-10-28-repository-plugin-defaults-and-enterprise-plugin-controls-generally-available/)。

| 設定元 | 強制力と対象 |
|---|---|
| repository defaults | trusted repository の `.github/copilot/settings.json` で Marketplace と default Plugin を指定。個人・Business・Enterprise の利用者が対象。policy が許せば contributor は無効化できる。 |
| enterprise managed settings | 承認した Marketplace への限定、Plugin の require / block を管理。required Plugin は自動 install / enable され、利用者は無効化できない。repository / personal 設定より優先する。GitHub Enterprise Cloud の企業または配下組織から Business / Enterprise license を付与された利用者が対象。 |

CLI 1.0.81 時点の `Managed` 表示と設定元のエラーだけで、現在の repository default を強制設定と判断しないでください。導入後は、企業で必須にした Plugin が無効化できないことと、任意の repository default が policy の範囲内で無効化できることを両方確かめます。

VS Code の Customization Marketplace は **Official / Preview** で既定有効です。Agents window の Customizations / Browse から Skills・MCP・Plugins を探せます。Business / Enterprise は Editor preview features の許可が必要です。発見できることと install が許されることを分けます。[VS Code Universe 発表](https://github.blog/changelog/2026-10-28-github-copilot-in-vs-code-universe-releases/)。

### 配布元と既定を組織・チームで分ける（2026-11-16〜18）

**提供元: Official / 状態: GA**。2026-11-21 に公式発表を確認し、管理画面・client の実機試験は未実施です。

| 制御 | 効果と境界 |
|---|---|
| [`strictPluginOnlyCustomization`](https://github.blog/changelog/2026-11-16-control-where-github-copilot-customizations-come-from/) | skills・custom agents・hooks・MCP servers・executable Copilot extensions のうち、選んだカテゴリで standalone の user / project 設定を止め、Plugin または managed settings 由来だけを許可する。executable extensions は canvas provider などで、VS Code Marketplace extension ではない。 |
| `strictKnownMarketplaces` | eligible な Marketplace source を限定する。**plugin-only 自体は Marketplace allowlist ではなく、enterprise-managed Plugin だけに絞る設定でもない**ため、配布元も制限する場合に併用する。 |
| [team customizations](https://github.blog/changelog/2026-11-18-customize-github-copilot-for-your-team/) | team maintainer / organization owner が Agent Plugin を direct member の既定にする。VS Code・Copilot app・CLI が対象。child team は継承せず、policy が許せば member は無効化できる。上位の require / block・Marketplace policy を上書きしない。 |

repository default・team default は開始構成をそろえるための**既定**、enterprise の require / block と plugin-only / Marketplace policy は**制約**です。導入試験では、direct member と child team、任意 Plugin と required Plugin、standalone Skill / MCP と Plugin 同梱版を分け、client ごとの実効設定を確認します。

---

## Customize タブ（GA）

2026-08 に Copilot アプリの **Customize タブが GA** になり、**MCP サーバー・Plugin・Skill・Canvas を 1 か所で管理**できるようになりました。Copilot CLI 側も `/plugin`・`/mcp`・`/skills` の管理体験が更新されています。

導入の入口が増えたことより、**入れたものを後から一覧・棚卸しできる場所ができた**ことのほうが実務では効きます。増えすぎた拡張はコンテキストを圧迫するため、定期的に見直してください。

---

## VS Code での利用

VS Code では **Agent plugins** として一般提供され、「Agent Plugins - Installed」ビューから有効化・無効化・アンインストールができます。有効／無効の状態は Plugin の設定とは別に保存されるため、共有しているワークスペース設定には影響しません。

導入済み Plugin は Customize または設定画面から、現在のバージョンの確認、個別更新、一括更新ができます。

---

## Claude Code の Plugin Marketplace との比較

| 観点 | GitHub Copilot Plugins | Claude Code Plugins |
|------|------------------------|---------------------|
| Marketplace の実体 | Git リポジトリ（`marketplace.json`） | Git リポジトリ（`.claude-plugin/marketplace.json`） |
| 登録コマンド | `copilot plugin marketplace add OWNER/REPO` | `/plugin marketplace add OWNER/REPO` |
| インストール | `copilot plugin install NAME@MARKETPLACE` | `/plugin install NAME@MARKETPLACE` |
| 含められる要素 | Agents / Skills / Commands / Hooks / MCP / LSP | Skills / Commands / Subagents / Hooks / MCP（2.1.287 以降は Mods も。[Mods](../claude-code/mods.md)） |
| 既定の Marketplace | `awesome-copilot`（`copilot-plugins` は公式文書で記載が分かれる。[上記](#marketplace)） | `claude-plugins-official`（初回の対話起動時に自動で追加。[公式ディレクトリ](../claude-code/basics.md#公式ディレクトリ-claude-plugins-official)） |
| Marketplace のホスト | Git リポジトリ全般（GitHub 以外・ローカルも可） | GitHub のほか **GitLab**（2026-08 に対応。nested subgroup も可） |
| 組織での強制 | Enterprise managed settings | 設定ファイルの共有が中心 |

> どちらも「Git リポジトリを配布元にする」「`NAME@MARKETPLACE` 形式で指定する」点は共通です。大きな違いは、含められる要素（Copilot は LSP を含む）と、組織ポリシーによる制御の強さです。

設定キー名は両者で近づいてきています。Copilot の `extraKnownMarketplaces` / `strictKnownMarketplaces` に対し、Claude Code は `additionalMarketplaces` / `allowedMarketplaces` を同義のエイリアスとして受け付けます。

---

## 安全に使うための確認事項

- Plugin は **GitHub による検証済みではありません**。導入前に配布元リポジトリと中身（`SKILL.md`、`hooks.json`、スクリプト）を確認してください。
- Hooks はエージェントの動作に介入し、MCP は外部サービスへ接続します。**何にアクセスするか**を導入前に把握してください。
- 組織で配布する場合は、Marketplace リポジトリを自組織で管理し、`enabledPlugins` と managed settings で許可範囲を明示してください。
- バージョンを動かしたくない場合は、`marketplace.json` の `source.sha` に **40 文字のフル commit SHA** を指定してください（前述の「[インストール先とバージョン固定](#インストール先とバージョン固定)」を参照）。

### オープン標準が保証しないこと

可搬形式にしても、安全性が標準側で担保されるわけではありません。Agent Plugins 1.0.0 は、信頼モデル・権限・サンドボックス・**出自の検証（暗号署名）**・シークレットの扱い・組織ポリシー・監査ログを、いずれも明示的に将来版へ先送りしています。仕様が定めるパスの封じ込め規則も、**Plugin が起動したプロセスをサンドボックス化するものではない**と仕様自身が明示しています。

**→ 未定義の領域の一覧と、導入前に何を確認するかは [Skill / Plugin のセキュリティ](../dev-methods/skill-security.md#1-オープン標準がまだ定義していないこと) を参照**

### MCP サーバーを組織で限定する

**MCP allowlists**（2026-08-06 提供開始）で、利用してよい MCP サーバーを Enterprise のポリシーとして指定できます。

| 項目 | 内容 |
|------|------|
| 設定ファイル | `copilot/managed-settings.json` |
| キー | `allowedMcpServers`（許可）/ `deniedMcpServers`（拒否） |
| 指定方法 | `serverUrl`（リモート。ワイルドカード可）/ `serverCommand`（ローカル）/ `serverName`（表示名） |
| 適用対象 | Copilot アプリ / Copilot CLI / VS Code |
| 設定者 | Enterprise owner が、対象組織の `.github-private` リポジトリで設定する |

> `overridable` を指定した設定は、チーム側で上書きできます。

---

## 参考リンク

- [About GitHub Copilot plugins](https://docs.github.com/en/copilot/concepts/agents/about-plugins) — Plugin の概念と構成（公式）
- [Finding and installing plugins for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing) — 検索・導入手順（公式）
- [Enterprise-managed settings: autoUpdate for plugin marketplaces](https://github.blog/changelog/2026-08-26-enterprise-managed-settings-now-support-autoupdate-for-plugin-marketplaces/) — marketplace 単位の自動更新（公式・2026-08-26）
- [GitHub Copilot weekly releases — August 24](https://github.blog/changelog/2026-08-28-github-copilot-weekly-releases-august-24/) — Customize タブの GA と CLI の管理体験（公式）
- [Creating a plugin marketplace for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-marketplace) — Marketplace の作り方（公式）
- [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference) — `copilot plugin` コマンドリファレンス（公式）
- [github/copilot-plugins](https://github.com/github/copilot-plugins) — 公式 Plugin コレクション
- [Agent plugins in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-plugins) — VS Code 側の解説（公式）

### Agent Plugins（オープン標準）

- [agentplugins/agent-plugins-spec](https://github.com/agentplugins/agent-plugins-spec) — 仕様リポジトリ（公式）
- [Agent Plugins Specification 1.0.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md) — 仕様本文（公式）
- [Future Considerations](https://github.com/agentplugins/agent-plugins-spec/blob/main/FUTURE_CONSIDERATIONS.md) — v1.0.0 が扱わない領域（公式）
- [Technical Charter](https://github.com/agentplugins/agent-plugins-spec/blob/main/GOVERNANCE.md) — ガバナンス（公式）
- [Agent Skills specification](https://agentskills.io/specification) — `SKILL.md` 形式の仕様（公式）
- [Agent Plugins 1.0 in VS Code, Copilot CLI, and the Copilot app](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app/) — GitHub 実装の提供開始（公式）
- [MCP allowlists in enterprise managed settings](https://github.blog/changelog/2026-08-06-mcp-allowlists-in-enterprise-managed-settings/) — MCP 許可リスト（公式）

## 設定の棚卸しと導入後の評価（2026-11-05〜11-06）

**提供元: Official / 状態: GA（発表で提供済み、Preview 表記なし）**。2026-11-07 確認、実機試験は未実施です。[Copilot CLI の `/settings`](https://github.blog/changelog/2026-11-06-github-copilot-weekly-releases-november-2/) は Plugins / MCP を含む統合 dashboard と検索を提供します。設定画面の統合を policy の統合・上書きと解釈せず、設定元を照合してください。

[code review の customization 別集計](https://github.blog/changelog/2026-11-05-usage-metrics-api-adds-code-review-details-and-addressed-rate/)は、instructions / Skills / MCP / none による違いを調べる材料です。集計方法・merge 日基準・bot PR の扱い・欠損の注意は [addressed rate の読み方](../dev-methods/evals.md#copilot-code-review-の-addressed-rate)へ集約しています。breakdown だけを Plugin の効果の因果証明には使いません。

## 関連ドキュメント

- [GitHub Copilot ガイド](README.md) — Copilot のカスタマイズ全体像
- [Skills 最新動向](../trends.md) — `gh skill` / Agent Finder / ARD との位置づけと比較表
- [superpowers](../dev-methods/superpowers.md) — Copilot CLI へ Plugin として導入できる開発手法スキル集
