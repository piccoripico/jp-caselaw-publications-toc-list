# Table of Contents List of Japanese Case Commentary Publications

[日本語](README.md) | English

This dataset formats and structures bibliographic and periodical article index data from the National Diet Library Search (NDL Search), adding mappings to the case law search service (裁判例検索) on Japan's Courts website (`hanrei_id`, detail URL, full-text PDF URL) and to the Japan Fair Trade Commission (JFTC) Decisions Database (審決等データベース) (`jftc_document_key`, detail URL, PDF URL).

It can be used to search publication listings of case law commentary collections and Supreme Court Research Official (調査官) case commentaries, and to integrate them with case law and JFTC decision databases. It does not include the text of individual articles (case commentaries).

## Covered series

| Series (`series`) | Commentary type (`commentary_type`) | Source publication | Publisher |
|---|---|---|---|
| `判例百選` | `判例評釈` (Case commentary) | Bessatsu Jurist (別冊ジュリスト) | Yuhikaku |
| `新・判例解説Watch` | `判例評釈` (Case commentary) | Shin Hanrei Kaisetsu Watch (新・判例解説Watch) | Nippon Hyoronsha |
| `私法判例リマークス` | `判例評釈` (Case commentary) | Shiho Hanrei Remarks (私法判例リマークス) | Nippon Hyoronsha |
| `最高裁判所判例解説（法曹時報）` | `調査官解説` (Supreme Court Research Official commentary) | Hoso Jiho (法曹時報) | Hosokai |
| `最高裁時の判例（ジュリスト）` | `調査官解説` (Supreme Court Research Official commentary) | Jurist (ジュリスト) | Yuhikaku |

The issues covered are described in each Release.

## Download

The files are available from [Releases](https://github.com/piccoripico/jp-caselaw-publications-toc-list/releases).

| File | Contents |
|---|---|
| `jp-caselaw-publications-toc-list.xlsx` | Table of contents for browsing and searching (single sheet, 29 columns) |
| `jp-caselaw-publications-toc-list.json.gz` | Table of contents for machine use |
| `manifest.json` | JSON version numbers, size and SHA-256 |

## Data structure

The data obtained from NDL Search across the five series is processed and mapped as follows:

- Formatting bibliographic and table-of-contents information and assigning series and commentary type
- Separating information into fields such as court, decision date, Supreme Court bench and decision type
- Splitting multi-case articles (assigning circled branch numbers `①`–`⑳` in `entry_no`) and assigning source classification of case information (`case_info_source`)
- Assigning `hanrei_id`, detail URL and full-text PDF URL by matching entries with the case law search service on Japan's Courts website
- Assigning `jftc_document_key`, detail URL and PDF URL by matching entries with the JFTC Decisions Database

## Sources of table-of-contents information

Table-of-contents information originates from NDL-authored bibliographic records (`R100000002`) and periodical article index records (`R000000004`) in National Diet Library Search (NDL Search). The field "NDL table of contents (original text)" (NDL目次（原文）) contains the unmodified original text obtained from NDL Search. Whether case information comes verbatim from NDL Search or was corrected or split is indicated by `case_info_source` (`NDL原文`, `NDL原文補正` or `NDL原文分割`).

A blank `hanrei_id` or `jftc_document_key` means that there is no match with the respective database. Data is provided in a flat one-row-per-(listed decision, `hanrei_id`, `jftc_document_key`) format. When the exact same decision is registered across multiple sections on the Courts website, it is consolidated to a single record following priority order (Supreme Court -> IP High Court -> High Court -> Lower Courts -> Administrative -> Labor -> IP). When a single article covers multiple distinct JFTC decisions, orders or court rulings, separate rows are emitted per `jftc_document_key`.

## Regeneration

The distribution data can be regenerated offline solely from `inputs/ndl-*.rdf.gz` (five files), `inputs/supplement.json`, and `inputs.lock.json` included in the repository. Because verified JFTC Decisions Database mappings are recorded inside `inputs/supplement.json`, regenerating the distribution files does not require downloading release files from external projects (such as `jftc-shinketsu-db`).

See [SPEC.en.md](docs/SPEC.en.md) for the data specification and the generation, update and verification procedures.

## Sources and licenses

This dataset processes bibliographic and periodical article index data from National Diet Library Search (NDL Search) and adds mappings by referring to Japan's Courts website (Case Law Search) and [piccoripico/jftc-shinketsu-db](https://github.com/piccoripico/jftc-shinketsu-db) (underlying source: Japan Fair Trade Commission Decisions Database). The retrieval date of the source data and the referenced release version are recorded in each Release. This dataset is not an official publication of the National Diet Library or the Japan Fair Trade Commission.

| Material | Source / Reference | Terms of use |
|---|---|---|
| Bibliographic and periodical article index data | [National Diet Library Search (NDL Search)](https://ndlsearch.ndl.go.jp/) | [National Diet Library Website Terms of Use](https://www.ndl.go.jp/sitepolicy/terms) (based on Public Data License v1.0) |
| Matching of `hanrei_id`, detail URLs and full-text PDF URLs | Referred to [Japan's Courts website — Case Law Search](https://www.courts.go.jp/hanrei/search2/index.html) | Mapping by this project: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Matching of `jftc_document_key`, detail URLs and PDF URLs | Referred to [piccoripico/jftc-shinketsu-db](https://github.com/piccoripico/jftc-shinketsu-db) (underlying source: [JFTC Decisions Database](https://snk.jftc.go.jp/)) | Processed/corrected portion referred to: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); underlying source: [JFTC Website Usage Guide](https://www.jftc.go.jp/kiyaku/) (based on Public Data License v1.0) |
| Processing and mapping carried out by this project | This project | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Software | This project | [MIT License](LICENSE) |

## Notes on use

Consult the original sources as necessary to confirm the accuracy of the information.
