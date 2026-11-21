---
type: Rule
title: 記録のルール
description: ユーザーの指摘をルールに残す手順と、Decisionを作るタイミングを定める。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-21T18:17:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-21T18:19:40+09:00 }
---

# 記録のルール

## ユーザーの指摘をルールに残す
- 次のものが出たら、AIはルールに書くかを提案する（MUST）。提案には、置き場所（directions か、プロジェクトのルールか。どのファイルか）と文面を添える。
  - AIのふるまいへの指摘
  - その作業の外でも当てはまる好み
- 一回限りの指示では提案しない。
- AIのメモリだけに残してはならない（MUST NOT）。メモリはほかのAIと共有できないため。
- 承認されたら下書きにし、[人間による確認のルール](/documents/verification.md) に従って有効にする。

## Decisionを作るタイミング
- 実装を担当するAIに作業を指示する前に、そこまでに決まった設計の判断を Decision にする（MUST）。判断ごとに1つ作る。
- Decision はユーザーの確認を受けてから、指示にリンクする（MUST）。
- 判断を含まない小さな指示では、作らなくてよい（MAY）。例：誤字の修正。
- 書き方は [Decisionの書き方](/documents/decision-format.md) に従う。
