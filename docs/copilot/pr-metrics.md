# Copilot の導入効果を PR データでどう測るか

> **対象ツール**: GitHub Copilot ｜ **実行環境**: Cloud（GitHub REST API）／ CLI（PowerShell 7） ｜ **対象読者**: 開発リーダー・組織管理者 ｜ **最終更新**: 2026-12-06

「先月マージした PR の何割を Copilot がレビューしたか」は、利用状況を知る手掛かりになります。「レビュー待ちが短くなったか」を調べるには、PR ごとの時刻も必要です。まずこの二つを分けます。

[GitHub の公式発表（2026-12-04）](https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/)で、組織・Enterprise のユーザー別レポート（1日・28日）に `pull_requests` が追加されました。従来の組織集計に加え、どの工程で Copilot を使ったかをユーザー単位で追えます。

## マージした PR を分母にする

以下は架空のチームの例です。同じ期間のユーザー別レポートに含まれる行を合計しました。

| 知りたいこと | 分子 ÷ 分母（`pull_requests` 内） | 例 |
|---|---|---|
| 作成を cloud agent に任せた割合 | `total_created_by_copilot` ÷ `total_created` | 12 / 60 = 20% |
| マージ前に Copilot のレビューを受けた割合 | `total_merged_reviewed_by_copilot` ÷ `total_merged` | 30 / 40 = 75% |
| マージしたうち cloud agent が作成した割合 | `total_merged_created_by_copilot` ÷ `total_merged` | 8 / 40 = 20% |

8 ÷ 12 を「AI が作った PR の採用率」とすると、前月作成して今月マージした PR が分子に混ざります。採用率を調べるなら作成日で対象を固定し、同じ PR 番号を一定期間追跡します。分母がゼロの期間は集計対象外とします。

## 組織の直近28日を取得する

Copilot usage metrics ポリシーを有効にし、組織オーナーまたは `View Organization Copilot Metrics` 権限のあるユーザーで GitHub CLI にログインします。トークンにも[取得用の権限](https://docs.github.com/en/rest/copilot/copilot-usage-metrics)が必要です。以下は PowerShell 7 用です。組織名を置き換えてください。

```powershell
$org = 'YOUR-ORG'
$json = gh api "orgs/$org/copilot/metrics/reports/users-28-day/latest"
if ($LASTEXITCODE -ne 0) { throw 'レポートの取得に失敗しました' }
$report = $json | ConvertFrom-Json
if (-not $report.download_links) { throw 'ダウンロード先がありません' }
$merged = $reviewed = 0
foreach ($url in $report.download_links) {
    $data = (Invoke-WebRequest -Uri $url -ErrorAction Stop).Content
    if ($data -is [byte[]]) { $data = [Text.Encoding]::UTF8.GetString($data) }
    foreach ($line in ($data -split "\n")) {
        if (-not $line.Trim()) { continue }
        $pr = ($line | ConvertFrom-Json -ErrorAction Stop).pull_requests
        if ($null -eq $pr.total_merged -or $null -eq $pr.total_merged_reviewed_by_copilot) {
            throw 'PR 指標のない行があります。対象期間と形式を確認してください'
        }
        $merged += $pr.total_merged
        $reviewed += $pr.total_merged_reviewed_by_copilot
    }
}
$report | Select-Object report_start_day, report_end_day
if ($merged -gt 0) { '{0}/{1} ({2:P1})' -f $reviewed, $merged, ($reviewed / $merged) }
else { 'マージ件数がゼロのため算出対象外' }
```

API は有効期限付きの URL を複数返すことがあります。全ファイルを読み、URL と個人別の明細は共有しません。上の例は返された全ユーザーが対象です。チーム単位に絞る場合は、集計前に対象メンバーの ID と照合します。

## 数字の読み違いを防ぐ

- **欠けている日をゼロにしない。** ユーザーの行が出るのは Copilot を利用した日だけです。組織全体の割合には組織レポートを使います。28日分のレポートを毎日足すと期間が重複します。
- **レビューの向きを確認する。** `total_reviewed` は本人が他者の PR をレビューした件数、`total_reviewed_by_copilot` は本人に帰属する PR を Copilot がレビューした件数です。cloud agent の PR は起動した人に帰属します。
- **導入効果は別に検証する。** 例として、同じリポジトリで規模の近い PR を選び、導入前後の「レビュー依頼から最初の人のレビューまで」の中央値と、マージ後7日以内の差し戻し率を並べます。利用率が上がっても待ち時間が変わらなければ、担当者の割り当てや確認待ちを調べます。
- **数え方の変更をまたいで比べない。** 2026-12-10 から、code review が cloud agent の利用として数えられなくなり、code review の `session_count` も 1 回のレビューを 1 として数えるようになりました。過去の日は直されません。詳しくは[Copilot の利用指標の数え方が変わるとき](metrics-definition-changes.md)を参照してください。

[公式の項目定義](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/metrics-api-fields)も参照してください。集計例は本ガイドの提案です。実組織のデータは使用していません。
