# 変更履歴

## 2026-11-21
* `workflow/` に4つのルールを作り、確定した。
  * [AIとの協働のルール](/workflow/collaboration.md)
  * [報告と返答のルール](/workflow/reporting.md)
  * [記録のルール](/workflow/recording.md)
  * [調べもののルール](/workflow/research.md)
* [コミットのルール](/git/commits.md) を、承認なしにコミットしてよいように変え、確認し直した。
* [ブランチとPRのルール](/git/pull-requests.md) の説明の書き方を報告と返答のルールへのリンクにし、マージにも承認が要ると書いて、確認し直した。
* `AGENTS.md` の必ず読むものに、`workflow/` を足した。
* [フォルダ構成と置き場所](/documents/structure.md) に、書いた後に衝突と重複を確かめるルールを足し、確認し直した。
* フォルダ `review/` を作り、[レビューの原則](/review/principles.md) を作って確定した。`AGENTS.md` の必ず読むものに、レビューのときの `review/` を足した。

## 2026-11-20
* `git/` に2つのルールを作り、確定した。
  * [コミットのルール](/git/commits.md)
  * [ブランチとPRのルール](/git/pull-requests.md)
* フォルダ `templates/` を追加し、[プロジェクトのAGENTS.mdのひな型](/templates/project-agents.md) を作って確定した。
* [フォルダ構成と置き場所](/documents/structure.md) のフォルダ一覧に `templates` を足し、確認し直した。
* `AGENTS.md` の必ず読むものに、コミット・push・PRのときの `git/` を足した。

## 2026-11-17
* git を始め、`ai-workspace/` を記録の対象から外した。
* `.gitattributes` で、改行コードをLFにそろえた。

## 2026-11-16
* [0001: 文書形式の土台としてOKF v0.2を採用する](/decisions/0001-adopt-okf.md) を確定した。
* `documents/` に5つのルールを作り、確定した。
  * [typeの一覧と変更のルール](/documents/types.md)：最初のtypeは Rule と Decision の2つ。
  * [必須のメタデータ](/documents/metadata.md)
  * [人間による確認のルール](/documents/verification.md)
  * [Decisionの書き方](/documents/decision-format.md)
  * [フォルダ構成と置き場所](/documents/structure.md)
* AIの入口の `AGENTS.md` と、目次の `index.md` を作った。
