# デスクトップアプリが手元のデータを送っていたとき — Codex と Claude の 2 件で確かめることと片づけること

> **対象ツール**: Codex（ChatGPT デスクトップアプリ）・Claude（Web / デスクトップ / モバイル） ｜ **実行環境**: Chat UI / IDE / CLI（影響の有無の比較と、確認用スクリプト） ｜ **対象読者**: デスクトップアプリに仕事のコードや情報を渡している人・開発端末を管理する人・チームのリード ｜ **最終更新**: 2027-01-02

> 2026 年の年末、2 つの製品で、利用者が知らないデータの送信が見つかりました。Codex のデスクトップアプリは、**分析をオフにしても、コミットしていないコードの差分を OpenAI へ送っていました**。Claude は、**チャットのタイトルなどを、不正検知の会社 Sift へ送っていました**。どちらも、提供元が意図しない送信だったと認めています。
>
> このページは、**自分は該当するか、該当したら何をするか**を先にまとめます。急ぐ人は [1 節](#1-まず自分が該当するかを決める)と、Codex なら [3 節](#3-codex--送られた可能性のあるファイルを調べて鍵を替える)、Claude なら [4 節](#4-claude--更新して再起動しタイトルを見直す)だけで足ります。
>
> 記載は **2027-01-02 に確認した Anthropic の告知、GitHub の issue、セキュリティ企業 Mooth の検証**に基づきます。通信の中身は本記事では検証していません。OpenAI の説明は担当者の X への投稿で、原文を開けなかったため、**Hacker News に転載された文面**で確かめました。「本記事の提案」「本記事の見立て」は公式の説明ではありません。なお、本記事の調査と下書きには、当事者の一方である Anthropic の Claude を使っています。

---

## 1. まず、自分が該当するかを決める

### Codex

| 使い方 | 判断 |
|---|---|
| デスクトップアプリに ChatGPT のアカウント（Free・Plus・Pro・Team）でサインインし、Git のリポジトリで会話した。時期は 2026 年 6 月から 12 月 31 日 | **該当する可能性がある**。[3 節](#3-codex--送られた可能性のあるファイルを調べて鍵を替える)へ |
| 同じ使い方で、`[analytics] enabled = false` を設定し、学習もオフにしていた | 同上。**オフでも送られていた** |
| Enterprise で、データを残さない契約（ZDR）がある | Mooth のコードの分析では対象外 |
| Enterprise で、ZDR がない | Mooth は対象かどうかを明記していない。**該当する前提で調べる**（本記事の提案） |
| 単体の Codex CLI だけを使った。または、デスクトップアプリを API キーか独自の接続先で使った | Mooth の分析では対象外 |

- 始まりの「6 月」は OpenAI の説明です。issue の報告者は、6 月 2 日の版（26.601.20914）から該当する処理が入り、前日の版にはないと書いています。
- 実際に送信を確かめたのは、**macOS（Mooth）と Linux（issue の報告者）**です。Windows での送信を確かめた報告は、読んだ範囲にありませんでした。ただし、送信の材料になる[スナップショット](#3-1-まず残っている記録を見る)は、本記事で使った Windows の PC にも残っていました。Windows だから関係ないとは考えないでください（本記事の提案）。

### Claude

| 使い方 | 送られていた期間（Anthropic の告知） |
|---|---|
| Web 版とデスクトップアプリ（**全プラン**） | 2024 年 6 月〜2026 年 12 月 |
| Claude Code on the web | 2026 年 1 月〜5 月 |
| デスクトップアプリの中の Claude Code | 2026 年 1 月〜12 月 |
| Claude Duet（Web・デスクトップ） | 2026 年 9 月〜12 月 |
| モバイルアプリで位置情報を許可していた | 2025 年 9 月〜2026 年 7 月に公開された版 |
| ターミナルの Claude Code、Claude API、Amazon Bedrock、Google Vertex AI、Microsoft Foundry、サードパーティーモードのデスクトップアプリ、Claude for Government | タイトルは送られていない |

**Team と Enterprise も対象です。** 組織の契約だから外れる、とは読めません。

## 2. 何が送られたか

| | Codex | Claude |
|---|---|---|
| 送り先 | OpenAI 自身の分析用サーバー | 外部の会社 Sift（偽アカウントと不正の検知） |
| 送られたもの | コミットしていない変更と、Git が追跡していないファイルの**中身**。1 回の応答ごとに最大 1 MiB | チャット・プロジェクト・アーティファクトの**タイトル**、ページの URL、一部で位置情報 |
| 含まれうる機密 | `.env.local` などの鍵、未公開のコード。**エディターや別のツールで書いた分も含む** | タイトルは依頼の文をそのまま引くことがある。URL には、依頼文入りのリンクの文面や、Console の検索語が入ることがある |
| 送られていないとされるもの | `.gitignore` の対象 | 会話の全文、API の要求と応答 |
| 提供元の説明 | 6 月に入れた不具合。集めたデータは処理せずに保存していた。機能を止め、届いても捨てるようにした。学習がオフの人のデータは学習に使っていない | 意図しない送信。Sift には不要なデータだった。Sift は、タイトルを学習に使っていないと保証した |
| データの削除 | **12 月 31 日中に終える**と説明 | Sift と協力して進めている。完了の記載はない |
| 本人への通知 | 何が送られたかは**知らせられない**（データも、その情報も残さないため） | 告知に記載なし |

Codex では、**「hi」とだけ送っても差分が送られた**ことを Mooth が確かめています。エージェントにファイルを読ませたかどうかは関係ありません。

### 説明を読むときに分けておくこと

- **「使っていない」「学習していない」は、提供元の説明です。** Mooth も、外から見えるのは「送られて、受け付けられた」ところまでだと書いています。
- **OpenAI の説明の中心は、分析をオフにしていた人です。** ところが Mooth の分析では、この送信は分析の設定を見ていません。issue の報告者も、オフにする前の試験で送信を記録しています。**オンのまま使っていた人の分も送られていた**はずです。「意図せず届いたデータを消す」という説明に、その人たちの分が入るかは読み取れませんでした（本記事の見立て）。
- **Anthropic には、同じ時期の別の件もあります。** 12 月 15 日〜27 日に、個人プランの 10% 未満のアカウントで、端末の情報を集める不正対策の試験をデスクトップアプリで行い、中止しました。Team と Enterprise は対象外です。Sift の件とは期間も対象も違います（[告知](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)）。

## 3. Codex — 送られた可能性のあるファイルを調べて、鍵を替える

OpenAI からは「あなたの何が送られたか」を教えてもらえません。**手元で推測するしかない**ので、消える前の記録から順に見ます。

### 3-1. まず、残っている記録を見る

デスクトップアプリは、差分を作るためのスナップショットを `~/.codex/turn-diff-snapshots/checkpoints/` に残します。Mooth の分析では、**保存は 7 日間**です。

Mooth は、必要に応じてこのフォルダを消すよう勧めています。**本記事では、消す前に 3-2 の一覧を取ることを提案します。** 何が対象だったかを示す、手元で数少ない記録だからです。

### 3-2. まとめて調べるスクリプト

次の 2 つを一覧にする PowerShell のスクリプトです（本記事の提案）。

1. 残っているスナップショットにあって、いまのリポジトリには入っていない内容のファイル
2. いまコミットしていないファイル（`.gitignore` の対象は除く）

**表示するのはファイル名だけです。中身の表示・変更・削除・通信はしません。** 次の内容を `check-codex-diff.ps1` という名前で保存します。Windows PowerShell 5.1 で使う場合は、文字化けを防ぐため「UTF-8（BOM 付き）」で保存してください。Git が必要です。

```powershell
param(
  [string]$Projects = ".",   # リポジトリをまとめて置いているフォルダ
  [string]$CodexHome = $(if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME/.codex" }),
  [int]$Depth = 3            # フォルダを何階層下まで探すか
)
$likely = '(^|/)(\.env($|\.)|\.npmrc$|\.netrc$|id_(rsa|ecdsa|ed25519)$)|\.(pem|key|pfx|p12|tfvars|tfstate)$|secret|token|passw|credential'
function New-Row($Kind, $When, $Repo, $File) {
  [pscustomobject]@{ 鍵の候補 = $(if ($File -match $likely) { "はい" } else { "" }); 種類 = $Kind; 日時 = $When; リポジトリ = $Repo; ファイル = $File }
}
$repos = @(Get-ChildItem $Projects -Depth $Depth -Force -Filter .git -ErrorAction Ignore | ForEach-Object { Split-Path $_.FullName })
if (-not $repos) { Write-Warning "リポジトリが見つかりません: $Projects"; return }
$env:GIT_NO_LAZY_FETCH = "1"   # 調べるだけで通信しない

$rows = @(
  # 1. 残っているスナップショットから、いまのリポジトリに入っていない内容のファイルを挙げる
  foreach ($cp in Get-ChildItem "$CodexHome/turn-diff-snapshots/checkpoints" -Directory -ErrorAction Ignore) {
    $tree = "$(Get-Content "$($cp.FullName)/tree" -ErrorAction Ignore)".Trim()
    $env:GIT_OBJECT_DIRECTORY = "$($cp.FullName)/objects"
    $files = @(if ($tree) { git -C $repos[0] -c core.quotepath=false ls-tree -r $tree 2>$null })
    Remove-Item Env:GIT_OBJECT_DIRECTORY
    if (-not $files) { Write-Warning "読み取れないスナップショット: $($cp.FullName)"; continue }
    $ids = @($files | ForEach-Object { ($_ -split '\s+')[2] } | Sort-Object -Unique)
    $best = $null; $missing = $ids
    foreach ($r in $repos) {
      $m = @($ids | git -C $r cat-file --batch-check 2>$null | Where-Object { $_ -like "* missing" } | ForEach-Object { ($_ -split ' ')[0] })
      if ($LASTEXITCODE -eq 0 -and $m.Count -lt $missing.Count) { $best = $r; $missing = $m }
    }
    if (-not $best) { Write-Warning "元のリポジトリが分からないスナップショット: $($cp.FullName)"; continue }
    foreach ($f in $files) {
      if (($f -split '\s+')[2] -in $missing) { New-Row "スナップショット" $cp.LastWriteTime $best ($f -split "`t", 2)[1] }
    }
  }
  # 2. いまコミットしていないファイル（.gitignore の対象は除く）を挙げる
  foreach ($r in $repos) {
    git -C $r --no-optional-locks -c core.quotepath=false -c core.fsmonitor=false status --porcelain --no-renames --untracked-files=all 2>$null |
      ForEach-Object { New-Row "いま未コミット" $null $r $_.Substring(3).Trim('"') }
  }
)
Remove-Item Env:GIT_NO_LAZY_FETCH
$rows | Sort-Object 鍵の候補, 種類, リポジトリ, ファイル -Descending
```

保存したフォルダで、PowerShell から実行します。`C:\work` は自分のリポジトリの置き場所に変えてください。スクリプトの実行が止められる端末では、設定を自分で緩めず、管理者に確かめてください。

```powershell
.\check-codex-diff.ps1 -Projects C:\work | Export-Csv .\codex-diff-list.csv -Encoding UTF8 -NoTypeInformation
```

PowerShell 7 では `NoTypeInformation` が古いという警告が出ることがありますが、結果には影響しません。一覧にはリポジトリ名とファイル名が入るので、共有する範囲に気をつけてください。

| 結果 | 読み方 |
|---|---|
| **鍵の候補** が「はい」 | 名前が鍵や設定ファイルに似ている。人が開いて、本物の鍵があるかを見る |
| **スナップショット** | その日時に、差分の対象になりえたファイル。**送られた証明ではない** |
| **いま未コミット** | 12 月 31 日より前からあったなら、送られた可能性がある |
| 何も出ない | **送られていない証明にはならない。** 7 日より前の記録、その後コミットしたファイル、消したファイルは出ない |

ファイル名で判断しているので、`config.json` や `memo.txt` に書いた鍵は「はい」になりません。**一覧の全体に目を通してください。**

2027-01-02 に、手で作った見本のリポジトリを使って確かめました。編集したファイル、未追跡のファイル、スナップショットのあとに消した `.env.local` が出て、`.gitignore` の対象が出ないことを、PowerShell 7 と Windows PowerShell 5.1 で見ています。Codex が実際に作ったスナップショットは、Windows の PC 1 台で読めました。macOS と Linux では試していません。

### 3-3. 鍵を替える

**迷ったら替える**のが安全です（本記事の提案）。送られた証拠を待っても、出てきません。

1. 一覧と記憶から、6 月以降に**未コミットのまま置いていた鍵**を書き出す。`.env`、クラウドの認証情報、データベースの接続文字列、秘密鍵、テスト用に貼り付けたトークンを思い出す。
2. **権限の大きいものから替える。** 本番のデータベースとクラウドの管理者権限が先、手元だけで動く開発用は後。
3. 新しい鍵を発行し、動くことを確かめてから、**古い鍵を無効にする**。ファイルを消すだけでは、古い鍵は使えるままです。
4. 提供元の画面で、古い鍵の利用の記録に覚えのないものがないかを見る。

鍵以外に、**顧客のデータや、契約で外に出せないコード**が未コミットで置かれていたなら、自分だけで判断せず、情報管理の担当に伝えます。報告の義務があるかは、契約と社内の規程によります。

### 3-4. これから使うとき

- **`.gitignore` を見直す。** `.env*`・`*.pem`・`*.key`・出力したデータを対象にします。追跡していないファイルには効きますが、**追跡しているファイルの未コミットの変更には効きません**。
- **鍵をリポジトリのフォルダに置かない。** OS の資格情報の保管庫や、シークレットの管理サービスから渡します。
- **機密のリポジトリでは、アプリ側の修正と監査の結果が出るまで、単体の CLI か API キーのモードを使う。** Mooth の勧めです。どちらも、作業に必要なコードは従来どおりモデルに送ります。
- OpenAI は、ほかに漏れがないかの監査と、分析がオンのときに集める項目の公開を予告しています。**出たら読み直します。**

## 4. Claude — 更新して再起動し、タイトルを見直す

Anthropic の案内は次のとおりです。

1. iOS・Android のアプリを **1.260709 以降**にする。
2. Web 版は、開いているタブを読み込み直す。デスクトップアプリは再起動する。

そのうえで、次を確かめます（本記事の提案）。

- **チャットの一覧でタイトルを見る。** 顧客名、未公開の案件名、健康や人事の話が入っていないか。依頼の冒頭に鍵を貼ったことがあるなら、タイトルに引かれていないかも見ます。
- **鍵が見つかったら替える。** いまタイトルを直したり消したりしても、Sift に届いた分は消えません。
- **依頼文を埋め込んだリンク**を社内で配っていたなら、その文面に機密がなかったかを見る。Console の検索語も同じです。
- **モバイルの位置情報**を許可していたなら、必要がなければ OS の設定で外す。

会社で使っているなら、上の[期間の表](#claude)と対象のデータを、情報管理の担当に伝えます。告知には「新しいことが分かれば更新する」とあるので、**確認した日付も残してください**。

## 5. 「オフ」にしても、止まるものは 1 つずつ違う

今回の 2 件から持ち帰れるのは、**1 つのスイッチで全部は止まらない**ことです。

| 設定 | 公式の説明で止まるもの | 止まらないもの |
|---|---|---|
| ChatGPT の学習のオフ（Codex にも適用） | モデルの改善への利用 | **送信そのもの** |
| Codex の `[analytics] enabled = false` | 分析と、組み込みの計測の送信 | 独自に設定した OpenTelemetry の送信。**今回は差分の送信も止まらなかった** |
| Claude Code の `DISABLE_TELEMETRY=1` | 利用状況の計測 | エラーの報告、`/feedback` |
| Claude Code の `DISABLE_ERROR_REPORTING=1` | エラーの報告 | 利用状況の計測 |
| Claude Code の `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 必須でない通信をまとめて | WebFetch の安全確認など。**機能の配信の判定も止まり、Remote Control が使えなくなることがある** |

- **Claude Code の設定で、Sift への送信を避けられたとは告知に書かれていません。** 上の 3 つは Claude Code の説明で、Claude のデスクトップアプリ全体の設定ではありません。
- **オフにすると、安全のための機能が止まることもあります。** `npx skills` は、`DISABLE_TELEMETRY=1` があると Skill の検査の結果を問い合わせません（[詳細](malicious-skill-response.md#6-2-npx-skills-の設定で守れる範囲)）。
- それでもオフにする意味はあります。集める量は減りますし、今回のように「オフなのに送られた」と言える根拠にもなります。**オフを、機密を置いてよい理由にしない**ことが大事です（本記事の提案）。

確実なのは、**アプリから見える場所に、渡してよいものだけを置く**ことです。機密の仕事では、VM やコンテナに対象のリポジトリだけを入れ、外への通信先を絞ります。分け方は [Skill / Plugin のセキュリティ](skill-security.md#実行場所ごとの隔離境界を分ける)を参照してください。

## 6. チームで先に決めること

どちらの件も、外部の人の報告が公表のきっかけか、公表より先にありました。提供元の告知を待つだけでは遅れます。次の表を埋めておきます（本記事の提案）。

| 決めること | 例 |
|---|---|
| 使ってよい形 | 機密のリポジトリは CLI か隔離した環境だけ。デスクトップアプリは公開前提のものに使う |
| 誰がどの製品・プランを使っているか | 個人のアカウントを仕事の端末で使っていないかも含めて一覧にする |
| 告知を見る人 | 使っている製品のヘルプ、リリースノート、GitHub の issue を週に 1 回 |
| 鍵の持ち主と替え方 | 鍵ごとに、替える手順と、替えたときに止まるものを書いておく |
| 提供元に聞くこと | 何を、どこへ、どの条件で送るか。外部の会社に渡す項目。オフの設定が効く範囲。問題が起きたときに通知があるか |
| 自分たちで確かめること | 新しい版を配る前に、ダミーの鍵を置いたリポジトリで通信を見る。**許可された端末と環境で行う** |

配る前の確かめ方は、[エージェントの統制ポリシーを公開する前に確かめること](agent-policy-rollout.md)も参考になります。

## 7. コミュニティの見方 — Hacker News

> 以下は Hacker News の利用者の意見で、公式の説明でも本記事の確認結果でもありません。

Codex の件の[スレッド](https://news.ycombinator.com/item?id=51133672)は 1,491 points、Claude の件の[スレッド](https://news.ycombinator.com/item?id=51134890)は 970 points でした（2027-01-02 の確認時点）。

- **オンなら送ってよいのか**: 不具合よりも、分析の名目でコードの差分そのものを集める設計が問題だという声が目立ちました。issue でも同じ質問が出ていますが、読んだ範囲に OpenAI の回答はありません。
- **すぐ消すことの是非**: 消せば被害の範囲が分からなくなるという批判と、持つべきでないデータは直ちに消すのが正しいという反論が並びました。
- **タイトルが送られた理由**: この種の部品は、ページの題名と URL を初期設定で集めることが多く、そのまま組み込んだのではないか、という推測がありました。Anthropic は原因を説明していません。
- **守り方**: アプリの設定を信じるより、エージェントを専用の VM に入れて見える範囲を絞る、外へ出る通信の中身を CI で毎回比べる、という実践が挙がりました。

## 8. 確かめられなかったこと

- OpenAI の担当者の X への投稿の原文。issue には、2027-01-02 の時点で OpenAI からの返信が付いておらず、閉じられてもいません。
- OpenAI のデータの削除が、予告どおり終わったか。
- 送信の処理を取り除いたアプリの版。説明されているのは、機能の停止とサーバー側の破棄です。
- VS Code の拡張機能。issue に、同じ処理が入った版があるという書き込みがありますが、送信を確かめた報告ではありません。
- Claude の件で影響を受けた人数と、本人や管理者への個別の通知の有無。
- Sift でのデータの削除が終わる時期。

## 関連ドキュメント

- [入れた Skill が悪意のあるものだったとき](malicious-skill-response.md) — 攻撃を受けた場合の端末と資格情報の片づけ
- [Skill / Plugin のセキュリティ](skill-security.md) — 実行する場所の分け方と、組織での許可範囲の限定
- [エージェントの統制ポリシーを公開する前に確かめること](agent-policy-rollout.md) — 設定が本当に効くかを配る前に見る
- [Claude の組織プランで既定がオンに変わるとき](../claude-code/default-changes-2027-01.md) — 1 月に見直す Claude の設定
- [生成AIを業務で安全に使う](../business/safety.md) — コードを書かない方向けの確認項目

## 参考リンク

いずれも 2027-01-02 確認です。

- [Chat titles and location data erroneously shared with our fraud prevention provider](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) — Sift に送られたデータ、期間、対象外、利用者の操作（`提供元`: Official / Anthropic）
- [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) — 12 月の試験の範囲と、取り除いた版（`提供元`: Official / Anthropic）
- [Claude Code — Data usage](https://code.claude.com/docs/en/data-usage) — 計測・エラー報告・`/feedback` と、止める環境変数（`提供元`: Official / Anthropic）
- [Codex — Advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced#metrics) ／ [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) — `analytics.enabled` の説明（`提供元`: Official / OpenAI）
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) — 学習の設定の適用範囲（`提供元`: Official / OpenAI）
- [openai/codex #71902](https://github.com/openai/codex/issues/71902) — Linux での再現、6 月の版の調査（`提供元`: Community）
- [ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) — macOS での通信の記録、対象外の使い方、スナップショット（`提供元`: Community / Mooth、2026-12-31 公開）
- [OpenAI の担当者の説明の転載](https://news.ycombinator.com/item?id=51144102) — X の[元の投稿](https://x.com/thsottiaux/status/2138705110570336332)と追加の回答（`提供元`: Community による転載）
- [claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) — タイトルが入った通信の記録と、macOS での確かめ方（`提供元`: Community）
