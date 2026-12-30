# Instructions 一覧と活用ガイド

> **対象ツール**: GitHub Copilot ｜ **実行環境**: IDE（VS Code 等）／ CLI ｜ **対象読者**: エンジニア ｜ **最終更新**: 2026-12-30

> [github/awesome-copilot](https://github.com/github/awesome-copilot) で公開されている **197 個の Instructions** を日本語で解説します。
>
> **2026-10-16 の点検**: upstream で統合・削除された `powershell-pester-5`（→ `powershell-pester-6`）と Java の移行 3 件（→ `java-upgrade`）を差し替え、掲載が漏れていた `ansible` を追加しました。

## Instructions とは

Instructions は、特定のファイルパターン（例: `*.py`, `*.tsx`）に対して Copilot が従うべきコーディング規約やベストプラクティスを定義するファイルです。一度設定すれば、該当ファイルを編集するたびに**自動的に適用**されます。

### 設定方法

```
.github/
  instructions/
    go.instructions.md
    nextjs.instructions.md
```

ファイル先頭の YAML フロントマターで適用対象を指定します：

```yaml
---
applyTo: "**/*.py"
---
```

---

## カテゴリ別 Instructions 一覧

### プログラミング言語

#### Python

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`python-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/python-mcp-server.instructions.md) | FastMCP を使った MCP サーバー開発ガイド | MCP サーバーを Python で構築 |
| [`copilot-sdk-python.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/copilot-sdk-python.instructions.md) | GitHub Copilot SDK（Python）の使い方 | Copilot を組み込んだアプリ開発 |
| [`langchain-python.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/langchain-python.instructions.md) | LangChain フレームワークの規約 | LLM アプリ開発 |
| [`playwright-python.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/playwright-python.instructions.md) | Playwright（Python）のテスト規約 | E2E テスト |

---

#### C# / .NET

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`csharp.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/csharp.instructions.md) | C# 14 / ASP.NET Core 10 のベストプラクティス | .NET 開発全般 |
| [`csharp-ja.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/csharp-ja.instructions.md) | C# 規約（日本語版） | 日本語チーム向け |
| [`csharp-ko.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/csharp-ko.instructions.md) | C# 規約（韓国語版） | 韓国語チーム向け |
| [`csharp-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/csharp-mcp-server.instructions.md) | C# での MCP サーバー開発 | MCP サーバー構築 |
| [`copilot-sdk-csharp.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/copilot-sdk-csharp.instructions.md) | Copilot SDK（C#）の使い方 | Copilot 組み込みアプリ |
| [`dotnet-architecture-good-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dotnet-architecture-good-practices.instructions.md) | .NET アーキテクチャパターン | 大規模 .NET プロジェクト |
| [`dotnet-framework.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dotnet-framework.instructions.md) | .NET Framework（レガシー）規約 | レガシーシステム保守 |
| [`dotnet-upgrade.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dotnet-upgrade.instructions.md) | .NET バージョンアップ移行ガイド | フレームワーク移行 |
| [`dotnet-maui.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dotnet-maui.instructions.md) | .NET MAUI クロスプラットフォーム開発 | モバイル/デスクトップアプリ |
| [`dotnet-maui-9-to-dotnet-maui-10-upgrade.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dotnet-maui-9-to-dotnet-maui-10-upgrade.instructions.md) | MAUI 9 → 10 移行 | MAUI アップグレード |
| [`dotnet-wpf.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dotnet-wpf.instructions.md) | WPF デスクトップアプリ（MVVM） | Windows デスクトップ |
| [`mvvm-toolkit.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/mvvm-toolkit.instructions.md) | CommunityToolkit.Mvvm のコーディング規約 | WPF / WinUI / MAUI の MVVM 実装 |
| [`csharp-razorpages.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/csharp-razorpages.instructions.md) | Razor Pages の設計・セキュリティ規約 | ASP.NET Core Razor Pages 開発 |
| [`blazor.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/blazor.instructions.md) | Blazor コンポーネント開発 | .NET Web UI |
| [`aspnet-rest-apis.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/aspnet-rest-apis.instructions.md) | ASP.NET Core REST API 設計 | Web API 構築 |
| [`winui3.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/winui3.instructions.md) | WinUI 3 / Windows App SDK デスクトップアプリ規約 | Windows デスクトップアプリ |

**[csharp.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/csharp.instructions.md)** の主なルール:
- PascalCase（public）、camelCase（private）、インターフェースは `I` プレフィックス
- `== null` ではなく `is null` / `is not null` を使用
- Nullable 参照型を適切に実装
- パターンマッチングと switch 式を積極的に活用
- public API には `<example>` 付き XML ドキュメントコメント

---

#### Java

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`java-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/java-mcp-server.instructions.md) | Java での MCP サーバー開発（Project Reactor） | MCP サーバー構築 |
| [`copilot-sdk-java.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/copilot-sdk-java.instructions.md) | GitHub Copilot SDK（Java）の開発ガイド | Copilot 組み込み Java アプリ開発 |
| [`java-upgrade.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/java-upgrade.instructions.md) | Maven / Gradle の Java バージョンを変えるときに、[`java-upgrade`](https://github.com/github/awesome-copilot/tree/main/skills/java-upgrade) Skill を使うよう案内する。Skill が現在の版を判定し、11 → 17・17 → 21・21 → 25 の該当する手順だけを読み込む | Java バージョンアップ |
| [`springboot.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/springboot.instructions.md) | Spring Boot 開発規約 | Spring Boot アプリ |
| [`springboot-4-migration.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/springboot-4-migration.instructions.md) | Spring Boot 4 への移行 | Spring Boot アップグレード |
| [`quarkus.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/quarkus.instructions.md) | Quarkus クラウドネイティブ Java | 軽量 Java マイクロサービス |
| [`quarkus-mcp-server-sse.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/quarkus-mcp-server-sse.instructions.md) | Quarkus での MCP サーバー（SSE） | MCP + Quarkus |
| [`java-junit5-assertions.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/java-junit5-assertions.instructions.md) | JUnit 5 アサーションのベストプラクティス | Java テスト記述 |
| [`intellij-java-kotlin.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/intellij-java-kotlin.instructions.md) | IntelliJ IDEA での Java / Kotlin 開発規約（Gradle・Maven をビルドの正とし、IDE 設定に依存しない検証を求める） | IntelliJ IDEA で Java / Kotlin を開発 |

> **2026-10-14 の変更**: 以前の `java-11-to-java-17-upgrade`・`java-17-to-java-21-upgrade`・`java-21-to-java-25-upgrade` の 3 つの Instructions は、upstream で `java-upgrade` Skill にまとめられました。版ごとの移行手順は Skill 側にあります。

**[intellij-java-kotlin.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/intellij-java-kotlin.instructions.md)** の主なルール:
- **ビルド設定が正**: 依存・ソースセット・コンパイラオプションは Gradle / Maven 側で定義し、IntelliJ の Project Structure だけで設定しない
- **JDK の整合**: プロジェクト SDK・言語レベル・Gradle JVM・Maven の JDK をビルド設定に合わせ、最新 JDK やプレビュー機能を既定で選ばない
- **意味論的リファクタリング**: テキスト置換ではなく Rename / Move / Change Signature / Safe Delete を使い、Java/Kotlin 相互運用と公開 API への影響を差分で確認
- **IDE のグリーンは CI の代替にならない**: CI と同じラッパー・タスク・プロファイルをコマンドラインで実行して検証
- **IDE メタデータを持ち込まない**: `.idea/workspace.xml`・ローカルの SDK 絶対パス・`build/` などをコミットしない
- 有料版 IntelliJ 機能や追加プラグインを前提にせず、IDE 操作ができない環境では同等のソース／ビルド編集で代替する

---

#### Go

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`go.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/go.instructions.md) | Go 開発の基本規約（Effective Go 準拠） | Go プロジェクト全般 |
| [`go-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/go-mcp-server.instructions.md) | Go での MCP サーバー開発 | MCP サーバー構築 |
| [`copilot-sdk-go.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/copilot-sdk-go.instructions.md) | Copilot SDK（Go）の使い方 | Copilot 組み込みアプリ |

**[go.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/go.instructions.md)** の主なルール:
- `package` 宣言の重複禁止（各ファイル 1 つのみ）
- インターフェースを受け取り、具象型を返す
- エラーは即座にチェック、`fmt.Errorf` で `%w` を使ってラップ
- `interface{}` の代わりに `any` を使用（Go 1.18+）
- `io.Reader` ストリームは 1 回限り読み取り可能

---

#### TypeScript / JavaScript

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`typescript-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/typescript-mcp-server.instructions.md) | TypeScript での MCP サーバー開発 | MCP サーバー構築 |
| [`copilot-sdk-nodejs.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/copilot-sdk-nodejs.instructions.md) | Copilot SDK（Node.js）の使い方 | Copilot 組み込みアプリ |
| [`nodejs-javascript-vitest.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/nodejs-javascript-vitest.instructions.md) | Vitest を使った Node.js テスト | Vite プロジェクトのテスト |

---

#### Rust

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`rust.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/rust.instructions.md) | Rust 開発規約（所有権、Result 型） | Rust プロジェクト全般 |
| [`rust-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/rust-mcp-server.instructions.md) | Rust での MCP サーバー開発（rmcp SDK） | MCP サーバー構築 |

**[rust.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/rust.instructions.md)** の主なルール:
- 所有権移動より借用（`&T`）を優先
- `Result<T, E>` で回復可能なエラーを処理、ライブラリでは `unwrap()` 禁止
- `Debug`, `Clone`, `PartialEq`, `From`, `Default` トレイトを適切に実装
- `unsafe` は最小限に、必ずドキュメント化
- `cargo fmt`, `cargo clippy`, `cargo test` でコード品質を維持

---

#### その他の言語

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`ruby-on-rails.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/ruby-on-rails.instructions.md) | Ruby on Rails 規約（Fat Model, Skinny Controller） | Rails アプリ開発 |
| [`ruby-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/ruby-mcp-server.instructions.md) | Ruby での MCP サーバー開発 | MCP サーバー構築 |
| [`php-symfony.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/php-symfony.instructions.md) | Symfony フレームワーク規約 | PHP Web 開発 |
| [`php-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/php-mcp-server.instructions.md) | PHP での MCP サーバー開発 | MCP サーバー構築 |
| [`moodle.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/moodle.instructions.md) | Moodle プラグイン・テーマ開発規約（PHP） | Moodle LMS 開発 |
| [`kotlin-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/kotlin-mcp-server.instructions.md) | Kotlin での MCP サーバー開発 | MCP サーバー構築 |
| [`swift-swiftui-swiftdata.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/swift-swiftui-swiftdata.instructions.md) | Swift・SwiftUI・SwiftData 開発規約（`**/*.swift`、Swift 6 並行処理・状態管理・永続化） | Apple プラットフォームのアプリ開発 |
| [`swift-mcp-server.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/swift-mcp-server.instructions.md) | Swift での MCP サーバー開発 | MCP サーバー構築 |
| [`dart-n-flutter.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dart-n-flutter.instructions.md) | Dart / Flutter 開発規約 | モバイルアプリ開発 |
| [`scala2.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/scala2.instructions.md) | Scala 2 開発規約 | Scala プロジェクト |
| [`scala-spark.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/scala-spark.instructions.md) | Scala + Apache Spark ベストプラクティス（DataFrame、パフォーマンスチューニング、Delta Lake） | Spark データ処理・分析 |
| [`clojure.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/clojure.instructions.md) | Clojure 開発規約 | Clojure プロジェクト |
| [`r.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/r.instructions.md) | R 言語開発規約 | データ分析/統計 |
| [`apex.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/apex.instructions.md) | Salesforce Apex 開発規約 | Salesforce 開発 |
| [`lwc.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/lwc.instructions.md) | Lightning Web Components 規約 | Salesforce UI 開発 |
| [`coldfusion-cfc.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/coldfusion-cfc.instructions.md) | ColdFusion CFC 規約 | ColdFusion 開発 |
| [`coldfusion-cfm.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/coldfusion-cfm.instructions.md) | ColdFusion CFM 規約 | ColdFusion 開発 |
| [`powershell.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/powershell.instructions.md) | PowerShell スクリプト規約 | 自動化スクリプト |
| [`shell.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/shell.instructions.md) | シェルスクリプト規約 | Bash/Sh スクリプト |
| [`makefile.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/makefile.instructions.md) | Makefile 規約 | ビルド自動化 |
| [`godot-4-gdscript.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/godot-4-gdscript.instructions.md) | GDScript 2.0 の型、注釈、`await`、シグナル、RPC | Godot 4 の開発・Godot 3 からの移行 |

Swift の規約は `applyTo: "**/*.swift"` で該当ファイルに適用します。SwiftUI の状態管理・アクセシビリティ、SwiftData の actor 境界とスキーマ移行、Swift Testing、導入済み SDK に応じた API の availability を扱います。既存プロジェクトの deployment target を確認し、規約だけで実装・ビルドの検証を済ませないでください。

---

### Web フレームワーク

#### React / Next.js

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`nextjs.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/nextjs.instructions.md) | Next.js 16+（App Router、Server Components） | Next.js フルスタック |
| [`nextjs-tailwind.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/nextjs-tailwind.instructions.md) | Next.js + Tailwind CSS | スタイリング統合 |
| [`bulma-v1.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/bulma-v1.instructions.md) | Bulma v1 の Dart Sass モジュール、CSS 変数、テーマとグリッド | Bulma v1 の導入・0.9 からの移行 |

**[nextjs.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/nextjs.instructions.md)** の主なルール:
- `app/` ディレクトリ（App Router）を使用、Server Components がデフォルト
- Server Component 内で `next/dynamic` + `{ ssr: false }` は使用禁止
- `unstable_cache` より Cache Components（`use cache` ディレクティブ）を優先
- Server Components から自身の Route Handlers を呼び出さない（`lib/` に共通ロジックを抽出）
- `NEXT_PUBLIC_` 変数はビルド時にインライン化される

---

#### Svelte / Astro

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`svelte.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/svelte.instructions.md) | Svelte 5（Runes: $state, $derived, $effect） | Svelte アプリ開発 |
| [`astro.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/astro.instructions.md) | Astro フレームワーク | コンテンツ駆動サイト |

**[svelte.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/svelte.instructions.md)** の主なルール:
- Svelte 5 Runes を使用: `$state()` でリアクティブ状態、`$derived()` で計算値
- 状態同期には `$effect()` より `$derived()` を優先（effect は副作用専用）
- SSR ではグローバル `$state` モジュールを避ける（リクエスト間データ漏洩防止）
- SvelteKit の `+page.server.ts` でサーバーサイドデータロード
- `{#snippet}` ブロックで再利用可能なテンプレートロジック

---

#### その他のフレームワーク

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`nestjs.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/nestjs.instructions.md) | NestJS（DI、モジュール構成） | Node.js バックエンド |
| [`tanstack-start-shadcn-tailwind.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/tanstack-start-shadcn-tailwind.instructions.md) | TanStack Start + shadcn/ui + Tailwind | モダン React スタック |
| [`tailwind-v4-vite.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/tailwind-v4-vite.instructions.md) | Tailwind CSS v4 + Vite | スタイリング |
| [`oqtane.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/oqtane.instructions.md) | Oqtane フレームワーク | .NET CMS |
| [`wordpress.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/wordpress.instructions.md) | WordPress 開発規約 | WordPress サイト |
| [`vue.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/vue.instructions.md) | Vue 3 開発標準（Composition API、Pinia、Vue Router、TypeScript、SSR、セキュリティ） | Vue 3 アプリ開発 |

---

### インフラ・DevOps

#### Terraform / IaC

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`terraform.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/terraform.instructions.md) | Terraform 基本規約 | IaC 全般 |
| [`terraform-azure.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/terraform-azure.instructions.md) | Terraform for Azure | Azure インフラ |
| [`terraform-sap-btp.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/terraform-sap-btp.instructions.md) | Terraform for SAP BTP | SAP クラウド |
| [`generate-modern-terraform-code-for-azure.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/generate-modern-terraform-code-for-azure.instructions.md) | Azure 向け最新 Terraform コード生成 | Azure IaC |
| [`azure-verified-modules-terraform.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-verified-modules-terraform.instructions.md) | Azure Verified Modules（Terraform） | 検証済みモジュール |
| [`ansible.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/ansible.instructions.md) | Ansible の規約とベストプラクティス（`*.yaml` / `*.yml` に適用） | Ansible の playbook・role |

**[terraform.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/terraform.instructions.md)** の主なルール:
- 最新の安定版 Terraform とプロバイダーを使用
- 認証情報は AWS Secrets Manager / SSM Parameter Store に保存（state ファイルに含めない）
- 機密変数には `sensitive = true` を設定
- 単一リソースのためにモジュールを作成しない（過剰な抽象化を避ける）
- `terraform fmt`, `terraform validate`, `tflint` でコード品質を維持
- `terraform-docs` でドキュメント生成

---

#### Kubernetes / コンテナ

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`kubernetes-manifests.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/kubernetes-manifests.instructions.md) | Kubernetes マニフェスト規約 | K8s デプロイ |
| [`kubernetes-deployment-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/kubernetes-deployment-best-practices.instructions.md) | K8s デプロイのベストプラクティス | 本番環境デプロイ |
| [`containerization-docker-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/containerization-docker-best-practices.instructions.md) | Docker コンテナ化のベストプラクティス | コンテナ開発 |

**[kubernetes-manifests.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/kubernetes-manifests.instructions.md)** の主なルール:
- 標準ラベル: `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`
- セキュリティ: non-root 実行、`readOnlyRootFilesystem: true`、全 capabilities drop
- リソース requests/limits を定義、本番では Guaranteed QoS
- liveness, readiness, startup probes を実装
- `kubectl apply --dry-run`, kubeconform, ポリシーバリデーター（OPA Conftest, Kyverno）でデプロイ前検証

**[containerization-docker-best-practices.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/containerization-docker-best-practices.instructions.md)** の主なルール:
- マルチステージビルドでビルド時/ランタイム依存を分離
- 最小限のベースイメージ（Alpine, distroless）でアタックサーフェスを削減
- non-root ユーザーでコンテナ実行
- `.dockerignore` で不要なビルドコンテキストを除外
- hadolint, Trivy でイメージスキャン

---

#### CI/CD

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`github-actions-ci-cd-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/github-actions-ci-cd-best-practices.instructions.md) | GitHub Actions CI/CD 規約 | CI/CD パイプライン |
| [`azure-devops-pipelines.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-devops-pipelines.instructions.md) | Azure DevOps Pipelines | Azure DevOps CI/CD |
| [`devops-core-principles.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/devops-core-principles.instructions.md) | DevOps の基本原則 | DevOps 文化導入 |

**[github-actions-ci-cd-best-practices.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/github-actions-ci-cd-best-practices.instructions.md)** の主なルール:
- 説明的な `name` と適切な `on` トリガー、`fetch-depth: 1` で最適化
- `GITHUB_TOKEN` は最小権限、クラウド認証には OIDC を使用
- `hashFiles` と `restore-keys` でキャッシュ最適化
- 本番デプロイ前に包括的なテスト（unit, integration, E2E）
- ロールバック手順、自動ヘルスチェック、デプロイ承認を確立

---

#### Azure

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`bicep-code-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/bicep-code-best-practices.instructions.md) | Azure Bicep 規約 | Azure IaC |
| [`azure-verified-modules-bicep.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-verified-modules-bicep.instructions.md) | Azure Verified Modules（Bicep） | 検証済みモジュール |
| [`azure-functions-typescript.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-functions-typescript.instructions.md) | Azure Functions（TypeScript） | サーバーレス |
| [`azure-functions-csharp.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-functions-csharp.instructions.md) | Azure Functions（C# 分離ワーカーモデル） | サーバーレス |
| [`azure-durable-functions-csharp.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-durable-functions-csharp.instructions.md) | Azure Durable Functions（C#） | ステートフルワークフロー |
| [`azure-logic-apps-power-automate.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-logic-apps-power-automate.instructions.md) | Logic Apps / Power Automate | ワークフロー自動化 |
| [`azure-iot-edge-architecture.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-iot-edge-architecture.instructions.md) | Azure IoT Edge 前提のアーキテクチャ検討手順 | スマートシティ / エッジ IoT 設計 |
| [`azure-naming.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-naming.instructions.md) | Azure CAF 準拠のリソース命名規約 | Azure インフラ命名の標準化 |
| [`microsoft-foundry.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/microsoft-foundry.instructions.md) | Microsoft Foundry SDK（Python）エージェント開発規約 | `azure-ai-projects` v2 を使った Foundry エージェント実装 |
| [`azure-apim-ai-gateway.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/azure-apim-ai-gateway.instructions.md) | API Management を生成 AI ゲートウェイとして構成する規約 | LLM API の前段でトークン制御・認証・キャッシュ・コンテンツ安全性を集約 |

**[bicep-code-best-practices.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/bicep-code-best-practices.instructions.md)** の主なルール:
- lowerCamelCase で命名（変数、パラメーター、リソース）
- パラメーターはファイル先頭に配置、`@description` デコレーター付き
- `reference()` や `resourceId()` の代わりにシンボリック名でリソース参照
- `uniqueString()` で意味のある一意のリソース名を生成
- シークレットを outputs に含めない

**[azure-apim-ai-gateway.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/azure-apim-ai-gateway.instructions.md)** の主なルール:
- 適用対象は APIM のポリシー XML と Bicep（`**/policies/**`、`**/*.bicep` など）
- 特定プロバイダー向けではなく、**プロバイダー非依存の `llm-*` ポリシー**を優先する
- レート制限は**リクエスト数ではなくトークン数**で行う（`llm-token-limit`）。上限超過のプロンプトはバックエンドへ送る前に拒否する
- 認証はマネージド ID を使い、**対象モデルに応じてロールとトークンの audience を合わせる**（Azure OpenAI は Cognitive Services OpenAI User、その他の Foundry モデルは Cognitive Services User）
- `llm-emit-token-metric` でトークン消費を Application Insights へ送り、コストを按分する。**メトリクスのカーディナリティは低く保つ**
- セマンティックキャッシュは**認証済みの呼び出し元ごとに分割**する（利用者をまたぐ情報漏れを防ぐ）
- ポリシーの**順序に依存**するため、記述順と対象 SKU の対応可否を必ず確認する

> Copilot は APIM のポリシーについて、そのままでは無効または安全でない設定を提案しがちです。この Instructions は、その既定挙動を是正することを目的にしています。

---

#### AWS

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`aws-appsync.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/aws-appsync.instructions.md) | AWS AppSync Event API ハンドラー実装規約 | AppSync イベント駆動 API 開発 |

---

### テスト

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`playwright-typescript.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/playwright-typescript.instructions.md) | Playwright（TypeScript）E2E テスト | ブラウザ自動テスト |
| [`playwright-python.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/playwright-python.instructions.md) | Playwright（Python）E2E テスト | ブラウザ自動テスト |
| [`playwright-dotnet.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/playwright-dotnet.instructions.md) | Playwright（.NET）E2E テスト | ブラウザ自動テスト |
| [`qa-engineering-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/qa-engineering-best-practices.instructions.md) | QA エンジニアリング全般のベストプラクティス | テスト戦略・設計・自動化・不具合管理 |
| [`powershell-pester-6.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/powershell-pester-6.instructions.md) | Pester v6 の規約に基づく PowerShell テスト | PowerShell スクリプトの自動テスト |

**[playwright-typescript.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/playwright-typescript.instructions.md)** の主なルール:
- アクセシビリティ優先のセレクター: `getByRole()`, `getByLabel()`（脆弱な CSS セレクターを避ける）
- 自動リトライ付きアサーション（`await` プレフィックス）
- Playwright 組み込みの自動待機を活用（ハードコードした wait を避ける）
- `test.step()` でインタラクションをグループ化
- `tests/` ディレクトリに `<feature>.spec.ts` 形式で保存

**[powershell-pester-6.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/powershell-pester-6.instructions.md)** の主なルール:
- 適用対象は `*.Tests.ps1`。対象は PowerShell 5.1 および 7.4 以降
- コードは Pester のブロック内にのみ置く。**スクリプト直下で処理を実行しない**
- テスト対象の関数は `BeforeAll` の中でドットソースして読み込む
- 構造は `Describe` → `Context` → `It`。準備・後始末は `BeforeAll` / `BeforeEach` / `AfterEach` / `AfterAll`
- テストの**組み立ては `BeforeDiscovery`**、実行時の状態初期化は `BeforeAll` と役割を分ける
- データ駆動テストは `-ForEach` / `-TestCases` を使う

**v6 で変わった点**（v5 以前からの移行時に効きます）:
- v6 は**ファイル単位で処理する**ため、ファイルをまたいだ discovery 時の副作用が効かない。テストファイルは**単体で実行できる状態**にする
- 非推奨だった挙動が**厳格に適用される**
- `Assert-MockCalled` は廃止。`Should -Invoke` を使う
- モックのパラメーターフィルターに一致しない呼び出しが、**実コマンドへ流れなくなった**
- テストケースの `$null` や空配列は**エラーになる**。許容するには `-AllowNullOrEmptyForEach` を付ける
- `Set-ItResult -Pending` は廃止。`-Inconclusive` または `-Skipped` を使う

---

### セキュリティ・品質

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`security-and-owasp.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/security-and-owasp.instructions.md) | OWASP Top 10 ベースのセキュア コーディング | セキュリティ対策 |
| [`performance-optimization.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/performance-optimization.instructions.md) | パフォーマンス最適化ガイド | パフォーマンス改善 |
| [`a11y.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/a11y.instructions.md) | アクセシビリティ（WCAG 2.2 Level AA） | アクセシビリティ対応 |
| [`markdown-accessibility.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/markdown-accessibility.instructions.md) | Markdown アクセシビリティガイドライン（GitHub ベスト5） | ドキュメントの a11y 対応 |
| [`code-review-generic.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/code-review-generic.instructions.md) | 汎用コードレビューガイドライン | コードレビュー |
| [`self-explanatory-code-commenting.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/self-explanatory-code-commenting.instructions.md) | 自己説明的なコードとコメント | コード可読性 |
| [`object-calisthenics.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/object-calisthenics.instructions.md) | Object Calisthenics（コード品質練習） | コード品質向上 |
| [`oop-design-patterns.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/oop-design-patterns.instructions.md) | OOP デザインパターン（GoF パターン・SOLID 原則） | オブジェクト指向設計 |
| [`exclude-prompt-data.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/exclude-prompt-data.instructions.md) | プロンプト由来の指示文やメタ情報を成果物へ混入させないルール | ドキュメント・コード生成時の情報漏えい防止 |
| [`use-cliche-data-in-docs.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/use-cliche-data-in-docs.instructions.md) | ドキュメント・サンプルには実データでなく架空プレースホルダーを使用するルール | ドキュメント・サンプルコード記述 |
| [`attester-verify-packages.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/attester-verify-packages.instructions.md) | PyPI・npm パッケージ名を attester.dev オラクルで存在確認してからインストール・インポートするルール | 幻覚パッケージ名の混入防止 |

**[security-and-owasp.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/security-and-owasp.instructions.md)** の主なルール:
- 最小権限の原則、「デフォルト拒否」パターン
- データベースにはパラメータ化クエリのみ使用（SQL インジェクション対策）
- パスワードハッシュには Argon2, bcrypt、機密データ暗号化には AES-256
- シークレットは環境変数またはシークレット管理サービスから読み込み
- セッション Cookie に `HttpOnly`, `Secure`, `SameSite=Strict`、レート制限を実装

**[a11y.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/a11y.instructions.md)** の主なルール:
- WCAG 2.2 Level AA を満たす（可能な限り超える）
- 全インタラクティブ要素がキーボードナビゲーション可能、フォーカスインジケーター表示
- テキストコントラスト比 4.5:1 以上（大きいテキストは 3:1）
- 適切なセマンティクス（name, role, value, states, properties）とランドマーク使用
- フォーム要素にラベル、必須フィールドには `aria-required="true"`

**[attester-verify-packages.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/attester-verify-packages.instructions.md)** の主なルール:
- `requirements.txt`, `package.json` 等への追加前や `import` 前に attester.dev オラクル（無料・キーレス）でパッケージ名を検証
- USENIX Security 2025 研究でモデルが提案するパッケージ名の 5.2〜21.7% が実在しないことが判明
- `exists: false` の場合はインストール・インポートせず、`closest_match` を提示してユーザーに確認
- `typosquat_adjacent: true` はタイポやハルシネーション名の強いシグナルとして扱い、絶対にインストールしない
- 1 日 25 リクエストの無料枠（UTC 00:00 リセット）。429 エラー時はチェックをスキップしたことを明示して続行

---

### データベース

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`mongo-dba.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/mongo-dba.instructions.md) | MongoDB DBA 規約 | MongoDB 管理 |
| [`ms-sql-dba.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/ms-sql-dba.instructions.md) | SQL Server DBA 規約 | SQL Server 管理 |
| [`sql-server-safe-tsql.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/sql-server-safe-tsql.instructions.md) | 本番に近い SQL Server で安全に動く T-SQL の書き方（`*.sql`・`*.ps1` に適用）。書き込みは `XACT_ABORT` と `THROW` を使う、`@@TRANCOUNT` を見る、**既定は失敗時に何も変えない dry run**、大量の更新は小分けにして `OUTPUT ... INTO` で移したものだけ消す、DMV の診断は読み取り専用。`DROP`・`TRUNCATE`・`KILL` などは生成前に影響を示して確認を求める | 本番 DB への書き込みスクリプト・SQL Server Agent のジョブのレビュー |
| [`sql-sp-generation.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/sql-sp-generation.instructions.md) | SQL ストアドプロシージャ生成 | DB 開発 |

---

### データ分析・AI

#### Dataverse / Python

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`dataverse-python.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python.instructions.md) | Dataverse Python SDK 概要 | Dataverse 連携 |
| [`dataverse-python-sdk.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-sdk.instructions.md) | SDK 詳細 | SDK 活用 |
| [`dataverse-python-authentication-security.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-authentication-security.instructions.md) | 認証とセキュリティ | セキュア接続 |
| [`dataverse-python-modules.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-modules.instructions.md) | モジュール構成 | モジュール理解 |
| [`dataverse-python-api-reference.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-api-reference.instructions.md) | API リファレンス | API 活用 |
| [`dataverse-python-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-best-practices.instructions.md) | ベストプラクティス | 品質向上 |
| [`dataverse-python-error-handling.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-error-handling.instructions.md) | エラーハンドリング | エラー処理 |
| [`dataverse-python-file-operations.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-file-operations.instructions.md) | ファイル操作 | ファイル管理 |
| [`dataverse-python-pandas-integration.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-pandas-integration.instructions.md) | Pandas 統合 | データ分析 |
| [`dataverse-python-performance-optimization.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-performance-optimization.instructions.md) | パフォーマンス最適化 | 性能改善 |
| [`dataverse-python-testing-debugging.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-testing-debugging.instructions.md) | テストとデバッグ | 品質保証 |
| [`dataverse-python-advanced-features.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-advanced-features.instructions.md) | 高度な機能 | 上級活用 |
| [`dataverse-python-agentic-workflows.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-agentic-workflows.instructions.md) | エージェントワークフロー | AI ワークフロー |
| [`dataverse-python-real-world-usecases.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/dataverse-python-real-world-usecases.instructions.md) | 実世界ユースケース | 実践活用 |

---

### Power Platform

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`power-apps-canvas-yaml.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-apps-canvas-yaml.instructions.md) | Power Apps Canvas YAML 形式 | Canvas アプリ |
| [`power-apps-code-apps.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-apps-code-apps.instructions.md) | Power Apps Code Apps | コードベースアプリ |
| [`power-platform-connector.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-platform-connector.instructions.md) | Power Platform カスタムコネクタ | コネクタ開発 |
| [`power-platform-mcp-development.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-platform-mcp-development.instructions.md) | Power Platform MCP 開発 | MCP 連携 |

> 同じ領域に、Microsoft 公式のプラグイン marketplace [microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)（`Official`・MIT）もあります。可搬形式（Agent Plugins 1.0.0）ではないため**使えるクライアントは限られます**が、マニフェストは `.claude-plugin/plugin.json` にあり Copilot も認識する場所です。見分け方は [プラグインの可搬性](../dev-methods/plugin-portability.md#判定手順) を参照してください。

#### Power BI

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`power-bi-custom-visuals-development.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-bi-custom-visuals-development.instructions.md) | カスタムビジュアル開発 | ビジュアル作成 |
| [`power-bi-data-modeling-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-bi-data-modeling-best-practices.instructions.md) | データモデリング | モデル設計 |
| [`power-bi-dax-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-bi-dax-best-practices.instructions.md) | DAX ベストプラクティス | 計算式作成 |
| [`power-bi-devops-alm-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-bi-devops-alm-best-practices.instructions.md) | DevOps / ALM | CI/CD for Power BI |
| [`power-bi-report-design-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-bi-report-design-best-practices.instructions.md) | レポートデザイン | レポート作成 |
| [`power-bi-security-rls-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/power-bi-security-rls-best-practices.instructions.md) | セキュリティ / RLS | 行レベルセキュリティ |

---

### Power Component Framework (PCF)

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`pcf-overview.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-overview.instructions.md) | PCF 概要 | PCF 入門 |
| [`pcf-api-reference.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-api-reference.instructions.md) | API リファレンス | API 活用 |
| [`pcf-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-best-practices.instructions.md) | ベストプラクティス | 品質向上 |
| [`pcf-code-components.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-code-components.instructions.md) | コードコンポーネント | コンポーネント開発 |
| [`pcf-canvas-apps.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-canvas-apps.instructions.md) | Canvas アプリ統合 | Canvas 連携 |
| [`pcf-model-driven-apps.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-model-driven-apps.instructions.md) | Model-Driven アプリ統合 | MDA 連携 |
| [`pcf-power-pages.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-power-pages.instructions.md) | Power Pages 統合 | Web ポータル |
| [`pcf-fluent-modern-theming.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-fluent-modern-theming.instructions.md) | Fluent / モダンテーマ | スタイリング |
| [`pcf-react-platform-libraries.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-react-platform-libraries.instructions.md) | React プラットフォームライブラリ | React 連携 |
| [`pcf-dependent-libraries.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-dependent-libraries.instructions.md) | 依存ライブラリ | ライブラリ管理 |
| [`pcf-manifest-schema.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-manifest-schema.instructions.md) | マニフェストスキーマ | 設定ファイル |
| [`pcf-tooling.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-tooling.instructions.md) | ツール | 開発ツール |
| [`pcf-events.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-events.instructions.md) | イベント | イベントハンドリング |
| [`pcf-limitations.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-limitations.instructions.md) | 制限事項 | 制約の理解 |
| [`pcf-sample-components.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-sample-components.instructions.md) | サンプルコンポーネント | 学習 |
| [`pcf-community-resources.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-community-resources.instructions.md) | コミュニティリソース | 情報収集 |
| [`pcf-alm.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/pcf-alm.instructions.md) | ALM（ライフサイクル管理） | DevOps |

---

### Linux ディストリビューション

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`arch-linux.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/arch-linux.instructions.md) | Arch Linux 規約 | Arch 環境 |
| [`centos-linux.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/centos-linux.instructions.md) | CentOS 規約 | CentOS 環境 |
| [`debian-linux.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/debian-linux.instructions.md) | Debian 規約 | Debian 環境 |
| [`fedora-linux.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/fedora-linux.instructions.md) | Fedora 規約 | Fedora 環境 |

---

### Copilot / MCP / AI 開発

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`agents.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/agents.instructions.md) | Agent ファイルの書き方 | Agent 作成 |
| [`agent-skills.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/agent-skills.instructions.md) | Agent Skills 定義 | スキル作成 |
| [`instructions.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/instructions.instructions.md) | Instructions ファイルの書き方 | Instructions 作成 |
| [`prompt.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/prompt.instructions.md) | Prompt ファイルの書き方 | Prompt 作成 |
| [`memory-bank.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/memory-bank.instructions.md) | Memory Bank（セッション間記憶） | 長期記憶管理 |
| [`copilot-thought-logging.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/copilot-thought-logging.instructions.md) | Copilot 思考ログ | デバッグ |
| [`mcp-m365-copilot.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/mcp-m365-copilot.instructions.md) | M365 Copilot MCP 連携 | M365 統合 |
| [`typespec-m365-copilot.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/typespec-m365-copilot.instructions.md) | TypeSpec for M365 Copilot | API 定義 |
| [`declarative-agents-microsoft365.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/declarative-agents-microsoft365.instructions.md) | M365 Declarative Agents | M365 エージェント |
| [`ai-prompt-engineering-safety-best-practices.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/ai-prompt-engineering-safety-best-practices.instructions.md) | プロンプトエンジニアリング安全規約 | 安全な AI 活用 |
| [`taming-copilot.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/taming-copilot.instructions.md) | Copilot の制御 | Copilot 活用 |
| [`genaiscript.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/genaiscript.instructions.md) | GenAIScript 規約 | AI スクリプト |
| [`agent-safety.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/agent-safety.instructions.md) | AI エージェント安全性・ガバナンス規約 | エージェントシステムの安全設計 |
| [`context-engineering.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/context-engineering.instructions.md) | Copilot の提案精度を高めるコンテキスト設計 | Copilot の効果的な活用 |
| [`context7.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/context7.instructions.md) | Context7 による最新外部ドキュメント参照 | バージョン固有の API・フレームワーク開発 |
| [`caveman-mode.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/caveman-mode.instructions.md) | 低トークン・簡潔回答モード | 短文で素早いやり取り |

**[memory-bank.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/memory-bank.instructions.md)** の主なルール:
- セッションリセット後は Memory Bank に完全に依存（必須ファイルを毎回読み込む）
- 必須コアファイル: `projectbrief.md`, `productContext.md`, `activeContext.md`, `systemPatterns.md`, `techContext.md`, `progress.md`
- 各タスクに専用の Markdown ファイルを作成（元のリクエスト、思考プロセス、実装計画、進捗ログを記録）
- パターン発見、変更実装、明示的な更新リクエスト時に Memory Bank を更新

---

### ワークフロー・プロセス

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`spec-driven-workflow-v1.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/spec-driven-workflow-v1.instructions.md) | 仕様駆動ワークフロー | 仕様ファースト開発 |
| [`task-implementation.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/task-implementation.instructions.md) | タスク実装ガイド | タスク管理 |
| [`tasksync.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/tasksync.instructions.md) | タスク同期 | チーム協調 |
| [`update-code-from-shorthand.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/update-code-from-shorthand.instructions.md) | 短縮形からコード更新 | コード生成 |
| [`update-docs-on-code-change.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/update-docs-on-code-change.instructions.md) | コード変更時のドキュメント更新 | ドキュメント同期 |
| [`localization.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/localization.instructions.md) | ローカライゼーション | 多言語対応 |
| [`legal-review-triggers.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/legal-review-triggers.instructions.md) | 法務レビューの候補となる変更を検出する指示。 | AI 提供元の切り替え、エージェントの操作権限、機微データの利用、未成年者の利用、トラッキング、課金などを変更するとき。 |

#### 法務レビューが必要になり得る変更の確認

`legal-review-triggers.instructions.md` は `applyTo: '**'` で全ファイルを対象にします。該当する変更があればその部分の作業を保留し、該当条件と理由を開発者に伝え、弁護士への相談を促して開発者の判断を待つよう Copilot に指示します。

個別の条件に当てはまらない場合も、新しい種類の情報を収集するか、情報を新しい目的で使うか、ユーザーに代わって新しい種類の操作を行うかを確認します。

---

### 開発環境・ツール

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`devbox-image-definition.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/devbox-image-definition.instructions.md) | Devbox イメージ定義 | 開発環境構築 |
| [`devcontainers.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/devcontainers.instructions.md) | Dev Container 設定ファイル（`devcontainer.json` 等）のレビュー・作成規約 12 項目 | Dev Container の構成・レビュー |
| [`vsixtoolkit.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/vsixtoolkit.instructions.md) | VSIX Toolkit | VS Code 拡張開発 |
| [`cmake-vcpkg.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/cmake-vcpkg.instructions.md) | CMake + vcpkg | C++ ビルド |
| [`cpp-language-service-tools.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/cpp-language-service-tools.instructions.md) | C++ 言語サービスツール（IntelliSense 活用）規約 | C++ リファクタリング・コード解析 |
| [`html-css-style-color-guide.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/html-css-style-color-guide.instructions.md) | HTML/CSS スタイル・カラーガイド | Web デザイン |
| [`markdown.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/markdown.instructions.md) | Markdown 規約 | ドキュメント作成 |
| [`markdown-gfm.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/markdown-gfm.instructions.md) | GitHub Flavored Markdown（GFM）仕様準拠の書き方ルール | GFM ドキュメント作成 |
| [`markdown-content-creation.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/markdown-content-creation.instructions.md) | ブログ投稿向け Markdown コンテンツ作成ガイドライン | ブログ・技術記事作成 |
| [`draw-io.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/draw-io.instructions.md) | draw.io ダイアグラム作成・編集の規約（mxGraph XML） | `.drawio` / `.drawio.svg` ファイル編集 |
| [`no-heredoc.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/no-heredoc.instructions.md) | ヒアドキュメント禁止（ファイル編集ツール使用を強制） | VS Code Copilot でのファイル操作 |
| [`hooks.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/hooks.instructions.md) | Copilot Hooks の安全・高速な実装ガイド | `.github/hooks/` のフック作成 |

---

### VS Code / Joyride

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`joyride-user-project.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/joyride-user-project.instructions.md) | Joyride ユーザープロジェクト | VS Code 自動化 |
| [`joyride-workspace-automation.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/joyride-workspace-automation.instructions.md) | Joyride ワークスペース自動化 | ワークスペース管理 |
| [`codexer.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/codexer.instructions.md) | Codexer 規約 | コード生成 |

---

### レビュー・移行

| ファイル名 | 概要 | 活用場面 |
|-----------|------|---------|
| [`gilfoyle-code-review.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/gilfoyle-code-review.instructions.md) | Gilfoyle スタイルコードレビュー | 厳格なレビュー |
| [`convert-cassandra-to-spring-data-cosmos.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/convert-cassandra-to-spring-data-cosmos.instructions.md) | Cassandra → Spring Data Cosmos 移行 | DB 移行 |
| [`convert-jpa-to-spring-data-cosmos.instructions.md`](https://github.com/github/awesome-copilot/blob/main/instructions/convert-jpa-to-spring-data-cosmos.instructions.md) | JPA → Spring Data Cosmos 移行 | DB 移行 |

---

## まとめ

Instructions は **197 ファイル** あり、以下のカテゴリに分類されます：

| カテゴリ | ファイル数 | 主な内容 |
|---------|----------|---------|
| プログラミング言語 | 約 40 | Python, C#, Java, Go, TypeScript, Rust 等 |
| Web フレームワーク | 約 15 | React, Next.js, Vue, Angular, Svelte 等 |
| インフラ・DevOps | 約 22 | Terraform, Ansible, Kubernetes, Docker, CI/CD, AWS |
| テスト | 約 5 | Playwright (各言語版) |
| セキュリティ・品質 | 約 14 | OWASP, アクセシビリティ, パフォーマンス, OOP 設計, ドキュメントデータ安全管理, パッケージ検証 |
| データベース | 約 5 | MongoDB, SQL Server |
| Power Platform | 約 25 | Power BI, PCF, Power Apps |
| MCP サーバー開発 | 約 10 | 各言語の MCP SDK |
| Copilot SDK | 約 5 | Python, C#, Go, Node.js |
| その他 | 約 42 | ワークフロー, ツール, 環境設定, AI/エージェント, draw.io, Markdown |

チームのニーズに合わせて、必要な Instructions を `.github/instructions/` ディレクトリにコピーして活用してください。
