---
type: Rule
title: 必須のメタデータ
description: 文書の先頭に書くメタデータの必須項目と、その書き方を定める。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-16T23:30:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-16T23:45:57+09:00 }
required_fields: [type, title, description, status, generated]
---

# 必須のメタデータ

## 必須の項目
すべての文書は、先頭のメタデータ（YAML）に `required_fields` の項目を書かなければならない（MUST）。

| 項目 | 書き方 |
|---|---|
| `type` | [typeの一覧](/documents/types.md) にあるものだけ |
| `title` | 文書の名前 |
| `description` | 中身を一文で書く |
| `status` | `draft`（下書き）/ `stable`（有効）/ `deprecated`（廃止） |
| `generated` | 誰がいつ書いたか。`{ by: <書いた人>, at: <日時> }` |

```yaml
---
type: Rule
title: テストの書き方
description: テストを書くときの方針を定める。
status: draft
generated: { by: claude/opus-5.5, at: 2026-11-16T21:00:00+09:00 }
---
```

## 任意の項目
OKFで決められている次の項目は、必要なときに書いてよい（MAY）。
- `verified`：誰がいつ確認したか。書き方は [人間による確認のルール](/documents/verification.md) に従う。
- `sources`：元にした資料
- `tags`：分類のためのタグ
- `stale_after`：この日を過ぎたら古いとみなす日付

## 書いた人・確認した人の書き方
| 人 | 書き方 | 例 |
|---|---|---|
| Claude | `claude/<モデル名>` | `claude/opus-5.5` |
| Codex | `codex/<モデル名>` | `codex/gpt-6.1-sol` |
| 自分 | `human:satsuki` | `human:satsuki` |

推論の強さ（high など）や高速版かどうかは、モデルではなく設定なので書かない。

## 日時の書き方
日時は、時差付きのISO 8601で書く（MUST）。例：`2026-11-16T21:00:00+09:00`

## 対象外のファイル
次のファイルにはメタデータを書かない。
- `AGENTS.md`：AIのツールがそのまま読むファイルなので、OKFの文書として扱わない。
- `index.md`・`log.md`：OKFで役割が決まっている特別なファイル。

## 根拠
- [0001: 文書形式の土台としてOKF v0.2を採用する](/decisions/0001-adopt-okf.md)
