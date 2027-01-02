# Codex ガイド（Agent Skills）

> **対象ツール**: Codex（OpenAI）・ChatGPTの継続作業 ｜ **実行環境**: CLI（ターミナル）／ Chat UI（ChatGPT アプリ・ChatGPT・ChatGPT Work）／ Cloud ｜ **対象読者**: エンジニア・業務の自動化担当 ｜ **最終更新**: 2026-11-21

Codex に作業手順や外部サービスとの連携を持たせる方法は 2 つあります。**Skill**（指示・スクリプト・リソースをまとめたフォルダ）と、Skill に MCP サーバー・コネクタ・フックなどを束ねて配る **Plugin** です。OpenAI は現在、再利用・配布の単位として Plugin を勧めています。

このページは**導入して最初の 1 つを動かすまで**の入口です。カタログと Skill の作り方は [Agent Skills カタログ](catalog.md) にあります。

> [!NOTE]
> 以前の公式 Skill カタログ [openai/skills](https://github.com/openai/skills) は **2026-06-22 に deprecated** になり、以降は更新されていません（2026-10-16 確認）。現行の例は [openai/plugins](https://github.com/openai/plugins) にあります。`$skill-installer` で `openai/skills` から入れる方法は公式ドキュメントに残っているため、[4 節](#4-従来の方法--skill-installer-と-openaiskills)に「従来の方法」としてまとめています。

---

## 1. 準備する

### インストール

```bash
npm install -g @openai/codex
codex
```

### Plugin と Skill の関係

| | Skill | Plugin |
|--|-------|--------|
| 中身 | `SKILL.md` と付随するスクリプト・リソース | Skill に加え、MCP サーバー・コネクタ（app）・フック・custom agent・コマンドなど |
| 主な入手先 | Codex に同梱の System Skill、自分で置いたフォルダ | [openai/plugins](https://github.com/openai/plugins)、ChatGPT / Codex の Plugins Directory、組織の marketplace |
| 導入 | フォルダを置く（下記） | CLI の `/plugins`、または desktop app の Plugins Directory（[5 節](#5-plugin-でまとめて配る2026-08-の追加)） |
| 向いている場面 | 自分やリポジトリだけで使う手順 | 外部サービスとの連携や、チームへの配布 |

`openai/plugins` の Plugin の多くは、Skill だけでなく MCP サーバーやコネクタも同梱しています。**有効にすると外部サービスへ接続し、フックは自動で動く**ため、導入前に同梱物と接続先を確認してください（[Skill / Plugin のセキュリティ](../dev-methods/skill-security.md#2-導入前に何を確認するか)）。

### Skill の置き場所

現行の[公式ガイド（Build skills）](https://learn.chatgpt.com/docs/build-skills)では、Codex は次の場所から Skill を読みます。**リポジトリで共有したいなら `.agents/skills/`、個人用なら `~/.agents/skills/`** です。

```
カレントディレクトリ
  └── .agents/skills/          # リポジトリ共有（コミットする）
親ディレクトリ（リポジトリルートまで）
  └── .agents/skills/
ユーザーレベル
  └── ~/.agents/skills/         # 個人用（全プロジェクト共通）
管理者レベル
  └── /etc/codex/skills/        # 端末の管理者が置く
システムレベル
  └── OpenAI が Codex に同梱する System Skill
```

### 導入後の確認

> [!IMPORTANT]
> ローカル Skill の変更は自動検出されます。表示されない場合は Codex を再起動し、Skill 選択欄から呼び出せることを確認してください。Plugin に同梱された Skill は、インストール後に新しいチャット／CLI セッションで確認します。

---

## 2. 最初に試す 3 〜 5 個

用途別の入口です。まず 1 つ入れて、呼び出せることを確認してから増やしてください。Plugin は CLI で `/plugins` を開き、名前で探してインストールします。

| 目的 | 最初に試すもの | 種類 | 追加で必要なもの |
|------|--------------|------|----------------|
| Skill の仕組みを理解する | `skill-creator` | System Skill（同梱・導入不要） | — |
| Issue・PR・CI を扱わせる | `github` | Plugin（コネクタ + CLI） | GitHub アカウントとリポジトリ |
| Web アプリを作って公開する | `build-web-apps` / `vercel` | Plugin | 公開するなら Vercel アカウント |
| 仕様や調査を残す | `notion` | Plugin（Skill + MCP） | Notion アカウント |
| デザインから実装する | `figma` | Plugin（Skill + MCP + フック） | Figma アカウントと対象ファイルの権限 |

Plugin の名前・中身・提供状況は変わることがあります。導入前に `/plugins` の詳細画面か [openai/plugins](https://github.com/openai/plugins) の各フォルダで、同梱物（`skills/`・`.mcp.json`・`.app.json`・`hooks.json`）を確認してください。

**→ 現行の入口と旧カタログの一覧は [Agent Skills カタログ](catalog.md) を参照**

---

## 3. Skill を呼び出す

呼び出し方は 2 通りだけです。単体の Skill でも、Plugin に同梱された Skill でも同じです。

### 明示的に指定する

Skill 名を `$` プレフィックスで指定します。

```
「$skill-creator で、リリースノートを作る手順を Skill にしてください」
```

### Codex に選ばせる

タスク内容と Skill の `description` を照合し、Codex が自動的に選択します。

```
「この Figma のフレームを React で実装してください」
→ Codex が figma Plugin の Skill を選ぶ
```

> 意図しない Skill が選ばれる場合は、`$` で明示するのが確実です。自作 Skill で自動選択が効かないときは、`description` に「いつ使うか」が書けているかを見直してください（[書き方の例](catalog.md#description-の書き方)）。Plugin を入れすぎると、Codex は Skill の一覧を切り詰めることがあります（[5 節](#5-plugin-でまとめて配る2026-08-の追加)）。

---

## 4. 従来の方法 — `$skill-installer` と openai/skills

deprecated になった `openai/skills` の Skill は、Codex のチャットで `$skill-installer` を使って入れられます（公式の [Build skills](https://learn.chatgpt.com/docs/build-skills) に記載。2026-10-16 確認）。Codex のチャットに入力します（PowerShell のコマンドではありません）。

```text
$skill-installer gh-fix-ci
```

`openai/skills` はスキルを 3 層に分けていました。

| 階層 | ディレクトリ | 提供元 | インストール | 2026-10-16 時点 |
|-----|------------|-------|------------|----------------|
| **System** | `skills/.system/` | Official | 不要（自動） | Codex に同梱。引き続き使える |
| **Curated** | `skills/.curated/` | Official | スキル名で指定 | 2026-06 以降更新なし。同名の Plugin がある場合（Figma・Notion・Linear・Sentry・Vercel など）はそちらを優先する |
| **Experimental** | `skills/.experimental/` | Community | パス / URL で指定 | **ディレクトリが存在しない** |

更新が止まった Skill は、連携先のサービスや API の変更に追従しません。新しく導入するなら Plugin を選び、既に入れている Curated Skill は、同名の Plugin へ移すかを検討してください。

---

## 5. Plugin でまとめて配る（2026-08 の追加）

自作 Skill の配布方法、複数 Skill をまとめる構成、GitHub カタログの登録・導入・更新は **[Skill の公開・共有](../dev-methods/skill-publishing.md)** を参照してください。

スキルを 1 つずつ入れるほかに、スキル・コネクタ・MCP サーバー・フックなどを束ねた **Plugin** を導入できます。Codex CLI 0.147.0（2026-08-07）で、可搬形式の Agent Plugin のインストールと、**ローカル / 個人 / ワークスペース / リモート**のカタログを横断した検索に対応しました。

```text
codex
/plugins
```

CLI のプラグインブラウザは Marketplace ごとにタブが分かれ、詳細の確認・インストール・アンインストールと、インストール済みプラグインの有効・無効の切り替え（<kbd>Space</kbd>）ができます。

| 項目 | 内容 |
|------|------|
| 使える場所 | Codex CLI（`/plugins`）と ChatGPT デスクトップアプリの Codex。**IDE 拡張は非対応** |
| 同梱できる要素 | Skills / コネクタ / MCP サーバー / ブラウザ拡張 / フック / 定期タスクのテンプレート |
| 導入後 | 0.154.0以降は、新しく導入したPlugin toolsを既存セッションでも再読込できる。単体Skillは上の「導入後の確認」に従う |
| Cursor からの移行 | Cursor が管理している Skill をインポートできる（0.147.0） |
| 注意 | フックは設定した時点で自動実行される。**有効化する前に中身を確認する** |

> **入れすぎに注意**: Codex はコンテキストが逼迫すると Skill カタログを切り詰め、その旨を警告します。**使う分だけ有効にする**ほうが安定します（プラグインブラウザの <kbd>Space</kbd> で個別に無効化できます）。

### CLI からリモートの marketplace を操作する（0.153.0）

`/plugins` の UI に加えて、**Plugin CLI からリモート marketplace の Plugin を list / install / remove** できるようになりました（0.153.0、2026-09-03）。同バージョンで、`:` `@` `/` `.` を含むパッケージ形式の MCP サーバー名も扱えます。

| 使い分け | 向いている場面 |
|---------|--------------|
| `/plugins`（TUI） | 中身を見ながら選ぶ。有効・無効の切り替え |
| Plugin CLI | 手順をスクリプト化する。CI や環境構築で再現する |

> **CLI から入れる場合こそ、出自の確認を省かないでください。** UI の詳細画面を経由しない分、marketplace の source を明示的に確認する必要があります（[Skill / Plugin のセキュリティ](../dev-methods/skill-security.md#6-同名の別パッケージという入口)）。

### MCP tool の出力量を絞る（0.152.0）

0.152.0（2026-09-01）で、**MCP tool ごとに `output_token_limit` を設定**できるようになりました。セッションを resume した後も一貫して切り詰められます。

**MCP サーバー全体ではなく tool 単位の設定**である点が要点です。出力が大きい 1 つの tool だけを絞れるため、カタログ全体を諦めずにコンテキストを守れます。

同じく 0.152.0 で、**記憶された MCP tool の承認が、選択中の app account 単位**で扱われるようになりました。アカウントを切り替えると、以前の承認はそのまま引き継がれません。権限分離そのものではなく、**記憶済み承認の適用範囲**の変更として理解してください。

> コマンドの正確な構文はバージョンによって変わります。導入時は使用中バージョンの `--help` または [公式 changelog](https://learn.chatgpt.com/docs/changelog) で確認してください。

### Codex を MCP サーバーとして公開する入口は削除

`codex mcp-server` コマンドと単体の `codex-mcp-server` バイナリは、2026-09-05 に削除されました。どちらかを起動して **Codex 自体を MCP サーバーとして組み込んでいたインテグレーション**は、Codex を更新する前に移行が必要です。

| 確認すること | 内容 |
|-------------|------|
| 削除の影響を受ける | `codex mcp-server` または `codex-mcp-server` を起動するインテグレーション |
| 移行候補 | 認証、会話履歴、承認、streamed agent events が必要なら Codex app server |
| 互換性 | app server は独自の JSON-RPC プロトコルを使う。MCP サーバーや MCP クライアントをそのまま置き換える互換先ではない |
| 成熟度 | app-server コマンドは Experimental で、本番 workload はサポート対象外 |
| 影響を受けない | Codex から外部 MCP サーバーへ接続する機能。`codex mcp` で引き続き管理できる |

これは MCP specification の移行ではなく、Codex を外部へ公開する integration endpoint の削除です。[公式の移行案内](https://learn.chatgpt.com/docs/mcp-server) で、移行対象と app-server protocol を確認してください。

### Codex CLI 0.154.0 の運用変更

0.154.0（2026-09-09）では、worktree と実行中セッションの再読込、MCP 認証、workspace trust に関する境界が更新されました。

| 変更 | 運用上の意味 |
|------|--------------|
| `--worktree` / `/worktree` | 新規・fork session を隔離した checkout で開始できる Experimental 機能。Scheduled tasks の worktree 選択とは別の入口 |
| Plugin 再読込 | 新しく導入した Plugin tools と、外部で更新・rollback した Plugin 内の Skills / Hooks を既存 session へ反映する |
| MCP OAuth | token refresh 失敗時は login challenge を表示し、拒否された tool call を自動 replay しない。認証後に必要性を確認して再実行する |
| Workspace trust | trust 確立前に workspace 側が制御する helper を起動しない |
| 承認 context | compaction 後も承認 context を保持し、新しい user input で無効になった承認を拒否する |

Plugin 以外の単体 Skill を追加した場合まで、実行中の全 session が必ず再読込するとは公式 changelog に書かれていません。単体 Skill は Codex を再起動して確認します。

### Codex CLI 0.155.0 — MCP の本人確認を 4 層で分ける

0.155.0（2026-09-17）は、**対応する Mac のローカル TUI sessionで、MCP request に Touch ID による user verification**を追加しました。MCP 全般の認証方式が Touch ID に置き換わったわけではありません。

| 層 | 確認すること |
|----|-------------|
| OAuth identity | MCP server にどのアカウントで接続しているか。期限切れ credential / refresh failure は再接続案内の対象 |
| Tool permission | その MCP tool を現在の workspace / policy で呼べるか |
| Action approval | 実行予定の操作を許可するか。automatic review は action と authorization evidence を保持する |
| Current-user verification | いま端末の前にいる利用者が要求を確認したか。Touch ID は対応 Mac + local TUI + 対象 MCP request の追加確認 |

本人確認を通っても、OAuth scope や tool permission が広がるわけではありません。反対に、OAuth login 済みでも現在ユーザーの確認が必要な request は残ります。

運用面では、daemon の更新 schedule と `codex app-server daemon update` が追加され、restart 後に保存済み thread と active goal を recovery できるようになりました。あわせて expired MCP OAuth の診断、approval evidence の保持、account switch 時の前 identity state の無効化、restricted WSL / shell snapshot の hardening が入りました。更新後は daemon version だけでなく、thread / goal の再開と MCP 再接続を確認します。

### GPT-6 Sol / Luna と Codex CLI 0.156 系

**OpenAI Docs の 2026-09-22〜23 時点**では、GPT-6 Sol と GPT-6 Luna が Codex と ChatGPT Work に段階展開中です。Sol は複雑なコーディング・エージェント作業、Luna は範囲の絞られた大量の作業を選ぶ目安です。Plus / Pro / Business / Enterprise / Edu が展開対象で、Free / Go ではデスクトップアプリから Luna を利用できます。実際の表示は展開状況と workspace 設定に依存し、Enterprise では管理者による有効化が必要です。ChatGPT では Work / Codex での提供であり、Chat には提供されません。

CLI では 0.156.1（2026-09-23）からモデルピッカーで両モデルを選択でき、`/model` または起動時の `codex --model gpt-6-sol` / `codex --model gpt-6-luna` も使えます。料金は API の token 単価と Codex / Work の利用枠・credit を混同せず、[OpenAI Docs の料金案内](https://learn.chatgpt.com/docs/pricing)を確認してください。

| 版・機能 | 作業上の入口 |
|----------|--------------|
| 0.156.0: agent command center | task を状態で絞り込み、worktree session を作成できる。worktree support は既定で有効になった |
| 0.156.0: `/tui`・`/voice`・`/usage` | 全画面UI、既定有効の音声会話、利用分析の表示。worktree session 自体の作成手順とは別 |
| 0.156.1: モデルピッカー | Sol / Luna を選択可能。rate-limit 時の切り替え案内は Luna を推奨する |

既存の 0.154.0 の `--worktree` / `/worktree` は新規・fork session の入口で、0.156.0 の command center からの worktree session 作成とは操作面が異なります。

### Codex CLI 0.157 — 通信中も効く network policy と session の継続

0.157.0（2026-09-25、Stable）は、network restriction の適用範囲と、別の面で開いている session の扱いを変えました。

| 変更 | 運用上の意味 |
|------|--------------|
| network restriction を redirect 後と通信中にも適用 | 最初の URL だけでなく、redirect chain と継続中の HTTP / WebSocket traffic も制限の対象になる。実行中に policy が変わって access が失効した場合は、その通信を cancel する |
| proxy routing の修正 | 構成済みの proxy が realtime 接続と standalone web search（search の redirect を含む）にも使われる |
| MCP の接続先表示と OAuth endpoint の制限 | MCP server status に HTTP origin を表示し、MCP OAuth の authorization endpoint を HTTP(S) に限定する |
| background server の自動起動 | eligible な interactive session で background server を自動起動する。server の設定が非互換な場合は、明示的な recovery の選択肢を示す |
| `f` で fork | 別の app で開いている conversation を fork する。draft と queued prompt は保持される |
| `/import` の対象拡大 | remote session と local background-server session の中でも `/import` を使えるようになった |

network 側の変更は、**許可した接続先から redirect された先**や、**policy 変更前に張られた接続**が制限をすり抜けないようにするものです。MCP の接続先表示・OAuth endpoint の制限とあわせて、同じ trust boundary の強化として確認します。

session 側の変更は、会話と下書きを別の面へ持ち越す仕組みです。**fork や import は、credential、承認、workspace trust まで共有することを意味しません**。持ち越した先では、sandbox・network policy・MCP 認証がその実行環境の設定で決まるため、再開後に確認し直します。

0.157.1（2026-09-26）も公開されていますが、公式 changelog に機能上の変更点は記載されていません。

### GPT-6.1 Sol と Codex CLI 0.158〜0.159 系（2026-09-29）

[OpenAI Docsの更新履歴](https://learn.chatgpt.com/docs/changelog)では、GPT-6.1 SolがCodexとChatGPT Workへ追加されました。繰り返しの長時間作業や複雑なコード・アプリ・文書作業が用途です。**利用できるかはプラン、クライアント、workspace設定に依存**します。CLI 0.159.1では`gpt-6.1-sol`が同梱モデルカタログの既定になりましたが、すべてのアカウントで直ちに選択できるという意味ではありません。

| 版 | エージェント運用に関わる変更 | 確認すること |
|----|--------------------------|--------------|
| 0.158.0（09-28） | 登録済みOAuth client secretが必要なMCP serverへ接続できる。direct exec-server WebSocket接続にbearer token認証を追加 | MCPの認証方式とWebSocket接続先の設定を確認する |
| 0.159.0（09-29） | opt-inの`instant_interrupt`で、model応答中や長いcode-mode呼び出し中にも新しい入力で作業をsteerできる。app-server clientはthread履歴をitem位置からページングできる | 介入が必要な長時間taskで機能の有効化を確認し、履歴表示側は取りこぼしなくページを読む |
| 0.159.1（09-29） | GPT-6.1 Solを同梱モデルカタログの既定へ追加 | 実際のmodel pickerとworkspaceの利用可否を確認する |
| 0.159.2（09-29） | Windowsでbackground processやsandbox commandの起動時にconsole windowが点滅する問題を修正 | Windowsで画面操作を含むtaskを行う場合は実行中のCLI版を確認する |

モデルの評価や運用手順を変えるときは、以前のGPT-6 Sol / Lunaの条件を上書きせず、**そのtaskで選択されたmodelとCLI版**を記録します。

**→ 可搬形式（Agent Plugins 1.0.0）の仕様と他ツールの対応状況は [Skills 最新動向 8 節](../trends.md#8-agent-plugins-100--マルチベンダー共通のエージェント設定標準) を参照**

### Codex CLI 0.160.0（2026-10-01）

[Codex CLI 0.160.0](https://github.com/openai/codex/releases/tag/rust-v0.160.0) の、エージェントの運用と信頼性に関わる変更です。

| 変更 | 確認すること |
|------|-------------|
| policy が許す場合、**プロジェクトの外でも workspace の既定値でセッションを始められ**、再開時に保存した権限を復元する | プロジェクト外で始めたセッションに、どの権限が適用されているか |
| opt-in の **Guardian review** が、以前のユーザーの指示と、agent の handoff の文脈を取得できる | Guardian review を有効にしている場合、判定に使う文脈が増える |
| サブエージェントが、起動中の環境を保持し、設定や準備の失敗を受け取るようになった | サブエージェントの起動失敗が、黙って失われないか |
| 再接続時、**送信状態が不明だった未送信のキュー済みメッセージ**を、状態が確定してから再開し、二重送信を避ける | 長時間のセッションで、接続が切れた後に同じ指示が二重に処理されていないか（[信頼性設計](../dev-methods/agent-reliability.md#5-冪等性重複実行外部副作用の扱い)） |
| 明示した provider のモデルカタログに、未対応の同梱モデルや、更新失敗時の古い項目が含まれなくなった | モデルの選択肢が実際に使えるものだけになっているか |

### Codex CLI 0.160.1〜0.162.1 — 権限を維持して再開する

**提供元: Official / 状態: GA（Stable release。worktree / tool search の機能条件は下記）**。2026-10-05〜09 公開分を 2026-10-13 に再確認しました。バージョンだけで各実行環境の隔離が同じとは判断せず、起動した CLI と接続先 server の設定を確認します。

| 版 | 変更 | 運用上の確認 |
|---|---|---|
| 0.160.1（10-05） | remote stdio MCP の環境を明示設定しても `SYSTEMROOT` / `TEMP` / `TMP` を維持 | Unix host から Windows executor を使う起動経路も確認する |
| 0.161.0（10-07） | 承認した filesystem escalation は denied read と network restriction を保ちながら write 範囲を広げる。background task は開始 turn の権限を保持 | 書き込みの承認を読み取り拒否・通信制限の解除とみなさない |
| 0.161.0 | 明示した起動権限を terminal reconnect / 新 session でも保持。暗黙の client 設定で server / 保存済み thread の web-search 設定を上書きしない | 再接続前後の有効な設定を比べる |
| 0.161.0 | 実行中の terminal session から `/mcp login <name>`。enterprise MCP auth の制約と config refresh の fail-closed 修正 | server 名・認証先と managed policy を確認し、設定取得の失敗を権限解除として扱わない |
| 0.162.0（10-08） | Linux の複数 denied file、sandbox 構築用の書き込み可能な executable、deny glob を弱める ripgrep config の扱いを修正 | Linux の修正を Windows でも同じ保証だと説明しない |
| 0.162.0 | Windows 10 の drive-letter 読み取りと、child process の環境に合わせた sandbox temp permission を修正 | 実際の Windows 版・一時パスで検証する |
| 0.162.1（10-09） | background server と CLI の既定 feature 設定の差で起動が失敗する問題を修正 | 明示的な CLI feature override の互換性チェックは維持される |

0.162.0 には、**worktrees feature が有効な trusted local project** から managed Git worktree を作成・一覧する tool と、Code Mode の **opt-in ranked tool search** が入りました。後者は必要な tool を検索して見つける仕組みで、すべての tool の常時 preload ではありません。worktree は [作業場所の分離](../dev-methods/harness.md#codex-の-managed-worktree-で作業場所を分ける)、tool 発見と追加指示は [指示の出し分け](../dev-methods/agent-commands.md#background-agent-への追加指示と-tool-の発見)を参照してください。

出典: [0.160.1](https://github.com/openai/codex/releases/tag/rust-v0.160.1)、[0.161.0](https://github.com/openai/codex/releases/tag/rust-v0.161.0)、[0.162.0](https://github.com/openai/codex/releases/tag/rust-v0.162.0)、[0.162.1](https://github.com/openai/codex/releases/tag/rust-v0.162.1)。ここでは release 記載を照合し、各 OS の sandbox・MCP 認証の実機試験は行っていません。

### Codex CLI 0.163.0 — 再開時の権限復元・network proxy の強化・応答中の steer

**提供元: Official / 状態: GA（Stable release）**。[0.163.0](https://github.com/openai/codex/releases/tag/rust-v0.163.0)（2026-10-15）を 2026-10-16 に確認しました。本ガイドでは実機で確認していません。

**権限と通信**

| 変更 | 運用上の確認 |
|------|-------------|
| 保存した thread を再開すると、**その thread の permission と network の承認を復元**する。ただし起動時に明示した override と、**現在の managed policy が優先**される | 0.161 の「起動権限を再接続後も保持」に続く変更。再開した thread で、以前に承認した通信先が再び使えることを前提に、承認の記録を残す。組織の policy を強めた場合は、再開後もその policy が効くかを確かめる |
| network proxy が、**DNS 解決の前に hostname の許可を確認**する。重複した `Host` header を拒否し、credential の別名を使って inspection hook を回避する経路を塞いだ | proxy の hook で通信を検査している場合、回避されていた可能性のある経路が修正された |
| proxy 経由の sandbox session に、opt-in の **credential masking** を追加 | 既定はオフ。使う場合は対象の credential と送信先を確認する |
| standalone の MCP command と daemon の更新にも application の network policy を適用。local の MCP server に、検証済みの sandbox launcher を渡す | MCP server の通信を、Codex 本体と同じ policy で絞れるか確認する |
| Linux sandbox の説明を、filesystem の隔離（bubblewrap）と syscall の制限（seccomp）に整理。Windows の MXC sandbox は managed の要件を強制し、opt-out も追加 | Windows で MXC を外す設定は、組織の要件と合っているかを確認する |

**エージェントの操作**

- **応答中に送った follow-up が、すぐに steer として届く**（instant interrupt が既定で有効）。turn を中断すると、実行中の Code Mode の cell と、その中の tool call も止まります。Codex CLI の `Enter` は以前から steer でしたが、応答の完了を待たずに割り込むようになりました。キー操作の比較は [エージェントのコマンド](../dev-methods/agent-commands.md#ツールごとのキーとコマンド)。
- 独立した**読み取り専用の tool**（Skill・memory・会話履歴の参照を含む）を並列に実行する。
- `/config` で設定を検索し、すぐ反映されるものと再起動が必要なものを確認できる。`/daemon` で managed background server を再起動できる（中断される作業を警告してから再接続）。
- **Daybreak**（OpenAI の防御目的のサイバーセキュリティ向けアクセスプログラム）の CLI 対応が、対象アカウントで既定有効になった。`codex exec` でも、サーバーが許可すれば API key で選べる。利用資格や組織での有効化の条件は変わらないため、[公式の案内](https://openai.com/daybreak/)で確認する。

**モデル設定の棚卸し**: 2026-10-14、ChatGPT でサインインした Codex では GPT-5.5 が廃止されました（API key の session は対象外）。[公式の changelog](https://learn.chatgpt.com/docs/changelog) は、**保存した設定・managed config・custom agent・scheduled task** に GPT-5.5 を書いている場合は更新するよう案内しています。モデル名を固定している場所を一覧にしておくと、次の廃止にも対応しやすくなります。

### Codex CLI 0.164.0 — `/presets`・enterprise MCP の認証・資格情報のマスク

**提供元: Official / 状態: GA（Stable release）**。[0.164.0](https://github.com/openai/codex/releases/tag/rust-v0.164.0)（2026-10-23 UTC）を 2026-10-23 に確認しました。0.163.0 以降の 8 日間は alpha だけが出ていました。本ガイドでは実機で確認していません。

**操作の変更**

| 変更 | 使いどころ・注意 |
|------|-----------------|
| **`/presets`** — よく使う prompt と slash command を、10 個の番号付きスロットに保存してキーボードのメニューから呼び出す | チームの定型の依頼を手元で再利用する。中身はローカルの保存で、チームへ配るなら Skill（[Skill の公開・共有](../dev-methods/skill-publishing.md)）にする |
| `/model` と `/permissions` に引数を直接書ける。model・reasoning effort・speed・permission profile を 1 行で切り替える | 切り替えた権限は、その後の turn にも効く。強い profile へ一時的に上げた場合は、作業後に戻す |
| Kitty / Sixel に対応した端末で、全画面の transcript に画像のプレビュー | — |
| 承認の選択が終わるまで、キューに入った prompt を進めない | 承認待ちの間に次の依頼が先に動く問題の修正 |

**権限・認証・通信**

| 変更 | 運用上の確認 |
|------|-------------|
| **enterprise の MCP 接続を、Codex のアカウントの権限（eligible な account grant）か専用のサインインで認証**できる。secret を必要とする OAuth client にも対応 | MCP server ごとに別の token を配っていた構成を、Codex のアカウントにまとめられる。どのアカウントの権限で MCP を呼んでいるかを、[ID・認可の設計](../dev-methods/agent-identity.md)と照らして確認する |
| 対応するリモートの Bash コマンドと Zsh snapshot の session で、**資格情報を伏せる**（custom provider の資格情報を含む） | 0.163.0 の opt-in の credential masking に続く変更。伏せるのは出力の表示とログで、コマンドに資格情報を渡すこと自体は止めない |
| macOS の大文字小文字違いのメタデータパスと、実行ファイルを探すときの置き換え可能な symlink に対する sandbox の検査を強化 | sandbox を書き込み境界として使う macOS の端末は 0.164.0 に揃える |
| Windows の HTTPS / WebSocket が、proxy の認証要求にサインイン中のユーザーの Negotiate / NTLM で応答する | 社内 proxy を通す Windows 端末 |
| Amazon Bedrock の設定ウィザードを既定で有効にし、AWS の資格情報が見つかると API key の入力を AWS のサインイン方法と並べて出す | Bedrock 経由で使う場合の初期設定 |

**再開と compaction**: 再開した session が、圧縮された履歴を見つけて **thread の設定を全体の既定で上書きせずに復元**するようになりました。compaction に失敗したとき、部分的な要約が会話履歴に残らなくなっています。`-c` / `--config` を複数のサブコマンドの階層に書いたときの上書きも保たれます。再開後に権限や model が変わっていないかを確かめる手順（[0.163.0](#codex-cli-01630--再開時の権限復元network-proxy-の強化応答中の-steer)）は変わりません。

### Codex CLI 0.165 / 0.166 — Marketplace と再開時の権限

**提供元: Official / 状態: GA（Stable release）**。[0.165.0](https://github.com/openai/codex/releases/tag/rust-v0.165.0)（2026-10-27 UTC、10-28 JST）と [0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0)（10-29 UTC、10-30 JST）を 2026-11-07 に確認しました。実機試験は未実施です。

| 変更 | 運用で確認すること |
|---|---|
| 0.165: Marketplace URL の検証後、Git が許可 pattern と異なる host へ接続できる gap を修正。 | 登録 URL と実際の接続 host を確認する。URL 検査だけを配布元の信頼性の保証にしない。 |
| 0.165: 明示 override のない fresh TUI は server の default approval reviewer を尊重。 | server・起動引数・有効な承認設定を記録する。 |
| 0.165: local response future の破棄で remote MCP request を cancel。interrupt / Plan mode 後に queued message が作業を再開する問題を修正。 | cancel 済みでも外部副作用の完了は照会する。無害な queued task で中断後の再実行がないか確認する。 |
| 0.166: resume / fork で確認済み approval / permission を保持。 | 現在の managed policy と起動 override を含む有効な設定を、再開前後で比較する。別環境への恒久 grant と解釈しない。 |
| 0.166: `codex queue --resume`、親の unarchive 時の子孫復元、app-server の起動・終了 race と TUI reconnect を改善。 | 実行中・完了済み task と未読結果を確認し、再送前に副作用の記録を照合する。reasoning token accounting の保持も含む。 |
| 0.166: `codex doctor --network-only`。 | CLI の端末で config・connectivity・WebSocket の診断に使う。sandbox や全機能の検査の代わりにはしない。 |

権限の基礎は [OpenAI 公式の sandbox / approvals](https://learn.chatgpt.com/docs/agent-approvals-security#sandbox-and-approvals)、再開を確かめる手順は [信頼性設計](../dev-methods/agent-reliability.md)を参照してください。週次記事で扱う再開修正と、ここで扱う設定・実行範囲の検証を組み合わせます。

### Codex CLI 0.167 — fresh approval と MCP の共有接続

**提供元: Official / 状態: GA（Stable release）**。[0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0) は 2026-11-06 01:40 UTC 公開。2026-11-07 確認、実機試験は未実施です。以下は release と収録 PR の対象範囲です。PR の merge 日と release 公開日は異なり、すべてが11月に新設された機能という意味ではありません。

| 承認・設定の対象 | 境界と導入時の確認 |
|---|---|
| managed network（0.167 の Documentation） | `requirements.toml` の `[permissions.network]` を文書化。旧 `[network_proxy]` / `[experimental_network]` と requirements の層をまたいで混在させると拒否する。全 reader が対応するまでは配布元が `[experimental_network]` を使う移行条件がある。有効値と source を `/debug-config` で確認する。[PR #58182](https://github.com/openai/codex/pull/58182)。 |
| `decision = "prompt-user"`（0.167 の Documentation） | managed prefix rule に合う command は、その都度1回の fresh human decision を要求する。saved approval・hook allowance・automatic review では代替できない。対応 capability を持つ client がない場合は拒否する。[PR #58045](https://github.com/openai/codex/pull/58045)。 |
| network approval | request 終了で prompt を閉じ、同 endpoint の concurrent request は prompt を直列化する。request と approval の記録を対応させる。 |
| standalone web search | turn の `WebSearchMode` を使う。turn 中の変更は次 turn から反映される。workspace / chat に対する恒久 grant と扱わない。[PR #58189](https://github.com/openai/codex/pull/58189)。 |
| MCP approval metadata | `tool_name` と、存在する annotation hints を含める。未指定 hint は省略する。hint だけで安全性を保証しない。[PR #58161](https://github.com/openai/codex/pull/58161)。 |

**MCP / Plugin の寿命**: `codex/connection-lease` を宣言する pooled stdio server では chat ごとに lease を開き、host-owned ID を tool call / resource read に付けます。解放時は pending request の cancel を先に送り、cleanup 失敗・timeout は pool から接続を除きます。拡張のない server は従来動作です。[PR #57978](https://github.com/openai/codex/pull/57978)。

`refresh_mcp_config` の session `plugins` は、**省略なら現在の override を保持、指定なら置換、空 map なら解除して下位設定を継承**します。他の session override / user settings は保持します。全 policy の上書き保証ではありません。[PR #57974](https://github.com/openai/codex/pull/57974)。remote Plugin bundle URL を diagnostics へ残さない修正も収録されています（[PR #58165](https://github.com/openai/codex/pull/58165)）。

**継続作業**: CLI の `codex agents --no-daemon` で command center を開き、未読結果を確認できます。backend 切替時は draft を保持し、model provider 切替後も saved chat を表示します。resume 不可なら transcript から新規 chat 用の editable prompt を作れます。draft / transcript の継続を credential・tool・permission の移送と同一視しないでください。automatic compaction は failed response や token usage 欠損時の retained output も考慮します。

### Codex CLI 0.168 / 0.169 — directory trust と turn の継続

**提供元: Official / 状態: GA（Stable release）**。[0.168.0](https://github.com/openai/codex/releases/tag/rust-v0.168.0) は 2026-11-13 03:54 UTC、[0.169.0](https://github.com/openai/codex/releases/tag/rust-v0.169.0) は同日 08:37 UTC 公開。2026-11-14 に確認し、実機試験は未実施です。

| 変更 | 境界と確認方法 |
|---|---|
| 未信頼 directory の `codex exec` | `--sandbox workspace-write` を付けても project configuration と MCP server は無効のまま。必要な場合だけ `codex exec --trust` または `codex review --trust` で project trust を明示的に保存する。sandbox の書き込み範囲と、repository が供給する設定・MCP を読む判断を同じ許可にしない。 |
| plan handoff | 「Yes, clear context and implement now」は approved plan 全体を新しい session へ渡す。handoff が失敗した場合は現在の session を開いたままにする。承認済み plan と、移送先の credential・permission・workspace trust は別に確認する。 |
| MCP server wait | shared app server が報告しなかった MCP server を待ち続ける問題を修正。待機が終わったことを tool call の完了や外部副作用の不存在とは扱わない。 |
| interrupt / approval cancellation | interrupted turn を cleanly close し、遅延した abort や file approval cancellation が後続 turn を止めないよう修正。中断後は tool の完了記録を照会してから再送する。 |
| 0.168 の multi-agent 設定 | `features.multi_agent` を明示している場合、subagent tool を無効にする現行の `agents.enabled` を案内する。旧設定の警告を無視せず、実効設定を確認する。 |

0.168 の side conversation、0.169 の task search・model provider・画面表示は一般 UI のため、この節では扱いません。trust の動作確認は、使い捨ての未信頼 directory で harmless な project MCP を用意し、`--sandbox` だけの場合と明示的な `--trust` の場合を比較します。

### Codex CLI 0.170 / 0.171 — MCP・permission と remote session

**提供元: Official / 状態: GA（Stable release。同名 MCP server の環境分離は Experimental）**。[0.170.0](https://github.com/openai/codex/releases/tag/rust-v0.170.0) は 2026-11-18 03:40 UTC、[0.171.0](https://github.com/openai/codex/releases/tag/rust-v0.171.0) は 11-20 00:44 UTC 公開。2026-11-21 に確認し、実機試験は未実施です。

| 変更 | 境界と確認方法 |
|---|---|
| 同名 MCP server の環境別分離（0.170、Experimental） | environment ごとの server を同名でも別接続として扱う。表示名だけで接続先を判断せず、environment・URL / command・credential を照合する。 |
| MCP OAuth credential race（0.170） | cancellation、login、logout が重なったときの古い credential write を防ぐ修正。更新後も logout / login の完了と保存先を確認し、別 identity の token を自動移送しない。 |
| permission / sandbox restriction の保持（0.170 / 0.171） | child thread の permission update と directory 変更で既存の制限を落とさない修正。directory を変えた後も、profile 名ではなく無害な拒否結果で実効制限を確認する。 |
| `codex exec --remote <ADDR>` と `/rc` / `/remote`（0.171） | 既存 app server で非対話 session を開始・再開し、TUI から local remote control を管理する。remote transport は identity・workspace trust・sandbox・approval の代替ではない。 |
| enterprise MCP sign-in（0.171） | refresh token を発行しない identity provider でも sign-in できる修正。ID token の発行元・対象 server・session の identity を監査記録と照合する。 |
| late completion / approval（0.171） | 前 turn の遅延 completion が新しい turn の approval を cancel しない。中断後の外部副作用は履歴を確認してから再送する。 |

remote session の導入試験では、接続先 app server、作業 directory、MCP environment、identity、permission profile、sandbox を別項目で記録します。status line は観測の補助であり、実効制約の証明にはしません。

### Codexを製品へ組み込む入口を分ける

ChatGPT Proの特典を自作アプリのAPI利用に使う場合は、対象プラン、組織への紐づけ、APIキー経由のCodexとの違いを確認してください。[月額プランのAPIクレジット比較](../dev-methods/subscription-api-credits.md)

Codexを「使う」ことと、Codex系のハーネスを自社サービスへ「組み込む」ことは別です。

| 入口 | 管理される場所 | 選ぶ場面 |
|------|---------------|---------|
| Codex CLI / IDE / Desktop / Cloud | Codex製品 | 開発者がrepositoryやtaskを直接進める |
| [Agents API](https://developers.openai.com/api/docs/guides/agents-api/overview) | OpenAI管理のCodexハーネス。session、orchestration、context compaction、recoveryを管理 | durable sessionを持つagentを自社アプリケーションからAPIで使う |
| [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) / [app server](https://learn.chatgpt.com/docs/app-server) | ローカルまたは自社管理のCodexプロセス | Codexをプログラムや独自UIから制御する |
| [Agents SDK](https://developers.openai.com/api/docs/guides/agents) | アプリケーションコード | agent、tools、handoff、guardrail、traceをコードで構成する |

Agents APIは **Public Beta** です。ハーネスはOpenAIが管理しますが、実行環境は `none` / `openai_hosted` / `self_hosted` から選びます。したがって、Agents APIを選んでもsandbox、network、secret、tool権限の設計は残ります。model、OpenAI tool、OpenAI-hosted sandboxはそれぞれAPI料金の対象です。

**→ harnessとenvironmentの責任分界、tools、artifact、導入前の確認事項は [AI エージェントの実行基盤](../dev-methods/harness.md#openai-agents-api--codexハーネスをマネージドapiで使う) を参照**

---

### 端末を閉じても作業を続ける — Codex Cloud

Webまたはdesktop appで **Work in → Cloud** を選び、準備・テストした環境を **Publish** してからタスクを始めます。各タスクは独立した作業領域を持ち、環境を **Republish** すると新規タスク向けのセットアップが更新されます。既存タスクは自身の状態を保持します。

GitHubのコードを検査する **Codex Security Cloud（Official / Research Preview）** は、単発のscanと新しいcommitの監視を提供します。指摘の検証証拠と修正案を確認し、draft PRへ進めます。ローカル用Security pluginやLegacy環境とは手順を区別します。

**→ [Codex Cloudの導入・接続・共有とSecurity Cloudのレビュー手順](cloud.md) を参照してください。**

## 6. 定期・イベントで動かす（Scheduled tasks）

スキルとプラグインを「呼ぶたびに人が起動する」段階から先へ進めるのが **Scheduled tasks** です。時刻ベースの繰り返しに加えて、外部サービスのイベントを起点にできます。

| 起動のしかた | 内容 |
|-------------|------|
| 時刻ベース | 毎日・毎週・任意の間隔（RFC 5545 の繰り返し規則） |
| イベントベース | **Gmail**（新着メール。送信者・件名で絞り込み）／**Slack**（チャンネルの新規メッセージ。投稿者・スレッド有無で絞り込み）／**GitHub**（PR の活動。レビュー・コメント・コミット・マージ、PR / 作成者 / タイトル / ラベルで絞り込み） |

**1 つのタスクで複数のイベントトリガーは使えますが、イベントトリガーと時刻ベースのスケジュールは併用できません。** Scheduled tasks からは Skills を利用でき、ChatGPT Work で作成したものは Plugins も使えます。

ローカルプロジェクトでは、実行先を**作業中のチェックアウト**にするか、**隔離した Git worktree** にするかを選べます。worktree を選ぶと、タスクの変更が手元の未完了の作業と混ざりません。

### 使う前に確認すること

| 確認すること | 内容 |
|-------------|------|
| プランと権限 | イベントトリガーは対象プランとワークスペースでの有効化が前提。管理者が「Allow event-triggered scheduled tasks」で制御する |
| 対応する面 | 上記の Gmail / Slack / GitHub の Scheduled tasks のイベントトリガーは、**デスクトップアプリと CLI では使えない**（plugin 経由の MCP Events とは対応する面が別。下の節を参照） |
| 実行の前提 | デスクトップアプリのタスクは、**マシンとアプリが起動したまま**である必要がある |

役割で整理すると、**Skill = 手順の定義**、**Plugin = 外部接続**、**Scheduled task = 起動条件**、**worktree / サンドボックス = 実行境界**です。保守・共有したい処理は Skill 側に置き、タスク側には起動条件と対象だけを持たせると、後から読み解けます。

**→ ループとして設計する考え方は [ループエンジニアリング](../dev-methods/loop-engineering.md) を参照**

### 個人の定期作業・dots・Team Tasksを選ぶ

同じ依頼を定期的に繰り返すなら **Scheduled tasks**、状況に応じて次の作業を考えて続けてほしいなら **dots**、チーム共通のアカウントで定型業務を回すなら **Team Tasks** が候補です。後者2つはChatGPTの製品機能で、[Agents API / Responses API / Agents SDK](../dev-methods/harness.md#openai-agents-api--codexハーネスをマネージドapiで使う)を組み込む開発とは導入手順が異なります。

**dots は継続的な仕事の進捗を追い、状況が変わったときの次の作業とフォローを担います。Codex はソフトウェアの実装・デバッグ・テスト・レビューを担います。** 調査・分析・文書作成など、まとまった作業を任せる入口は ChatGPT Work です。dot は Work や Codex に作業を委譲し、その結果を確認して追加指示を出せます。役割は[公式の比較](https://learn.chatgpt.com/docs/dots#how-dots-compare-with-chatgpt-work-and-codex)に基づきます（2026-10-10 確認）。

| 選択肢 | 仕事の持ち方・実行主体 | 入力コンテキスト・共有範囲 | 提供元・状態（dots は2026-10-10、他は2026-10-01確認） |
|--------|----------------------|--------------------------|-----------------------------|
| 個人のScheduled task | 時刻・対応イベントで起動する。WebはCloud、ローカル作業は接続した端末で実行する。 | 独立タスクは保存した指示、チャット内タスクはそのチャットの文脈を使う。必要な資料・接続を明示する。 | Official / 対応面・プラン・workspace設定に条件あり。 |
| dots | 継続する責任を任せ、状況に応じてフォローする。専用のCloud computerで端末がオフでも作業できる。 | 会話、関連するChatGPT memory、dot自身のノートを参照する。メッセージ先の接続だけではアプリやPCのアクセスは増えない。 | Official / 段階的提供。対象プラン・地域・管理者設定に条件あり。 |
| Team Tasks | 時刻・対応イベントで起動し、チームのservice accountと設定済み接続でCloud実行する。 | 作成者の個人memory・カスタム指示・履歴は引き継がない。加入者は過去の実行結果・生成ファイルも閲覧できる。 | Official / workspaceのチーム作成・タスク管理権限と接続設定が前提。 |

**提供状態を一律にGAとは扱いません。** 2026-10-10 確認時点で dots は段階的提供中で、対象プランでも直ちに表示されるとは限りません。プラン・年齢・地域・workspace の条件があり、Enterprise では管理者による有効化が必要です。対象条件と利用枠は[公式Access](https://learn.chatgpt.com/docs/dots#access)、Team Tasksの管理条件は[公式ガイド](https://learn.chatgpt.com/docs/enterprise/teams)で確認してください。[DevDay 2026](https://learn.chatgpt.com/docs/whats-new/devday-2026)は2026-09-29の発表まとめで、全アカウントへの提供完了日ではありません。

#### dots の実行場所と接続を分ける

dot のクラウドコンピューターとブラウザーは、利用者の端末を閉じても作業を続けられます。連絡先・アプリ・ローカルPCはそれぞれ別の接続です。[公式の Computers and apps](https://learn.chatgpt.com/docs/dots/computers-and-apps)で、実行場所ごとの条件を確認します（2026-10-10 確認）。

| 場所・接続 | できることと前提 |
|------------|------------------|
| dot のクラウドコンピューター／ブラウザー | 調査・ファイル作成・ソフトウェア実行に使う。ローカルのブラウザーのログイン状態は引き継がない。画面を確認し、自分で操作するときは **Take over**、dot に戻すときは **Return control** を使う。 |
| 許可したローカルPC | デスクトップアプリの dot のプロフィールで **Computers → Your computer → Allow access** を確認して接続する。利用中はPCをオンラインにし、ChatGPTアプリを開いておく。CodexへのPC接続やWork Syncとは別の許可で、アクセスを外すには **Revoke access** を使う。 |
| 対応アプリ／Plugin | インストール・有効化・アカウント接続が必要。Gmail、Google Drive、GitHubなどの対応Pluginを、接続先の権限と実行環境の範囲で使う。メールを読む権限と送る権限は別で、ローカルSkillにはPC接続が必要。 |
| メッセージの連絡先 | ChatGPT、Slack、Teamsから同じdotとやり取りする。連絡先を追加するだけでは、他のアプリやPCへのアクセス、イベント監視は設定されない。 |

#### 作業の委譲・進捗・承認を確認する

[Tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory)では、dot は会話の合間にも進捗を追い、必要に応じて休止・再開すると説明されています。決まった時刻に繰り返す仕事には保存したスケジュールが必要です。対象・タイムゾーン・終了条件・通知先を伝え、**Scheduled** で確認します。

委譲先の新しいクラウドスレッドは各端末から確認でき、ローカルの Codex タスクは接続したPCで確認します。リポジトリとセットアップが必要なクラウドのコーディング作業には、事前に作成した Codex cloud environment を使います。**Activity** で進捗・出力・判断待ちを開き、実行が完了したかだけでなく、依頼した結果が得られたかを確認してください。新しいタスクには必要な指示と文脈が渡されますが、すべての会話が自動で渡るわけではありません。

[2026-10-09 の更新](https://learn.chatgpt.com/docs/whats-new/dots-october-9-2026)では、モバイルアプリからのdot作成に加え、既存Codexスレッドのフォローや、ChatGPT Workの自動化の確認・編集が案内されています。使うPC・接続・タスクの条件は上記の詳細ガイドと合わせて確認します。

アカウントへの変更や情報共有の前には、指示・既存のアプリ権限・組み込みの安全要件などに基づく自動チェックが入り、実行・承認依頼・本人への引き継ぎを判断します。**返信の下書きを頼むことは送信の許可ではありません。** 任意の custom rules で継続的な境界を追加できますが、アプリやPCのアクセス権を付与したり、必須の確認を解除したりするものではありません。詳細は[Control your dot](https://learn.chatgpt.com/docs/dots/controls)を参照してください（2026-10-10 確認）。

Team Tasksでは接続に使う外部アカウントの権限が実行範囲を決めるため、チームメンバー自身のアクセスより広い資料が見える場合があります。

### 外部の変化をきっかけに動かす — MCP Events

時刻ではなく、**外部で起きた変化（文書へのコメントなど）**をきっかけに ChatGPT の Work chats や dots で作業を始めるには、MCP Events に対応した MCP サーバーが必要です。MCP Events は draft の仕様で、ChatGPT は webhook による配信に対応しています。**対応する面は、上の Scheduled tasks のイベントトリガーとは別**で、MCP Events は Web の Work chats、デスクトップアプリで Cloud を選んだ Work chats、dots で使えます。購読条件・やること・終了条件を最初に決め、依頼した作業が新しいイベントを起こして繰り返さないかを確認します。**→ [MCP Events](../dev-methods/mcp-events.md)**

### 最初の結果を確認してから継続する

| 選択肢 | 最小手順と、人が確認すること |
|--------|----------------------------|
| dots | 最新のChatGPTモバイルアプリ、デスクトップアプリ、デスクトップのブラウザーで作成する（**mobile webは非対応**）。対象資料・任せる範囲・判断を求める条件を伝え、最初の出力の出典と抜けを確認する。 |
| Team Tasks | ChatGPTの **Scheduled → + New Task → Team** で所有チームを選ぶ。起動条件・タイムゾーン・指示・接続・モデルを確認して作成し、**Run now → Previous runs** で出典・出力先・閲覧者を点検する。 |

業務に使う指示の例は[継続作業のテンプレート](../business/use-cases.md#継続する案件確認とチームの週次報告)を参照してください。dotsの会話自体と、そこから始めるWork / Codexタスクは使用量の扱いが異なり、Team Tasksはworkspace creditsを使います。予算・上限は[公式dotsガイド](https://learn.chatgpt.com/docs/dots#access)と[Team Tasks FAQ](https://learn.chatgpt.com/docs/enterprise/teams#teams-and-team-tasks-faq)で確認します。

| 止めたいもの | 操作と確認 |
|--------------|------------|
| dotの主タスク | **Pause**。委譲タスクは **Activity**、定期作業は **Scheduled** で個別に止める。通話終了だけでは作業は停止しない。 |
| Team Taskの次回以降の起動 | タスクを一時停止する。停止・削除で実行中のrunが中断されるとは限らないため、runの状態と外部で完了した操作を確認する。 |

停止は完了済みの変更を取り消しません。[信頼性設計の停止・再開](../dev-methods/agent-reliability.md#7-pause--resume--cancel--rollback)と、[dotsの停止操作](https://learn.chatgpt.com/docs/dots/controls#stop-work)も参照してください。

---

## 7. 他のエージェントから設定と作業を引き継ぐ

Codex は、Claude Code・Cursor などから設定と直近の作業を取り込めます。

| 面 | 取り込み元 | 方法 |
|----|-----------|------|
| ChatGPT デスクトップアプリ | Claude Code / Claude Cowork / Cursor | 設定画面の Import。**自動更新**を有効にすると元の環境と同期を続けられる |
| Codex CLI | Claude Code / Cursor | `/import`。**直近 30 日・最大 50 chat**が対象 |

取り込める対象は、Instructions（`AGENTS.md` / `settings.json` / `config.toml`）、Skills / Plugins、プロジェクトフォルダ、project memories、chat、**MCP サーバー設定・Hooks・スラッシュコマンド・サブエージェント**です。**元の環境は変更も削除もされません。**

> **取り込んだ後に点検すること**: 公式ドキュメントは、ツール制限・MCP の認証設定・Hooks・Plugins・プロンプトテンプレートが**手動のフォローを要する場合がある**と明記しています。特に Hooks は設定された時点で自動実行されるため、[中身を確認してから](../dev-methods/skill-security.md)有効にしてください。

> 以前の `/import` は、実行中のタスク・リモートセッション・ローカルの app-server デーモンに接続中は使えませんでした。Codex CLI 0.157.0（2026-09-25）からは、**remote session と local background-server session でも使えます**。実行中タスクとの併用可否は、利用中の版の公式ドキュメントで確認してください。

### VS Code 1.141 で Codex chat を引き継ぐ

逆方向の引き継ぎとして、VS Code 1.141（2026-10-07、Stable）では、**同じマシン**の ChatGPT アプリまたは Codex CLI で始めた Codex chat を、履歴ごと VS Code の Agents window で続けられるようになりました。後から元のアプリへ戻すこともできます。

| 条件・制約 | 内容 |
|-----------|------|
| 前提 | VS Code で Codex を有効にし、Created Externally の session を表示しておく |
| 同時送信 | **送信できるのは 1 つのアプリだけ**。「This chat is open in another app」が出たら、ChatGPT アプリを完全に終了するか Codex CLI の session を抜けてから Retry する（下書きと添付は残る） |
| 利用上限 | ChatGPT の利用上限に達した後は、モデル選択で Copilot のモデルに切り替えて続けられる |

会話が同じでも、VS Code 側では built-in・extension・MCP の tool が加わり、承認と sandbox の設定も VS Code（Agent Host）側のものになります。**引き継いだ後に、使える tool・承認・接続先を確認**してください（1.138 の継続と同じ注意。[GitHub Copilot ガイド](../copilot/README.md#vs-code-1138-の-agent-host-と-codex-継続)）。出典: [VS Code 1.141 release notes](https://code.visualstudio.com/updates/v1_141)（2026-10-14 確認。実機での引き継ぎは未検証）。

---

## 8. サブエージェントへ作業を委任する

Codex には **subagents** という機能があります。**専門化した複数のエージェントを並列実行し、結果を 1 つの応答へ集約する**仕組みで、コードベースの探索や複数手順にまたがる機能実装など、**並列化しやすい複雑なタスク**に向くと公式ドキュメントは説明しています。

> **Skill とは別物です。** Skill は再利用できる手順・リソースの定義であり、subagent は**別の実行・会話コンテキストを持つ委任先**です。「Codex には Agents 相当の機能がなく Skill で代替する」という理解は誤りで、サブエージェントに Skill を使わせることもできます。

### 利用できる場所

| 面 | 内容 |
|----|------|
| ChatGPT Work | 対象アカウント向けに subagent のワークフローと活動を公開 |
| Codex（ローカル） | 既定で subagent ワークフローが有効 |
| ChatGPT デスクトップアプリ・Codex CLI・IDE 拡張機能 | エージェントの活動を表示（Subagents パネルで実行中・完了のスレッドを個別に確認できる） |

> 各 subagent は独自にモデル・ツール呼び出しを行うため、**通常より利用量（トークン消費）が増えます**。

### カスタムエージェントを定義する

`~/.codex/agents/`（個人用）または `.codex/agents/`（プロジェクト範囲）に TOML ファイルを置きます。

| フィールド | 内容 |
|-----------|------|
| `name` | エージェント名（必須） |
| `description` | いつ使うかの人間向けガイダンス（必須） |
| `developer_instructions` | エージェントの振る舞いを定義するコア指示（必須） |
| `model` / `model_reasoning_effort` / `sandbox_mode` | 任意設定 |

### 最小の依頼例（未検証）

以下は公式ドキュメントに基づく依頼文の例です。**このガイドでは実行して確認していません。** 試す場合は、まず読み取り専用の調査で挙動と利用量を確認してください。

```text
実行場所: Codex CLI（プロジェクト直下）
依頼:     このリポジトリを変更せず、README の内容とテスト構成の調査を
          別々のサブエージェントに依頼して、それぞれ根拠となったファイル
          パスとともにまとめてください。
確認すること: Subagents パネルで各スレッドが個別に完了しているか、
          まとめの根拠パスが実在するファイルを指しているか
前提:     各 subagent が独自にモデル呼び出しを行うため、通常の依頼より
          利用量が増えます
```

**→ 用語の違い全般は [ツール間の用語対照表](../../README.md#ツール間の用語対照表) を参照**

---

## 外部アカウントが必要なスキル

以下は Codex 単体では完結せず、**アカウントやコネクタ設定が前提**です。導入前に用意してください。

| 前提 | 該当スキル |
|------|-----------|
| Vercel / Netlify / Render / Cloudflare のアカウント | `vercel-deploy` / `netlify-deploy` / `render-deploy` / `cloudflare-deploy` |
| GitHub リポジトリへのアクセス権 | `gh-fix-ci` / `gh-address-comments` |
| Figma アカウントとファイル権限 | `figma` 系すべて |
| Notion アカウントとコネクタ | `notion-` 系すべて |
| Linear / Sentry のアカウント | `linear` / `sentry` |
| 対象アプリの起動（localhost 等） | `playwright` / `playwright-interactive` / `screenshot` |

> デプロイ系スキルは**本番環境に影響します。**実行前に対象環境と公開範囲を必ず確認してください。

---

## GitHub Copilot Skills との違い

| | **openai/skills** | **GitHub Copilot Skills** |
|--|------------------|--------------------------|
| 対象ツール | OpenAI Codex CLI | GitHub Copilot |
| 形式 | `SKILL.md` + スクリプト | `SKILL.md` + 関連ファイル |
| 用途 | ターミナルエージェント向けワークフロー | Copilot チャットのテンプレート |
| 配置場所 | `.agents/skills/` | `.github/skills/` |

> ツールごとの用語の違い全般は [ツール間の用語対照表](../../README.md#ツール間の用語対照表) を参照してください。

---

## 関連ドキュメント

- [Agent Skills カタログ](catalog.md) — 全スキル一覧（入力・生成物・確認すべき点つき）とカスタムスキルの作り方
- [デスクトップアプリが手元のデータを送っていたとき](../dev-methods/desktop-app-data-sent.md) — 分析をオフにしても未コミットの差分が送られていた件の確認と片づけ
- [Skills 最新動向](../trends.md) — `gh skill` など Skill の発見・配布・更新の仕組み
- [GitHub Copilot ガイド](../copilot/README.md) ／ [Claude Code ガイド](../claude-code/README.md) — 他ツールのカスタマイズ

## 参考リンク

- [openai/skills リポジトリ](https://github.com/openai/skills) — 公式スキルカタログ
- [Agent Skills – Codex 公式ドキュメント](https://developers.openai.com/codex/skills) — 公式スキル解説
- [Plugins – Codex 公式ドキュメント](https://developers.openai.com/codex/plugins) — Plugin の導入・権限・Marketplace（公式）
- [Codex MCP server removal](https://learn.chatgpt.com/docs/mcp-server) — 削除されたentry point、app serverへの移行、外部MCP接続への非影響（公式・2026-09-05）
- [ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog) — GPT-6.1 Solの提供条件とCodex CLI 0.158.0〜0.159.2の変更（OpenAI Docs）
- [Codex CLI 0.157.0 release](https://github.com/openai/codex/releases/tag/rust-v0.157.0) — network policy の継続適用、background server、`f` による fork、`/import` の対象拡大（公式・2026-09-25）
- [Models](https://learn.chatgpt.com/docs/models) ／ [Pricing](https://learn.chatgpt.com/docs/pricing) — Codex / Work のモデル選択と料金（OpenAI Docs）
- [Subagents – Codex 公式ドキュメント](https://learn.chatgpt.com/docs/agent-configuration/subagents) — Availability、カスタムエージェントの定義方法（公式・2026-09-09 確認）
- [openai/codex リポジトリ](https://github.com/openai/codex) — Codex CLI 本体
- [Codex CLI 公式ドキュメント](https://developers.openai.com/codex/cli) — CLI の使い方
- [Agents API overview](https://developers.openai.com/api/docs/guides/agents-api/overview) ／ [architecture](https://developers.openai.com/api/docs/guides/agents-api/architecture) — OpenAI管理のCodexハーネスと実行環境の選択（公式・Public Beta）
- [Scheduled tasks](https://learn.chatgpt.com/docs/automations) — 時刻・イベントでの起動、worktree、プラン要件（公式）
- [Import from another agent](https://learn.chatgpt.com/docs/import) — 取り込み対象・制限・取り込み後の点検項目（公式）

---

> **注意**: Experimental スキルはコミュニティ提供であり、OpenAI による品質保証はありません。本番環境での使用前に十分な検証が必要です。
