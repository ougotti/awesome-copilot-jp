# Claude Managed Agents をどこで動かすか — Anthropic・Amazon Bedrock・自社運用の分かれ目

> **対象ツール**: Claude Managed Agents（Claude API / Claude Platform on AWS / Amazon Bedrock / self-hosted） ｜ **実行環境**: Cloud ｜ **対象読者**: 業務の裏側でエージェントを動かす開発者・情報システムやセキュリティの担当者・クラウドの契約をまとめる人 ｜ **最終更新**: 2026-12-02

> Claude Managed Agents は、エージェントのループ・tool を動かす sandbox・session の記録を、まとめてサービスとして提供する仕組みです。これまでは Anthropic が運営する Claude API で使うのが基本でした。2026-11-12 に**自社の環境で動かす self-hosted 版（private beta）**が、2026-12-01 に **AWS が運営する Amazon Bedrock 版（preview）**が発表され、同じ名前のサービスを置ける場所が 4 つになりました。
>
> どこに置くかで、**運営と請求をするのは誰か**、**session の記録がどこに残るか**、**誰の ID で操作し、何が監査できるか**、**使えない機能は何か**が変わります。このページは、その違いを先に並べ、選ぶ前に決めることをまとめます。記載は **2026-12-02 に確認した Anthropic と AWS の公式ドキュメント・発表**に基づきます。実機・管理画面・API での検証はしていません。「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。価格と含まれる量は本文に書かず、公式ページへのリンクにします。

---

## 1. 何が起きたか

| 日付 | 出来事 | 提供元 / 状態 |
|---|---|---|
| 2026-11-12 | Anthropic が **self-hosted Claude Managed Agents** を発表。API・エージェントのループ・agent / session / 履歴の保存先まで、サービス全体を自社の環境で動かせる。利用は Anthropic の営業窓口（account team）に申し込む | Official / Preview（private beta） |
| 2026-12-01 | AWS が **Claude Managed Agents for Amazon Bedrock** を発表。AWS が運営し、AWS が請求する。14 のリージョンで利用できる | Official / Preview（AWS は "preview"、Anthropic の概要ページは "beta" と表記） |

- Anthropic の概要ページは、Managed Agents そのものが**すべてのモデルで beta** だとしています。Anthropic が運営する版も GA ではありません。
- 同じ日に、Claude を顧客のデータセンターで動かす AWS の取り組みも報じられましたが、本記事の対象は Managed Agents に絞ります。

## 2. 4 つの置き場所の違い

| 観点 | Claude API（Anthropic 運営） | Claude Platform on AWS | Amazon Bedrock（AWS 運営） | self-hosted |
|---|---|---|---|---|
| **状態** | Beta | Beta（Anthropic の概要ページの表記） | Preview（AWS のサービス条件上は Beta Service） | Private beta |
| **運営** | Anthropic | Anthropic | **AWS** | **自社** |
| **請求** | Anthropic | AWS Marketplace 経由 | AWS。preview の間は Managed Agents 自体に追加の料金はなく、モデルと AWS の資源（実行時間・ストレージ・ログなど）に払う | 自社の基盤の費用と、選んだモデルの提供元への支払い |
| **session の記録の置き場所** | Anthropic のサーバー | Anthropic が AWS の基盤の上で処理・保存（2026-09-18 より前に作った workspace は例外があると記載） | **Amazon Bedrock**。消すまで残る | **自社の PostgreSQL**。DB を付けないとメモリだけで、再起動で消える |
| **tool の実行場所** | Anthropic の cloud sandbox | Anthropic の sandbox、または自社の worker | **自社の AWS アカウント**の AgentCore Runtime のコンテナ（session ごとに 1 つ）、または自社の tool runner | 自社の worker と sandbox |
| **ZDR（データを保存しない契約）** | **対象外** | ドキュメントで確認できず | ドキュメントで確認できず | 記録は自社で持つため、Anthropic の概要ページが**唯一の例外**としている |
| **認証** | Claude API key | AWS の IAM（SigV4）または AWS の API key | **IAM role の資格情報だけ**。IAM user と root の署名は 403 | server の API key。OIDC でのシングルサインオンも可 |
| **記録・監査** | Console | CloudTrail（Managed Agents の多くの操作は data event として明示的に記録を有効にする必要がある） | CloudWatch・CloudTrail。ただし **preview の間は顧客の監査権（audit rights）はない**と AWS の制限事項ページに記載 | OpenTelemetry で書き出す |
| **使えるモデル** | Claude API のモデル | Claude API のモデル | Bedrock の inference profile の ID で指定 | Claude API（既定）・Bedrock・Google・Microsoft Foundry・自社の gateway から選ぶ |

**本記事の見立て**: 名前は同じでも、4 つは**運営者・請求先・記録の置き場所の組み合わせが違う別のサービス**として扱うのが安全です。とくに「Bedrock にある」と「AWS の中にある」は同じではありません。Claude Platform on AWS は AWS の請求と IAM を使いますが、運営は Anthropic です。

## 3. 置き場所を変えると使えなくなる機能

Anthropic が運営する版を基準に、公式ドキュメントが「ない」としている機能です（2026-12-02 確認）。

| 機能 | Amazon Bedrock | self-hosted |
|---|---|---|
| Environments API / cloud environments | なし | cloud environments はなし |
| Vaults（資格情報の保管） | なし | MCP の OAuth 用の資格情報はなし。環境変数の資格情報は egress gateway が必要 |
| Session budgets | なし | 記載なし |
| Files API・ファイルの session resource | なし | なし |
| Web search / web fetch | なし | 既定で無効 |
| URL で指定する MCP server | なし | allowlist が必要 |
| Skills（既製・自作） | Skills API ごとなし | 既製の docx / pdf / pptx / xlsx の Skill はなし |
| GitHub リポジトリの session resource | なし | 記載なし |
| Scheduled deployments | なし | なし（dreams も同じ） |
| Webhooks | なし | なし |
| Multi-agent session | coordinator 型だけ | coordinator 型だけ |
| Outcomes | なし | 記載なし |

このほか Bedrock では、**JWT や on-behalf-of（利用者の代理）での ID は private preview**、**同じ project の中で利用者ごとの分離はない**と書かれています。self-hosted は、platform.claude.com の Console に自社 server の中身が表示されないこと、**hosted の版から何も複製されない（session の履歴も含む）**ことが明記されています。

Claude Platform on AWS にも「対応していない機能」の一覧がありますが、本記事では全文を確かめられませんでした。[公式ページ](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws)で確認してください。

**本記事の見立て**: Anthropic の版で作ったエージェントが Skills・Files・web 検索・webhook・定期実行に頼っているなら、Bedrock や self-hosted へ**そのまま移すことはできません**。移す前に、使っている機能をこの表と照らします。

## 4. 選ぶ前に決めること

以下は本記事の提案です。

### 4-1. 記録を「誰の場所に」置く必要があるか

最初に決めるのは、session の記録（会話・tool の結果・出力）を置いてよい場所です。

| 社内の規程・契約の条件 | 候補 |
|---|---|
| 外部のサービスに記録を残さない（ZDR が必須） | 公式に ZDR の例外とされているのは **self-hosted だけ**。Bedrock と Claude Platform on AWS の ZDR の扱いは、ドキュメントで確認できなかったので、契約の窓口に書面で確かめる |
| 記録は自社の AWS アカウントの管理下に置く | Bedrock（記録は Bedrock、tool は自社アカウントのコンテナ）。ただし運営と記録の保管は AWS のサービス側 |
| AWS の請求にまとめたいが、機能は Anthropic の版に近いほうがよい | Claude Platform on AWS。記録を処理・保存するのは Anthropic |
| とくに制約はなく、機能を全部使いたい | Claude API |

記録は**消すまで残る**（Bedrock）か、**自分で持つ**（self-hosted）ため、どちらも保存期間と削除の手順を自分で決める必要があります。session の記録に個人情報や顧客データが入るなら、削除の担当と周期を運用に書いておきます。

### 4-2. 誰の ID で動き、誰が止められるか

- Bedrock は IAM role でしか呼べません。**エージェントごとに role を分け、その role の権限で止められる**ようにしておくと、問題が起きたときに 1 体だけ止められます。
- 同じ project の中で利用者ごとの分離はないため、**部署や用途ごとに project や account を分ける**かを決めます。
- self-hosted は server key・モデルの提供元の資格情報・環境の key の 3 つを持ちます。誰がどれを持ち、どう取り替えるかを先に決めます。

考え方は [AIエージェントのID・認可・委任権限](agent-identity.md) を参照してください。

### 4-3. preview の間に何を任せないか

Bedrock 版は preview で、**顧客の監査権は GA まで適用されない**と AWS 自身が書いています。self-hosted も private beta です。監査で説明が必要な業務（金融の照合、顧客への送信、本番の変更など）は、GA まで Claude API の版や既存の仕組みで続け、preview の版では**記録の置き場所と権限の切り方を試す**のにとどめるのが無難です。

### 4-4. 費用は「どこに出るか」を見る

Bedrock 版は Managed Agents そのものの料金が preview の間はかからない一方、**モデルの利用に加えて、実行時間・ストレージ・ログといった AWS の資源の費用**が別々に出ます。Anthropic の請求と AWS の請求を合わせて見ないと、全体が分かりません。予算の置き方は [エージェントの費用管理](agent-costs.md) を参照してください。料金は [Amazon Bedrock の価格ページ](https://aws.amazon.com/bedrock/pricing/) と Anthropic の価格ページで確認してください。

### 4-5. 移すときは「履歴は持っていけない」と考える

self-hosted は hosted の版から何も複製しないと明記しています。Bedrock についても、Anthropic の版との間で session を移す手段は、本記事では見つけられませんでした。**エージェントの定義（system prompt・tool・Skill に相当する手順）はリポジトリのファイルに置き、どの置き場所にも作り直せるようにしておく**と、移行や撤退が楽になります（[エージェントの周辺ツールが終わるとき](tool-exit-plan.md) の考え方と同じです）。

## 5. 確かめられなかったこと

2026-12-02 の時点で、次の点は公式ドキュメントで確認できませんでした。

- Bedrock 版と Claude Platform on AWS 版の **ZDR・HIPAA の扱い**
- Claude Platform on AWS の「対応していない機能」の全体と、Managed Agents の状態表示
- self-hosted の server software の料金（account team への問い合わせとされている）
- Anthropic が運営する版の Managed Agents の GA の予定
- 状態の表記の食い違い（AWS は "preview"、Anthropic の概要ページは "beta"）と、AWS の発表は CloudTrail での追跡を挙げる一方で制限事項ページは preview 中の監査権を否定している点。どちらも公式の記載をそのまま並べています

## 6. コミュニティの見方 — Hacker News

> 以下は Hacker News の利用者の意見で、公式の説明でも本記事の確認結果でもありません。

2026-12-02 の確認時点で、Bedrock 版・self-hosted 版の発表そのものを扱う、議論が進んだスレッドは見つかりませんでした（self-hosted の発表記事の投稿はありましたが、コメントはありませんでした）。

近い論点として、2026-06 のスレッド「[AWS Bedrock to require sharing data with Anthropic for Mythos and future models](https://news.ycombinator.com/item?id=48473166)」があります（2026-12-02 確認時点で 427 points・255 comments）。

- 規制のある業界の利用者から、Bedrock 経由でもデータの保持が求められると、ZDR の契約やデータの所在の規程と合わなくなる、という声が多く出ていました。
- 「Bedrock を選ぶ主な理由はデータの扱いだったのに、それが崩れる」という趣旨の意見もありました。
- 一方で、学習に使わないという Anthropic の約束を挙げ、契約上の問題だとする反論もありました。

**本記事の見立て**: このスレッドは Managed Agents の話ではありませんが、「**Bedrock にある = データの扱いが自社の AWS と同じ**とは限らない」という懸念は、[4-1](#4-1-記録を誰の場所に置く必要があるか) の確認と同じところを指しています。

## 関連ドキュメント

- [AI エージェントの実行基盤（ハーネス）](harness.md) — エージェントを動かす層の全体像
- [AIエージェントのID・認可・委任権限](agent-identity.md) — エージェントごとの ID と止め方
- [エージェントの費用管理](agent-costs.md) — 請求が複数に分かれるときの予算の置き方
- [長時間タスクの信頼性設計](agent-reliability.md) — Managed Agents の run の完了と業務の成功を分ける
- [金融サービス向けスキル](../business/financial-services.md) — Managed Agents API でのバックエンド展開の例
- [エージェントの周辺ツールが終わるとき](tool-exit-plan.md) — 定義をリポジトリに置き、移れるようにしておく

## 参考リンク

- [Claude Managed Agents for Amazon Bedrock is now available in preview](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) — 2026-12-01 の発表、リージョン、料金の扱い（AWS 公式・2026-12-02 確認）
- [Claude Managed Agents on Amazon Bedrock（ユーザーガイド）](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html) — 認証、記録の保存先、tool の実行場所（AWS 公式・2026-12-02 確認）
- [Limitations of Claude Managed Agents on Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html) — Anthropic の版との差、preview 中の監査権（AWS 公式・2026-12-02 確認）
- [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview) — 状態、置き場所ごとの差、ZDR の扱い（Anthropic 公式・2026-12-02 確認）
- [Self-hosted Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/self-hosted) — 構成、保存先、資格情報（Anthropic 公式・2026-12-02 確認）
- [Differences from the hosted service](https://platform.claude.com/docs/en/managed-agents/self-hosted/differences) — self-hosted で使えない・挙動が違う機能（Anthropic 公式・2026-12-02 確認）
- [Operate Claude Managed Agents inside your security perimeter](https://claude.com/resources/articles/self-hosted-claude-managed-agents) — 2026-11-12 の self-hosted の発表（Anthropic 公式・2026-12-02 確認）
- [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock) — Bedrock での Claude と Managed Agents の案内（Anthropic 公式・2026-12-02 確認）
- [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws) — 運営・請求・認証・対応していない機能（Anthropic 公式・2026-12-02 一部確認）
- [Hacker News: AWS Bedrock to require sharing data with Anthropic for Mythos and future models](https://news.ycombinator.com/item?id=48473166) — コミュニティの反応（2026-06 のスレッド・2026-12-02 確認）
