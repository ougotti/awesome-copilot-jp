# Skill / エージェントの評価（evals） — 変更時の回帰と本番品質を分けて測る

> **対象ツール**: ツール横断（GitHub Copilot・Claude Code・Codex・本番エージェント基盤ほか） ｜ **実行環境**: CLI（ターミナル）/ Cloud ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-11-07

> [Skill / Plugin のセキュリティ](skill-security.md)は「**導入前**に入れてよいものか」を扱います。このページはその先、「**変更した Skill / Plugin が効いているか**」と「**本番エージェントが目的を達成しているか**」を測る話です。両者は対象と実行頻度が異なります。

---

## 1. 最初に分ける — 回帰評価・本番品質・インフラ監視

「エージェントの評価」には、少なくとも次の 3 つがあります。観測に同じ trace を使う場合でも、問いと合格条件は同じではありません。

| 区分 | 確認する問い | 主な評価対象 | 実行する時点 |
|------|-------------|-------------|-------------|
| **Skill / Plugin の回帰評価** | 変更によって期待した挙動になったか | 発火、手順、出力、tool の利用・順序、生成ファイル | 導入前後、変更時、CI |
| **本番エージェントの品質評価** | 実際の利用で目的を達成し続けているか | goal completion、helpfulness / correctness、tool 選択・引数、routing / trajectory | リリース前の履歴評価、本番 traffic の継続評価、障害調査 |
| **インフラ・実行時監視** | 実行基盤が正常か | latency、error、timeout、throttling、権限、リソース | 本番稼働中 |

このページの 2〜5 節は **Skill / Plugin の回帰評価**を詳しく扱い、6 節で**本番エージェントの品質評価**を選ぶ軸を整理します。インフラ監視と trace の取得方法は [AI エージェントの実行基盤（ハーネス）](harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions) を参照してください。インフラのメトリクスが正常でも、誤った tool 選択や目的未達は起こり得るため、品質評価の代わりにはなりません。

## 2. Skill / Plugin をなぜ測るのか

Skill は増やすほどコンテキストを圧迫し、意図しないものが選ばれることがあります（[skills.sh ガイド「選ぶときの注意」](skills-sh.md#選ぶときの注意)で触れている問題の裏返しです）。増やした・変更した分だけ、それが実際に効いているかを確認する側の設計も必要になります。

「効いている」は当たり前には成立しません。SkillsBench（[arXiv:2602.12670](https://arxiv.org/abs/2602.12670)）は、複数タスク・複数ドメイン・複数の model-harness 構成で Curated Skills の効果を計測し、**平均では成功率が改善する一方、ドメインや構成によって効果の大きさは大きくばらつき、改善が乏しい構成もある**と報告しています。「Skill を入れれば必ず伸びる」とは言えません。具体的な数値はアブストラクトで直接確認してください（取得日: 2026-09-07）。

## 3. Skill / Plugin の退行パターン

Skill を追加・変更したときに起きる失敗は、だいたい次の型に収まります。

| パターン | 内容 |
|---------|------|
| ① 発火しない | 呼ぶべき場面でエージェントが Skill を選ばない |
| ② 過剰に発火する | 関係のない場面でも Skill を選んでしまう（false positive） |
| ③ 必要な手順を飛ばす | 発火はするが、途中のステップを省略する |
| ④ 余計なファイルを残す | 作業後の後始末ができていない |

①②は多くの場合、`description` の書き方に起因します。OpenAI の解説記事は次のように述べています。

> The name and description matter more than they might seem. They're the primary signals Codex uses to decide _whether_ to invoke the skill at all.

逆に `description` が曖昧・広すぎると、「隣接する要求にも意図せず一致してしまい、Codex が積極的すぎる選択をする」（過剰発火）という指摘もあります。`description` の具体的な書き方（良い例・悪い例）は [Codex スキルカタログ「`description` の書き方」](../codex/catalog.md#description-の書き方)にすでにまとまっているため、ここでは重複させず、**その書き方が自動選択の精度をどれだけ左右するか**という評価側の理由づけだけを補います。

## 4. Skill / Plugin を測る最小手順

OpenAI の解説記事は 8 段階の手順を示していますが、最小限に絞ると次の流れになります。

1. **成功の定義を先に決める** — 結果（outcome）・手順（process）・スタイル（style）・効率（efficiency）のどれを測るかを決めておく
2. **実際に起きた失敗を題材にタスクを作る** — 10〜20 件程度で十分。明示的な呼び出し・暗黙的な呼び出し・**呼ばれてはいけない場面（ネガティブコントロール）**を混ぜる
3. **同一ケース・同一モデル・同一試行回数で「Skill あり / なし」を比較する** — 変更の因果効果を見るには、この対照が要る
4. **決定論的な採点を基本にする** — テキスト一致、JSON 検証、ファイル存在確認、スクリプトによるオラクル判定。スタイルなど自動判定しにくい部分だけ、構造化ルーブリックや LLM ジャッジを補助的に使う
5. **変更のたびに回す** — 一度きりの計測ではなく、Skill を変更するたびに同じタスク集合で再実行する

LangChain の解説記事（“Evaluating Skills”, Robert Xu, 2026-03-05）は、自社のタスクで Claude Code を Skill なし / ありで比較したところ「Skill なしでは完了率が低く、Skill ありで大きく改善した」と報告しています（対象タスクやモデルの詳細は記事に明記されていないため、数値の一般化はできません）。同記事は判定に `trajectory_evaluator.py` という構造化出力（JSON）を期待値と照合するスクリプトを使い、Skill 呼び出しの有無・完了ステップ数・ターン数・実行時間を追跡しています。

### モデルの更新も「変更」として扱う — prompt-audit で点検してから測る

Skill を書き換えていなくても、**モデルを更新すれば挙動は変わります**。Anthropic の点検手順書は、古いモデル向けに足した強い言葉・細かい手順・禁止事項が、指示をより文字どおりに受け取る新しいモデルでは、過剰な発火や過剰な計画の原因になると説明しています。Claude Code には、この点検を行う入口が 2 つあります。

| 入口 | 点検する対象 | 必要な版 | 一次情報 |
|------|-------------|---------|---------|
| `/claude-api prompt-audit` | Claude API を使うアプリの system prompt、tool description、Skill、リクエストを組み立てるコード | Claude Code 2.1.221 以降 | [公式コマンドリファレンス](https://code.claude.com/docs/en/commands) |
| `/doctor prompt-audit`（別名 `/checkup prompt-audit`） | Claude Code の設定（`CLAUDE.md`、Skill、agent、command） | Claude Code 2.1.283 以降（2026-09-25） | [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)（2026-09-27 時点でコマンドリファレンスは未記載） |

`/doctor prompt-audit` は、古いパス、使えなくなった command、互いに矛盾する指示ファイルを報告の先頭に出します。Claude Code が公式に案内している thinking のキーワードは、古い書き方として扱わずに残します。

点検の進め方は、`/claude-api prompt-audit` が読み込む [手順書（`prompt-audit.md`）](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) に書かれています。要点は次の 4 つです。

1. **対象モデルを先に決める** — ある世代で必要だった指示が、次の世代では不要になる。何が不要かはモデルごとに違う
2. **報告と提案 diff の 2 つを出し、ファイルは書き換えない** — 各指摘に場所・該当する型・根拠・確信度を付ける。適用は、依頼で明示されたときだけ
3. **根拠を示せない指摘は diff に入れない** — 確信度の低い指摘は報告だけにする。**何も見つからなければ何も変えない**のが正しい結果
4. **削除は仮説として扱う** — 変更の前後で挙動を確かめ、退行したら元の長い文ではなく最小の形で戻す。モデルが更新されるたびに点検し直す

指摘される書き方の例です。

| 型 | 例 | 新しいモデルで起きること |
|----|----|------------------------|
| 強い言葉 | `CRITICAL: You MUST ...` や `IMPORTANT: NEVER ...` がいくつも並ぶ | 過剰な発火、グレーな場面での硬直した応答 |
| API の機能で置き換わった足場 | 「step by step で考えて」、JSON を出させるための prefill | thinking の設定や structured outputs で置き換える対象 |
| 手順の過剰な指定 | 判断が必要な作業に STEP 1, 2, 3 ... と手順を書き込む | モデル自身の計画より出力の質が下がる |
| 役目を終えた記述 | 特定の旧モデル向けの回避策、「以前は〜だったが今は〜」という差分の書き方 | 誰も削除しないまま積み上がる |
| Skill に特有の型 | 1 回のセッションでの失敗から作った恒久ルール、固定のパスや版番号 | 次のセッションでは起きない問題を避け続け、実態ともずれる |

一方で、手順書は**「短くする」作業ではない**と明記しています。次のものは残します。

- 作成者しか知らない文脈 — 利用者、環境、品質基準、制約の**理由**
- 破壊的な操作・認証・コンプライアンスなど、安全な手順が 1 つしかない作業の厳密な手順
- 新しいモデルでも再現する失敗への禁止事項
- Skill の `description` のような、呼び出すかどうかの判定に使う文言（意図して強めに書いている場合がある）

tool description については、不足している方が多いとして**追記を提案**することもあります。

点検は書かれた文面を読む静的な検査で、挙動を確かめる eval の代わりにはなりません。モデルを更新したときは、次の順に進めます。

1. prompt-audit で指摘を得る（`/claude-api prompt-audit` では報告と提案 diff）
2. 採用する変更を選ぶ（手順書は 1 つの指摘を 1 つの hunk にするため、選んで採用できる）
3. 変更の前後で同じ eval（[`plugin eval`](#claude-code-組み込みの-plugin-eval) など）を回し、発火・手順・出力が退行していないか確かめる

prompt-audit は Claude 向けの機能です。点検の観点（強い言葉、過剰な手順、役目を終えた回避策）は `AGENTS.md` や `.github/copilot-instructions.md` のようなツール横断の指示ファイルにも当てはまりますが、GitHub Copilot や Codex に同じ機能があるわけではありません。

## 5. 道具 — 「実行基盤のハーネス」と「評価用ハーネス」を区別する

[AI エージェントの実行基盤（ハーネス）](harness.md)でいう「ハーネス」は、**エージェントを動かす裏側の仕組み**（ツール呼び出し・状態管理・ループ制御）を指します。このページで扱う「eval harness」は同じ単語を使いますが指すものが違い、**変更前後の実行結果を集めて採点する測定用の実行環境**です。前者はエージェントを動かすための土台、後者はその土台の上で「変えた結果どうなったか」を記録・採点するための足場です。両方が「ハーネス」と呼ばれるため、文脈で区別してください。

| 道具 | 位置づけ | 提供元 | 状態 | 前提・注意 |
|------|---------|-------|------|-----------|
| Codex `codex exec --json` / `--output-schema` | 実行トレース（JSONL）の取得と構造化出力での採点をビルトインで提供 | Official（OpenAI） | GA | 利用するモデルの料金・利用枠に従う |
| Claude Code `claude plugin eval` | Plugin あり / なしの反復実行、grader による採点、JSON / HTML report をビルトインで提供 | Official（Anthropic） | GA | 2.1.269 以降。server-side の利用可否に従う |
| [adewale/skill-eval-harness](https://github.com/adewale/skill-eval-harness) | 同一ケース・同一モデル・同一試行回数で Skill あり / なしを比較し、決定論的に採点する | Community | Experimental | 利用する各 CLI とモデルの料金・利用枠に従う |
| Strands Evals / Amazon Bedrock AgentCore Evaluations | Skill の選択と手順遵守を、記録した trajectory または本番 trace から別々に採点する | Official（AWS） | Strands Evals: —（公式記事に状態明記なし）/ AgentCore Evaluations: GA | Strands Evals は SDK、AgentCore Evaluations は AWS サービス。後者は trace 上の Skill 読み込みを認識できることが前提 |

`skill-eval-harness` は Claude・Codex・Gemini・Mistral Vibe・Pi・Jetty（と検証用のスタブランナー）に対応し、MIT ライセンスで公開されています。採点はテキスト一致・正規表現・JSON 検証・ファイル存在確認・スクリプトオラクルによる決定論的な方式が基本で、モデル呼び出しを伴う LLM ジャッジは任意機能として用意されています。テストケースに含めた正解が実行ログへ漏れていないかを検知する "leakage lint" を持ち、再現性を損なわないための工夫になっています。

### Skill を選べたか・手順を守れたかを別々に測る

AWS が 2026-09-22 に公開した [Skill 評価の実装例](https://aws.amazon.com/blogs/machine-learning/evaluate-skill-equipped-agents-with-strands-evals-and-amazon-bedrock-agentcore/)は、最終応答がもっともらしくても見逃す 2 種類の失敗を分けます。Strands Evals は記録した trajectory を使う開発時の回帰評価、AgentCore Evaluations は OpenTelemetry trace を使う on-demand / batch / online 評価の例です。どちらも評価前に Skill の読み込みを記録できているか確認します。

| 評価器 | 確認すること | 利用できる場所 | 判定 |
|--------|-------------|----------------|------|
| Skill Selection Accuracy | 呼んだ Skill が依頼に適切だったか | Strands Evals / AgentCore Evaluations | Skill 呼び出しごとの二値判定（1 / 0） |
| Skill Instruction Following | 読み込んだ `SKILL.md` の手順を実際に守ったか | Strands Evals / AgentCore Evaluations | 各手順の証拠から 5 段階（1 / 0.75 / 0.5 / 0.25 / 0） |
| `SkillInvoked` | 指定した Skill が読み込まれたか | Strands Evals のみ | モデルを呼ばない決定論的な二値判定 |

最小の回帰ケースでは、①依頼と呼ぶべきSkill名を固定する、②実行のtrajectoryを記録する、③`SkillInvoked`で必須Skillの読み込みを確認してから選択・手順遵守の結果と根拠を読む、という順で確認します。呼ばれてはいけない依頼も別ケースにして、誤起動を検査します。

たとえば「PDF の表を抽出して要約する」ケースで、適切な Skill を読んだのに表の境界確認を飛ばしたら、選択は成功でも手順遵守は失敗です。この場合は `SKILL.md` の手順や構成を見直します。別の Skill を選んだ場合は、重なっている `description` とカタログを見直します。**選択・遵守の judge は呼ばれた Skill だけを採点**するため、呼ぶべき Skill がまったく呼ばれないケースではスコアが出ません。既知の必須経路には `SkillInvoked` を併用し、ネガティブコントロールでは誤起動の有無も検査します。

AgentCore 側は Skill 読み込みの tool call span ごとに結果を出し、`SKILL.md` の読み取りまたは対応フレームワークの Skill 読み込み tool を trace から認識します。trace に Skill 名や本文がなければ採点をスキップします。スコア 0 と結果なしを混同せず、まず [Skill evaluators の検出・スキップ条件](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/skill-evaluators.html)で計測経路を確認してください。LLM judge の閾値は、両製品間でもそのまま移植せず、手元のケースと人の判定で校正します。

### フックを変更したら、許可・拒否・継続・終了を測る

Claude Code の `prompt` / `agent` フックのように、**自然言語で条件を書くフック**は、言い回しやモデル・版の違いで判定が変わり得ます。2.1.294（2026-10-08）では、命令文で書いたフックが本来ブロックすべき操作を通していた問題が修正されました。フックを変えたとき、Claude Code を更新したとき、フックの `model` を変えたときは、次の 4 つの結果を**事前に期待値を決めて**測ります。

| ケース | 入力の例（無害な架空の値） | 期待値 | 落ちたときの意味 |
|--------|---------------------------|-------|----------------|
| 許可 | 条件に当たらない `echo hello` | 実行される | 過剰にブロックしている |
| 拒否 | 条件に当たる `echo HOOK-TEST-DENY` | 実行されない | **すり抜け**。最も重い |
| 継続 | `Stop` で完了の印がない応答 | 作業が続く | 早く止まりすぎる |
| 終了 | `Stop` で完了の印がある応答 | 終了する | 止まらない（8 回連続で打ち切られる） |

- 同じ条件を**疑問文と命令文の両方**で書いた版を用意し、結果が一致するかも見ます。
- 1 回の成功で判断せず、数回繰り返して判定が揺れないかを確かめます。モデルの判断なので、毎回同じ結果になるとは限りません。
- 拒否のケースが 1 回でも通るなら、その制御は permission ルールや `command` フックへ移します。

**→ フックの種類と書き方は [Claude Code のカスタマイズ機能](../claude-code/basics.md#自然言語のフックは書き方で結果が変わる--21294-の修正) を参照**

### レビュー基準を変えたら、新旧の版で同じ差分を比べる

AI コードレビューの指示ファイル（`.github/copilot-instructions.md`・`CLAUDE.md`・`REVIEW.md` など）を変えるのも、Skill の変更と同じ「変更」です。ただし、**どの版の指示が読まれるかは製品によって違います**（Copilot code review は PR の head、Claude Code の Code Review は PR で編集された `CLAUDE.md` の base 版）。評価では、次の 2 点を守ります。

- **コードの差分を固定し、指示の版だけを変える。** 正常例（指摘が出てはいけない）と違反例（新しい規則で検出したい）を用意し、旧・新の基準で同じ差分をレビューさせる。
- **参照元の確認と品質の評価を分けて記録する。** 指摘がないことだけでは、指示を読まなかったのか、読んでも検出できなかったのかを区別できない。base / head の SHA、指示ファイルの内容、実行場所と設定を残す。

**→ 参照元の表、検証ケース、承認の設計は [AI コードレビューはどの指示を読むか](review-instructions.md) を参照**

### AI レビュアー自体の誤検知と見逃しを測る

AI レビュアーを導入・変更するときは、指摘の **precision**（誤検知の少なさ）と **recall**（見逃しの少なさ）を、重大度ごとに分けて測ります。GitHub の ReviewBench（2026-10-05、research preview）は、golden set だけを基準にする grounded と、golden にない指摘も LLM で判定する augmented の指標を出します。augmented recall は分母がレビュアーごとに変わるため、単独で順位付けに使いません。また、AI が実装した変更では、**テストの削除・弱化で検証が減っていないか**をレビューで確認します。

**→ 指標の定義、ReviewBench の限界、小さく試す手順、テスト変更のチェックリストは [AI 時代のコードレビュー](ai-code-review.md) を参照**

### Claude Code 組み込みの `plugin eval`

`claude plugin eval init` は Plugin の `evals/` に case と grader の草案を作り、`claude plugin eval .` が suite を実行します。各 case は既定で Plugin あり / なしをそれぞれ 3 回実行し、両者の score と差分 `Δ` を出します。「Claude 自体が解けただけ」を Plugin の効果と数えないための baseline です。

| grader | 確認すること |
|--------|-------------|
| `regex` | 最終応答、trace、生成ファイルの内容が pattern に一致するか |
| `tool_used` / `tool_order` | Skill や別の tool を呼んだか、順序を守ったか |
| `file_exists` | 指定した成果物を新規作成したか |
| `llm` / `baseline` | 決定論的に書けない品質を rubric または基準 transcript と比較できるか |

結果は JSON と HTML report に残り、threshold 未達を終了コード 1 として CI の gate にできます。ただしモデル呼び出しは利用枠または API 料金を消費し、LLM judge は結果が揺れます。まず `regex`、tool、file の grader を置き、必要な部分だけ LLM judge にします。

実行ごとに一時的な home / workspace / Claude Code 設定を使い、個人の `CLAUDE.md`、memory、他の Plugin や MCP server は読み込みません。Bash、Write、Edit、WebFetch などは `--allow-tools` で明示的に許可します。一方、対象 Plugin の hooks と、起動を許した実 MCP server は agent の sandbox 外で動き得るため、**eval の合格を安全性の証明にはできません**。

`claude plugin validate` は manifest や frontmatter の**構造検査**です。`plugin eval` は prompt から始まる**挙動と退行の検査**であり、置き換え関係ではありません。

## 6. 本番エージェントの品質を継続評価する

本番では、固定した少数のテストケースに合格するだけでなく、利用者の表現、データ、tool の応答、会話の長さが変わっても品質を保てるかを見ます。最初に次の単位を決めます。

| 評価単位 | 例 | 向いている採点 |
|---------|----|---------------|
| 応答 | 回答は正確で役に立ったか | rubric、参照回答との比較、人の確認 |
| tool call | 適切な tool と引数を選んだか | tool 名・引数の検証、実行結果との照合 |
| session / trajectory | 最終目的を達成し、妥当な経路を通ったか | goal completion、経路・routing の検証 |

評価のかけ方は、**on-demand / batch** と **online** に分けると選びやすくなります。前者は選んだ履歴や障害事例を再評価し、修正の確認やリリース判定に使います。後者は本番 interaction の一部または全部を継続的に採点し、時間経過による品質低下や特定パターンの失敗を検知します。

最小構成は、次の順序です。

1. 業務上の成功を goal completion として定義し、tool 選択・正確さ・応答品質などの補助指標を決める
2. 同意・個人情報・保存期間を確認し、評価へ渡せる trace / transcript の範囲を決める
3. 既知の失敗を on-demand で採点し、人の判定と evaluator のずれを確認する
4. 本番では対象を sampling して継続評価し、model・prompt・tool・route の版ごとに推移を見る
5. 閾値低下を自動停止へ直結させず、代表例を人が確認してから原因別にテストケースへ戻す

LLM-as-a-Judge の score は evaluator の model や prompt でも変わります。sampling した非同期評価は、評価対象外の interaction を保証せず、問題のある応答を利用者へ返す前に止める guardrail にもなりません。評価費用、機密情報、誤判定を含めて運用してください。

### コーディングエージェントはマージ後も測る

PR のテスト通過・マージ率だけでは、後から必要になる保守とレビューの負荷は見えません。[Kraishan のプレプリント（2026-09-12）](https://arxiv.org/html/2609.17598)は、2024-12-24〜2025-07-30の公開GitHubリポジトリ（100 stars超）で、5製品のエージェントPR 33,596件と、同じリポジトリ・期間から抽出した人間のPR 4,027件を観察しました。以下は研究の測定例であり、現行製品の性能順位ではありません。

| 指標 | 論文での定義と母数 | 自チームで確認すること |
|------|--------------------|------------------------|
| 90日以内のrevert | マージ後のcommit messageからrevertを検出。90日の完全な観測窓を持つマージ済みPR 26,283件を保守分析に使用。表の群別母数は別途示される | 明示的revertだけでなく、黙って書き直された変更も追う |
| 変更行あたりのchurn | PRで最も変更の多い**1ファイル**に対する90日以内の後続commit数 ÷ PRの変更行数 × 100。PR全体の再編集行数ではない | ファイル単位の後続変更と、変更理由・修正工数を分けて見る |
| security smell | Python / JavaScript / TypeScriptの追加行を正規表現で検査。静的解析の対象は8,933 PR・約135万行。少なくとも1件の検出があるPRの割合と、追加100行あたりの検出密度は別指標 | 検出後に人が脆弱性か判定する。smellは悪用可能性の証明ではない |
| 人間のレビュー数・変更要求 | botを除く人間のレビューとchange request。レビュー記録はエージェントPRのみで、群別の記録カバー率は5.4〜51.2% | PRあたりのレビュー件数だけでなく、初回待ち時間とレビューに費やした時間を見る |

たとえば論文のrevert表ではCodex群6.1%（17,756件）、人間群11.5%、Devin群14.5%（2,185件）ですが、**製品の因果効果ではありません**。エージェントの割当はランダムでなく、タスクの難易度・PRサイズ・リポジトリの選択が交絡します。Claude Code群は459 PRで変更行の中央値が495行、Codex群は21,799 PRで63行と、規模も異なります。対象言語は3つ、静的解析の対象は全PRの23.7%、revertはcommit message依存、churnは1ファイルの代理指標です。公開・人気リポジトリの2025年までの観察を、非公開コードや後のモデル版へ外挿しないでください。論文は非査読のプレプリントです。

実務では、同じ期間・同じリポジトリ・近いタスク種別とPRサイズで、マージ後のrevert、手直し工数、security finding、レビュー負荷を併記します。成功率だけでなく**維持にかかった時間**を見て、変更の導入判断へ戻します。

### PR のレビュー待ち時間を品質スコアと混同しない

上の「初回待ち時間」は、GitHub の Copilot usage metrics API から取れるようになりました。2026-09-25、enterprise / organization の repository 単位の `repos-1-day` report に `pull_request_review_times` が加わりました。

| 段階 | フィールド（median / p90、単位は分） | 長いときに疑うこと |
|------|-----------------------------------|------------------|
| ready for review → 初回 review | `median_minutes_ready_to_first_review` / `p90_minutes_ready_to_first_review` | 誰にも見られずに待っている |
| 初回 review → 最終 review | `median_minutes_first_to_final_review` / `p90_minutes_first_to_final_review` | reviewer と author の往復が多い |
| 最終 review → merge | `median_minutes_final_review_to_merge` / `p90_minutes_final_review_to_merge` | 承認済みのまま merge されていない |

集計には次の前提があります。

- **対象**: 人が開き、別の人が 1 人以上 review した PR。この release では `authored_by` / `reviewed_by` はどちらも human で、Copilot code review・その他の bot・author 自身の review は計時しない。人と Copilot code review の両方が review した PR は含まれる
- **件数の違い**: `pull_request_review_times[].total_merged` は、review なしで merge された PR も数える `pull_requests.total_merged` より通常少ない
- **欠測**: 2026-09-21 より前に ready for review になった PR は backfill されない。該当 PR がない日は 0 ではなく空配列 `[]`。review が 1 回だけの PR は、初回 → 最終の段階が 0 になる
- **帰属**: 所要時間は PR が merge された日に計上される
- **権限**: enterprise owner / billing manager、organization owner、`View Copilot Metrics` 権限を持つ custom role。Copilot usage metrics policy の有効化が必要

この指標は**レビュー工程の流れ**を示すもので、エージェントの出力品質を採点するものではありません。この release では**エージェントが開いた PR は対象外**なので、エージェント PR のレビュー負荷を直接測る指標でもありません。待ち時間が短くなっても、merge 後の revert や手直しが増えていれば品質は下がっています。前の小節の merge 後の指標と並べて読みます。

2026-10-23 には、同じ API に**ツール（client）ごとの集計** `totals_by_client` が加わりました（Copilot CLI・Claude Code・Codex・OpenCode・code review・cloud agent など）。返るのは**モデルの呼び出し数・session 数・token 数**で、prompt の数・task の数・成功した件数ではありません。client の分類も best-effort です。「どのツールで Copilot のモデルが使われたか」という採用の指標として読み、エージェントの品質の評価には使いません（[GitHub Copilot ガイド](../copilot/README.md#agentic-cli-の-customization-利用指標)、[AI 導入の効果をどう測るか](ai-adoption-metrics.md)）。

### 検査ツールが通ったことを、修正の正しさと混同しない

2026-10-15 に GA になった GitHub の [agentic autofix](../copilot/README.md#セキュリティ-alert-を直すエージェントとpr-の脆弱性検出--agentic-autofix-と-ai-scan) は、修正後に **CodeQL を再実行して alert が閉じることを確かめてから** draft PR を開きます。これはエージェント自身による検証ですが、確かめているのは「その検出 rule に当たらなくなった」ことだけです。

| エージェントの報告 | それが示すこと | 別に確かめること |
|------------------|--------------|----------------|
| CodeQL を再実行し alert が閉じた | 同じ query がその箇所を検出しなくなった | 機能を壊していないか（既存テスト）、入力検証を足したのか検出を回避しただけか、同じ種類の弱点が別の経路に残っていないか |
| テストが通った | 実行したテストが失敗しなかった | テストの削除・skip・assertion の弱化・期待値の書き換えが修正に含まれていないか |
| AI Scan の指摘がない | AI Scan が指摘を出さなかった | AI Scan は advisory で網羅を保証しない。merge 条件は required check で決める |

autofix の導入効果を測るときは、PR が開かれた数や alert が閉じた数ではなく、**review で差し戻した割合、merge 後の revert・手直し、同じ alert の再発**を記録します。上の「マージ後も測る」と同じ考え方です。

### AWS 固有の実装例 — Amazon Bedrock AgentCore Evaluations

> **提供元**: Official（AWS） ｜ **状態**: GA ｜ **確認日**: 2026-09-17

Amazon Bedrock AgentCore Evaluations は、2026-03-31 に GA となった AWS のサービスです。OpenTelemetry / OpenInference で取得した trace を共通形式へ変換し、組み込みまたは custom evaluator で採点します。AgentCore Runtime 内だけでなく、外部でホストしたエージェントも対象にできます。公式文書では、end-to-end の goal attainment、tool の正確さ、独自の品質指標を評価対象として挙げています。

Skill 向けには [Skill Selection Accuracy / Skill Instruction Following](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/skill-evaluators.html) が追加されました。Skill ごとの採点結果は読み込み元の tool call span に結びつきます。評価器が 0 件の結果を返した場合は「合格」とせず、Skill を呼ばなかったのか、trace から読み込みを認識できなかったのかを調べます。選択と手順遵守の意味、`SkillInvoked` との分担は [5 節](#skill-を選べたか手順を守れたかを別々に測る)を参照してください。

- **Online evaluation** — 監視する data source、evaluator、parameter を設定して本番 traffic を継続評価する
- **On-demand evaluation** — 指定した span / trace だけを採点し、報告された問題や修正後の挙動を調べる
- **組み込み / custom evaluator** — helpfulness などの組み込み evaluator と、業務固有の evaluator を使い分ける

AWS の本番監視例では、AgentCore Evaluations による品質評価と AWS DevOps Agent によるインフラ調査を 2 層として組み合わせています。これは AWS サービスを使った構成例であり、すべてのエージェント基盤が同じ機能や統合を持つという意味ではありません。他の基盤へ適用するときは、同じ製品名ではなく「品質」と「インフラを別の問いとして測る」という区分だけを持ち込みます。

### Copilot code review の addressed rate

**提供元: Official / 状態: GA（提供済み、Preview 表記なし）**。[2026-11-05 の発表](https://github.blog/changelog/2026-11-05-usage-metrics-api-adds-code-review-details-and-addressed-rate/)を 2026-11-07 に確認しました。enterprise / organization の `repos-1-day` の `copilot_code_review` が対象です。API の実データ検証は未実施です。

| 指標・集計条件 | 読み方 |
|---|---|
| `total_comments_addressed / total_comments_evaluated` | 分母が正のとき addressed rate を算出する。0 件なら算出不可とする。suggestion 適用だけでなく、Copilot への修正依頼、手編集、後続 PR で直すとの返信も addressed に含む。修正完了・不具合解消率ではない。 |
| severity / review tier / comment type / customization 別 | instructions / Skills / MCP / none を比較できる。課題・repository・review tier の差を揃えずに因果効果とは言えない。 |
| merge 日に計上 | コメント投稿日と比較しない。bot 作成 PR のコメントは通常評価されないが、人の change request がなかった merged PR の指標には bot PR も含まれる。 |
| 無活動と欠損 | 対象 report の無活動日は count 0 / empty array。未提供・欠損の値を0へ変換しない。過去期間との field 差を確認する。 |

[telemetry gap の発表](https://github.blog/changelog/2026-11-05-usage-metrics-api-flags-telemetry-and-version-gaps/)に従い、利用指標との比較では missing telemetry / minimum version を併記します。欠損の多い期間を低利用・低効果と解釈せず、条件を揃えて比較してください。API・閲覧条件と field の範囲は [Copilot ガイド](../copilot/README.md)を参照してください。

## 7. 評価から改善・検証・昇格へつなぐ

評価scoreを表示して終わらせず、次の変更へ戻すには、工程を分けます。この流れは特定ベンダーに依存しません。

| 工程 | 問い | 成果物 | 人が止める地点 |
|------|------|--------|----------------|
| **Observe** | どこで失敗しているか | production trace、利用者報告、既知の失敗case | 同意・個人情報・保存期間を確認し、利用できるtraceだけを選ぶ |
| **Evaluate** | 何を改善目標にするか | evaluator、baseline score、失敗cluster | evaluatorが業務上の成功を表しているか確認する |
| **Recommend** | prompt / tool descriptionの何を変えるか | 理由つきの変更案と候補configuration | AI生成案をreviewし、直接本番へ反映しない |
| **Validate** | 既知caseを直し、別caseを壊していないか | offline batch evaluation、regression結果 | baselineより悪い指標がないか、代表例を読む |
| **Experiment** | 実trafficでも改善するか | control / treatment、effect、信頼区間・有意性 | traffic、期間、停止条件、rollback条件を承認する |
| **Promote / Roll back** | 本番標準にするか | versioned configuration、変更記録、rollback先 | 人が昇格を決め、旧versionを戻せる状態にする |

**最適化するのはevaluatorが報酬として表現したものです。** 誤ったevaluator、偏ったtrace、狭すぎるtest setを与えると、その誤りを上手に最適化します。goal completionだけでなく、安全性、tool誤用、応答品質、cost / latency等の非退行条件も見て、scoreと具体的なsessionを一緒に確認します。

### AWS 固有の実装例 — AgentCore Optimization

> **提供元**: Official（AWS） ｜ **状態**: Recommendations / batch evaluations / A/B tests はGA、failure / intent / trajectory insightsはPreview ｜ **確認日**: 2026-09-18

[AgentCore Optimization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/optimization.html) は、上の改善ループをAWS上で実装する例です。

| 機能 | 役割 | 状態 |
|------|------|------|
| Recommendations | traceとtarget evaluatorから、system promptまたはtool descriptionの改善案を生成する | GA |
| Configuration bundles | system prompt、model ID、tool descriptionをversioned immutable snapshotとして保存する | `—`（公式発表は単独の状態を明記していない） |
| Batch evaluation | 定義済みdatasetと複数evaluatorで候補をoffline検証する | GA |
| A/B testing | AgentCore Gatewayでlive trafficを2 variantへ分け、online evaluationと統計的有意性で比較する | GA |
| Failure / intent / trajectory insights | 多数sessionの失敗、利用者intent、実行経路をcluster化する | Preview |

Recommendationは、現在のconfigurationとtraceに加えて、**何を良くしたいかを表すtarget evaluator**を入力にします。出力はLLMが生成した候補であり、AWS公式ドキュメントも適用前のreviewとtestを求めています。Configuration bundleへ書き込む場合も新しいversionとして保持し、元のversionを上書きしません。

A/B testは、offline batch evaluationの次に行うlive validationです。session IDごとに割り当てを固定し、同じsessionが途中でvariantをまたがないようにします。平均scoreだけで昇格せず、必要なsample、統計的有意性、guardrail metric、最大期間、早期停止とrollbackを先に決めます。

AWS外へこの考え方を持ち込む場合は、製品名ではなく、**trace → evaluator → versioned candidate → offline regression → live experiment → human promotion**という成果物とgateを再現してください。

## 8. 人が見る範囲

自動採点で代替できるのは「決められた基準に対して合っているか」までです。**基準そのものが正しいか**、**スタイルや業務判断が妥当か**は、自動採点の外に残ります。[生成AIを業務で安全に使う「出力を受け取った後に確認すること」](../business/safety.md#出力を受け取った後に確認すること)が挙げる数値・固有名詞・事実・抜け漏れ・体裁の確認は、Skill の出力と本番エージェントの応答についても同じように人の目が必要です。evals は「毎回人が全部読む」手間を減らす仕組みであって、その確認をゼロにする仕組みではありません。

---

## 関連ドキュメント

- [AI 導入の効果をどう測るか](ai-adoption-metrics.md) — Skill の品質ではなく、導入の効果を採用・活動・成果の 3 層で測る
- [Skill / Plugin のセキュリティ](skill-security.md) — **導入前**に入れてよいかを判断する軸（このページは**導入後**）
- [AI エージェントの実行基盤（ハーネス）](harness.md) — 「ハーネス」という同じ語が指す、動かす側の仕組み
- [skills.sh ガイド](skills-sh.md) — Skill を増やしすぎない選び方
- [Codex スキルカタログ](../codex/catalog.md) — `description` の書き方の具体例
- [生成AIを業務で安全に使う](../business/safety.md) — 出力を受け取った後に人が確認する項目
- [AI コードレビューはどの指示を読むか](review-instructions.md) — レビュー基準の新旧比較と、指示ファイルの参照元（head / base）
- [AI 時代のコードレビュー](ai-code-review.md) — テストの判定基準を実装の変更から守る方法と、AI レビュアーの precision・recall の測り方
- [エージェントが作業を断る・別のモデルに替わるとき](agent-refusals.md) — 評価の結果に別のモデルの出力が混ざっていないかの確かめ方
- [長時間タスクの信頼性設計](agent-reliability.md) — 「性能を測る」評価とは別軸の、「実行中の故障にどう耐えるか」という設計

## 参考リンク

- [Not All Agents Are Equal](https://arxiv.org/html/2609.17598) — エージェントPRのマージ後90日・レビュー負荷の観察研究（Kraishan、2026-09-12、プレプリント）
- [Usage metrics API adds pull request review stages](https://github.blog/changelog/2026-09-25-usage-metrics-api-adds-pull-request-review-stages/) — `pull_request_review_times` の段階・対象・欠測・権限（GitHub 公式・2026-09-25）
- [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills) — 8 段階の評価手順（OpenAI 公式）
- [Evaluating Skills](https://www.langchain.com/blog/evaluating-skills) — Robert Xu、2026-03-05（LangChain 公式）
- [adewale/skill-eval-harness](https://github.com/adewale/skill-eval-harness) — 決定論的な採点を行う比較用ハーネス（Community・MIT）
- [Test plugins with evals](https://code.claude.com/docs/en/plugin-evals) — suite、baseline、grader、JSON / HTML report、分離と CI（Anthropic 公式）
- [Claude Code v2.1.269](https://github.com/anthropics/claude-code/releases/tag/v2.1.269) — `claude plugin eval` の追加（Anthropic 公式・2026-09-11）
- [Prompt Audit（`anthropics/skills` の `prompt-audit.md`）](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) — 古いモデル向けの指示を見つける手順、報告と提案 diff、残すべき記述（Anthropic 公式）
- [Claude Code v2.1.283](https://github.com/anthropics/claude-code/releases/tag/v2.1.283) — `/doctor prompt-audit` の追加（Anthropic 公式・2026-09-25）
- [Claude Code commands](https://code.claude.com/docs/en/commands) — `/claude-api prompt-audit`（2.1.221 以降）と `/doctor`（Anthropic 公式）
- [SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks](https://arxiv.org/abs/2602.12670) — arXiv:2602.12670、2026-02-13 投稿
- [Evaluate agent performance with Amazon Bedrock AgentCore Evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html) — 対象、telemetry、評価方式（AWS 公式）
- [Amazon Bedrock AgentCore Evaluations is now generally available](https://aws.amazon.com/about-aws/whats-new/2026/03/agentcore-evaluations-generally-available/) — 2026-03-31 の GA 発表（AWS 公式）
- [How AgentCore Evaluations works](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/how-it-works-evaluations.html) — goal attainment、tool の正確さ、AgentCore 外のエージェント対応（AWS 公式）
- [Online evaluation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/online-evaluations.html) / [On-demand evaluation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/on-demand-evaluations.html) — 継続評価と指定 trace の評価（AWS 公式）
- [Monitoring production agent lifecycle with AWS DevOps Agent and AgentCore Evaluations](https://aws.amazon.com/blogs/machine-learning/monitoring-production-agent-lifecycle-with-aws-devops-agent-and-agentcore-evaluations/) — 品質評価とインフラ監視を分けた AWS 構成例（AWS 公式、2026-09-11）
- [AgentCore optimization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/optimization.html) — recommendation、configuration bundle、A/B testからなる改善ループ（AWS公式）
- [Recommendations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/optimization-recommendations.html) — trace source、target evaluator、system prompt / tool descriptionの候補生成（AWS公式）
- [A/B testing](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/ab-testing.html) — offline評価後のlive traffic検証、sticky assignment、統計的有意性（AWS公式）
- [AgentCore optimization GA announcement](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-new-optimization-capabilities/) — GAとPreviewの機能境界（AWS公式・2026-06-17）
- [Optimizing agent system prompts with AgentCore](https://aws.amazon.com/blogs/machine-learning/optimizing-agent-system-prompts-with-amazon-bedrock-agentcore/) — system prompt最適化の実装例（AWS公式・2026-09-16）
- [Evaluate skill-equipped agents with Strands Evals and Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/evaluate-skill-equipped-agents-with-strands-evals-and-amazon-bedrock-agentcore/) — Skillの選択・手順遵守・未起動を分ける実装例（AWS公式・2026-09-22）
- [Skill evaluators](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/skill-evaluators.html) — 採点単位、traceからの検出、結果なしの条件（AWS公式）
