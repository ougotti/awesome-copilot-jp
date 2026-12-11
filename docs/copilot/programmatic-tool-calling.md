# Copilot CLI のツール呼び出しをまとめると、PR の CI 調査は速くなるか

> **対象ツール**: GitHub Copilot CLI ｜ **実行環境**: CLI（PowerShell 7・GitHub CLI） ｜ **対象読者**: PR の確認を自動化している開発者 ｜ **最終更新**: 2026-12-11

10件の PR を順に開き、CI が失敗したものだけを拾う。モデルが1件読むたびに次の指示を考えると、待ち時間が積み重なります。Copilot の **programmatic tool calling** を有効にすると、モデルは短い JavaScript を作り、`run_program` で複数のツールを呼び、途中の結果を絞って返せます。

**2026-12-10 発表・GitHub 公式・Public Preview。** Copilot CLI は **1.0.123 以降**が対象で、既定はオフです。実行する JavaScript は制限された環境で動き、ファイルやネットワークへのアクセスには既存のツールを使います。呼び出しには通常の権限・フック・サンドボックス設定が適用されます。[GitHub の発表](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)

## 先に正解を決める

2026-12-11、掲載前のこのリポジトリで、作成順に直近10件の PR（#342、#341、#339、#338、#336、#335、#334、#333、#331、#330）を調べました。**取得時の各 PR の head SHA に対する `lint`・`build`・`test` は30件とも成功**でした。#341 は競合解消前の `08ed4d4` を参照しています。これは GitHub のチェック結果を直接集計した値です。この環境の Copilot CLI は 1.0.44 のため、機能オン・オフの所要時間とモデル呼び出し回数は未測定です。

次の PowerShell は、実行した日の直近10件を取得し、PR ごとに小さな JSON を保存します。以降は同じファイルを両条件で使います。GitHub CLI に、対象リポジトリの PR とチェックを読み取れるアカウントでログインしておきます。

```powershell
$repo = 'ougotti/awesome-copilot-jp'
$inputDir = Join-Path ([IO.Path]::GetTempPath()) ("pr-ci-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $inputDir | Out-Null
$pulls = gh api "repos/$repo/pulls?state=all&sort=created&direction=desc&per_page=10"
if ($LASTEXITCODE -ne 0) { throw 'PR 一覧の取得に失敗しました' }
foreach ($pr in ($pulls | ConvertFrom-Json)) {
    $sha = $pr.head.sha
    $pages = gh api --paginate --slurp "repos/$repo/commits/$sha/check-runs?filter=latest&per_page=100"
    if ($LASTEXITCODE -ne 0) { throw "PR #$($pr.number) の取得に失敗しました" }
    $checks = foreach ($page in ($pages | ConvertFrom-Json)) {
        $page.check_runs | Where-Object {
            $_.app.slug -eq 'github-actions' -and $_.name -in 'lint','build','test'
        } | Select-Object name,status,conclusion
    }
    [ordered]@{ number = $pr.number; sha = $sha; checks = @($checks | Where-Object { $_ }) } |
        ConvertTo-Json -Depth 5 |
        Set-Content -Encoding utf8 (Join-Path $inputDir "$($pr.number).json")
}
Set-Location $inputDir
```

取得直後に1件開き、PR 番号・SHA・3種類のチェックの有無を確認します。この記事で「失敗」は `conclusion` が `failure` のものです。欠落、実行中、キャンセル、タイムアウトは「要確認」に含めます。同じ名前のジョブが複数あるリポジトリでは、ワークフローや実行 ID も照合してください。[チェック取得 API](https://docs.github.com/en/rest/checks/runs#list-check-runs-for-a-git-reference)

## 同じ指示をオフとオンで試す

1. `copilot --version` で対象版を確認します。対話画面で `/settings` の **Behavior → programmaticToolCalling** をオフにし、CLI を終了します。
2. 入力フォルダで新規セッションを起動し、次の指示文を実行します。モデル、使用を許可する読み取りツール、入力ファイルは両条件でそろえます。
3. オンの回は対話画面で `/settings programmaticToolCalling on` を実行し、CLI を再起動して同じ指示を使います。**オンでも実際に `run_program` が使われたか**を実行記録で確認します。

> このフォルダの PR 別 JSON を一覧し、ファイルの内容は読み取りツールで調べてください。シェル・外部通信・ファイル変更は使いません。PR 番号順に、failure のジョブを「失敗」、未完了・欠落・その他の非成功を「要確認」として、PR 番号とジョブ名を挙げてください。全件を調べたことが分かるよう、調査した PR 数・成功ジョブ数・失敗ジョブ数も示してください。

失敗ゼロの入力だけでは、読み飛ばして「異常なし」と答えても気づきにくくなります。追加の試験ではフォルダを複製し、成功している1件の `test` を `completed / failure` に、別の1件の `build` を `in_progress / null` に変えて試します。上記の30件なら、期待値は **成功28・失敗1・要確認1** です。変更したのは試験用 JSON だけです。

## 何を数えるか

| 記録する値 | 測り方 |
|---|---|
| 判定の正しさ | 2条件とも対象 PR 数、成功数、失敗・要確認の PR 番号とジョブ名を正解と照合する |
| 所要時間 | 同じモデル・同じ指示を使い、送信から最終回答までを計測する。初回の承認操作も記録する |
| モデル呼び出し回数 | 1セッションの OpenTelemetry トレースで `gen_ai.operation.name` が `chat` の span を数える。ツール実行回数は別に集計する |
| 機能の使用 | オンの回に `run_program` のツール実行が記録されたかを見る。使用されなかった回もそのまま記録する |

トレースをファイルに取る場合は、新しい PowerShell ウィンドウで下記を実行してから Copilot CLI を起動します。ログは入力フォルダの外に保存し、各回で新しいファイル名を使います。[GitHub 公式の OpenTelemetry リファレンス](https://docs.github.com/en/copilot/reference/enterprise-administrators/opentelemetry-reference)

```powershell
$env:COPILOT_OTEL_FILE_EXPORTER_PATH = Join-Path ([IO.Path]::GetTempPath()) ("copilot-" + [guid]::NewGuid() + ".jsonl")
copilot
```

オフ→オン、オン→オフと順序を入れ替え、各条件を少なくとも3回測ります。計測表には各回の値を残し、正解が一致した回で時間の中央値と `chat` の回数を比較します。モデル呼び出しが減っても、入力の読み取りや承認待ちが時間の大半なら、所要時間の差は小さくなります。

関連記事 → [モデル名を伏せて Copilot CLI の出力を比べる](blind-evaluation.md)
