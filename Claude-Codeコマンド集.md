# はじめに
Claude Codeのコマンドでよく使うもの使ってよかったものをClaudeに出して
もらえました。使った所感や新しいコマンドなど発見したら更新していきます。

# Claude Code スラッシュコマンド集
用途別にまとめた組み込みスラッシュコマンドの一覧です（2026年10月時点）。
`/` だけ入力すると、自分の環境・プランで使えるコマンドが一覧表示され、続けて文字を打つと絞り込めます。

---

## 1. プロジェクト開始時

| コマンド | 内容 |
| --- | --- |
| `/init` | 最初の `CLAUDE.md` を生成 |
| `/login` · `/logout` | Anthropic アカウントへのサインイン／サインアウト |
| `/web-setup` | Claude Code on the web 用に GitHub を接続 |
| `/install-github-app` | リポジトリに Claude GitHub Actions を設定 |
| `/team-onboarding` | 新メンバー向けに自分の環境の導入ガイドを生成 |
| `/setup-bedrock` · `/setup-vertex` | AWS Bedrock / Google Vertex AI の設定ウィザード |
| `/terminal-setup` | VS Code・Cursor などで Shift+Enter 等のショートカットを設定 |

## 2. 作業中

| コマンド | 内容 |
| --- | --- |
| `/model [model]` | プロンプトを失わずにモデルを切り替え |
| `/effort [level]` | 推論の深さを調整 |
| `/fast` | 高速モードの切り替え |
| `/plan [description]` | プランモードに直接入る（タスク記述も同時に渡せる） |
| `/branch [name]` | 元の会話を残したまま、ここから分岐 |
| `/btw <question>` | 履歴を汚さずに横道の質問をする |
| `/copy [N]` | Claude の直前の返答をクリップボードへコピー |
| `/diff` | 未コミット分・ターンごとの差分を対話的に表示 |
| `/add-dir <path>` | セッションにディレクトリを追加 |
| `/sandbox` | サンドボックスモードの切り替え |

## 3. コンテキストが埋まってきたら

| コマンド | 内容 |
| --- | --- |
| `/context` | コンテキストウィンドウの消費内訳を確認 |
| `/compact [instructions]` | 会話を圧縮（残したい内容を指示可能） |
| `/clear [name]` | 新しい会話を開始（前の会話は `/resume` から戻れる） |
| `/recap` | 現セッションを一行で要約 |
| `/memory` | `CLAUDE.md` の編集と自動メモリの確認 |

## 4. Claude に任せて放置したいとき

| コマンド | 内容 |
| --- | --- |
| `/goal <condition>` | 条件を満たすまで制御を返さない |
| `/loop [interval] [prompt]` | セッション内で定期実行（間隔省略で Claude が自分でペース配分） |
| `/schedule [description]` | クラウドに Routine を作成（別名 `/routines`） |
| `/batch <instruction>` | リファクタを 5〜30 本の並列 PR に分割 |
| `/autofix-pr [prompt]` | PR を監視し、CI 失敗時に修正をプッシュする Web セッション |
| `/tasks` | 並列実行中のものを一覧表示（別名 `/bashes`） |
| `/bg` | セッションをバックグラウンドへ送り、セッション一覧パネルを開く |

## 5. マージ前

| コマンド | 内容 |
| --- | --- |
| `/review [PR]` | セッション内でローカルレビュー（`/code-review` の別名） |
| `/ultrareview [PR]` | 複数エージェントによるクラウドレビュー |
| `/security-review` | 差分の脆弱性をスキャン |
| `/simplify [target]` | 並列エージェントが変更コードを見て整理・効率化の改善を適用（バグ探しは `/review` で） |
| `/verify` | テストや型チェックに頼らず、アプリを実際にビルド・起動して変更が意図どおり動くか確認（同梱スキル。自分で呼び出したときだけ実行） |
| `/run` | プロジェクトのアプリを起動・操作して、変更が動いている様子を確認（同梱スキル） |
| `/run-skill-generator` | `/run` と `/verify` がアプリをビルド・起動・操作できるよう、プロジェクト専用スキルを作成 |

## 6. 不調なとき

| コマンド | 内容 |
| --- | --- |
| `/doctor` | インストール・設定・MCP・スキル・コンテキストを診断。`f` で自動修正 |
| `/debug [description]` | 実行時の問題を調べるコマンド（同梱スキル）。現セッションのデバッグログを有効化し、ログを読んで原因を分析。`claude --debug` で起動していなければログはこの時点から記録開始。問題の内容を添えると分析の焦点を絞れる |
| `/heapdump` | メモリ使用量が急増したときにスナップショットを `~/Desktop` へ保存 |
| `/feedback [report]` | Anthropic にバグ報告（別名 `/bug`） |

## 7. セッション間の移動

| コマンド | 内容 |
| --- | --- |
| `/resume [session]` | セッションを選んで再開。PR の URL から探すことも可能（別名 `/continue`） |
| `/list-agents` | メッセージを送れる他のセッションを表示（別名 `/peers`） |
| `/rename [name]` | 現セッションの名前を変更 |
| `/teleport` | Web 版のセッションをターミナルに取り込む（別名 `/tp`） |
| `/desktop` | デスクトップアプリで続行（別名 `/app`） |
| `/remote-control` | claude.ai から遠隔操作できるようにする |
| `/export [file]` | 会話をプレーンテキストで書き出し |

## 8. 使用量・情報

| コマンド | 内容 |
| --- | --- |
| `/usage` | コスト・プラン上限・統計（別名 `/cost`、`/stats`） |
| `/insights` | セッションの傾向（依頼の種類・言語・つまずき）を分析 |
| `/release-notes` | 変更履歴を表示 |
| `/usage-credits` | 上限に達したときに利用クレジットを設定・申請（旧 `/extra-usage`） |

## 9. カスタマイズ

| コマンド | 内容 |
| --- | --- |
| `/config` | 設定画面：テーマ・モデル・出力スタイル・エディタモードなど（別名 `/settings`） |
| `/theme` | テーマ変更（カスタムテーマ作成も可） |
| `/color` | プロンプトバーの色を変更 |
| `/statusline` | ステータスラインを設定 |
| `/keybindings` | キーバインドを編集 |
| `/agents` | サブエージェントを管理 |
| `/hooks` | 設定済みフックを確認 |
| `/mcp` | MCP サーバーを管理 |
| `/permissions` | 許可・確認・拒否ルールを設定（別名 `/allowed-tools`） |
| `/skills` | スキル一覧。`t` でトークン順に並べ替え、`Space` で非表示 |
| `/skill-doctor` | 各スキルのコストと使用回数を表示 |
| `/plugin` | プラグインを管理 |
| `/reload-plugins` | 再起動せずにプラグインを再読み込み |

---

## 補足

- **スキルとの違い**：スキルは `~/.claude/skills/<名前>/SKILL.md` に置く Markdown で、`/` メニューに並びますが自分で作成・導入するもの。`/batch`・`/loop`・`/simplify`・`/debug`・`/verify`・`/run` などは同梱スキルとして提供されています。
- **削除済みコマンド**
  - `/pr-comments` → Claude に PR コメントを直接読ませる
  - `/vim` → `/config` の Editor mode を使う
  - `/ultraplan` → ターミナルのプランモード、または Claude Code on the web を使う
- バージョンによって増減するため、最新情報は公式リファレンスで確認してください。

## 参考

- [公式: Commands reference](https://code.claude.com/docs/en/commands)
- [Slash commands in Claude Code: the cheat sheet the docs don't give you (wmedia.es)](https://wmedia.es/en/tips/claude-code-slash-commands-cheat-sheet)