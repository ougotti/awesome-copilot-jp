# Copilot のレビューで OSS ライセンス違反を見つけられるか

> **対象ツール**: GitHub Copilot ｜ **実行環境**: Cloud（GitHub.com の PR） ｜ **対象読者**: 開発者・レビュアー・リポジトリ管理者 ｜ **最終更新**: 2026-12-06

パッケージを追加した PR にライセンスの警告が付いたら、まずライセンス名と利用条件を確認します。Copilot は GitHub が用意した許可リストに含まれないライセンスを知らせます。**自社ルールへの違反や、納品物への組み込み可否までは判定しません。**

[GitHub の公式発表（2026-12-03）](https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/)によると、依存パッケージの脆弱性検査とライセンス検査はどちらも **Public Preview** です。両方とも初期状態ではオフで、有効にするとレビューの AI クレジット消費が増えます。対象プランは発表ページで確認してください。

## どこまで分かるか

| 検査 | 追加・更新したパッケージへの指摘 | 指摘がなくても残る確認 |
|---|---|---|
| Dependency vulnerabilities | GitHub Advisory Database で GitHub がレビュー済みの情報に照らし、深刻度と、判明していれば最初の修正版を示す | 深刻度 Low は報告対象外。変更していない既存の依存関係も別に点検する |
| License compliance | GitHub 所定の許可リストにないライセンスを知らせる | ライセンス情報がないものは指摘されない。自社の禁止条件や例外承認は別に確認する |

たとえば、社内で事前承認が必要なライセンスが GitHub の許可リストに含まれていれば、コメントがなくても申請が必要です。逆に、許可リストの外でも社内の承認が済んでいる場合があります。

## まず一つのリポジトリで試す

1. 設定を変更できる管理者が、組織またはリポジトリの **Settings → Copilot → Code review** を開きます。リポジトリの設定が組織の既定値に優先します。
2. **Dependency vulnerabilities** と **License compliance** のうち試す項目を有効にします。組織のルールセットで [Open source license compliance](https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/supply-chain-security/open-source-license-compliance) の結果をマージ条件にしているブランチでは、Copilot 側のライセンス検査は実行されません。
3. 依存関係を更新する PR で Copilot にレビューを依頼します。コメントにある名前・バージョンをロックファイルと照合し、修正版があれば更新後にテストします。指摘がないときも、レビューが完了したかを確認します。

## レビュー記録の例

仮に、配布するアプリへ追加したパッケージのライセンス欄が空だったとします。次のように事実と判断を分けて残します。

| PR に残す項目 | 記入例（架空） |
|---|---|
| 対象 | `example-widget@1.2.3`、配布用バンドルに含まれる |
| 確認できたこと | Copilot の指摘なし。パッケージのメタデータにライセンス記載なし |
| 次に確認すること | 配布物の LICENSE・NOTICE、該当タグの原文、社内の承認記録 |
| マージ判断 | 条件が確認できるまで保留。担当者と確認先を PR に明記 |

この例では担当者が保留を決めています。組織としてマージを止めたい場合は、必須チェックと例外の承認者をルールセットで定めます。導入時は[公式の設定手順](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)で対象リポジトリと費用を再確認してください。管理画面での実機検証は行っていません。
