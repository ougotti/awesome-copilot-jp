# 個人のログインに依存せず Copilot SDK を動かす

> **対象ツール**: GitHub Copilot ｜ **実行環境**: Cloud（GitHub App）／ CLI（Node.js） ｜ **対象読者**: 社内ツールの開発者・組織管理者 ｜ **最終更新**: 2026-12-06

社内サーバーが毎晩、ビルド失敗の要点をまとめるとします。担当者の異動やサインアウトで処理が止まらないよう、組織にインストールした GitHub App の短期トークンで Copilot SDK を動かせます。利用料はアプリをインストールした組織に計上されます。

**提供状況**　[2026-10-27 の公式発表](https://github.blog/changelog/2026-10-27-github-copilot-supports-server-to-server-authentication/)では Public Preview でした。[2026-12-03 の GitHub 公式発表](https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/)でサーバー間認証は **GA** になり、既存の Preview 利用者は設定変更不要と案内されています。12月6日確認時点で[組織管理者向けの説明](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-app-copilot-access)には Preview 表記も残っています。本記事では日付の明示された GA 発表を採用しました。

## どの認証経路を選ぶか

| 実行場所 | 使うもの | 確認先 |
|---|---|---|
| 社内サーバーや外部 CI | 組織にインストールした GitHub App の installation access token | アプリの権限、組織のモデル利用ポリシー、予算 |
| 組織所有の GitHub Actions | ワークフローの `GITHUB_TOKEN` | Actions 用の権限と組織課金ポリシー |

以下は社内サーバーの例です。Actions には[公式のワークフロー例](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/server-to-server-tokens)があります。Actions 向けのポリシーは GitHub App の認証経路とは別に管理します。

## GitHub App で起動する

1. Copilot Business / Enterprise の組織で、管理者がアプリからの Copilot 利用条件を確認します。GitHub App の **Organization permissions → Copilot Requests** を **Read-only** にし、対象の組織でインストールまたは権限変更を承認します。
2. 実行基盤が対象組織の installation ID を指定し、[インストールアクセストークンを発行](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)します。発行時に権限を絞る場合、Copilot 用の指定は `"organization_copilot_requests": "read"` です。リポジトリのログ取得などに必要な権限は個別に検討します。
3. 発行済みトークンをジョブの `INSTALLATION_TOKEN` に渡します。アプリの秘密鍵は発行側で管理し、トークンや秘密鍵をログに出さないようにします。

次は `@github/copilot-sdk` を導入した TypeScript プロジェクトで、子プロセスを使うクライアントの初期化部分です。トークン発行と実際のリクエストは含みません。

```typescript
import { CopilotClient, RuntimeConnection } from "@github/copilot-sdk";

const token = process.env.INSTALLATION_TOKEN;
if (!token) throw new Error("INSTALLATION_TOKEN が必要です");

const client = new CopilotClient({
  connection: RuntimeConnection.forStdio(),
  gitHubToken: token,
  useLoggedInUser: false,
});
```

`useLoggedInUser: false` は環境変数を含む認証情報の自動探索を無効にします。この例ではアプリ側で明示的に読み、`gitHubToken` に渡します。既存のランタイムに URI で接続する構成では、そのランタイム側に `COPILOT_GITHUB_TOKEN` を設定します。

## 本番に出す前の確認

- **有効期限**　トークンは1時間で失効します。短い夜間処理では起動時に毎回発行します。長時間処理では期限前に再発行し、上の構成ならクライアントを新しいトークンで再起動します。再開位置を保存し、通知の二重送信を防ぎます。
- **費用**　Read-only でも AI クレジットを消費します。利用状況 CSV の `app_client_id` と組織のインストール一覧の `client_id` を照合します。アプリごとの予算は設定できないため、組織予算の上限到達時に通知だけで済ませるか、利用も停止するかを確認します。
- **停止手順**　試験用アプリで、管理者がアプリを一時停止した後に新しい要求が通らないことを確認します。アンインストールでもアクセスを止められます。他の処理が同じアプリを使っていないかも確認します。

設定と更新方法は [GitHub 公式 SDK ガイド](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/server-to-server-tokens)に基づきます。夜間処理は設計例で、実組織での認証・課金は検証していません。
