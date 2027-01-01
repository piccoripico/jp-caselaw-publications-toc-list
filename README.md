# 判例解説刊行物目次リスト

日本語 | [English](README.en.md)

国立国会図書館サーチ（NDLサーチ）の書誌・雑誌記事索引データを整形・構造化し、裁判所ウェブサイトの「裁判例検索」（`hanrei_id`・詳細URL・全文PDF URL）及び公正取引委員会「審決等データベース」（`jftc_document_key`・詳細URL・PDF URL）との対応関係を付与したデータです。

判例評釈集および最高裁判所調査官による判例解説の掲載情報の検索や、裁判例・審決データベースとの連携に利用できます。各記事の本文（判例解説）は収録していません。

## 収録対象シリーズ

| シリーズ名（`series`） | 解説種別（`commentary_type`） | 掲載誌・刊行物 | 出版社 |
|---|---|---|---|
| `判例百選` | `判例評釈` | 別冊ジュリスト | 有斐閣 |
| `新・判例解説Watch` | `判例評釈` | 新・判例解説Watch（法学セミナー増刊） | 日本評論社 |
| `私法判例リマークス` | `判例評釈` | 私法判例リマークス（法律時報別冊） | 日本評論社 |
| `最高裁判所判例解説（法曹時報）` | `調査官解説` | 法曹時報 | 法曹会 |
| `最高裁時の判例（ジュリスト）` | `調査官解説` | ジュリスト | 有斐閣 |

収録対象の巻号は、各Releaseに記載しています。

## ダウンロード

[Releases](https://github.com/piccoripico/jp-caselaw-publications-toc-list/releases) から取得できます。

| ファイル | 内容 |
|---|---|
| `jp-caselaw-publications-toc-list.xlsx` | 閲覧・検索用の目次リスト（1シート・29列） |
| `jp-caselaw-publications-toc-list.json.gz` | 機械利用用の目次リスト |
| `manifest.json` | JSONの版番号・容量・SHA-256 |

## データの構成

NDLサーチから取得した5シリーズのデータに、次の加工・対応付けを行っています。

- 書誌・目次情報の整形及びシリーズ・解説種別の付与
- 裁判所、裁判年月日、法廷（最高裁）、裁判等種別などの項目への分離
- 複数裁判を扱う記事の行分割（`entry_no` に枝番 `①`〜`⑳` を付与）及び裁判等情報の由来区分（`case_info_source`）の付与
- 裁判所ウェブサイトの「裁判例検索」と対応付けた `hanrei_id`・詳細URL・全文PDF URLの付与
- 公正取引委員会「審決等データベース」と対応付けた `jftc_document_key`・詳細URL・PDF URLの付与

## 目次情報の出典

目次情報は国立国会図書館サーチ（NDLサーチ）の書誌データ（`R100000002`）及び雑誌記事索引データ（`R000000004`）に由来します。「NDL目次（原文）」には、NDLサーチから取得した目次の原文をそのまま収録しています。NDL原文からの補正・分割の別は「裁判等情報の由来区分」（`case_info_source`：`NDL原文`、`NDL原文補正`、`NDL原文分割`）で判別できます。

`hanrei_id` や `jftc_document_key` が空欄の場合は、各データベースとの対応付けがありません。1行につき1掲載裁判等・1 `hanrei_id`・1 `jftc_document_key` のフラット形式で収録しています。同一裁判が裁判所ウェブサイト上で複数区分に重複登録されている場合は、優先順位（最高裁→知財高裁→高裁集→下級裁速報→行政集→労働集→知財集）に従って1件に統一しています。1つの記事が複数の独立した審決・命令・裁判をまとめて扱う場合は、`jftc_document_key` ごとに別行に分割しています。

## 再生成

リポジトリに含まれる `inputs/ndl-*.rdf.gz`（5ファイル）と `inputs/supplement.json`（及び `inputs.lock.json`）のみから、オフラインで配布データを再生成できます。審決等データベースの対応付け情報も `inputs/supplement.json` に確定値として収録しているため、再生成時に別プロジェクト（`jftc-shinketsu-db` 等）のリリースファイルを別途取得する必要はありません。

データ仕様、生成・更新・検証方法は [SPEC.md](docs/SPEC.md) を参照してください。

## 出典・ライセンス

本データは、国立国会図書館サーチ（NDLサーチ）の書誌データ・雑誌記事索引データを加工し、裁判所ウェブサイト「裁判例検索」及び [piccoripico/jftc-shinketsu-db](https://github.com/piccoripico/jftc-shinketsu-db)（原データ：公正取引委員会「審決等データベース」）を参照して対応付けを行ったものです（各版の原データ取得日・参照版は Release に記載しています。本データは国立国会図書館又は公正取引委員会の作成物ではありません）。

| 対象 | 出典・参照元 | 利用条件 |
|---|---|---|
| 書誌・雑誌記事索引データ | [国立国会図書館サーチ（NDLサーチ）](https://ndlsearch.ndl.go.jp/) | [国立国会図書館ウェブサイトのコンテンツ利用規約](https://www.ndl.go.jp/sitepolicy/terms)（公共データ利用規約（第1.0版）準拠） |
| `hanrei_id`・詳細URL・全文PDF URLの対応付け | [裁判所ウェブサイト「裁判例検索」](https://www.courts.go.jp/hanrei/search2/index.html) を参照 | 本プロジェクトによる対応付け部分：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `jftc_document_key`・詳細URL・PDF URLの対応付け | [piccoripico/jftc-shinketsu-db](https://github.com/piccoripico/jftc-shinketsu-db) を参照（原データ：[公正取引委員会「審決等データベース」](https://snk.jftc.go.jp/)） | 参照した加工・補正部分：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)／原データ：[公正取引委員会ホームページご利用案内](https://www.jftc.go.jp/kiyaku/)（公共データ利用規約（第1.0版）準拠） |
| 本プロジェクトによる加工・対応付け部分 | 本プロジェクト | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| ソフトウェア | 本プロジェクト | [MIT License](LICENSE) |

## 利用上の注意

情報の正確性については、必要に応じて原典をご確認ください。
