# directions

全プロジェクト共通の作業ルール。AIは作業を始める前にこのファイルを読む。

## パスの読み方
- このファイルに出てくるパスは、directions のルートを起点にしている。
- directions の場所は、このファイルを読み込ませた全体の設定（`~/.claude/CLAUDE.md` など）に書いてある。

## 必ず読むもの
| いつ | 読むもの |
|---|---|
| 常に | [人間による確認のルール](/documents/verification.md)：どの文書が有効かの見分け方 |
| 常に | [目次](/index.md)：ほかのルールはここから探す |
| 常に | [workflow/](/workflow/) の全ファイル（[調べもののルール](/workflow/research.md) を除く） |
| 調べものをするとき | [調べもののルール](/workflow/research.md) |
| レビューをする・受けるとき | [review/](/review/) の全ファイル |
| 文書を書く・直すとき | [documents/](/documents/) の全ファイル |
| コミット・push・PRをするとき | [git/](/git/) の全ファイル |

## ルールの強さ
| 言葉 | 意味 |
|---|---|
| MUST / MUST NOT | 必ず守る。守れないときは作業を止めてユーザーに聞く |
| SHOULD / SHOULD NOT | 原則として守る。守らないときは理由をユーザーに伝える |
| MAY | してもよい |

## ルール同士がぶつかったとき
次の順に優先する。
1. 各プロジェクトのルール
2. directions のルール
3. AIの一般的な判断

## 有効なルール
`verified` に `human:` がない文書と、`status: deprecated` の文書は、守るべきルールとして扱わない。詳しくは [人間による確認のルール](/documents/verification.md) を読む。
