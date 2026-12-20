# 次回UAT予測のやり方（個人開発用メモ）

マージ済みのPRから「次のリリースで来るUATチケットの件数と中身」を毎日予測する方法。
社内の実装（`uat-forecast.mjs` / `uat-forecast/lib.mjs`）から、考え方と計算式だけを取り出したもの。
社内のID・APIキー・リポジトリ名などは入れていない。

---

## 1. 何を予測するか

- 次のリリースでUATチケットが **何件** 来るか（中央値と幅）
- その件数がいつもと比べて多いか少ないか（**テスト量 7段階**）
- どのPRが **要注意**（DB・課金・権限など）か、UAT で何を見ればよいか
- リリース後に実績と比べて、**予測の当たり具合** を記録し、次回の予測に使う

## 2. 前提にしているリリースの流れ

```
feature PR ──▶ main ──(フリーズ: release/vX.Y.Z ブランチを切る)──▶ production
                ▲                                                 ▲
   staging ブランチ（chat-staging など）は main へまとめて合流       hotfix/vX.Y.Z が直接入ることもある
```

- リリースPR（`release/vX.Y.Z` → `production`）の **本文に含まれるPR番号（`GH-1234`）が正解の一覧**
- PRタイトル・ブランチ名に開発チケットID（`STUDIO-123` など）が入っている
- UATチケットは Linear の「Release YYYY/MM/DD」プロジェクトにまとまる

自分の環境に合わせて変えるのは「チケットIDの接頭辞」「staging ブランチ名」「リリース周期」くらい。

## 3. フェーズ

| フェーズ | 判定 | 予測の対象PR |
|---|---|---|
| 蓄積中 | production 向けの開いたリリースPRが無い | 前回リリースPRの作成日時以降に main にマージされたPR ＋ 候補の staging にマージされたPR |
| フリーズ中 | `release/vX.Y.Z` の PR が開いている | リリースPR本文の `GH-番号`（＋ staging 経由のPR） |

- 対象バージョン：フリーズ中はリリースPRの版、蓄積中は直近リリースのマイナーを +1
- リリース予定日：フリーズ中は PR 作成日以降の最初の金曜。蓄積中は **前回の「予定日」** から 1 週間後の金曜
  （実際のマージ日から数えると、遅れた回に次の予定まで後ろへずれる）

## 4. 毎日の処理

1. GitHub から PR を集める（production 向け・main 向け・staging 差分・hotfix）
2. **PR台帳** に積み上げる（1PR＝1行、`pr_number` で upsert、`first_seen` / `last_seen` を持つ）
   - 取得漏れがあっても日をまたいで埋まる
   - 一度ある版に割り当てたPRはその版のまま（前回リリースPR本文にある番号だけ付け替える）
3. 除外する：
   - 前回リリースに入ったPR（前回リリースPR本文の番号）
   - hotfix で先に本番に出たPR（`Cherry-picked PRs:` 行やコミットの `Merge pull request #N` から拾う）
   - backmerge（`merge production into main` など）
4. 各PRを分類する（後述：チーム・UAT影響・サイズ・要注意）
5. 予測を出して **日次記録**（1日1行、`run_date` で冪等）に書く
6. フリーズ中・リリース後は Linear から **実績** を取り、**リリース記録**（`target_version` で冪等）に書く

保存先は3つ（社内では Studio の Custom Object。個人なら SQLite や JSON ファイルで十分）:

| 記録 | キー | 主な項目 |
|---|---|---|
| daily | run_date | phase, target_version, release_date, pr_count, pred_tickets(low/high), feature_ids, change_kinds, test_volume |
| release | target_version | release_date, release_gh_numbers, feature_ids, pred_tickets_at_cut, pred_tickets_at_freeze, actual_tickets, actual_by_team, conversion_rates, missed_ids, false_ids |
| prs | pr_number | title, head, base, kind(main/staging/hotfix), labels, size, merged_at, target_version, excluded, first_seen, last_seen |

## 5. PR の分類ルール（`lib.mjs` 相当、副作用なしの関数にしてテストで固定する）

### チーム
- タイトル・ブランチ名から ID を正規表現で抜く：`/\b(STUDIO|CHNL|SPEECH|AX|PLG|DATA|...)-(\d+)\b/gi`
- **接頭辞 → チーム** で決める（リリースPR本文の見出しは時期で揺れるので使わない）
- ID が無いPRはタイトルのタグ（`[studio]`, `feat(chat):` など）でチームを付けるが、**件数予測には入れない**（一覧にだけ出す）

### UAT影響の有無
影響なしとみなすもの：
- タイトルが `docs` / `test` / `chore` / `spec` / `infra` / `sre` / `security` で始まる、`runbook`、`Merge ...`、`backmerge`
- ラベルが `specs` / `steering` / `terraform` / `docs` だけ（`size:*` は除いて判定）

> このルールは過去の変換率を測ったときと同じにしておく。変えると過去の変換率と食い違う。

### サイズ
- `size:XS〜XL` ラベルがあればそれ。無ければ追加＋削除行数から推定（<10 XS / <100 S / <500 M / <1000 L / それ以上 XL）
- 規模スコア：XS=1, S=2, M=3, L=5, XL=8 の合計

### 要注意（UAT での確認観点つき）
| 種類 | 判定 | 確認すること |
|---|---|---|
| DB の変更 | `prisma` ラベル（タイトルの "migrate" は使わない。リファクタにも付くため） | 既存データが変更後も表示・編集できるか |
| サーバー設定 | `terraform` ラベル | 画面が開く・ファイル保存など基本操作 |
| お金・プラン | タイトルに billing / plan / credit / invoice / subscription / seat … | 無料・有料それぞれで使える機能と金額表示 |
| 権限 | permission / iam / acl / role | 立場を変えて、できる操作・止められる操作 |
| ログイン | sso / saml / scim / oauth / login | 通常ログインと SSO・外部連携 |
| 削除 | delete / destruction / 削除 | 消すべきものだけ消えるか |

hotfix で先に出たPRは原則UAT対象外。ただし **XL か要注意のものだけ「再確認」** に出す（L まで入れると多すぎて絞り込みにならなかった）。

## 6. 予測の計算

### 6.1 根拠ID
UAT影響ありのPRに付いたチケットIDを、チームごとに重複なしで集める（`featureIdsByTeam`）。

### 6.2 変換率（チームごと）
過去のリリースで

```
変換率[team] = UATチケット実績[team] ÷ 根拠ID数[team]
```

を記録しておき、**直近4回の平均** を使う。実績が無いチームだけ初期値（例：studio 0.5 / channel 0.3 / voice 0.15）。

注意：
- **対象版より前に出たリリースだけ** で平均する（フリーズ中は対象版自身にも実績が書かれ、自分の答えで自分を予測してしまう）
- 分母の根拠IDは **フリーズ後（リリースPR本文で照合した後）** のものを使う。蓄積中は取りこぼしで少なく、変換率が高く出る
- 定例の回帰テストチケット（例：voice 毎回1件）は分子から引き、予測では最後に +1 する

### 6.3 新機能 / 改修の重み
新機能のほうがUATチケットになりやすい（実測で約2倍：新機能 27% / 改修 13%）。

- 各IDを LLM に `new` / `fix` で判定させる（**タイトルの動詞 Add/Fix で機械的に分けると差が出ない**ので中身で判断させる）
- 判定は日次記録に残し、翌日以降は使い回す
- 重みは過去の新機能比率（23.6%）で平均が 1 になるよう正規化する → 既存の変換率をそのまま使える

```
norm = share * ratio + (1 - share)     // share=0.236, ratio=2
w_new = ratio / norm ≒ 1.62
w_fix = 1 / norm     ≒ 0.81
判定できなかったIDは 1
```

### 6.4 中央値
```
pred[team] = round( Σ(IDの重み) × 変換率[team] )
pred[voice] += 1          // 定例の回帰テスト
median = Σ pred[team]
```

### 6.5 幅（low / high）
固定の ×0.6〜×1.4 は根拠が無く、過去4回中3回が上限を超えた。代わりに **バックテスト** で決める：

1. 過去の各リリースについて「その直前4回の変換率で予測していたら何件か」を試算（実際に記録した予測があればそちら）
2. 直近4回の `実績 ÷ 予測` の最小〜最大（1倍は必ず含める）を中央値に掛ける
3. 2回分に満たないときだけ ×0.6〜×1.4

### 6.6 テスト量（7段階）
件数だけだと多いのか少ないのか分からないので、直近9回の実績平均と比べる：

```
ratio = median ÷ 平均実績
境界 0.45 / 0.65 / 0.85 / 1.15 / 1.35 / 1.55
→ かなり少ない / 少ない / やや少ない / 通常通り / やや多い / 多い / かなり多い
```

## 7. 実績の取り方（Linear）

- リリース予定日の前後5日で最も近い「Release YYYY/MM/DD」プロジェクトのチケットを全部取る
- 数えないもの：
  - **子チケット**（UAT中に見つけた不具合を親の下に起票したもの。数えると膨らむ）
  - タイトルがトグル有効化・依頼・テンプレ（ひな形）のもの（本文中の「テンプレート」は機能名なので外さない）
  - キャンセル（件数は別に残す）
- チームはタイトルの ID → 無ければラベル（studio / speech / chat …）→ それも無ければ others
- フリーズ中は毎日上書き（切り出し日に起票が続くため）、リリース後は未記録のときだけ書く

記録すること：実績、蓄積中最終日の予測（`pred_tickets_at_cut`）、**フリーズ初日の予測**（`pred_tickets_at_freeze`、一度書いたら変えない）、差、チーム別変換率、
`missed_ids`（UATに来たのに予測に無かったID）、`false_ids`（予測したのに来なかったID）、新機能/改修ごとの的中数（重みの見直し用）。

> 予測の考え方そのものの外れは「フリーズ初日の予測」で見る。蓄積中の予測は取りこぼしで対象が少ない（例：切り出し前日 99本 → 照合後 169本）。

## 8. LLM に任せている部分

すべて「出力は ```json で囲んだ JSON だけ」と指定し、最後の json ブロックを読む。読めなければ1回だけやり直す。`complete:false` が来たらメモに残す。

| 依頼 | 出力 |
|---|---|
| 新機能・改修の判定（60 IDずつ） | `{"complete":true,"kinds":{"ID":"new"\|"fix"}}` |
| UAT観点の作成 | チーム別の Markdown 表（主な変更 / UAT観点）。PRタイトルから読めないことは書かせない |
| テスト観点・テストケースの下書き | PRタイトルからの下書き |
| Linear 実績の取得 | `{"project_name":..., "tickets":[{id,title,labels,status_type,parent_id}]}` |

LLM の応答が長い（数分）ときは HTTP クライアントのタイムアウトに注意（Node の fetch は既定でヘッダー待ち300秒で落ちる → `node:https` で15分にした）。

## 9. ハマりどころ（実際に起きたこと）

- GitHub をエージェント経由で読むと **マージ済み一覧が件数上限で漏れる**。作成日時で絞られると「作成が古く最近マージされた大きなPR」が系統的に漏れる → **更新日時の新しい順で取り、since より古くなったら打ち切る** と指定する
- 漏れは台帳に日をまたいで積み上げて埋め、フリーズ時にリリースPR本文の番号と照合して **網羅率** を残す
- LLM はPR番号を `16195` / `"16195"` / `"GH-16195"` / `"#16195"` のどれでも返す → 数字だけ抜いて正規化（`Number("GH-16195")` が NaN で302件消えたことがある）
- JSON 型の保存先が配列を受け付けない → `{items:[...]}` に包んで書き、読むときに戻す
- upsert で insert 直後に PATCH するときは、返り値に ID が無ければ一覧から引き直す
- 予測は「ID の付いたPR」しか数えられない。ID の無いUAT影響ありPRはチーム別の件数だけ別に出す（未追跡）

## 10. 個人で作るときの最小構成

```
forecast/
  lib.ts          # 5〜7章の関数（副作用なし）
  lib.test.ts     # 判定ルールをテストで固定
  gather.ts       # GitHub GraphQL で PR を集める（gh auth token でOK）
  store.ts        # daily / release / prs の upsert（SQLite か JSON）
  main.ts         # 4章の流れ
```

- GitHub の取得は GraphQL の search（`repo:o/r is:pr is:merged base:main merged:>=ISO`、100件ずつページング）と、
  `pullRequests(baseRefName:"production", first:60, orderBy:CREATED_AT DESC)` で足りる
- staging の未合流分は REST `GET /repos/{o}/{r}/compare/main...{branch}` のコミット見出しから PR 番号を抜く
- 定期実行は毎日1回（GitHub Actions の cron など）。日次記録が抜けるとその日の点は戻らない
- 最初の数回は実績が無いので変換率は初期値。**4回分の実績が溜まってから** 幅と変換率が意味を持つ
