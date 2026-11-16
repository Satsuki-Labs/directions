---
type: Rule
title: typeの一覧と変更のルール
description: 文書に使えるtypeの一覧と、typeを追加・変更するときの手順を定める。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-16T23:30:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-16T23:45:57+09:00 }
types:
  - name: Rule
    definition: 作業のやり方についての決まり。MUST/SHOULD/MAYで書く。
  - name: Decision
    definition: ひとつの設計判断と、その経緯と結果。
---

# typeの一覧と変更のルール

## 使えるtype
- 使えるtypeは、このファイルのメタデータの `types` にあるものだけである（MUST）。
- 各typeの意味は `definition` に従う。

## 合うtypeがないとき
- どのtypeにも合わない、または当てはめると本来の役割とずれる場合、AIは作業を止めて提案しなければならない（MUST）。
- 近いtypeで妥協してはならない（MUST NOT）。無理に当てはめると、typeの意味がぶれ、AIが迷う原因になる。
- 提案には次のことを書く（MUST）。
  - 新しいtypeの名前と、一文での定義
  - 既存のtypeでは合わない理由
  - 既存のtypeの名前を変えたり分けたりする場合は、影響を受ける既存ファイルの一覧

## 承認と記録
- ユーザーが承認してから、AIがこのファイルの `types` を書き換える（MUST）。既存ファイルの書き換えが必要な場合も、同じ承認の範囲で行う。
- 変更したことは `log.md` に残す（MUST）。typeの統合や廃止のような大きな変更は、Decisionとして記録する（SHOULD）。

## 追加の候補
次のtypeは、必要になった時点で上の手順に沿って追加する。まだ使ってはならない（MUST NOT）。

| 候補 | 内容 | 使い始める目安 |
|---|---|---|
| Spec | 作ったものの現在の仕様（API、DBスキーマなど） | portfolioを始めたとき |
| Design Doc | 作る前の設計検討 | portfolioを始めたとき |
| Guide | 手順書 | labs/linuxを始めたとき |
| Reference | 外部資料の要点のまとめ | 必要になったとき |

追加するときは、迷いやすい組み合わせの境目を `definition` に書く（MUST）。
- Rule と Guide：「どうすべきか」を決めるならRule、「どの順番でやるか」を書くならGuide。
- Decision と Design Doc：判断がひとつならDecision、作る前にまとめて検討するならDesign Doc。Design Docで決まったことは、個別のDecisionに切り出す。

## 根拠
- [0001: 文書形式の土台としてOKF v0.2を採用する](/decisions/0001-adopt-okf.md)
