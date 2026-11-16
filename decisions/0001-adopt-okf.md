---
type: Decision
title: 文書形式の土台としてOKF v0.2を採用する
description: directionsと全プロジェクトの文書を、Open Knowledge Format v0.2を土台にした独自ルールで書く。
status: stable
generated: { by: claude/opus-5.5, at: 2026-11-16T21:20:00+09:00 }
verified:
  - { by: human:satsuki, at: 2026-11-16T22:59:20+09:00 }
  - { by: human:satsuki, at: 2026-11-16T23:37:39+09:00 }
sources:
  - resource: https://github.com/GoogleCloudPlatform/open-knowledge-format/blob/main/SPEC.md
    title: Open Knowledge Format SPEC v0.2
---

# 0001: 文書形式の土台としてOKF v0.2を採用する

## 経緯

### 要件（human:satsuki・原文）
> ①AIが作業するうえで作業しやすいこと②私の指示や設計判断を適切に残せることが必要です。

> dbにインデックスがあるように、資料の扱いにもメタデータや書き方の決まり、AIにとって迷わない(一意に定まる）、すぐに探せる、必ず読むものは読むことなどが重要。

> AIで作業していると途中で疲れたり、おかしなことを言ってきたり、日本語が下手すぎたりしてだんだん中身を読まなくなったり丸投げになったりします。こういうのをdirectionsで防ぎつつ、適切に記録をとれるようにしたい。

> そしてこれらの考え方は、directionsに限りません。①は全プロジェクトに言えるし、②はポートフォリオ等に使います。

**AIの読み取り：**
- 文書には、メタデータと書き方の決まりが必要。AIが迷わず、すぐに探せ、必ず読むものを読む状態にする。
- AIが書いたものを読まずに通す「丸投げ」を、仕組みで防ぎたい。
- 指示や設計判断を、ポートフォリオや面接で使える形で記録したい。
- この形式は directions だけでなく、全プロジェクトで使う。

### 提案1（claude/opus-5.5）
独自の形式を提案した。
- 捨てる作業物（ai-workspace）と残す文書を分ける。
- 先頭にメタデータ（type・status・applies_to など）を書く。
- 1テーマ1ファイルにし、INDEX.md で探せるようにする。
- MUST/SHOULD/MAY で書く。
- 設計判断はADR形式で残す。

「googleではKOF」が何を指すかは特定できず、Design DocかOKRのことかと推測した。

### 判断1（human:satsuki・原文）
> OKFだった。調べてみて。OKRやdesign docとかも価値がありそうなので、必要に応じて使います。

**AIの読み取り：**
- 要件を満たす既存の規格として、OKFを検討する。
- OKR・Design Docは、OKFを置き換えるものではない。必要に応じて併用する。
- （解釈）独自の形式を一から作るより、既存の規格に乗るほうを優先する。

### 提案2（claude/opus-5.5）
OKF v0.2を調査して報告した。
- **OKFにあるもの：**
  - 1ファイル1概念で、ファイルのパスがIDになる。
  - 目次の index.md と、変更履歴の log.md がある。
  - 必須の項目は `type` だけ。ほかに `status` もある。
  - `generated`（誰が書いたか）と `verified`（誰が確認したか）で、信頼度が3段階に分かれる。
- **独自に決める必要があるもの：** 「必ず読むもの」の指定、typeの種類、リンクの意味の区別。
- **OKRとDesign Doc：** OKFとは役割が違う。OKFの形式で書くこともできる。
- **提案1からの変更：**
  - メタデータの独自の項目（`id`・`applies_to`・`updated`・`related`）をやめ、OKFの項目に置き換えた。
  - `status` の値を `active`/`superseded` から `draft`/`stable`/`deprecated` に変えた。
  - `generated`・`verified` を足した。
  - INDEX.md は OKF の `index.md` に置き換えた。

提示した表（提示したときの形のまま）：

| 項目 | 内容 |
|---|---|
| `type` | **唯一の必須項目**。種類は自由に決められる（例：Playbook、Reference） |
| `title` / `description` / `tags` | 推奨。descriptionは一文で書く |
| `status` | `draft` / `stable` / `deprecated`（省略するとstable扱い） |
| `stale_after` | 「この日時を過ぎたら古い情報」という期限 |
| `sources` | 情報の出どころ |
| `generated` | **誰が・いつ書いたか**（例：`by: claude/opus-5.5`） |
| `verified` | **誰が・いつ確認したか**（例：`by: human:satsuki`） |

### 判断2（human:satsuki・原文）
> OKFを土台にする

**AIの読み取り：**
- OKFをそのまま使うのではなく、土台にして、足りない部分は独自ルールで補う。
- （解釈）提案1の独自形式は、OKFで足りない部分を補うのに使う。

## 結果
- directionsと全プロジェクトの文書は、OKF v0.2を土台に書く。
- OKFで足りない部分は独自ルールで補う。
  - 必ず読むもの：AGENTS.md / CLAUDE.md
  - typeの種類：一覧を1ファイルにまとめ、追加・変更はユーザーの承認制
  - リンクの意味：本文で書く
- （解釈）OKFはv0.2でまだ若く、仕様が変わる可能性がある。中身はMarkdownとYAMLなので、変わっても移行は簡単。
