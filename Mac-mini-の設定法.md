# Mac mini を個人開発の実行マシンにする設定方法

スリープしない Mac mini を、自分用の実行マシンにするための手順。
QA ダッシュボードの4層（`personal-dev-qa-dashboards-design.md`）のうち「集める」層で、GitHub Actions に載らないものを受け持たせる。
特定の組織・製品に依存しない、手順と注意点だけを書く。

---

## 1. 役割を決める

| 置き場所 | 向いているもの |
|---|---|
| GitHub Actions（第一候補） | ログインが要らない E2E、GitHub API の取得、スナップショット、鮮度チェック |
| Mac mini | ログイン状態（`.auth`）が要るブラウザテスト、`claude -p`、実機（iPhone・Android）、数時間かかる処理 |

- **Actions で済むものは Mac mini に載せない**
- Mac mini が止まったときの見張りは Actions 側に置く（7章）

## 2. macOS の初期設定

1. **実行専用のユーザーを作る**（例: `runner`）。普段使うアカウントと設定・鍵を混ぜない
2. **スリープしないようにする**
   ```bash
   sudo pmset -a sleep 0 disksleep 0 displaysleep 10 autorestart 1 womp 1
   pmset -g   # 確認
   ```
   - `autorestart 1`：停電のあと自動で起動する
   - `womp 1`：ネットワーク経由で起こせる
3. **macOS の自動インストールをオフにする**（システム設定 → 一般 → ソフトウェアアップデート → 自動アップデート）。ダウンロードだけにして、夜中の再起動で処理が止まらないようにする
4. **FileVault と自動ログインのどちらを取るか決める**
   - FileVault がオンだと、再起動のあと**本体の前でロックを解くまで SSH も画面共有もつながらず**、定期実行も動かない
   - 選択肢は2つ
     - FileVault をオフにして、実行用ユーザーを自動ログインにする（手間が少ない）
     - FileVault はオンのまま、再起動したら本体の前で解く運用にする（安全）
   - 前者を選ぶなら、このマシンに**仕事の認証情報を置かない**

## 3. リモートから操作できるようにする

- システム設定 → 一般 → 共有 で、**リモートログイン（SSH）**と**画面共有**をオンにする
- 外出先からもつなぐなら Tailscale を入れる（ポート開放が要らない）
- ノートPCの `~/.ssh/config` に足しておくと `ssh mini` で入れる
  ```
  Host mini
    HostName <Mac mini の名前か Tailscale の IP>
    User runner
  ```

## 4. 開発ツールを入れる

```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git gh node   # Node のバージョンを固定するなら mise か nvm
gh auth login
npm install -g @anthropic-ai/claude-code   # claude -p を使う場合
# リポジトリを clone したあと
npm ci && npx playwright install --with-deps chromium
```

## 5. 定期実行は cron ではなく launchd で組む

`~/Library/LaunchAgents/dev.personal.qa-nightly.plist` の例:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>dev.personal.qa-nightly</string>
  <key>ProgramArguments</key>
  <array><string>/bin/bash</string><string>/Users/runner/bin/qa-nightly.sh</string></array>
  <key>StartCalendarInterval</key>
  <dict><key>Hour</key><integer>21</integer><key>Minute</key><integer>0</integer></dict>
  <key>StandardOutPath</key><string>/Users/runner/logs/qa-nightly.log</string>
  <key>StandardErrorPath</key><string>/Users/runner/logs/qa-nightly.log</string>
</dict></plist>
```

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/dev.personal.qa-nightly.plist  # 登録
launchctl kickstart -k gui/$(id -u)/dev.personal.qa-nightly                             # 今すぐ1回
launchctl bootout gui/$(id -u)/dev.personal.qa-nightly                                  # 解除
```

- ブラウザやキーチェーンを使う処理は **LaunchAgent**（ログイン中のユーザーで動く）にする。LaunchDaemon は画面のないセッションで動くため、ブラウザやキーチェーンが使えないことがある。そのため 2章の自動ログインが要る
- launchd から起動したプロセスは `PATH` がほぼ空。スクリプトの先頭で**明示する**
- マイク・画面収録などの権限は起動したアプリに付く。権限が要る処理は Terminal.app から起動しないと動かないことがある

## 6. 実行スクリプトの形（`~/bin/qa-nightly.sh`）

```bash
#!/bin/bash
set -euo pipefail
export PATH=/opt/homebrew/bin:/usr/bin:/bin
cd ~/src/qa-dashboards
git fetch origin
WT=$(mktemp -d)/wt
git worktree add --detach "$WT" origin/main      # 作業中のブランチに書かない
cd "$WT"
npm ci
npx playwright test --reporter=json > results.json || true
npx tsx scripts/record-runs.ts results.json      # runs.jsonl に追記
echo "{\"kind\":\"heartbeat\",\"at\":\"$(date -u +%FT%TZ)\"}" >> data/heartbeat.jsonl
git switch -c "auto/nightly-$(date +%Y%m%d)"
git add data && git commit -m "chore: nightly run" && git push -u origin HEAD
gh pr create --draft --fill
cd ~ && git worktree remove --force "$WT"
```

- **origin/main の worktree で動かし、結果は必ず commit・PR にする**。手元の作業フォルダに書くと、別のブランチに埋もれて誰も気づかない
- **実行のたびにハートビートを1行書く**（ダッシュボードの設計書 5章ステップ5。「変化なし」と「止まっている」を区別する）

## 7. 秘密情報と見張り

- `.env` はリポジトリに入れず、`.env.example` に箱だけ置く
- ログイン状態（`.auth/*.json`）は Mac mini の中だけに置き、`.gitignore` に入れる
- 鍵は可能ならキーチェーンに入れ、`security find-generic-password -w -s <名前>` で読む
- GitHub Actions の `freshness.yml` で `heartbeat.jsonl` の最後の時刻を毎朝見て、古ければ失敗にする（Actions の失敗通知が来る）
- 週1回の処理は、しきい値を「7日＋半日」程度にする

## 8. 最初の一歩

2章の 2〜4（スリープなし・更新オフ・FileVault の方針）と 3章の SSH まで済ませる。そこから先はノートPCから `ssh mini` で進められる。
