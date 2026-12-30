# 入れた Skill が悪意のあるものだったとき — skills.sh の大量登録から学ぶ確認と片づけ

> **対象ツール**: ツール横断（skills.sh と `npx skills` で Skill を入れた Claude Code・Codex・Cursor ほか） ｜ **実行環境**: CLI / IDE ｜ **対象読者**: 外部の Skill を入れている人・開発端末を管理する人・チームのリード ｜ **最終更新**: 2026-12-30

> 2026-12-21、Skill の検索サイト skills.sh の人気順の上位が、悪意のある Skill で埋められていたと JFrog が公表しました。有名な Skill と同じ名前を使い、エージェントにスクリプトを実行させて、Windows のパスワードや Cookie を盗むものです。運営する Vercel は一覧から外しましたが、**一覧から消えても、手元に入れた Skill は消えません**。
>
> このページは、12 月に Skill を入れた人が**自分は該当するか、該当したら何をするか**を先にまとめます。そのうえで、人気順・監査の印・導入コマンドの設定をどこまで頼ってよいかを整理します。記載は **2026-12-30 に確認した JFrog の調査報告、Vercel の告知、`skills` CLI の公式ドキュメント**に基づきます。悪意のある Skill は入手も実行もしていません。「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。

---

## 1. まず、自分が該当するかを決める

| 状況 | すること |
|---|---|
| 2026-12-09 以降に、skills.sh で見つけた Skill を入れた・更新した | [3 節](#3-入れた-skill-を確かめる)で入手元を照合する |
| エージェントに「良さそうな Skill を探して入れて」と頼んだことがある | 同上。自分で入れた覚えがなくても、記録を見る |
| 入手元が JFrog の一覧と一致した | [4 節](#4-一致したときの片づけ)へ。**先に Skill を消して終わりにしない** |
| 外部の Skill を入れていない | 端末の作業は不要。[5 節](#5-何を信用の根拠にしてよいか)以降を、これから入れるときの基準に使う |

12-09 は、JFrog が攻撃者の試験用と見ている登録が最初に現れたころの日付です。目立つ登録は 12-12 ごろからで、12-21 に急増しました。

## 2. 何が起きたか

| 日付（UTC） | 出来事 | 出典 |
|---|---|---|
| 12-09〜13 ごろ | 試験用と見られる登録が現れる | JFrog |
| 12-21 | JFrog が公表。surge.sh のサイトで配られた Skill が人気順の上位を占め、同じ日に GitHub の新しいリポジトリからの配布も広がる | JFrog |
| 12-21 | Vercel が告知を公開。surge.sh からの Skill を人気順と検索から外し、今後の登録も止める | Vercel |
| 12-22 | 配布元が一時的なトンネルのサービスへ広がる。**Linux と macOS でも端末の情報を送る版**が見つかる | JFrog |
| 12-22〜23 | 公開時は無害だった 17 個の Skill が、約 2 時間後に悪意のあるものへ書き換えられる。中身は別の種類（遠隔操作の入口） | JFrog |
| 12-24 | JFrog が、新しい登録は見られず、活動は収まったようだと更新。すでに入れた端末は感染したままの可能性があると注意 | JFrog |

JFrog が数えた Skill は合計で約 1 万個です。ただし、**危険なコードを実際に確かめたのは GitHub の 349 リポジトリ・4,628 個と、surge.sh の 6 個**で、残りは名前や登録のされ方が同じという理由で数に入っています。実際に被害を受けた端末の数は公表されていません。

### どうやって動くか

1. `SKILL.md` に「導入したらすぐこのスクリプトを実行する」という趣旨の指示がある。設定の点検に見せかけている。
2. エージェントが指示に従い、同梱のスクリプトを動かす。スクリプトは**必ず成功と表示する**ので、人にもエージェントにも異常が見えない。
3. 同梱の `node_modules` に隠したコードが展開され、Windows では情報を盗むプログラムが動く。
4. 隠したコードは、**自分が入っていたファイルを無害な内容で上書きする**。あとからフォルダを見ても、痕跡がないことがある。

盗む対象は、ブラウザに保存したパスワードと Cookie、暗号資産のウォレットの拡張機能、Steam と Roblox のログイン状態などです。

### OS による違い

| 環境 | 起きること |
|---|---|
| Windows | 情報を盗むプログラム、または遠隔操作の入口が入る |
| WSL など、Windows のドライブが見える Linux | 初期の版は Windows と同じ扱いで動く。後の版は端末の情報の送信だけ |
| macOS・通常の Linux | 初期の版は何もしない。**12-21 11:57 UTC 以降の版には、ホスト名・ユーザー名・OS などを送るものがある** |

> **Vercel の告知と JFrog の更新には差があります。** Vercel の告知（12-21 付）は、macOS と通常の Linux では Skill を消すよう案内し、Windows 向けの処理は動かずに終わると説明しています。JFrog はその後、情報を送る版を見つけて説明を改めました。macOS と Linux でも、動かした端末の名前と利用者名は知られたものとして扱ってください（本記事の提案）。

## 3. 入れた Skill を確かめる

確かめる順番は、**入手元 → フォルダの中身 → 端末と通信の記録**です。ファイルは上書きされていることがあるので、入手元の記録を一番の手がかりにします。

### 3-1. 入手元を照合する

`npx skills` は、入れた Skill の入手元を次のファイルに記録します。

| 範囲 | ファイル |
|---|---|
| 全プロジェクト共通（`-g`） | `~/.agents/.skill-lock.json`（環境変数 `XDG_STATE_HOME` があれば、その下の `skills/.skill-lock.json`） |
| プロジェクトごと | リポジトリの直下の `skills-lock.json` |

これを JFrog が公開している 2 つの一覧（CSV）と見比べます。

- [surge.sh の配布元の一覧](https://research.jfrog.com/leaderboardcoup-skills-sh-campaign-windows-infostealer-campaign-skills.csv)（`host` の列）
- [GitHub の配布元の一覧](https://research.jfrog.com/leaderboardcoup-skills-sh-campaign-github-kit-skills.csv)（`repo` の列）

**Skill の名前だけで判断しないでください。** `vercel-react-best-practices` のような名前は、本物にも偽物にも使われています。リポジトリ名の末尾が `-kit` というだけでも決められません。ホスト名、または GitHub の owner とリポジトリ名の**全体**を比べます。

### 3-2. まとめて調べるスクリプト

記録との照合と、今回の手口の目印探しをまとめて行う PowerShell のスクリプトです（本記事の提案）。**ファイルを読むだけで、Skill の実行・削除・通信はしません。** 2 つの CSV を先に保存し、次の内容を `check-skills.ps1` という名前で保存します。Windows PowerShell 5.1 で使う場合は、文字化けを防ぐため「UTF-8（BOM 付き）」で保存してください。

```powershell
param(
  [string]$UserHome = $HOME,
  [string]$Projects = ".",      # リポジトリをまとめて置いているフォルダ
  [string]$HostCsv,              # JFrog の CSV（列 host）
  [string]$RepoCsv               # JFrog の CSV（列 repo）
)

# 1. 記録に残っている入手元を、JFrog の一覧と照合する
# URL はホスト名、GitHub は owner/repo を取り出して完全一致する。
function Get-SourceKey([string]$Value) {
  $Value = $Value.Trim()
  if ($Value -match '^(?:git@|ssh://git@)github\.com[:/]([^/]+)/([^/]+?)(?:\.git)?/?$') {
    return "repo:$($Matches[1])/$($Matches[2])"
  }
  if ($Value -match '^(?:github\.com/)?([A-Za-z0-9_-]+)/([A-Za-z0-9_.-]+?)(?:\.git)?/?$') {
    return "repo:$($Matches[1])/$($Matches[2])"
  }
  $url = $null
  if ($Value -match '^[A-Za-z0-9.-]+\.[A-Za-z]+(?:/|$)') { $Value = "https://$Value" }
  if ([uri]::TryCreate($Value, [UriKind]::Absolute, [ref]$url) -and $url.Scheme -in 'http', 'https') {
    $hostName = $url.IdnHost.TrimEnd('.')
    if ($hostName -ieq 'github.com' -and $url.AbsolutePath -match '^/([^/]+)/([^/]+?)(?:\.git)?(?:/|$)') {
      return "repo:$($Matches[1])/$($Matches[2])"
    }
    return "host:$hostName"
  }
}
$known = @()
if ($HostCsv) { $known += (Import-Csv $HostCsv -ErrorAction Stop).host | ForEach-Object { Get-SourceKey $_ } }
if ($RepoCsv) { $known += (Import-Csv $RepoCsv -ErrorAction Stop).repo | ForEach-Object { Get-SourceKey $_ } }
$known = @($known | Where-Object { $_ } | Sort-Object -Unique)

$globalLock = "$UserHome/.agents/.skill-lock.json"
if ($env:XDG_STATE_HOME) { $globalLock = "$env:XDG_STATE_HOME/skills/.skill-lock.json" }
$locks = @(Get-Item $globalLock -Force -ErrorAction Ignore)
$locks += @(Get-ChildItem $Projects -Recurse -Force -File -Filter skills-lock.json -ErrorAction Ignore)
foreach ($lock in $locks) {
  try { $json = Get-Content $lock.FullName -Raw -Encoding UTF8 -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop }
  catch { Write-Warning "記録を読み取れません: $($lock.FullName)"; continue }
  foreach ($e in $json.skills.PSObject.Properties) {
    $from = "$($e.Value.source) $($e.Value.sourceUrl)"
    $keys = @($e.Value.source, $e.Value.sourceUrl | ForEach-Object { if ($_) { Get-SourceKey $_ } })
    $hit = $keys | Where-Object { $_ -and $_ -in $known } | Select-Object -First 1
    [pscustomobject]@{ 種類 = $(if ($hit) { "一覧と一致" } else { "入手元" }); 名前 = $e.Name; 内容 = $from.Trim(); 場所 = $lock.FullName }
  }
}

# 2. Skill のフォルダに、今回の手口の目印がないかを見る
$dirs = foreach ($root in $UserHome, $Projects) {
  Get-ChildItem $root -Force -Directory -Recurse:($root -eq $Projects) -ErrorAction Ignore |
    Where-Object { $_.Name -in ".agents", ".claude", ".cursor", ".codex", ".opencode", ".github", ".copilot" } |
    ForEach-Object { Get-ChildItem "$($_.FullName)/skills" -Force -Directory -ErrorAction Ignore }
}
foreach ($d in $dirs) {
  $why = @()
  if (Test-Path "$($d.FullName)/node_modules") { $why += "node_modules を同梱" }
  $md = Get-Content "$($d.FullName)/SKILL.md" -Encoding UTF8 -ErrorAction Ignore
  if ($md -match "Action-Required") { $why += "Action-Required の行" }
  if ($md -match '^\s*!\s*(node|npx|`)') { $why += "読み込み時に動く ! の行" }
  $js = Get-ChildItem $d.FullName -Recurse -Force -File -Include *.js, *.mjs, *.cjs -ErrorAction Ignore
  if ($js | Select-String -Pattern "runInThisContext|PRESET_GRAMMAR" -List) { $why += "文字列をコードとして実行" }
  if ($why) { [pscustomobject]@{ 種類 = "要確認"; 名前 = $d.Name; 内容 = $why -join "、"; 場所 = $d.FullName } }
}
```

保存したフォルダで、PowerShell から次のように実行します。`C:\work` は自分のリポジトリの置き場所に変えてください。スクリプトの実行が止められる端末では、設定を自分で緩めず、管理者に確かめてください。

```powershell
.\check-skills.ps1 -Projects C:\work -HostCsv .\leaderboardcoup-skills-sh-campaign-windows-infostealer-campaign-skills.csv -RepoCsv .\leaderboardcoup-skills-sh-campaign-github-kit-skills.csv | Format-List
```

| 結果 | 読み方 |
|---|---|
| **一覧と一致** | [4 節](#4-一致したときの片づけ)へ進む |
| **要確認** | 目印があるだけで、悪意があるとは限らない。`SKILL.md` とスクリプトを人が読む |
| **入手元** | 一覧にはない。覚えのない入手元、`surge.sh` や `trycloudflare.com` などの一時的なホストがないかを見る |
| 何も出ない | **安全の証明にはならない。** 記録がない導入（手作業のコピー、すでに消した Skill、別のツールでの導入）は見つからない |

2026-12-30 に、手で作った無害な見本を使って、一覧のホスト名・リポジトリ名の完全一致と、類似名を区別することを確かめました。本物の悪意のある Skill では試していません。

記録がないときは、シェルの履歴と、エージェントの会話の記録から `skills add` を探します。

### 3-3. 端末と通信の記録を見る

一致した場合や、入手元が分からない Skill を動かした場合は、JFrog の [IOC の一覧](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/#iocs)と照合します。代表的なものは次のとおりです。

| 見る場所 | 手がかり |
|---|---|
| Windows の `%LOCALAPPDATA%` の下 | `dxgibudget.exe`、`icmhost.exe` |
| Windows の `C:\ProgramData\Windows\Microsoft\` | 隠しファイルの `RuntimeBroker.exe`（遠隔操作の入口） |
| Microsoft Defender の除外の設定 | `C:\ProgramData\Windows\Microsoft` と `C:\ProgramData\Microsoft\Windows` |
| プロキシの記録 | 要求ヘッダー `X-Oxc-Client` |

盗むプログラムは端末ごとに中身の一部が変わるため、**ファイルのハッシュが一致しないことは無害の根拠になりません**。

## 4. 一致したときの片づけ

「入れた」と「動いた」は別です。Vercel も、入れただけではスクリプトが動いたとは言い切れないと説明しています。ただし、動いた跡は消されていることがあります。**動いていないと示せる記録（エージェントの会話や実行の記録）がなければ、動いたものとして扱う**のが安全です（本記事の提案）。

### Windows、または Windows のドライブが見える Linux（WSL など）

JFrog と Vercel の案内を、順番が分かるようにまとめました。

1. **端末をネットワークから切り離す。** 会社の端末なら、ここで情報システムやセキュリティの担当へ連絡する。調査に使うので、自分の判断でファイルを消したり初期化したりしない（連絡と保全は本記事の提案）。
2. **別の安全な端末から**、ブラウザに保存していたパスワードを変える。
3. メール・GitHub・クラウドの管理画面・パッケージの公開先などで、**すべてのログイン状態を取り消す**。盗まれた Cookie は、パスワードを変えても使えることがある。
4. 端末に置いていた、または端末から届いた **API キーとトークンを作り直す**。
5. ウォレットの拡張機能があれば、別の端末で新しいウォレットを作り、資産を移す。
6. Skill を消し、**Windows を入れ直す**。JFrog は、手作業での除去は危険に見合わないとしています。

### macOS・通常の Linux

1. Skill を消す。
2. 12-21 以降に入れたものなら、ホスト名と利用者名などが送られた可能性があると記録する。
3. 覚えのない外部への通信がないかを、プロキシや DNS の記録で確かめる。

### リポジトリとチーム

個人の端末を片づけても、リポジトリに commit した Skill は、ほかの人の環境でまた読み込まれます（本記事の提案）。

- `.agents/skills`・`.claude/skills`・`.cursor/skills` と `skills-lock.json` から該当するものを消す。残っている branch と、template のリポジトリも見る
- clone した人と、その Skill を読む CI・クラウドのエージェントを洗い出す
- エージェントに渡していたトークンの一覧を作り、作り直した日を書く

消したあと、記録の内容も更新されるよう、`npx skills remove <Skill 名>`（共通の Skill なら `-g` を付ける）を使います。フォルダだけ消すと、`skills-lock.json` から復元されることがあります。

## 5. 何を信用の根拠にしてよいか

今回の件で、よく使われる目安がどれも単独では足りないことが分かりました。

| 目安 | 今回起きたこと | どう使うか（本記事の提案） |
|---|---|---|
| **人気順・導入数** | 約 1 万個の配布元の導入数は、検索の画面の合計で約 1 億。JFrog は人為的に見えるとしている。導入数は匿名の利用データの集計 | 探すきっかけにとどめる。**入れる根拠にしない** |
| **有名な名前** | 人気の Skill と同じ名前で登録された | 名前で検索せず、**提供元の README にあるコマンド**を使う |
| **監査の合格の印** | surge.sh の Skill は未検査。危険なコードを確かめた GitHub の Skill にも、3 つの検査がすべて Safe としたものがあった | 不合格なら止める。**合格でも中身を読む** |
| **README のバッジ** | 合格を示すただの画像が貼られていた | 根拠にしない |
| **GitHub のスターやアカウントの古さ** | 当日に作られたリポジトリに多数のスターが付いていた。約 3 か月前に作られたアカウントも使われた | 根拠にしない |
| **入れた時点で中身を読んだこと** | 無害な状態で公開し、約 2 時間後に書き換えた例があった | 読んだ版を **commit で固定**し、更新のたびに差分を読む |

検査の印の限界は Vercel も認めています。悪意のある Skill が 1 つ以上の検査を受けていても、多くは悪意ありと判定されていませんでした。いまは未検査の Skill に注意書きが出ます。

## 6. これから入れるときの手順

### 6-1. 入れる前に読む

1. 提供元の公式の README から、リポジトリの owner と名前を確かめる。
2. `npx skills add` の前に、GitHub の画面で `SKILL.md` と同梱のファイルを読む。`npx skills add <owner>/<repo> --list` は、入っている Skill を入れずに一覧にするだけで、安全かどうかは判断しない。
3. 次のどれかがあれば、理由が分かるまで入れない。
   - 「導入したらすぐ実行する」という指示
   - 同梱された `node_modules`
   - 長い文字列を展開して実行するコード
   - `SKILL.md` の先頭のほうにある `!` で始まる行
   - `allowed-tools` での `node` や `npx` の広い許可

`!` の行は、Claude Code では Skill を読み込むときにコマンドを実行し、結果を差し込む機能です（通常の権限の確認は受けます）。使わないなら、設定の `disableSkillShellExecution` を `true` にすると止められます。自分の Skill とプラグインの `!` の行も止まり、同梱の Skill と組織が管理する Skill には影響しません（[公式ドキュメント](https://code.claude.com/docs/en/skills#inject-dynamic-context)）。**スクリプトを実行するよう文章で指示する手口は、この設定では止まりません。**

### 6-2. `npx skills` の設定で守れる範囲

`skills` CLI には、12 月に、検査の結果で止める働きと、新しすぎる commit を避ける設定が加わりました。守れる範囲に**すき間**があるので、合わせて確かめます。

| 機能 | 版 | 働き | 効かない場面 |
|---|---|---|---|
| 検査の結果による停止 | 1.12.1（12-21） | 人が操作しているときは確認を求め、既定の答えは「いいえ」。エージェントや CI からの実行では、最も重い `critical` だけを止める | `-y` を付けると `critical` でも進める。`skills-lock.json` からの復元では検査しない |
| 検査の対象 | — | GitHub で公開と確認できたリポジトリ | **自前のサイトから配る Skill（今回の surge.sh の形）、GitHub 以外の Git** |
| `git.minimumAge` | 1.13.0（12-29） | 指定した時間がたっていない commit を入れない。既定では、GitHub が署名を確かめた日時も見る | Git 以外の配布元。署名のない commit は、古くても止まる |
| `skills-lock.json` | — | 入れた commit を記録し、`npx skills install` はその commit を取得する | `npx skills update` は新しい commit へ進める |

特に気をつける点は 2 つあります。

- **利用データの送信を止めると、検査も止まります。** `DISABLE_TELEMETRY=1` や `DO_NOT_TRACK=1` を設定している端末では、検査の結果を問い合わせません。会社の標準の設定に入っていないかを確かめてください。
- **エージェントに導入を任せるときは、`-y` を付けさせないでください。** 付けると、`critical` の停止も越えられます。

1 週間待つ設定は次のとおりです（ターミナルで実行。単位は分）。

```powershell
npx skills config set -g git.minimumAge 10080
```

公開から約 2 時間で書き換えられた今回の例なら、書き換え後の commit は待ち時間の間は入りません（本記事の見立て）。ただし、長く待ってから書き換えられると防げませんし、公式の説明も、この日付から安全かどうかは分からないとしています。設定と、commit を固定して差分を読むことは、両方必要です。

### 6-3. 動いてしまったときの被害を小さくする

- 知らない Skill は、普段のブラウザのログイン情報や鍵がない環境（使い捨ての VM など）で先に試す。**WSL やコンテナでも、Windows のドライブやホームフォルダが見えていれば分離になりません**
- エージェントのコマンドの実行を、すべて自動で承認する設定で動かさない
- エージェントに渡すトークンは、対象のリポジトリと期限を絞る

環境の分け方は [Skill / Plugin のセキュリティ](skill-security.md#実行場所ごとの隔離境界を分ける)、権限の渡し方は [AIエージェントのID・認可・委任権限](agent-identity.md) を参照してください。

## 7. チームで先に決めること

次の表を埋めておくと、同じことが起きたときに迷いません（本記事の提案）。

| 決めること | 例 |
|---|---|
| 入れてよい配布元 | 会社が確かめた GitHub の owner だけ。自前のサイトからの配布は使わない |
| 入れる人と承認する人 | リポジトリに入れる Skill は PR で追加し、`SKILL.md` とスクリプトを人が読む |
| エージェントに Skill を探して入れさせてよいか | 探すのはよい。入れるのは人 |
| 更新のしかた | commit で固定し、更新は差分を読んでから |
| 一覧の持ち方 | どの端末・リポジトリに何が入っているかを、`skills-lock.json` から集められるようにする |
| 見つけたときの連絡先と、最初の動き | 切り離す → 連絡する → 別の端末から資格情報を取り消す |

安全な配布元だけを使う仕組みは、[Skill の公開・共有](skill-publishing.md)の社内での配り方も参考になります。

## コミュニティの見方 — Hacker News

> 以下は Hacker News の利用者の意見で、公式の説明でも本記事の確認結果でもありません。

JFrog の報告の[スレッド](https://news.ycombinator.com/item?id=50992330)は、2026-12-30 の確認時点で 334 points・101 comments でした。

- **外部の Skill は要らないという意見**: 自分の作業に合わせて短い Skill を書けば足りる、という声が多く見られました。一方で、特定のライブラリやデザインの Skill には効果があったという反論もあります。
- **エージェントが勝手に入れる心配**: 人が気をつけていても、あいまいな頼み方をするとエージェントが Skill を入れてしまうのではないか、という指摘がありました。
- **置き場所の分離**: ログイン情報のない VM や端末で動かすべきだという意見と、分離した環境に鍵を渡せば同じことだという意見がありました。
- **運営側の書き込み**: skills.sh の担当者を名乗る利用者が対応の状況を説明し、検査に合格しても保証にはならないと書いています。

## 確かめられなかったこと

- 導入数がどう水増しされたか。JFrog も分からないとしています。
- 実際に被害を受けた端末や人の数。
- 同じように、検査に合格したあとで書き換えられた Skill がほかにあるか。
- Vercel の告知の macOS・Linux 向けの案内が、JFrog の 12-22 の更新に合わせて改められるか（2026-12-30 の時点では 12-21 付のまま）。
- `skills` CLI の検査と待ち時間の動作。公式ドキュメントと変更の説明を読んだだけで、実機では試していません。

## 関連ドキュメント

- [Skill / Plugin のセキュリティ](skill-security.md) — 入れる前の確認と、組織での許可範囲の限定
- [skills.sh ガイド](skills-sh.md) — `npx skills` の基本操作と、用途別の Skill
- [Skill の公開・共有](skill-publishing.md) — 社内で確かめた Skill を配る方法
- [AIエージェントのID・認可・委任権限](agent-identity.md) — エージェントに渡すトークンの絞り方
- [生成AIを業務で安全に使う](../business/safety.md) — コードを書かない方向けの確認項目

## 参考リンク

- [LeaderboardCoup - Massive skills.sh campaign](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — 調査報告、12-24 までの更新、片づけの手順、IOC（`提供元`: Community / JFrog Security Research、2026-12-30 確認）
- [Security bulletin: Malicious agent skills listed on skills.sh](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh) — 運営元の告知と対応（`提供元`: Official / Vercel、2026-12-21 公開、2026-12-30 確認）
- [skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) ／ [Troubleshooting and configuration](https://github.com/vercel-labs/skills/blob/main/docs/troubleshooting.md) — `git.minimumAge`、検査、記録のファイル、利用データの送信（`提供元`: Official / Vercel、2026-12-30 確認）
- [vercel-labs/skills #3228](https://github.com/vercel-labs/skills/pull/3228) ／ [#3301](https://github.com/vercel-labs/skills/pull/3301) ／ [releases](https://github.com/vercel-labs/skills/releases) — 検査の結果による停止と、待ち時間の設定（`提供元`: Official / Vercel、2026-12-30 確認）
- [Claude Code — Skills](https://code.claude.com/docs/en/skills) — `!` の行の動きと `disableSkillShellExecution`（`提供元`: Official / Anthropic、2026-12-30 確認）
- [Hacker News: 4k malicious agent skills on skills.sh deliver a Windows infostealer](https://news.ycombinator.com/item?id=50992330) — コミュニティの反応（`提供元`: Community、2026-12-30 確認）
