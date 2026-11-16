---
type: Rule
title: 人間による確認のルール
description: 文書が有効になる条件と、確認の記録のしかたを定める。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-16T23:30:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-16T23:45:57+09:00 }
---

# 人間による確認のルール

AIが書いたものを、読まずにそのまま通さないためのルール。

## 有効になる条件
- Rule と Decision は、`verified` に `human:` で始まる確認者がいる場合にだけ有効とする（MUST）。
- `verified` に `human:` がない文書は、下書きとして扱う。AIはこれを守るべきルールとして扱ってはならない（MUST NOT）。

## 確認の記録
- 確認したら、`verified` に確認者と日時を加え、`status` を `stable` にする（MUST）。
  ```yaml
  verified:
    - { by: human:satsuki, at: 2026-11-16T22:59:20+09:00 }
  ```
- AIが `verified` に `human:` を加えてよいのは、ユーザーが会話の中で確認したとはっきり言ったときだけである（MUST）。
- AIは、自分で書いて自分で確認したことにしてはならない（MUST NOT）。

## 確認済みの文書を変えるとき
- 確認済みの文書の中身を変えたら、`status` を `draft` に戻し、もう一度確認を受ける（MUST）。前の `verified` は消さずに残す。
- 誤字やリンク切れの修正のように、意味が変わらない変更は対象外とする。

## 根拠
- [0001: 文書形式の土台としてOKF v0.2を採用する](/decisions/0001-adopt-okf.md)
