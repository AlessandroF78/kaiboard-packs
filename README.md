# kAIboard language data

Data files that the Android keyboard app **kAIboard** (package `com.alessandro.kaiboard`) downloads on demand.
The app takes them from the release
[`v1.1`](https://github.com/AlessandroF78/kaiboard-dictionaries/releases/tag/v1.1) of this repository.

## N-gram models (13 languages)

One file per language, used for word prediction:

| File | Language | Size (bytes) |
|---|---|---|
| `de.bin.gz` | German | 63847978 |
| `el.bin.gz` | Greek | 3883716 |
| `en.bin.gz` | English | 93695947 |
| `es.bin.gz` | Spanish | 36038498 |
| `fr.bin.gz` | French | 47224797 |
| `it.bin.gz` | Italian | 40938132 |
| `ka.bin.gz` | Georgian | 746787 |
| `nl.bin.gz` | Dutch | 15079846 |
| `pl.bin.gz` | Polish | 12378268 |
| `pt.bin.gz` | Portuguese | 37008739 |
| `ru.bin.gz` | Russian | 70104334 |
| `tr.bin.gz` | Turkish | 49856283 |
| `uk.bin.gz` | Ukrainian | 12113143 |

- Format: KenLM binary model (3-gram), compressed with gzip.
- Built by the developer of kAIboard with [KenLM](https://github.com/kpu/kenlm) from sentences of the
  [Tatoeba](https://tatoeba.org) corpus.
- Licence of the sentences: Creative Commons Attribution 2.0 France (CC BY 2.0 FR); part of them are CC0.

## Chinese Pinyin data

| File | Size (bytes) |
|---|---|
| `sc.dict.gz` | 4467329 |
| `zh_CN.lm.gz` | 20712707 |

They are the files `libime/data/sc.dict` and `libime/data/zh_CN.lm` of
https://github.com/fcitx5-android/prebuilt (commit `0bb1f2684837ec0b2e56514e3ec7e58270bcd900`), unchanged,
compressed with gzip. They are licensed under the GNU Lesser General Public License, version 2.1 or later, as
part of libime.

Their source form is attached to the same release:

- `dict-20260430.tar.zst` - dictionary text
- `lm_sc.arpa-20250113.tar.zst` - language model text
- `LGPL-2.1.txt` - the licence text
- `SHA256SUMS.txt` - checksums of the three files above

How the data files are built from the source form, and the source code of libime, are in
https://github.com/AlessandroF78/kaiboard-lgpl-sources (`zh-data/README.md`). On request to
**support@kaiboard.eu** the same material is sent, at no more than the cost of sending it; this offer is valid
for three years from the day you received the app.

## Spelling dictionaries

The Hunspell spelling dictionaries of the app are shipped inside the app. They are not distributed from this
repository. Their sources and licences are listed in the app, in the open-source licences screen of the
settings.

## Files in the repository itself

- `sc.dict.gz`, `zh_CN.lm.gz` - the same two files as in the release.
- `version.json` - an older list of dictionary packages. It is not read by the app (checked at app version
  code 140) and the download links in it are not valid.

## Trademark

"kAIboard" is a registered trademark of the developer. This repository gives no right to use it.

## Contact

Alessandro Faedda, Hamburg, Germany - support@kaiboard.eu - https://kaiboard.eu
