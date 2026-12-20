# サブエージェントがさらにサブエージェントを起動するとき — 入れ子の委任の深さ・権限・止め方

> **対象ツール**: ツール横断（Claude Code・OpenCode・Codex・GitHub Copilot CLI） ｜ **実行環境**: CLI / IDE ｜ **対象読者**: サブエージェントや custom agent を定義して使っている人、チームの設定を決める人 ｜ **最終更新**: 2026-12-21

> サブエージェントが、自分の仕事の一部をさらに別のサブエージェントに任せる。この **入れ子の委任** が、既定で使えるツールが増えてきました。Claude Code では既定で main の会話の下に 3 層まで、OpenCode では 2026-12-17 の v2.6.0 から 2 層まで、サブエージェントが自分のサブエージェントを起動できます。
>
> このページは、入れ子になったときに **何段まで許すか、権限やモデルが子にどう引き継がれるか、どう止めるか、費用がどう増えるか** を、ツールごとの公式の説明と、本記事の提案に分けてまとめます。記載は **2026-12-21 に確認した各ツールの公式ドキュメントと changelog** に基づきます。実機での検証はしていません。

---

## 1. 何が変わったか

これまでの多くの構成は、main の会話が 1 段だけサブエージェントを呼び、結果を受け取る形でした。入れ子になると、次のように **委任が木の形に広がります**。

```
main の会話
 └─ サブエージェント A（調査をまとめる役）
     ├─ サブエージェント A-1（ログを読む）
     └─ サブエージェント A-2（テストを走らせる）
         └─ サブエージェント A-2-a（失敗したテストを 1 件ずつ調べる）
```

さらに、サブエージェントが **既定でバックグラウンドで動く** ツールが増えました。main の会話は待たずに次の作業へ進むので、木のどこで何が動いているかが見えにくくなります。

| ツール | 入れ子の委任 | 既定の深さ | バックグラウンド |
|---|---|---|---|
| **Claude Code** | 既定で有効 | main の会話の下に 3 層まで | 既定でバックグラウンド（web-fetch などを除く） |
| **OpenCode** | v2.6.0（2026-12-17）から既定で有効 | 2 層（それまでは 1） | 常にバックグラウンド。子が止まると親に報告が届く |
| **Codex** | 公式ページに記載なし | 記載なし（同時に開くスレッド数の上限はある） | — |
| **GitHub Copilot CLI** | 公式ページに記載なし | 記載なし | — |

- Codex の公式ページは、サブエージェントの起動を含めた全体の段取りは Codex 側が受け持つと説明しています。サブエージェント自身がさらに起動できるかは書かれていません。
- Copilot CLI は、custom agent に仕事を任せると、その仕事は **自分のコンテキストを持つサブエージェント** が行うと説明しています。入れ子については書かれていません。
- OpenCode は、changelog（v2.6.0）では組み込みの General エージェントも子を起動できるとしていますが、2026-12-21 時点のエージェントのドキュメントには General は **さらにサブエージェントを起動できない** と書かれたままです。どちらが現在の動作かは確認できませんでした。

## 2. ツールごとの設定

### 2-1. Claude Code

出典は [Create custom subagents](https://code.claude.com/docs/en/sub-agents) です。

| 決めること | 設定 |
|---|---|
| **深さ** | 環境変数 `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` に、main の会話の下に置く層の数を指定する。`1` にすると入れ子を使わない |
| **特定のサブエージェントだけ子を起動させない** | そのサブエージェントの `tools` から `Agent` を外すか、`disallowedTools` に `Agent` を入れる |
| **特定のサブエージェントを起動させない** | settings の `permissions.deny` に `Agent(<名前>)` を入れる。`Agent(fork)` は fork だけを止める |
| **同時に動く数** | 既定で少なくとも 20。`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` で変える（2.1.217 から） |
| **バックグラウンドにしない** | `CLAUDE_CODE_FORK_SUBAGENT=0` または `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` で、Claude が結果を待つ |

子に引き継がれるもの:

| 項目 | 公式の説明 |
|---|---|
| **tool** | `tools` を書かないと、サブエージェントが使えるすべての tool を受け継ぐ。`disallowedTools` を先に当て、その後に `tools` を当てる |
| **権限のモード** | `permissionMode` を書かないと main のモードを受け継ぐ。main が `bypassPermissions`・`acceptEdits`・`auto` のときは **main のモードが優先され、サブエージェントの `permissionMode` は無視される**。main が plan mode なら、サブエージェントも plan mode のまま |
| **MCP server** | `mcpServers` は、受け継いだ server に**追加**される。名前で指した server は親の接続を共有する |
| **モデル** | `model` を書かない入れ子のサブエージェントは、**親のサブエージェントのモデル**で動く |

止め方と記録:

- `/tasks` で該当のサブエージェントを選んで止めます。止めたサブエージェントは**自動では再開しません**。
- Esc は、そのとき承認を求められている **tool の呼び出しを 1 回断るだけ** で、サブエージェントは止まりません。
- サブエージェントの記録は、セッションの記録とは別のファイルに保存され、既定の保存期間（`cleanupPeriodDays`）を過ぎると消されます。

費用について公式は、**サブエージェントはそれぞれ自分の token を使い**、同じ利用枠に数えられると説明しています。fork は親の prompt cache を使えるので、新しいコンテキストで始めるサブエージェントより安く済むことがあります。

agent teams（実験的な機能、既定は無効）は別の仕組みです。teammate は独立した Claude Code の session で、teammate がさらに teammate を作ることはできません。teammate が起動するサブエージェントは foreground で動きます（[Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)）。

### 2-2. OpenCode

出典は [Agents](https://opencode.ai/docs/agents/) と [changelog](https://opencode.ai/changelog) の v2.6.0 です。

- サブエージェントは**常にバックグラウンド**で動き、子が止まると親に報告が届きます。
- どのエージェントを起動してよいかは、**親の側の permission** で決めます。`action` に `subagent`、`resource` にエージェントの名前、`effect` に `allow`・`ask`・`deny` を書きます。
- **起動された子は、子自身に設定された permission で動きます。** 親の permission を受け継ぐのではありません。
- 深さを変える設定の名前は、確認したページには書かれていませんでした。

### 2-3. Codex

出典は [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) と [設定のリファレンス](https://learn.chatgpt.com/docs/config-file/config-reference) です。

- サブエージェントは、**親のその時点の sandbox と承認の設定を受け継ぎます**。`/permissions` や `--yolo` で変えた設定も含みます。custom agent のファイルでこれを上書きすることはできません。
- 同時に開ける、起動したエージェントのスレッドの数は `agents.max_concurrent_threads_per_session`（旧名 `agents.max_threads`）で決めます。既定は未設定で、Codex が決めます。
- 画面には、動いているサブエージェントが「Active」、終わったものが「Done」と件数つきで出ます。

### 2-4. GitHub Copilot CLI

出典は [About custom agents](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents) と [Creating custom agents for Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli) です。

- 組み込みのエージェントとして explore・general-purpose・code-review・research・rubber-duck・security-review があります。
- custom agent は既定で**すべての tool を使えます**。サブエージェントとして動くときに既定の tool を外すには、frontmatter に `strict-tools-list: true` を書きます。
- サブエージェントとして動くときは、利用者に質問する `ask_user` を使えません。
- サブエージェントは、**既定ではリポジトリの custom instructions に従いません**。従わせるには `include-custom-instructions: true` を書きます。

## 3. 入れ子で起きやすいこと

以下は本記事の見立てです。

| 起きやすいこと | なぜ起きるか |
|---|---|
| **費用が段の数だけ掛け算で増える** | 各サブエージェントが自分の token を使う。1 体が 3 体を呼び、それぞれが 3 体を呼ぶと、2 段で 12 体になる |
| **依頼の意図が薄まる** | 子は親が書いた依頼文しか読まない。段を重ねるたびに「要約の要約」になり、最初の目的や制約が抜けやすい |
| **権限が思ったより広い** | Claude Code では main が `bypassPermissions` や `auto` だと、子の `permissionMode` は無視される。Codex でも親の sandbox と承認をそのまま受け継ぐ。深い段の子まで、main と同じ範囲で書き込める |
| **従うべき規約が抜ける** | Copilot CLI のサブエージェントは、既定ではリポジトリの custom instructions を読まない。深い段の子ほど、規約を知らないまま作業する |
| **止めたつもりで動き続ける** | バックグラウンドで動くため、main の会話からは見えにくい。Esc は tool の呼び出しを断るだけで、サブエージェントを止めない |
| **同じファイルを同時に書き換える** | 兄弟のサブエージェントが同じファイルを触ると、後から書いた方が残る（[マルチエージェントを使う境界線](multi-agent.md#7-向かない仕事-強い逐次依存共有状態への同時書き込み小さなタスク)） |

## 4. 使う前に決めること

以下は本記事の提案です。

1. **深さを明示する。** 既定の深さに任せず、チームで使う上限を決めて設定に書く。Claude Code なら `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`。まずは入れ子なし（`1`）か 1 段から始め、必要が分かってから深くする。
2. **子を起動できる役を絞る。** まとめ役のサブエージェントだけに起動の権限を渡し、作業役からは外す（Claude Code の `tools`・`disallowedTools`、OpenCode の `subagent` の permission）。
3. **main の権限のモードを先に確かめる。** 入れ子を使う作業を、`bypassPermissions` や `--yolo` のまま始めない。子の定義で権限を絞っても効かないことがある。
4. **依頼文に目的・制約・返す形を書く。** 子に渡す依頼には、何のための作業か、触ってはいけないもの、親に返す形（例: 結論・根拠のファイルと行・未確認の点）を毎回書く。サブエージェントの定義ファイルに、子へ依頼するときの書式を入れておくとよい。
5. **規約を読ませる。** Copilot CLI なら `include-custom-instructions: true`。他のツールでも、子が `AGENTS.md` などを読むかを確かめる。
6. **止め方を練習しておく。** バックグラウンドで動いている子の一覧を出す方法と、止める方法（Claude Code なら `/tasks`）を、本番の前に一度試す。
7. **費用の上限を決めておく。** 同時に動く数の上限を設定し、入れ子を使う作業の前後で使った量を比べる（[エージェントの費用管理](agent-costs.md)）。
8. **子の出力は検証すべきデータとして扱う。** 子が読んだファイルや Web ページに、親へ向けた指示が紛れ込むことがある。段が深いほど、main の会話から元の資料が遠くなる。

### 入れ子が向く仕事と向かない仕事

| 向く仕事 | 向かない仕事 |
|---|---|
| 調べる範囲が広く、調べた先でさらに独立に分けられる（例: 複数のサービスのログを、サービスごと・日ごとに調べる） | 前の段の結果がないと次に進めない仕事 |
| 子の結果を要約だけ受け取れば十分で、途中の手順を main が知らなくてよい | 同じファイルや同じ外部のシステムに書き込む仕事 |
| 子ごとに違うモデルや tool を使い分けたい | 1 段で終わる小さな仕事（委任と要約の手間が上回る） |

構成そのものを選ぶ考え方は [マルチエージェントを使う境界線](multi-agent.md) にまとめています。入れ子は、その中の agent-as-tool（呼び出した側が結果をまとめる責任を持つ）を、もう一段深くしたものです。**呼び出した側がまとめる責任は、段ごとに残ります。**

## 5. コミュニティの見方 — Hacker News

> 以下は Hacker News の利用者の意見で、公式の説明でも本記事の確認結果でもありません。

入れ子の委任そのものを扱った議論は見つけられませんでした。サブエージェントの使い方を論じたスレッド「[Subagents Conwidered Harmful](https://news.ycombinator.com/item?id=50450268)」（2026-11-11 投稿、2026-12-21 の確認時点で 26 points・9 comments）の書き込みから、関係するものを挙げます。リンク先の記事本体は読んでいません。

- **分けるのが向く場面**: 多数の製品のシナリオをサブエージェントで回し、main には要約だけを返す使い方が紹介されていました。途中の手順を main が知らなくてよいので、要約で情報が落ちることはむしろ利点だという意見です。
- **費用**: fork は token を多く使うが、prompt cache が効くので合計では安くなることもある、という指摘がありました。
- **本当の問題はどこか**: 問題はサブエージェントそのものではなく、上に返す要約が不正確なことではないか、という問いかけがありました。
- **階層の弊害**: 委任の段が増えるほど元の意図が失われるので、階層を浅くするほうがよい、という意見がありました。

本記事の見立てとして、これらは [3 節](#3-入れ子で起きやすいこと)の「依頼の意図が薄まる」「費用が増える」と重なります。入れ子を深くする前に、**子が返す要約の形を決めておく**ことが、どの意見にも共通する対策です。

## 関連ドキュメント

- [マルチエージェントを使う境界線](multi-agent.md) — agent-as-tool・supervisor・peer の使い分けと、通信・コンテキスト・コスト・権限・停止条件
- [Claude Code の基本](../claude-code/basics.md#21302--無人実行の開始モードと-subagent-の実行方式) — 起動経路ごとの fork とバックグラウンドの既定
- [AIエージェントのID・認可・委任権限](agent-identity.md#6-親エージェントからサブエージェントへ渡してよい権限) — 親から子へ渡してよい権限
- [エージェントの費用管理](agent-costs.md) — 並列の subagent と agent team の費用
- [作業中のエージェントへの指示の出し分け](agent-commands.md) — 動いているエージェントへの追加の指示と止め方
- [ループエンジニアリング](loop-engineering.md#停止条件の作り方) — 無人で回すときの停止条件

## 参考リンク

- [Create custom subagents](https://code.claude.com/docs/en/sub-agents) — 入れ子の深さと `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`、同時に動く数、tool・権限のモード・MCP・モデルの引き継ぎ、止め方（Anthropic 公式・2026-12-21 確認）
- [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams) — agent teams とサブエージェントの違い（Anthropic 公式・2026-12-21 確認）
- [OpenCode: Agents](https://opencode.ai/docs/agents/) — バックグラウンドの実行、`subagent` の permission、子の permission（OpenCode 公式・2026-12-21 確認）
- [OpenCode changelog](https://opencode.ai/changelog) — v2.6.0 の 2 層の入れ子（OpenCode 公式・2026-12-17 公開・2026-12-21 確認）
- [Codex: Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) — sandbox と承認の引き継ぎ、スレッド数の上限（OpenAI 公式・2026-12-21 確認）
- [Codex: Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) — `agents.*` の設定（OpenAI 公式・2026-12-21 確認）
- [About custom agents (Copilot CLI)](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents) — 組み込みのエージェントと custom agent（GitHub 公式・2026-12-21 確認）
- [Creating custom agents for Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli) — サブエージェントとしての tool・`ask_user`・custom instructions の扱い（GitHub 公式・2026-12-21 確認）
- [Hacker News: Subagents Conwidered Harmful](https://news.ycombinator.com/item?id=50450268) — コミュニティの反応（2026-12-21 確認）
