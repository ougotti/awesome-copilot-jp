# 長時間タスクの信頼性設計

> **対象ツール**: ツール横断（Claude Code・Codex・MCP・LangGraph ほか） ｜ **実行環境**: CLI / Cloud ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-11-07

> [ループエンジニアリング](loop-engineering.md)はエージェントを反復実行する方法と停止条件を、[AI エージェントの実行基盤（ハーネス）](harness.md)は実行環境を扱います。このページはその間にある、**長時間・多段階の仕事で小さな失敗が累積する問題**と、それを抑える信頼性設計を扱います。評価ツールや telemetry の網羅ではなく、**実行中の故障を前提にした** checkpoint・再開・冪等性・検証・reliability budget が対象です。

---

## 1. 「長く動ける」と「長い仕事を正しく完了できる」の違い

METR の **time horizon**（人間専門家がそのタスクを完了するのにかかる時間で、AI にとっての難易度を測る指標）は、しばしば「AI が連続稼働できる時間」と混同されます。METR 自身がこの混同を明示的に否定しています。

> the 50%-time horizon is the length of task in our suite... rather than the time an AI spends to complete the task

> AI agents are typically several times faster than humans on tasks they complete successfully

**time horizon が測っているのはタスクの難易度**であり、エージェントが実際に何時間稼働し続けたかではありません。「長時間動かせるようになった」ことと「長く複雑なタスクを正しく完了できる」ことは別の主張です。このページが扱うのは後者、**難易度の高い長時間タスクを、失敗を前提にどう完了させるか**です。

---

## 2. ステップ数が増えると失敗が累積する理由

各ステップの成功率が 99% でも、100 ステップ連続で成功する確率は 0.99^100 ≈ 37% まで落ちます。**個々のステップの精度だけを上げても、ステップ数が増えれば全体の成功率は下がり続けます。**

長時間タスクの信頼性設計は、この前提から始まります。「失敗をゼロにする」ことを目標にせず、**失敗を検出し、局所化し、再開できる**ことを目標にします。

---

## 3. タスク分割と checkpoint 境界

長いタスクを 1 つの不可分な実行として扱うと、途中で失敗したときに最初からやり直すしかなくなります。**checkpoint を挟める単位にタスクを分割する**ことが、再開可能性の前提です。

分割の目安は「その時点までの結果を、外部から検証できるか」です。検証できない粒度で区切っても、checkpoint が実質的に機能しません（[6 節](#6-中間成果物と終了条件の検証)）。

MCP の **Tasks**（2025-11-25 版仕様、experimental）は、この考え方をプロトコルレベルで実装した例です。

> Tasks are durable state machines that carry information about the underlying execution state of the request they wrap, and are intended for requestor polling and deferred result retrieval.

タスクは常に `working` から始まり、一意な `taskId` を持つ状態機械として管理されます。そこから直接 `completed` / `failed` / `cancelled`（終了状態）へ遷移するのが基本ですが、受信側が追加入力を必要とする場合に限り、`input_required` という**任意の中間状態**を経由できます（`input_required` から `working` へ戻ることも、そのまま終了状態へ進むこともできます）。**この「状態を持つ実行単位として扱う」という発想が、checkpoint 境界の設計そのものです。**

---

## 4. retry、timeout、backoff、fallback

| 要素 | 設計する内容 |
|------|-------------|
| **retry** | 失敗したステップだけを再試行する。全体をやり直さない |
| **timeout** | ステップごとに上限を設ける。応答がないまま待ち続けない |
| **backoff** | 再試行の間隔を広げる（指数バックオフ等）。障害中の相手へ再試行を集中させない |
| **fallback** | 再試行しても解決しない場合の代替手段、または人間への引き継ぎ |

**これらは「エラーを消す」ためではなく、「エラーの種類を切り分ける」ために設計します。** 一時的な障害（retry で解決する）と、恒久的な失敗（fallback が必要）を同じ扱いにすると、無限に再試行し続けるループや、諦めるべきでない場面で早々に諦めるループになります。

MCP Tasks の TTL（`ttl`）も、この設計の一部です。**タスクの保持期限を明示し、期限が切れれば破棄してよい**という前提を置くことで、リソースが無制限に積み上がることを防ぎます。

---

## 5. 冪等性、重複実行、外部副作用の扱い

retry・再開のいずれも、**同じ操作が 2 回実行される可能性**を生みます。特に外部への副作用（メール送信・決済・リソース作成・外部 API 呼び出し）を伴うステップでは、これが実害になります。

- **冪等キー** — 同じ操作に一意な識別子を持たせ、サーバー側で重複を検出・無視できるようにする
- **副作用の位置を分離する** — 「判断・計画」のステップと「実際に外部へ影響を与える」ステップを分け、後者だけを慎重に扱う
- **再試行してよい操作とダメな操作を分ける** — 読み取りは何度再試行してもよいが、送信・購入・削除は違う（[エージェントに外部操作を与える手段の選び方「承認境界」](tool-selection.md#8-承認境界--読み取り入力送信購入削除で分ける)と同じ分類軸）

実際のツールでも、重複実行は起きています。Claude Code 2.1.288（2026-10-02）では、リモート MCP server の結果が 16 MB を超える・解析できない場合に **MCP の tool 呼び出しが 2 回実行されることがあった**問題が修正されました。Codex CLI 0.160.0（2026-10-01）は、再接続時に送信状態が不明だったメッセージを、状態が確定してから再開して**二重送信を避ける**ようになりました。Claude Code 2.1.302（2026-10-16 UTC）では、cloud の scheduled routine が途中で失敗した後、**1 時間以上経って最初から再実行**され、同じ報告を 2 回投稿するなどの重複が起き得た問題が修正されました。Claude Code 2.1.307（2026-10-21 UTC）では、HTTP MCP の tool 呼び出しが**呼び出し中に接続が切れると 2 回送られていた**問題が修正され、再試行は read-only か idempotent の tool だけになりました。client が「安全に再試行できるか」を tool の性質で判断する形で、[MCP ツールの契約設計](mcp-tool-contracts.md)で副作用を宣言しておく意味がここにあります。2.1.310（2026-10-23 UTC）では、非対話の session で MCP server の問い合わせ（elicitation）に誰も答えないまま timeout したとき、同じ呼び出しを繰り返さないよう Claude に伝えるようになりました。**答えが来ないことによる失敗は、通信の一時的な失敗と同じ再試行の対象にしない**、という区別です（[答える人がいないときの問い合わせ](mcp-tool-contracts.md#答える人がいないときの問い合わせelicitation)）。反対に、自動では再実行しないと明記する設計もあります。[Hermes Agent](hermes-agent.md#6-動画の-watcher-を組み直す--変化があったときだけ知らせる) の cron は exactly-once を保証せず、途中で中断された回を `unknown` として残し、自動では再実行しません。重複は起きにくい代わりに、**取りこぼした回を人が確認する**必要があります。ツール側の修正に頼らず、外部へ副作用を持つ操作には冪等キーや checkpoint を用意します（[Claude Code](../claude-code/basics.md#2128521288-の統制に関わる変更)・[Codex](../codex/README.md#codex-cli-016002026-10-01)・[2.1.302](../claude-code/basics.md#21302--無人実行の開始モードと-subagent-の実行方式)）。

**再開・retry を実装する前に、「このステップは 2 回実行されても安全か」を必ず確認してください。** 安全でない場合は、冪等性を持たせるか、そのステップの前後に人間の確認を挟みます。

---

## 6. 中間成果物と終了条件の検証

エージェントが「完了しました」と自己申告することと、実際に完了していることは別です（[エージェントに外部操作を与える手段の選び方「方式ごとのテストと完了確認」](tool-selection.md#9-方式ごとのテストと完了確認)と同じ原則）。

長時間タスクでは、これがさらに重要になります。長い実行の途中で生成された中間成果物が、後続のステップの入力として使われ続けるためです。**中間成果物を検証せずに進めると、誤りが後続のステップへ伝播し、最後にまとめて失敗が発覚します。**

- 各 checkpoint で、その時点までの成果物が期待した形式・内容かを機械的に検証する
- 「完了報告」と「成果物の検証」を分離する。報告を検証の代わりにしない
- 検証に失敗した checkpoint からは、その前の正常な checkpoint へ戻ってやり直す（[7 節](#7-pause--resume--cancel--rollback)）

---

## 7. pause / resume / cancel / rollback

長時間タスクは、開始したら完了まで止められない設計にしてはいけません。

| 操作 | 何を可能にするか |
|------|-----------------|
| **pause** | 人間の判断が必要な時点で、実行を一時停止する |
| **resume** | 直前の checkpoint から再開する。最初からやり直さない |
| **cancel** | 実行を打ち切る。MCP Tasks の `tasks/cancel` は、実行中のタスクを `cancelled` 状態へ遷移させる操作として定義されている（**終了状態からは遷移しない**という制約も明示されている） |
| **rollback** | 副作用を伴う操作まで進んでいた場合、それを取り消す、または補償する |

MCP Tasks の仕様は、キャンセル済みタスクの再利用について明確な制約を置いています。

> Once a task is cancelled, it MUST remain in cancelled status even if execution continues to completion or fails.

**「キャンセルした」という状態遷移そのものが、後から覆らない事実として扱われます。** これは長時間タスクの信頼性設計に共通する考え方です。取り消しは「なかったことにする」のではなく、「取り消したという事実を記録する」操作として設計してください。

### ツールの「巻き戻し」が戻す範囲を確かめる

rollback をツールの機能に任せる場合は、**何が戻り、何が戻らないか**を先に確かめます。Claude Code の `/rewind` は、Claude Code 自身のファイル編集の checkpoint を戻しますが、Bash のコマンドによる変更は戻しません。2.1.309（2026-10-22 UTC）では `sed -i` もファイル編集のプレビューではなく通常の Bash として実行されるようになり、`/rewind` の対象から外れました（[Claude Code](../claude-code/basics.md#21309--sandbox-と権限の境界の修正rewind-で戻らない操作)）。外部への送信・削除・デプロイも、どのツールの巻き戻しでも戻りません。**戻せない操作は、実行前の承認か、git の commit・backup のような別の checkpoint で守ってください。**

### 継続作業では停止対象も分けて記録する

ChatGPTの[dots](https://learn.chatgpt.com/docs/dots/controls#stop-work)では、主タスクの **Pause** と、**Activity** の委譲タスク停止、**Scheduled** の定期タスク取消が別操作です。[Team Tasks](https://learn.chatgpt.com/docs/enterprise/teams#teams-and-team-tasks-faq)の一時停止は次回以降の起動を抑える操作で、実行中のrunを中断する保証はありません。主タスク・委譲先・次の起動を個別に確認し、完了済みの副作用も点検します。

継続作業を任せるときは、出典・中間成果物と併せて「どの条件で人へ判断を求めるか」を指示に残します。利用者向けの実行主体・共有範囲・停止方法は[定期作業・dots・Team Tasksの選択](../codex/README.md#個人の定期作業dotsteam-tasksを選ぶ)を参照してください。

---

## 8. reliability budget と段階的な人間承認

すべてのステップに同じ厳格さで人間の承認を要求すると、長時間タスクの利点（人がいない間も進む）が失われます。逆に、すべてを無人で進めると、[2 節](#2-ステップ数が増えると失敗が累積する理由)の確率的な失敗の累積がそのまま実害になります。

**reliability budget**は、この間を取る考え方です。

- 読み取り専用・可逆な操作には、広い自律性を与える
- 不可逆な操作・外部への副作用を伴う操作には、承認を挟む（[エージェントに外部操作を与える手段の選び方](tool-selection.md)の承認境界と同じ軸）
- 失敗の累積が一定の閾値を超えたら、無人での継続を止めて人間へ引き継ぐ

Anthropic の実利用データは、経験を積んだ利用者ほど「操作ごとの承認」から**監視・介入型**の運用へ移行する傾向を報告しています。これは、reliability budget を「最初は狭く、実績に応じて広げる」形で運用している例と読めます。**信頼性の設計は一度決めて終わりではなく、実績に応じて調整する対象です。**

---

## 9. 実装例 — startup、再開、設定解決を観測する

2026-09 の Claude Code / Codex 更新は、信頼性を「retry する」だけでなく、**どこで待ち、何を復元し、どの設定で動いたか**を明示する方向に進んでいます。

| 実装例 | 信頼性設計としての意味 |
|--------|----------------------|
| Claude Code `CLAUDE_CODE_MCP_STARTUP_WAIT_MS` | 最初の non-interactive turn が MCP server の接続を待つ上限を設定する（`0` は待たない）。startup dependency を無制限待ちにしない |
| Claude Code `claude_code.managed_settings_resolved` | managed-settings の source / policy helper state と、opt-in で redacted settings / digest を OTel に残す。実効設定を再現できるようにする |
| Claude Code の scheduled task 修正 | `.claude/scheduled_tasks.json` を worktree 等へコピーしても、別 session を誤って実行しないよう修正。定義コピーと runtime identity を分離する |
| Codex daemon recovery | daemon update / restart 後に saved threads と active goals を復元する。更新前後で thread / goal の継続を postflight する |
| Codex background server（0.157.0） | eligible な interactive session で background server を自動起動し、設定が非互換なら明示的な recovery の選択肢を示す。起動できない状態を黙って通過させない |
| Codex network policy の継続適用（0.157.0） | policy 変更で access が失効した通信を cancel する。長時間の接続が、開始時の許可のまま動き続けない |

製品が recovery を備えていても、外部副作用の exactly-once は保証されません。再開後に同じ step が走る可能性を前提に、[5 節](#5-冪等性重複実行外部副作用の扱い)の冪等キーと中間成果物の検証を組み合わせます。通信が途中で cancel された step も、どこまで副作用が進んだかを確認してから再実行します。

### 学習する memory を checkpoint と混同しない

2026-09-25、GitHub の agentic autofix が Copilot Memory を読み書きするようになりました（当時は両機能とも Public Preview。agentic autofix は 2026-10-15 に [GA](../copilot/README.md#セキュリティ-alert-を直すエージェントとpr-の脆弱性検出--agentic-autofix-と-ai-scan) になったが、GA の変更ログは memory に触れていない）。既存の memory を修正の文脈として読み、作成した修正の pattern を memory として保存します。保存された memory は、後の security alert の修正や Copilot code review・cloud agent にも使われます。

これは checkpoint とは性質が違います。

| | checkpoint | 学習する memory |
|---|-----------|----------------|
| 目的 | 同じタスクを途中から再開する | 次回以降の別のタスクへ知識を持ち越す |
| 範囲 | 1 つのタスク | repository 内の複数の機能・タスク |
| 誤りの影響 | そのタスクのやり直しで済む | 誤った pattern が他の修正や review に広がり得る |

memory は**更新・削除できる repository 固有の文脈**として扱い、組織の正式な規約の代わりにしません。誤った修正 pattern が保存されていないかを定期的に確認し、見つけたら削除・訂正します。「以前うまくいった修正」を根拠に後続のタスクを無確認で進めないことが、[8 節](#8-reliability-budget-と段階的な人間承認)の reliability budget の考え方と一致します。

**→ 統制と監査の観点は [Skill / Plugin のセキュリティ](skill-security.md#学習した-memory-を-policy-とみなさない) を参照**

### Workflow と MCP の再開を検証する

2026-10-03〜10-10 の更新を運用へ入れる際は、次の観測を分けます（2026-10-13 確認）。これは検証計画で、実測済みの成績ではありません。

| 対象 | 更新内容と検証する失敗条件 |
|---|---|
| Claude Managed Agents Dynamic Workflows（Official / Preview） | run の `completed` は業務結果の成功を意味しない。thread の失敗・不足成果物を検出し、再開前に外部書き込みの処理 ID と checkpoint を照合する |
| Claude Code 2.1.295（Official / GA） | headless / SDK の remote MCP を一時切断し、再接続と backoff を確認。同じ pagination cursor の反復で進捗が止まらないか確認する |
| Claude Code 2.1.296（Official / GA） | `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` 使用時、MCP result で完了済みの turn を再開しても、同じ副作用が再実行されないことを確認する |
| Claude Code の subagent | `autoCompactWindow` で早く圧縮しても、完了条件・参照 artifact・未処理項目が残るか確認。forked Skill の結果が呼び出した workflow subagent に戻るか確認する |
| Copilot CLI 1.0.93〜1.0.95（Official / GA） | turn 間の MCP 設定更新・認証の再取得後に利用可能 tool を確認。managed plugin setup の再試行待ちと恒久的な policy 拒否を分ける |
| Claude Code 2.1.302 の routine（Official / GA、2026-10-17 確認） | 途中で失敗した routine が後から最初から再実行されないこと、異常終了した run が Completed ではなく failed になることを確認する。表示が Completed でも、成果物と外部への書き込みの記録を照合する |
| Claude Code 2.1.302 の MCP・設定・worktree（Official / GA、2026-10-17 確認） | protocol `2026-07-28` で `resultType` などを省略する MCP server の tool が出るか、`claude plugin` の設定書き込みが終了前に完了するか、reftable・git 2.56 以降・exFAT / FAT32 の環境で worktree と書き込みが動くかを確認する |

出典: [Workflow runs](https://platform.claude.com/docs/en/managed-agents/workflow-runs)、[Claude Code 2.1.295](https://github.com/anthropics/claude-code/releases/tag/v2.1.295)・[2.1.296](https://github.com/anthropics/claude-code/releases/tag/v2.1.296)・[2.1.302](https://github.com/anthropics/claude-code/releases/tag/v2.1.302)、[Copilot CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md)。run の追跡・停止条件は [ループエンジニアリング](loop-engineering.md#background-workflow-run-の終了を追う)へ。

## 10. 最小テストシナリオ

長時間タスクの信頼性は、正常系だけでは検証できません。最低限、次のシナリオを試してください。

- [ ] 途中の任意のステップで強制的に失敗させ、正しい checkpoint から再開できるか
- [ ] 同じステップを 2 回実行させ、副作用が重複しないか（冪等性の確認）
- [ ] 実行中に cancel し、中途半端な状態が残らないか
- [ ] 中間成果物を意図的に壊し、後続のステップがそれを検出できるか（検証をすり抜けないか）
- [ ] reliability budget の閾値に達した際、実際に人間へ引き継がれるか

---

## 対象外

- モデル性能ランキング・特定ベンチマークの点数比較
- eval framework の網羅（[Skill / エージェントの評価（evals）](evals.md)の範囲）
- telemetry schema の詳細（[AI エージェントの実行基盤（ハーネス）「動かした後に何が見えるか」](harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions)の範囲）
- 「完全自律なら人間確認不要」という主張

## 2026-10-27〜10-30 の再開試験

[Claude Code 2.1.314](https://github.com/anthropics/claude-code/releases/tag/v2.1.314) と [Codex 0.165](https://github.com/openai/codex/releases/tag/rust-v0.165.0) / [0.166](https://github.com/openai/codex/releases/tag/rust-v0.166.0)（Official / GA）を 2026-11-07 に確認しました。以下は提案する試験で、本ガイドでの実施結果ではありません。

| 試験 | 成功の判定 |
|---|---|
| Claude の無人起動を意図的に失敗させる。 | `claude -p` の exit 1 と error を取得し、成果物が未完成と判定される。出力があるだけで成功にしない。 |
| Codex で無害な task を queue し、interrupt / Plan mode へ移る。 | 意図しない再開がない。MCP cancel は外部 service の副作用記録も照会する。 |
| Codex の resume / fork / reconnect / queue resume を行う。 | 有効な approval / permission、task の完了記録、未読結果を比較する。app-server の終了・再起動後に重複処理がない。 |

対象範囲は [Claude Code](../claude-code/basics.md) / [Codex](../codex/README.md)を参照してください。

## MCP task と保存失敗を確認する試験

[Claude Code 2.1.319](https://github.com/anthropics/claude-code/releases/tag/v2.1.319) と [Codex 0.167](https://github.com/openai/codex/releases/tag/rust-v0.167.0)（Official / GA）を 2026-11-07 に確認しました。以下は未実施の導入試験です。本番データを使わず、使い捨て環境と無害な endpoint / task で行います。

| 条件 | 記録する期待結果 |
|---|---|
| Claude の safety check を使えない構成で `-p` を text / JSON 出力で実行。 | auto-mode action の拒否なら exit 1。成果物・外部副作用の完了記録も照合する。 |
| MCP task を background / call 内待機で実行し、途中で resume。 | task の識別子・完了通知・結果が一致し、重複実行しない。missing server + `-p --resume` と prompt では deferred call 保持・exit 1・後続入力拒否を確認する。 |
| Plan mode で中断し、別 permission mode で再開。 | `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` が未承認 turn を再実行しない。 |
| 容量制限のある使い捨て volume、read-only folder、bind mount で保存。 | error / exit code と config / 成果物の再読込を確認し、backup から復旧できる。保存修正を一般的な atomic write 保証にはしない。 |
| Codex で同 endpoint に concurrent request、待機中の終了・cancel。 | network prompt が直列化され、request 終了後に残らない。fresh checkpoint は再実行でも人の判断を要求する。 |
| Codex の provider / backend を切り替える。 | draft / transcript と未読結果を確認。resume 不可の新 chat は tool・credential・permission を別に確認する。 |

詳細な version・設定条件は [Claude Code](../claude-code/basics.md) / [Codex](../codex/README.md)を参照してください。

## 関連ドキュメント

- [会話ログを肥大化させない定期 AI タスク](agent-cli-scheduled-tasks.md) — 非永続 CLI と終了コード・JSON 検証、最小監査、合成試験 20 ケース
- [ループエンジニアリング](loop-engineering.md) — 停止条件の作り方、無人で回すループの落とし穴。本ページはその「失敗を前提にした継続・再開」を深掘りする
- [AI エージェントの実行基盤（ハーネス）](harness.md) — 長時間タスクが動く実行環境、状態管理・エラー処理を引き受ける層
- [Skill / エージェントの評価（evals）](evals.md) — 信頼性設計とは別軸の、性能・退行の測定
- [エージェントに外部操作を与える手段の選び方](tool-selection.md) — 承認境界・完了確認の考え方は本ページと共通
- [MCP と A2A — 役割の違いと併用方法](agent-protocols.md) — MCP Tasks はこのページで扱う MCP 仕様の一部
- [エージェントが作業を断る・別のモデルに替わるとき](agent-refusals.md) — エラーにならない拒否を、無人の実行で見つける方法

## 参考リンク

- [METR: Task-Completion Time Horizons](https://metr.org/time-horizons/) — time horizon の定義と、実行時間との違い（公式）
- [MCP Tasks（2025-11-25 版仕様）](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks) — タスクの状態機械、TTL、キャンセル、エラー処理の一次情報（公式）
- [Measuring AI agent autonomy in practice](https://www.anthropic.com/news/measuring-agent-autonomy) — 承認戦略が実績に応じて変わる実利用データ（Anthropic 公式）
- [LangGraph: Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — checkpointer・store による状態永続化（公式）
- [Claude Code v2.1.273](https://github.com/anthropics/claude-code/releases/tag/v2.1.273) ／ [v2.1.274](https://github.com/anthropics/claude-code/releases/tag/v2.1.274) — scheduled task / worktree、MCP startup wait、managed settings event（公式）
- [ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog) — Codex CLI 0.155.0 の daemon update と thread / goal recovery（公式・2026-09-17）、0.157.0 の background server と network policy の継続適用（公式・2026-09-25）
- [Agentic autofix now uses Copilot Memory](https://github.blog/changelog/2026-09-25-agentic-autofix-now-uses-copilot-memory/) — autofix による memory の読み書きと他機能への波及（GitHub 公式・2026-09-25、Public Preview）
