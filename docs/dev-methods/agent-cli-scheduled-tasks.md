# 会話ログを肥大化させない定期 AI タスク — 非永続 CLI と最小限の監査記録

> **対象ツール**: Codex・Claude Code ｜ **実行環境**: CLI / Cloud ｜ **対象読者**: エンジニア・運用担当 ｜ **最終更新**: 2026-12-30

毎朝の状態確認、定期的な障害切り分け、PR の一次レビュー。毎回終わる仕事なら、長い会話を再開して結果を足し続ける必要はありません。**会話の継続をやめることと、実行の証拠を消すことは別**です。1 回の実行に必要な入力だけ渡し、終了判定と短い記録を呼び出し側で管理できる構成にしましょう。

本記事では、架空のキュー監視を使って非対話・非永続実行と監査の境界を説明します。製品のコマンドは 2026-12-30 の公式資料に基づき、末尾の失敗パターン試験は AI を呼ばない合成データで実行しています。

## 1. どの実行方式を選ぶか

| 方式 | 向いている仕事 | 運用上の注意 |
|---|---|---|
| 対話セッションの再開 | 仕様を何度も話し合う、調査を続ける | 経緯は追いやすいが、会話や添付データが増える。 |
| 1 回ごとの永続セッション | 実行内容を後でセッションとして開きたい | 実行回数に応じて記録が増える。保持期間が必要。 |
| 1 回ごとの非永続 CLI | 定型レビュー、分類、状態の確認 | セッション再開に頼れない。入力と結果の対応、失敗時の証拠を外側で管理する。 |
| 通常のプログラム | 数値の閾値、時刻、存在チェックなど決定的な判定 | AI を呼ばずに済む。判断に曖昧さがない場合は第一候補。 |

最後の行は重要です。たとえばキューが 5 件以上なら異常という規則に AI は不要です。複数種類のエラーの要約、手順書との照合、担当者への説明など、通常のプログラムが扱いづらい部分だけを AI に任せます。状態を引き継ぐ必要がある場合も、決定事項・残作業・処理 ID を明示的な状態として保存し、会話全体を引き継ぐとは限りません。

## 2. Codex と Claude Code の非対話実行

| 観点 | Codex | Claude Code |
|---|---|---|
| 提供元・状態 | Official / GA（CLI） | Official / GA（CLI） |
| 非対話の入口 | `codex exec` | `claude -p`（`--print`） |
| セッション記録を抑える | `--ephemeral` — セッションの rollout ファイルをディスクに永続化しない | `--no-session-persistence` — print mode で会話の transcript を書き込まず、同じセッションを再開できない |
| 機械処理用の出力 | `--output-schema`、`-o`、必要なら `--json`（JSON Lines のイベント列） | `--json-schema`、`--output-format json` の `structured_output`、必要なら `stream-json` |
| 無人時の操作権限 | 読み取り専用 sandbox と明示的な承認方針 | ツール・MCP・権限プロンプトを限定し、管理設定も確認 |
| 前提 | ローカルの信頼できる Git リポジトリ、正規の認証・利用枠 | 信頼できる作業ディレクトリ、正規の認証・利用枠 |

一次資料: [Codex の非対話モード](https://learn.chatgpt.com/docs/non-interactive-mode)・[Codex CLI リファレンス](https://learn.chatgpt.com/docs/cli/reference)・[Claude Code CLI リファレンス](https://code.claude.com/docs/en/cli-reference)・[Claude Code のプログラム実行](https://code.claude.com/docs/en/headless)。

### 非永続でも、すべての記録が消えるわけではない

- **CLI の記録**: Codex は非永続でもプロジェクトの信頼判断を保持し得ます。Claude Code は transcript を書かない設定でも、たとえば debug logging が有効ならデバッグログが残ります。アプリの設定や認証用ファイルも別です。[Claude Code のローカル保存領域と保持](https://code.claude.com/docs/en/claude-directory)。
- **呼び出し側の記録**: stdout / stderr のリダイレクト、CI のジョブログ、一時ファイル、監査ツールの記録は別管理です。Codex の `-o` はファイルに最終応答を書き出しますが、その応答は stdout にも出ます。ログへの二重出力に注意します。
- **サービス事業者の記録**: 会話ファイルを保存しないことは、API・クラウド側のデータ保存期間や学習利用を無効化する設定ではありません。利用するサービス・プラン・組織の契約を確認してください。

個人の PC 上の履歴削除と、組織の監査・法令で必要な記録の削除も混同しないようにします。ログを止める前に、何を残す必要があるかを決めます。

## 3. 実行は短く独立させ、権限は狭くする

以下は **Bash（Linux / WSL / macOS）** 向けの最小例です。シェルに貼り付けて常駐させず、独立したスクリプトとして実行します。既に認証済みで、管理者が許可した CLI と信頼できる専用作業ディレクトリがあることを前提とします。Codex 側は Git リポジトリから実行してください。両コマンドとも実際にモデルを呼ぶので、利用枠・費用が発生し得ます。本記事ではこの呼び出し自体は未実行です。後述の合成試験だけなら、CLI の契約や認証は不要です。

架空の観測結果だけを渡します。`status-schema.json` というファイルを次の内容で用意し、状態の表現を 3 種に絞ります。ID は実際の実行では採取元が毎回発行し、この例の固定値のまま運用しません。

```json
{
  "type": "object",
  "properties": {
    "observation_id": {"type": "string"},
    "status": {"type": "string", "enum": ["healthy", "abnormal", "unknown"]},
    "reason": {
      "type": "string",
      "enum": ["within_limit", "queue_limit", "insufficient_data"]
    }
  },
  "required": ["observation_id", "status", "reason"],
  "additionalProperties": false
}
```

```bash
PROMPT='架空のキュー観測です。observation_id=fixture-01、pending_count=7。
5件以上はabnormal / queue_limit、未満はhealthy / within_limit。
入力不明ならunknown / insufficient_data。観測IDをそのまま返す。
外部操作は行わない。'

# 出力先は実行ごとに分け、共有・予測可能な一時パスを使い回さない。
umask 077
run_dir=$(mktemp -d) || exit 1
# 一時出力はスクリプトの終了時に消す（必要なら検証した最小監査記録だけ別に保存）。
trap 'rm -f -- "$run_dir/codex-result.json" "$run_dir/claude-result.json"; rmdir -- "$run_dir"' EXIT
codex --ask-for-approval never --sandbox read-only exec --ephemeral \
  --output-schema ./status-schema.json -o "$run_dir/codex-result.json" \
  "$PROMPT" > /dev/null 2> /dev/null
codex_rc=$?
printf 'Codex exit=%s\n' "$codex_rc"

claude --restricted -p --no-session-persistence --tools "" \
  --strict-mcp-config --disallowedTools "mcp__*" --permission-prompts none \
  --output-format json --json-schema "$(cat ./status-schema.json)" \
  "$PROMPT" > "$run_dir/claude-result.json" 2> /dev/null
claude_rc=$?
printf 'Claude exit=%s\n' "$claude_rc"
# 実運用では、この時点（終了時の一時ファイル削除前）に結果を検証し、
# 第 5・6 節のように必要最小限の監査情報のみ別の保管先へ書く。
```

この例では比較のために両方を書いていますが、同じ観測を毎回両モデルに送る必要はありません。実運用ではどちらかを選び、承認された入力に限って実行します。Codex の stdout は最終応答ファイルとの二重保存を避け、両 CLI の stderr をこの架空例では保存していません。JSON は実行中の一時出力として扱い、終了時に削除します。障害調査で生の出力が必要なら保存範囲・マスキング・期間を別途決めます。ここではコマンドの終了コードを得る部分だけを示しました。実運用では第 6 節のようにタイムアウトと出力検証を外側で行い、実行ごとのファイルはアクセス権・保持期間を決め、必要な記録だけ残して整理します。フラグは [Codex CLI の公式リファレンス](https://learn.chatgpt.com/docs/cli/reference) と [Claude Code CLI の公式リファレンス](https://code.claude.com/docs/en/cli-reference) で確認しました。Claude Code 2.1.346 の `--help` でも `--restricted`・`--permission-prompts none` などを確認済みですが、モデル呼び出しは未試験です。本当に無人実行できるかは、使うバージョンで `--help` と安全設定を確認し、ネットワーク切断や認証失効を含む非本番の検証後に判断します。

Codex の読み取り専用 sandbox は、送信可能な入力や MCP サーバーの動作まで自動的に制限する仕組みではありません。信頼済みのリポジトリではプロジェクトの MCP が読み込まれます。Claude Code の `--restricted`（2.1.248 以降）も管理者設定などは引き続き関係し、`--tools ""` は組み込みツール向けで MCP を別に制限する必要があります。必要に応じて既存の管理ポリシーの下で、フックやプラグイン、外部接続を棚卸しした専用 worker を使います。承認が来ないからといって sandbox を外したり、管理ポリシーを迂回したりしません。

GitHub Actions などの共有ランナーでは、長期の対話用認証情報をコピーせず、認められた方式・最小権限で認証します。未信頼コードが動くジョブにルートの認証情報や API キーを一律に公開しないようにします。

## 4. 終了コードだけで正常と言わない

CLI の終了は AI が実行を終えたことを示す手掛かりであって、観測対象の正常性を保証しません。次の順序で判定します。

| 検査 | 失敗したとき |
|---|---|
| 採取元の値・観測時刻は実際に取得できたか | `unknown`（観測未確認） |
| CLI が起動し、制限時間内に終了し、終了コードが成功か | `unknown`（実行失敗） |
| JSON が完全で、期待したキー・種類・値の範囲を満たすか | `unknown`（出力不明） |
| 現在の観測 ID と一致し、元データ・ルールとの矛盾がないか | `unknown`（根拠不一致） |
| 独立した観測による正常・異常の条件を満たすか | `healthy` / `abnormal` |

Codex は `-o` の最終応答（または JSONL の終了イベントと最終メッセージ）を利用します。以前の結果ファイルが残っていた場合に成功と誤認しないよう、実行 ID と出力先を分離します。Claude の JSON 出力にはメタデータが入ります。`is_error` が明示的に false か、`structured_output` が存在するかを確認してから内容を検証します。API エラーでも `subtype` が success の場合があることは [公式資料](https://code.claude.com/docs/en/headless) に明記されています。

モデルによる出力はデータであって、コマンドや通知先を決める命令ではありません。JSON Schema は出力の形を制約しても内容の正しさは証明しないため、業務上の判定を別途検証します。曖昧な回答を正常に丸めない設計にします。

## 5. 通知と監査の設計

| 記録・動作 | 実装の考え方 |
|---|---|
| 最小監査記録 | 実行 ID、観測 ID、開始・終了時刻（時差込み）、実行結果・理由コード、CLI／設定／スキーマの版、終了コード、タイムアウト、通知の状態。 |
| 定型の成功 | 送信せず、記録だけ残す。最終成功時刻を更新する。 |
| 異常 | 同じ監視対象・種類の異常が続く場合は、同じ通知を毎回送らない。初回・状態変化・必要な再通知の間隔を決める。 |
| 未確認 | 正常と区別する。認証切れや観測停止が続く場合には、別の障害として知らせる。 |
| 通知の重複抑止 | 実行 ID だけではなく、監視対象・理由コード・異常の継続区間を使う。実送信の結果を確認してから送信済みを確定する。 |
| 保存期間 | 例: 通常のメタデータは 30 日、障害証拠は管理者承認の下で期間を限定。組織の監査要件に合わせる。 |
| 保存しないもの | 入力全文、プロンプト全文、stdout/stderr の無条件な保存、シークレット、添付画像、個人情報・機密情報を含む本文。必要時はマスキングとアクセス制限を別途設計。 |

実行 ID は毎回変わるため、それだけでは重複通知を抑止できません。たとえば `abnormal / queue_limit` の受信済み状態を永続化し、正常への回復で状態をリセットします。次に同じ異常が起きたら新たな通知候補になります。送信後に記録する前にプロセスが停止する可能性も考え、実運用では idempotency key を受け付ける送信先や送信キューを用います。送信の成否が分からない場合に盲目的に再送するのは避けます。

記録の更新は排他的な実行・原子的な書き換え等で守り、定期実行に失敗して記録が一切残らない状況も検知します。スケジューラの状態や heartbeat を別経路で確認するのはそのためです。Windows タスクスケジューラでは「多重起動しない」、cron ではロック等、**監視対象と実行自身の健康状態を分ける**仕組みを選びます。繰り返し失敗する場合の上限・backoff・通知先を先に決めます。

## 6. 安全な合成試験 — 正常・異常・未確認を分ける

以下を `monitor_fixture.py` として保存し、PowerShell または Bash で `python -B monitor_fixture.py` として実行できます。Python 3 の標準ライブラリのみを使い、実際の AI、ネットワーク、本番データ、外部通知を使いません。AI CLI の出力に見立てた短い文字列を Python の子プロセスに返させ、呼び出し側の判定だけを試します。`codex` の fixture は最終の JSON メッセージに相当し、`claude` の fixture は JSON メタデータを含む出力に相当します。

```python
import json
import subprocess
import sys


def no_duplicate_keys(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate key")
        result[key] = value
    return result


def classify(argv, snapshot, *, provider="codex", timeout=5):
    # This local source is trusted; the model's output is not.
    count = snapshot.get("pending_count")
    age = snapshot.get("age_seconds")
    observation_id = snapshot.get("observation_id")
    if (type(count) is not int or count < 0 or
            type(age) is not int or not 0 <= age <= 60 or
            not isinstance(observation_id, str) or not observation_id):
        return ("unknown", "source_unavailable")

    expected = ("healthy", "within_limit") if count < 5 else (
        "abnormal", "queue_limit")
    try:
        p = subprocess.run(
            argv, capture_output=True, timeout=timeout,
            check=False, stdin=subprocess.DEVNULL,
        )
    except subprocess.TimeoutExpired:
        return ("unknown", "timeout")
    except OSError:
        return ("unknown", "launch_failed")

    if p.returncode != 0:
        return ("unknown", "cli_error")
    if len(p.stdout) > 4096:
        return ("unknown", "invalid_output")

    try:
        obj = json.loads(p.stdout.decode("utf-8"),
                         object_pairs_hook=no_duplicate_keys)
    except (ValueError, UnicodeError):
        return ("unknown", "invalid_output")

    if provider == "claude":
        if not isinstance(obj, dict) or obj.get("is_error") is not False:
            return ("unknown", "claude_error")
        obj = obj.get("structured_output")

    if (not isinstance(obj, dict) or
            set(obj) != {"observation_id", "status", "reason"} or
            obj["observation_id"] != observation_id):
        return ("unknown", "invalid_output")
    if (obj["status"], obj["reason"]) != expected:
        return ("unknown", "unconfirmed")
    return expected


def alert_candidate(previous_delivered, current):
    # In production, persist this across runs AFTER delivery is confirmed.
    return current[0] != "healthy" and current != previous_delivered


def fake(output, *, exit_code=0, sleep=0):
    # A Python child process, not an AI CLI or external service.
    return [sys.executable, "-c",
            "import sys,time; time.sleep(float(sys.argv[1])); "
            "sys.stdout.write(sys.argv[2]); sys.exit(int(sys.argv[3]))",
            str(sleep), output, str(exit_code)]


def payload(status, reason, observation_id="fixture-01"):
    return json.dumps({"observation_id": observation_id,
                       "status": status, "reason": reason})


def main():
    healthy = {"observation_id": "fixture-01", "pending_count": 2,
               "age_seconds": 10}
    abnormal = dict(healthy, pending_count=7)
    good = payload("healthy", "within_limit")
    bad = payload("abnormal", "queue_limit")
    checks = [
        ("healthy", classify(fake(good), healthy), ("healthy", "within_limit")),
        ("abnormal", classify(fake(bad), abnormal), ("abnormal", "queue_limit")),
        ("invalid JSON", classify(fake("{broken"), healthy), ("unknown", "invalid_output")),
        ("empty", classify(fake(""), healthy), ("unknown", "invalid_output")),
        ("nonzero", classify(fake(good, exit_code=2), healthy), ("unknown", "cli_error")),
        ("timeout", classify(fake(good, sleep=1), healthy, timeout=0.1),
         ("unknown", "timeout")),
        ("missing source", classify(fake(good), dict(healthy, pending_count=None)),
         ("unknown", "source_unavailable")),
        ("missing observation ID", classify(fake(good), dict(healthy, observation_id=None)),
         ("unknown", "source_unavailable")),
        ("boolean count", classify(fake(good), dict(healthy, pending_count=True)),
         ("unknown", "source_unavailable")),
        ("stale source", classify(fake(good), dict(healthy, age_seconds=61)),
         ("unknown", "source_unavailable")),
        ("model mismatch", classify(fake(good), abnormal), ("unknown", "unconfirmed")),
        ("stale result", classify(fake(payload("healthy", "within_limit", "old")), healthy),
         ("unknown", "invalid_output")),
        ("duplicate JSON key", classify(fake('{"status":"healthy","status":"abnormal"}'), healthy),
         ("unknown", "invalid_output")),
        ("Claude error despite exit 0",
         classify(fake(json.dumps({"is_error": True,
                                   "structured_output": json.loads(good)})),
                  healthy, provider="claude"), ("unknown", "claude_error")),
        ("Claude missing structured output",
         classify(fake('{"is_error":false}'), healthy, provider="claude"),
         ("unknown", "invalid_output")),
        ("Claude structured output",
         classify(fake(json.dumps({"is_error": False,
                                   "structured_output": json.loads(good)})),
                  healthy, provider="claude"), ("healthy", "within_limit")),
        ("first alert", alert_candidate(None, ("abnormal", "queue_limit")), True),
        ("duplicate alert", alert_candidate(("abnormal", "queue_limit"),
                                            ("abnormal", "queue_limit")), False),
        ("new unknown", alert_candidate(("abnormal", "queue_limit"),
                                        ("unknown", "timeout")), True),
        ("no normal alert", alert_candidate(None, ("healthy", "within_limit")), False),
    ]
    for name, actual, expected in checks:
        if actual != expected:
            raise AssertionError(f"{name}: {actual!r} != {expected!r}")
        print(f"PASS {name}")
    print(f"{len(checks)}/{len(checks)} passed")


if __name__ == "__main__":
    main()
```

2026-12-30 の Windows / Python 3.15.3 で、上記の 20 ケースがすべて成功し、`20/20 passed`・終了コード 0 を確認しました。空出力、JSON 不正（重複キーを含む）、期限切れ、終了コード非ゼロ、Claude のエラー・構造化出力欠落、観測値との矛盾、通知重複も正常と判定しないことを確認しています。

**試験の限界**: このコードは架空の入出力の分類・通知候補の判定だけです。CLI の実プロセスに対する認証、モデルの精度、実際の通知配信、再起動時の永続状態、ログの掃除、マルチプロセスの競合は未検証です。実際のランナーでは親子プロセス全体の終了・CPU/メモリ・出力バイト数の制限を OS 側でも実施してください。サンプルでは短い合成出力をメモリに捕捉し、その後サイズを検証するだけで、大きな出力自体を防ぐ実装ではありません。通知候補の状態（`previous_delivered`）もこの試験ではメモリ内の値で、配送済み状態の永続化は本番設計の別項目です。

## 7. 既存の長いセッションから移行する

1. 既存の定期処理で何が入力・出力・通知されているかを書き出す。履歴への依存を必要な状態とそうでない会話に分ける。
2. 実際の履歴を不用意に削除せず、新しい監視を小さく分離し、運用者が用意した見本で正常・異常・未確認の条件を確認する。
3. 同じ観測を新旧で照合してみる。新しい経路は読み取りに限定し、外部送信や状態更新を二重に実行しない。
4. 自然に発生した異常・復旧、重複通知防止、実行基盤停止時の扱いまで検証する。合成試験だけで本番の同等性を断言しない。
5. 停止・戻し方を決めたうえで旧スケジュールを停止する。依存タスクがないことと保持義務を確認してから、旧セッションのバックアップ・整理を検討する。

日次タスクの会話ログを小さくする目的は証拠をなくすことではなく、**毎回必要な判断に集中できる、独立して追跡可能な実行**に変えることです。

## 関連ドキュメント

- [長時間タスクの信頼性設計](agent-reliability.md) — checkpoint、retry、冪等性、中間成果物の検証。
- [ループエンジニアリング](loop-engineering.md) — 目標と停止条件。
- [チームで常設するエージェント](team-automations.md) — 組織の定期実行と費用・承認。
- [エージェントの費用管理](agent-costs.md) — 利用枠と上限。
- [エージェントに外部操作を与える手段の選び方](tool-selection.md) — 権限と副作用の境界。
