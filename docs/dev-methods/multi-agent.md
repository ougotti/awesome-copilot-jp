# マルチエージェントを使う境界線

> **対象ツール**: ツール横断（Claude Code・GitHub Copilot・OpenAI Agents API / SDK・LangGraph ほか） ｜ **実行環境**: CLI / IDE / Cloud ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-12-21

> Codex・Claude Code・各種ハーネスでサブエージェントや並列実行が一般化し、「複数体にできるか」はもう問題ではなくなりました。残っているのは「**いつ複数体にすべきか**」という設計判断です。マルチエージェントは分業とコンテキスト分離に有効な一方、通信・重複作業・競合・権限増幅・集約時の誤りという追加コストを持ちます。このページはその判断基準を、機能の存在ではなく設計判断として整理します。

---

## 1. 30 秒で選ぶ

| 状況 | 最初に検討する構成 |
|------|-------------------|
| 1 つのタスクを、ツールを呼びながら進められる | **単一エージェント + tools** |
| 探索や検証など、ノイズの多い作業をメインの会話から追い出したい | **agent-as-tool（サブエージェント）** |
| 複数の専門作業を分解し、1 体が統合まで責任を持つ | **supervisor** |
| 独立した複数の視点で並行調査し、後で比較したい | **peer / team** |

**原則は「まず単一エージェントで始める」ことです。** 複数体にするコストは通信・状態管理・統合の分だけ確実に増えます。単一エージェントで測定し、詰まった箇所だけを複数体に分けるほうが安全です。

---

## 2. 単一エージェント + tools を基準にする理由

複数のツールを呼び分けるだけなら、1 体のエージェントで完結します。会話履歴・判断の一貫性・デバッグのしやすさは、単一エージェントが最も高い状態です。

**マルチエージェントを検討してよいのは、単一エージェントで具体的に詰まってから**です。

- コンテキストが、参照しない大量の中間出力（ログ・検索結果・ファイル内容）で埋まる
- 1 つの会話の中で、矛盾する制約（例: 「幅広く探索する」と「厳密に検証する」）を同時に満たそうとして精度が落ちる
- 独立に検証できる複数の仮説を、順番にではなく同時に確かめたい

これらが起きていないのに複数体にするのは、**構成の複雑さを上げるだけの選択**です。

---

## 3. agent-as-tool: 専門作業を隔離して呼び出す

[Claude Code のサブエージェント](https://code.claude.com/docs/en/sub-agents)は、このパターンの具体例です。ただし、**通常の非 fork 型**と、現在の会話から分岐する **fork 型**では、起動時に受け取るコンテキストが異なります。

| 観点 | 非 fork 型 | fork 型 |
|------|------------|---------|
| **起動時のコンテキスト** | 委任プロンプトを中心に、新しい context window で開始する。親の会話履歴・呼び出し済み Skill・既読ファイルは引き継がない | 起動時点の親の会話履歴をすべて引き継ぐ |
| **system prompt / tools** | サブエージェントの定義ファイルに従う（バックグラウンド実行では一部の tool が制限される） | 親と同じ system prompt / tools を使う |
| **model** | 定義ファイルの `model` など、サブエージェント用の選択順に従う | 親と同じ model を使う |
| **prompt cache** | 親とは別 | 親と共有し、最初のリクエストで親の cache を再利用する |
| **選ぶ場面** | 大量のログや探索結果を親の会話から隔離したい。役割・tool・modelを個別に絞りたい | 親がすでに把握した文脈を使い、別の観点から続きを並行して進めたい |

非 fork 型には、**必要な情報を委任プロンプトで明示的に渡します。** fork 型は既存の文脈を再利用できますが、独立した役割定義や異なる model に切り替える用途には向きません。対話セッションで fork モードが既定で有効でも、定義ファイルから起動する Explore などのサブエージェントまで自動的に fork 型へ変わるわけではありません。

**起動時に何を引き継ぐか（fork / 非 fork）と、親が完了を待つか（foreground / background）は別の軸です。** Claude Code 2.1.302（2026-10-16 UTC、Official / GA）では、起動経路ごとの既定が次のように揃えられました。

| 起動経路 | fork 型の既定 | main conversation の subagent | subagent がさらに起動する Agent call |
|---|---|---|---|
| terminal | 有効 | background | release note に変更の記載なし |
| `claude -p` / Agent SDK | **有効**（2.1.302 から） | release note に変更の記載なし | **foreground** |
| desktop app / VS Code | **有効**（2.1.302 から） | **常に background** | **foreground** |
| `claude mcp serve` | 提供しない | — | — |

fork 型は `CLAUDE_CODE_FORK_SUBAGENT=0` で無効にできます。親と子で既定が違うため、入れ子の構成では「どの階層の完了を誰が待つか」を設計に書いておきます。background で動くことは、権限や sandbox の扱いが変わることを意味しません。権限は [8 節](#8-通信コンテキストコスト権限停止条件)の考え方で別に絞ります。出典: [Claude Code 2.1.302](https://github.com/anthropics/claude-code/releases/tag/v2.1.302)（2026-10-17 確認、実機では未検証）。詳細は [Claude Code のカスタマイズ機能](../claude-code/basics.md#21302--無人実行の開始モードと-subagent-の実行方式)へ。

OpenAI Agents SDK も同じ構造を **`Agent.as_tool()`** として提供しています。

> A manager agent keeps control of the conversation and calls specialist agents through `Agent.as_tool()`.

**マネージャー（呼び出し元）が対話の主導権と最終的な統合の責任を持ち続ける**のが、このパターンの核心です。専門エージェントは道具として扱われ、応答を直接ユーザーへ返しません。

[OpenAI Agents API](https://developers.openai.com/api/docs/guides/agents-api/multi-agent) も、OpenAI管理のCodexハーネス内でsubagentの作成・指示・待機を扱います。ただし、これはAgents SDKの `Agent.as_tool()` をそのままホストする機能ではありません。**Agents APIはmanaged session内のmulti-agent実行、Agents SDKはアプリケーションコード内のorchestration**という実装境界を分けてください。どちらでも、managerが分割と統合を担う設計原則は同じです。

向く場面:
- テスト実行・ログ調査など、詳細を読み返さない検証作業
- 特定のツールだけに絞った権限で作業させたい場合（[8 節](#8-通信コンテキストコスト権限停止条件)）
- 低コストなモデルへルーティングしたい定型作業

---

## 4. supervisor: 分解、委任、統合を 1 体が担当

supervisor（OpenAI の用語では **handoff**）は、agent-as-tool とは主導権の持ち方が違います。

| パターン | 主導権 | 応答 |
|---------|-------|------|
| **agent-as-tool** | マネージャーが持ち続ける | マネージャーが専門エージェントの出力を統合してから返す |
| **handoff（supervisor）** | 専門エージェントへ**移譲**される | 専門エージェントがその後の会話を直接担当する |

OpenAI Agents SDK の説明では、次のように使い分けます。

> Agent-as-tool: "You want one agent to own the final answer, combine outputs from multiple specialists."
> Handoff: "You want the specialist to respond directly, keep prompts focused, or have the handoff switch the active instructions."

**「誰が最終的な答えの責任者か」で選んでください。** マネージャーに統合させたいなら agent-as-tool、専門エージェントにそのまま任せたいなら handoff です。両者は排他ではなく、組み合わせて使えます。

---

## 5. peer / team: 並列探索と相互レビュー

同じ問いに対して、複数のエージェントを**独立に**走らせ、後で結果を比較・統合する構成です。1 対1 の委任ではなく、並列した複数の視点を活かします。

- 同じ調査を異なる切り口・異なるモデルで並行させ、結果を突き合わせる
- 複数の実装案を並行して試作し、比較可能な成果物として評価する
- ある成果物を、別のエージェントにレビューさせる（相互レビュー）

peer / team は、agent-as-tool や supervisor よりも**統合のコストが高い**構成です。並行して出てきた結果をどう突き合わせるかを、事前に設計しておく必要があります（[8 節](#8-通信コンテキストコスト権限停止条件)）。

### Responses APIのMulti-agent（2026-09-29）

[Responses APIのMulti-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent)も`提供元`: Official / `状態`: Betaとして利用できます。2026-09-29の[API changelog](https://developers.openai.com/api/docs/changelog)では、GPT-6.1 Solへの対応が追加されました。公式ガイドはGPT-5.6系にも対応すると記しています。

| 入口 | 分担を管理する場所 | 向く用途 |
|------|------------------|---------|
| Agents API | OpenAI管理のdurable session内 | 複数turnで続く作業やsandboxを含む業務エージェント |
| Responses API Multi-agent | Responses APIのroot agentがsubagentを起動・統合 | PRの正しさ・セキュリティ・テスト観点を並行して調べるなど、独立した作業の分担 |
| Agents SDK | アプリケーションコード内 | agentごとの役割やhandoffをコードで組み立てる |

Responses APIでは`multi_agent.enabled: true`とベータ指定`responses_multi_agent=v1`で有効化し、`max_concurrent_subagents`で同時実行数を抑えます。**subagentは同じrequestのmodelとtoolsを共有**します。tool権限やmodelを役割ごとに分けたい設計では、この共有範囲を確認してください。自作のfunction toolをsubagentが呼んだ場合も、アプリケーションが実行して結果を返す必要があります。複数化によるtoken増加と、共有ファイルへの同時書き込みにも注意します。

ベータでは`/responses/compact`、`reasoning.summary`、`max_tool_calls`をMulti-agentと併用できません。自動compactionはrootと各subagentのコンテキストに個別に適用されます。既存のResponses実装に追加する前に、利用中のrequest設定と出力itemの処理を確認します。

---

### Copilot の HydraFusion と Dynamic workflows（2026-09-30〜10-01）

GitHub Copilot では、「複数を組み合わせる」仕組みが性質の違う 2 つに分かれて提供されています。このページの分類に当てはめると次のとおりです。

| 機能 | 組み合わせるもの | このページの分類に近いもの | 手順を決めるのは |
|------|-----------------|--------------------------|----------------|
| **HydraFusion**（Research preview） | 1 ターンの中の**複数モデル** | Critique パターンは [peer / team](#5-peer--team-並列探索と相互レビュー) の相互レビューに近い。ただしサブエージェントは起動しない | HydraFusion（プロンプトごと） |
| **`/fleet`** | 並列の**サブエージェント** | [supervisor](#4-supervisor-分解委任統合を-1-体が担当) | Copilot（毎回） |
| **Dynamic workflows**（Public preview） | コードで定義した手順と**複数エージェント** | supervisor の「分解・委任・統合」を**コードに固定**したもの | ワークフローの作者 |

設計上のポイントは 2 つです。

1. **再現性が欲しいなら、手順をコードに寄せる。** Dynamic workflows は「毎回同じ手順とルール」で動き、エージェントは判断が要る部分だけを担います。毎回 Copilot が計画する `/fleet` や autopilot より、[8 節](#8-通信コンテキストコスト権限停止条件)のコスト・権限・停止条件を事前に決めやすくなります。上限（エージェント数・実行時間・おおよその AI credits）は公式も推奨しています。
2. **モデルを増やしても、エージェントが増えるわけではない。** HydraFusion の Critique は別系統のモデルによる読み取り専用の批評で、サブエージェントのようなコンテキスト分離の効果はありません。2026-10-14 の更新で批評役のモデルは並列に動き、workspace を確かめるために tool も使うようになりましたが、これは 1 ターンの中のモデルの並列であり、作業を分担するエージェントが増えるわけではありません（[更新内容](../copilot/README.md#hydrafusion--モデルピッカーに出る調整役)）。一方、単一モデルより多くの AI credits を使うことがあり、途中で破棄された下書きのファイル編集は自動では戻りません。

**→ 有効化・上限・権限（`copilot workflow run` は確認を出さず、extension のコードは権限の確認の外で動く）の詳細は [GitHub Copilot ガイド](../copilot/README.md#複数のモデルエージェントを組み合わせる--hydrafusion-と-dynamic-workflows) を参照**

## 6. 向く仕事: 独立調査、異なる専門性、比較可能な成果物

マルチエージェントが有効に働きやすいのは、次の性質を持つ仕事です。

- **独立して進められる** — 他のサブタスクの結果を待たずに始められる
- **異なる専門性・異なる制約を要求する** — 1 つのプロンプトに矛盾する指示を詰め込まずに済む
- **成果物を比較できる** — 並行して出てきた結果を、後から機械的に、あるいは人が突き合わせて評価できる

Claude Code のドキュメントが挙げる例は、独立した複数の探索を並行させるケースです。

> Research the authentication, database, and API modules in parallel using separate subagents

---

## 7. 向かない仕事: 強い逐次依存、共有状態への同時書き込み、小さなタスク

逆に、次の性質を持つ仕事は複数体に分けると悪化します。

| 性質 | 何が起きるか |
|------|-------------|
| **強い逐次依存**（前工程の結果がないと次に進めない） | 並列化しても待ち時間が減らず、通信のオーバーヘッドだけが増える |
| **共有状態への同時書き込み** | 競合が起きる。LangGraph のドキュメントは、複数のサブグラフ呼び出しを同一スレッドで並行させると**チェックポイントの競合リスク**があると明記し、対策として順序実行（ツール呼び出しの制限）を挙げている |
| **タスクが小さすぎる** | 委任・要約・統合のオーバーヘッドが、タスク本体の作業時間を上回る |

**「並列化できる」と「並列化すべき」は別です。** 依存関係と共有状態の有無を、複数体にする前に確認してください。

---

## 8. 通信、コンテキスト、コスト、権限、停止条件

構成を選んだ後に決めるべき設計項目です。

| 項目 | 論点 |
|------|------|
| **通信** | 呼び出し元とサブエージェントは、要約された結果だけをやり取りするのか、詳細な文脈まで渡すのか |
| **コンテキスト** | 非 fork 型は親の会話履歴・既読ファイルを引き継がないため、**必要な情報を明示的に渡す**。Claude Code の fork 型は起動時点の親の会話履歴を引き継ぐため、文脈を再利用する目的で選ぶ |
| **コスト** | 非 fork 型では詳細を追わない定型作業を低コストな model へルーティングできる。fork 型は親の model と prompt cache を使う。サブエージェントの説明文もコンテキストを消費するため、簡潔に保つ |
| **権限** | 呼び出し元の権限をそのまま渡さない。ツールを許可リスト・拒否リストで絞り、**タスクに必要な最小の権限**にする（[エージェントのID・認可・委任権限](agent-identity.md#6-親エージェントからサブエージェントへ渡してよい権限)の「権限の増幅」と同じ論点） |
| **停止条件** | 何をもって各サブエージェントの作業を「完了」とみなすか、機械的に判定できる条件を決める（[ループエンジニアリング「停止条件の作り方」](loop-engineering.md#停止条件の作り方)と同じ設計原則） |

**Claude Code は既定で、サブエージェントの最終報告をメインの会話が読む前にスキャンします。** これは、サブエージェントが読んだファイル・Web ページ・コマンド出力に、メインの会話へ向けた指示が紛れ込む可能性があるためです。**サブエージェントの出力は、常に検証すべきデータとして扱ってください。**

並列実行そのものにも上限があります。Claude Code は既定で同時実行 20、ネストの深さ 3 層までに制限されており、これを超える呼び出しは失敗します。無制限に並列化できるわけではないという前提で設計してください。サブエージェントがさらにサブエージェントを起動する入れ子の委任で、深さ・権限・モデルがどう引き継がれるか、どう止めるかは [サブエージェントがさらにサブエージェントを起動するとき](nested-subagents.md) にまとめています。

---

## 9. 導入判断フローチャート

```
単一エージェント + tools で試す
  │
  ├─ 詰まっていない → そのまま単一エージェントを使う
  │
  └─ 具体的に詰まっている（コンテキストが埋まる／矛盾する制約／独立検証したい）
       │
       ├─ 対話の主導権をマネージャーに残したい → agent-as-tool
       ├─ 専門エージェントに以降の会話を任せたい → supervisor（handoff）
       └─ 独立した複数視点を比較したい          → peer / team
            │
            └─ 強い逐次依存 or 共有状態への同時書き込みがある？
                 ├─ ある  → 並列化を諦めるか、順序実行に落とす
                 └─ ない → 通信・コンテキスト・コスト・権限・停止条件を設計してから実装する
```

---

## 対象外

- 製品ごとのベンチマーク順位
- 「エージェント数が多いほど優れている」という前提
- 特定フレームワークの完全な実装チュートリアル
- A2A の仕様詳細（[MCP と A2A — 役割の違いと併用方法](agent-protocols.md)へ集約）

## 関連ドキュメント

- [エージェントの費用管理](agent-costs.md) — 分けると文脈の数だけ費用がかかる。agent team の費用
- [MCP と A2A — 役割の違いと併用方法](agent-protocols.md) — プロセス内のマルチエージェントで足りない場合に検討する、エージェント間プロトコル
- [コーディングエージェントの選び方「エージェントとハーネスの関係」](coding-agents.md#エージェントとハーネスの関係) — 複数エージェントを組織で運用する場合に効いてくるハーネス層
- [AI エージェントの実行基盤（ハーネス）](harness.md) — 認証・スコープ・権限・監査を引き受ける層
- [ループエンジニアリング](loop-engineering.md) — 停止条件の設計、無人で回すループの落とし穴
- [AIエージェントのID・認可・委任権限](agent-identity.md) — サブエージェントへの権限委任、権限増幅の防ぎ方
- [エージェントに外部操作を与える手段の選び方](tool-selection.md) — 各エージェントに渡すツールをどう選ぶか
- [エージェントの周辺ツールが終わるとき](tool-exit-plan.md) — 複数のエージェントを束ねる外部ツールが終わったときの持ち出しと、次のツールの選び方
- [サブエージェントがさらにサブエージェントを起動するとき](nested-subagents.md) — 入れ子の委任の深さ、権限・モデルの引き継ぎ、止め方（Claude Code・OpenCode・Codex・Copilot CLI）

## 参考リンク

- [Claude Code のサブエージェント](https://code.claude.com/docs/en/sub-agents) — 非 fork 型と fork 型のコンテキスト、system prompt / tools、model、prompt cache の差、権限制限、並列実行の上限、出力スキャンの一次情報（公式）
- [OpenAI Agents SDK: Multi-agent](https://openai.github.io/openai-agents-python/multi_agent/) — agent-as-tool と handoff の定義・使い分け（公式）
- [OpenAI Agents API: Multi-agent](https://developers.openai.com/api/docs/guides/agents-api/multi-agent) — managed session内でのsubagent作成・指示・待機（公式・Public Beta）
- [Responses API: Multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent) — request内でのsubagent分担、ベータの設定と制約（OpenAI公式・Beta）
- [LangGraph: Use subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs) — 状態共有・分離の仕組み、並列実行時のチェックポイント競合リスク（公式）
- [Measuring AI agent autonomy in practice](https://www.anthropic.com/news/measuring-agent-autonomy) — 承認戦略が「都度承認」から「監視・介入」へ移る実利用データ（Anthropic 公式）
