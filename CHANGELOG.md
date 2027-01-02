# 更新履歴

本ガイドの主な更新を時系列で記録します。upstream の新規スキル検出への対応と、ガイド本体の構成変更・解説追加をここにまとめます。

2027-01
-------

- **2027-01-02** [デスクトップアプリが手元のデータを送っていたとき](docs/dev-methods/desktop-app-data-sent.md)を追加。
  - Codex のデスクトップアプリが、分析をオフにしても未コミットの差分を送っていた件と、Claude がチャットのタイトルなどを Sift に送っていた件について、対象の使い方と期間、送られたもの、提供元の説明と確かめられないこと、片づけの手順を整理した。
  - Codex のスナップショットと未コミットのファイルから、対象になりえたファイル名を一覧にする PowerShell のスクリプトを載せた。2027-01-02 に、手で作った見本を使って PowerShell 7 と Windows PowerShell 5.1 で動作を確かめた。通信の中身は検証していない。
  - OpenAI の担当者の説明は X の原文を開けず、Hacker News に転載された文面で確かめた。Hacker News の受け止めはコミュニティの見方として区別した。
  - [Codex ガイド](docs/codex/README.md#関連ドキュメント)・[Claude Code ガイド](docs/claude-code/README.md)・[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#関連ドキュメント)・[生成AIを業務で安全に使う](docs/business/safety.md#関連ドキュメント)から誘導した。

- **2027-01-02** [MCP Inspector v1 のサポート終了と v2 への移行](docs/dev-methods/mcp-inspector-v2.md)を追加。v2.22.0 に合わせて、Node.js 要件と MCP ツール・Skills の検証手順を更新した（[#382](https://github.com/ougotti/awesome-copilot-jp/issues/382)）。

2026-12
-------

- **2026-12-30** [Kiro Crew 0.17 への移行時に、無人実行の権限を見直す](docs/dev-methods/kiro-crew-upgrade.md)を追加。認証・拒否ルール・承認・無人実行の変更と安全な段階移行を整理した。（[#377](https://github.com/ougotti/awesome-copilot-jp/issues/377)）

- **2026-12-30** [GitHub Apps の Workload Federation — CI・AIエージェントの長期鍵を減らす](docs/dev-methods/workload-federation-ci.md)を追加。12-18 の Public Preview、信頼条件・短期トークン・他クラウドとの認証境界を整理した。（[#378](https://github.com/ougotti/awesome-copilot-jp/issues/378)）

- **2026-12-30** [会話ログを肥大化させない定期 AI タスク](docs/dev-methods/agent-cli-scheduled-tasks.md)を追加。Codex・Claude Code の非永続実行、終了判定・最小監査・異常通知と合成試験 20 ケースを整理した。（[#379](https://github.com/ougotti/awesome-copilot-jp/issues/379)）

- **2026-12-30** [upstream 更新通知 #374](https://github.com/ougotti/awesome-copilot-jp/issues/374) に対応。Swift/SwiftUI/SwiftData の全 Swift ファイル対象規約と iOS Swift Master エージェントを各 1 件追記し、カタログ・監視記録の件数を更新した（Instructions 197、Agents 226）。

- **2026-12-30** [入れた Skill が悪意のあるものだったとき](docs/dev-methods/malicious-skill-response.md)を追加。
  - 2026-12-21 に JFrog が公表した skills.sh の大量登録について、経過、OS による違い、入手元の記録（`.skill-lock.json`・`skills-lock.json`）と JFrog の一覧の照合、一致したときの端末・資格情報・リポジトリの片づけを整理した。macOS・Linux の扱いは、Vercel の告知と JFrog の後の更新に差があることを載せた。
  - 照合と目印探しを行う PowerShell のスクリプトを載せた。2026-12-30 に手で作った無害な見本を使い、PowerShell 7 と Windows PowerShell 5.1 で動作を確かめた。悪意のある Skill は入手も実行もしていない。
  - 人気順・監査の印・スター・README のバッジが単独では根拠にならないこと、`npx skills` の検査と `git.minimumAge` が効かない場面、チームで先に決めることを本記事の提案として分けた。Hacker News の受け止めはコミュニティの見方として区別した。
  - [skills.sh ガイド](docs/dev-methods/skills-sh.md)に注意を足し、commit の固定の説明を現在の CLI に合わせた。[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#関連ドキュメント)からも誘導した。JFrog・Vercel・Claude Code の資料は 2026-12-30 に確認した。

- **2026-12-30** [今すぐ知りたい、AI駆動開発](docs/dev-methods/ai-driven-development.md)を追加。
  - 申請画面の改善を例に、AIに任せる作業と人が決める合格条件を解説した。プログラミングが初めての人もチャットで依頼と合格条件を書く練習ができる。
  - READMEの「30 秒で選ぶ」と「ツール横断の開発手法」、関連記事3本から入門記事にリンクし、記事末尾に「次に読む記事」を追加した。

- **2026-12-27** [使っているモデルが廃止されるとき](docs/dev-methods/model-retirement.md#12-14-と-12-18-の-copilot-の廃止)を更新し、Copilot の 12-14 と 12-18 のモデル廃止を実施済みに直した。
  - Kimi K3 の廃止日が 12-14 から 12-18 に変わったことと、代替が Kimi K3.1 Pro になったことを反映した。MAI-Code-1.1-Flash の代替（MAI Code 2 Flash）と、残るもの（Haiku 4.5 は個人の年額プラン、MAI-Code-1.1-Flash は local model）も載せた。
  - 代替のうち Claude Fable 5.2 と Kimi K3.1 Pro は、Business / Enterprise では最初は無効と GitHub Docs にあることを加えた。モデル名を探す検索式は、代替の Kimi K3.1 Pro を拾わないように直した。
  - [Copilot ガイドの関連ドキュメント](docs/copilot/README.md#関連ドキュメント)の説明も合わせた。GitHub Changelog と GitHub Docs は 2026-12-27 に確認した。実機・管理画面での検証は行っていない。

- **2026-12-26** [12月19日〜26日の最新動向](docs/dev-methods/agent-updates-2026-12-26.md)を追加。Codex CLI 0.180.0 の承認レビュー担当と MCP Tasks、Claude Code のコネクタへのファイル送信条件、JetBrains の Copilot Automations の cron・停止と承認支援を整理した（[#370](https://github.com/ougotti/awesome-copilot-jp/issues/370)）。

- **2026-12-24** [エージェントが作業を断る・別のモデルに替わるとき](docs/dev-methods/agent-refusals.md)を追加。
  - 2026-12-21 公開の Claude Opus 5.6・Sonnet 5.6 で広がった安全の自動判定を中心に、止まり方の種類、止められる分野と巻き込まれやすい仕事、Claude Code の切り替えの動きと `switchModelsOnFlag`、API で直すところ、Codex・GitHub Copilot の扱い、申請制度（Cyber Verification Program・Life Sciences Verification Program・Daybreak）を整理した。
  - 思考の書き出しを求める指示を探すコマンドと、CI の記録から拒否と切り替えを見つける PowerShell のスクリプトを載せた。どちらも 2026-12-24 に手で作った見本で動作を確かめた。実際の拒否は起こしていない。
  - 「わざと手を抜いている」という訴えについて、独立した予備調査、Anthropic の説明、公表されている能力の制限を分けて載せた。Hacker News の受け止めはコミュニティの見方として区別した。
  - [使っているモデルが廃止されるとき](docs/dev-methods/model-retirement.md#関連ドキュメント)・[Skill / エージェントの評価](docs/dev-methods/evals.md#関連ドキュメント)・[長時間タスクの信頼性設計](docs/dev-methods/agent-reliability.md#関連ドキュメント)・[Claude Code ガイド](docs/claude-code/README.md)から誘導した。各社の公式資料は 2026-12-24 に確認した。

- **2026-12-24** [デジタル庁「AI駆動開発実践ガイドブック」の読み方](docs/dev-methods/digital-agency-guidebook-reading.md)を追加。
  - 96 ページの原本（DS-930、第 1.0 版）について、先に読む 10 ページ、立場ごとの順路（紙面のページ番号つき）、文の重さの読み分け（根拠の文書がある事項・言い切り・推奨と例・設定例の数値）を整理した。意味の違う「承認」4 種類と「記録」3 種類、「生成物」と「成果物」の違いも載せた。
  - 選び方と順路、政府の言葉を民間で読み替える表、AI に質問しながら読むときの依頼文、読んだ結果を 1 枚に残す様式は、本記事の提案として分けた。依頼文の効果は検証していない。
  - 引用したページ番号は、原本から取り出した文字と照合した。その作業で表の対応が崩れることが分かったため、AI に表を読ませるときの注意として載せた。
  - [自分のチームで使う](docs/dev-methods/digital-agency-ai-dev-guidebook.md)から誘導した。原本は 2026-12-24 に確認した。

- **2026-12-24** [デジタル庁「AI駆動開発実践ガイドブック」を自分のチームで使う](docs/dev-methods/digital-agency-ai-dev-guidebook.md)を訂正し、足りない話題を加えた。
  - **訂正**: ネイティブの Windows でサンドボックスが使えないことを本記事の見立てとしていたが、原本（2.3.2）に書かれている説明だったため直し、原本が挙げる代わりの方法（WSL2・開発コンテナ・権限ルールとフック）を載せた。「全件の精読は前提にしない」が確認を省く意味ではないことも補った。
  - auto モードを認めるかの決め方、AI が正しく読める文書の条件（Word・Excel・PowerPoint 別の直すところと点検の依頼文）、必要になったら読む部分（事故の初動、MCP サーバーの承認、費用の見積もり）を加えた。設定例の注意点には、`git push` の一律の拒否と、`rm` が「確認」に入っていることを足した。
  - フックの例は 2026-12-24 に試す文字列を増やし、`prod-db.example.jp`・`db-prod`・`--context my-prod` を止めずに通すことを確かめて載せた。原本と Claude Code の公式ドキュメント（権限モード）は 2026-12-24 に確認した。auto モードの動作は実機で検証していない。

- **2026-12-23** [デジタル庁「AI駆動開発実践ガイドブック」を自分のチームで使う](docs/dev-methods/digital-agency-ai-dev-guidebook.md)を追加。
  - 2026-12-17 に初版が公開された DS-930 について、文書の位置づけと、政府の案件以外でも使える論点（AI に渡す情報と読める範囲、人が確かめる事項、止める条件、確定したテストを AI に変えさせない進め方、委託契約で合意する項目、記録の単位）を整理した。
  - Claude Code の設定例を写す前に確かめる点を本記事の見立てとして分けた。フックの例は 2026-12-23 に Git Bash で単体で動かし、`jq` がない環境ではコマンドを止めずに通すことを確かめて載せた。ほかの設定は実機で検証していない。
  - [AI 時代のコードレビュー](docs/dev-methods/ai-code-review.md#関連ドキュメント)・[エージェントが働きやすいリポジトリ](docs/dev-methods/agent-ready-repo.md#関連ドキュメント)から誘導した。原本は 2026-12-23 に確認した。

- **2026-12-23** [Claude の組織プランで既定がオンに変わるとき](docs/claude-code/default-changes-2027-01.md)を追加。
  - 2027 年 1 月に既定がオンへ変わる Claude Motion（1-06）・Web 検索（1-15）・サインインコードの検索（1-19）・MCP サーバーの Skill（1-21）について、対象のプラン、除外される組織、オフのまま残す操作を整理した。画面がオフでも未設定なら切り替わること、サインインコードの操作の期限が 1-18 より前であること、MCP サーバーの Skill は 2 か所の設定が要ることを載せた。
  - 機能ごとの判断のしかた、決めた内容の残し方、既定の変更の告知から読み取る 5 点を本記事の提案として分けた。対応しないと動かなくなる変更（1-05 以降の通信先のパス、2027-02-16 の auto mode）も別の表にした。
  - [MCP サーバーの Skill を使う](docs/dev-methods/use-mcp-skills.md)・[統制ポリシーを公開する前に確かめること](docs/dev-methods/agent-policy-rollout.md#関連ドキュメント)・[Claude Code ガイド](docs/claude-code/README.md)から誘導した。Anthropic の公式資料は 2026-12-23 に確認した。管理画面と実機での検証は行っていない。

- **2026-12-22** [mattpocock/skills](docs/dev-methods/mattpocock-skills.md#最近の動き)に「最近の動き」の節を追加した。
  - v1.3.0〜v1.3.2（2026-10）と、その後の未リリースの変更を整理した。用語集の `CONTEXT.md` から `GLOSSARY.md` への改名、Skill の呼び出し方の統一、サブエージェントの始め方、`code-review` と `implement` の直し、`setup-pre-commit` の削除、試験中の Skill を載せた。
  - Claude Code の公式マーケットプレイスが指すのは 2026-10-09 のコミットで、v1.3.2 の一部と以後の変更がまだ入らないことを、導入方法ごとの違いとして載せた。`/code-review` の名前の重なりと、サブエージェントが増え続ける既知の問題も載せた。
  - 残っていた `CONTEXT.md` の記述を直し、GitHub Copilot のプラグインと、コミットを固定する導入手順を追加した。更新するときに確かめることは本記事の提案、Hacker News の議論は「コミュニティの見方」として分けた。upstream は 2026-12-22 に確認した。実機での検証は行っていない。

- **2026-12-22** [superpowers](docs/dev-methods/superpowers.md#最近の動き)に「最近の動き」の節を追加した。
  - v6.4.1〜v7.1.0（2026-09-19〜12-12）のリリースノートから、brainstorming の作り直し（v7.0.0）と質問を減らす 3 回の調整、v7.1.0 の小さな修正の近道、計画に決めたことだけを書く形（v6.4.2）、`executing-plans` の Native 実行、main への無断コミットと未コミットのファイルの削除を防ぐ変更を整理した。Claude Code の圧縮でスキルが 20,000 文字で切れる件、Windows のフックの修正、agent 製の PR の受け付け方針も載せた。
  - 古くなっていた説明を直した。ワークフローの順序（worktree の準備は計画の承認後）、brainstorming・writing-plans・executing-plans・requesting-code-review・finishing-a-development-branch・test-driven-development の説明、対応ツール、Qwen Code の導入手順。
  - 更新するときに確かめることを本記事の提案として分け、Hacker News の議論は「コミュニティの見方」として分けた。リリースノートと README は 2026-12-22 に確認した。実機での検証は行っていない。

- **2026-12-21** [サブエージェントがさらにサブエージェントを起動するとき](docs/dev-methods/nested-subagents.md)を追加。
  - Claude Code（既定で main の下に 3 層）と OpenCode v2.6.0（2026-12-17、既定で 2 層）の入れ子の委任について、深さの設定、子を起動できる役の絞り方、tool・権限のモード・MCP・モデルの引き継ぎ、止め方を整理した。Codex のサブエージェントが親の sandbox と承認を受け継ぐこと、Copilot CLI のサブエージェントが既定でリポジトリの custom instructions を読まないことも載せた。
  - 入れ子で起きやすいこと（費用の掛け算、依頼の意図の薄まり、権限の広がり）と、使う前に決めることを本記事の提案として分けた。OpenCode の changelog とドキュメントの食い違いは未解決のまま記載した。Hacker News の議論は「コミュニティの見方」として分けた。
  - [マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md#8-通信コンテキストコスト権限停止条件)から誘導した。各ツールの公式資料は 2026-12-21 に確認した。実機での検証は行っていない。

- **2026-12-21** [Jules が終わるとき](docs/dev-methods/jules-migration.md)を追加。
  - 2026-10-29 の告知を受けて、11-11 からの読み取り専用と 12-31 の終了、Jules Tools での書き出しの中身、書き出した環境変数と patch の扱い、Jules を呼んでいる script や CI の探し方、GitHub App の外し方を整理した。
  - Antigravity の移行ページの対応表と、引き継がれない機能（issue の label による起動・PR のコメントへの返信・CI Fixer など）、Remote Agents の permission の既定が確認なしで進む設定であることを載せた。Antigravity・Copilot・Codex Cloud・Claude Code のクラウドの session を、始め方・動く場所・人が確かめる時点で比べた。Hacker News の議論は「コミュニティの見方」として分けた。
  - [コーディングエージェントの選び方](docs/dev-methods/coding-agents.md#対話しながら回すか投げて-pr-をレビューするか)の Jules の説明を終了に合わせて直し、[エージェントの周辺ツールが終わるとき](docs/dev-methods/tool-exit-plan.md#関連ドキュメント)から誘導した。各社の公式資料は 2026-12-21 に確認した。実機での書き出しと移行は行っていない。

- **2026-12-20** upstream の更新通知 2 件に対応した。
  - [Agents 一覧](docs/copilot/agents.md)から `sap-integration-suite-copilot` を外し、225 件にした。2026-12-07 に、作者が管理する外部の Plugin（rameshvaranganti/sap-integration-suite-copilot）へ移ったための削除で、移行先を点検の注記に載せた（[#355](https://github.com/ougotti/awesome-copilot-jp/issues/355)）。
  - [Codex カタログ](docs/codex/catalog.md#api-key-向けのカタログに加わった-plugin2026-12)に、`openai/plugins` の API key 向けカタログ（`api_marketplace.json`）に加わった `daybreak-red-team`・`sofa` と、通知の後に加わった `defense-factory` を、必要なアカウントと導入前に確かめることとともに追加した（[#356](https://github.com/ougotti/awesome-copilot-jp/issues/356)）。
  - `scripts/known-files.json` を upstream の現状に合わせた。各 Plugin の `plugin.json`・README・Skill は 2026-12-20 に確認した。実機での導入は行っていない。

- **2026-12-19** [12月12日〜12月19日の最新動向](docs/dev-methods/agent-updates-2026-12-19.md)を追加。Agent Plugins 1.1 と Copilot CLI の可搬フック、Claude Code の MCP Skills 正式提供、Copilot Cloud の dotfiles、Codex CLI 0.178.0 の JSONL 出力を掲載。[プラグインの可搬性](docs/dev-methods/plugin-portability.md)と[MCP Skills の利用手順](docs/dev-methods/use-mcp-skills.md)も更新した（[#360](https://github.com/ougotti/awesome-copilot-jp/issues/360)）。

- **2026-12-16** [Copilot の利用指標の数え方が変わるとき](docs/copilot/metrics-definition-changes.md)を追加。
  - 2026-12-11 の変更ログを受けて、12-10 の分から code review が cloud agent の利用として数えられなくなったこと、code review の `session_count` が 1 回のレビューを 1 と数えるようになったこと、過去の日は直されず 28 日の集計がしばらく混ざること、請求には影響しないことを整理した。
  - 2027 年 1 月の AI adoption phases の変更（`ai_adoption_phase.version` が `v2`、「Agent first」が指す段階が入れ替わる）と、報告・比較の区切りの扱い方、1 日の report の保存のしかたを本記事の提案として載せた。
  - [PR 指標の読み方](docs/copilot/pr-metrics.md#数字の読み違いを防ぐ)・[AI 導入の効果をどう測るか](docs/dev-methods/ai-adoption-metrics.md#関連ドキュメント)から誘導した。GitHub の公式資料は 2026-12-16 に確認した。実機・API・管理画面での検証は行っていない。

- **2026-12-14** [AI駆動開発のフレームワークとスキル集の選び方](docs/dev-methods/ai-development-workflows.md)を追加。pstackとgstackの試し方を紹介し、経費一覧のCSV出力を例に9つの手法で何を決め、どう検証するかを比較した（[#357](https://github.com/ougotti/awesome-copilot-jp/issues/357)）。

- **2026-12-13** [AI-DLC の成果物を要件からテストまで追う](docs/dev-methods/aidlc-artifacts.md)を追加。公式の成果物の所在と生成条件を整理し、経費精算の要件を設計・実装・テストと照合するレビュー例を載せる。

- **2026-12-13** [AI-DLC で既存システムを改修する](docs/dev-methods/aidlc-brownfield.md)を追加。古い設計書と現行コードの差を調べ、仕様を業務担当者に確認してから変更範囲と回帰テストを決める例を掲載した。

- **2026-12-13** [AI-DLC 2.12 で複数チーム・複数リポジトリの開発を進める](docs/dev-methods/aidlc-teams.md)を追加。経費精算の例で、Unitの依存関係、計画共有、引き受け、統合テスト、2.11系からの移行条件を説明した。

- **2026-12-12** [使っているモデルが廃止されるとき](docs/dev-methods/model-retirement.md)を更新。12-11 に shutdown 日を過ぎた OpenAI API の 6 モデルと公式の移行先を表にし、12-14・12-18 の Copilot の廃止は予定のまま変更がないこと、Kimi K3 の代替が未発表のままであることを 2026-12-12 に確認して反映した。

- **2026-12-12** [12月5日〜12月12日の最新動向](docs/dev-methods/agent-updates-2026-12-12.md)を追加。Codex CLI の Cloud 実行と Plugin フック、Claude Code の組織設定の適用、VS Code の Agents window での複数ルートを掲載した（[#344](https://github.com/ougotti/awesome-copilot-jp/issues/344)）。

- **2026-12-11** [Copilot CLI のツール呼び出しと PR 調査](docs/copilot/programmatic-tool-calling.md)を追加。12月10日公開の Preview を題材に、10件の PR の CI 判定、所要時間、モデル呼び出し回数を比較する手順を掲載。

- **2026-12-10** [Instructions 一覧](docs/copilot/instructions.md#法務レビューが必要になり得る変更の確認)に法務レビューの候補を検出する指示を追加し、追跡リストと掲載件数を196件に更新した（[#340](https://github.com/ougotti/awesome-copilot-jp/issues/340)）。

- **2026-12-09** [使っているモデルが廃止されるとき](docs/dev-methods/model-retirement.md)を追加。
  - OpenAI API の 12-11 の shutdown、Copilot の 12-14（6 モデル）と 12-18（MAI-Code-1.1-Flash）の廃止、11-30 の Claude Opus 4.8 (fast) の同日廃止を一覧にした。
  - Anthropic（60 日前）・OpenAI（GA は 6 か月前）・Copilot（12 月の例は約 1 か月前）の告知期間の違い、custom agent の `model:`・Claude Code と Codex の設定・CI に書いたモデル名の探し方、版の固定と alias の使い分け、代替モデルで確かめることを整理した。OpenAI と SpaceX の Grok Build（旧 Cursor）をめぐる提供契約の経緯にも触れた。
  - [Copilot ガイドのモデルの廃止](docs/copilot/README.md#関連ドキュメント)・[エージェントの費用管理](docs/dev-methods/agent-costs.md#関連ドキュメント)から誘導した。各社の公式資料は 2026-12-09 に確認した。実機・管理画面での検証は行っていない。

- **2026-12-06** Copilot の実践ガイドを4本追加。[PR 指標の読み方](docs/copilot/pr-metrics.md)、[CLI でのモデル比較](docs/copilot/blind-evaluation.md)、[依存関係の検査](docs/copilot/dependency-scans.md)、[SDK のサーバー間認証](docs/copilot/sdk-server-auth.md)。 12月3日・4日の公式発表を基に、10月の SDK 認証の Preview 表記に GA への案内を追記。

- **2026-12-05** [11月28日〜12月5日の最新動向](docs/dev-methods/agent-updates-2026-12-05.md)を追加。Claude Code の組織フック・MCP コネクタと Plugin、Codex CLI の非対話承認と署名検証、Copilot for JetBrains の定期実行と MCP の対応条件を掲載した（[#337](https://github.com/ougotti/awesome-copilot-jp/issues/337)）。

- **2026-12-03** [エージェントの統制ポリシーを公開する前に確かめること](docs/dev-methods/agent-policy-rollout.md)を追加。Kiro Enterprise Management / Kiro Governance Language（2026-11-30 GA）を例に、強制する場所（サービス・クライアント・sandbox・Crew）、統制しない項目に規則を足すと全員が既定で拒否になる点、5 分ごとの同期、変更者の記録、Copilot・Claude Code の managed settings との違いを整理した。[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md)と[ハーネス](docs/dev-methods/harness.md)から誘導した。

- **2026-12-03** [12月1日・2日のCLI更新](docs/dev-methods/agent-updates-2026-12-03.md)を追加。Copilot CLI 1.0.118 / 1.0.119、Claude Code 2.1.334、Codex CLI 0.173.0 の正式リリースを日本時間の公開日で整理した。

- **2026-12-02** [Claude Managed Agents をどこで動かすか](docs/dev-methods/managed-agents-hosting.md)を追加。
  - 2026-12-01 の Amazon Bedrock 版（AWS 運営・preview）と 2026-11-12 の self-hosted 版（private beta）を受けて、Claude API・Claude Platform on AWS を含む 4 つの置き場所の運営・請求・session の記録の置き場所・ZDR・認証・監査を比較した。
  - Bedrock 版と self-hosted 版で使えない機能、preview 中は顧客の監査権がないこと、履歴は移せないことを、選ぶ前に決めることとして整理した。Hacker News の関連する議論は「コミュニティの見方」として分けた。
  - [ハーネス](docs/dev-methods/harness.md#関連ドキュメント)・[ID・認可](docs/dev-methods/agent-identity.md#関連ドキュメント)から誘導した。Anthropic と AWS の公式資料は 2026-12-02 に確認した。実機・管理画面・API での検証は行っていない。

- **2026-12-01** [#332](https://github.com/ougotti/awesome-copilot-jp/issues/332) の19ページを点検。Codex Cloud の GitLab.com・画面操作の条件、Daybreak Defense Factory の入口、OpenCode 2 の Windows 配布、Claude のファイル作成・公式スキルのライセンス、Copilot と Codex の Skill 導入手順、MCP Events の接続方式を更新した。旧カタログ・コマンド表には当時の対象日を残した。

## 2026-11

- **2026-11-30** [Claude Code の接続診断](docs/claude-code/connection-diagnostics.md)を追加。[動向一覧](docs/trends.md)では過去の週次更新をまとめ、個別の週次記事にも対象時期を明記した。

- **2026-11-28** [サーバーが配る Skill の利用手順](docs/dev-methods/use-mcp-skills.md)を追加し、[MCP Skills 拡張の対応表](docs/dev-methods/skills-over-mcp.md)を更新。Claude Code・VS Code の承認単位と、ChatGPT・Codex の提供状況を反映した（#328）。
- **2026-11-28** [Copilot code review の請求先](docs/copilot/README.md#copilot-code-review-の請求先)に12月30日の変更対象と例外を掲載。[最新動向](docs/trends.md)に Copilot CLI 1.0.117 と Codex CLI 0.172.0 の MCP に関する変更を追加した（#329）。

- **2026-11-28** [Copilot Agents 一覧](docs/copilot/agents.md)と追跡リストを226件に同期。GEM Designer の削除と、AI Team の開発・進行管理・QA の外部プラグインへの移行を記録した（#326）。

- **2026-11-25** [AI に PR の承認を任せる前に決めること](docs/dev-methods/ai-pr-approvals.md)を追加。
  - 2026-11-23 の Claude Ship（Code Review は GA、PR Steward と Claude Approvals は Beta）を受けて、「AI が判定を出す」「approving review を出す」「merge 要件に数える」の 3 段階を Copilot approvals と並べた。
  - `.claude/approvals.yml` で書けること、default branch の方針が効くことと protected file の扱い、CODEOWNERS・古い承認の取り消し・必要な承認数との組み合わせを、任せる範囲の決め方とあわせて整理した。
  - PR Steward・Claude Approvals・`/ship` の名義と書き込める範囲、サービス側で拒否される操作と GitHub の branch ルールに任される操作、observe モードでも課金されることと止める順番を書いた。Hacker News の議論は「コミュニティの見方」として分けた。
  - [Copilot ガイド](docs/copilot/README.md#プルリクエストの承認をどこまで-ai-に任せるか)・[AI コードレビューはどの指示を読むか](docs/dev-methods/review-instructions.md#関連ドキュメント)・[AI 時代のコードレビュー](docs/dev-methods/ai-code-review.md#関連ドキュメント)から誘導した。Anthropic の発表と Claude Code Docs は 2026-11-25 に確認した。実機・管理画面での検証は行っていない。

- **2026-11-21** #324 の 11-14〜11-21 の未掲載差分を反映。
  - [Copilot Plugins](docs/copilot/plugins.md)に `strictPluginOnlyCustomization`、Marketplace policy との違い、team customizations の direct member / child team / opt-out / 上位 policy の境界を追加した。
  - [Copilot](docs/copilot/README.md)に code review の Adaptive・cross-repository context・secret detection、Azure Repos review、verified MCP connectors の状態と管理条件を追加した。
  - [Claude Code 2.1.326](docs/claude-code/basics.md)の Agent Teams + Code Mode、managed MCP、settings 保存・解析、background session、Bash / trust / managed hook の修正を整理した。
  - [Codex 0.170 / 0.171](docs/codex/README.md)の同名 MCP server、OAuth credential、permission profile、enterprise sign-in、remote app server の境界を追加した。公式資料は 2026-11-21 に確認し、実機・管理画面・API の検証は行っていない。

- **2026-11-18** [月額プランのAPIクレジット比較](docs/dev-methods/subscription-api-credits.md)を追加。ChatGPT・Claude・Geminiの受取先・有効期限・残高切れの挙動と、ChatGPT Proでの有効化を整理した。

- **2026-11-17** [Instructions](docs/copilot/instructions.md) に Bulma v1 と Godot 4、[Agents](docs/copilot/agents.md) に New Relic、オンデバイス委譲などの8件を追加。追跡一覧と件数を同期した（#320）。

- **2026-11-17** [AI-DLC の実行報告書](docs/dev-methods/aidlc-workflows.md#失敗した実行の報告書を作る)の作成手順と共有前の確認を追加し、`aidlc-issue-report` を追跡対象に登録した（#321）。

- **2026-11-14** #318 の 11-07〜11-14 の未掲載差分を反映。
  - [Claude Code 2.1.321 / 2.1.323](docs/claude-code/basics.md)の Code Mode、Plugin の version range・hook 検証・heartbeat、MCP OAuth、Bash・background session の permission / identity 修正を整理した。
  - [Codex 0.168 / 0.169](docs/codex/README.md)の未信頼 directory における project config / MCP、明示的な `--trust`、plan handoff、MCP wait・interrupt / approval cancellation の修正を追加した。
  - [MCP Skills 拡張](docs/dev-methods/skills-over-mcp.md)に C# SDK 2.4.0 の Experimental 実装を、[Copilot](docs/copilot/README.md)に GHES 対応の GA と Enterprise GitHub App の seat management permission を追加した。公式資料は 2026-11-14 に確認し、実機・管理画面・API の検証は行っていない。

- **2026-11-11** [共有したダッシュボードは誰のアクセスで動くか](docs/business/shared-data-access.md)を追加。
  - 2026-11-10 の Claude Data（旧 Claude Dashboards）の GA と、Claude Sheets・Claude Whiteboards のベータを受けて、Team と Enterprise の既定の設定を表にした。Enterprise では Claude Data が 2026-11-19 に既定でオンになり、オーナーが先に設定を保存していればそれが残ることを記した。
  - ベータの live sharing は、見る人ではなく作った人のアクセスで問い合わせが動き、データソースの権限がない人にも結果が見えることを、使わない場合と並べて整理した。行レベルのアクセス制御・組織外の人への動作・キャッシュの置き場所は、公式の資料から確かめられなかった点として分けた。
  - certified queries の印を付けられる人と印が外れる条件、利用量の負担先、Compliance API に残るイベント、導入の順番を書いた。Hacker News の議論は「コミュニティの見方」として分けた。
  - 同じ日に報じられた Claude Meetings は、Anthropic の公式の資料で確かめられなかったため扱っていない。
  - [事務・ビジネス活用ガイド](docs/business/README.md)・[生成AIを業務で安全に使う](docs/business/safety.md#関連ドキュメント)・[AIエージェントのID・認可・委任権限](docs/dev-methods/agent-identity.md#関連ドキュメント)から誘導した。Anthropic の発表とヘルプセンターは 2026-11-11 に確認した。実機・管理画面での検証は行っていない。

- **2026-11-09** [エージェントの周辺ツールが終わるとき](docs/dev-methods/tool-exit-plan.md)を追加。
  - 2026-11-04 の Conductor の Meta への合流の発表を受けて、Conductor Cloud の 11-13 の読み取り専用化・11-20 の終了とデータ削除、ローカルの Mac アプリの 2027 年初めの終了を表にした。発表が日付だけで時刻とタイムゾーンを書いていないことも記した。
  - 利用者が期限までにやること（Export data の中身の確認、Transfer to local で移らないかもしれない branch・未 push の commit を Git で持ち出す、渡した OAuth・API key を片づける）をまとめた。
  - 周辺ツールに預けているものを、コード・会話・手順と設定・認証・実行環境・契約の層に分け、各製品の並列機能で足りるかの確認と、次のツールを選ぶときの「退出のしやすさ」の条件を書いた。Hacker News の議論は「コミュニティの見方」として分けた。
  - [マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md#関連ドキュメント)から誘導した。Conductor の公式の発表と changelog は 2026-11-09 に確認した。実機での検証は行っていない。

- **2026-11-07** #311 の 11-05〜11-07 の未掲載差分を反映。
  - [Claude Code 2.1.319](docs/claude-code/basics.md)の prompt 待ち拒否、auto mode の check path、MCP task と resume / 保存境界を追加した。
  - [Codex 0.167](docs/codex/README.md)の managed network / fresh checkpoint の文書化と、収録 PR の MCP lease・Plugin override・approval metadata・diagnostics の対象範囲、draft / transcript の継続を整理した。
  - [Copilot](docs/copilot/README.md)の telemetry / version gap と engagement、[code review の addressed rate](docs/dev-methods/evals.md#copilot-code-review-の-addressed-rate)、設定・local automation・Slack / Teams GA を追加した。実機試験は未実施で、確認手順と資料上の事実を区別した。

- **2026-11-07** #309 の 10-27〜10-30 の未掲載差分を反映。
  - [Claude Code](docs/claude-code/basics.md)の write block・policy・指示ファイル保護・Gateway、[Codex](docs/codex/README.md)の Marketplace と approval / resume、[Copilot](docs/copilot/README.md)の組織認証・Projects・connectors・AHP を追加した。
  - [Copilot Plugins](docs/copilot/plugins.md)の repository defaults を強制設定と読める説明を修正し、enterprise controls との違いを明記した。運用ガイドへ設定の適用・再開・失効を確認する手順を追加した。
  - 公式 release / 発表を 2026-11-07 に再確認。製品・API・管理画面の実機試験は未実施で、導入時の試験手順として記載した。

- **2026-11-04** [今週のエージェント動向](docs/dev-methods/agent-updates-2026-11-04.md)を追加。
  - 10-29〜11-04の APM / Dependabot、Claude Message threads（Beta）、Codex CLI 0.166.0・Claude Code 2.1.318、Copilot in JetBrains Air・BYOK 利用指標、WorkSpaces の対応 OS を、更新・再開・実行場所と費用の管理につなげた。
  - 10-28の自己改善する Automations は背景として扱い、既存の「チームで常設するエージェント」へ誘導した。公式の変更と記事の提案を区別し、資料確認日と未実施の実機検証を明記した。
  - README と[最新動向](docs/trends.md)から誘導した。

## 2026-10

- **2026-10-30** [チームで常設するエージェント](docs/dev-methods/team-automations.md)を追加。
  - 2026-10-28 の GitHub Universe で出た Shared Copilot Automations、trigger・tool・費用の上限の追加、自己改善する Automations、Agent Merge、Agentic Workflows の GA を、「誰の名義で動き、誰が払い、何をきっかけに動き、誰が改善を判断するか」の軸で整理した。
  - Automations（Git に入らない）と Agentic Workflows（PR でレビューする）の選び方、personal と shared の違い（型は後から変えられない、shared の PR には追加の承認）、write 権限のない人のイベントを無視する既定、連鎖での自己再発火、run ごとの上限と日・週・月の上限の止まり方の違い、Agent Merge の課金先とテストの弱化の点検を書いた。
  - VS Code のローカルの Automations とは別物であることを [GitHub Copilot ガイド](docs/copilot/README.md#automations--エージェントタスクを定期実行する)に明記し、[ループエンジニアリング](docs/dev-methods/loop-engineering.md)・[費用管理](docs/dev-methods/agent-costs.md)・[ID・認可](docs/dev-methods/agent-identity.md)から誘導した。
  - 公式の changelog と docs は 2026-10-30 に確認した。実機・管理画面での検証は行っていない。Hacker News では中身のある議論がまだないことも記した。

- **2026-10-28** Meta の Muse（2026-10-23 に日本で提供開始）を追加。
  - [Hermes Agent](docs/dev-methods/hermes-agent.md#11-事業者が運営する選択肢--claude-duetchatgpt-の-dotsmeta-の-muse)の 11 節を「事業者が運営する選択肢 — Claude Duet・ChatGPT の dots・Meta の Muse」に改め、比較表に Muse の列と「日本から」の行を加えた。Muse は利用者ごとに隔離された仮想マシン（Muse Secure VM）で動き、インターネットへのアクセスを独立した Sentinel エージェントが管理し、メール送信や購入の前に確認すること、多くの基本機能が無料であること、高度な音声モード・独自のメールアドレスなどは日本での提供が別途案内であること、仮想マシン全体を暗号化する Muse Confidential VM は未提供であることを明記した。
  - [Skills 最新動向](docs/trends.md#10-aiエージェントの実行基盤ハーネス)の 10 節と「2026-10-23〜10-24 の更新」に要約を、[生成AIを業務で安全に使う](docs/business/safety.md#ノーコードで自分専用のエージェントを動かす前に)に Muse を追加した。
  - 一次資料（Meta の発表記事と日本語のニュースルーム、OpenAI の dots のドキュメント）は 2026-10-28 に確認した。実機では確認していない。

- **2026-10-28** 2026-10-23〜10-24 の更新を製品別ページへ反映（#297）。[週次記事](docs/dev-methods/agent-updates-2026-10-27.md)の補足で触れた項目を、手順と境界つきで詳しくした。
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md#21310--windows-の-hooksymlink-の行き先sandbox-が動かない理由)に 2.1.310 の節を新設した。Windows で Git Bash がなく hook の command が引用符の文字列だけのときに hook が通していた問題（この条件の修正であり、すべての hook が fail-closed になったわけではない）、読み取りの確認での symlink の行き先、auto mode の外部読み取りの確認、Ubuntu の AppArmor による sandbox の制限の診断、Monitor と長い foreground の sleep、非対話の MCP elicitation の timeout、Enterprise role の cloud session と Remote Control を整理した。
  - [MCP ツールの契約設計](docs/dev-methods/mcp-tool-contracts.md#答える人がいないときの問い合わせelicitation)に「答える人がいないときの問い合わせ（elicitation）」を新設し、問い合わせの前に副作用を起こさない、答えがないことを業務エラーとして返す、という契約を加えた。[信頼性設計](docs/dev-methods/agent-reliability.md#5-冪等性重複実行外部副作用の扱い)・[ハーネス](docs/dev-methods/harness.md#同じハーネスでも起動経路で既定が違う--claude-code-21302)にも反映した。
  - [GitHub Copilot ガイド](docs/copilot/README.md#agentic-cli-の-customization-利用指標)に `totals_by_client`（ツールごとのモデルの呼び出し・session・token。prompt や task の数ではなく、client の分類は best-effort）を、[Teams の通知から修正・PR まで](docs/copilot/README.md#teams-の通知から修正pr-まで進める2026-10-23と旧-app-の廃止11-16)と旧 app の 2026-11-16 の廃止・移行手順を追加した。[evals](docs/dev-methods/evals.md) にも利用指標の読み方を追記した。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-2310-24-の権限境界の更新)に「2026-10-23〜10-24 の権限境界の更新」を、[Skills 最新動向](docs/trends.md#2026-10-2310-24-の更新--条件つきの-fail-open-と通知からの書き込み)の冒頭に期間の一覧を追加した。
  - release note と公式 changelog は 2026-10-28 に確認した。実機・管理画面・API での検証は行っていない。

- **2026-10-28** awesome-copilot に追加された Instructions を反映（#304）。
  - [Instructions 一覧](docs/copilot/instructions.md#データベース)の「データベース」に `sql-server-safe-tsql.instructions.md`（本番に近い SQL Server で安全に動く T-SQL の書き方。既定は dry run、`XACT_ABORT` と `THROW`、小分けの更新、読み取り専用の診断、破壊的な操作の前の確認）を追加し、件数を 192 件 → 193 件にした。`scripts/known-files.json` に登録した。

- **2026-10-27** [今週のエージェント動向](docs/dev-methods/agent-updates-2026-10-27.md)を追加。
  - 10-26〜10-27の Copilot assisted permissions の GA・CLI 1.0.104、Claude Code 2.1.311、Work / Codex の GPT-6.1 Terra を、承認・再開・画面操作の軸で整理した。
  - 前週10-23の Teams 統合・利用指標の `totals_by_client`・Claude Code 2.1.310 は補足として区別した。製品の変更と記事の解釈、UTC の公開日と日本時間、資料確認と実機検証を分けて記載した。
  - [最新動向](docs/trends.md)と README から誘導した。公式資料は10-27に確認し、実機検証は行っていない。

- **2026-10-24** エージェント活用とこれからのソフトウェア開発を扱う 5 ページを追加（#298〜#302）。どのページも数値は一次資料（報告書・論文・公式ドキュメント）で確認できたものだけを書き、Hacker News の議論は「コミュニティの見方」として区別して併記した。
  - [AI 導入の効果をどう測るか](docs/dev-methods/ai-adoption-metrics.md)（#298）— 採用・活動・成果の 3 層、DORA の「増幅器」という位置づけ、METR の 2025-07 の研究（体感と実測のずれ）と 2026-02 の更新（選択効果で測れなくなった理由）、指標の落とし穴、導入の効果を測る手順、製品の指標が測るもの・測らないもの。
  - [エージェントが働きやすいリポジトリ](docs/dev-methods/agent-ready-repo.md)（#299）— 指示ファイルの効果を調べた研究（成功率は上がらず費用は 20% 以上増えた）と Vercel の評価、各ツールが読む指示ファイル、何を指示ファイルに書き何を Skill・テスト・CI に移すか、エージェントが自分で確かめる仕組み、保守の方法。
  - [エージェントの費用管理](docs/dev-methods/agent-costs.md)（#300）— 費用が膨らむ仕組み、Copilot の AI Credits と予算の階層（organization 以上は既定で止まらない）、Claude Code の上限と `/usage`・`modelPricing`・`--max-budget-usd`、Codex の利用枠、チームでの配分。
  - [人の仕事はどこに移るか](docs/dev-methods/human-role.md)（#301）— GitHub での採用とエージェントの PR の大きさ・マージ後の変化を調べた研究、雇用の統計（いずれも限界つき）、律速がレビューに移る理由と対策、人が持ち続ける仕事、経験の浅い開発者の育成。提案時に挙げた working paper のうち原典を確認できなかったものは使っていない。
  - [レガシーのモダナイゼーション](docs/dev-methods/legacy-modernization.md)（#302）— 理解 → 振る舞いの固定 → 分割 → 変換 → 検証の段階、Microsoft・GitHub・AWS Transform（富士通 GS21 にも対応）・Anthropic の手順の比較、失敗しやすい点、進め方の設計例。
  - [evals](docs/dev-methods/evals.md)・[AI コードレビュー](docs/dev-methods/ai-code-review.md)・[ループエンジニアリング](docs/dev-methods/loop-engineering.md)・[マルチエージェント](docs/dev-methods/multi-agent.md)・[仕様駆動開発](docs/dev-methods/spec-driven.md)・[Claude Code](docs/claude-code/basics.md) の関連ドキュメントから誘導した。

- **2026-10-23** GitHub の 2026-10-22 の更新と Copilot CLI 1.0.103 を反映（#295）。
  - [新機能の既定ポリシー](docs/copilot/README.md#新機能の既定ポリシー--2026-10-22-から適用)の状態を GA に更新し、10-22〜10-26 の順次適用と、Unconfigured の項目には適用時に**一度だけ**効き、後から global default を変えても変わらない点を追記した。[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#4-組織で許可範囲を絞る)の記述も合わせた。
  - [Agentic CLI の customization 利用指標](docs/copilot/README.md#agentic-cli-の-customization-利用指標)に、自作の Skill・agent・MCP server・slash command・Plugin を名前で集計する変更（最大 25 件、対象の面、過去の日付は変わらない）と、名前が組織外へ出る情報になり得る注意を追加した。
  - [Copilot CLI 1.0.100〜1.0.102 の節](docs/copilot/README.md#cli-1010010102-と-vs-code-1143--sandbox-の既定とskillplugin指示の入り方)に、1.0.103 で ACP の session が sandbox の設定に従うようになった変更を追記した。
  - 一次資料は 2026-10-23 に確認した。管理画面・API での検証は行っていない。

- **2026-10-23** Codex CLI 0.164.0 を反映（#294）。
  - [Codex ガイド](docs/codex/README.md#codex-cli-01640--presetsenterprise-mcp-の認証資格情報のマスク)に節を新設した。`/presets`、`/model`・`/permissions` への引数の直接指定、enterprise MCP の認証を Codex のアカウントの権限や専用サインインで行う変更、リモートの Bash と Zsh snapshot での資格情報のマスク、macOS の sandbox の検査の強化、Windows の proxy 認証、Bedrock の設定ウィザード、再開時に thread の設定を保つ修正を整理した。
  - [作業中のエージェントへの指示](docs/dev-methods/agent-commands.md#ツールごとのキーとコマンド)に `/presets` と `/rewind` の範囲の追記を、[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)の更新表に 1 行を追加した。
  - release note は 2026-10-23 に確認した。実機での検証は行っていない。

- **2026-10-23** Claude Code 2.1.309 を反映（#293）。
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md#21309--sandbox-と権限の境界の修正rewind-で戻らない操作)に節を新設した。sandbox の Bash がシェルの起動ファイルを sandbox の外で実行していた問題、`--mcp-config` の設定ファイルの書き換え、`Edit(path)` の deny のリダイレクトによる回避、worktree isolation の guard、Windows の PowerShell hook の fail-open など境界を抜け得た不具合の修正と、`sed -i` が `/rewind` で戻らなくなった変更、`claude ultrareview` のワークスペースの信頼、bypass モードでの危険な `rm` の即時拒否、sandbox なしへの fallback の拒否を整理した。
  - [長時間タスクの信頼性設計](docs/dev-methods/agent-reliability.md#ツールの巻き戻しが戻す範囲を確かめる)に「ツールの巻き戻しが戻す範囲を確かめる」を、[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)の更新表に 1 行を追加した。
  - release note は 2026-10-23 に確認した。実機での検証は行っていない。

- **2026-10-23** リンク検査が、GitHub で飛ばないアンカーを見逃す問題を修正（#292）。
  - `scripts/check_links.py` は、リンク側のフラグメントも見出しと同じ規則で slug に変換してから比べていたため、`〜` や全角かっこを含むアンカーを通していた。フラグメントは URL デコードだけを行い、そのまま見出しの ID と比べるようにした。同名の見出しに GitHub が付ける `-1`・`-2` にも対応した。
  - 修正後の検査で見つかった `#codex-cli-01600（2026-10-01）`（2 か所）を直し、[CONTRIBUTING](CONTRIBUTING.md#編集ルール)にアンカーは記号を除いた形で書く旨を追加した。

- **2026-10-22** Claude Duet（Anthropic、2026-10-21、Research Preview）を追加（#286）。
  - [Hermes Agent](docs/dev-methods/hermes-agent.md#11-事業者が運営する選択肢--claude-duetchatgpt-の-dotsmeta-の-muse)に「11. 事業者が運営する選択肢 — Claude Duet・ChatGPT の dots」を新設し、運営者・動く場所・モデル・接続先・確認の頻度・承認・費用を 3 つで比べた。米国の Pro / Max 向けのウェイトリスト制で日本からは使えないこと、承認があっても証券取引と口座間の送金は行わないこと、背景での確認も利用上限を消費すること、外から届く文面の指示への注意を明記した。「30 秒で判断する」からも誘導した。
  - [Skills 最新動向](docs/trends.md#10-aiエージェントの実行基盤ハーネス) 10 節に要約を、[生成AIを業務で安全に使う](docs/business/safety.md#ノーコードで自分専用のエージェントを動かす前に)に事業者が運営する製品でも変わらない確認を追加した。
  - 一次資料（発表記事・製品ページ・ヘルプ記事）は 2026-10-22 に確認した。日本からは利用できないため実機では確認していない。
- **2026-10-22** Claude Code 2.1.304〜2.1.307 の統制に関わる変更を反映（#287）。
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md#2130421307--統制が緩む変更と締まる見える変更)に節を新設した。**更新で今までより通るようになる変更**（`allowedMcpServers` が `managed-mcp.json` の一部の stdio server を絞り込まなくなり `deniedMcpServers` が必要に、`sandbox.allowNestedUserNamespaces` は sandbox のファイル保護を迂回できる、gateway の背後での tool search）と、締まる・見える変更（Mods の `decider: "person"` と `settings.read` による上限、hook を止めた Skill の `allowed-tools`、`claude_code.safety_event`）、無人実行の修正（HTTP MCP の二重送信、`--worktree` のコミット消失、`--max-turns` 超過、Workflow の再開）を分け、更新時の確認手順をまとめた。
  - [Mods](docs/claude-code/mods.md#2130421305-で統制に使える部品が増えた)・[ハーネスの OTel](docs/dev-methods/harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions)・[信頼性設計](docs/dev-methods/agent-reliability.md#5-冪等性重複実行外部副作用の扱い)・[AI コードレビュー](docs/dev-methods/review-instructions.md#レビューの深さも基準と同じく変更として扱う)（Quick / Standard / Deep と `@claude review stop`）へ反映し、[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)に「2026-10-18〜10-22 の権限境界の更新」を新設した。
  - release note は 2026-10-22 に確認した。実機での検証は行っていない。
- **2026-10-22** Copilot CLI 1.0.100〜1.0.102 と VS Code 1.143 を反映（#288）。
  - [GitHub Copilot ガイド](docs/copilot/README.md#cli-1010010102-と-vs-code-1143--sandbox-の既定とskillplugin指示の入り方)に節を新設した。sandbox が localhost・private network へのアクセスを既定で許可する変更と proxy の継承、GitHub のインストールリンクからの「verified」な Skill / Plugin の導入（基準は非公開）、信頼済みリポジトリの Plugin の自動導入、Team の marketplace、`.github/instructions` のパス別の指示の自動適用、Skill の `allowed-tools` の解釈の修正、`assistedApprovalInstructions`・subagent への承認の引き継ぎ・`--trust-folder`、VS Code 1.143 の必須 agent plugin の自動導入・session ごとの sandbox 切り替え・`telemetry.headersProvider` を整理した。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)に、sandbox の通信・信頼と導入の結びつき・「verified」の意味の 3 行を追加した。
  - release note は 2026-10-22 に確認した。実機での検証は行っていない。
- **2026-10-22** Claude API version `2026-10-21` と SDK / `ant` CLI 2.0 を反映（#289）。
  - [Skills 最新動向](docs/trends.md#api-version-2026-10-21-と-ant-cli-202026-10-21) 7-5 節に、`ant apply` を CI で回すリポジトリが CLI を上げる時点で確認する変更の表を追加した（`--api-key` / `--auth-token` の削除、`Authorization: Bearer`、sampling パラメータの 400、`document` / `citations` の制約、Admin API の旧フィールド名、Text Completions とクライアント側 compaction の削除、MIT → Apache 2.0、Go の module path）。Claude Code 2.1.307 の `/claude-api api-version` は挙動の変わる変更を出力で確かめる前提で紹介した。
  - [ハーネスの `ant apply`](docs/dev-methods/harness.md#ci-に載せるときの注意点) の CI の注意点に flag の削除を追加した。
  - 移行ガイドは 2026-10-22 に確認した。SDK・CLI での実機の検証は行っていない。
- **2026-10-22** 組織統制の更新を反映（#290）。
  - Inference hooks の Beta 終了（2026-10-20）を [Claude Code の組織での統制](docs/claude-code/basics.md#導入時に確認すること)・[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#5-統制が効く-3-つの段階)・[Skills 最新動向](docs/trends.md#12-skill--plugin-のセキュリティ) 12 節に反映し、対象の製品面、`tool_call` event、circuit breaker に加えて、**判定を通らない経路**（Anthropic が組織のために動かす Code Review・Claude Security のスキャン・smart reports、Bedrock / Google Cloud、API 組織、音声モードの一部）と、拒否後に会話を続ける方法を追記した。
  - [Web ツールの URL 制限](docs/dev-methods/skill-security.md#web-ツールが取得できる-url-を絞る2026-10-07)に、組織単位の Web fetch の無効化・ドメイン制限と、Managed Agents の `web_fetch` / `web_search` が組織と agent の両方の設定を満たす必要がある点を追加した。
  - [AIエージェントのID・認可・委任権限](docs/dev-methods/agent-identity.md#誰のための-request-かをモデル提供者に伝える--claude-api-の-user-profiles2026-10-20)に Claude API の user profiles（最終顧客ごとの識別、`enforcement_status`、organization webhooks）を、[GitHub Copilot ガイド](docs/copilot/README.md#モデルの方針を-api-で管理する--copilot-model-policy-api2026-10-19)に Copilot model policy API と 10-19 のモデル廃止の実施を追加した。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-1810-22-の権限境界の更新)の更新表に、推論前の判定・組織単位の Web 取得・最終顧客ごとの識別・GitHub package firewall（Public Preview、npm のみ）・モデルの方針の行を追加した。
  - 一次資料は 2026-10-22 に確認した。管理画面・API での検証は行っていない。

- **2026-10-21** Hermes Agent（Nous Research の OSS の常駐型エージェント）の解説を追加（#282）。
  - [Hermes Agent — 常駐して自分から連絡してくる OSS エージェント](docs/dev-methods/hermes-agent.md)を新設した。動画「Build Your First AI Agent in 20 Minutes (No Coding)」（Metics Media、2026-10-19）が紹介する VPS + Telegram + 安価なモデル + 価格の監視という構成を、公式ドキュメントで裏を取りながら整理した。チャットボット・コーディングエージェント・常駐エージェントの違い、gateway・エージェント本体・terminal backend・モデルの 4 層、置き場所の選び方、最小の手順、モデルの接続先（Claude Code のログインを借りる経路は Pro では使えず extra usage を消費する点を含む）、cron の `[SILENT]` / `wakeAgent` / `no_agent` による「変化があったときだけ知らせる」組み方と cron の性質、費用の 4 分類、公開前の最低ライン（allowlist・承認モード・コンテナ backend・ダッシュボードの bind・v0.21.6 のセキュリティ修正）、Kiro Crew・QM・Letta Code との違いをまとめた。
  - [ハーネス](docs/dev-methods/harness.md#hermes-agent--個人が自分の置き場所に住まわせるエージェント)の実装一覧を 5 つにして Hermes の節を追加し、[Skills 最新動向](docs/trends.md#10-aiエージェントの実行基盤ハーネス) 10 節に要約を追加した。
  - 一次資料（README・releases・公式ドキュメント・Nous Portal）は 2026-10-21 に確認した。実機での検証は行っていない。動画の字幕は取得できず、概要欄とチャプターで内容を確認した。
- **2026-10-21** エージェントが自分で書く Skill の統制と、Hub からの導入時のスキャンを追記（#283）。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#エージェントが自分で書く-skill)に「エージェントが自分で書く Skill」を新設した。導入前の確認が届かない理由、`skills.write_approval` による保留と差分の確認、背景レビューの停止、`external_dirs` が書き込み保護の境界ではない点、リンターと注入検査が意図を判定しない点を整理し、Hermes の Hub のスキャンと信頼レベルを 2・3 節（ToxicSkills の監査対象だった ClawHub・skills.sh）と対応づけた。まとめの表に 1 行足した。
  - [Skills 最新動向](docs/trends.md#7-skill-の発見配布更新) 7 節の冒頭に誘導を、[Skill の公開・共有](docs/dev-methods/skill-publishing.md)に `~/.agents/skills/` のような共通の置き場所を書き換えるエージェントと共有する場合の注意を追加した。
- **2026-10-21** ループエンジニアリング・記憶基盤・業務の安全に Hermes Agent の cron と組み込みの記憶を反映（#284）。
  - [ループエンジニアリング](docs/dev-methods/loop-engineering.md#何もなかった回を黙らせる--hermes-agent-の-cron)に「何もなかった回を黙らせる — Hermes Agent の cron」を新設し、`[SILENT]`・`wakeAgent` ゲート・`no_agent` ジョブで「変化があったか」の判定を LLM の外へ移す考え方と、gateway 依存・新規セッション・cron での承認拒否などの性質を整理した。「定期実行を選ぶときの比較」に Hermes Agent の列と「何もなかった回」の行を加えた。
  - [エージェントの記憶基盤](docs/dev-methods/agent-memory.md#本体に組み込まれた記憶--hermes-agent-の例)に、上限つきの `MEMORY.md` / `USER.md` と全文検索の履歴という 2 層の組み込み記憶、外部プロバイダのプラグイン化（v0.22.0）、書き込みの承認を追加し、用途別の選び方に 1 行足した。[長時間タスクの信頼性設計](docs/dev-methods/agent-reliability.md#5-冪等性重複実行外部副作用の扱い)に、自動では再実行しない設計と取りこぼしの確認を追加した。
  - [生成AIを業務で安全に使う](docs/business/safety.md#ノーコードで自分専用のエージェントを動かす前に)に、コードを書かない方が VPS とメッセージアプリでエージェントを動かす前の確認（データの置き場所・話しかけられる人・実行の承認・費用の上限・止め方・紹介記事の利害）を追加した。

- **2026-10-19** MCP の Skills 拡張（`io.modelcontextprotocol/skills`、SEP-2640）の解説を追加（#280）。
  - [MCP Skills 拡張 — Skill を MCP server から配る](docs/dev-methods/skills-over-mcp.md)を新設した。ファイルの Skill・Plugin・server instructions との違い、`skill://` URI と `skills/list` / `skills/get` / `resources/directory/read`、digest つきの目録と上限（512 ファイル・16 MiB）、対応状況（ChatGPT の申請時の取り込み・MCP Inspector など。Claude Code・Copilot・Codex は未対応）、ホストに課された要件（出所の表示・暗黙の実行の禁止・`allowed-tools` の無視・内容に結びついた承認・キャッシュの扱い）、Inspector CLI での検証をまとめた。
  - [Skills 最新動向](docs/trends.md#skill-を-mcp-server-から配る--skills-拡張sep-2640) 13 節に要約を、7 節の冒頭に誘導を追加した。[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#承認の記憶がどこまで及ぶか)に pnpm の承認との対比を、[MCP と A2A](docs/dev-methods/agent-protocols.md)に Resources を Skill の配布に使う例を追加した。
  - 一次資料は 2026-10-19 に確認した。SDK・ホストでの実機の検証は行っていない。

- **2026-10-18** pnpm 12.11.0（2026-10-09）の agent skills を反映（#279）。
  - [Skills 最新動向](docs/trends.md#7-6-pnpm--依存パッケージに同梱された-skill-をつなぐ) 7 節に「7-6. pnpm — 依存パッケージに同梱された Skill をつなぐ」を新設した。配る側の `skills/<name>/SKILL.md`、`pnpm approve` と `pnpm-workspace.yaml` の `permissions`、リンク先の決まり方（既存ディレクトリ・環境変数による検出・`skills.dirs`）、直接依存だけが対象で global / `dlx` / `deploy` は対象外という制約をまとめた。
  - 比較表を「[5 つの仕組みの比較](docs/trends.md#5-つの仕組みの比較)」へ拡張して pnpm の列を加え、「使い分けの目安」に依存ライブラリの使い方を届ける行を足した。[skills.sh ガイド](docs/dev-methods/skills-sh.md)と過去の履歴の見出しリンクも合わせた。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#承認の記憶がどこまで及ぶか)に、承認がパッケージ単位で以降のバージョンにも及び、pnpm は Skill の中身を検査しない点と、止め方を追加した。
  - 一次資料は 2026-10-18 に確認した。pnpm での実機の検証は行っていない。

- **2026-10-17** 2026-10-15〜10-17 のエージェント関連の更新を反映（#277）。
  - [Claude Code 2.1.302](docs/claude-code/basics.md#21302--無人実行の開始モードと-subagent-の実行方式)の、`claude -p` / Agent SDK の開始モード、fork subagent と background / foreground の起動経路ごとの既定、`prompt` / `agent` hook の同一イベント 12 並列、`CLAUDE_CODE_AUTO_MODE_MODEL`、scheduled routine の再実行と状態表示、MCP・Plugin・worktree の互換性の修正を追加した。
  - [マルチエージェント](docs/dev-methods/multi-agent.md#3-agent-as-tool-専門作業を隔離して呼び出す)・[ハーネス](docs/dev-methods/harness.md#同じハーネスでも起動経路で既定が違う--claude-code-21302)に起動経路ごとの既定を、[ループエンジニアリング](docs/dev-methods/loop-engineering.md#定期実行の再実行と外部副作用--claude-code-21302)・[信頼性設計](docs/dev-methods/agent-reliability.md#workflow-と-mcp-の再開を検証する)に retry / rerun / 外部の再送の区別と検証項目を、[Plugin の可搬性](docs/dev-methods/plugin-portability.md#claude-code-21302--mcp-の省略可能な-field-と-plugin-の設定書き込み)に MCP と設定書き込みの修正を追加した。
  - [GitHub Copilot ガイド](docs/copilot/README.md#slack--teams-から複数の-repository-を扱う2026-10-15)に GitHub in Slack / Teams の複数 repository 対応と、会話の範囲と repository の権限を分ける運用を追加した。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#2026-10-1510-17-の権限境界の更新)に Compliance API の `user_preferences`（Beta）を、[業務で安全に使う](docs/business/safety.md#外部への送信とファイルの保持)に保存済みの指示も組織の管理対象になり得る点を追加した。[最新動向](docs/trends.md#2026-10-1510-17-の更新--無人実行の既定値と会話から届く範囲)に一覧を追加した。
  - 一次資料は 2026-10-17 に確認した。実機・管理画面・API での検証は行っていない。

- **2026-10-16** upstream の削除も検知するようにし、Instructions を同期した（#275）。
  - 週次の更新チェック 4 本（awesome-copilot・手動追従 upstream・anthropics/skills・financial-services）が、`scripts/known-files.json` にあって upstream から消えたものも「削除」として通知 Issue に載せるようにした。取得が 404 になったパスは削除と判定しない。旧 Prompts は `skills/<名前>/` の有無で照合する。
  - [Instructions 一覧](docs/copilot/instructions.md)を upstream に合わせ、`powershell-pester-5`（→ `-6`）と Java の移行 3 件（→ `java-upgrade`）を差し替え、漏れていた `ansible` を追加して 202 件 → 192 件にした。
  - 削除検知を試したところ、mattpocock/skills の `resolving-merge-conflicts`（2026-09-24 削除）と、AI-DLC の v2 で旧 `extensions` が廃止され追跡が止まっていたことが分かった。[mattpocock/skills の解説](docs/dev-methods/mattpocock-skills.md)に削除を明記し、AI-DLC の監視先を `core/skills` に替えた。
  - 4 本のスクリプトをローカルで実行し、修正後に追加 0・削除 0 になることを確認した。通知 Issue の本文は模擬データで生成を確認した。

- **2026-10-16** 10-20〜10-26 に「最終更新」から 45 日を超える 6 ページを先に点検（#273）。
  - [Agents 一覧](docs/copilot/agents.md)から、upstream で 2026-03〜08 に削除された 22 件（`polyglot-test-*`・Beast モード系・`semantic-kernel-*`・`microsoft-agent-framework-*`・`winui3-expert` など）を外し、244 件 → 222 件にした。[Skills（旧 Prompts）一覧](docs/copilot/prompts.md)は、deprecated になった `csharp-mcp-server-generator` の行を外して後継の `dotnet-mcp-builder` を注記し、137 件 → 128 件にした。`scripts/known-files.json` と README の件数も合わせた。
  - [AI-DLC Workflows](docs/dev-methods/aidlc-workflows.md)を 2.11.0 に合わせ、公式 README のハーネスごとの最小版（Kiro CLI の v3 / V2 の設定値の違いを含む）、preview channel、2.9.0〜2.11.0 の運用に関わる変更、更新手順を追加した。
  - [MCP と A2A](docs/dev-methods/agent-protocols.md)・[AI-DLC・AI-PDLC・AI BPR の違い](docs/dev-methods/ai-driven-lifecycle-terms.md)は差分なし、[Power Apps Plans との比較](docs/dev-methods/ai-dlc-power-platform.md)は Plans が既定で有効な点を補足した。
  - upstream の更新チェックは追加だけを検知するため、削除が反映されていなかった。Instructions にも同じずれ（削除 11・追加 1）があり、別途扱う。一次資料は 2026-10-16 に確認した。

- **2026-10-16** `openai/skills` の追跡と Codex の入口を `openai/plugins` へ移した（#271）。
  - 手動追従 upstream の週次チェック（`scripts/check_dev_methods_updates.py`）の監視対象を、2026-06-22 に deprecated になった `openai/skills` から後継の `openai/plugins` の `plugins/` へ替え、`scripts/known-files.json` に現在の 62 件を登録した。CONTRIBUTING の upstream 一覧・追跡表と README のカタログ紹介も更新した。
  - [Codex ガイド](docs/codex/README.md)の 1〜4 節を、Skill と Plugin の関係・Plugin から試す流れに組み替え、Skill の置き場所を現行の公式ガイドに合わせた（管理者レベルの `/etc/codex/skills` を追加）。`$skill-installer` と 3 層の説明は「従来の方法」として残した。
  - 一次資料は 2026-10-16 に確認した。スクリプトは対象を絞ってローカルで実行し、新規 0 件を確認した。Codex での Plugin の導入は試していない。

- **2026-10-16** 「最終更新」が 10-18 に 45 日を超える 2 ページを先に点検（#269）。
  - [Codex Agent Skills カタログ](docs/codex/catalog.md)で、`openai/skills` が 2026-06-22 に deprecated になったこと、`skills/.experimental/` が存在しないことを反映し、一覧を 2026-06 時点で更新が止まったカタログとして位置づけ直した。現行の入口として [openai/plugins](https://github.com/openai/plugins)（62 件）と Plugins Directory を追加し、[Codex ガイド](docs/codex/README.md)の冒頭と 3 層の説明にも注記した。System 5 件・Curated 40 件の一覧は upstream と一致した。
  - [GitHub Copilot Plugins](docs/copilot/plugins.md)を CLI plugin reference と changelog に合わせ、可搬形式でも `com.github.copilot/` に Agents・Hooks などを置けること、`$schema` 1.0.0 / 1.1.0 の認識と非対応版の拒否、マニフェストの探索順、`copilot-plugins` が既定かどうか公式文書で記載が分かれる点、install の指定形式、managed settings のエントリ単位の優先、repository の `autoUpdate` が無視される点を反映した。Claude Code との比較表の既定 Marketplace の誤りも直し、Copilot ガイドと trends の記述を揃えた。
  - 一次資料は 2026-10-16 に確認した。CLI での実機確認は行っていない。

- **2026-10-16** 2026-10-14〜10-16 のエージェント関連の更新を反映（#263〜#267）。
  - [Claude Code 2.1.299〜2.1.301](docs/claude-code/basics.md#2129921301--mcp-の許可ルールの完全一致化と-hook-の-fail-closed-化)の、MCP の allow rule と agent の `tools:` の完全一致化、`UserPromptSubmit` の実行順、`updatedInput` の検証、plugin hook の fail-closed 化、sandbox の修正、`tool_decision` の classifier 属性を追加し、更新前の棚卸し手順を示した（#263）。
  - [VS Code 1.142](docs/copilot/README.md#vs-code-1142--統制を入れると-copilot-harness-へ移るpermission-mode-を絞る)で managed の `permissions` / `sandbox` が Copilot harness を必須にし Claude・Codex・terminal chat が使えなくなる点、`temporaryDefaultToLocalHarness` が統制も外す点、permission mode の個別制御と Assisted Permissions の非互換を追加した。Copilot CLI 1.0.98 と HydraFusion の更新（Max を含む）も反映した（#264）。
  - [Claude Managed Agents の OpenTelemetry export](docs/dev-methods/harness.md#claude-apimanaged-agents-の-trace-を自分の監視基盤へ送る2026-10-14beta)（beta）の設定・span・本文・配送の限界と、[`web_fetch` の既出 URL 制限と `allowed_hosts`](docs/dev-methods/skill-security.md#web-ツールが取得できる-url-を絞る2026-10-07)を追加した（#265）。
  - [agentic autofix と AI Scan for pull requests](docs/copilot/README.md#セキュリティ-alert-を直すエージェントとpr-の脆弱性検出--agentic-autofix-と-ai-scan) の GA を、入口・有効化・課金・merge を止めない点で比較し、[検査の通過と修正の正しさ](docs/dev-methods/evals.md#検査ツールが通ったことを修正の正しさと混同しない)を区別した（#266）。
  - [Codex CLI 0.163.0](docs/codex/README.md#codex-cli-01630--再開時の権限復元network-proxy-の強化応答中の-steer) の再開時の権限復元、network proxy の強化、応答中の steer と、GPT-5.5 廃止に伴うモデル設定の棚卸しを追加した（#267）。
  - 一次資料は 2026-10-16 に確認した。release note と公式 docs の照合のみで、実機での拒否・移行・送信の検証は未実施と各節に明記した。

- **2026-10-15** [AI 時代のコードレビュー](docs/dev-methods/ai-code-review.md)を追加（#254）。
  - GitHub の Copilot ランタイム Rust 移行事例（SDK コールバックの移植漏れと E2E テストの削除）を基に、実装の差分とテストの差分を分けて見る手順、テスト変更のチェックリスト、不当な更新と妥当な更新の対の例を整理した。
  - ReviewBench（research preview）の golden set・LLM による照合・重大度別の層別、grounded / augmented の分母の違いと、augmented recall を単独で順位付けに使わない理由、golden set の不完全さなどの限界をまとめた。
  - 前提から人の照合までの小さな検証計画と記録の様式を追加した。本ガイドでは実行しておらず、成績は載せていない。[evals](docs/dev-methods/evals.md#ai-レビュアー自体の誤検知と見逃しを測る)・[レビュー指示の参照元](docs/dev-methods/review-instructions.md)・README から案内した。

- **2026-10-14** 2026-10-10〜10-14 の最新動向を反映（#260）。
  - [GitHub Copilot ガイド](docs/copilot/README.md#managed-settings-の強制更新と最小-client-version2026-10-13)に、managed settings の `forceRemoteSettingsRefresh`（fail-closed）と `sandbox` キーの最小 client version、telemetry の identity と 5 種類の capture class を追加した。
  - VS Code 1.141 の sandbox 必須化（Preview）・旧 policy の移行・`send_message`・Worktree cleanup・Codex の引き継ぎ、Copilot CLI 1.0.96〜1.0.97 の agent 単位の hook と Autopilot での `ask` の扱い、JetBrains の MCP 自動起動の無効化を製品ページと横断ページへ追加した。
  - Claude Code・Claude Platform・Codex・MCP は期間中に新しい正式 release がないことを確認した。release note と docs の照合のみで、実機での拒否・引き継ぎの検証は未実施と明記した。

- **2026-10-13** 2026-10-03〜10-10 の最新動向を反映（#253）。
  - [Claude Managed Agents Dynamic Workflows](docs/dev-methods/harness.md#claude-managed-agents-の-dynamic-workflows)を Copilot / Claude Code と比較し、event stream、停止・予算・参照版の固定、再開時の検証を整理した。
  - Claude Code 2.1.295〜2.1.296、Copilot CLI 1.0.92〜1.0.95、Codex 0.160.1〜0.162.1 の hook・権限・MCP・sandbox の変更を製品ページへ追加した。ChatGPT Plugin RBAC と追加指示の更新も反映した。
  - 一次資料の確認日と公開日を分け、機能の前提・対象外・実機未検証の範囲を明記した。

- **2026-10-11** [Skill の公開・共有](docs/dev-methods/skill-publishing.md)を追加（#257）。
  - フォルダ共有・Git 管理・Plugin 配布・組織内公開・公式掲載の選び方と、リポジトリ／Marketplace／Plugin／Skill の関係を整理した。
  - Portable 形式の最小例、PowerShell での登録・導入・更新、公開条件、README 記載項目を追加した。Windows の Codex CLI 0.153.4 でローカル登録・導入・更新ファイルの反映を確認し、GitHub 取得・アプリ操作・チャット実行の未検証範囲を明記した。
  - README、Codex ガイド、可搬性ガイドから導線を追加し、Codex のローカル Skill 配置・再読み込みの説明を現行公式情報に合わせた。

- **2026-10-10** [dots と定期作業の選び方](docs/codex/README.md#個人の定期作業dotsteam-tasksを選ぶ)を公式資料に基づき更新（#255）。
  - dots の継続的な進捗確認・フォローと Codex の実装・デバッグ・テスト・レビューの役割、Work / Codex への委譲を整理した。クラウドコンピューター／ブラウザー、対応アプリ、許可したローカルPC、自動承認チェックの境界を追加した。
  - 10-09 の公式更新に合わせてモバイルアプリからの作成を反映し、mobile web 非対応を明記した。提供条件は確認日と公式 Access へのリンクで案内し、既存の停止操作の区別を維持した。
  - README の「30 秒で選ぶ」、[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md)、[事務・ビジネス活用ガイド](docs/business/README.md)から導線を追加した。一次資料は2026-10-10に確認した。

- **2026-10-10** 「最終更新」が 45 日を超えた 2 ページを点検（#251）。
  - [Claude Code コマンド一覧](docs/claude-code/commands.md)を公式の Commands・Interactive mode と照合した。「作業の進め方・並行作業」（`/plan`・`/goal`・`/btw`・`/subtask`・`/background`）を新設し、`/import`・`/ultrareview`・`/skill-doctor`・`/reload-skills`・`/batch`・`/deep-research` を追加した。`/code-review` の努力度と `ultra`、`/doctor prompt-audit`、`/simplify` がバグを探さないこと、`/stats` の別名、`/ultraplan` の削除と `/fork` の意味の変化を反映し、キーボードショートカット（`Esc`・`Esc` 2 回・`Shift+Tab`・`Ctrl+B`・`Ctrl+O`）を公式の説明に合わせた。
  - [事務・バックオフィス活用ガイド](docs/business/office-work.md)で、「コード実行とファイル作成」が Free・Pro・Max・Team と新しい Enterprise の組織で既定でオンになった点、Team / Enterprise のネットワーク接続が既定で無効な点を反映し、Excel 監査スキル（`/debug-model`）と Microsoft 365 アドインの準備ツールへの記述を #225 の更新に合わせた。同じ記述のある README と[業務活用ガイド](docs/business/README.md)も直した。

- **2026-10-10** AI コードレビューが読む指示の参照元とレビュー基準の更新手順を追加（#249）。
  - [AI コードレビューはどの指示を読むか](docs/dev-methods/review-instructions.md)を新設し、head / base の区別、Copilot code review が custom instructions・agent instructions・agent skills を head から読むこと、Claude Code の Code Review が PR で編集された `CLAUDE.md` の base 版を使うこと（v2.1.292）、Copilot も `CLAUDE.md`・`REVIEW.md` を読むため同じファイルが製品ごとに別の版で読まれ得ること、実行場所（IDE・ローカルの `/code-review`・自前の Actions）による違いを整理した。
  - 基準を更新するときの手順、正常例・違反例・同時変更の検証例（実測ではない設計例と明記）、記録項目、base 側の CODEOWNERS と code owner の承認の組み合わせを追加した。`REVIEW.md` の参照元は出典で確定できないため断定しなかった。
  - [GitHub Copilot ガイド](docs/copilot/README.md#カスタマイズが効く場所--レビューとエージェント)・[Claude Code のカスタマイズ機能](docs/claude-code/basics.md#pr-のレビューではどの版の-claudemd-が読まれるか)・[Skill / エージェントの評価](docs/dev-methods/evals.md#レビュー基準を変えたら新旧の版で同じ差分を比べる)から導線を追加した。各一次資料を2026-10-10に確認した。

- **2026-10-09** PR #231 の固有の内容を MCP Events・MCP Apps・Codex ガイドへ移植（#228 の補足）。
  - [MCP Events](docs/dev-methods/mcp-events.md#購読から解除までの流れ)に、発見から解除までのサーバー側の流れ、署名ヘッダーと同一バイト列の送信、secret の更新、callback の宛先検証、大きな記録の扱い、`cursor: null`、自己再発火の防ぎ方を追加した。公式ドキュメントで再確認し、公式にない対策は実装例と明記した。
  - [MCP Apps](docs/dev-methods/mcp-apps.md#chatgpt-固有の拡張--plugin-extensions)に Plugin Extensions の残りの種類（設定・表示モード・ディープリンク・Model-App Context・オンボーディング）と説明用の構成例を、[Codex ガイド](docs/codex/README.md#外部の変化をきっかけに動かす--mcp-events)に Scheduled tasks のイベントトリガーと MCP Events の対応面の違いを追加した。

- **2026-10-09** 金融サービス向けスキルのページを upstream と照合して更新（#225）。
  - [金融サービス向けスキル](docs/business/financial-services.md)を anthropics/financial-services の README と marketplace の定義（2026-10-09 時点）と照合した。垂直プラグインを 6 種＋パートナー 2 種に改め、marketplace から外れた `wealth-management` とそのコマンド（`/client-review`・`/tlh`）を削除し、`/debug-model`・`/returns` を追加した。
  - Managed Agents のサブエージェント委任（`callable_agents`）が Research Preview である点、Microsoft 365 アドインを自社クラウド向けに準備する管理者用の Claude Code plugin、Egnyte と Box を別々に掲載していることを反映した。upstream の README にある `claude-for-financial-advisors` は marketplace とパスを確認できなかったため掲載しなかった。
  - `scripts/known-files.json` の `financial_services_vertical` から `wealth-management` を外した。

- **2026-10-08** ChatGPT の Plugin Extensions と MCP Events の対応範囲を追加（#228）。
  - [MCP Events](docs/dev-methods/mcp-events.md)を新設し、通常の tool・MCP Apps・Plugin Extensions・Events の役割の違い、前提（MCP 2.0 / `2026-07-28`、webhook と callback の検証のみ）、使える場所、利用者が決めること（購読条件・やること・終了条件）、サーバー開発者の責任、配信・重複・期限・再起動の扱い、失敗の観点ごとのテスト表を整理した。draft を GA や標準化完了とは書かず、ChatGPT の対応を他のクライアントへ一般化しなかった。
  - [MCP Apps](docs/dev-methods/mcp-apps.md#chatgpt-固有の拡張--plugin-extensions)に ChatGPT 固有の Plugin Extensions（サイドバー・会話横のパネル・ファイルビューア・フォーム・composer のメンション）と可搬性の注意を、[プラグインの可搬性](docs/dev-methods/plugin-portability.md#標準が用意した逃げ道)に manifest の `extensions` との区別を追加した。
  - [Codex ガイド](docs/codex/README.md#外部の変化をきっかけに動かす--mcp-events)・[最新動向 13 節](docs/trends.md#外部の変化で起動する--chatgpt-の-mcp-eventsdraft)・README から導線を追加した。公式の Plugin Extensions・MCP Events を2026-10-08に確認した。

- **2026-10-08** 2026-09-26〜10-03 の最新動向の残りを反映（#232）。Computer Use・Dynamic workflows・Code Review API は 10-05〜06 の更新で対応済み。
  - [GitHub Copilot ガイド](docs/copilot/README.md#vs-code-1140--copilot-harness複数フォルダの-sessionremote-host-への委任)に VS Code 1.140（Copilot harness と Local harness の区別、Agents window の複数フォルダの session と remote host への委任＝Experimental、MCP の保存先と `.vscode/mcp.json` の deprecated、OTel の identity capture は既定オフで Local harness のみ）と、Copilot CLI 1.0.89〜1.0.91（`.claude/rules` 互換、`oauthScopes`、`--mcp-github-auth`、read-only のディレクトリ承認、`copilot sandbox ca`、読み取り専用 pipeline の review）を追加した。
  - [複数ルート運用](docs/copilot/multi-root.md#agents-window-の複数フォルダの-session-は別機能vs-code-1140)の「Agents window は対象外」を保ったまま、1.140 の Agents window の機能を別機能として比較表で区別した。
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md#2128521288-の統制に関わる変更)に 2.1.288 の修正（remote MCP の二重実行、`bash -c` 内の危険な `rm`、フックのスキップ、plugin agent の設定、cloud session のモデル、path 限定ルール、バックグラウンドの時間制限）と、2.1.285〜2.1.287（`plugin configure`、`.mcpb`、`allowedProviders`、managed settings の読み取りエラーの境界、`prompt_text`、`bareElicitationCapability`、`__proto__`）を追加し、2.1.288 以上を推奨下限の候補として示した（LTS とは書かない）。
  - [Codex ガイド](docs/codex/README.md#codex-cli-016002026-10-01)に 0.160.0 を追加し、[信頼性設計](docs/dev-methods/agent-reliability.md#5-冪等性重複実行外部副作用の扱い)・[プラグインの可搬性](docs/dev-methods/plugin-portability.md#instruction-ファイルは別のエージェントにも読まれる)・[ハーネス](docs/dev-methods/harness.md)・[最新動向](docs/trends.md)に要約を追加した。各一次情報を2026-10-08に確認した。

- **2026-10-08** mattpocock/skills の新規 Skill 3 件を反映（#233）。
  - [mattpocock/skills 解説](docs/dev-methods/mattpocock-skills.md#新規-skill-の使い分け2026-10-05-追加分)に、`implement-spec`（仕様全体を統合ブランチへ、タスクグラフの frontier ごとにサブエージェントで並列実装）・`retro`（セッション後の環境改善）をユーザー呼び出しへ、`pr`（Summary / Evidence / Merge Danger の PR 本文の型）をモデル呼び出しへ追加した。
  - 推奨ワークフローに `implement-spec`・`pr`・`retro` を加え、`implement` との使い分けと注意点の表を追加した。
  - `scripts/known-files.json` の `mattpocock_skills` に 3 件を追加した。upstream の SKILL.md と README を2026-10-08に確認した。

- **2026-10-08** Claude Code 2.1.292 の Windows・UNC パスの権限修正と共有フォルダの運用を追加（#239）。
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md#共有フォルダと-windows-のパスを扱う前に--21292-の修正)に、2.1.292 の 4 つの修正（UNC パスの読み取りで確認が飛ばされていた問題、8.3 短縮名などの別表記での `rm -rf`、読み取り中のリンク差し替え、途中で現れた sandbox の読み取り拒否パス）を、ずれていた範囲と影響を受けやすい使い方の表にした。
  - ローカル・UNC・ドライブ割り当て・シンボリックリンク / ジャンクション・Windows の別表記を区別し、公式の扱い（UNC は確認が出る・working directory に追加できない・ドライブに割り当てて `--add-dir`、リンクは両方のパスで判定）を整理した。
  - 共有フォルダを使う前の確認（版・範囲・deny ルール・層の区別）と、ダミー文書だけを使う検証表を追加した。2.1.292 を LTS や安全性の保証とは書かなかった。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#共有フォルダを読ませる前に4-つの層を別々に確認する)・[生成AIを業務で安全に使う](docs/business/safety.md#情報の取り扱い)・[最新動向 12 節](docs/trends.md#12-skill--plugin-のセキュリティ)に要約と導線を追加した。公式の release と Permissions / Sandboxing を2026-10-08に確認した。

- **2026-10-08** Claude Code の自然言語フックの検証と 2.1.294 の修正を追加（#238）。
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md#フックの種類--誰が判定するか)に、5 種類のフック（`command` / `http` / `mcp_tool` / `prompt` / `agent`）の判定主体、`prompt` / `agent` の応答（`ok` / `reason` / `impossible`）、対応イベント、イベントごとの `ok: false` の意味、`agent` フックが Experimental である点を整理した。
  - 2.1.294 の「命令文のフックがブロックすべき操作を通していた修正」と「Stop / SubagentStop の早期終了の改善」を別の変更として説明し、`echo` だけを使う無害な検証例、Stop の連続継続の上限（8 回）、`stop_hook_active` を加えた。
  - 出力の破損・タイムアウト・モデルのエラー時の挙動は公式に記載がなく未確認と明記し、2.1.288 のフック起動の修正とは別の問題として区別した。
  - [評価](docs/dev-methods/evals.md#フックを変更したら許可拒否継続終了を測る)に許可・拒否・継続・終了の評価表を、[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#自然言語の判断と強制する制御を分ける)と[最新動向 12 節](docs/trends.md#12-skill--plugin-のセキュリティ)に要約を追加した。公式の Hooks reference と 2.1.294 の release を2026-10-08に確認した。

- **2026-10-08** Copilot の local sandbox の GA（2026-10-07）を反映（#237）。
  - [Copilot ガイド](docs/copilot/README.md#copilot-の-local-sandboxga)の Copilot app 向け Public Preview の節を、CLI・app・Agent Host を使う VS Code を対象とする GA の内容へ書き換えた。MXC、モデルの実行とツールの隔離の分離、CLI（`/sandbox enable`）と app の有効化・制御範囲の差、credential のプレースホルダーとプロキシ、MCP / LSP の扱い（リモート MCP は対象外）、OS が強制できないときの挙動、`sandbox.enabled` / `sandbox.failIfUnavailable` による必須化、OS 要件と限界を整理した。
  - VS Code の Agent Host は変更ログにあり、公式の概念ページには記載がない点、設定の優先順位の全体像や cloud agent・remote host・Dev Container への適用が未記載である点を明記した。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#実行場所ごとの隔離境界を分ける)の比較表で local / cloud sandbox の行を更新し、[ハーネス](docs/dev-methods/harness.md#モデルの実行とツールの隔離は別の層--copilot-の-local-sandbox2026-10-07-ga)と[最新動向 12 節](docs/trends.md#12-skill--plugin-のセキュリティ)に要約を追加した。公式の変更ログと概念ページを2026-10-08に確認した。

- **2026-10-08** Copilot CLI のローカルモデル（Ollama）の発見と offline mode の違いを追加（#236）。
  - [Copilot ガイド](docs/copilot/README.md#ローカルモデルを使う--ollama-の発見と-offline-modecli-1094-0)に、CLI 1.0.94-0 の `/model` による発見・追加の最小手順（事前準備、provider / endpoint の確認、Add and use / Add without switching）とモデルの要件を追加した。
  - モデルの選択・送信先・offline mode（`COPILOT_OFFLINE=true`）・telemetry を別の設定として表にし、構成ごとの送信先を整理した。offline mode でもリモート provider へは送られる点を明記した。
  - 対象プラン・組織ポリシー、BYOK 時の GitHub 認証の要否、offline mode が MCP 等をどこまで止めるかは公式に記載がなく、未確認として明記した。intelligent routing は発表段階として扱った。
  - [生成AIを業務で安全に使う](docs/business/safety.md#外部への送信とファイルの保持)・[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#ローカルモデルofflinetelemetry-は別の境界)・[最新動向 12 節](docs/trends.md#12-skill--plugin-のセキュリティ)に要約と導線を追加した。公式の変更ログと BYOK ドキュメントを2026-10-08に確認した。

- **2026-10-08** GitHub Copilot の HydraFusion（2026-09-30、Research preview）と Dynamic workflows（2026-10-01、Public preview）を追加。
  - [Copilot ガイド](docs/copilot/README.md#複数のモデルエージェントを組み合わせる--hydrafusion-と-dynamic-workflows)に、両者の違い（組み合わせるもの・手順を決める主体・状態・対象）の比較表を置いた。
  - HydraFusion は Single / Cascade / Critique の実行パターン、有効化（`chat.copilot.hydraFusion.enabled`）、対象プラン、プレビュー機能ポリシーと model policy、課金（各モデルの通常単価・Auto 割引なし・credits 増の可能性）、破棄された下書きの編集が戻らない注意を整理した。データの保持・学習利用は公式に記載がないため推測で書かなかった。
  - Dynamic workflows は autopilot・`/fleet` との違い、extension としての置き場所、`copilot workflow run`、一時停止・再開・中止、上限（優先順位と「おおよそ」である点）、権限の引き継ぎ・`workflow run` が確認を出さない点・extension のコードが権限確認の外で動く点を明記した。対象プランは変更ログと概念ページで記載が異なるため両方を示した。
  - [マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md#copilot-の-hydrafusion-と-dynamic-workflows2026-09-3010-01)で supervisor / peer の分類に当てはめ、[最新動向 10 節](docs/trends.md#10-aiエージェントの実行基盤ハーネス)に要約を追加した。

- **2026-10-06** GitHub Copilot の Computer Use（2026-10-01、Public Preview）を追加。
  - [Copilot ガイド](docs/copilot/README.md#computer-use--デスクトップアプリを操作するpublic-preview)に、対象（CLI / app、macOS / Windows のローカルセッション）、既定で無効、`/computer on` / `show` / `off`、managed settings による無効化を整理した。
  - 承認は permission mode に従い、「Always allow」が以降のセッションと同じコンピューターの Copilot app に引き継がれること、`deny` ルールが優先されること、機密アプリで「Always allow」を避ける公式の推奨を明記した。
  - 公式ドキュメントの使いどころ（API・MCP・CLI を優先）、限界とリスクを整理した。モデルへ送られるデータの範囲と「Always allow」のリセット手順は公式から確認できなかったため、推測で書かず公式ドキュメントへ誘導した。
  - [最新動向 6 節](docs/trends.md#6-computer-use--browser-use)に Codex / ChatGPT・Copilot・OpenAI Agents API の比較表を追加し、[外部操作の手段の選び方](docs/dev-methods/tool-selection.md#6-computer-use--api-のない-gui-と最終画面確認)へ GitHub の位置づけを追記した。

- **2026-10-05** Claude Code の Mods を新規ページで解説し、Copilot code review の API 対応・`Balanced` 既定化とモデル廃止を追記。
  - [Claude Code の Mods](docs/claude-code/mods.md)を新設し、mod と settings hook・Skill・MCP の違い、動く場所（描画が見えるのは端末とデスクトップだけ）、`claude plugin validate` の `hooks:` / `calls:` による導入前の確認、`allowManagedModsOnly`・`disableAllHooks`・policy mod による組織での止め方、2.1.287〜2.1.289 の変更を整理した。公式ドキュメントと変更ログを2026-10-05に確認した。
  - mod が sandbox の外で利用者の権限で動くこと、`ask` ルールを上書きし得ること、`deny` ルールが mod 自身の `$.fs` / `$.process` を止めないこと、`disableAllHooks` が managed の `PreToolUse` も止めることを明記した。「You should know」は既定で無効で、利用可否がプラン・組織・テレメトリに依存する点も分けた。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#実行コードを持つ拡張--claude-code-の-mods)、[Claude Code 入口](docs/claude-code/README.md)・[カスタマイズ機能](docs/claude-code/basics.md#プラグイン)、[最新動向 12 節](docs/trends.md#12-skill--plugin-のセキュリティ)から導線を追加した。
  - [Copilot ガイド](docs/copilot/README.md#2026-09-28-から-default-は-balanced-を使う)で、`Default` が `Balanced` を使う変更を「予定」から「2026-09-28 から実施済み」へ改め、REST / GraphQL API からの review 依頼（2026-10-02、一般提供）と、API・approval・effort を分けた確認事項を追加した。API のエンドポイント名などは公式変更ログから確認できなかったため、未確認として明記した。
  - [Copilot のモデル廃止](docs/copilot/README.md#モデルの廃止--2026-10-02-実施分と-2026-10-19-予定分)に、2026-10-02 実施分（Gemini 3.5 / 3.6 Flash・Kimi K2.7 Code・Claude Opus 4.7）と 2026-10-19 予定分（Gemini 3.7 Flash・GPT-5.5・GPT-5.4・GPT-5.4 mini・GPT-5 mini・Grok 4.5）、代替モデル、管理者の model policy による分岐を追加した。

- **2026-10-02** Codex CloudとSecurity Cloudの導入・運用を追加（#227）。
  - [Codex Cloudガイド](docs/codex/cloud.md)を新設し、環境の準備・Publish・Republish、新規／既存タスク、network secret・接続先・共有範囲を整理した。
  - Security Cloudの単発scan・commit監視・検証証拠・修正案からdraft PRまでを説明し、Research Previewとローカルplugin／Legacy環境の違いを明記した。
  - [Codex入口](docs/codex/README.md)、[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md)、[最新動向](docs/trends.md)とREADMEから導線を追加した。

- **2026-10-01** ChatGPTのdots・Team Tasksを個人のScheduled tasksと比較（#226）。
  - [Codexガイド](docs/codex/README.md#個人の定期作業dotsteam-tasksを選ぶ)に実行主体、入力文脈、接続権限、共有範囲、段階的提供、初回確認、停止操作を追加した。
  - [ユースケース集](docs/business/use-cases.md#継続する案件確認とチームの週次報告)に案件確認・週次報告の説明用テンプレートを追加し、[信頼性設計](docs/dev-methods/agent-reliability.md#7-pause--resume--cancel--rollback)に主タスク・委譲・次回起動を分けて停止する確認を補足した。

## 2026-09

- **2026-09-30** OpenAI関連エージェントの9月末更新を反映
  - **[AI エージェントの実行基盤](docs/dev-methods/harness.md#agents-apiでブラウザを操作する2026-09-29)** — 9月29日追加のAgents API Computer Use（Official / Public Beta）について、OpenAI-hosted browser、network policy、origin承認、サインイン、操作ごとの確認とsession後の検証を分けた。APIの米国データ所在地とZDR非対応も公式overviewに基づき明記した。
  - **[マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md#responses-apiのmulti-agent2026-09-29)** — Responses API Multi-agent（Official / Beta）のGPT-6.1 Sol対応、ベータ指定、同一request内のmodel / tools共有、function toolの処理、compactionと非対応パラメータをAgents API / Agents SDKと区別した。
  - **[Codex ガイド](docs/codex/README.md#gpt-61-sol-と-codex-cli-01580159-系2026-09-29)** — Codex / ChatGPT WorkのGPT-6.1 Sol、CLI 0.158〜0.159.2のMCP・WebSocket認証、opt-inのsteer、モデルカタログ、Windows修正を追加した。実際の利用可否はplan・client・workspace設定に依存する。
  - OpenAI Docsの[API changelog](https://developers.openai.com/api/docs/changelog)、[Agents API Computer Use](https://developers.openai.com/api/docs/guides/agents-api/tools/computer-use)、[Responses Multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent)、[ChatGPT & Codex changelog](https://learn.chatgpt.com/docs/changelog)を2026-09-30に確認した。

- **2026-09-29** MCP ツールの契約設計を追加
  - [MCP ツールの契約設計](docs/dev-methods/mcp-tool-contracts.md)を新設。架空の Issue 管理サービスを例に、`inputSchema` / `outputSchema`、`structuredContent`、実行エラー、読み取りと更新の分離、重複実行の防止を、MCP 2026-07-28 版の公式仕様に沿って整理した。
  - 注釈は強制的な安全制御ではないこと、クライアントの実行前確認とサーバーの認可は別であることを明記。Inspector での確認項目と README の導線を追加し、[外部操作の手段の選び方](docs/dev-methods/tool-selection.md)に残っていた旧版仕様の承認表現を現行版に合わせた。

- **2026-09-28** 作業中のエージェントへの指示の出し分けページを追加
  - **[作業中のエージェントへの指示の出し分け](docs/dev-methods/agent-commands.md)を新設** — nwiizo 氏の記事「Codexを使うなら、/goalとサイドチャットを押さえておきたい」（2026-09-27）を出発点に、実行中に送る文章を steer・queue・サイドチャットの 3 種類に分け、Claude Code・Codex CLI・GitHub Copilot CLI のキー操作とコマンドを比較した。
  - **ツール間で逆になる操作を明記** — `Enter` と `Ctrl+Enter` の意味がツールごとに違うこと、Claude Code の `Enter` はキューでもツールの切れ目で同じターンに渡ることを整理した。サイドチャットはツールの有無と見える文脈、`/goal` は完了の判定方法・止まる条件・権限の扱いで比べた。
  - **完了条件の書き方と確認項目を追加** — 終了状態・確かめ方・守る条件・止まり方の 4 要素、段階の分け方、テストの期待値を変えて通していないかの確認を載せた。Copilot CLI の autopilot 継続回数の既定値が公式文書間で食い違う点も記録した。各社の公式文書は 2026-09-28 に確認。[ループエンジニアリング](docs/dev-methods/loop-engineering.md)と README に導線を追加した。

- **2026-09-27** Claude Code 2.1.283・Copilot CLI 1.0.87 / 1.0.88 など2026-09-25〜09-27の動向を反映（#218）
  - **auto mode が開始モードになる範囲の拡大を整理** — 2.1.283 から、設定がなければ対話型のターミナルと VS Code 拡張のセッションが auto mode で始まる対象に、Enterprise・Claude API・Bedrock・Google Cloud・Foundry が加わった。組織として止める `disableAutoMode`、既定を決める `defaultMode`、VS Code 拡張での判定順、classifier のトークン計上を[Claude Code](docs/claude-code/basics.md#auto-mode-が既定の開始モードになる範囲--21283)へ記載した。
  - **新モデルを検証前に使わせない設定を追加** — `availableModels` の前方一致で後続版が許可される仕組みと、managed 専用の `availableModelsMatch: "exact"`・`deniedModels`、古い版で無視されるため `requiredMinimumVersion` を併用すること、cloud session とクラウドプロバイダで配布経路が違うことを[Claude Code](docs/claude-code/basics.md#新しいモデルを検証前に使わせない--availablemodelsmatch-と-deniedmodels)に整理し、[Copilot ガイド](docs/copilot/README.md#2026-09-22-の新モデル--copilot-経由の利用条件)から導線を付けた。
  - **Copilot CLI の統制漏れの修正を追加** — 1.0.88 より前は `copilot --acp`・`--ahp-host`・`--server` のセッションに managed の MCP・permission・plugin policy が適用されていなかったことと、1.0.87 の空の `strictKnownMarketplaces`・Auto routing tier の既定を[GitHub Copilot ガイド](docs/copilot/README.md#copilot-cli-の別経路にも-managed-settings-が効く--1087--1088)と[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#実行する操作を-deny--ask--allow-に分ける)へ記載した。
  - **モデル更新時の prompt-audit を追加** — `/claude-api prompt-audit`（2.1.221〜）と `/doctor prompt-audit`（2.1.283〜）の対象を分け、公式手順書の原則（対象モデルを先に決める、提案 diff と同意、何も見つからなければ変えない、削除は仮説）と残すべき記述を[Skill / エージェントの評価](docs/dev-methods/evals.md#モデルの更新も変更として扱う--prompt-audit-で点検してから測る)に整理した。点検は eval の代わりにならないことも明記した。
  - **監査・観測の変更を反映** — Compliance API の Claude for Microsoft 365（ベータ終了）・Claude in Chrome（Beta）のセッション取得と、Activity Feed がファイル名・タイトルを返さなくなった変更（過去分にも適用）を[Claude Code](docs/claude-code/basics.md#導入時に確認すること)へ、`OTEL_LOG_TOOL_CONTENT` の記録範囲に MCP・WebFetch・WebSearch の出力が加わったことを[ハーネス解説](docs/dev-methods/harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions)へ追加した。managed `sandbox` の fail-closed、Skill deny rule の適用範囲、`plugin validate` の厳格化、Windows PowerShell tool の削除範囲の修正も記載した。
  - **`skills` CLI 1.5.24〜1.7.0 を反映** — TTY なしで確認が必要なときの非ゼロ終了、`add --json`、コミット SHA を ref に指定した導入を[skills.sh ガイド](docs/dev-methods/skills-sh.md)へ追加し、[Skills 最新動向](docs/trends.md#5-つの仕組みの比較)の比較表の「バージョン固定」を、`update` との関係が未文書化であることと併せて更新した。
  - Anthropic・GitHub・Vercel の公式 changelog / ドキュメントを2026-09-27に確認し、[Skills 最新動向](docs/trends.md)の12・15節とREADMEの「最近の更新」を同期した。

- **2026-09-27** エージェントの記憶基盤の比較ページを追加（#215）
  - **[エージェントの記憶基盤](docs/dev-methods/agent-memory.md)を新設** — GBrain・Mem0・Graphiti / Zep・Letta と、境界確認のための AnythingLLM・Open WebUI を、記憶層・時系列ナレッジグラフ・記憶を持つ実行基盤・RAG アプリの 4 カテゴリに分け、主用途・データモデル・記憶の更新・検索・LLM 依存・MCP・ローカル運用・コスト・マルチユーザー・権限・運用負荷・ライセンスで比較した。
  - **調査で分かった前提の変化を反映** — Letta の旧 API server は archive へ移り、現行は記憶を持つ実行基盤の Letta Code であること、Mem0 の公式 MCP サーバーはホスト型であること、AnythingLLM・Open WebUI は MCP を使う側であることを明記した。ベンチマークの数値は測定条件が違うため横並びにしない。
  - [オントロジー](docs/dev-methods/ontology.md#形式的な定義を作らない選択肢--gbrain)の GBrain の説明を、共有ブレインの構成と README が示す信頼境界に合わせて更新し、[Skills 最新動向](docs/trends.md#11-エージェントに渡す知識オントロジー)と README に導線を追加した。各 README と公式ドキュメントは 2026-09-27 に確認。

- **2026-09-27** Copilot Sandbox・Claude MCP拡張・Codex 0.157など2026-09-19〜09-26の動向を反映（#214）
  - **実行場所ごとの隔離境界を整理** — Copilot appのlocal sandbox（Public Preview）、VS Code 1.139のSSH / Tunnel / WSL上のDev Container session、Copilotのcloud sandbox、Codex CLI 0.157.0のredirect後・通信中にも効くnetwork policy、Claude Codeのsandboxを、実行場所・強制主体・設定単位で[比較](docs/dev-methods/skill-security.md#実行場所ごとの隔離境界を分ける)した。
  - **Copilotの管理者向け期限と検証を追加** — 新機能のglobal default policyは2026-10-22からUnconfiguredの項目に適用され、明示設定とPreviewのopt-inは保持されることを[GitHub Copilot ガイド](docs/copilot/README.md#新機能の既定ポリシー--2026-10-22-から適用)へ記載。managed settings validatorの検証対象と再確認手順も追加した。
  - **Claudeのtool追加とmanaged policyを整理** — Claude Platformのinline tools（Beta）と`mcp_tool_listing`による一覧の固定、Claude Code 2.1.280〜2.1.282のMCP description上限・URL-mode elicitation・`plugin validate`のMCP検査・setting sourceの伝播・managed settingsの優先を[Claude Code](docs/claude-code/basics.md#managed-settings-を下位の設定で弱められない変更)と[プラグインの可搬性](docs/dev-methods/plugin-portability.md#tool-一覧の固定と構成の検証はクライアントごとに違う)へ反映した。
  - **Codex CLI 0.157.0のsession継続を追加** — background serverの自動起動、`f`によるfork、remote / background-server sessionでの`/import`を[Codex ガイド](docs/codex/README.md#codex-cli-0157--通信中も効く-network-policy-と-session-の継続)に追加し、`/import`の旧制約の記述を更新した。会話の継続とcredential・承認・workspace trustの継続を[ハーネス解説](docs/dev-methods/harness.md#定義の可搬性と実行コンテキストを分ける)で分けた。
  - **memory・指標・診断を品質評価と区別** — agentic autofixのCopilot Memory利用を[長時間タスクの信頼性設計](docs/dev-methods/agent-reliability.md#学習する-memory-を-checkpoint-と混同しない)で可変コンテキストとして扱い、PRレビュー段階の`pull_request_review_times`を[評価ページ](docs/dev-methods/evals.md#pr-のレビュー待ち時間を品質スコアと混同しない)へ、Claude cache diagnosticsのGAとhook出力のOTel計測をハーネス解説へ追加した。
  - GitHub、Microsoft、Anthropic、OpenAIの公式release notes / changelogを2026-09-27に再確認し、[Skills 最新動向](docs/trends.md)とREADMEの「最近の更新」を同期した。

- **2026-09-23** エージェント生成PRのマージ後品質の読み方を追加（#208）
  - [Skill / エージェントの評価](docs/dev-methods/evals.md#コーディングエージェントはマージ後も測る)に、2026-09-12公開プレプリントの90日revert、変更行あたりの後続commit、security smell、人間のレビュー数を母数と定義つきで整理した。
  - タスク割当・PRサイズ・言語・静的解析・revert検出の限界を明記し、製品ランキングや因果効果として扱わない。[コーディングエージェント比較](docs/dev-methods/coding-agents.md#乗り換えるときに見る軸)、[Skills 最新動向](docs/trends.md#15-skill--エージェントの評価evals)、READMEを同期した。

- **2026-09-23** Claude Opus 5.5・GPT-6 Sol / Luna と Codex CLI 0.156 系を追加（#207）
  - Anthropic・OpenAI Docs・GitHub の公式発表を確認し、[Claude Code](docs/claude-code/basics.md)、[Codex](docs/codex/README.md#gpt-6-sol--luna-と-codex-cli-0156-系)、[GitHub Copilot](docs/copilot/README.md#2026-09-22-の新モデル--copilot-経由の利用条件)で提供場所とプランを分けた。
  - Codex CLI 0.156.0 の agent command center / worktree session と UI・音声・利用分析、0.156.1 のモデルピッカーを区別した。価格の固定値や異なる測定条件のベンチマーク順位は載せず、[Skills 最新動向](docs/trends.md)と README を同期した。

- **2026-09-23** JetBrains 1.18.0 のエージェント制御を追加（#206）
  - **[GitHub Copilot ガイド](docs/copilot/README.md#jetbrains-1180--エージェントの承認共有設定mcp)** に assisted approvals（Public Preview）、組織共有 Skill / instructions、組み込み GitHub MCP Server の切り替えとツール別設定、Codex plan mode、メッセージ再編集時の巻き戻し、リモート環境の inline chat 非表示を整理した。
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md#実行する操作を-deny--ask--allow-に分ける)では assisted approvals、enterprise managed permissions、managed sandbox と MCP allowlist の制御面を区別した。GitHub 公式の 2026-09-22 発表を確認し、[Skills 最新動向](docs/trends.md#12-skill--plugin-のセキュリティ)と README の「最近の更新」を同期した。

- **2026-09-23** Copilot appのOpenTelemetry実行トレースを追加（#205）
  - **[ハーネス解説](docs/dev-methods/harness.md#動かした後に何が見えるか--opentelemetry-genai-semantic-conventions)へCopilot appを追加** — Enterprise managed settingsからのOTel exportを、個別sessionのmodel / tool呼び出しを追うtraceとして整理し、日次・28日単位のusage metrics APIと分けた。
  - **[GitHub Copilot ガイド](docs/copilot/README.md#copilot-app-の-opentelemetry-実行トレース)に管理者向け導線を追加** — prompt・response・tool 引数の本文は既定で除外され、`captureContent`を有効にする場合は監視基盤への露出を確認する。2026-09-23時点でmanaged settingsリファレンスの対象表記が発表より遅れている点も記録した。
  - GitHub公式発表・OTel概念文書・managed settingsリファレンスを確認し、[Skills 最新動向](docs/trends.md#10-aiエージェントの実行基盤ハーネス)とREADMEの「最近の更新」を同期した。

- **2026-09-23** Skillの選択と手順遵守を分ける評価方法を追加（#204）
  - **[Skill / エージェントの評価](docs/dev-methods/evals.md#skill-を選べたか手順を守れたかを別々に測る)へAWSのSkill評価器を追加** — Strands Evalsの記録済みtrajectoryとAgentCore EvaluationsのOpenTelemetry traceを入力に、選択の二値判定と手順遵守の5段階判定を分けた。
  - 呼ぶべきSkillが未起動ならjudge型評価器は結果を返さないため、Strands Evalsの決定論的な`SkillInvoked`を併用する条件を明記。結果なしとスコア0、Skillの選択失敗と手順抜けを区別する。
  - AWS公式記事・Skill evaluatorsドキュメントを2026-09-23に確認し、[Skills 最新動向](docs/trends.md#15-skill--エージェントの評価evals)とREADMEの「最近の更新」を同期した。

- **2026-09-22** ヘッダーの必須項目「実行環境」の欠落を全ページで解消
  - **[mattpocock/skills](docs/dev-methods/mattpocock-skills.md)へ`実行環境: CLI（ターミナル）`を追加** — 導入が`npx skills@latest add`・`/plugin install`・`claude plugins install`のいずれもターミナル起点であることに合わせた。
  - **[Anthropic 公式スキル](docs/claude-code/official-skills.md)へ`実行環境: Chat UI / CLI`を追加** — Claude.aiとClaude Codeの双方が対象であることを明示した。
  - CONTRIBUTING.mdが必須としているヘッダー形式（`対象ツール ｜ 実行環境 ｜ 対象読者 ｜ 最終更新`）に対し、`docs/`配下で`実行環境`が欠けていた残り2ページを揃えた（#202で`superpowers.md`を修正した際の積み残し）。これで`docs/`配下の全ページがヘッダー形式を満たす。

- **2026-09-22** superpowersのセッション事後診断スキル`diagnosing-superpowers`を追加（#201）
  - **[obra/superpowers](docs/dev-methods/superpowers.md)のデバッグカテゴリへ`diagnosing-superpowers`を追加** — セッションのトランスクリプトを読み、問題の特定 → セッション特定 → 7観点の並列分析 → 報告という流れで、何が起きたかを`path:line`の引用付きで報告するスキルとして整理した。
  - **「報告までを担い、superpowersの不具合は断定しない」という境界を明記** — 修正の要否はIssueをトリアージする側が判断すること、引用のない指摘や記憶に基づく数値を採用しないこと、セッションファイルは読み取り専用であることを記載した。
  - バンドルのアーカイブ化とIssue起票が利用者の承認を必要とすること、scrubしても見落としはあり得るため共有前に中身を確認する必要があることを注意書きとして追加した。
  - スキル件数の固定表記は自動検証できないため本文から外し、カテゴリ分類の記述に変更した。`scripts/known-files.json`の`superpowers_skills`とREADMEの「最近の更新」も更新した。

- **2026-09-22** IntelliJ IDEAでのJava / Kotlin開発規約を追加（#200）
  - **[Instructions 一覧](docs/copilot/instructions.md#java)のJavaセクションへ`intellij-java-kotlin.instructions.md`を追加** — Gradle / Mavenのビルド設定をソース・オブ・トゥルースとし、IntelliJのProject Structureだけで依存やコンパイラオプションを設定しない方針を整理した。
  - **IDEのグリーンをCIの代替にしない点を主なルールとして記載** — CIと同じラッパー・タスク・プロファイルをコマンドラインで実行して検証すること、プロジェクトSDK・言語レベル・Gradle JVM・MavenのJDKをビルド設定に合わせることを追記した。
  - 意味論的リファクタリング（Rename / Move / Change Signature / Safe Delete）の優先、`.idea/workspace.xml`やローカルSDK絶対パスを持ち込まないバージョン管理の衛生、有料版IntelliJ機能や追加プラグインを前提にしない制約を記載した。
  - `scripts/known-files.json`の`instructions`を202件へ更新し、`docs/copilot/instructions.md`とREADMEの件数表記、READMEの「最近の更新」を合わせた（`python3 scripts/check_catalog_counts.py`が通ることを確認）。

- **2026-09-20** Claude Code・VS Code Agent Host・Codex MCP本人確認など2026-09-12〜09-19の動向を反映（#198）
  - **Claude Code 2.1.271〜2.1.277の読み込み・権限境界を整理** — `AGENTS.md`は`CLAUDE.md`不在時だけのfallback、`omitClaudeMd`でもmanaged policyは残る、claude.ai Skills / Plugins同期には個別opt-outがあることを追記した。`allowed_domains`は1コマンド限定、`--accept-command <sha256>`はJSONで表示したPlugin commandだけを承認し、読み取れない`managed-mcp.json`はfail-closedになることをセキュリティページへ反映した。
  - **VS Code 1.138のAgent Host・Dev Container・Codex session継続を追加** — AHPベースの専用process、対応Dev ContainerとDocker、ChatGPT appからVS Codeへのhandoff後にbuilt-in / extension / MCP toolsへtool surfaceが変わる境界を整理した。AutomationsはPreview / 段階展開のままで、`.automation.md`が運ぶportable definitionと、運ばないworkspace / provider / model / permissions / historyを分けた。
  - **Codex CLI 0.155.0のTouch IDをMCP current-user verificationとして整理** — OAuth identity、tool permission、action approval、current-user verificationの4層を分け、対応Macのlocal TUIという範囲、expired OAuth診断、approval evidence、daemon restart後のthread / goal recovery、sandbox hardeningを追記した。
  - **観測・長時間運用を補強** — Copilot CLI customization metricsのtop 5 / distinct count、privacy label、MCP接続試行、PluginとSkillの重複を記載した。Claude Messages APIの`compact-2026-09-04` betaはsigned block / keep-tailをアプリ側で管理する仕組みとして、OpenAI Agents APIのmanaged compactionと分離した。Claude CodeのMCP startup wait、managed settings OTel event、scheduled task / worktree修正も信頼性設計へ反映した。
  - Anthropic、Microsoft、GitHub、OpenAIの公式release notes / docsを2026-09-20に確認し、各詳細ページ、`docs/trends.md`、READMEの「最近の更新」を更新した。

- **2026-09-18** Google Cloud Developer Pluginを可搬性の実例へ追加し、Googleの配布形態を訂正（#193）
  - **[プラグインの可搬性](docs/dev-methods/plugin-portability.md)の実例表へ `google-cloud-developer` を追加** — ルートの `plugin.json` がAgent Plugins 1.0.0の正式な`$schema`を持ち、`skills/`とDeveloper Knowledge MCP用の`mcp.json`を束ねる可搬形式であることを確認した。
  - **Skill単体とPluginを区別** — `google/skills`全体を「`plugin.json`を持たないSkill集」としていた旧記述を訂正し、`skills/`のSkill単体と`plugins/`のPluginを併用する現行構成へ更新した。
  - `.codex-plugin/plugin.json`と`.claude-plugin/plugin.json`はクライアント固有のメタデータであり、可搬性の判定はルートの標準マニフェストで行うことを明記した。
  - Google Cloud公式発表と`google/skills`の現行ファイルを2026-09-18に確認し、`docs/trends.md`の要約とREADMEの「最近の更新」も更新した。

- **2026-09-18** OpenAI Agents APIをマネージドハーネスとして整理（#194）
  - **[AI エージェントの実行基盤](docs/dev-methods/harness.md)へAgents APIを追加** — OpenAI管理のCodexハーネスがdurable session、orchestration、context compaction、recoveryを担い、application serverとenvironmentは別の責任を持つことを整理した。
  - `none` / `openai_hosted` / `self_hosted`を比較し、managed APIの利用がsandbox、network、secret、tool権限の設計を不要にしないことを明記した。
  - **Codex製品、Agents API、Agents SDK、Codex SDK / app serverを分離** — 利用者向け製品、managed API、workflow library、Codexプロセスの組み込みという入口の違いを`docs/codex/README.md`にも反映した。
  - tools、multi-agent、artifact、model / tool / containerの料金区分と、Public BetaであることをOpenAI公式ドキュメントとAPI changelogで2026-09-18に確認した。
  - `docs/dev-methods/multi-agent.md`と`docs/trends.md`へ要約と相互リンクを追加し、READMEの「最近の更新」を5行に保った。

- **2026-09-18** エージェント評価を改善・A/B test・昇格へつなぐループを追加（#195）
  - **[Skill / エージェントの評価](docs/dev-methods/evals.md)へObserve → Evaluate → Recommend → Validate → Experiment → Promote / Roll backを追加** — 各工程の問い、成果物、人が止める地点をベンダー横断の形で整理した。
  - evaluatorが誤っていれば誤った目標を最適化すること、production traceの同意・個人情報・保存期間、既知case以外の非退行条件も確認することを明記した。
  - **Amazon Bedrock AgentCore OptimizationをAWS固有の実装例として追加** — system prompt / tool descriptionのrecommendation、versioned configuration bundle、offline batch evaluation、AgentCore Gatewayによるlive A/B testを整理した。
  - recommendation、batch evaluation、A/B testはGA、failure / intent / trajectory insightsはPreviewとして、AWS公式発表の機能境界を分けた。Configuration bundlesは単独の状態が明記されていないため`—`とした。
  - AWS公式ドキュメント、GA発表、AWS Machine Learning Blogを2026-09-18に確認し、`docs/trends.md`の要約とREADMEの「最近の更新」も更新した。

- **2026-09-18** エージェントのOAuth同意とsession bindingを整理（#196）
  - **[AIエージェントのID・認可・委任権限](docs/dev-methods/agent-identity.md)へOAuth consentとsession bindingを追加** — end user、agent / Gateway、downstream providerを分け、grantを同意した利用者・sessionへ結びつける流れを整理した。
  - primary IdPでの認証、provider scopeへの同意、session binding、token vault、失効・再同意、監査を別工程として示し、browser・IDE・prompt・ログへtokenを露出させない境界を追加した。
  - **OAuth consentとper-action approvalを分離** — 接続scopeへの同意を、個々の送信・公開・削除・購入の承認として扱わない注意を`docs/dev-methods/skill-security.md`にも追加した。
  - AgentCore Consent PortalをAWS固有の実装例として扱い、primary OIDC IdPとGitHub / Slack等のoutbound provider、Gateway JWT authorizer、CloudTrailの役割を整理した。公式発表にGA / Previewの明記がないため状態は`—`とした。
  - AWS公式発表・ドキュメント・Machine Learning BlogとMCP Authorization仕様を2026-09-18に確認し、`docs/trends.md`の要約とREADMEの「最近の更新」も更新した。

- **2026-09-18** Spec Kit・OpenSpec・BMAD Method・Kiro Specsの選び方を比較（#197）
  - **[仕様駆動開発（SDD）](docs/dev-methods/spec-driven.md)を4者比較へ拡張** — process harness、change-oriented spec framework、Agile AI-driven SDLC方法論 + Skills / Agents、Kiro製品組み込み機能という提供形態を分けた。
  - feature / change / intent / epic / project / bugという開始単位、成果物とsource of truth、human approval gate、archive / convergence / regression preventionを同じ粒度で比較した。
  - **OpenSpecのchange deltaとmain specsへのarchive merge、BMADのwork-sizeに応じたplanning path、KiroのRequirements-First / Design-First / Quick / Bugfixを個別に整理**した。
  - 小規模変更、brownfieldの継続的な仕様管理、複数epic / teamを含むSDLC、Kiro利用者の4例で選び方を示し、Spec Kitのagent横断processとAI-DLCの別系統のライフサイクル実装も接続した。
  - 4者の公式ドキュメントとrepositoryを2026-09-18に確認し、`docs/trends.md`の要約とREADMEの「最近の更新」も更新した。

- **2026-09-17** evals記事の対象をSkill / Plugin回帰評価と本番エージェント品質評価に整理（#186）
  - **[Skill / エージェントの評価（evals）](docs/dev-methods/evals.md)の対象を明確化** — Skill / Plugin変更時の回帰評価、本番エージェントの品質評価、インフラ・実行時監視を、問い・評価対象・実行時点で分けた
  - **本番評価の選定軸を追加** — response、tool call、session / trajectoryの単位と、on-demand / batch、onlineの違いを整理し、goal completion、応答品質、tool選択・引数、routingを測る最小手順を示した
  - **Amazon Bedrock AgentCore Evaluations（Official / GA）をAWS固有の実装例として追加** — AgentCore外のエージェントも対象にできること、on-demand / batch / online評価、組み込み / custom evaluatorを公式文書で確認し、AWS DevOps Agentとの2層構成を一般機能として扱わない注意を付けた
  - AWS公式ドキュメント、GA発表、AWS Machine Learning Blogを2026-09-17に確認し、READMEの「最近の更新」を5行に保ち、`docs/trends.md`の要約も更新した

- **2026-09-16** OpenTelemetryの転送方式と観測データの用途を分離（#185）
  - **[AI エージェントの実行基盤](docs/dev-methods/harness.md)の比較を更新** — OTLPを転送プロトコル、GenAI semantic conventionsを実行時データの共通スキーマとして分け、OTLP利用が実行トレースを意味するという誤解を避けた
  - Kiroのaccount-level user activity export（Official / GA）を追加し、利用者・client・model別のcredits / messages / conversationsを日次のOTLP Sumメトリクスとして送る仕組みを整理した
  - GenAI実行トレース、Kiro user activity export、Copilot usage metrics APIを、転送・取得方式、データ粒度、答える問い、頻度・権限で比較した
  - Kiro公式changelogとenterprise documentation、GitHub公式のusage metrics情報を2026-09-16に再確認した

- **2026-09-16** 2026-09-28以降に予定されるCopilotポリシーとcode review既定値の変更を追記（#184）
  - **[GitHub Copilot ガイド](docs/copilot/README.md)のeffort levels節を更新** — 組織・リポジトリ設定の `Default` が2026-09-28以降に `Balanced` を使う予定と、`Lite` を維持するための期限前設定を追加した
  - Copilot Chat on github.com、GitHub Mobile、Copilot cloud agentのポリシー統合、統合後の既定有効化、github.comのチャットデータ保持期間が28日からアカウント存続期間へ変わる予定を、現在の仕様から分けて記載した
  - Business / Enterprise管理者が2026-09-28より前に確認する設定、opt outの影響、データ保持・監査方針の確認事項を整理した
  - 公式の「no earlier than September 28th, 2026」を保ち、確認日2026-09-16とロールアウト後の再確認を明記した

- **2026-09-16** Claude Codeのfork型サブエージェントを通常型と区別（#183）
  - **[マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md)のコンテキスト説明を修正** — すべてのClaude Codeサブエージェントが親の会話履歴を引き継がないという断定をやめ、非fork型とfork型を分けた
  - 起動時のコンテキスト、system prompt / tools、model、prompt cache、選ぶ場面を比較表にし、「必要な情報を明示的に渡す」という原則の適用先を非fork型に限定した
  - **[Claude Code のカスタマイズ機能](docs/claude-code/basics.md)と用語を統一** — forkモードが既定で有効でも、定義ファイルから起動する通常型までfork型に変わるわけではないことを明記した
  - Claude Code公式ドキュメントの「How forks differ from other subagents」を2026-09-16に確認した

- **2026-09-15** Kiro Crew 0.6.0 の選択可能な Agent Backend を反映（#182）
  - **[AI エージェントの実行基盤](docs/dev-methods/harness.md)の Kiro Crew 節を更新** — 公開時の Kiro CLI 基本経路と、Claude Code / Codex / KAS も選べる Agent Backend（Preview）を分けた
  - 選択が新規セッションだけに適用されること、共通のセッション制御、Claude / Codex 固有のセキュリティ上の注意を公式情報に基づいて追加した
  - Kiro CLI 経路のアカウント・プランと代替バックエンドの条件を分離し、公式ページで確認できない認証・課金・`.kiro` 設定の継承を断定しない形へ修正した
  - `docs/dev-methods/loop-engineering.md` は料金・権限の要約だけを更新し、詳細をハーネス記事へ集約した

- **2026-09-15** Kiro IDEのCVEを承認境界の事例として追加（#181）
  - **[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md)にCVE-2026-89332を追加** — 細工されたrepository、workspace settingsの変更、Powers registry URLの差し替え、Powers panelからのrequestという順序を整理し、承認画面の表示と副作用の停止を分けて確認する必要性を示した
  - 対象をKiro IDE 0.8.135未満、修正版を0.8.135以上、workaroundなしと記載し、Kiro CLI / Web / Crewや現在のIDE 1.xへ一般化しない範囲を明示した
  - AWS Security Bulletin、Kiro 0.8 changelog、現在のPowers / Permissions公式文書を2026-09-15に確認した
  - `docs/trends.md`には短い要約と詳細ページへのリンクだけを置き、READMEの「最近の更新」を5行に保った

- **2026-09-12** エージェントの権限・定期実行・MCP移行・評価・可観測性を更新（#176）
  - GitHub Copilot の enterprise managed permissions（GA）と JetBrains managed sandbox（Public Preview）、Claude Managed Agents permission policies（Beta）を適用面ごとに整理し、実行時の allow / ask / deny、人の承認、監査、対象外を比較した
  - VS Code 1.137 Automations（Preview）の Manual first run、ローカル process、catch-up、直列実行、権限を追記し、Codex Scheduled tasks・Claude Code `/loop`・Kiro Crew と比較した
  - `codex mcp-server` / `codex-mcp-server` の削除について、外部 MCP 接続は継続すること、app server は JSON-RPC で非互換かつ Experimental であることを移行メモにした
  - Claude Code 2.1.268 の Plugin 管理 JSON 出力と、2.1.269 の `claude plugin eval` を追加し、`plugin validate` の構造検査と挙動評価を分けた
  - Copilot code review の comment 自動 resolve と firewall 内の shell tools、専用 VS Code Agents ウィンドウの usage metrics（GA）を追記し、MCP read-only 制約と OpenTelemetry を別経路として整理した
  - 公式一次情報を 2026-09-12 に再確認し、各機能の GA / Preview / Experimental / Beta と server-side availability を記載した

- **2026-09-11** AI-DLC入門・Plans比較・AI駆動手法の用語整理を分割（#174）
  - **[AI-DLC Workflows — 日本語で試すAI駆動開発ライフサイクル](docs/dev-methods/aidlc-workflows.md) を現行仕様へ更新** — 5フェーズ、対応ハーネス、公式インストーラー、Codexでの導入、日本語での依頼例、実際の対話例、実装先とAWS利用の関係を整理した
  - **[Power Apps PlansがあるのにAI-DLCを使う意味はあるのか](docs/dev-methods/ai-dlc-power-platform.md) を新設** — Power Apps / Power Automate中心ならPlansを先に使い、複数システムや開発ライフサイクル全体を扱う場合にAI-DLCを検討する選定軸と小規模な評価手順を示した
  - **[AI-DLC・AI-PDLC・AI BPRを混ぜずに理解する](docs/dev-methods/ai-driven-lifecycle-terms.md) を新設** — 3つの対象、提供形態、試用可能性を分離し、単一の公式パイプラインとして扱わない構成にした
  - AWSブログ、`awslabs`、`aws-samples`、Microsoft Learnの公式情報と、本ガイドによるPower Platformへの適用案を明示的に区別した。Power Platformとの統合案は実機未検証であり、AWSとMicrosoftの共同公式手順ではないことを明記した
  - `spec-driven.md`と`docs/trends.md`に残っていた旧3フェーズ・旧起動方法の比較を、現行の5フェーズとネイティブCLIに合わせて更新した
  - READMEの「最近の更新」と「ツール横断の開発手法」表から3ページへ誘導を追加した

- **2026-09-09** VS Code 1.136の複数ルートでのエージェント運用ガイドを追加（#164）
  - **[VS Code エディタウィンドウでの複数ルート運用](docs/copilot/multi-root.md) を新設** — 単一フォルダ・multi-root workspace・git worktree（Agents window）の違い、対応環境（Experimental）、`chat.agentHost.copilotAgent.multiRootEnabled` / `chat.agentHost.claudeAgent.multiRootEnabled` の設定、Agent hooks が単一 workspace folder に限定される制約と primary folder の選択、うまくいかない場合の確認事項、複数リポジトリの変更を個別に確認する重要性を整理した
  - **VS Code 1.136 公式リリースノートを直接取得** — 対象が Agents window ではなくエディタウィンドウの Chat view であること、hooks が単一 workspace folder に限定されることを正確な引用で裏付けた
  - **最小手順は実機で確認しておらず、「公式手順に基づく例／実機未検証」と明記** — instructions/Skill の検索範囲は hooks の記述から推測せず、未確認として扱った
  - `docs/copilot/README.md`（ドキュメント一覧・関連ドキュメント）から誘導を追加し、trends.md の Agents window（git worktree）機能とは別機能であることを明記して混同を防いだ
  - `CHANGELOG.md` と README の「🆕 最近の更新」（5 行を維持）・「GitHub Copilot」表に追記

- **2026-09-09** MCP更新時の「利用者側の作業は不要」という断定を役割別の移行判断に修正（#166）
  - **`docs/trends.md` 13 節を「MCP の次期仕様」から「MCP 2026-07-28 仕様と移行時の確認」に改題** — 「tier 1 SDK が後方互換を保っているため利用者側の作業は不要」という断定が、既製クライアントの利用者と SDK/サーバーの開発・運用者を同一視していたため、既製クライアント利用者・SDK利用の開発者・独自サーバー/gateway運用者・Tasks等の拡張利用者に分けた役割別の確認事項の表へ置き換えた
  - **MCP 公式リリース記事（`blog.modelcontextprotocol.io/posts/2026-07-28/`）の SDKs 節を直接取得** — `there will be some migration cost, especially for developers that did depend on session identifiers` を正確な引用で確認し、tier 1 SDK（TypeScript/Python/Go/C#）が対応済みであっても無変更で動く保証ではないことを明記した
  - **同記事の「No handshake or sessions」節も確認** — `dropping the protocol-level session doesn't force your application to be stateless` を引用し、stateless core でもアプリケーション状態は明示的なハンドルを tool から発行して保持できる、という 1 文を補って状態喪失との混同を防いだ
  - 見出し変更に伴い、動画チャプター対応表の相互参照リンクと `agent-protocols.md` からの参照リンクのアンカーを更新した。`agent-protocols.md`・`agent-identity.md` 側に誤った断定がないことを確認したが、重複した新章は追加していない
  - `CHANGELOG.md` と README の「🆕 最近の更新」（5 行を維持）に追記

- **2026-09-09** 会話内 UI（MCP Apps）の実践ガイドを新規ページとして追加（#165）
  - **[MCP Apps — 会話内にUIを追加する](docs/dev-methods/mcp-apps.md) を新設** — tool 呼び出しの結果として UI を返す仕組み（`_meta.ui.resourceUri` → `ui://` resource → サンドボックス化された iframe → `ui/` プレフィックスの postMessage JSON-RPC）、テキストだけでは不便な場面、Computer Use との違い、架空データを使った最小例（前提→起動→ホスト接続→期待結果）、対応ホストの確認方法と非対応ホストでの fallback、データの見え方・外部通信・権限の境界（`_meta.ui.permissions` / `_meta.ui.csp`）、自分の tool に UI を付けるかの判断基準を整理した
  - **公式サイトの Client support 節を直接確認し、「すべての MCP クライアントで動く」という誤解を避けた** — 2026-09 時点の対応ホスト（Claude・Claude Desktop・VS Code GitHub Copilot・Microsoft 365 Copilot・Goose・Postman・MCPJam・Archestra.AI）を列挙し、"Host support varies by client" という公式の明言を引用した
  - [Skills 最新動向](docs/trends.md) 13 節と [MCP と A2A — 役割の違いと併用方法](docs/dev-methods/agent-protocols.md) に要約とリンクを追加
  - 参照した公式情報: [MCP Apps Overview](https://modelcontextprotocol.io/extensions/apps/overview) / [Build a UI for an MCP Server](https://modelcontextprotocol.io/extensions/apps/build)

- **2026-09-09** READMEのCodex Agents説明を訂正し、用語表と入口ガイドを整合させる（#167）
  - **`README.md` 用語対照表の Codex「Agents」列を修正** — 「—（相当機能はスキルで代替）」という誤記を、「サブエージェント（並列実行・独立した会話コンテキストへの委任）／カスタムエージェント（`.codex/agents/*.toml`）」に置き換え、`docs/codex/README.md` の新設節へリンクした
  - **`docs/codex/README.md` に「8. サブエージェントへ作業を委任する」を新設** — subagent が並列実行・複数エージェントの結果集約であること、Skill（再利用する手順・リソース）とは別物で代替関係ではないこと、ChatGPT Work / Codex（ローカル）/ デスクトップアプリ・CLI・IDE拡張それぞれでの利用可否、`.codex/agents/*.toml` によるカスタムエージェント定義（`name`/`description`/`developer_instructions` が必須）を整理した
  - **最小の依頼例を追加し、未検証と明記** — 実行場所・明示的な委任依頼・結果確認箇所・追加の利用量という前提を添えた読み取り専用の例を掲載し、このガイドでは実行して確認していない旨を明示した
  - **Codex Subagents 公式ドキュメント（`learn.chatgpt.com/docs/agent-configuration/subagents`）を直接取得** — Availability・カスタムエージェントの必須フィールド・依頼文の例を正確に確認した
  - `docs/dev-methods/coding-agents.md` は矛盾する記述がないことを確認し、変更していない（issueの対象範囲どおり）
  - `CHANGELOG.md` と README の「🆕 最近の更新」（5 行を維持）に追記
- **2026-09-09** 長時間タスクの信頼性設計を解説する新規ページを追加（#157）
  - **[長時間タスクの信頼性設計](docs/dev-methods/agent-reliability.md) を新設** — METR の time horizon と実際の実行時間の違い、ステップ数が増えると失敗が累積する理由、checkpoint 境界の設計、retry/timeout/backoff/fallback、冪等性・重複実行・外部副作用の扱い、中間成果物と終了条件の検証、pause/resume/cancel/rollback、reliability budget と段階的な人間承認、最小テストシナリオを整理した
  - **METR の一次情報を直接確認** — `the 50%-time horizon is the length of task in our suite... rather than the time an AI spends to complete the task` を正確な引用で確認し、「連続稼働できる時間」と「タスクの難易度」を混同しない記述にした
  - **MCP Tasks（2025-11-25 版仕様、experimental）を直接取得** — タスクの状態機械（`working`/`input_required`/`completed`/`failed`/`cancelled`）、TTL によるリソース管理、キャンセル済みタスクが終了状態から遷移しない制約、エラー処理（プロトコルエラーとタスク実行エラーの区別）を正確な引用で裏付けた
  - **LangGraph の Durable Execution ページ（`docs.langchain.com/oss/python/langgraph/durable-execution`）は取得を試みたが、Python/JavaScript のいずれもPersistenceページへリダイレクトされ、冪等性・副作用処理に関する記述を直接確認できなかった。** 代わりに実際に取得できた Persistence ページ（checkpointer/store の役割）を参考リンクとして使用した
  - **OpenAI Agents SDK harness/sandbox の記事（`openai.com/index/the-next-evolution-of-the-agents-sdk/`）は今回もegressポリシー（403）でブロックされ取得できなかった。** 代替の一次情報は見つからなかったため、本文には反映せず参考リンクからも外した
  - `loop-engineering.md`・`harness.md`・`evals.md`・`docs/trends.md`（10 節）から相互リンクを追加した
  - `CHANGELOG.md` と README の「🆕 最近の更新」（5 行を維持）・「ツール横断の開発手法」表に追記

- **2026-09-09** マルチエージェントを使う境界線を解説する新規ページを追加（#156）
  - **[マルチエージェントを使う境界線](docs/dev-methods/multi-agent.md) を新設** — 「まず単一エージェントで始める」を原則に、agent-as-tool（マネージャーが統合の責任を持つ）と supervisor/handoff（専門エージェントへ主導権を移譲する）の違い、peer/team による並列探索、向く仕事（独立調査・異なる専門性・比較可能な成果物）と向かない仕事（強い逐次依存・共有状態への同時書き込み・小さすぎるタスク）、通信・コンテキスト・コスト・権限・停止条件の設計項目、導入判断フローチャートを整理した
  - **Claude Code の公式ドキュメント（code.claude.com/docs/en/sub-agents）を直接取得** — サブエージェントが独立した context window を持つこと、`tools`/`disallowedTools` による権限制限、既定で同時実行 20・ネスト深さ 3 層までの並列実行上限、メインの会話が読む前に最終報告をスキャンする（プロンプトインジェクション対策）ことを正確な引用で裏付けた
  - **OpenAI Agents SDK（openai.github.io/openai-agents-python/multi_agent/）を取得** — agent-as-tool と handoff の定義・使い分けを原文で確認した。issue が挙げていた OpenAI の PDF ガイド（`a-practical-guide-to-building-agents.pdf`）はバイナリのため本文の解析ができず、代わりに同内容を扱う上記の公式ドキュメントページを一次情報として使用した
  - **LangGraph の subgraphs ドキュメントを取得** — 状態の共有・分離の仕組みに加え、**複数のサブグラフ呼び出しを並行させるとチェックポイントの競合リスクがある**という、「向かない仕事」の節の根拠になる記述を確認した
  - `coding-agents.md`・`harness.md`・`loop-engineering.md`・`agent-protocols.md`・`agent-identity.md`・`docs/trends.md`（10 節）から相互リンクを追加し、`agent-identity.md` の「別ページ、着手時点で未公開」というプレースホルダー記述を実リンクに更新した
  - `CHANGELOG.md` と README の「🆕 最近の更新」（5 行を維持）・「ツール横断の開発手法」表に追記

- **2026-09-09** 2026-08-29〜09-05 の最新動向（`ant apply` / Copilot のコンテキスト統制・PR 承認）を反映（#146）
  - **`docs/trends.md` に「7-5. `ant apply` — API 上のリソースを宣言で管理する」を新設** — [公式ドキュメント](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/apply)を直接取得し、対応する 5 種類のリソースとファイル形式、相対パスによる依存参照、`claude-lock.json` を**生成物ではなく resource identity / drift 管理**として整理。Agent Plugin（クライアントへの配布）・APM（ローカル依存）・`ant apply`（Claude API 上の desired state）のレイヤー差を比較表にした
  - **`docs/dev-methods/harness.md` に「宣言でリモートのエージェントを管理する — `ant apply`」を新設** — plan と承認、lockfile が記録する `origin` / リソース ID / 2 種類の hash、drift 検出時の既定挙動（`refusing to apply`）、`--dry-run` / `--yes` / `--force` / `--prune` / `--upgrade` の用途とリスク、CI 運用（PR では `--dry-run .`、既定ブランチでは `--yes .`、直列実行、失敗時も lockfile をコミット、Workload Identity Federation）を整理。人間が変更を止められる地点も明記した
  - **`docs/trends.md` に「9-3. PR を merge-ready にするまで」を新設** — [公式の変更ログ](https://github.blog/changelog/2026-09-01-copilot-code-review-can-now-approve-pull-requests/)を取得し、`An approval assessment alone does not count toward merge requirements.` を引用して **approval assessment / Copilot approval / required approvals へのカウント**の 3 つを用語として分離した。Agent Merge（VS Code 1.136、Preview、`chat.agentMerge.enabled`）は **merge を実行する機能ではない**ことを明記
  - **`docs/copilot/README.md` に「プルリクエストの承認をどこまで AI に任せるか」「組織の統制 — content exclusion」を新設** — 既定 OFF・Public Preview・enterprise / organization / repository の設定階層・最大 15 glob のパス限定・新規コミットでの dismiss、および content exclusion の対応面／非対応面（**主要 IDE は GA だが GitHub Web / Mobile は Public Preview、VS Code の Edit mode / Agent mode は非対応**）、semantic information・symlink・リモートファイルシステムの制限を [GitHub 公式ドキュメント](https://docs.github.com/en/copilot/concepts/context/content-exclusion)から確認して記載
  - **`docs/business/safety.md` に「除外設定があるから安全」とは限らない、という節を追加** — 非エンジニア向けに、除外設定を唯一の防御線にしない理由（非対応の使い方・間接的に伝わる情報・別経路）を整理
  - **`docs/dev-methods/skill-security.md` に 2 つの相互参照を追加** — content exclusion が MCP / Skill の別経路には効かないこと、記憶済み MCP 承認の app account スコープ化（Codex CLI 0.152.0）を、権限分離そのものと混同しない形で追記
  - **`docs/codex/README.md` に Plugin CLI の remote marketplace 操作（0.153.0）と MCP tool 単位の `output_token_limit`（0.152.0）を追加** — `output_token_limit` は MCP サーバー全体ではなく **tool 単位**の設定であることを明記
  - **一次情報との差分**: issue は「記憶した MCP 承認の app account 単位化」を 0.153.0 としていたが、今回取得した[公式 changelog](https://learn.chatgpt.com/docs/changelog) では **0.152.0** に記載されていたため、そちらに合わせた
  - `README.md` の「🆕 最近の更新」（5 行を維持）と、更新した各ページの「最終更新」を 2026-09-09 に更新

- **2026-09-08** AIエージェントのID・認可・委任権限を解説する新規ページを追加（#158）
  - **[AIエージェントのID・認可・委任権限](docs/dev-methods/agent-identity.md) を新設** — 人間の代理・サービスアカウント・エージェント固有 ID の比較、認証／認可／委任／人間の承認の用語整理、OAuth scope・token audience・token passthrough 禁止・短寿命 token、サブエージェントへの権限委任、所有者・実行主体・承認者・監査者の責任分界、control plane が担う inventory・policy・telemetry・kill switch、最小構成チェックリストを整理した
  - **NIST の一次情報を直接確認** — [AI Agent Standards Initiative](https://www.nist.gov/news-events/news/2026/02/announcing-ai-agent-standards-initiative-interoperable-and-secure)（2026-02-17 発表）と[concept paper 発表](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents)（2026-02-05 公開）を取得し、agent identity / authorization が標準化の重点分野として扱われている段階であることを確認した。技術的な詳細まではニュースページに掲載されていないため、その点は本文でも明記した
  - **MCP Authorization / Security Best Practices（2025-11-25 版）を直接取得** — token passthrough が禁止される理由（下流の制御回避、監査トレイル（audit trail）の破壊、confused deputy 問題）、audience validation の必要性、scope minimization（段階的昇格、`insufficient_scope` エラー）を正確な引用で裏付けた
  - `docs/trends.md` 12 節、`skill-security.md` 4 節、`harness.md` から新ページへの誘導・相互リンクを追加。`agent-protocols.md` 7 節の未解決事項からも本ページへ集約するリンクに更新した
  - `CHANGELOG.md` と README の「🆕 最近の更新」（5 行を維持）・「ツール横断の開発手法」表に追記

- **2026-09-08** MCP と A2A の役割・併用方法を解説する新規ページを追加（#159）
  - **[MCP と A2A — 役割の違いと併用方法](docs/dev-methods/agent-protocols.md) を新設** — 30 秒で見分ける表、MCP（Tool/Resource/Prompt、2026-07-28 版仕様のstateless core・認可強化）、A2A（Agent Card/Task/Message/Artifact/streaming、v1.0.1 仕様）、両者を併用する構成例、Agent Plugins・Catalog・ハーネスとの境界、A2A導入判断、agent identity等の未解決事項を整理した
  - **A2A の一次情報を直接確認** — [A2A Specification v1.0.1](https://a2a-protocol.org/latest/specification/)、[A2A Releases](https://github.com/a2aproject/A2A/releases)（最新安定版 v1.0.1、2026-05-28）、[Google Cloud の Linux Foundation への寄贈発表](https://developers.googleblog.com/google-cloud-donates-a2a-to-linux-foundation/)（2025-06-23、Open Source Summit North America）を取得し、Agent Card・Task・Message・Artifactの定義と認証・認可（仕様第 7 章）を正確な引用で裏付けた
  - **MCP 2026-07-28 版のリリースノート**（`blog.modelcontextprotocol.io/posts/2026-07-28/`）を取得し、stateless core への転換・`iss`パラメータ検証（RFC 9207）・Dynamic Client Registration非推奨化・Apps/Tasks拡張への移行を確認した
  - `docs/trends.md` 13 節「A2AがAAIFに合流」から新ページへ誘導を追加
  - `harness.md` から相互リンクを追加
  - `CHANGELOG.md` と README の「🆕 最近の更新」・「ツール横断の開発手法」表に追記

- **2026-09-08** エージェントに外部操作を与える手段の選び方を解説する新規ページを追加（#155）
  - **[エージェントに外部操作を与える手段の選び方](docs/dev-methods/tool-selection.md) を新設** — API・connector・MCP・CLI・Computer Use を「最も構造化された、利用可能な手段を優先する」という原則で並べ、fallback の順序と権限が広がる境界での再承認、読み取り／入力／送信・購入・削除で分ける承認境界、方式ごとの完了確認の証跡を整理した
  - **MCP の一次情報（2026-07-28 版仕様）を直接確認** — Tools / Resources / Prompts の 3 種類、`Hosts must obtain explicit user consent before invoking any tool` という同意の原則、**ツールの説明文（annotation）自体を信頼できるサーバー以外からは信用しない**という原則を正確な引用で裏付けた
  - **OpenAI のブログ記事（`openai.com/index/designing-agents-to-resist-prompt-injection/`）は今回もセッションの egress ポリシーでブロックされ取得できなかった。** 代わりに同じ内容を扱う公式ドキュメント（`developers.openai.com/api/docs/guides/agent-builder-safety`）を取得し、`Pass untrusted inputs through user messages to limit their influence` / `always enable tool approvals so end users can review and confirm every operation` を一次情報として引用した
  - **Google Gemini の Computer Use（2026-06-24 発表）を一次情報で確認** — ブラウザ・モバイル・デスクトップ横断の機能で、関数呼び出しを置き換えるのではなく補完する位置づけであることを公式発表から確認した
  - **`docs/trends.md` 6 節（Computer Use / Browser Use）を要約 + 誘導に整理** — Computer Use 自体の機能解説は trends.md に残し、選び方の判断基準は新ページへ切り出した
  - **`harness.md`・`skill-security.md`・`business/safety.md` から相互リンクを追加** — ハーネスのツール呼び出し節、Skill 導入前チェック、非エンジニア向け安全ガイドのそれぞれから、承認境界の考え方へ誘導した
  - `CHANGELOG.md` と README の「🆕 最近の更新」・「ツール横断の開発手法」表に追記

- **2026-09-07** upstream 新規ファイル 2 件（devcontainers instructions / research-harness-engineer agent）に追従（#150）
  - **[Instructions 一覧](docs/copilot/instructions.md)** の「開発環境・ツール」に `devcontainers.instructions.md`（Dev Container 設定ファイルのレビュー・作成規約 12 項目）を追加
  - **[Agents 一覧](docs/copilot/agents.md)** の「AI・機械学習」に `research-harness-engineer.agent.md`（リサーチ評価ハーネスエンジニア）を追加
  - `scripts/known-files.json` の `instructions` / `agents` を更新（201 / 244 件に）

- **2026-09-07** 既存ページの拡張候補 2 件（可観測性 / 非同期クラウド型エージェント）に対応（#140）
  - **[AI エージェントの実行基盤（ハーネス）](docs/dev-methods/harness.md) に「動かした後に何が見えるか — OpenTelemetry GenAI Semantic Conventions」を新設** — issue の提案どおり、新規ページではなく既存ページへ節を追加した（差分を小さく保つため）。OpenTelemetry 公式ブログを一次情報として取得し（issue 作成時点では egress ポリシーでブロックされていたが、今回のセッションでは取得できた）、Claude Code・Codex CLI・VS Code Copilot Chat それぞれの公式ドキュメントを直接確認して対応状況（メトリクス／ログ／トレース、`gen_ai.*` 属性への準拠）を比較表にした
  - **`skill-security.md` 5 節（統制が効く 3 段階）と接続** — OpenTelemetry（ベンダー中立の計測データを自分の監視基盤へ流す）と Compliance API（組織向けプランでのセッション監査）が排他ではなく別の層であることを明記した
  - **[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md) に「対話しながら回すか、投げて PR をレビューするか」を新設** — issue の提案どおり、Jules・Antigravity を既存の比較表へ行として追加せず、**同期/非同期という軸**を立てて既存の「エージェントとハーネスの関係」「乗り換えるときに見る軸」の後に配置した。Jules（Google Labs、公式サイトを一次情報として確認、2026-05-19 GA）と Antigravity（Google、公式発表記事を確認、2025-11-20 Preview 公開）の一次情報を取得し、優劣やスコアではなく「主な使い方・実行場所・承認ゲート」の 3 点で整理した（CONTRIBUTING の「変化しやすい情報」を踏まえ、比較は事実の分類に留めた）
  - **一次情報の確認（2026-09-07）**: OpenTelemetry 公式ブログ、Claude Code 公式ドキュメント（`code.claude.com/docs/en/monitoring-usage`）、Codex CLI 公式ドキュメント（`learn.chatgpt.com/docs/config-file/config-advanced`）、VS Code 公式ドキュメント（`code.visualstudio.com/docs/agents/guides/monitoring-agents`）、Jules 公式サイト（`jules.google/`）、Antigravity 公式発表記事（`developers.googleblog.com`）をそれぞれ直接取得して確認した
  - **CHANGELOG.md と README の「🆕 最近の更新」・「ツール横断の開発手法」表に追記**
  - これで issue #137〜#144 の一連の対応が完了

- **2026-09-07** Skill / エージェントの評価（evals）の解説ページを新設（#138）
  - **[Skill / エージェントの評価（evals）](docs/dev-methods/evals.md) を新設** — [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md)が扱う「**導入前**に入れてよいか」に対して、「**導入後**に実際に効いているか」を測る話として位置づけた。退行の典型パターン（①発火しない ②過剰に発火する ③手順を飛ばす ④余計なファイルを残す）、測り方の最小手順（成功の定義 → タスク集合の作成 → あり/なし比較 → 決定論的採点 → 変更のたびに回す）、道具（Codex の `codex exec --json` / `--output-schema`、`adewale/skill-eval-harness`）を整理した
  - **issue が「egress ポリシーでブロックされ未取得」としていた一次情報を取得** — OpenAI「Testing Agent Skills Systematically with Evals」、LangChain「Evaluating Skills」（Robert Xu、2026-03-05）の両方を今回のセッションでは取得でき、正確な引用（`description` が呼び出し精度を決める、という主張の原文）を根拠にした
  - **SkillsBench は arXiv アブストラクトを直接取得して確認** — 検索結果の要約に出た数値は一次情報と食い違ったため使わず、`arxiv.org/abs/2602.12670` のアブストラクト本文を直接取得して確認できた事実（平均では改善するが、ドメイン・構成により効果の大きさは大きくばらつく）だけを書いた。CONTRIBUTING の「変化しやすい情報」に沿い、タスク数・ドメイン数・スコアの具体値は本文に固定せず、確認先へのリンクに委ねた
  - **`harness.md` との用語の衝突を明示的に整理** — 「実行基盤としてのハーネス」（エージェントを動かす裏側の仕組み）と「評価用ハーネス」（実行結果を採点する測定用の足場）が同じ語を指すことを明記し、両ページから相互リンクした
  - **`skill-security.md` と「導入前 / 導入後」の役割分担を相互リンク** — 双方の「関連ドキュメント」に追加
  - **[Skills 最新動向](docs/trends.md) に「15. Skill / エージェントの評価（evals）」を新設** — 既存の「要約 + 独立ページ」の型に揃え、全体像・使い分け・参考リンクの各表にも反映
  - **CHANGELOG.md と README の「🆕 最近の更新」に追記**（5 行を維持）

- **2026-09-06** 仕様駆動開発（SDD）の解説ページを新設（#137）
  - **[仕様駆動開発（SDD）](docs/dev-methods/spec-driven.md) を新設** — SDD とは何か（仕様がコードに従うのではなくコードが仕様に従う、という上下関係の反転）から、[github/spec-kit](https://github.com/github/spec-kit) のコアワークフロー（`/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement` → `/speckit.converge`）、`.specify/` のテンプレート優先順位（プロジェクトローカル > プリセット > Extension > コア）まで整理した
  - **EARS（Easy Approach to Requirements Syntax）を一次情報で裏取り** — issue が「二次情報でしか確認できていない」としていた出典を、提唱者 Alistair Mavin 本人による公式解説ページ（2009 年発表）を取得して確認した。5 つのパターン（Ubiquitous / Event-driven / State-driven / Optional feature / Unwanted behaviour）を整理し、**spec-kit 自体には EARS への直接の言及がない**こともあわせて明記した
  - **AI-DLC との関係を「SDD の実装の 1 つ」として整理** — [aidlc-workflows.md](docs/dev-methods/aidlc-workflows.md) から新ページへ相互リンクし、「機能単位で明示的な収束確認をしたいか」「プロジェクト全体を 3 フェーズで管理したいか」という選び方の軸を立てた。片方の焼き直しにしないよう、提供元・単位・起動方法・拡張性・収束の確認方法を表で対比した
  - **`AGENTS.md` との関係は断定しなかった** — 公式ドキュメントに明示的な記述が見当たらなかったため、「別のファイルとして併存する」という確認できた事実だけを書いた
  - **[Skills 最新動向](docs/trends.md) に「14. 仕様駆動開発（SDD）」を新設** — ハーネス・オントロジー・セキュリティと同じ「要約 + 独立ページ」の型に揃えた。全体像の表にも 1 行追加
  - **対応エージェント数は本文に固定で書いていない**（CONTRIBUTING の「変化しやすい情報」）。「30 以上」という数値表記をレビューで指摘され、`specify integration list` または公式の対応表へのリンクに置き換えた。spec-kit 自体のバージョン（v1.0.0）や前提ソフトウェアのバージョン（Python 3.11+）は、変動する収録件数とは別の安定した事実として残している

- **2026-09-06** trends.md に A2A の Agentic AI Foundation 合流（2026-08-17）を反映（#139）
  - **[Skills 最新動向](docs/trends.md) 13 節に「エージェント間プロトコルの統治の集約」を追加** — A2A（Google 開発）が、MCP・goose・AGENTS.md を創設プロジェクトとする AAIF（Agentic AI Foundation、Linux Foundation 傘下、2025-12-09 発足）に hosted project として合流した事実を追加。**MCP はエージェントとツールの接続、A2A はエージェントとエージェントの連携**という役割の違いを、AAIF 自身の整理に沿って書いた
  - **一次情報で裏取り** — issue 作成時点でブロックされていた `linuxfoundation.org`・`aaif.io` が今回は取得できた。AAIF 設立の公式プレスリリース（2025-12-09）と、A2A 合流を発表した AAIF 自身のブログ記事（`aaif.io/blog/a2a-joins-aaif`、2026-08-17 付、AAIF CTO と Google Cloud VP の引用あり）の両方を取得して確認した。二次情報（Forbes・Axios 等）は日付の裏取りにのみ使い、本文の根拠には一次情報を用いた
  - **数字は本文に書いていない**（CONTRIBUTING の「変化しやすい情報」）。「150 組織以上」は書かず、最新状況を確認できる `aaif.io/projects/agent2agent` へのリンクに置き換えた
  - **ロードマップと確定した組織変更を区別した** — 13 節が既に「2026-08-22 の MCP ロードマップは方向性の表明であって確定仕様ではない」と書いている扱いに揃え、A2A の AAIF 合流は**既に起きた組織上の事実**として書いた
  - **読者の判断材料を明記** — 「いま何かを変える必要があるか」に対し、A2A・MCP いずれも API に破壊的変更はなく、A2A を使っていない読者は対応不要である旨を書いた
  - **7-2 節から接続** — Agent Finder / ARD の「Catalog に A2A エージェントも含められる」という既存記述から 13 節へのリンクを追加した

- **2026-09-05** 導入経路の比較に APM（Agent Package Manager）を追加（#144）
  - **[Skills 最新動向](docs/trends.md) 7 節に「7-4. APM — 宣言でチームの環境を再現する」を新設** — `apm.yml` に依存を宣言して `apm install` で各エージェントへ展開する方式。既存 3 つとの決定的な違いを**「命令的か宣言的か」**と定め、比較表を 4 列へ拡張して「方式」「マニフェスト」の 2 行を先頭に置いた。「使い分けの目安」にも「チームの環境を再現可能にする」→ APM の行を追加
  - **提供元ラベルは断定せず、事実を併記した** — issue で最も慎重に決めるべき点とされていた箇所。**Microsoft 側の事実**（`microsoft` org 配下・LICENSE の著作権表記が Microsoft Corporation・SECURITY.md が Microsoft 標準・配布が `aka.ms` と `microsoft/*` チャネル）と、**コミュニティ側の事実**（README 自身が「open-source, community-driven」と名乗る・Maintainer は個人 2 名でうち 1 名は Microsoft 以外の所属）の両方を並べ、Microsoft の製品として提供・サポートされる旨の記述は見当たらなかったことを明記。組織導入時はラベルではなくリポジトリの実態で判断するよう促した
  - **`npx skills` の提供元表記に注記を追加** — CLI の提供元が Vercel であることは変わらないが、`google/skills`・`aws/agent-toolkit-for-aws`・`microsoft/azure-skills` の README がいずれも `npx skills add` を導入手順として案内しており、**発見ポータルであると同時にベンダー公式スキルの導入経路にもなっている**実態を書いた（確認日 2026-09-05）
  - **[skills.sh ガイド](docs/dev-methods/skills-sh.md) の冒頭の位置づけを更新** — 同じ趣旨を 1 段落で追記し、宣言的に再現したい場合の選択肢として APM へリンク
  - **バージョン番号と対応ハーネス数は本文に書いていない**（CONTRIBUTING の「変化しやすい情報」）。対応先はリリースと公式ドキュメントへのリンクに寄せた。`curl | sh` 形式のインストーラーは、パッケージマネージャー経由を選ぶかスクリプトを確認してから実行するよう [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) の観点を添えて紹介した

- **2026-09-05** クラウド 3 社のベンダー公式スキルと Anthropic の公式ディレクトリを扱う（#142・#141）
  - **[Claude Code のカスタマイズ機能](docs/claude-code/basics.md) に公式ディレクトリ `claude-plugins-official` を追加** — 配置先は `official-skills.md`（`anthropics/skills` というスキル集の解説）ではなく `basics.md` のプラグイン節にした。両者は「スキル集」と「プラグインのディレクトリ」で役割が違うため。**初回に対話モードで起動したときに自動追加される**挙動は Claude Code 公式ドキュメントで確認した。**「公式ディレクトリにある = Anthropic 製・検証済み」ではない**点は、リポジトリ README の「Anthropic は同梱される MCP サーバー・ファイル・ソフトウェアを管理しておらず、意図どおり動くことも変わらないことも保証できない」という記述を根拠に明記。判断材料として、公式名が第三者マーケットプレイスに予約されていることと、**自動更新が既定で有効**（第三者・ローカルは既定でオフ）で再現性を優先するなら切る必要があることを添えた。エントリ総数は本文に書いていない
  - **[Skills 最新動向](docs/trends.md) 8 節に「ベンダー公式スキルの登場」を新設** — AWS・Microsoft・Google の公式リポジトリを提供元・ライセンス・状態で整理。**状態は提供元ごとに違う**（`aws/agent-toolkit-for-aws` は GA と明記、`google/skills` は「under active development」、Microsoft はプラグインごとに異なるためリポジトリ参照）。「標準ができたこと」より「標準を使う側が動き出したこと」を軸にし、読者の行動は `plugin.json` を見ることに集約した
  - **[プラグインの可搬性](docs/dev-methods/plugin-portability.md) の実例表を 3 列へ拡張** — `microsoft/azure-skills` の `azure` を追加。この `plugin.json` は `skills` / `mcpServers` / `hooks` を持ち、**仕様が「構成要素を指すフィールドは存在しない」と定めているもの**の実例になる。あわせて `google/skills` が `plugin.json` を持たず `SKILL.md` を直接配る形であること（＝この判定表の対象外）を注記
  - **[Copilot Instructions](docs/copilot/instructions.md) ／ [Copilot Prompts](docs/copilot/prompts.md) の Power Platform 節から 1 行リンク（#141）** — #142 のコメントの方針どおり、#141 は網羅解説ではなくリンク追加へ縮小した
  - **8 節の「Claude Code は静観」を再確認** — Claude Code のプラグイン公式ドキュメントに Agent Plugins 1.0.0 への言及はなく、記載されるプラグイン構成も `.claude-plugin/plugin.json` のままだったため、記述を維持した。公式ディレクトリが `$schema` 付きのプラグイン（`aws-core`）をホストしていることとは別の話である点を書き分けた
  - 一次情報の確認（2026-09-05）: 4 リポジトリすべての `plugin.json` を取得し、`$schema` があるのは `aws-core` のみであることを確認。`claude-plugins-official` は `.claude-plugin/marketplace.json` と README、自動追加・自動更新・予約名は Claude Code 公式ドキュメントで確認した

- **2026-09-03** プラグインの可搬性（`$schema` による判定）を独立ページへ切り出し（#143）
  - **[プラグインの可搬性](docs/dev-methods/plugin-portability.md) を新設** — 仕様の解説ではなく「**インストールしようとしている Plugin は他のエージェントへ持っていけるか**」を主題にした。`plugin.json` の場所 → `$schema` → 最上位フィールド → MCP 設定のパス → `agents/` などの有無、という 5 段階の判定手順を表にし、**1 と 2 で決まり 3〜5 は裏づけ**である点を明示。可搬形式が課す 3 つの制約（構成要素は Skills と MCP の 2 種類・マニフェストは 10 フィールドで閉じている・マニフェストはプラグインルート固定）と、標準が用意した逃げ道（`extensions` と逆ドメイン名の名前空間ディレクトリ）を [仕様 1.0.0 の原文](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md)で検証して整理した
  - **ベンダー公式プラグインでの実物の対比を追加** — `aws/agent-toolkit-for-aws` の `aws-core` は `$schema` を持ち、Claude Code 固有の Hooks を `extensions` の `com.anthropic.claude-code` へ逃がすことで**マニフェスト本体を 10 フィールドに収めている**。一方 `microsoft/power-platform-skills` の `power-pages` は `.claude-plugin/plugin.json` と `.mcp.json` で、ルートに `plugin.json` がない。**どちらも「複数エージェント向け」と案内しているのに結果が割れる**ことを、優劣ではなく判定の実例として示した（確認日 2026-09-03）
  - **[Skills 最新動向](docs/trends.md) 8 節を要約 + リンクへ縮小** — ハーネス・セキュリティ・オントロジーで採った型に揃えた。**対応状況表は 8 節に据え置き**（陳腐化の速さが可搬性の仕組みとは違うため）
  - **[Copilot Plugins](docs/copilot/plugins.md) の冒頭 2 節を Copilot 固有の話へ絞った** — 8 節とほぼ同じだった 2 形式の比較表とガバナンス表を、選び分けの判断表 1 つ + リンクへ置き換え。「オープン標準が保証しないこと」の表も [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) と重複していたため要約 + リンクにした
  - **[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md) の「定義の可搬性」から新ページへ接続** — 乗り換えの軸から、そのまま判定手順へ進める導線にした

- **2026-09-03** 手動追従 upstream の新規追加 4 件を反映（#133）
  - **[Codex Agent Skills カタログ](docs/codex/catalog.md) の System 層に `openai-docs` を追加** — Curated 層と同じスキルが System 層（同梱・インストール不要）にも収録された。公式ドキュメントの MCP サーバーを一次情報とし、Codex 自身に関する質問はマニュアル取得用ヘルパーを先に使う作りである点、**MCP サーバーが未設定だと公式ドメインの Web 検索にフォールバックする**ため参照元の確認が要る点を添えた。Curated 層の行にも同梱済みである旨を明記
  - **[skills.sh ガイド](docs/dev-methods/skills-sh.md) の Vercel 公式スキル集に 3 件追加** — `react-native-skills`（React Native / Expo の性能規約）・`deploy-to-vercel`（状態を判定してデプロイ経路を選ぶ）・`vercel-cli-with-tokens`（トークン認証での CLI 運用）。**デプロイ系 2 件は認証情報が必要で既定はプレビュー配信**である点を注記に分け、節の見出しを「Web・モバイルの品質を上げ、デプロイまでつなぐ」へ変更
  - **旧名の注記を更新** — upstream の README が `react-native-guidelines`・`vercel-deploy-claimable` の旧名で紹介している状態に合わせ、ディレクトリ名との対応が分かるよう書き換えた
  - `scripts/known-files.json` の `openai_skills` / `vercel_agent_skills` を更新

## 2026-08

- **2026-08-31** [Kiro Crew](https://kiro.dev/crew/)（AWS が 2026-08-04 に Apache-2.0 で公開した常駐型のハーネス）への言及を 4 ページに追加（#134）
  - **[ハーネス](docs/dev-methods/harness.md) に実装例として追加** — 実装を見る入口を 2 つから 3 つへ。Agent Client Protocol 経由で `kiro-cli` を駆動する層関係、`.kiro` 配下の steering files・カスタムエージェント・Skill をそのまま引き継ぐ点、永続セッション／定期ジョブ／ハートビート／長時間タスク／メモリという部品、namespace / Seatbelt による分離（standard / strict / off）と監査コマンドを整理
  - **QM との違いを軸にした** — QM が「組織のスコープと権限」を中心に据え、自前のクラウド・Postgres・インフラ担当者を前提にするのに対し、Kiro Crew は「セッションをまたぐ継続」が軸で手元のマシンで動く。**本体は無償の OSS でも動かすには Kiro のプランが必要**で、モデルの提供はベンダーに依存する点を導入判断として明記
  - **[ループエンジニアリング](docs/dev-methods/loop-engineering.md) に「OSS 側の起動条件」を追加** — Codex の Scheduled tasks との違いは、起動条件の実装を読めることと、常駐したセッションが起動条件を受け取る（エージェントの側が終わらない）こと。長時間タスクを任せるほど停止条件を渡す側で決める必要が増す点を添えた
  - **[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md) は比較表に足さず**、「エージェントとハーネスの関係」で層が違うことを明示。Kiro Crew は 6 つ目のコーディングエージェントではない
  - [Skills 最新動向](docs/trends.md) 10 節に要約を追加し、8 節に Kiro の製品構成（IDE / `kiro-cli` / Crew）の補足を追記

- **2026-08-30** 2026-08 後半の動向のうち **P1（Copilot のカスタマイズ運用・Claude の統制範囲）**を反映（#128）
  - **[Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) に「5. 統制が効く 3 つの段階」を新設** — 導入前（スキャン）・推論前（allow / deny 判定）・実行後（セッションの監査）。**中身が安全な Skill でも、渡される入力や実行される文脈まではスキャンできない**ため導入前だけでは埋まらない、という論点を軸にした。いずれも組織向けプラン前提で、個人利用では導入前チェックが主役である点も明記。既存の「同名の別パッケージ」は 6 節へ繰り下げ
  - **[Claude Code のカスタマイズ機能](docs/claude-code/basics.md) に Claude 固有の設定と条件** — Skill / Plugin セキュリティスキャン（Enterprise・Beta・2026-08-06）、Inference hooks（Claude Enterprise・Beta・2026-08-05。claude.ai / Cowork / Claude Code の対象プロンプトが判定を待つ。リクエストは署名され、拒否は Activity Feed に記録）、Compliance API（利用者のマシン上のセッション取得が 2026-08-26 に**ベータ終了**）。判定サーバーが落ちたときの挙動を決めておく必要と、監査範囲の周知の要否も添えた
  - **[GitHub Copilot Plugins](docs/copilot/plugins.md) に Customize タブ（GA）と marketplace の自動更新** — `extraKnownMarketplaces` の marketplace ごとに `autoUpdate: true`（2026-08-26、Copilot Business / Enterprise）。**自動更新の対象でも `strictKnownMarketplaces` の allowlist で許可されている必要がある**点と、**自動更新とコミット SHA 固定は目的が違う**（継続更新か再現性か）点を判断材料として整理
  - [Skills 最新動向](docs/trends.md) 12 節に統制の 3 段階の要約を追記
  - **訂正**: Issue #128 は Compliance API のセッション取得を新機能としていたが、一次情報では 2026-08-03 にベータ提供され **2026-08-26 にベータ終了**したもの。日付と状態をそれに合わせた
- **2026-08-30** 2026-08 後半の動向のうち **P0（Codex の自動化・エージェント間移行・MCP ロードマップ）**を反映（#128）
  - **[Codex ガイド](docs/codex/README.md) に 2 節追加** — Scheduled tasks（時刻ベースと、Gmail / Slack / GitHub のイベントベース）と、他エージェントからの取り込み。**1 タスクで複数のイベントトリガーは使えるが、イベントトリガーと時刻ベースのスケジュールは併用できない**点、イベントトリガーがデスクトップアプリと CLI では使えない点、対象プランとワークスペースでの有効化が前提である点を明記
  - **取り込み後の点検を手順として記載** — 公式ドキュメントがツール制限・MCP 認証・Hooks・Plugins・プロンプトテンプレートは手動フォローを要する場合があると明記しているため。CLI `/import` の取り込み元は Claude Code と Cursor（Cowork はデスクトップのみ）、直近 30 日・最大 50 chat
  - **[コーディングエージェントの選び方](docs/dev-methods/coding-agents.md) に「乗り換えるときに見る軸」を新設** — 定義の可搬性・作業の継続性・同期方式・再認証の要否・対応する面の 5 軸。乗り換えコストが下がるほど、取り込みが運ぶ Hooks や MCP 設定の確認が重要になる点を添えた
  - **[ループエンジニアリング](docs/dev-methods/loop-engineering.md) に実例 2 件** — Codex の Scheduled tasks（起動条件の製品実装）と、OpenAI が公開した Runme + WebMCP の事例。後者は**無人実行より「実行で得た知識を次回へ戻すこと」に価値を置いた**ループで、計画の承認は人が持つ。WebMCP により専用 MCP サーバーなしでブラウザ側の限定ツールを公開できる
  - **[Skills 最新動向](docs/trends.md) 13 節に MCP ロードマップ（2026-08-22）** — 5 つの重点領域を、2026-07-28 の確定仕様と**区別して**追加。progressive discovery が 7-2 節の Agent Finder / ARD と同じ方向である点を横断的に説明し、ロードマップは方向性の表明で確定仕様ではないと明記
  - 一次情報での確認結果は #128 のコメントに記録。Runme + WebMCP の記事はページ上に公開日の表示がないため**日付を書かない**方針とし、Codex CLI 0.147.0（2026-08-03〜07）とデスクトップの Import（08-11）は Issue が想定した日付範囲より前だった
- **2026-08-29** [GBrain](https://github.com/garrytan/gbrain) への言及を 3 ページに追加（#126）。Y Combinator の CEO である Garry Tan が 2026 年 4 月に MIT で公開した、エージェント向けの知識・記憶層
  - **位置づけ**: [オントロジー](docs/dev-methods/ontology.md) の実装例を 2 件から 3 件へ。AWS Context Ontology Accelerator と Palantir Foundry Ontology が「組織で形式的な定義を作る側」なのに対し、GBrain は **OWL / RDF で語彙を定義する手前で止める**側として対比した。判断表にも「`SKILL.md` では足りないが形式的な定義を組むほどでもない」中間の行を追加
  - **中身**: Markdown の git リポジトリが正で、PGLite / Postgres へ同期する。エンティティ抽出に**書き込みごとの LLM 呼び出しがない**。`gbrain search`（上位ページ）と `gbrain think`（根拠付きの統合回答と、まだ分かっていないことの指摘）の 2 つの問い方。接続は MCP（stdio / HTTP）と CLI
  - **限界も明記**: 単一の担当者が自分の知識を管理する前提のため、組織の共通語彙を権限つきで運用したい場合は前の 2 件が対象になる
  - [ループエンジニアリング](docs/dev-methods/loop-engineering.md) の構成要素「外部状態」に実装例として追加し、外部状態が無人ループで効く理由を 1 段落補った
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) に「5. 同名の別パッケージという入口」を新設。GBrain は npm で配布されておらず、npm 上の同名パッケージを入れると PATH 上の正規バイナリを隠す。配布元の確認・`which` での実体確認・`doctor` 相当の実行を導入前チェックに追加した。**エージェントに導入を任せると、公式が配布していない場所から同名の別物を入れがち**という点も明記
  - 独立ページは作らず既存 3 ページへの追記に留めた（オントロジーのページと説明が重複するため）。star 数・伸び率は本文に書かず、公開日は一次情報で日付単位まで確認できなかったため 2026-04 の粒度に留めた
- **2026-08-29** [Skills 最新動向](docs/trends.md) に「11. エージェントに渡す知識（オントロジー）」を新設（#127）。[オントロジー](docs/dev-methods/ontology.md) を、[ハーネス](docs/dev-methods/harness.md) や [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) と同じ「動向ページに要約 + 独立ページへ誘導」の扱いに揃えた
  - **配置の判断**: 節の並び（発見・配布 → 実行基盤 → 安全 → プロトコル）に対し、オントロジーは「エージェントに何を渡すか」で実行基盤の隣に来るため 10 節（ハーネス）の直後へ挿入。従来の 11・12 節は 12・13 節へ繰り下げた。他ページからのアンカー参照は 7〜10 節のみで、繰り下げによる参照切れはない（`scripts/check_links.py` がアンカーまで検証）
  - 「全体像」と「使い分け」の表にも 1 行ずつ追加し、`ontology.md` 冒頭から動向ページ 11 節への参照を追加（`harness.md` と同じ形）
- **2026-08-28** [オントロジー](docs/dev-methods/ontology.md) を新設（#118）。業務の意味（語彙・関係・規則）を機械が読める形で定義し、AI エージェントへ渡す方法を整理した
  - **スコープを限定**: 哲学・情報科学一般としてのオントロジー論ではなく「AI エージェントに業務知識を渡す手段」に絞った。README の「扱わない = 生成AIの一般論」との整合を取るため
  - **用語の切り分け**: 二次情報で混同が多いため、オントロジー（語彙と規則の**定義**）／ナレッジグラフ（実体と関係の**データ**）／RAG（引いて渡す）／GraphRAG（たどって渡す）を表で先に分けた。標準は W3C の [RDF](https://www.w3.org/TR/rdf11-concepts/) と [OWL 2](https://www.w3.org/TR/owl2-overview/)
  - **実装例 2 件**: [AWS Context Ontology Accelerator](https://github.com/aws/context-ontology-accelerator)（Apache-2.0、2026-07-31 公開。Scan → Model → Serve、MCP / REST で提供）と [Palantir Foundry Ontology](https://www.palantir.com/docs/foundry/ontology/overview)（意味的要素と動的要素を含む運用レイヤー）。**AI が草案を作り人が承認する**、**エージェントは統制された層の上で動く**という共通点を軸に整理
  - 「いつ不要か」を判断表に含め、維持担当を置けない場合はやめる、狭い範囲なら `SKILL.md` で足りる、と明記した
  - 不採用としたもの: Microsoft の企業向けオントロジー基盤・NTT データ LITRON / GRAG AI は日本語の二次情報にのみ現れ一次情報を特定できなかったため書かない（Microsoft からは GraphRAG のみ扱う）。導入企業数・市場規模・製品順位も本文に書かない
- **2026-08-28** [ループエンジニアリング](docs/dev-methods/loop-engineering.md) を新設（#117）。人がプロンプトを打ち続けるのをやめ、エージェントを回すループの側を設計する実践を、一次情報をもとに整理した
  - **用語の位置づけ**: Addy Osmani（Google Chrome）が [Loop Engineering](https://addyosmani.com/blog/loop-engineering/)（2026-06-07）で命名。ハーネスエンジニアリングの「1 つ上の階」にあたるとされ、プロンプト → コンテキスト → ハーネス → ループの 4 層として整理した
  - **命名の経緯を原典で確認**: 二次情報では「きっかけは Boris Cherny の発言」「Peter Steinberger の発言」で記述が割れていたが、原典には**両方が引用**されている。本文でも両方を併記した
  - 構成要素（自動実行・ワークツリー・スキル・コネクタ・サブエージェント・外部状態）、ループの 4 つの型、機械が判定できる停止条件の作り方、落とし穴（無人の誤り・理解の負債・思考の放棄）を記載。内側のループはエージェント、外側のループは人という分担は [Own the Outer Loop](https://addyosmani.com/blog/own-the-outer-loop/)（2026-07-15）に基づく
  - [ハーネス](docs/dev-methods/harness.md) に「ループとの関係」を追加し、[Skills 最新動向](docs/trends.md) 10 節へ要約と誘導を追記して相互リンクした
  - 不採用としたもの: ReAct（2022）との対比は二次情報にのみ現れ原典に記述がないため書かない。`/schedule` は[公式コマンドリファレンス](https://code.claude.com/docs/en/commands)に掲載がないためコマンド名としては書かない（`/goal` と `/loop` は掲載を確認）
- **2026-08-25** [コーディングエージェントの選び方](docs/dev-methods/coding-agents.md) を新設（#113）。Claude Code・Codex・Qwen Code・OpenCode・Bionic の 5 つを比較し、選定軸を整理した
  - **「◯◯中心」という分類の訂正**: 各公式リポジトリ／ドキュメントで確認したところ、モデル系列による分類は既定値と開発元の立ち位置を指すもので、使えるモデルの制約とは限らない。[Qwen Code](https://github.com/QwenLM/qwen-code) は Qwen 専用ではなく OpenAI・Anthropic・Gemini・ローカルモデルに対応するマルチプロトコル構成（Gemini CLI v0.8.2 が出発点、Apache-2.0）、[OpenCode](https://github.com/anomalyco/opencode) は AI SDK / Models.dev 経由で 75+ プロバイダーとローカル実行に対応（MIT）。実務で効く差は「エージェント本体が OSS か」「推論がどこで走るか」「モデルの選択肢」の 3 点として整理した
  - **Bionic は種類が違う点を明示**: [LM Studio の発表（2026-07-16）](https://lmstudio.ai/blog/introducing-lm-studio-bionic)で確認したとおり、他の 4 つがターミナル中心なのに対し Bionic は**デスクトップアプリ**。ローカル / LM Link / Secure Cloud の 3 つの実行先と Zero Data Retention を記載
  - 共通化しつつある部分（`SKILL.md` / `AGENTS.md` / MCP / Agent Plugins 1.0.0）と、[ハーネス](docs/dev-methods/harness.md)との層の違いを整理し、相互リンクを追加
  - 一次情報で確認できなかったもの: Bionic の **MCP / Skill 対応可否**と **macOS 以外のプラットフォーム対応**は公式発表に記載がないため、本文では「未確認」と明示して断定を避けた
- **2026-08-25** upstream 追加スキル 2 件に追従（#114）。[Anthropic 公式スキル](docs/claude-code/official-skills.md) に「学習支援・応答の質」カテゴリを新設して解説を追加し、`scripts/known-files.json` の `anthropics_skills` を 17 → 19 件へ更新
  - `academy-guide` — 回答に [Claude Academy](https://academy.claude.com) の該当コースを最大 2 件添える。**まず質問に答える**こと、URL は取得したカタログの実データのみ使うこと、一致が弱ければ推奨しないこと（誤った推奨の損失を重く見る設計）を明記
  - `discernment-nudge` — 実行に移せる回答の後に、確認すべき点を突く質問を 2〜3 個添える。1 会話につき 1 回のみ発動し、単純な調べもの・創作・雑談・コード作成、ユーザーが既に裏取りを依頼済みの場合は発動しない
  - この 2 件は成果物を作らず**応答の作法そのものを定義する**タイプで、既存 4 カテゴリのいずれにも収まらないため新カテゴリを立てた。内容は各 `SKILL.md` のフロントマターと本文で確認
- **2026-08-22** dev-methods の upstream 点検で未反映だった 2 件を追補（#104 の残件）
  - [obra/superpowers](docs/dev-methods/superpowers.md) — 「対応ツール」に **Devin CLI・Hermes Agent** を追加（[v6.3.0](https://github.com/obra/superpowers/releases) で対応。本文の導入手順一覧には既出だったが概要表に反映されていなかった）。スキル一覧に 2026-08 の変更を追記 — v6.2.0 で `testing-anti-patterns` が **`writing-good-tests` へ改名**（「やってはいけない例」から「良い例を先に示す 6 つのルール」へ）、v6.3.0 で依頼を **spike / bounded / architectural** に分類して手続きの重さを変える動作を追加
  - [skills.sh ガイド](docs/dev-methods/skills-sh.md) — CLI（`npx skills`）の 2026-08 の変更を追記。一括選択の追加、`--skill '*'` からの内部スキル除外、パック導入時の事前選択、`update` での新規スキル提示、**Posit Assistant・MiniMax Code** 対応、プライベートリポジトリ認証の強化
  - 二次情報にあった superpowers の「brainstorming three-path router」はリリースノートに該当記述がなく**不採用**とし、確認できた ceremony のスケーリングのみ記載
- **2026-08-22** 非エンジニア向け（business/）ページを点検し、ユースケースを追補（#109）
  - **手順の訂正**: Claude.ai のファイル作成（.docx / .xlsx / .pptx / .pdf）は[全プランで利用可能](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)（**無料プランを含む**）で、設定 → Capabilities の「コード実行とファイル作成」をオンにして使う、というのが現在の実態。「有料プランに標準搭載」としていた [README のクイックスタート](README.md#非エンジニア向けクイックスタート)・[事務・ビジネス活用ガイド](docs/business/README.md)・[事務・バックオフィス活用ガイド](docs/business/office-work.md) の記述を修正し、出力の受け取り方（ダウンロード／Google Drive 保存）も追記
  - **シナリオ 3 件追加**（[シナリオ別ユースケース集](docs/business/use-cases.md)。既存の「用意するもの／頼みかた／受け取るもの／確認する項目」書式に準拠）— 「複数ファイルをまとめて要約し、比較表にする」「会議メモから議事録とタスク一覧まで一気に作る」（3 ステップの連続フロー）「PDF 帳票と転記済みデータを突き合わせる」（転記の検算）
  - [生成AIを業務で安全に使う](docs/business/safety.md) から、エンジニア向けの [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) への「もっと詳しく」リンクを追加（#106 と対）
  - プロンプトテンプレートは出力形式の実現可能性（ファイル作成が対応する形式か）と制約文の妥当性を机上で点検。Claude.ai 上での実行確認は行っていない
- **2026-08-22** [skills.sh ガイド](docs/dev-methods/skills-sh.md) の「注目のスキル集（Top 20）」をランキング非依存の構成へ再編（#108）。順位付けの見出しをやめ、**用途別（開発プロセス／Web フロントエンド／文書・データ）の表**へ組み替えた。インストール数・順位・掲載件数といった変動値は本文に書かず、確認日（2026-08-22）と出典リポジトリを明記する形に統一。CONTRIBUTING の「変化しやすい情報の扱い」にランキングの行を追加
- **2026-08-22** upstream 監視の対象を拡張し、ページ鮮度の自動レポートを追加（#107）
  - `scripts/check_dev_methods_updates.py` を新設し、手動追従だった 5 リポジトリ（openai/skills・mattpocock/skills・obra/superpowers・vercel-labs/agent-skills・awslabs/aidlc-workflows）の新規追加を 1 スクリプトで検出。`.github/workflows/check-dev-methods-updates.yml` が毎週チェックし、対応 docs ページと `known-files.json` の更新キーを明記した Issue を起票する
  - `scripts/known-files.json` に 5 リポジトリの現在の一覧（計 91 件）を登録
  - `scripts/check_page_freshness.py` と `.github/workflows/check-page-freshness.yml` を新設。毎月 1 日に「最終更新」が **45 日超**のページを一覧化した Issue を起票する（ヘッダーが無いページも報告）
  - 監視対象一覧と鮮度チェックの対応フローを [CONTRIBUTING](CONTRIBUTING.md#新規ファイルの追跡) に追記
- **2026-08-22** [Skills 最新動向](docs/trends.md) を再構成（#106）。12 節・約 810 行まで肥大化していたため、恒常的な解説だった 2 節を独立ページへ分離した
  - [AI エージェントの実行基盤（ハーネス）](docs/dev-methods/harness.md) を新設（旧 9 節）。概念・ハーネスエンジニアリング・Microsoft Copilot Studio / QM の実装・セキュリティポスチャを集約
  - [Skill / Plugin のセキュリティ](docs/dev-methods/skill-security.md) を新設（旧 10 節）。標準が未定義の領域・導入前の確認手順・Snyk の監査データ・組織での許可範囲の限定に加え、「導入の最低ライン」表を追加
  - エンジニア向けの上記ページと、非エンジニア向けの [生成AIを業務で安全に使う](docs/business/safety.md) を相互リンク。[Agents 一覧](docs/copilot/agents.md) の `trojan-skill-hunter` からもセキュリティページへ導線を張った
  - trends.md は要約＋リンクを残し、7 節以降をテーマ順（発見・配布 → 実行基盤 → 安全 → プロトコル）へ並べ替え。約 810 行 → 約 640 行
- **2026-08-22** README に「🆕 最近の更新」欄と CI バッジを常設（#105）。冒頭 1 スクロール以内で直近の更新が分かるようにし、`ci.yml` に `main` への push トリガーを追加してバッジが既定ブランチの状態を示すようにした。運用ルール（CHANGELOG 追記時に README のハイライトも更新・上限 5 行）を [CHANGELOG の記録のルール](CHANGELOG.md#記録のルール) と [CONTRIBUTING の編集チェックリスト](CONTRIBUTING.md#編集チェックリスト) に明記
- **2026-08-22** ツール別入口ページへ 2026-08 の動向を反映（#104）。trends.md にしか書かれていなかった GA 情報を、各ツールの手順・判断表へ落とし込んだ
  - [GitHub Copilot ガイド](docs/copilot/README.md) — Plugins の状態を `GA`（VS Code の Agent plugins が [2026-08-12 に一般提供](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app/)）へ更新し、「カスタマイズが効く場所 — レビューとエージェント」を新設（code review の Skill / MCP 活用と `.github/skills/` の配置、effort levels）。`plugins.md` への導線を追加
  - [Claude Code のカスタマイズ機能](docs/claude-code/basics.md) — プラグイン節に「配布元と検証」（GitLab Marketplace 対応、`claude plugin validate` の frontmatter 検査、`headersHelper` の確認・フォルダ信頼・資格情報分離）と「Agent Plugins 1.0.0 との関係」を追加。サブエージェントの fork が既定で有効になった点を追記
  - [コマンド一覧（付録）](docs/claude-code/commands.md) — [公式リファレンス](https://code.claude.com/docs/en/commands)でスナップショットを取り直し。削除・変更されたコマンド（`/settings` は存在しない、`/vim` は v2.1.92 で削除、`/pr-comments` は v2.1.91 で削除、`/cost` は `/usage` の別名、`/agents` は案内表示のみ）を明示し、`/context`・`/effort`・`/rewind`・`/fork`・`/plugin`・`/skills` 等を追加
  - [Codex ガイド](docs/codex/README.md) — 「Plugin でまとめて配る」を新設（CLI 0.147.0 の `/plugins` ブラウザ、ローカル / 個人 / ワークスペース / リモートのカタログ横断、Cursor 管理 Skill のインポート、IDE 拡張は非対応、コンテキスト逼迫時のカタログ切り詰め）。[Agent Skills カタログ](docs/codex/catalog.md) に CLI 側の入手経路への導線を追加
  - [mattpocock/skills](docs/dev-methods/mattpocock-skills.md) — upstream 差分に追従。Claude Code 公式マーケットプレイス収録により `marketplace add` が不要になった点、追加された Skill（`wizard` / `to-questionnaire` / `wait-what` / `writing-for-agents`）を反映
  - [superpowers](docs/dev-methods/superpowers.md) / [AI-DLC ワークフロー](docs/dev-methods/aidlc-workflows.md) — 差分点検。superpowers は対応ハーネスの拡大（Antigravity・Devin CLI ほか）を注記、AI-DLC は補助ツール 2 件（Traceability / Code Reviewer）をリソース表へ追加
  - 反映前に各公式 changelog の 2026-08-18 以降の差分を再点検（GitHub Copilot は Slack / Teams 連携と JetBrains の managed settings、Claude Code は 2.1.239、Codex CLI は 0.149.0 まで）。カスタマイズ機能に影響するものは上記に含めた
- **2026-08-21** [Skills 最新動向](docs/trends.md) の 10 節に Snyk「ToxicSkills」調査の定量データを追加（#100 で保留していた項目）。前回調査時に 403 で到達できなかった[一次記事](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/)を取得して検証 — 公開日 2026-02-05、監査対象 3,984 Skill（ClawHub / skills.sh）、36.82%（1,467 件）に問題・13.4%（534 件）が critical、悪性ペイロード 76 件（うち 8 件が調査時点で公開中）。二次情報で流通していた「30 件以上の悪性 Skill」「記事公開日 2026-04」は一次記事と食い違うため不採用。あわせて 10-3 の managed settings 適用対象に [JetBrains 対応（2026-08-18 発表）](https://github.blog/changelog/2026-08-18-enterprise-managed-settings-in-github-copilot-for-jetbrains/)を追記
  - 一次情報を確認できなかったもの: CSA research note（SKILL.md agent context poisoning）は本文・公開日とも取得できず（403）、検索経由の数値（1,184 件など）は不掲載のまま。Claude の「組織向け Skill 管理／パートナー Skill ディレクトリ」は公開日が 2025-12-18 と確認できたため、2026-08 の新規動向としては対象外
  - 各公式 changelog の 2026-08-18 以降の差分も点検（#104 の着手前確認）: GitHub は上記 JetBrains 対応のみ、Claude Code は 2.1.236〜2.1.238（2026-08-19〜2026-08-20。plugin marketplace / MCP の `headersHelper` に実行前確認とフォルダ信頼の必須化、資格情報の分離）、Codex CLI は 0.148.0〜0.149.0（2026-08-18〜2026-08-20。plugin マニフェスト処理の堅牢化、plugin の home スコープへの移動禁止、サンドボックスの fail-closed 化）。いずれもツール別ページへの反映は #104 で実施
- **2026-08-21** [Skills 最新動向](docs/trends.md) の 9 節に「ハーネスエンジニアリングという実践」を追加。Mitchell Hashimoto の [My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) の定義と、OpenAI の [Harness engineering](https://openai.com/index/harness-engineering/) の実証（数値は OpenAI の自己報告である旨を明記）を紹介
  - 一次記事の URL・タイトルは各公式ドメインで確認。数値は複数の独立ソースが同一値を引用するもののみ採用し、それらと矛盾する「90% を AI が記述」という流通値は不採用。「Hashimoto が命名した」という断定も避け、「2 本の記事を機に広まった」とした
- **2026-08-18** [Skills 最新動向](docs/trends.md) の 9 節（ハーネス）に **QM**（Y Combinator が MIT ライセンスで公開した OSS のハーネス）を追加。Copilot Studio（GUI・商用）との対比、ハーネスとコーディングツール（Pi / OpenCode / Codex / Claude Code）の層関係、スコープ所有＋付与による Skill 共有、3 つのセキュリティポスチャ（Strict / Auto / Dangerous と、全ポスチャに適用される事前宣言コマンドポリシー）を整理し、10 節「標準が定義していない領域」への橋渡しとした
  - 参照した公式情報: [yc-software/qm](https://github.com/yc-software/qm)（README / [SECURITY.md](https://github.com/yc-software/qm/blob/main/SECURITY.md) / LICENSE）
  - 二次情報で流通している「ハーネスエンジニアリングの命名者」「OpenAI の生産性実績」の 2 点は一次情報を確認できなかったため本文に記載していない。組織向けソフトであることと `状態: Experimental` を明示し、SECURITY.md が挙げる限界（公開・マルチテナント向けの堅牢な境界ではない／悪意ある運用者からは守らない／組織管理者は権限を持つコンテンツ読み取り者）も併記した
- **2026-08-18** upstream 追加 Instructions 2 件に追従（#99）。`azure-apim-ai-gateway`（API Management を生成 AI ゲートウェイとして構成。トークン単位のレート制限・マネージド ID の audience 対応・呼び出し元ごとのセマンティックキャッシュ分割）と `powershell-pester-6`（Pester v6 の規約。v5 以前からの移行で効く変更点を併記）。件数を 198 → 200 へ更新
- **2026-08-17** [Skills 最新動向](docs/trends.md) に「10. Skill / Plugin のセキュリティ」「11. Skill が動く場所の広がり」「12. MCP の次期仕様」を新設し、「8. Agent Plugins 1.0.0」を仕様原文で検証して訂正（#100）。訂正点は 4 つ — `plugin.json` の例（マニフェストのスキーマは閉じており `skills` / `mcpServers` は許可されない。`$schema` は必須）、MCP 設定の固定位置（`.mcp.json` ではなく `mcp.json`）、Copilot Plugin の可搬性（`$schema` を書いて初めて可搬形式にオプトインする）、仕様公開日
  - 参照した公式情報: [agentplugins/agent-plugins-spec](https://github.com/agentplugins/agent-plugins-spec)（[仕様 1.0.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md) / [Future Considerations](https://github.com/agentplugins/agent-plugins-spec/blob/main/FUTURE_CONSIDERATIONS.md) / [Technical Charter](https://github.com/agentplugins/agent-plugins-spec/blob/main/GOVERNANCE.md) / [MAINTAINERS](https://github.com/agentplugins/agent-plugins-spec/blob/main/MAINTAINERS.md)） / [Agent Plugins 1.0 in VS Code, Copilot CLI, and the Copilot app](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app/) / [MCP allowlists in enterprise managed settings](https://github.blog/changelog/2026-08-06-mcp-allowlists-in-enterprise-managed-settings/) / [Copilot code review: Agent skills and MCP now generally available](https://github.blog/changelog/2026-07-29-copilot-code-review-agent-skills-and-mcp-now-generally-available/) / [Copilot code review effort levels are generally available](https://github.blog/changelog/2026-08-07-copilot-code-review-effort-levels-are-generally-available/) / [GitHub MCP Server supports the next MCP specification](https://github.blog/changelog/2026-07-23-github-mcp-server-supports-the-next-mcp-specification/) / [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
  - セキュリティ節は仕様の Future Considerations（信頼モデル・権限・サンドボックス・出自の検証・シークレット・組織ポリシー・監査ログが v1.0.0 で未定義）を根拠にした。第三者調査の具体的な件数は一次情報へ到達できなかったため本文に記載していない
- **2026-08-17** [GitHub Copilot Plugins](docs/copilot/plugins.md) に「可搬形式（Agent Plugins 1.0.0）」と「Copilot 独自形式」の対比表を追加し、既存の構成説明を独自形式として明示（#100）。VS Code の Agent plugins を Preview から一般提供へ更新し、「オープン標準が保証しないこと」「MCP サーバーを組織で限定する」を追加
- **2026-08-17** `trojan-skill-hunter` の解説を詳細化し、レビュー・品質管理へ再配置（#91）。`gitmoji-setup` も CI/CD・DevOps へ再配置。件数表記の不整合（README の Agents 240 件・Instructions 197 件、`docs/copilot/agents.md` の 240）を `known-files.json` の実態（agents 243 / instructions 198）へ修正
- **2026-08-13** [Skills 最新動向](docs/trends.md) に「Agent Plugins 1.0.0」を追加（マルチベンダー共通エージェント設定標準 / AWS・Microsoft・OpenAI・Anysphere・Vercel による共同発表。GitHub Copilot・VS Code・Cursor・ChatGPT・AWS Kiro が対応済み）（#94）
- **2026-08-13** upstream 追加 2件（`cloud-saas-outage-triage.agent.md` / `microsoft-foundry.instructions.md`）に追従し、`docs/copilot/agents.md`・`docs/copilot/instructions.md` の解説と `scripts/known-files.json` を更新（#93）
- **2026-08-03** upstream 追加 Agent 2件（`gitmoji-setup.agent.md` / `trojan-skill-hunter.agent.md`）に追従し、`docs/copilot/agents.md` の解説と `scripts/known-files.json` を更新（#91）
- **2026-08-01** README「30 秒で選ぶ」表から消えていた非エンジニア向け 3 行を復旧（#85 P0 の退行修正）。再削除を防ぐため、意図を README 内のコメントと CONTRIBUTING のチェックリストに明記
- **2026-08-01** ユースケースの実用性を向上（#85 P2）。[生成AIを業務で安全に使う](docs/business/safety.md) を新設して business 各ページの共通注意事項を集約し、[シナリオ別ユースケース集](docs/business/use-cases.md) の全シナリオに「用意するもの／頼みかた（テンプレート）／受け取るもの／確認する項目」を追加。CONTRIBUTING に読者中心の編集チェックリストと、変化しやすい情報（件数・価格・コマンド一覧）の更新ルールを追加
- **2026-08-01** 長すぎるページを再編集（#85 P1）。`docs/claude-code/basics.md` から変わりやすいコマンド一覧を [コマンド一覧（付録）](docs/claude-code/commands.md) へ分離し、拡張機能の使い分け判断表と導入順を追加。`docs/codex/README.md` を入口ページへ戻し、全スキル一覧を [Agent Skills カタログ](docs/codex/catalog.md) へ分離（入力・生成物・人が確認すべき点を追加）
- **2026-08-01** 読者導線を基準に入口ページを再編集（#85 P0）。README の「ツール別ガイド」「目的から選ぶ」を「30 秒で選ぶ」へ統合し、重複していた製品紹介・FAQ を削除。`提供元` / `状態` / `実行環境` の情報ラベルを導入し、非エンジニア向け（Chat UI）と CLI 向けの導線を分離
- **2026-08-01** [Skills 最新動向](docs/trends.md) に「Skill の発見・配布・更新」を追加し、[GitHub Copilot Plugins](docs/copilot/plugins.md) を新設（#84）。公開後に一次情報（`cli.github.com`・`docs.github.com` 原文）で内容を検証し、`gh skill install` の `--agent` 指定例の誤り（`copilot` → 正しくは `github-copilot`）等を修正
  - 参照した公式情報: [Manage agent skills with GitHub CLI](https://github.blog/changelog/2026-04-16-manage-agent-skills-with-github-cli/) / [gh skill マニュアル](https://cli.github.com/manual/gh_skill)（install/update/publish/preview/search 各サブコマンドページ含む） / [Agent finder for GitHub Copilot now available](https://github.blog/changelog/2026-06-17-agent-finder-for-github-copilot-now-available/) / [ARD Specification](https://agenticresourcediscovery.org/spec/) / [AI Catalog Standard](https://agenticresourcediscovery.org/ai_catalog_spec/) / [About GitHub Copilot plugins](https://docs.github.com/en/copilot/concepts/agents/about-plugins) / [Finding and installing plugins for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing) / [GitHub Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)

## 2026-07

- **2026-07-30** skills.sh ガイドページを新設し、注目スキル Top 20 の解説を追加（#82）
- **2026-07-29** 「Skills 最新動向」を常設ページ化し、更新履歴（本ページ）を新設（#77）
- **2026-07-29** README をハブ化し、ツール別入口ページへ詳細解説を移設（#76）
- **2026-07-29** docs/ をツール別ディレクトリ構成（copilot / claude-code / codex / dev-methods / business）に再編（#75）
- **2026-07-29** 全ドキュメントに「対象ツール」ヘッダーを追加し、ツール間の用語対照表を新設（#74）
- **2026-07-22** [Skills 最新動向](docs/trends.md) の初版を公開（6テーマ）

## 2026-06 以前（主なもの）

- **2026-06-20** Awesome AI Skills JP へ刷新し、事務・ビジネス活用コンテンツを追加
- **2026-06-08** superpowers のスキル解説を追加
- **2026-05-28** Codex 公式スキル解説、Claude Code スキルページ、Anthropic 公式スキル解説、upstream 自動更新チェックを追加
- **2026-02-07** Instructions / Agents / Prompts の詳細ガイドを追加

---

## 記録のルール

- upstream 更新チェック（check-upstream-updates / check-anthropics-skills-updates / check-financial-services-updates）の通知 Issue に対応して docs を更新したら、ここに1行追記します。
- ページの新設・構成変更も1行で記録します。書式は `**YYYY-MM-DD** 変更内容（関連 Issue/PR）` です。
- **ここに追記したら、[README の「🆕 最近の更新」](README.md#-最近の更新) にも 1 行追加してください。**上限は 5 行で、古い行から落とします。README しか見ない読者にも、直近 1〜2 週間で何が変わったかが伝わる状態を保つのが目的です。
