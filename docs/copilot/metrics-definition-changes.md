# Copilot の利用指標の数え方が変わるとき — 12-10 の修正と 1 月の adoption phase の変更

> **対象ツール**: GitHub Copilot（usage metrics API・NDJSON の書き出し・dashboard） ｜ **実行環境**: Cloud（GitHub の管理画面・REST API） ｜ **対象読者**: Copilot の利用状況を集計・報告している Enterprise / Organization の管理者、導入効果の報告を受ける人 ｜ **最終更新**: 2026-12-16

> 2026-12-11、GitHub は Copilot の利用指標の**数え方の誤りを 2 つ直した**と発表しました。直した値は **2026-12-10 の分から**出ます。それより前の日の値は直されません。さらに **2027 年 1 月**には、AI adoption phases（利用者を段階に分ける区分）の定義も変わります。
>
> このページは、すでに利用指標を集計して報告している人が、**この 2 つの変更で何を確かめ、どう報告すればよいか**をまとめます。そのうえで、指標の定義が変わっても比較を誤らないための扱い方を書きます。記載は **2026-12-16 に確認した GitHub の変更ログと公式ドキュメント**に基づきます。実機・API・管理画面での検証はしていません。「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。

---

## 1. 12-10 から何が変わったか

**提供元: Official ／ 状態: GA（改善）**。出典は [Two fixes to Copilot usage reporting](https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/)（2026-12-11）です。

| 修正 | 以前 | 12-10 の分から | 影響を受ける値 |
|---|---|---|---|
| **code review を cloud agent として数えない** | Copilot code review の利用が、cloud agent の利用としても数えられていた | cloud agent の値には cloud agent の利用だけが入る | cloud agent の利用者数、利用者ごとの `used_copilot_cloud_agent` と、同じ値を持つ別名 `used_copilot_coding_agent` |
| **code review を 1 回として数える** | 1 回のレビューの中の sub-session がそれぞれ数えられていた | 1 回のレビューを 1 として数える | `code_review` client の `session_count` |
| （同時の変更）session ID のない request | session として数えられていた | どの client でも `session_count` に入れない。request 数と token 数には残る | 各 client の `session_count` |

公式の説明で、あわせて押さえておく点は次のとおりです。

- **過去の日の値は直しません。** 12-09 以前の日は、誤った数え方のまま残ります。
- **28 日・週・月の合計は、しばらく古い値と新しい値が混ざります。** 古い日が期間から外れるまで続きます。公式は、傾向を比べる前に **28 日まるごと待つ**よう勧めています。
- **請求には影響しません。** request 数・token 数・`ai_credits_used` は変わりません。
- **adoption phase の人数が動くことがあります。** cloud agent として数えられていた活動が期間から外れるためで、公式は「利用が減ったのではなく、帰属が正確になった」と説明しています。phase の定義自体は、この時点では変わっていません。

つまり、12-10 をまたいで **cloud agent の利用者数が下がり、code review の session 数も下がって見える**のは、使い方が変わったからではなく数え方が変わったからです。

> **見るための条件**: Enterprise owner・Enterprise の billing manager・Organization owner、または「View Copilot Metrics」権限を持つ custom role が見られます。Copilot usage metrics のポリシーを有効にしておく必要があります。

## 2. 1 月に adoption phase の定義が変わる

同じ変更ログは、**2027 年 1 月**に AI adoption phases を改めると予告しています。**日付は書かれていません。**

adoption phase は、直近 28 日のうち **2 日以上**使った機能をもとに、利用者を段階に分ける区分です（[AI adoption phases](https://docs.github.com/copilot/reference/copilot-usage-metrics/ai-adoption-phases)）。2026-12-16 時点の公式ドキュメントと、1 月の予告を並べると次のようになります。

| 段階 | 現在のドキュメント（`v1`） | 1 月の予告（`v2`） |
|---|---|---|
| Chat-first（API では `No Cohort`） | 下の機能をどれも使っていない | 記載なし |
| Phase 1 | Code first：inline の補完、またはファイルに書き込む agent の編集 | 変更なし |
| Phase 2 | Agent first：Copilot CLI・cloud agent・code review の**どれか 1 つ** | Agent use：cloud agent・code review・Copilot CLI を使っている |
| Phase 3 | Multi-agent：Copilot app、または Phase 2 の機能を **2 つ以上** | Agent first：Copilot app か VS Code の Agents window を使っている。**いくつ使ったかではなく、どの道具を使ったか**で決める |

- 新しい定義で計算した report は、`ai_adoption_phase.version` が **`v2`** になります。それより前の日は `v1` のままで、**計算し直されません**。
- **同じ「Agent first」という名前が、`v1` では Phase 2、`v2` では Phase 3 を指します。** 名前で集計していると、1 月をまたいで意味が入れ替わります（本記事の見立て）。
- `v1` では「CLI と code review を両方使う人」は Phase 3 でしたが、`v2` の予告では、Copilot app か Agents window を使わない限り Phase 2 です。**1 月に Phase 3 の人数が減って見えることがあります**（本記事の見立て。予告の文面から読んだもので、GitHub が人数の増減を説明しているわけではありません）。
- 2026-12-16 時点の公式ドキュメントは `v1` の定義のままです。1 月以降は、ドキュメントが更新されたかを確かめてください。

## 3. 影響を受けやすい使い方

次のような使い方をしている場合は、12-10 と 1 月の 2 か所で数字が段差を作ります（本記事の見立て）。

| 使い方 | 起きやすいこと |
|---|---|
| 月次・四半期の報告で cloud agent の利用者数を出している | 12 月の数字が 11 月より下がり、「利用が減った」と読まれる |
| 28 日の report の合計を、そのまま前の期間と比べている | 12-10〜2027-01-06 ごろまでの 28 日の値は、古い数え方と新しい数え方が混ざる |
| code review の `session_count` でレビューの量を見ている | 12-10 から下がる。レビューの数が減ったわけではない |
| `used_copilot_coding_agent` を「コーディングエージェントを使った人」として集計している | 以前は code review だけを使った人も入っていた。12-10 から外れる |
| adoption phase の人数や比率を KPI にしている | 12-10 の後に動き、1 月にもう一度動く。phase の名前も入れ替わる |
| 費用の按分に利用指標を使っている | 請求の値（request・token・`ai_credits_used`）は変わらないので、費用の側には段差が出ない。利用者数で割った単価だけが動く |

## 4. 管理者が今やること

以下は本記事の提案です。

1. **12-10 を区切りとして記録する。** 自前の dashboard やスプレッドシートに「2026-12-10 から数え方が変わった」と注記を入れる。グラフなら縦線を引く。
2. **報告を受ける人に先に伝える。** 12 月の報告で cloud agent の利用者数や code review の session 数が下がる理由を、数字より先に説明しておく。下がった値をもとに「利用が減った」という判断がされないようにする。
3. **比較の期間を区切りの後に揃える。** cloud agent と code review の傾向は、28 日の report の期間がすべて 12-10 以降になる日（2027-01-06 ごろ。本記事の計算）から比べる。それまでは、12-10 以降の 1 日の report を使う。
4. **1 日の report を自分で保存しておく。** 過去の日は直されないので、どの日がどの数え方かを後から区別するには、日ごとの生の値と取得日を残しておく必要がある。28 日の report を毎日足すと期間が重なるので、保存するのは 1 日の report にする（[PR 指標の読み方](pr-metrics.md)）。
5. **adoption phase は版で分けて集計する。** 1 月からは `ai_adoption_phase.version` を一緒に保存し、`v1` と `v2` を同じグラフで続けない。phase は名前ではなく番号と版の組で扱う。
6. **cloud agent の利用者を数え直したいなら、別の field を使う。** 12-09 以前の cloud agent の利用を正しく知る方法は、変更ログには書かれていません。code review の利用と分けて見る必要があるなら、12-10 以降のデータで判断する。

利用指標の欠損（`client_telemetry_present` など）も同じ report に入ります。数字が下がったときは、数え方の変更と欠損のどちらで説明できるかを先に切り分けてください（[利用指標の欠損を先に確認する](README.md#利用指標の欠損を先に確認する)）。

## 5. 定義が変わっても比較を誤らないために

Copilot に限らず、エージェントの利用指標は、機能が増えるたびに項目と数え方が変わります。今回のように**過去の値を直さない**変更もあります。次の扱いを決めておくと、変更のたびに慌てずに済みます（本記事の提案）。

| 決めておくこと | 理由 |
|---|---|
| **指標ごとに、どの版・どの定義かを記録する** | 同じ field の名前でも、日によって数えているものが違うことがある |
| **変更ログを読む担当を決める** | 今回の変更は請求に影響しないため、請求の通知からは気づけない |
| **生の 1 日の値を自分で保存する** | 提供元が過去の値を直さない、または逆に直してしまう場合のどちらでも、手元で比べ直せる |
| **区切りをまたぐ比較では、前後で別の系列として示す** | 1 本の線にすると、数え方の変更が利用の増減に見える |
| **利用の指標を成果の指標と分ける** | 利用者数や phase は「使われているか」を表すだけで、成果を表さない。数え方が変わって動くのは主に利用の側 |
| **利用者数を個人やチームの評価に使わない** | 定義の変更で数字が動くうえ、数字を上げるための使い方を招きやすい（6 節） |

指標を「採用・活動・成果」の 3 層に分けて読む方法は [AI 導入の効果をどう測るか](../dev-methods/ai-adoption-metrics.md) にまとめています。

## 6. コミュニティの見方 — Hacker News

> 以下は Hacker News の利用者の意見で、公式の説明でも本記事の確認結果でもありません。

2026-12-16 の時点で、12-11 の変更ログについての Hacker News の議論は見つけられませんでした。参考として、利用指標の使われ方をめぐる以前の議論を挙げます。

- 「[Microsoft lets bosses spot teams that are dodging Copilot](https://news.ycombinator.com/item?id=45540174)」（2025-10-10 投稿、確認時点で 106 points・93 comments）は、Microsoft 365 Copilot の利用状況を管理職がチーム単位で見られる機能（Viva Insights）を扱ったスレッドです。GitHub Copilot の usage metrics とは別の製品です。
- **利用の数字を上げるための行動**: 利用率を比べ始めると、数字を上げるためだけに使う「ランキング遊び」が起きる、という意見が複数ありました。
- **何を測っているか**: 利用の量は仕事が進んだかどうかを表さない、成果で管理するほうがよい、という意見が見られました。
- **他社との比較**: 上位の企業を基準にすると、ほとんどの会社が常に「下回っている」ことになる、という指摘がありました。
- **プライバシー**: 個人単位の利用の計測は行き過ぎだ、という意見もありましたが、議論の中心ではありませんでした。

本記事の見立てとして、これらの懸念は、**数え方が変わって数字が段差を作ったとき**にいっそう効いてきます。数字の動きを利用者の行動の変化と取り違えないよう、4 節の区切りの記録を先に済ませてください。

## 関連ドキュメント

- [Copilot の PR 指標の読み方](pr-metrics.md) — ユーザー別レポートの取得と、28 日の report を足さない理由
- [GitHub Copilot ガイド — 利用指標の欠損を先に確認する](README.md#利用指標の欠損を先に確認する) — telemetry の欠損と最低バージョンの field
- [AI 導入の効果をどう測るか](../dev-methods/ai-adoption-metrics.md) — 採用・活動・成果の 3 層と、指標の落とし穴
- [エージェントの費用管理](../dev-methods/agent-costs.md) — 請求の値と利用の値を分けて見る
- [Skill / エージェントの評価（evals）](../dev-methods/evals.md#copilot-code-review-の-addressed-rate) — code review の指標

## 参考リンク

- [Two fixes to Copilot usage reporting](https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/) — 12-10 からの 2 つの修正、過去の値を直さないこと、請求への影響がないこと、1 月の adoption phase の変更（GitHub 公式・2026-12-11 公開・2026-12-16 確認）
- [Copilot usage metrics API and export fields](https://docs.github.com/copilot/reference/copilot-usage-metrics/metrics-api-fields) — `used_copilot_cloud_agent`・`session_count`・`ai_adoption_phase` などの定義（GitHub 公式・2026-12-16 確認）
- [AI adoption phases](https://docs.github.com/copilot/reference/copilot-usage-metrics/ai-adoption-phases) — 現在（`v1`）の phase の定義と判定の条件（GitHub 公式・2026-12-16 確認）
- [Copilot usage metrics API adds cohorts for AI adoption](https://blog.github.com/changelog/2026-05-29-copilot-usage-metrics-api-adds-cohorts-for-ai-adoption/) — adoption phase の導入（GitHub 公式・2026-05-29。本文は未確認で、一覧の題名と日付のみ確認）
- [Hacker News: Microsoft lets bosses spot teams that are dodging Copilot](https://news.ycombinator.com/item?id=45540174) — 利用指標の使われ方をめぐるコミュニティの反応（2026-12-16 確認）
