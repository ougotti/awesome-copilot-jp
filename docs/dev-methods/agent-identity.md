# AIエージェントのID・認可・委任権限

> **対象ツール**: ツール横断（Claude Code・Codex・GitHub Copilot ほか） ｜ **実行環境**: CLI / IDE / Cloud ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-11-07

> [Skill / Plugin のセキュリティ](skill-security.md)は Skill・Plugin という**導入するモノ**の確認手順を扱います。このページは、常駐・非同期・マルチエージェントで重要になる**エージェント自身をどう認証し、何を委任してよいかという設計判断**を独立して整理します。

---

## 1. なぜ AI エージェントにも固有 ID が必要か

エージェントに人間のパスワードや API キーをそのまま渡す設計は、初期段階では動きます。しかし次の場面で破綻します。

- **誰が実行したか分からない** — ログに残るのは人間のアカウントで、どのエージェント・どのタスクが操作したかを後から特定できない
- **失効の単位が粗い** — 1 つのエージェントを止めたいだけなのに、共有している人間の資格情報全体を失効させるしかない
- **権限の絞り込みができない** — 人間の資格情報はそのアカウントが持つ全権限を引き継ぐため、エージェントに必要な範囲だけを渡せない

米国 NIST は 2026-02-17 に **AI Agent Standards Initiative** を発表し、重点分野の 1 つに「AIエージェントのセキュリティとアイデンティティ」を挙げました。これを受けて NIST の ITL（Information Technology Laboratory）が 2026-02-05 に **AI Agent Identity and Authorization の concept paper** を公開し、意見募集を行っています。**エージェント固有の ID と権限設計**は、業界横断の標準化課題として扱われている段階にあります。

---

## 2. 人間の代理、サービスアカウント、エージェント固有 ID の比較

| 方式 | 誰として実行するか | 失効の単位 | 監査での見え方 |
|------|------------------|-----------|--------------|
| 人間の資格情報を共有 | その人間そのもの | 人間の資格情報ごと（エージェント単位では止められない） | ログ上、人間の操作とエージェントの操作を区別できない |
| サービスアカウント | 部門・システム単位の共有アカウント | サービスアカウントごと（複数エージェントが相乗りしていると影響範囲が広い） | 「どのシステムか」は分かるが「どのエージェント・どのタスクか」は分からない |
| エージェント固有 ID | エージェントそのもの | エージェント単位で個別に失効できる | 誰が・どのエージェントに・何を実行させたかを追跡できる |

**エージェント固有 ID が理想形ですが、必須ではありません。** 小規模な検証段階でサービスアカウントから始めるのは合理的な選択です。ただし「失効の単位」と「監査での見え方」が粗くなることは、その時点で認識しておく必要があります。

---

## 3. 認証／認可／委任／人間の承認の違い

これらを混同すると、設計の議論がすれ違います。

| 用語 | 問いへの答え |
|------|-------------|
| **認証（Authentication）** | このリクエストを送っているのは誰か |
| **認可（Authorization）** | その相手に、この操作を許可するか |
| **委任（Delegation）** | ある主体（親エージェント）が、別の主体（サブエージェント）に自分の権限の一部を渡すこと |
| **OAuth consent** | 利用者が外部providerへ、どのscopeで代理アクセスすることを許したか |
| **Session binding** | OAuth grantを、同意した利用者・agent sessionへ安全に結びつけること |
| **人間の承認（Human approval）** | 認証・認可の仕組みを通っていても、実行前に人間の判断を挟むかどうか |

**委任は「トークンを渡すこと」ではありません。** 子が親の権限をそのまま引き継ぐのか、それより狭い権限（attenuated）に絞って引き継ぐのかを決め、**子が親の代理として動いたことを記録する**ことが委任の本体です。「権限を渡した」で終わらせず、「どこまで渡したか」「誰の代理として動いたか」を残す設計が必要です。

**→ MCP・A2A それぞれの認証・認可の位置づけは [MCP と A2A — 役割の違いと併用方法](agent-protocols.md) を参照**

---

## 4. OAuth scope、token audience、短寿命 token、失効

[MCP の Authorization 仕様](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)と[Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)は、エージェントの権限設計に直結する原則を定義しています。

| 原則 | 内容 |
|------|------|
| **scope の最小化** | `scopes_supported` に全権限を並べない。まず低リスクな読み取りだけの最小スコープで始め、必要になった操作だけを都度昇格させる（`insufficient_scope` エラーで追加スコープを要求する） |
| **token audience の検証** | サーバーは「自分宛てに発行された token か」を検証する。audience を検証せず、他サービス向けの token を受理してはならない |
| **token passthrough の禁止** | MCP サーバーは、クライアントから受け取った token をそのまま下流の API へ転送してはならない（**明示的に禁止**）。転送するとレート制限や監査などの下流の制御をすべて回避でき、後から「どのクライアントが実行したか」を区別できなくなる |
| **短寿命 token** | 認可サーバーは token を短寿命にすることが推奨される。漏洩した token の影響範囲を、有効期限で限定する |
| **failure の扱い** | audience 不一致・期限切れの token は拒否する（401）。scope 不足は 403 で、必要な scope を明示して返す |

これらは「クライアント（エージェント）とサーバー（ツール）の間」の話です。エージェント同士の委任（次節）では、これに加えて「誰の代理として動いているか」を扱う必要があります。

---

## 5. End-user OAuth consentとsession binding

AIエージェントが利用者の代理でGitHubやSlack等へ接続する場合、少なくとも3つの主体を分けます。

| 主体 | 役割 | 確認すること |
|------|------|-------------|
| **End user** | agentを使う人 | 誰としてprimary IdPへsign inしたか |
| **Agent / Gateway** | 利用者の依頼を受けてtoolを呼ぶ | どの利用者・sessionのgrantを使うか |
| **Downstream provider** | GitHub、Slack等の外部サービス | どのscopeを許可し、どのtoken audienceへ発行したか |

ここで**認証済み**なのは「primary IdPが利用者を確認した」状態です。**OAuth consent済み**なのは「その利用者がdownstream providerへのscopeを許した」状態です。さらに、返されたgrantを別の利用者へ取り違えないよう結びつける処理が**session binding**です。

### 一般的な流れ

1. IDEやMCP clientから利用者をprimary IdPへ送り、組織内の利用者を認証する。
2. 接続したいdownstream providerと要求scopeを表示する。
3. 利用者がprovider側で認証し、scopeへのconsentを行う。
4. OAuth callbackをserver-sideで受け、stateやPKCE等を検証する。
5. 得られたgrantを、primary IdPで認証した利用者と対象session / connectionへbindingする。
6. tokenをvaultへ保存し、browser、IDE、prompt、ログへ露出させない。
7. tool call時に、対象利用者・provider・scope・audienceが一致するgrantだけを取り出す。
8. 接続、利用、更新、失効、再同意を監査ログへ残す。

**Consentは個別操作の承認ではありません。** 例えば「GitHub Issueの作成scopeを許可した」ことは、エージェントが今から作ろうとしている特定Issueの題名・本文・repositoryを承認したことにはなりません。削除、送信、購入、公開等は、OAuth consentに加えて実行直前のhuman approvalを置きます。

### AWS固有の実装例 — AgentCore Consent Portal

> **提供元**: Official（AWS） ｜ **状態**: `—`（公式発表にGA / Previewの明記なし） ｜ **確認日**: 2026-09-18

[Amazon Bedrock AgentCore IdentityのConsent Portal](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-consent-portal.html) は、上の流れをAgentCore Gateway向けにmanaged serviceとして提供する例です。Gatewayごとにhosted portalを作り、利用者をprimary OIDC IdPへ認証し、downstream providerごとの同意、session binding、token vaultへの保存を処理します。OAuth flowはserver-sideで完結し、**browserはtokenを保持しません**。

primary IdPとoutbound providerは別です。primary IdPはGatewayのJWT authorizerと同じOIDC issuerを使い、JWT access tokenを発行する必要があります。GitHub、Slack、Salesforce等はprimary IdPとしては使えませんが、agentが代理接続するoutbound providerとしては利用できます。

導入時は次を確認します。

- Gateway、primary IdP、outbound providerのissuer / audience / scopeが一致しているか。
- portalのexecution roleが、Gateway設定やOAuth client secretへ必要以上にアクセスできないか。
- token vaultのgrantを利用者、provider、Gateway単位で失効し、再同意できるか。
- CloudTrail等で、誰が接続し、どのproviderのgrantを使い、いつ失効したか追跡できるか。
- consent済みconnectionの存在を、不可逆操作の事前承認として扱っていないか。

これはAWS固有の実装であり、MCP Authorization仕様そのものではありません。他のGatewayやclientでは、同じsession binding、token保管、失効、監査を別の仕組みで実装します。

---

## 6. 親エージェントからサブエージェントへ渡してよい権限

サブエージェントへの委任で最も見落とされるのが、**権限の増幅**です。親エージェントが持つ権限をそのままサブエージェントに渡すと、サブエージェント側の実装ミスやプロンプトインジェクションが、親と同じ範囲の被害を生みます。

| パターン | 権限の渡し方 |
|---------|-------------|
| 単一エージェント | 権限の伝播なし。1 つの認可の範囲で完結する |
| サブエージェント（プロセス内） | 親が持つ権限の**部分集合**だけを渡す。タスクに必要な最小のスコープに絞る |
| A2A（エージェント間） | Agent Card が公開する能力の範囲でしか委任できない。相手が信頼できない場合、渡す権限はさらに狭める |

**判断基準は「このサブエージェントの担当作業に、渡そうとしている権限は本当に必要か」です。** 親が持つ権限をまるごと渡すのはデフォルトの選択にせず、都度絞り込みます。

**→ 単一・サブエージェント・マルチエージェントの構成そのものをいつ選ぶかは [マルチエージェントを使う境界線](multi-agent.md) を参照**

---

## 7. 所有者、実行主体、承認者、監査者の責任分界

権限の設計と、責任の所在は別の軸です。最低限、次の 4 者を分けて考えます。

| 役割 | 誰が担うか | 問い |
|------|-----------|------|
| **所有者（Owner）** | エージェントを動かすことを決めた人・チーム | このエージェントの存在に責任を持つのは誰か |
| **実行主体（Actor）** | エージェント固有 ID、またはそれに準ずる識別子 | 実際にリクエストを送ったのはどの ID か |
| **承認者（Approver）** | 不可逆な操作の実行前承認を行う人 | この操作を実行してよいと判断したのは誰か |
| **監査者（Auditor）** | ログ・記録を事後に確認する人・チーム | 何が起きたかを後から検証できるか |

同一人物が複数の役割を兼ねること自体は問題ではありません。**問題は、この 4 つを区別せずに「エージェントが勝手にやった」で済ませてしまうことです。** 実行主体が明確な ID を持っていれば、少なくとも「どのエージェントが」までは特定できます。

### 誰のための request かをモデル提供者に伝える — Claude API の user profiles（2026-10-20）

エージェントを自社のサービスに組み込んで顧客に提供すると、顧客のための request もすべて**自社の組織から**モデル提供者へ届きます。Claude API の **user profiles** は、request ごとに「どの最終顧客のための request か」を Anthropic に伝える仕組みです。これを付けておくと、安全上の執行措置（制限・利用停止）が組織全体ではなく**その 1 顧客だけ**に掛かり、ほかの顧客の traffic は止まりません（[User profiles](https://platform.claude.com/docs/en/manage-claude/user-profiles)、2026-10-22 確認。API での実行は未検証）。

| 項目 | 内容 |
|------|------|
| 作り方 | 顧客の登録時に `POST /v1/user_profiles` で 1 回作り、返った `uprof_` の ID を顧客の記録に保存する。**冪等ではない**ため、呼ぶたびに新しい profile ができる |
| 単位 | 自社サービスの利用者なら 1 人ごと（`access_type: application`、既定）、API を再販する相手なら 1 社ごと（`passthrough`）。自社の社内利用には付けず、**別の組織**に分ける（workspace を分けるだけでは足りない） |
| 付け方 | 顧客のための request すべてに `anthropic-user-profile-id` ヘッダー（SDK は `user_profile_id`、CLI は `--user-profile-id`）。Claude in Amazon Bedrock では request body の `user_profile_id` |
| 送る情報 | すべて任意。わからない値は送らない。氏名やメールアドレスを共有できないなら、自分で計算した hash（`name_hash` / `email_hash`）を送る。会話の内容は profile に含まれない |
| 執行の確認 | 2026-10-21 から profile に `enforcement_status`（`unrestricted` / `restricted` / `banned`）と `enforcement_actions` が付き、`enforcement_status[]` で絞り込める。開始・終了を [organization webhooks](https://platform.claude.com/docs/en/manage-claude/organization-webhooks)（Beta、アカウントチームへの連絡が必要）で受け取れる |
| 削除 | 顧客の退会や消去の依頼で `DELETE` する。Anthropic の trust & safety の記録は残る。削除後も約 10 分は同じ ID の request が通り得る |

`passthrough` の profile は会社を表すだけなので、1 人の利用者が特定できる request には Messages API の `metadata.user_id` も併せて送るよう公式が案内しています。これは本ページの「実行主体（Actor）」を、モデル提供者の側にも伝える設計です。

---

## 8. control plane が担う inventory・policy・telemetry・kill switch

組織でエージェントの数が増えると、個々のエージェントの設定だけでは管理できなくなります。[ハーネス](harness.md)の上位、あるいはハーネスの一部として、次の機能を持つ **control plane** が必要になります。

| 機能 | 何をするか |
|------|-----------|
| **inventory** | 組織内にどのエージェントが存在し、それぞれ何の ID で動いているかを一覧できる |
| **policy** | どのエージェントにどの scope・どの MCP サーバー・どの Plugin を許可するかを、個々の設定ではなく中央で管理する（[Skill / Plugin のセキュリティ 4 節](skill-security.md#4-組織で許可範囲を絞る)の MCP allowlists / `managed-settings.json` はこの一部） |
| **telemetry** | 各エージェントの実行ログを収集し、異常な挙動を検知できる |
| **kill switch** | 個別のエージェント ID を即時に停止・失効できる（人間の資格情報全体を止める必要がない） |

これは[AI エージェントの実行基盤（ハーネス）](harness.md)が「認証、スコープ、権限、配送、cron、監査、永続化」を引き受ける層として説明している内容と同じ層です。エージェント ID・権限の設計は、この control plane に何を管理させるかを決める前提になります。

---

## 9. 最小構成チェックリスト

導入時に、少なくとも次を満たしているかを確認します。

- [ ] エージェントは、人間の資格情報を直接共有していない（サービスアカウント以上の分離がある）
- [ ] scope は必要最小限から始まり、必要になった操作だけ昇格する設計になっている
- [ ] token の audience が検証されており、他サービス向けの token を受理しない
- [ ] MCP サーバーが、受け取った token を下流へそのまま転送していない（token passthrough になっていない）
- [ ] OAuth grantが、同意した利用者・session・providerへbindingされ、別利用者へ取り違えられない
- [ ] tokenはvault等へ保存され、browser、IDE、prompt、ログへ露出していない
- [ ] consentのscope、失効、再同意、利用履歴を監査できる
- [ ] サブエージェントへ渡す権限は、親の権限の部分集合に絞られている
- [ ] 不可逆な操作には、実行前の人間承認が入っている
- [ ] 所有者・実行主体・承認者・監査者を後から区別できるログが残る
- [ ] 個別のエージェント ID を即時に停止できる（kill switch がある）

---

## 対象外

- 特定 IdP（Identity Provider）の詳細なセットアップ手順
- パスワード・API キー・token そのものの掲載
- Microsoft Agent 365 等、特定製品の機能一覧
- 法的な責任主体についての断定（誰が法的責任を負うかは、本ページの対象外）

## 組織名義の実行と Gateway の利用者識別

2026-11-07 確認。[Copilot SDK の組織認証](https://github.blog/changelog/2026-10-27-github-copilot-supports-server-to-server-authentication/)（Official / Preview）は installation owner に費用・policy を帰属させます。短命 token と App の suspend / uninstall、`app_client_id` の監査を一組で設計します。条件は [Copilot ガイド](../copilot/README.md)へ集約しています。

Claude apps gateway では [2.1.312](https://github.com/anthropics/claude-code/releases/tag/v2.1.312) の `oidc.user_id_claim` が利用者識別、[2.1.314](https://github.com/anthropics/claude-code/releases/tag/v2.1.314) の `groups` が failover を含む routing、`guardrail_trace` が Bedrock filter の発火記録を担います（Official / GA）。識別子・routing・本文を含まない監査ログを区別します。実機での policy・課金・失効の検証は未実施です。

## 関連ドキュメント

- [GitHub Apps の Workload Federation — CI・AIエージェントの長期鍵を減らす](workload-federation-ci.md) — GitHub Actions から長期 App 秘密鍵なしで認証する条件と最小権限
- [MCP と A2A — 役割の違いと併用方法](agent-protocols.md) — MCP・A2A それぞれの認証・認可の位置づけ、未解決事項として挙げた agent identity・委任権限の集約先
- [チームで常設するエージェント](team-automations.md) — 作った人ではなく Copilot の名義で動き、リポジトリの所有者に課金される shared automation の例
- [共有したダッシュボードは誰のアクセスで動くか](../business/shared-data-access.md) — 見る人ではなく作った人のアクセスで問い合わせが動く Claude Data の live sharing の例
- [AI エージェントの実行基盤（ハーネス）](harness.md) — 認証・権限を引き受ける control plane の層
- [Claude Managed Agents をどこで動かすか](managed-agents-hosting.md) — Bedrock 版は IAM role だけで呼べ、self-hosted 版は 3 種類の資格情報を持つなど、置き場所で ID の持ち方が変わる例
- [Skill / Plugin のセキュリティ](skill-security.md) — 導入前の確認手順、MCP allowlists による組織統制
- [エージェントに外部操作を与える手段の選び方](tool-selection.md) — 読み取り／入力／送信・購入・削除で分ける承認境界

## 参考リンク

- [NIST: Announcing the "AI Agent Standards Initiative"](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure) — 2026-02-17 発表
- [NIST: New concept paper on identity and authority for software agents](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents) — 2026-02-05 公開
- [NIST: Summary Analysis of Responses to the RFI Regarding Security Considerations for AI Agents](https://www.nist.gov/publications/summary-analysis-responses-request-information-regarding-security-considerations-ai) — 2026-05-18 公開
- [MCP Authorization（2025-11-25 版）](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) — OAuth 2.1 準拠、scope・token audience の仕組み
- [MCP Security Best Practices（2025-11-25 版）](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) — token passthrough 禁止、scope minimization、confused deputy 問題
- [AgentCore Identity managed consent portal](https://aws.amazon.com/about-aws/whats-new/2026/09/amazon-bedrock-agentcore/) — hosted portalとIDE / MCP client向けsession bindingの発表（AWS公式・2026-09-01）
- [Configure a consent portal](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-consent-portal.html) ／ [Prerequisites](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity-consent-portal-prerequisites.html) — primary IdP、Gateway、outbound provider、server-side token flow（AWS公式）
- [Manage end-user OAuth consent for AI agents](https://aws.amazon.com/blogs/machine-learning/manage-end-user-oauth-consent-for-ai-agents-with-amazon-bedrock-agentcore/) — session binding、token vault、CloudTrailの実装例（AWS公式・2026-09-14）
