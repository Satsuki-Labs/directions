# directions

AIエージェント（Claude Code・Codex・Antigravity CLI）と開発するときに、全プロジェクトで共通に読ませる、個人の作業ルール集です。

## 方針
ハーネスやモデルによって変わっていくところはあまり締め付けず、好みや考えが出るところを中心に整備しています。

## 構成
| ファイル | 中身 |
|---|---|
| `AGENTS.md` | 入口。役割ごとの決まり、ファイルの形、文書の書き方 |
| `review.md` | レビューの原則 |
| `testing.md` | テストのルール |
| `PROJECT.md` | directions 自身の設定 |
| `templates/` | 新しいプロジェクトにコピーするひな型 |
| `decisions/` | 過去の判断の記録 |

## つなぎ方
各ツールの全体の設定から、`AGENTS.md` を読ませています。
- Claude Code：`~/.claude/CLAUDE.md` で、`AGENTS.md`・`review.md`・`testing.md` と、学びたいことのリストを読み込む
- Codex：`~/.codex/AGENTS.md` に、`AGENTS.md` を読むよう書く
- Antigravity CLI：`~/.gemini/GEMINI.md` に、`AGENTS.md` を読むよう書く
