# エージェントの統制ポリシーを公開する前に確かめること — Kiro Governance Language を例に

> **対象ツール**: ツール横断（Kiro Enterprise Management・Kiro Governance Language、GitHub Copilot の enterprise managed settings、Claude Code の managed settings） ｜ **実行環境**: IDE / CLI / Cloud ｜ **対象読者**: エージェントの利用を組織で管理する人・情報システム部門・セキュリティ担当 ｜ **最終更新**: 2026-12-03

> 2026-11-30、AWS は Kiro の組織向け統制 **Kiro Enterprise Management** と、その方針を YAML で書く **Kiro Governance Language（KGL）** を一般提供にしました（11-10 から Preview）。使ってよいモデル、MCP サーバーとツール、シェル、ファイルの読み書き、Web 検索などを、組織・グループ・利用者の単位で `allow` / `ask` / `deny` に分け、IDE・CLI・Web・Kiro Crew へまとめて配ります。GitHub Copilot と Claude Code にも同じ種類の仕組みがあり、「方針を 1 か所に書いて配る」形がそろってきました。
>
> このページは KGL を具体例にして、**統制ポリシーを公開する前に確かめること**（誰が強制するか、規則を 1 行足したときに既定がどう変わるか、いつ届くか、誰が変えたかをどう残すか、効いていることをどう確かめるか）をまとめます。記載は **2026-12-03 に確認した Kiro の発表・ドキュメント**と、本ガイドの既存ページに基づきます。**実機・管理画面での検証はしていません。**「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。

---

## 1. 11-30 に何が出たか

| 構成要素 | 提供元・状態 | 何をするか |
|---|---|---|
| **Kiro Enterprise Management** | Official / GA（2026-11-30。11-10 から Preview） | Kiro のサービスから、規則・設定・配布ファイル（steering・Skill・Power）をプロファイルの全利用者へ届ける |
| **Kiro Governance Language（KGL）** | Official / GA | 上の方針を書く YAML の形式。コンソールのフォーム画面・YAML 画面・AWS CLI・API で編集できる |
| **クレジットプール** | Official / GA | 組織でクレジットをまとめ、利用者・グループごとに上限を付ける |
| **共有 Kiro Crew** | Official / 状態の記載なし | 常駐エージェント [Kiro Crew](harness.md#kiro-crew--常駐して動き続けるハーネス) をチームで共有する。Crew ごとに ID・権限・推論の予算を持つ（[8 節](#8-共有-kiro-crew-は別の論点)） |
| **`managed-settings.json`**（既存） | Official / — | 管理者が各マシンに置く方針ファイル。Enterprise Management とは**別の仕組み** |

- 対象のクライアントは Kiro CLI 3.1.0 以降、Kiro IDE 1.4.154 以降、Kiro Web、Kiro Crew LTS です。
- 前提は、us-east-1 か eu-central-1 にある Kiro プロファイルと、IAM Identity Center・Okta・Microsoft Entra ID のいずれかです。新しく作ったプロファイルでは既定で使え、既存のプロファイルは設定画面から移行します。**移行は一方向で、元に戻せない**と docs にあります。
- プランごとの対象や料金は、本記事では書きません。[Kiro Enterprise](https://kiro.dev/enterprise/) で確かめてください。

## 2. 誰が強制するかを、項目ごとに分ける

KGL の規則は 1 つのファイルに並びますが、**規則を守らせる場所は項目によって違います**。reference のページは次の 4 つに分けています。

| 強制する場所 | 対象の capability（例） | 条件 |
|---|---|---|
| **Kiro のサービス** | `model_use`、`apikey_create`、`web_search`、`web_fetch`（Web 検索の結果に対して） | すべてのクライアント |
| **クライアント** | `mcp`、`fs_read`、`fs_write`、`shell` | CLI 3.1.0 以降・IDE 1.4.154 以降・Crew LTS |
| **ローカルの sandbox** | `sandbox_network` | CLI 3.7.0 以降・IDE 1.6.2 以降 |
| **Kiro Crew** | `messaging`、`cron`、`network_egress`、`browser_use` など Crew 専用の項目 | Crew LTS |

docs は、**クライアントが強制する項目は、手元のマシンの管理者権限を持つ利用者なら回避できる**と明記しています。各マシンに置く `managed-settings.json` にも同じ注意書きがあります。また、組み込みのファイル操作とリモートの MCP サーバー（HTTP / SSE）は、ローカルの sandbox の外です。

**本記事の見立て**: 「MCP サーバーを止めた」「シェルで `sudo` を止めた」という規則は、利用者のマシンで動くクライアントの協力が前提です。利用者に端末の管理者権限を渡している組織では、これを最後の防御線と考えず、端末管理・ネットワーク側の制御・監査と組み合わせます。逆に、モデルの利用と API キーの発行はサービス側で止まるので、**クライアントの版や端末の状態に左右されない統制**として使えます。

同じ考え方は他のツールにもあります。Copilot の local sandbox はリモートの MCP サーバーを囲わず、Claude Code の sandbox は Bash などの実行だけを隔離します（[実行場所ごとの隔離境界を分ける](skill-security.md#実行場所ごとの隔離境界を分ける)）。

## 3. 規則を 1 行足すと、既定が変わる

KGL で一番間違えやすいのは、**規則がないときの既定**です。docs によると、capability は 2 種類に分かれます。

| 規則がないとき | capability |
|---|---|
| **拒否**（許可する規則が必要） | `model_use`、`apikey_create`、Crew の `messaging_channel`・`messaging`・`network_egress` |
| **統制しない**（クライアントの既定に従う） | `fs_read`、`fs_write`、`shell`、`web_search`、`web_fetch`、`mcp` |

注意が要るのは後者です。**統制しない項目に規則を 1 つでも書くと、そのプロファイルの全員に対して、その項目が既定で拒否になります。** 拒否の規則でも、`when` が特定の利用者にしか一致しない規則でも同じです。docs 自身が「1 人のためにシェルの拒否を書いたら、全員のシェルが止まる」という例を挙げています。

次の例は、この挙動を説明するために本記事で書いたもので、実機では試していません。

```yaml
version: "0.1"
rules:
  # 契約社員グループにだけ、MCP サーバーの使用を確認つきにしたい
  - capability: mcp
    effect: ask
    when: 'groups in ["<契約社員グループの ID>"]'
# 意図: 他の人は今までどおり
# 実際: mcp に規則ができたので、許可の規則に一致しない人は MCP が既定で拒否される
```

ほかにも、docs は次の点を注意として挙げています。

- **任意のキーの書き間違いはエラーにならず、その規則が全体に効きます。** たとえば `match:` を `matches:` と書くと、一致の条件がない規則として扱われます。
- **`match` も `exclude` もない `allow` は、その capability のすべての使用を確認なしで許可します。**
- `~/.ssh/**` や AWS の認証情報などの保護されたパスは既定で閉じていますが、`fs_read` の `allow` で開いてしまうことがあります。docs は `ask` か狭い `match` を勧めています。
- `sandbox_network` は、`builtin` や `all` のようなグループ指定の規則で触れただけでも、既定の拒否に切り替わります。
- 2026-12-03 時点で、**`mcp` の拒否が既存の `mcp.json` のサーバーを止めない場合がある**、**`mcp` の拒否が `web_fetch` まで止める**、などの既知の問題が調査中として載っています。

一方、各マシンに置く `managed-settings.json` は書き方が厳しく、**不明なフィールドがあるとファイル全体を拒否し、JSON の書式誤りではすべてのツール呼び出しを止める（fail-closed）**と docs にあります。また、このファイルには `allow` を書けません（`deny` と `ask` だけ）。**同じ Kiro の中でも、書き間違いが「全部止まる」側に倒れる仕組みと「全部に効く」側に倒れる仕組みがある**ことになります（本記事の見立て）。

## 4. 規則がぶつかったとき

| 場面 | 決まり方（docs の記載） |
|---|---|
| 複数の規則が一致する | 順番は関係なく、一致したすべての規則を合わせる。**`deny` が 1 つでもあれば `allow`・`ask` より優先** |
| 組織の方針と利用者の手元の設定 | **より厳しいほうが優先**。手元の設定で方針を緩めることはできない |
| 設定値（`default_model` など） | `!locked` を付けると利用者は変えられない。`!replace` は利用者が変えられる（`default_model` のみ） |
| 複数のグループに属する人の sandbox | ファイル・ネットワークとも、**一番厳しいモード**が効く |
| 複数のグループに属する人のクレジット上限 | 利用者個人の上限 → 所属グループの中で一番高い上限 → プロファイルの上限、の順 |
| `ask` を使えない項目 | `model_use`、`apikey_create`、`sandbox_network` と Crew 専用の多くの項目は、`allow` か `deny` だけ |

クレジット上限だけは「一番高いグループの値」が効く点に注意してください。**制限を強めるつもりで新しいグループを作っても、上限は緩む方向に働くことがあります**（本記事の見立て）。費用の上限の考え方は [エージェントの費用管理](agent-costs.md) を参照してください。

## 5. いつ届き、いつ効くか

| 対象 | 届くタイミング（docs の記載） |
|---|---|
| 規則と設定 | **5 分ごと**、またはクライアントの再起動時に同期。実行中のセッションは次の更新で反映 |
| 配布ファイル（steering・Skill・Power） | **セッション開始時に 1 回**。実行中のセッションは次のセッションまで古いものを使う |
| 下書き | 誰にも影響しない。**Publish したときだけ**全利用者へ一度に届く |
| 過去の版 | 版番号つきで残り、戻せる（戻すと新しい版として公開し直される） |

- steering ファイルは `.md` の拡張子がないと、**届いても Kiro が読み込まない**と docs にあります。
- 規則の反映には最大で数分のずれがあり、配布ファイルは長いセッションほど古いまま残ります。**「方針を変えた瞬間に全員に効く」前提で手順を組まない**ことを勧めます（本記事の提案）。止める必要がある変更では、利用者に再起動を依頼するか、サービス側で強制される項目（モデルの利用など）で止めます。

## 6. 誰が変えたか、効いているか

### 6-1. 変更の記録は別に残す

docs によると、API の `createdBy`・`updatedBy`・`publishedBy` には**呼び出した人ではなくサービスロールが入ります**。誰が方針を変えたかを追うには、版番号と時刻を手がかりにすることになります。

**本記事の提案**: KGL のファイルを Git のリポジトリで管理し、レビューを通したものだけを API で Validate → Publish する流れにします。誰が何を変えたかは Git の履歴と PR に残し、コンソールで直接編集できる人は絞ります。これは [AI に PR の承認を任せる前に決めること](ai-pr-approvals.md#4-方針をどこに置き誰が変えられるか) で、方針ファイルの変更を `CODEOWNERS` で守ると勧めたのと同じ考え方です。

### 6-2. 効いていることを確かめる

| 方法 | 確かめられること |
|---|---|
| クライアントを再起動し、CLI の `/model` を見る | 許可したモデルだけが一覧に出るか |
| CLI の `/sandbox`、IDE のステータスバーの「Sandbox」 | sandbox の設定が届いているか |
| OpenTelemetry へのイベント送信 | ツール呼び出しごとのツール名・種類（組み込み・MCP・Skill）・結果・MCP サーバー名、モデル要求ごとのクレジットとモデル。発表によると、**プロンプト・応答・コード・ファイルの内容は含まれない** |
| プロンプトのログ（S3） | 内容まで残したい場合。保存先を設定しないと Publish がエラーになる |

**本記事の提案**: 方針を変えたら、変えた項目に一致する操作と一致しない操作を 1 つずつ試し、OpenTelemetry のイベントで結果（許可・確認・拒否）を確かめます。特に [3 節](#3-規則を-1-行足すと既定が変わる) の「既定が拒否に切り替わる」項目では、**規則の対象にしていない利用者**で試すことが大切です。

## 7. 他のツールの同じ仕組みと並べる

| 観点 | Kiro Enterprise Management | GitHub Copilot の enterprise managed settings | Claude Code の managed settings |
|---|---|---|---|
| 方針を置く場所 | Kiro のサービス（コンソール・API）。別に各マシンの `managed-settings.json` もある | 組織の `.github-private` リポジトリの `copilot/managed-settings.json` | 各マシンの managed settings、またはサーバーから配る managed settings。MCP は `managed-mcp.json` |
| 規則の優先 | `deny` が優先。方針と手元の設定ではより厳しいほう | `deny` → `ask` → `allow` | managed を下位の設定で弱められない方向に、版ごとに修正が続いている |
| モデルの制限 | `model_use`（規則がなければ拒否） | Copilot の model policy | `availableModels`・`availableModelsMatch`・`deniedModels` |
| 書き間違いの扱い | KGL の任意キーの誤りは**規則が全体に効く**。`managed-settings.json` は fail-closed | enterprise の画面の validator で、書式誤りや無効な team mapping を表示 | 読めない `managed-mcp.json` は fail-closed（2.1.271）。managed `sandbox` の無効な値はその値だけ fail-closed（2.1.283） |
| 届かない経路の注意 | クライアント強制の項目は、管理者権限のある利用者が回避できる | Copilot CLI 1.0.88 より前は、ACP などで公開したセッションに方針が効かなかった | 組織のサービスキーなど、利用者に紐づかない資格情報には claude.ai 側のモデル制限が効かない |
| 詳しいページ | 本ページ | [Skill / Plugin のセキュリティ 4 節](skill-security.md#4-組織で許可範囲を絞る)・[validator](../copilot/README.md#managed-settings-を-validator-で確認する) | [新しいモデルを検証前に使わせない](../claude-code/basics.md#新しいモデルを検証前に使わせない--availablemodelsmatch-と-deniedmodels) |

Copilot と Claude Code の列は、本ガイドの既存ページの記載をまとめたものです。各ツールの最新の挙動は、それぞれのページと公式 docs で確かめてください。

**本記事の見立て**: 3 つとも「`deny` が勝つ」「手元で緩められない」という方向はそろっています。違いが大きいのは、**書き間違いや未対応の項目がどちらに倒れるか**と、**規則がない項目の既定**です。複数のエージェントを使う組織で「MCP サーバーは承認済みのものだけ」という同じ方針を書くときも、ツールごとに既定と失敗の倒れ方を確かめてから訳す必要があります。

## 8. 共有 Kiro Crew は別の論点

同じ 11-30 の発表には、Kiro Crew をチームで共有する仕組みも入っています。発表によると、共有された Crew は**それぞれ固有の ID・アカウント・権限・推論の予算**を持ち、Crew が作る PR には Crew の ID が付きます。チームは同じメモリ・Skill・スケジュールを使い、依頼・修正・承認はそれぞれ行った人に結び付けて記録されます。メンバーを足しても Crew の権限は変わらず、リポジトリの承認ルールも上書きしない、とされています。

ただし、**共有 Crew の状態（GA か Preview か）は、確認した発表には書かれていません**。また、KGL の Crew 専用の規則が共有 Crew にどう適用されるかも、確認した範囲では具体的な記載がありませんでした。エージェントに固有の ID を持たせるときの考え方は [AIエージェントのID・認可・委任権限](agent-identity.md) を、共有メモリの扱いは [エージェントのメモリ](agent-memory.md) を参照してください。

## 9. 公開前のチェックリスト（本記事の提案）

1. 守りたいものごとに、**どこで強制される capability か**（サービス・クライアント・sandbox・Crew）を確かめる。クライアント強制の項目だけに頼らない。
2. 今回はじめて規則を書く capability を洗い出す。**統制しない項目に規則を足すと全員が既定で拒否になる**ので、必要なら全員向けの `allow` を同時に書く。
3. `match` のない `allow`、`fs_read` の広い `allow` がないかを見る。
4. YAML のキー名を 1 つずつ確かめる（`match`・`exclude`・`when`）。書き間違いはエラーにならない。
5. 既知の問題（`mcp` の拒否まわり）に当たる規則でないかを、公開前に docs で確かめる。
6. 方針は Git で管理し、レビューを通してから Validate → Publish する。
7. 公開後、**規則の対象にした人と、していない人**の両方で、許可・確認・拒否になるかを OpenTelemetry のイベントで確かめる。
8. 長いセッションに古い steering・Skill が残ることを前提に、急ぐ変更では再起動を依頼する。

## 10. コミュニティの見方 — Hacker News

> 以下は Hacker News の検索結果で、公式の説明でも本記事の確認結果でもありません。

2026-12-03 の確認時点で、Kiro Enterprise Management・KGL・共有 Kiro Crew を扱った Hacker News の投稿で、議論が進んでいるものは見つかりませんでした。

- Kiro Crew の新しい版を紹介した投稿（[item 50712641](https://news.ycombinator.com/item?id=50712641)）には投稿者本人のコメントが 1 件だけあり、仕事で使った個人の感想として、長く動くエージェントを並べて動かす画面の使いやすさを挙げていました。組織での統制には触れていません。
- 同じ週には、特定の製品に依存しない **MCP サーバーの統制ゲートウェイ**を OSS で公開した投稿（[item 50730419](https://news.ycombinator.com/item?id=50730419)）もありましたが、確認時点ではコメントはありませんでした。

## 11. 確かめられなかったこと

- 実機・管理画面・API での検証はしていません。
- クライアントがオフラインのとき、方針がどう扱われるか（最後に受け取った方針を使い続けるか）は、確認したページに記載がありませんでした。
- 利用者が自分の API キーで Kiro を使う場合と方針の関係は、確認したページに記載がありませんでした（`apikey_create` は、自動化用の API キーの発行を制御する項目です）。
- Enterprise Management の規則と、各マシンの `managed-settings.json` の規則が同じ操作に一致したときの関係は、docs に明記がありません。reference の「方針と手元の設定ではより厳しいほう」という記載から、両方が効いてより厳しいほうになると読めますが、本記事の推測です。
- `managed-settings.json` の Windows・Linux での置き場所は、確認時にページの該当部分を読めませんでした。
- OpenTelemetry のイベントの属性名は確認していません。

## 関連ドキュメント

- [Kiro Crew 0.17 への移行時に、無人実行の権限を見直す](kiro-crew-upgrade.md) — 無人実行の権限・認証・クレジットの変更とアップグレード前後の確認
- [Skill / Plugin のセキュリティ](skill-security.md) — Copilot の MCP allowlist・managed permissions、Claude Code の managed MCP、実行場所ごとの隔離境界
- [AI に PR の承認を任せる前に決めること](ai-pr-approvals.md) — 方針ファイルを誰が変えられるか、という同じ型の論点
- [AIエージェントのID・認可・委任権限](agent-identity.md) — エージェント固有の ID と権限の設計
- [AI エージェントの実行基盤（ハーネス）](harness.md) — Kiro Crew の構成と、Kiro の利用状況の OpenTelemetry 送信
- [エージェントの費用管理](agent-costs.md) — 上限と配分の設計
- [Claude Code のカスタマイズ機能](../claude-code/basics.md) — managed settings の版ごとの変更
- [Claude の組織プランで既定がオンに変わるとき](../claude-code/default-changes-2027-01.md) — 未設定のままだと既定がオンに変わる機能と、オフのまま残す操作

## 参考リンク

- [Kiro enterprise management offers policy-as-code governance and OpenTelemetry](https://kiro.dev/blog/enterprise-management/) — 発表。GA、統制の対象、適用するクライアント、OpenTelemetry の記録内容（Kiro 公式・2026-11-30 公開・2026-12-03 確認）
- [Enterprise Management preview: one policy for every Kiro client](https://kiro.dev/changelog/general/enterprise-management-preview/) — Preview の開始と当時の対象（Kiro 公式・2026-11-10・2026-12-03 確認）
- [Enterprise Management](https://kiro.dev/docs/enterprise/enterprise-management/) — 全体像と `managed-settings.json` との関係（Kiro Docs・2026-12-03 確認）
- [KGL reference](https://kiro.dev/docs/enterprise/enterprise-management/kgl/) — 書式、capability、`deny` の優先、既定の拒否、書き間違いの扱い（Kiro Docs・2026-12-03 確認）
- [Enterprise Management reference](https://kiro.dev/docs/enterprise/enterprise-management/reference/) — 強制する場所、届くタイミング、上限、既知の問題（Kiro Docs・2026-12-03 確認）
- [Getting started](https://kiro.dev/docs/enterprise/enterprise-management/getting-started/) — 前提、移行、適用の確かめ方（Kiro Docs・2026-12-03 確認）
- [Permission policies](https://kiro.dev/docs/enterprise/governance/permissions/) — 各マシンに置く `managed-settings.json`、fail-closed、回避できる点（Kiro Docs・2026-12-03 確認）
- [Kiro launches a shared, self-learning AI workspace](https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise) — 共有 Kiro Crew の発表（Amazon 公式・2026-11-30 公開・2026-12-03 確認）
- [Hacker News: Kirocrew Release v0.14.0](https://news.ycombinator.com/item?id=50712641) / [Show HN: Open-source governance gateway for MCP tool servers](https://news.ycombinator.com/item?id=50730419) — コミュニティの投稿（2026-12-03 確認）
