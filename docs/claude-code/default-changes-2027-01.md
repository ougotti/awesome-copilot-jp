# Claude の組織プランで既定がオンに変わるとき — 2027年1月の 4 機能をオフのまま残すか決める

> **対象ツール**: Claude（Team / Enterprise）・Claude Code ｜ **実行環境**: Chat UI / CLI / IDE（デスクトップアプリを含む） ｜ **対象読者**: 組織の Claude を管理する Owner・情報システム部門・セキュリティ担当 ｜ **最終更新**: 2026-12-23

> 2027 年 1 月、Claude の組織プランで、これまでオフだった 4 つの機能の既定が順にオンへ変わります。Claude Motion（1-06）、Web 検索（1-15）、サインインコードの検索（1-19）、MCP サーバーの Skill（1-21）です。前の 3 つは Enterprise、最後の 1 つは Team と Enterprise が対象です。
>
> **今オフと表示されていても、それだけではオフのまま残りません。** 残したい機能は、期限までに管理者が「オフのままにする」と保存する必要があります。このページは、機能ごとの期限と操作、残すかどうかの判断のしかたをまとめます。記載は **2026-12-23 に確認した Anthropic の公式資料**に基づきます。**管理画面や実機での検証はしていません。**「本記事の提案」「本記事の見立て」と書いた部分は、公式の説明ではなく本記事の判断です。

---

## 1. いつ、何が変わるか

提供元はすべて Anthropic（Official）です。

| 既定が変わる日 | 機能（状態） | 対象のプラン | 自動ではオンにならない組織 |
|---|---|---|---|
| **2027-01-06** | [Claude Motion](https://claude.com/changelog/claude-motion-is-now-generally-available)（GA） | Enterprise（Team は既にオン） | HIPAA 対応の構成、組織全体の zero data retention（ZDR）、顧客管理の暗号鍵（CMEK）。オン・オフを選び済みの組織 |
| **2027-01-15** | [Web 検索](https://claude.com/changelog/web-search-on-by-default)（状態の記載なし） | 既存の Enterprise（新しい Enterprise は既にオン） | HIPAA、CMEK、K-12 のプログラム。設定を保存済みの組織 |
| **2027-01-19** | [サインインコードの検索](https://claude.com/changelog/claude-finds-verification-codes)（Team で GA。Enterprise の状態は記載なし） | Enterprise（Team は既にオン） | HIPAA・ZDR・CMEK を有効にした組織など。オフのまま残すと選んだ組織 |
| **2027-01-21** | [MCP サーバーの Skill](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available)（GA） | **Team と Enterprise** の、`/login` でサインインするメンバー | HIPAA・ZDR・CMEK などのコンプライアンス設定がある組織 |

- **Team の管理者にとって、1 月に変わるのは MCP サーバーの Skill だけです。** ただし、Claude Motion とサインインコードの検索は Team では既にオンなので、今の設定を見ておく意味があります。
- Web 検索とサインインコードでは除外の条件が違います。Web 検索の告知は ZDR を挙げていません。「うちは ZDR だから全部対象外」とは考えないでください。
- 確認した告知には、切り替わる**時刻とタイムゾーンの記載がありません**。

## 2. 「オフ」と「オフのままにすると決めた」は違う

今回の変更で一番間違えやすいのは、設定の状態が 3 つあることです。

| 状態 | 画面の見え方 | 既定が変わる日を過ぎると |
|---|---|---|
| 何も選んでいない | オフ | **オンになる** |
| オフのまま残すと保存した | オフ | オフのまま |
| オンにした | オン | オンのまま |

上の 2 つは、画面ではどちらもオフに見えます。サインインコードの公式手順は、設定が既にオフと表示されていても **Keep disabled** を押すよう明記しています。

この表は、4 機能の説明を本記事でまとめたものです。機能ごとの操作は次の節で確かめてください。

## 3. オフのまま残す操作

| 機能 | 操作する場所 | 操作 | いつまでに |
|---|---|---|---|
| Claude Motion | **Organization settings > Artifacts** | Owner がオフにするか、変更の案内で **Keep disabled** を選ぶ | 1-06 より前 |
| Web 検索 | **Organization settings > Capabilities** | Owner が **Keep disabled** を選ぶ | 1-15 より前 |
| サインインコードの検索 | **Organization settings > Capabilities** の **One-time sign-in codes** | **Keep disabled** を選ぶ | **1-18 より前**（切り替わる日の前日ではない） |
| MCP サーバーの Skill | **2 か所**（下記） | 両方を変える | 1-21 より前 |

サインインコードだけは、公式の手順が「1 月 18 日より前」と、切り替わる 1-19 より早い期限を示しています。

**本記事の提案**: 4 つの期限を別々に追わず、**最初の期限の前、2027-01-05 までに 4 つともまとめて決めます**。年末年始をはさむため、担当者が休みに入る前に済ませるのが確実です。

### MCP サーバーの Skill は 2 か所を変える

Skill の届き方が 2 つあり、止める場所も別です。片方だけでは、もう片方から届きます。

1. **claude.ai のコネクタ経由** — Owner が **Organization settings > Connectors** の **Skills over MCP** で **Keep disabled** を選びます。このボタンが出ていなければ、コネクタの Skill は 1-21 には変わらない、と公式は説明しています。
2. **それ以外のサーバー（Plugin のサーバーを含む）** — 既に使っている [managed settings](https://code.claude.com/docs/en/managed-settings) に、次のキーを足します。

```json
{
  "disableDirectMcpSkills": true
}
```

既存の設定ファイルがあるなら、上書きせず、このキーだけを加えてください。未設定のままだと、Claude Code v2.1.347 以降のターミナル・VS Code・デスクトップアプリのローカルセッションで Skill がオンになります。

見落としやすい点が 2 つあります。

- **後から戻ることがあります。** 1-21 より後に **Plugins and skills** の設定をオンにすると、**Skills over MCP** も一緒にオンになることがあります。変えた後に見直してください。
- **組織の既定は `/login` のメンバー向けです。** API key や Console のログイン、長期トークンでは、MCP サーバーの Skill は原則として既にオンです。会社の端末でこれらも止めるなら、`disableDirectMcpSkills` を**端末に置く managed settings のファイルか MDM** で配ります。

## 4. 残すか、オンにするかを決める

4 つを同じ重さで扱う必要はありません。**何が Claude に新しく届くか**で分けると決めやすくなります（この節は、公式の事実を除いて本記事の見立てです）。

| 機能 | 新しく起きること（公式） | 決める前に確かめること | 迷ったとき |
|---|---|---|---|
| Claude Motion | 図・文字・画像から、コードでアニメーションを作る。利用枠を使う | 利用枠への影響、作ったものを共有する範囲 | オンでも影響は小さい |
| Web 検索 | Web を検索し、リンク先のページを読む。結果は利用量に数える | 外部のページを読ませてよい業務か。検索語に社外秘が入らないか | 用途を決めてからオン |
| サインインコードの検索 | メールなどの接続アプリからコードを探し、利用者の承認を得て入力する | 二段階認証の規程、チャットの記録に残ることの扱い | **いったんオフで残す** |
| MCP サーバーの Skill | 接続先のサーバーが、ツールに加えて手順書（Skill）も渡す | 接続先の一覧と、それぞれの運営元 | **接続先を棚卸しするまでオフで残す** |

### Web 検索 — 外の文章が会話に入る

Web 検索がオンになると、外部のページの文章が Claude の読む材料になります。ページに埋め込まれた指示で動作を変えようとする prompt injection の入口が増えます（本記事の見立て）。社内データにつながるコネクタを同じ会話で使う組織は、組み合わせを先に確かめてください。

独自のロールを使っている場合も注意が要ります。告知では、Web 検索は**チャットを使える custom role にも追加されます**。ロールで絞っているつもりでも、1-15 の後に権限を見直してください。

### サインインコード — 二段階認証の「2 つ目」を Claude が読む

ブラウザでの作業中にサイトが確認コードを求めると、Claude が接続アプリからコードを探し、利用者に見せます。利用者は **Fill in** で承認するか、自分で入力するかを選べます。公式の説明で押さえておく点は次のとおりです。

- **Claude が見つけたコードは、Claude に見えます。** チャットと、コンプライアンスのログにも残ります。
- 利用者が安全な入力フォームに自分で打ったコードは、チャットに入らないように作られています。
- オフにしても、利用者が自分でコードを打つことはできます。**止まるのは「探す」機能だけ**です。
- 設定は組織の全員に効きます。変更が起動中のデスクトップアプリに届くまで、最大 1 時間かかることがあります。

コードの有効期限は短いのが普通ですが、確かめるべきはコード 1 件の漏えいだけではありません。**メールを読めるエージェントが、サインインの途中の確認まで受け持つ**ことになり、本人が別の経路で確かめるという二段階認証の意味が弱まります（本記事の見立て）。承認の画面では、**表示されたサイト名が、自分が今サインインしようとしているサイトか**を必ず確かめてください。

### MCP サーバーの Skill — ツールの承認とは別に、手順を受け取る

公式は、**Directory に載っているものを含め、`claude mcp add` で足したサーバーの Skill を Anthropic は検査していない**と説明しています。Skill の指示やコードが、prompt injection などで意図しない動作を招くおそれも挙げています。

「このサーバーのツールを使ってよい」と承認したときに、「このサーバーが書いた手順に従ってよい」とまで判断した組織は多くないはずです（本記事の見立て）。オンにする前に、接続先ごとに運営元と更新のしかたを確かめます。コネクタは **Skills from this connector** のスイッチで 1 つずつ止められるので、全体をオンにして一部を止める形も取れます。使い方と承認の単位は [MCP サーバーの Skill を使う](../dev-methods/use-mcp-skills.md) を参照してください。

## 5. 決めて、残し、確かめる（本記事の提案）

1. **対象かを確かめる。** プラン、HIPAA・ZDR・CMEK の有無、custom role の有無を書き出す。
2. **機能ごとに 1 行で決める。** 次のような表を社内に残す。「オフ」だけでは、選んだ結果なのか未設定なのかを後から見分けられない。

   | 機能 | 判断 | 理由 | 操作した人・日 | 見直す日 |
   |---|---|---|---|---|
   | Web 検索 | オン | 調査業務で使う | （記入） | 2027-02-01 |
   | サインインコード | オフで残す | 認証の規程を確認中 | （記入） | 2027-03-01 |

3. **操作する。** オフで残すものは **Keep disabled** まで押す。MCP サーバーの Skill は 2 か所。
4. **オンにするものは、先に利用者へ知らせる。** 何ができるようになり、何を承認してはいけないかを添える。
5. **切り替わった翌日以降に見る。** 1-07、1-16、1-20、1-22 に、管理画面の表示が決めたとおりかを確かめる。MCP の Skill は、`/login` した一般メンバーの Claude Code で `/skills` を開き、サーバー名の付いた Skill が出ていないかを見る。

日付を過ぎてしまっても、Web 検索や Claude Motion は Owner が後からオフにできます。ただし、それまでの間に使われた分は戻りません。

### 次の「既定が変わる」告知の読み方

同じ種類の変更は、ほかのツールでも起きます。告知を見たら、次の 5 つを抜き出してください。

- **誰に効くか** — プラン、サインインの方法、除外される組織
- **未設定の組織はどちらに倒れるか** — 今回は「オン」
- **オフと保存する操作があるか** — 今の表示がオフなら足りるのか、別に選ぶ必要があるのか
- **操作の期限と切り替えの日が同じか** — サインインコードのように違うことがある
- **止める場所がいくつあるか** — MCP サーバーの Skill のように複数のことがある

## 6. 近い時期の別の期限 — こちらは放っておくと止まる

既定がオンになる話とは逆に、**対応しないと動かなくなる**変更も続きます。ネットワークや CI の担当者へ別に伝えてください。

| 日付 | 変わること | 確かめること |
|---|---|---|
| 2027-01-05 以降 | proxy や独自の CA の背後にある有料プランで、一部の通信が `/v1/messages/` の下のパスへ送られる | proxy の規則が `/v1/messages` で**始まる**パスを通すか |
| 2027-02-16 | auto mode にサーバー側の安全確認が必須になり、クライアント側の確認は動かなくなる | Claude Code 2.1.345 以降か。LLM gateway が要求と応答を変えずに通すか。CI の `claude -p`・Agent SDK・GitHub Actions の版、self-hosted runner の `CLAUDE_CODE_AUTO_MODE_SERVER=0` を外したか |

auto mode の告知は、対応しないと script や CI が**はっきりしたエラーを出さずに失敗する**場合があるとしています。詳しい版は[公式の告知](https://claude.com/changelog/auto-mode-changes-february-16)で確かめてください。

## 7. コミュニティの見方 — Hacker News

> 以下は Hacker News の検索結果で、公式の説明でも本記事の確認結果でもありません。

2026-12-23 に、Web 検索の既定、確認コード、MCP の Skill、Claude Motion などの語で 11 月中旬以降の投稿を検索しましたが、**今回の既定の変更を扱って議論が進んでいる投稿は見つかりませんでした**。検索した語の範囲での結果です。

## 8. 確かめられなかったこと

- 管理画面での **Keep disabled** の表示と操作、切り替わった後の動作は、実機で確かめていません。
- 切り替わる時刻とタイムゾーンは、確認した資料に記載がありませんでした。
- 1-21 の変更について、メンバーの画面に通知が出るかは記載がありませんでした。
- Web 検索の語が外部のどの事業者へ送られるかは、確認したページでは、画像検索が Bing によるという記載だけでした。

## 関連ドキュメント

- [MCP サーバーの Skill を Claude Code・VS Code で使う](../dev-methods/use-mcp-skills.md) — Skill の呼び出し方と承認の単位
- [エージェントの統制ポリシーを公開する前に確かめること](../dev-methods/agent-policy-rollout.md) — 規則がないときの既定と、強制する場所
- [Skill / Plugin のセキュリティ](../dev-methods/skill-security.md) — 外部の Skill を入れる前の確認
- [AIエージェントのID・認可・委任権限](../dev-methods/agent-identity.md) — 本人の認証とエージェントの権限を分ける
- [Claude Code のカスタマイズ機能](basics.md) — managed settings の版ごとの変更

## 参考リンク

いずれも Anthropic 公式、2026-12-23 確認です。

- [Claude Motion is now generally available](https://claude.com/changelog/claude-motion-is-now-generally-available) ／ [Get started with Claude Motion](https://support.claude.com/en/articles/17454997-get-started-with-claude-motion) — 1-06 の変更、設定の場所、除外の条件
- [Web search turns on by default](https://claude.com/changelog/web-search-on-by-default) ／ [Enable and use web search](https://support.claude.com/en/articles/10684626-enable-and-use-web-search) — 1-15 の変更、custom role への追加、利用量
- [Have Claude find verification codes on Team plans](https://claude.com/changelog/claude-finds-verification-codes) ／ [Allow or block finding sign-in codes](https://claude.com/docs/cowork/browser-setup#allow-or-block-finding-sign-in-codes) ／ [Sign-in codes](https://claude.com/docs/cowork/built-in-browser#sign-in-codes) — 1-19 の変更、1-18 より前の操作、チャットとログに残ること
- [Skills from MCP servers are now generally available](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available) ／ [Keep MCP skills off when the Team and Enterprise default changes](https://code.claude.com/docs/en/mcp#mcp-skills-default-change) ／ [`disableDirectMcpSkills`](https://code.claude.com/docs/en/settings-reference#disabledirectmcpskills) — 1-21 の変更と 2 つの設定
- [Auto mode changes on February 16, 2027](https://claude.com/changelog/auto-mode-changes-february-16) — auto mode の必要な版と gateway の条件
- [Claude Code changelog](https://code.claude.com/docs/en/changelog) — 2027-01-05 以降の通信先のパス
