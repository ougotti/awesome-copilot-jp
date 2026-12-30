# GitHub Apps の Workload Federation — CI・AIエージェントの長期鍵を減らす

> **対象ツール**: GitHub Actions・GitHub Apps、CI から利用する AI エージェント ｜ **実行環境**: Cloud / CLI ｜ **対象読者**: 開発者・CI 管理者・組織のセキュリティ担当 ｜ **最終更新**: 2026-12-30

2026-12-18、GitHub は [GitHub Apps の Workload Federation](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/) を **Public Preview** として公開しました。これまでは複数のリポジトリを操作する Actions で GitHub App の秘密鍵を長期保管する必要がありました。新方式では、信頼済みの workflow が実行時に受け取る OIDC token を使い、GitHub App の installation access token を発行できます。

すべての API キーが不要になる機能ではありません。**どの処理が、どのサービスに対して、何の権限を持つのか**が異なれば、認証も別です。特に AI エージェントの CI に導入するときは、AI の推論 API への認証、GitHub リポジトリへの認証、操作を許可する条件を分けて考えます。

本ページは公式資料とリリース内容の確認に基づく解説です。例は架空の構成であり、実際の組織・GitHub App・AWS・モデル API に対する設定変更や認証試験は行っていません。

---

## 1. まずはどの認証を使うか

| やりたいこと | 選択肢 | 実行主体・権限の範囲 | 保存する資格情報 |
|---|---|---|---|
| その workflow が置かれたリポジトリ内だけを扱う | `GITHUB_TOKEN` | Actions がジョブごとに用意する GitHub App installation の token。対象は workflow のリポジトリ。 | 長期鍵の追加は不要。 |
| 別リポジトリも扱う既存の GitHub App を使う | App の秘密鍵で署名した JWT → installation access token | 対象の installation に与えられた権限・リポジトリ。 | App の秘密鍵を安全に保存・更新。 |
| 同一組織内の信頼済み Actions から private GitHub App を使う | Workload Federation（GitHub 公式 / Preview）→ installation access token | 上と同じ installation の権限。追加で federation policy が起動元を制限。 | この経路には App の長期秘密鍵が不要。 |
| AWS の API やクラウドリソースを扱う | 例: GitHub Actions OIDC → AWS STS 一時認証情報 | AWS の IAM role が許された範囲。 | AWS の固定 access key を Actions に保存しない。 |
| OpenAI / Claude の API で推論する | 各モデル提供者の Workload Identity Federation | 各提供者の service account などに対応するアクセス範囲。 | 対応環境・設定でモデル API の長期鍵を減らす。 |

1 つ目で足りるなら、GitHub App を別に作る必要はありません。別リポジトリに対する操作が必要になったら、GitHub App が必要か、Preview の適用条件に当てはまるかを確認します。個人 PC のローカルスクリプトを単に `gh` で動かすケースや、個人所有の GitHub App に、そのまま今回の機能を適用できるわけではありません。ローカル CI か Actions かという実行環境の選択も別の判断です。

## 2. 秘密鍵がなくなるのは「App として認証する部分」

従来の方式では App の秘密鍵を用いて JWT を作成し、GitHub に App 自身として認証します。通常のリポジトリ操作には、その JWT から生成した **installation access token** を使います。秘密鍵そのものを持つプロセスでは、App として新しい token を作り続けられるため、鍵の保管が重要です。

WIF（Workload Identity Federation、ワークロードの ID を別サービスに信頼させる仕組み）では、実行元が既に持っている ID を利用します。GitHub の場合も、**App として認証する資格情報**と、**リポジトリを操作するときの資格情報**は別です。

```text
従来： App の秘密鍵 → App が署名した JWT ─┐
                                        ├→ GitHub App installation access token → GitHub API
WIF： 信頼済み Actions → OIDC token ──────┘
      (GitHub が署名・federation policy を照合)
```

| 資格情報 | 誰が扱うか | 用途 |
|---|---|---|
| App の秘密鍵 | App 管理者・サーバー（従来方式） | App を名乗る JWT の署名。 |
| OIDC token | GitHub Actions のジョブ（WIF 方式） | どの workflow の実行かを示す署名付き資格情報。通常の GitHub API 操作用 token ではない。 |
| installation access token | 承認された App の installation を使う処理 | 与えられたリポジトリと権限で GitHub API を呼ぶ。有効期間は発行から 1 時間。 |

GitHub が提供する `actions/create-github-app-token` は、発行後の token を後続 step に渡せます。既定ではジョブ終了時に失効させます（`skip-token-revoke` を有効にしない場合）。長時間処理に流用したり、別ジョブへそのまま転送したりせず、必要になったジョブで発行する設計を選びます。

根拠: [トークン発行の公式ドキュメント](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app) / [Action の仕様](https://github.com/actions/create-github-app-token)。

## 3. 2026-12-18 の Preview でできる範囲

| 条件 | 2026-12-30 確認時点の仕様 |
|---|---|
| App の所有者 | 組織。GitHub の公式資料ではプランを問わない。 |
| App の公開範囲 | private。その組織内への installation に限定。 |
| 信頼する実行元 | 同一組織の GitHub Actions。issuer として GitHub Actions 以外は、この Preview では非対応。 |
| policy の数 | 1 App につき最大 10（Preview 時点）。1 policy は 1 repository・1 workflow file・1 branch に対応。 |
| 許可条件 | repository・branch・起点の workflow（`workflow_ref`）を完全一致で照合。必要な trigger event（`event_name`）だけを選ぶ。 |
| 任意の追加条件 | `environment`、`job_workflow_ref`（reusable workflow の job に対する条件）など。GitHub が発行する claim を使う。 |
| 対応 Action | `actions/create-github-app-token` v3.5.0 以降。OIDC 方式では `client-id` が必要。旧 `app-id` 入力は非対応。 |

条件は同じ policy 内ではすべてを満たす必要があり、複数 policy のうちいずれかに一致すれば App として認証できます。10 本の policy それぞれを広く許可するより、信頼する workflow を絞るのが基本です。

`workflow_ref` はジョブを呼び出した一番外側の workflow の情報です。reusable workflow 一つを登録して全 caller を許可する形にはなりません。呼び出し元ごとに policy を作り、必要なら追加の `job_workflow_ref` で実際に使う reusable workflow まで限定します。policy の作成は組織 owner または App manager が行います。

直接 REST を呼ぶ場合も、受け付ける audience は `$GITHUB_SERVER_URL/login/oauth` であり、OIDC token を Bearer として渡し、`client_id` を query parameter に入れます。Preview で OIDC を使って App 自身として認証できる API は、installation access token の作成、認証された App の取得、組織・リポジトリ・ユーザーの installation 取得に限定されています。例えば全 installation を列挙する `GET /app/installations` は対象外です。発行済みの installation access token による API 呼び出しは、それぞれの installation の権限内で行えます。App を使う全サービスが一度に鍵不要になる、と判断しないようにします。

根拠: [policy 作成の公式ドキュメント](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app) / [workflow 設定の公式ドキュメント](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps) / [Action v3.5.0 リリース](https://github.com/actions/create-github-app-token/releases/tag/v3.5.0)。

---

## 4. 架空の最小構成 — 別リポジトリを読み取る

架空の組織内で、`sample-ci` の workflow が別の private repository `sample-catalog` の README を読み取れることだけを確認するとします。AI の出力によるコード変更や Issue 作成はまだ実行しません。

### App 管理者が先に決めること

| 項目 | この例での設定 |
|---|---|
| App installation | 組織内の `sample-catalog` だけを対象にする。 |
| App 権限 | Repository の Contents を Read-only。Metadata などの付随する読み取り権限はプラットフォームの仕様に従う。 |
| Federation policy の起動元 | 同一組織の `sample-ci`、`.github/workflows/catalog-read.yml`、`main`、`workflow_dispatch` のみ。 |
| workflow の保護 | `main` の変更時にレビューを必須にし、依存 Action を固定する。 |
| credential 配布 | App の client ID を workflow リポジトリの変数 `APP_CLIENT_ID` に登録する。client ID は識別子であり App の秘密鍵ではない。 |

### workflow 側の例

実行場所は `sample-ci` の GitHub Actions（GitHub-hosted runner の Ubuntu）です。下記を `.github/workflows/catalog-read.yml` に置く例です。設定した組織・App・policy の一致と、対象リポジトリの README の存在を確認した上で、管理者が許可した検証用リポジトリで手動実行します。

```yaml
name: Check catalog access
on:
  workflow_dispatch:

jobs:
  read-catalog:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Create narrowly scoped GitHub App token
        id: app-token
        uses: actions/create-github-app-token@acaece7d8da19e4b5d04e168913c70a76932682e # v3.5.0
        with:
          client-id: ${{ vars.APP_CLIENT_ID }}
          owner: ${{ github.repository_owner }}
          repositories: sample-catalog
          permission-contents: read
      - name: Verify README access without printing its content
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}
          TARGET_OWNER: ${{ github.repository_owner }}
        run: |
          gh api --method GET \
            "repos/$TARGET_OWNER/sample-catalog/contents/README.md" \
            --jq '.type'
```

`uses` は、公式 v3.5.0 リリースの [commit](https://github.com/actions/create-github-app-token/commit/acaece7d8da19e4b5d04e168913c70a76932682e) に固定しています（ドキュメントでは `@v3` または v3.5.0 以降も利用可）。本例はこの版の仕様に合わせた構成例であり、実行検証済みのテンプレートではありません。運用では依存の定期点検を行い、信頼できる更新をレビューしてから固定先を変えます。

注意したいのは、`permissions:` は workflow の `GITHUB_TOKEN` と OIDC token 取得権限の設定であって、**App が発行する installation access token の権限を制限する設定ではない**ことです。`id-token: write` は OIDC token を取得するための指定であり、それ自体でリポジトリや AWS への書込み権限が付くという意味ではありません。その token を受け取るサービス側の信頼条件と認可が必要です。

- App token の権限は `permission-contents: read`、対象 repository は `repositories: sample-catalog` で狭めています。
- Action の `owner` だけを指定して `repositories` を空にすると、その installation の全対象リポジトリに広がります。両方を省いた場合は現在のリポジトリです。
- `permission-*` を省くと installation の権限を引き継ぎます。App や installation が持っていない権限を足すことはできません。
- token や OIDC JWT をログ・モデルへの入力・artifact に書き出しません。権限確認に成功したか、HTTP 応答、実行 ID など必要な情報だけを残します。

これは最小の使用例であり、**token の制限を workflow の善意だけに任せるのではなく、そもそも App の installation を限定する**ことが重要です。

## 5. 認証の成功と、操作の承認は別にする

GitHub の policy は「この workflow に App としての認証を許すか」を決めます。policy に一致した workflow は、installation に与えられた権限を全て持つ token を要求することもできます。policy によって発行 token の要求権限を強制的に絞る仕組みではありません。

そのため、AI の提案を GitHub に反映する処理では、次の境界を設けます。

| 処理 | この例の設計判断 |
|---|---|
| AI がコードを読み、修正案を作る | Read-only のジョブ、または外部書込み権限のないローカル実行で行う。 |
| 人がレビューできる差分を保存する | 必要な成果物だけ、安全な保管先に置く。秘密情報や token を含まないことも確認する。 |
| 承認された変更を別リポジトリへ反映する | 書き込み専用の App・信頼済み workflow/job を分離し、対象リポジトリを限定。環境の保護規則などで実行前に承認を求める。 |
| 失敗時に再試行する | 認証不一致なら停止して設定を確認する。広い権限や旧鍵に自動切替しない。実行済み変更の重複を確認する。 |

branch が `main` であるだけでは安全ではありません。`pull_request_target`、`issue_comment`、`workflow_run` など、書込み権限を持たない人が起点になり得る event でもトークンの条件に一致することがあります。許す event を絞り、信頼の対象となる workflow が外部からの入力をシェルに直接埋め込んだり、未レビューの PR コードを token を持つジョブで実行したりしないようにします。特に AI のコードや指示は未検証の入力として扱います。

さらに `GITHUB_TOKEN` による更新と App installation access token による更新では、連鎖する Actions の挙動も違います。[GITHUB_TOKEN の公式説明](https://docs.github.com/en/actions/concepts/security/github_token) では、一般の event は再帰防止のため新しい workflow を起動しない一方、`workflow_dispatch` / `repository_dispatch` は起動し、特定の PR event（opened・synchronize・reopened）は承認待ちの run になります。App token へ変更すると後続 workflow が動く場合があるので、二重実行や費用増加を検証計画に含めます。WIF にしたから PR の CI が自動的にローカル化されるわけではありません。

## 6. 同じ WIF でも交換先は別サービス

| 宛先 | ID の信頼・対応付け | 交換して得るもの |
|---|---|---|
| GitHub Apps | App の federation policy が GitHub Actions 由来 token の claim を確認。 | GitHub の installation access token。 |
| AWS | IAM が OIDC provider、`aud`、`sub` 等を検証し、role の信頼ポリシーと権限ポリシーを適用。 | AWS STS の一時認証情報。 |
| OpenAI API | API Platform の Workload Identity Provider と service account mapping で外部 ID を project の service account に対応付ける。 | mapped service account の OpenAI API access token。 |
| Codex | 管理対象 ChatGPT workspace 側の federation rule で外部 ID を workspace principal に対応付ける。API Platform の service account mapping とは別。 | mapped workspace principal の Codex 用アクセス。 |
| Claude API | Claude Console の trust rule で外部 ID を service account に対応付ける。 | Anthropic の短期 access token。 |

[GitHub の AWS OIDC 公式ガイド](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) / [OpenAI WIF 公式ガイド](https://developers.openai.com/api/docs/guides/workload-identity-federation) / [Claude WIF 公式ガイド](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation) を参照してください。いずれも公式ドキュメントに基づく比較であり、各サービスに対する実際の設定や交換試験を行ったものではありません。

**GitHub App token を OpenAI や AWS に渡して認証することはできません。** OIDC token の issuer や `aud`、受理する claim、対応する principal と権限が宛先によって違うためです。同じ Actions ジョブから複数サービスを利用する場合も、宛先ごとに正しく設定された trust と専用 credential を使います。個人の ChatGPT や Claude の購読プランを、そのまま任意の API 用 WIF に置き換えるという意味でもありません。

## 7. 移行前後に確かめること

次の表は導入時の確認計画です。実行した結果ではありません。

| 確認対象 | 期待する結果 |
|---|---|
| 対象 default branch・認めた workflow で手動実行 | OIDC token 取得・App token 発行・許可対象の読み取りが成功。 |
| 許可していない branch、別 workflow、別 event | 検証用の安全な環境で呼び出した場合、policy 不一致等で認証が拒否される。本番 policy を広げない。 |
| installation 対象外のテスト用 repository | 読み取りは拒否される（権限により 403/404 等）。別 repository を勝手に探索しない。 |
| token 権限 | App/installation の付与設定と発行要求を確認。書込みの正否は実リソースを変更せず、必要に応じて分離した検証用環境で確認する。 |
| 期限・終了後 | 公式仕様と失効条件を確認し、token を保存しない。保存しなくても実行結果と監査が追える。 |
| 連鎖ワークフロー | trigger・再試行・二重処理・課金を確認。既存のレビュー/承認手順を維持。 |

`401 Federated credential authentication failed` が出たら、policy と必要な claims（機密でない値のみ）を比較し、issuer・audience・workflow・branch・event などを見直します。OIDC token の取得そのものが失敗する場合は job の `id-token: write` 設定、Action が private key を要求する場合は `client-id` 入力と Action のバージョンを確認します。認証成功後の 403/404 は installation 対象や付与された権限も確認する必要があります。credential を生で表示してデバッグしません。

切替はワークフローを一つずつ行います。既存の鍵は、他の workflow や外部サービスが使っていないか棚卸しし、WIF への移行と正常動作を確かめてから削除します。GitHub の公式資料では App の最後の秘密鍵は登録上削除できませんが、秘密鍵のコピーを保持する必要はないと説明しています。最後の鍵を含む取扱いは App 管理者が棚卸しと失効方針を決めます。

復旧時は、変更された workflow と policy をまず停止・切り戻し、App installation を限定し直します。誤発行した token が有効であり得る間は監査・必要な失効を行います。鍵方式がまだ必要なサービスにまで影響を及ぼさないようにします。

---

## 関連ドキュメント

- [AIエージェントのID・認可・委任権限](agent-identity.md) — 認証・認可・承認を区別する設計。
- [AI に PR の承認を任せる前に決めること](ai-pr-approvals.md) — 認証とは別に方針・保護・承認の境界を決める。
- [長時間タスクの信頼性設計](agent-reliability.md) — 再試行、checkpoint、冪等性と失敗時の扱い。

## 参考リンク

- [GitHub Changelog: GitHub Apps now trust Actions workflows as credentials](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/) — 2026-12-18 公開（Official / Preview）。
- [Creating a workload federation policy for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/creating-a-workload-federation-policy-for-a-github-app) — policy 制約、claims、設計上の注意（Official / Preview）。
- [Configuring workload federation for GitHub Apps](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps) — Action の設定、対応 endpoint、移行の確認（Official / Preview）。
- [actions/create-github-app-token v3.5.0](https://github.com/actions/create-github-app-token/releases/tag/v3.5.0) — OIDC 対応リリース（Official / 2026-12-18）。
- [GitHub Actions: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect) — 外部サービスとの ID federation のしくみ（Official）。
