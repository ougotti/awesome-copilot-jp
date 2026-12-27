# 使っているモデルが廃止されるとき — 固定したモデル名の棚卸しと置き換え

> **対象ツール**: ツール横断（GitHub Copilot・Claude Code・Codex・Claude API・OpenAI API） ｜ **実行環境**: IDE / CLI / Cloud ｜ **対象読者**: エージェントや自動化でモデル名を指定している開発者・モデルの許可範囲を管理する管理者 ｜ **最終更新**: 2026-12-27

> 2026 年 12 月は、モデルの廃止が続きました。OpenAI API の GPT-5 系などは、12-11 に shutdown の日を迎えました。GitHub Copilot では、12-14 に Claude Fable 5 など 5 つのモデル、12-18 に Kimi K3 と MAI-Code-1.1-Flash が廃止されました。11-30 には、Copilot の Claude Opus 4.8 (fast) が告知と同じ日に廃止されました。
>
> モデルピッカーで毎回選んでいる人は、困ることはほとんどありません。困るのは、**custom agent・設定ファイル・CI・スクリプトにモデル名を書いて、そのまま忘れている**場合です。このページは、そうしたモデル名の探し方、廃止の告知の読み方、置き換えるときに決めることをまとめます。記載は **2026-12-09 に確認した各社の公式の changelog と docs** に基づきます。OpenAI API の 12-11 の分は 2026-12-12、Copilot の 12-14 と 12-18 の分は 2026-12-27 に確認し直しました。実機での検証はしていません。「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。

---

## 1. 12 月に何が止まるか

| 日付 | 提供元・状態 | 何が止まるか | 告知 |
|---|---|---|---|
| 2026-11-30（実施済み） | GitHub / Official | Copilot の **Claude Opus 4.8 (fast)**。Anthropic がこのモデルの提供をやめたことに伴う。代替は最新の Claude Opus | [changelog](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026/)（同日付） |
| 2026-12-11（日付を過ぎた） | OpenAI / Official | OpenAI API の **gpt-5・gpt-5-mini・gpt-5-nano・gpt-5-pro・o3・o3-pro** の shutdown | [Deprecations](https://developers.openai.com/api/docs/deprecations)（告知は 2026-06-11） |
| 2026-12-14（実施済み） | GitHub / Official | Copilot の **Claude Fable 5・Claude Haiku 4.5・Gemini 3.8 Flash・Gemini 4 Argon・Grok 4.6**。Chat・インライン編集・ask / agent モード・コード補完を含む、ほとんどの機能が対象。Haiku 4.5 は個人の年額プランに残る | [予告](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/)（2026-11-13）、[実施](https://github.blog/changelog/2026-12-14-github-copilot-models-deprecated-on-december-14-2026/)（2026-12-15 公開） |
| 2026-12-18（実施済み） | GitHub / Official | Copilot の **Kimi K3**（予告では 12-14）と **MAI-Code-1.1-Flash**（cloud model）。Copilot のすべての機能が対象。MAI-Code-1.1-Flash の local model は残る | 予告（[Kimi K3](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/) は 2026-11-13、[MAI-Code-1.1-Flash](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december/) は 2026-11-17）、[実施](https://github.blog/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)（2026-12-18） |

Copilot の 2 回の廃止は、GitHub Changelog の実施の投稿と、GitHub Docs の [Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models) で 2026-12-27 に確かめました。**予告と違ったのは Kimi K3 です。** 11-13 の予告では 12-14 の廃止でしたが、12-14 の廃止を告げた投稿（12-15 公開）は、廃止日を 12-18 としました。

### 12-11 の OpenAI API の shutdown

OpenAI の [Deprecations](https://developers.openai.com/api/docs/deprecations) が挙げる移行先は次のとおりです。2026-12-12 の確認時点で、ページの表示は shutdown 日を 2026-12-11 とする「Deprecated」のままでした。公式の定義では、deprecated のモデルを使えるのは shutdown 日までです。

| 止まったモデル | 公式が挙げる移行先 |
|---|---|
| gpt-5 | gpt-6.2-sol |
| gpt-5-mini | gpt-6.1-terra |
| gpt-5-nano | gpt-6-luna |
| gpt-5-pro | Responses API の gpt-6.2-sol（`reasoning.mode: pro`） |
| o3 | gpt-6.2-sol |
| o3-pro | Responses API の gpt-6.2-sol（`reasoning.mode: pro`） |

日付つきの名前（`gpt-5-2025-08-07` など）も同じ日に止まります。**12-11 以降に API の呼び出しが失敗し始めた**なら、まずコードや設定にこれらのモデル名が残っていないかを [3 節](#3-モデル名を書いている場所を探す)の方法で探します（本記事の提案）。

### 12-14 と 12-18 の Copilot の廃止

実施の投稿が挙げる代替は次のとおりです。

| 廃止日 | 廃止されたモデル | 公式が挙げる代替 |
|---|---|---|
| 12-14 | Claude Fable 5 | Claude Fable 5.2 |
| 12-14 | Claude Haiku 4.5 | Claude Haiku 5.5 |
| 12-14 | Gemini 3.8 Flash | Gemini 4 Hydrogen |
| 12-14 | Gemini 4 Argon | Gemini 4 Carbon |
| 12-14 | Grok 4.6 | Grok 4.7 |
| 12-18 | Kimi K3 | Kimi K3.1 Pro（11-13 の予告では「未定」） |
| 12-18 | MAI-Code-1.1-Flash（cloud model） | MAI Code 2 Flash |

- **Claude Haiku 4.5 は、年額プランの個人の契約者には残ります。** GitHub Docs の注記は、対象を Copilot Pro と Copilot Pro+ の年額プランとし、月額プランでは使えないとしています。
- **MAI-Code-1.1-Flash の local model は残ります。** 11-17 の予告に明記があり、[Copilot CLI の公式ドキュメント](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-llm-models)にも、手元の Windows PC に入れる手順が載っています（2026-12-27 確認）。
- **Business / Enterprise では、代替モデルが自動で有効になるとは限りません。** 12-14 の投稿は、管理者が既定の有効化を切っているか、モデルを個別に無効にしている場合を除き、代替は既定で有効だとしています。一方、GitHub Docs は **Claude Fable 5.2 と Kimi K3.1 Pro を、組織の既定の設定にかかわらず最初は無効**のモデルに挙げています。この 2 つへ移る組織は、管理者が model policy で有効になっているかを確かめます。設定の見方は [Copilot ガイドの「管理者が確認すること」](../copilot/README.md#管理者が確認すること)にまとめています。
- 2 つの投稿は、**ワークフローと連携を対応モデルに更新する**よう求めています。廃止されたモデルを外す操作は要りません。custom agent や CLI の指定をどう直すかの説明はありません。
- 2026-12-27 時点で、[Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models) の対応モデルの表から、Claude Haiku 4.5 を除く 6 つが消えていました。同じページの「Model retirement history」には、7 つすべてが廃止日つきで載っています。
- 代替モデルとの料金や倍率の差は、予告にも実施の投稿にも書かれていません。費用の確かめ方は [エージェントの費用管理](agent-costs.md) を参照してください。

## 2. 告知から廃止までの期間は、製品ごとに違う

同じモデルでも、**どこから使っているか**で止まる日が違います。各社の公式の方針は次のとおりです。

| 使い方 | 公式の方針 | 止まった後 |
|---|---|---|
| Claude API（Anthropic が運営する経路） | 公開モデルは **少なくとも 60 日前**に告知し、使っている顧客にはメールでも知らせる。状態は Active → Legacy → Deprecated → Retired の順 | **Retired のモデルへの要求は失敗する**（Messages API は 404 `not_found_error`）。Amazon Bedrock と Google が運営する経路は、それぞれの日程に従う |
| OpenAI API | GA のモデルは **少なくとも 6 か月前**、特化版と画像モデルは 3 か月前、preview のモデルは 2 週間ほどのこともある | shutdown 後は通常の API で受け付けない。`GET /v1/models` の `shutdown_date` で予定を確かめられる |
| GitHub Copilot | 告知期間の決まりは、本記事が確かめた範囲では見つからなかった。12 月の例では **約 1 か月前**（11-13 → 12-14、11-17 → 12-18）で、予告の後に日付が変わったモデルもある（Kimi K3）。Opus 4.8 (fast) は**告知と同じ日** | モデルピッカーから消える。Business / Enterprise は代替が自動で有効になることがある |
| Claude Code・Codex | モデルの寿命は、それぞれの提供元（Anthropic・OpenAI）の方針に従う | Claude Code は、廃止予定のモデルに警告を出す。Retired のモデルで保存したセッションを再開すると、保存したモデルではなく、通常の優先順位でモデルを選び直す |

**本記事の見立て**: Copilot のように多くの提供元のモデルを束ねる製品では、元の提供元が提供をやめると、その日に使えなくなることがあります。Opus 4.8 (fast) がその例です。告知を待ってから動くのではなく、**モデル名をどこに書いているかを普段から把握しておく**方が、被害は小さくなります。

### 提供元どうしの契約でも変わる

モデルの提供は、製品の運営元とモデルの提供元の契約にも左右されます。OpenAI は 2026-08-28、SpaceX に買収された Cursor へのモデル提供の契約を終えると告知し、11-12 を停止日の案としていました。11-12 に期限を一時的に延ばし、**12-02 に SpaceX と新しい合意をして、Grok Build（旧 Cursor）で OpenAI のモデルを使えるようにすると発表しました**（[OpenAI 公式](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)、2026-12-09 確認）。

結果として止まりませんでしたが、利用者から見ると、**3 か月あまり、使えるかどうかが決まらない期間がありました**。報道では、Grok 以外のモデルが Grok Build の契約に含まれなくなったという指摘もあります。これは本記事では確かめていません。製品の運営元が変わったときの確かめ方は、[エージェントの周辺ツールが終わるとき](tool-exit-plan.md) と同じ考え方で整理できます。

## 3. モデル名を書いている場所を探す

廃止で困るのは、**人が見ていない場所**に書いたモデル名です。次の場所を探します（本記事の提案）。

| 場所 | 例 | 止まったときに起きること |
|---|---|---|
| Copilot の custom agent | `.github/agents/*.agent.md` の frontmatter の `model:` | 公式の [設定リファレンス](https://docs.github.com/en/copilot/reference/custom-agents-configuration)は「未設定なら既定のモデルを継承する」とだけ書いており、**指定したモデルが使えないときの挙動は書かれていません** |
| Claude Code の設定 | `settings.json` の `model`、環境変数 `ANTHROPIC_MODEL`・`ANTHROPIC_DEFAULT_OPUS_MODEL` など、起動時の `--model` | 優先順位に従って別のモデルが選ばれることがある。managed settings の `availableModels` で拒否されたモデルは、起動時に外されて警告が出る |
| Codex の設定 | `~/.codex/config.toml` と profile の `model`、`codex exec` に渡す `--model` | 公式は、サインインしているアカウントで使えるモデルを指定するよう案内している |
| CI・定期実行 | GitHub Actions の workflow、Agentic Workflows、cron で動かすスクリプトの引数 | 人が見ていないので、**失敗に気づくのが遅れる** |
| API を直接呼ぶコード | `model="gpt-5"` のような固定の文字列、設定ファイル、環境変数 | Claude API は 404、OpenAI API は受け付けない |
| 社内の手順書・評価の記録 | 「このモデルで確かめた」と書いた手順書、Skill の評価結果 | 動作は止まらないが、記録が古くなる |

### 探し方の例

リポジトリの中は、廃止されるモデルの名前で検索します。PowerShell で実行します。

```powershell
git grep -n -i -E 'fable[- ]?5([^.]|$)|haiku[- ]?4[.-]5|gemini[- ]?3\.8[- ]?flash|gemini[- ]?4[- ]?argon|grok[- ]?4\.6|kimi[- ]?k3([^.]|$)|mai[- ]code[- ]1\.1|gpt-5([^.]|$)|(^|[^a-z0-9])o3(-pro)?([^a-z0-9.]|$)'
```

- **表記の揺れ**に注意します。同じモデルが `claude-haiku-4-5`・`Claude Haiku 4.5`・`haiku-4.5` のように書かれていることがあります。上の正規表現は例で、すべての書き方を拾える保証はありません。
- リポジトリの外の設定（`~/.claude/settings.json`、`~/.codex/config.toml`、CI の secrets や variables、クラウドの環境変数）も確かめます。
- 組織のリポジトリが多い場合は、GitHub のコード検索で組織全体を検索します。

## 4. 置き換えるときに決めること

### 4-1. 版を固定するか、alias に任せるか

| 書き方 | 例 | 向く用途 | 注意 |
|---|---|---|---|
| **alias**（系列の名前） | Claude Code の `opus`・`sonnet`・`haiku`、Copilot のモデルピッカーの既定 | 対話で使う、常に新しいモデルでよい | 公式は、alias が**提供元ごとの推奨版を指し、時間とともに変わる**と説明している。知らないうちに挙動が変わる |
| **版を固定した名前** | `claude-opus-5-5`、custom agent の `model:` に具体的な版 | CI・評価・再現性が要る自動化 | 廃止のたびに書き換える必要がある。書いた場所を記録しておく |

**本記事の提案**: 対話の作業は alias、**結果を比べたい自動化と評価は版を固定**、と分けます。固定した場所は一覧にしておき、廃止の告知が出たらその一覧だけを見れば済むようにします。

### 4-2. 代替モデルで何を確かめるか

公式が挙げる代替は、**世代も挙動も違う別のモデル**です。12 月の例でも、Haiku 4.5 → Haiku 5.5、Gemini 4 Argon → Gemini 4 Carbon のように、系列や世代が変わります。置き換えたら次を確かめます（本記事の提案）。

- **Skill・指示ファイル・prompt の評価をやり直す**。モデルを固定して評価していたなら、代替モデルで同じ評価を回します（[Skill / エージェントの評価](evals.md)）。
- **費用**。料金と倍率は告知に書かれていないことが多いので、公式の料金ページで確かめます。
- **使える機能**。tool の呼び出し、長いコンテキスト、画像入力などが、元のモデルと同じに使えるかを確かめます。
- **代替が「未定」と予告されたモデル**は、公式の代替を待たずに、自分で移行先の候補を選んでおきます。Kimi K3 は 11-13 の予告で「未定」とされ、本記事が確かめた範囲では、代替の Kimi K3.1 Pro が示されたのは廃止当日の 12-18 の投稿でした。

### 4-3. 組織で許可するモデルを誰が更新するか

モデルの許可範囲を絞っている組織では、代替モデルを**評価が済むまで有効にしない**運用もできます。ただし、その間は廃止されたモデルも代替モデルも使えない人が出ます。

| 製品 | 許可範囲の設定 | 解説 |
|---|---|---|
| GitHub Copilot | model policy（設定画面・Copilot model policy API） | [Copilot ガイド](../copilot/README.md#モデルの方針を-api-で管理する--copilot-model-policy-api2026-10-19) |
| Claude Code | managed settings の `availableModels`・`availableModelsMatch`・`deniedModels` | [新しいモデルを検証前に使わせない](../claude-code/basics.md#新しいモデルを検証前に使わせない--availablemodelsmatch-と-deniedmodels) |

**本記事の提案**: 廃止の告知が出たら、**廃止日より前に代替モデルの評価と許可を終える**日程を決めます。12-14 の例では、告知から廃止まで 1 か月でした。評価に 1 か月以上かかる組織は、告知を待たずに、新しいモデルが出た時点で評価を始めます。

## 5. 告知を見落とさない

| 提供元 | 告知の場所 |
|---|---|
| GitHub Copilot | [GitHub Changelog](https://github.blog/changelog/)（「deprecation」「deprecated」の投稿） |
| Anthropic | [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)。API を使っている顧客にはメールも届く |
| OpenAI | [Deprecations](https://developers.openai.com/api/docs/deprecations)。影響する顧客にはメールも届く |

- **Copilot 経由で Claude や Gemini を使っている場合**、Anthropic や Google の告知と Copilot の告知の両方が関係します。Copilot が元の提供元より早く止めることも、Opus 4.8 (fast) のように同時に止めることもあります。
- 本ガイドでは、週ごとの動向を [Skills 最新動向](../trends.md) にまとめています。

## 6. コミュニティの見方 — Hacker News

> 以下は Hacker News についての記録で、公式の説明でも本記事の確認結果でもありません。

2026-12-09 の確認時点では、12 月の Copilot のモデル廃止や、OpenAI と SpaceX の 12-02 の合意について、まとまった議論のスレッドは見つけられませんでした。議論が見つかったら追記します。

## 関連ドキュメント

- [GitHub Copilot ガイド — モデルの廃止](../copilot/README.md#モデルの廃止--2026-10-02-実施分と-2026-10-19-予定分) — 10 月の廃止と、Business / Enterprise の管理者が確認すること
- [Claude Code のカスタマイズ機能](../claude-code/basics.md#新しいモデルを検証前に使わせない--availablemodelsmatch-と-deniedmodels) — 組織で使えるモデルを絞る設定
- [Skill / エージェントの評価（evals）](evals.md) — 代替モデルでの再評価
- [エージェントの費用管理](agent-costs.md) — モデルを替えたときの費用の確かめ方
- [エージェントの周辺ツールが終わるとき](tool-exit-plan.md) — 製品の運営元が変わったときの確かめ方
- [エージェントが作業を断る・別のモデルに替わるとき](agent-refusals.md) — 廃止ではなく、安全の自動判定で別のモデルに替わる場合の見分け方

## 参考リンク

- [Upcoming deprecation of selected GitHub Copilot models in December](https://github.blog/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/) — 12-14 の廃止の予告。Kimi K3 を含む 6 モデルと代替、Haiku 4.5 の例外（GitHub 公式・2026-11-13 公開・2026-12-27 確認）
- [Upcoming deprecation of MAI-Code-1.1-Flash in December](https://github.blog/changelog/2026-11-17-upcoming-deprecation-of-mai-code-1-1-flash-in-december/) — 12-18 の廃止の予告、local model の扱い（GitHub 公式・2026-11-17 公開・2026-12-27 確認）
- [GitHub Copilot models deprecated on December 14, 2026](https://github.blog/changelog/2026-12-14-github-copilot-models-deprecated-on-december-14-2026/) — 5 モデルの廃止の実施と代替、Kimi K3 の日付の変更、管理者向けの扱い（GitHub 公式・2026-12-15 公開・2026-12-27 確認）
- [GitHub Copilot models deprecated on December 18, 2026](https://github.blog/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/) — Kimi K3 と MAI-Code-1.1-Flash の廃止の実施と代替（GitHub 公式・2026-12-18 公開・2026-12-27 確認）
- [Supported AI models in GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models) — 対応モデルの表、廃止の履歴、既定で無効のモデル、Haiku 4.5 の注記（GitHub 公式・2026-12-27 確認）
- [Adding LLM models to GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-llm-models) — MAI Code 1.1 Flash を手元の Windows PC で動かす手順（GitHub 公式・2026-12-27 確認）
- [Claude Opus 4.8 (fast) deprecated on November 30, 2026](https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026/) — 元の提供元の判断に伴う同日の廃止（GitHub 公式・2026-12-09 確認）
- [Custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration) — custom agent の `model` プロパティ（GitHub 公式・2026-12-09 確認）
- [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) — Anthropic のモデルの状態、60 日前の告知、Retired のモデルへの要求の扱い（Anthropic 公式・2026-12-09 確認）
- [Model configuration](https://code.claude.com/docs/en/model-config) — Claude Code のモデルの優先順位、alias、版の固定、`availableModels`（Anthropic 公式・2026-12-09 確認）
- [Deprecations](https://developers.openai.com/api/docs/deprecations) — OpenAI の告知期間、12-11 の shutdown と移行先（OpenAI 公式・2026-12-12 確認）
- [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) — Codex の `model` と profile（OpenAI 公式・2026-12-09 確認）
- [Our decision on Cursor following its acquisition by SpaceX](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/) — 8-28 の契約終了の告知、11-12 の延長、12-02 の合意（OpenAI 公式・2026-12-09 確認）
