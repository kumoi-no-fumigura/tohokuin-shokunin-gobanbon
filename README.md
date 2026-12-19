# 東北院職人歌合（五番本）（とうほくいんしょくにんうたあわせ（ごばんぼん））

雲居の文庫（くもゐのふみぐら）の一作品です。著作権の保護期間が満了した写本から起こした本文を、誰でも読み・使い・直せるように置いています。

**サイトで読む：[東北院職人歌合（五番本）（雲居の文庫（くもゐのふみぐら））](https://informanellica.com/kumoi-no-fumigura/read.html?work=tnm-tohokuin-shokunin)**（訳との対訳、原本の画像の表示、修正案の送信ができます）

| | |
|---|---|
| 分類 | 歌合 |
| 分量 | 24段落・883字 |
| 状態 | 下校正済み |

## 底本

- [東北院職人歌合絵巻（東京国立博物館所蔵 A-1399、重要文化財、絵巻 1 巻）](https://colbase.nich.go.jp/collection_items/tnm/A-1399?locale=ja)（東京国立博物館）

東京国立博物館の公開画像です（画像の出典: 東京国立博物館）。

## 本文の作り方

東京国立博物館の公開画像を、国立国会図書館の NDL古典籍OCR-Lite でテキスト化し、プログラムで歌ごと（詞書・作者・左注を分けて）に段落に分けました。写本の崩し字の OCR なので、誤りが多く残っている可能性があります。

## ファイル

| パス | 中身 |
|---|---|
| `honbun/` | 本文。1 行が 1 首で、`段落ID<TAB>番号<TAB>詞書<TAB>作者<TAB>歌<TAB>左注` の形です。番号は、この作品の中での歌の通し番号（1 から。序などの歌でない段落は空）です。50段落ごとにファイルを分けています（1ファイル）。 |
| `yaku/` | 現代語訳。1 行が 1 段落（歌集は 1 首）で、`段落ID<TAB>訳<TAB>出典` の形です。出典の欄が空の訳は、このプロジェクトで作ったものです（AI を使っています）。本文と同じファイル分けです。 |
| `tnm-tohokuin-shokunin.json` | 本文・底本・作品の説明・作中歌のデータをまとめた JSON（訳は入れず、`yaku/` だけに置いています）。 |

段落ID（例: `tnm-tohokuin-shokunin-000001`）は、本文を直しても変わりません。

## 誤りを見つけたら

訳の誤りや、もっとよい訳は、[「訳の誤り」の Issue](https://github.com/kumoi-no-fumigura/tohokuin-shokunin-gobanbon/issues/new?template=yaku.yml) か、`yaku/` の該当行を直した Pull Request で知らせてください。


- **Issue で知らせる**：[「本文の誤り」の Issue を作る](https://github.com/kumoi-no-fumigura/tohokuin-shokunin-gobanbon/issues/new?template=teisei.yml)。段落ID・いまの本文・直した本文・根拠を書いてください。
- **直接直す**：`honbun/` の該当行を直して Pull Request を送ってください。段落IDと行の順番は変えないでください。

受け取った修正は、底本と照らして確かめてから取り込みます。

## ライセンス

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja)。自由に使えます。出典として「雲居の文庫（くもゐのふみぐら）」と、底本が東京国立博物館所蔵であることを書いてもらえると助かります。
