# Publishers and their cities: sources and licences

`publishers.list` (tab-separated text, compressed with brotli, after a header of 24 bytes) holds the cities that publishers print in their books, with the number of books and the first and last year, per publisher and per ISBN prefix; and institutions with their acronyms and websites. It holds no records of books.

| Source | Used for | Licence or terms |
|---|---|---|
| Library of Congress, [MDSConnect](https://www.loc.gov/cds/products/marcDist.php), books up to 2014 | printed places | free to use; the library asks to be named as the source |
| [National Library of Medicine](https://www.nlm.nih.gov/databases/download/catalog.html), catalogue file of 2027 | printed places | free to use, with this phrase: Courtesy of the U.S. National Library of Medicine. The library has not endorsed Paper Research. The data are a selection made on 28 December 2026 and may not be the most recent. |
| [German National Library](https://data.dnb.de/opendata/), all titles | printed places | `CC0-1.0` |
| [Open Library](https://openlibrary.org/developers/dumps), editions dump of 30 November 2026 | printed places | Open Library claims no rights of its own |
| [Research Organization Registry](https://ror.org), version 2.17 | names, acronyms, websites and offices of institutions | `CC0-1.0` |
| `crates/publisher-data/checked.tsv` | institutions that were checked one by one | each line names its source and the date |
| [International ISBN Agency](https://www.isbn-international.org), range message | how long the publisher part of an ISBN is | not included in the file |

`crates/publisher-data` makes the file; see its README.

# Cities: source and licence

`cities.list` (tab-separated text, compressed with brotli, after a header of 24 bytes) holds the cities of the world, the largest first. The columns are the English name, or the local one of a city that has none; the state, for the United States, Canada and Australia; the two-letter code of the country; the Dutch name, when it differs; ten times the logarithm of the population; and other names, separated by `|`.

The data come from [GeoNames](https://www.geonames.org) (`cities500`, `alternateNamesV2` and `allCountries`, downloaded on 28 December 2026), used under the [Creative Commons Attribution 4.0 Licence](https://creativecommons.org/licenses/by/4.0/) (`CC-BY-4.0`). Changes: parts of cities and places that no longer exist are left out; names are kept in 19 languages; of two places with the same name in one state or country only the largest is kept; and about 950 small places in which books were published are added from the full file.

`crates/publisher-data` makes the file; see its README.

# Reference styles of journals: source and licence

`styles.list` holds the names, ISSNs and parents of all styles, and `files.list` the 2,783 style files with rules. Both are tab-separated text or XML, compressed with brotli, after a header of 24 bytes.

They come from the [Citation Style Language styles repository](https://github.com/citation-style-language/styles) (commit `5e41a8260f1c71ab7362dbf31e070d1221e38304`, downloaded on 28 December 2026), the source of the Zotero Style Repository. The styles are licensed under the [Creative Commons Attribution-ShareAlike 3.0 Unported Licence](https://creativecommons.org/licenses/by-sa/3.0/) (`CC-BY-SA-3.0`). The authors of each style stand in its file. More about the project: https://citationstyles.org.

The files in the list are unchanged. When a researcher chooses a journal, Paper Research writes the style file of its parent into the project, with the title and the language of the journal and a remark that says so. That file is shared under the same licence.

A journal whose parent is one of the seven built-in styles gets our corrected version instead; see `assets/csl/NOTICE.md`.

`crates/publisher-data` makes both lists: `publisher-data styles <folder of the repository> assets/styles`.

