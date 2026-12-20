# Jules が終わるとき — 「投げて後で確かめる」エージェントを乗り換える

> **対象ツール**: ツール横断（Jules・Google Antigravity・GitHub Copilot・Codex・Claude Code のクラウドで動くエージェント） ｜ **実行環境**: Cloud / CLI ｜ **対象読者**: Jules にタスクを任せていた人、クラウドで動くエージェントを選ぶチームのリード ｜ **最終更新**: 2026-12-21

> Google は 2026-10-29、コーディングエージェント **Jules** を **2026-12-31 に終える**と告知しました。2026-11-11 からは読み取り専用で、新しい作業は始められません。
>
> このページは、Jules を使っていた人が **12-31 までに持ち出すもの**と、**タスクを渡して後で結果を確かめる型のエージェントへ乗り換えるときに比べること**をまとめます。記載は **2026-12-21 に確認した Google・GitHub・OpenAI・Anthropic の公式ページ**に基づきます。実機での書き出しや移行は試していません。「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。

---

## 1. 何が起きたか

出典は Jules の changelog の [Jules Turndown](https://jules.google/docs/changelog/2026-10-29)（2026-10-29）と、Antigravity の [Migrate from Jules](https://antigravity.google/docs/migration/jules/) です。

| 日付 | 起きること |
|---|---|
| 2026-10-29 | 終了の告知 |
| 2026-11-11 まで | 進めていた session を終えられる |
| 2026-11-11 以降 | 読み取り専用。過去の session は見られるが、新しい作業は始められない |
| 2026-12-31 | Jules が終わる |

- **時刻とタイムゾーンは書かれていません。** 書き出しは 12-31 を待たずに済ませてください（本記事の提案）。
- **終える理由**として Google は、Jules で得た知見をエージェント中心の開発基盤 **Google Antigravity** などに活かすと説明し、移行先として Antigravity を案内しています。採算や品質についての説明はありません。
- **コード・branch・PR はもともと GitHub にあるので、そのまま残ります。** 消えるのは、Jules の中にだけあった session の記録と設定です。

このガイドでは以前、[コーディングエージェントの選び方](coding-agents.md#対話しながら回すか投げて-pr-をレビューするか)で Jules を「投げて後で確認する」型の例として紹介していました。その節も、終了を反映して直しました。

## 2. 12-31 までにやること

### 2-1. 書き出す

告知が案内している手順は、Jules Tools（CLI）を入れてログインし、CLI で動くエージェントに書き出し用の指示を渡すものです。

```powershell
# PowerShell で実行
npm install -g @google/jules
jules login
```

そのあと、告知のページに載っている書き出し用の指示を、Antigravity CLI などのエージェントに渡します。

| 項目 | 公式の説明 |
|---|---|
| 書き出せるもの | アカウントの設定、環境変数、定期実行のタスク、接続したリポジトリ、memories、setup script、すべての session |
| session に含まれるもの | 指示（prompt）、計画、作業の記録、コードの patch |
| 置き場所と形式 | 手元の `~/jules-export` に、JSON ファイル、リポジトリごとのフォルダ、session ごとの `summary.md` と `patch-*.diff` |
| 期限 | 2026-12-31 より前 |

書き出した後は、次を確かめてください（本記事の提案）。

- **件数が合っているか。** Jules の画面に残っている session やタスクの数と、書き出したフォルダの中身を比べる。書き出しの script は**文書になっていない endpoint** を使うと告知に書かれているので、途中で失敗していないかを確かめる。
- **環境変数に秘密の値が入っていないか。** 環境変数も書き出されるので、`~/jules-export` を共有の場所やリポジトリに置かない。中の token は、移行先で新しく発行し直す。
- **patch を当てる前に読む。** `patch-*.diff` は、GitHub に PR として出していない変更かもしれない。必要なものだけを、手元の branch で当てて確かめる。

### 2-2. Jules の中にしかないものを移す

| Jules に預けていたもの | 移し方 |
|---|---|
| 定期実行のタスク | 書き出しに含まれる。移行先で作り直す（3 節） |
| setup script・環境変数 | 書き出しに含まれる。リポジトリの中の script にできるなら、そちらへ移す |
| memories（覚えさせた好みや規約） | Antigravity では `AGENTS.md`・`GEMINI.md`・rules に移すよう案内されている。どのエージェントでも読める `AGENTS.md` に置くと、次に乗り換えるときも持ち出せる（[エージェントが働きやすいリポジトリ](agent-ready-repo.md)） |
| MCP の接続 | **書き出されない。** 移行先でつなぎ直す |
| session の記録 | 書き出せるが、**続きから再開できる会話としては取り込めない**（Antigravity の移行ページ）。読むための記録として扱う |

### 2-3. Jules を呼んでいる仕組みを探す

Jules の API や `jules` コマンドを、script や CI から呼んでいる場合があります。公式のページには、API と CLI が**いつまで動くかは書かれていません**。12-31 で止まるものとして扱ってください（本記事の見立て）。

```powershell
# PowerShell で実行。リポジトリの中から Jules を呼んでいる箇所を探す
git grep -n -i "jules"
```

CI の設定・定期実行の script・社内の bot など、リポジトリの外にある呼び出しも確かめてください。

### 2-4. 片づける

- GitHub に入れた Jules の GitHub App（`google-labs-jules`）は、**書き出しを確かめ終わるまで外さず**、その後に外すよう案内されています。外すときは、organization とリポジトリのどちらに入れたかを確かめてから、GitHub の設定画面で外します。
- Jules に渡していた token や secret は、移行先で使う分を新しく発行し、古いものを無効にします（本記事の提案）。

## 3. Antigravity へ移る場合

Google が案内する移行先です。移行ページは、Jules の機能を Antigravity の機能に次のように対応させています。

| Jules でしていたこと | Antigravity での置き換え |
|---|---|
| クラウドで動かしておく作業 | **Remote Agents**。ブラウザやノート PC を閉じても動き続ける |
| 定期実行のタスク | クラウドの **`/automation`**。作った直後は**一時停止（Paused）**の状態で始まる |
| 複数の作業を並べて動かす | **`/swarm`** |
| 計画を見てから進める | **`/plan`** と permission の preset |
| memories | `AGENTS.md`・`GEMINI.md`・rules |

**置き換えがない機能**もあります。移行ページは、Jules の次の機能は引き継がれないと書いています。

- GitHub の issue に label を付けて Jules を起動する仕組み
- PR のコメントに Jules が返信する仕組み
- CI Fixer
- Suggested tasks
- Render の deploy の修正の連携

代わりの手段として、定期的に確かめる処理、CI から `agy -p` を呼ぶ方法、Preview の API が挙げられています。**issue から起動していた人は、ここが最も大きく変わります。**

移る前に確かめること（本記事の提案）:

- **承認の既定が Jules と違います。** Jules は計画の時点で人が承認する作りでした。Antigravity の Remote Agents の permission の既定は、確認を求めずに進める「Always proceed（Turbo）」です。Jules と同じように計画を確かめてから進めたいなら、「Request Review」の preset か plan のモードに変えます。
- **使えるアカウント。** Remote Agents は個人の Google アカウントのすべてのプランで使えると書かれています。仕事用のアカウントでは対象のプランが必要で、管理者が「Hosted remote agents」を有効にするまで使えません（既定は無効）。Gemini Enterprise のアカウントでは使えません。クラウドの定期実行は、使えるプランがさらに限られます。プランと料金は [Antigravity の公式ページ](https://antigravity.google/)で確かめてください。
- **状態（GA / Preview）の表記**は、確認したページには見当たりませんでした。移行ページで「Preview」と書かれていたのは、Gemini API から Antigravity のエージェントを呼ぶ機能だけです。

## 4. ほかのクラウドで動くエージェントと比べる

「タスクを渡して、後で結果を確かめる」使い方は、Antigravity のほかに次の 3 つでもできます。どれも**クラウドで動き、手元の PC を閉じても作業が続きます**。

| | Antigravity Remote Agents | GitHub Copilot（クラウドの agent） | Codex Cloud | Claude Code のクラウドの session |
|---|---|---|---|---|
| 提供元 ／ 状態 | Official（Google）／ 記載なし | Official（GitHub）／ 記載なし | Official（OpenAI）／ 記載なし | Official（Anthropic）／ 記載なし |
| 始め方 | Web（antigravity.google.com）、App で Remote を選ぶ、CLI の `agy --remote-agent` | github.com/copilot、issue・PR・ファイルの Copilot パネル、リポジトリの Agents タブ、Copilot app、IDE、Copilot CLI、GitHub Mobile | Web・デスクトップで実行先に Cloud を選ぶ、モバイル、CLI | claude.ai/code、Claude アプリの Code タブ、デスクトップアプリで Cloud 環境を選ぶ、CLI の `claude --cloud "<task>"` |
| 動く場所 | Google が管理するクラウドの環境。接続した GitHub のリポジトリを clone する | cloud sandbox、GitHub Actions を使う環境（1 回あたり最大 59 分）、自分の環境につなぐ Remote から選ぶ | タスクごとの workspace。インターネットへの接続は環境ごとに設定する | Anthropic が管理する VM、または組織の self-hosted の環境。ネットワークは既定で制限される |
| 人が確かめる時点 | permission の preset と plan のモード。Review の画面で差分を見て commit・push | 変更を見て直しを頼んでから PR を作る。最初から PR を頼むこともできる | 変更したファイルと結果を見てから commit・PR | 計画は手元の plan mode で立ててからクラウドで実行できる。終わった session の差分を見て PR を作る |
| issue からの起動 | 移行ページによると、Jules のような仕組みはない | issue の Copilot パネルから始められる | 確認したページには記載なし | 確認したページには記載なし |

- **状態の列**は、各社の該当ページに GA / Preview の表記が見つからなかったため「記載なし」としています。
- **プランと料金**は各社の公式ページで確かめてください（[Copilot](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)、[Codex Cloud](https://learn.chatgpt.com/docs/cloud)、[Claude Code のクラウドの session](https://code.claude.com/docs/en/claude-code-on-the-web)）。

各製品の詳しい使い方は、このガイドの [Codex Cloud ガイド](../codex/cloud.md)、[チームで常設するエージェント](team-automations.md)（Copilot の automations）にあります。

### 選ぶときの考え方

以下は本記事の見立てです。

- **issue から起動していたなら、GitHub の中で完結する製品が近い。** Jules の「issue を渡すと PR が返ってくる」流れに最も近いのは、issue から始められる Copilot です。ほかの製品では、起動の仕方を変えることになります。
- **計画の承認を残したいかを先に決める。** Jules は計画の時点と PR の時点の 2 か所で人が確かめる作りでした。移行先の既定がどちらで止まるかは製品ごとに違い、Antigravity の Remote Agents のように**既定では止まらない**ものもあります。
- **定期実行のタスクは、作り直した直後に止まっているか動いているかを確かめる。** Antigravity は一時停止の状態で始まります。動かし忘れにも、二重に動くことにも気をつけます。
- **次も終わるかもしれない前提で選ぶ。** 手順や好みを製品の中ではなくリポジトリの `AGENTS.md` や script に置いておけば、次に乗り換えるときに持ち出すものが減ります。周辺ツールが終わったときの考え方は、[エージェントの周辺ツールが終わるとき](tool-exit-plan.md#5-次のツールを選ぶ前に確かめる--退出のしやすさ)と同じです。

## 5. コミュニティの見方 — Hacker News

> 以下は Hacker News の利用者の意見で、公式の説明でも本記事の確認結果でもありません。

告知のスレッド「[Jules winding down on Dec 31, 2026](https://news.ycombinator.com/item?id=50294605)」（2026-10-29 投稿）は、2026-12-21 の確認時点で 7 points・6 comments と小さな議論でした。

- **Google の製品の打ち切りへの不信**: 終了した Google の製品の一覧を挙げて、またか、という反応がありました。
- **使われていた場面**: 定期実行、GitHub の PR のコメントへの対応、小さな作業を渡せる API が便利だったという声がありました。一方で、出力の質が安定せず、定型の保守や小さな修正に向いていた、という評価も見られました。
- **採算への疑問**: そもそも採算が合っていたのか、と疑う意見がありました。
- **設計への評価**: 早くから試していた人が、設計は競合より先を行っていたが、クラウドの機能が遅れ、人が途中で関わらない方針が競合に負けた、と振り返っていました。
- **移行先への警戒**: Antigravity への移行の案内を、利用者のコードが次の製品に使われた、と読む書き込みもありました。Google はそのような説明をしていません。

本記事の見立てとして、「使われていた場面」に挙がった **PR のコメントへの対応と定期実行**は、Antigravity では作り直しが必要か、置き換えがない機能です（3 節）。Jules をそうした使い方に頼っていた人ほど、移行先を慎重に比べてください。

## 関連ドキュメント

- [コーディングエージェントの選び方](coding-agents.md#対話しながら回すか投げて-pr-をレビューするか) — 対話しながら回すか、投げて PR をレビューするかの軸
- [エージェントの周辺ツールが終わるとき](tool-exit-plan.md) — Conductor の終了を例にした、書き出し・認証の片づけ・退出しやすいツールの選び方
- [Codex Cloud ガイド](../codex/cloud.md) — 環境の公開・更新、secret の扱い
- [チームで常設するエージェント](team-automations.md) — Copilot の automations と承認
- [エージェントが働きやすいリポジトリ](agent-ready-repo.md) — 手順と好みをリポジトリに置く
- [ループエンジニアリング](loop-engineering.md) — 無人で回すときの停止条件と承認の位置

## 参考リンク

- [Jules Turndown](https://jules.google/docs/changelog/2026-10-29) — 終了の日程、書き出しの手順と中身、コードと PR が GitHub に残ること（Google 公式・2026-10-29 公開・2026-12-21 確認）
- [Migrate from Jules](https://antigravity.google/docs/migration/jules/) — Antigravity への対応表、引き継がれない機能、GitHub App の外し方、session を再開できないこと（Google 公式・2026-12-21 確認）
- [Remote Agents](https://antigravity.google/docs/remote-agents/) — Antigravity のクラウドの実行、permission の preset、使えるアカウント（Google 公式・2026-12-21 確認）
- [GitHub Copilot on GitHub.com and GitHub Mobile](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent) — 始め方と実行環境の選択（GitHub 公式・2026-12-21 確認）
- [Codex Cloud](https://learn.chatgpt.com/docs/cloud) — クラウドのタスク、環境の接続設定、commit と PR（OpenAI 公式・2026-12-21 確認）
- [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) — クラウドの session の始め方、実行環境、PR の作成、使えるプラン（Anthropic 公式・2026-12-21 確認）
- [Hacker News: Jules winding down on Dec 31, 2026](https://news.ycombinator.com/item?id=50294605) — コミュニティの反応（2026-12-21 確認）
