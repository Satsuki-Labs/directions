---
type: Rule
title: フォルダ構成と置き場所
description: directionsのフォルダの役割と、文書をどこに置くかの決め方を定める。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-16T23:30:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-16T23:45:57+09:00 }
  - { by: human:satsuki, at: 2026-11-20T20:03:23+09:00 }
  - { by: human:satsuki, at: 2026-11-21T18:22:08+09:00 }
folders:
  phase:
    - { name: workflow, role: 進め方とAIとの協働（作業の流れ、止まって聞く場面、報告、承認、ai-workspaceの使い方） }
    - { name: requirements, role: 要件定義 }
    - { name: architecture, role: システムの構成やモジュールの分け方 }
    - { name: coding, role: どの言語にも通じるコードの書き方 }
    - { name: testing, role: テスト }
    - { name: review, role: レビュー }
    - { name: git, role: git・GitHub・PR }
    - { name: ci, role: CI }
  domain:
    - { name: ui, role: フロントエンドのデザインの原則、使いやすさ、アクセシビリティ }
    - { name: api, role: APIの設計 }
    - { name: database, role: スキーマ設計、マイグレーション、インデックス }
    - { name: security, role: 秘密情報、認証、入力の検証、依存ライブラリ }
    - { name: operations, role: デプロイ、ログ、監視、バックアップ、障害対応 }
  other:
    - { name: documents, role: 文書の書き方（OKFの独自ルール） }
    - { name: decisions, role: directionsのルールについての判断 }
    - { name: templates, role: 新しいプロジェクトを作るときのひな型 }
    - { name: ai-workspace, role: AIの一時的な作業場所 }
---

# フォルダ構成と置き場所

## ルート直下のファイル
- `AGENTS.md`：AIの入口。必ず読むものの一覧を書く。
- `index.md`：目次（OKF）。

## フォルダ
フォルダの一覧と役割は、このファイルのメタデータの `folders` に従う（MUST）。
- **段階（phase）：** 「いつやるか」で分けたフォルダ。
- **分野（domain）：** 「何を作るか」で分けたフォルダ。
- **その他（other）：** 文書の書き方、判断、ひな型、AIの作業場所。

## 置き場所の決め方
迷ったら、次の順で決める（MUST）。
1. 特定の分野に固有のルールは、分野のフォルダに置く。例：「APIのエラーは同じ形式で返す」は `api/`。
2. どの分野にも共通のルールは、段階のフォルダに置く。例：「関数には一つの責任だけを持たせる」は `coding/`。
3. 複数の段階にまたがるルールは、その作業をする段階のフォルダに置き、ほかからはリンクする。例：PRのレビューで何を見るかは `review/`、PRの出し方は `git/`。

同じ内容を複数の場所に書いてはならない（MUST NOT）。

## 書いた後の確認
文書を書いたり直したりしたら、確認を求める前に、ほかの全文書と照らして次を確かめる（MUST）。見つけたら先に直し、確かめたことを報告する。
- 食い違うルールがないか
- 同じ内容がほかに書かれていないか

## decisions/ の範囲
- directionsの `decisions/` には、directionsのルールそのものについての判断だけを置く。
- 各プロジェクトだけの判断は、そのプロジェクトの `decisions/` に置く。

## フォルダの作り方
- フォルダは、中身を書き始めるときに作る（MUST）。空のフォルダを先に作らない。
- `folders` にない新しいトップレベルのフォルダは、AIが提案し、ユーザーが承認してから作る（MUST）。提案には、名前、役割、既存のフォルダでは合わない理由を書く。
- 承認されたら、このファイルの `folders` を書き換え、`log.md` に残す（MUST）。
