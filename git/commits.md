---
type: Rule
title: コミットのルール
description: コミットの単位、メッセージの書き方、承認、リポジトリに入れるものを定める。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-20T00:02:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-20T20:03:23+09:00 }
  - { by: human:satsuki, at: 2026-11-21T18:19:40+09:00 }
---

# コミットのルール

## 一般的なやり方に従うもの
- メッセージは [Conventional Commits](https://www.conventionalcommits.org/ja/v1.0.0/) の仕様に従う（MUST）。
- 1コミットに1つの変更を入れる。関係ない変更を混ぜない（SHOULD）。
- 本文には、差分を見ればわかる「何を」ではなく、「なぜ」を書く（SHOULD）。

## メッセージの言語
- 説明と本文は、リポジトリの `AGENTS.md` の「書く言語」で書く（MUST）。書き方は [AGENTS.mdのひな型](/templates/project-agents.md) に従う。
- type（`feat` など）は、書く言語にかかわらず英語のままにする（MUST）。例：`feat: ログインAPIを追加`
## メッセージに付けるもの
- AIが関わったコミットには、メッセージの最後に共著者の行（`Co-Authored-By: ...`）を付ける（MUST）。消してはならない（MUST NOT）。
- Decisionに関わるコミットには、本文にそのファイルのパスを書く（MUST）。例：`decisions/0001-adopt-okf.md`

## 承認
- AIは、ユーザーの承認なしにコミットしてよい（MAY）。コミットは記録で、push するまでは外に出ないため。
- push、PRの作成、マージの承認は、[PRのルール](/git/pull-requests.md) に従う。

## リポジトリに入れないもの・そろえるもの
- `.gitignore` で `ai-workspace/` を記録の対象から外す（MUST）。
- `.gitattributes` に `* text=auto eol=lf` を書き、改行コードをLFにそろえる（MUST）。
