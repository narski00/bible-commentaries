# Bible commentaries

Freely licensed Bible commentaries, converted by verse for a Bible reading app. The files are under [Releases](../../releases).

| File | Work | Terms |
|---|---|---|
| `Kretzmann.zip` | Paul E. Kretzmann, *Popular Commentary of the Bible* (Concordia Publishing House, St. Louis, 1921–24), from the text of the [Kretzmann Project](https://kretzmannproject.org) | Public domain |
| `TyndaleNotes.zip` | *Tyndale Open Study Notes*, copyright © 2022 by Tyndale House Publishers | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `TyndaleDictionary.zip` | *Tyndale Open Bible Dictionary*, copyright © 2023 by Tyndale House Publishers | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

Adapted from Tyndale Open Bible Dictionary. The original work by Tyndale House Publishers is available for free at http://www.tyndaleopenresources.com. The converted file is under the same licence, CC BY-SA 4.0.

Adapted from Tyndale Open Study Notes. The original work by Tyndale House Publishers is available for free at http://www.tyndaleopenresources.com. The converted file is under the same licence, CC BY-SA 4.0.

## What was changed
- Only the form: the text is divided by verse and packed. The wording is that of the sources, apart from the scanning errors mended in Kretzmann.
- Kretzmann 1.1: about 4,700 scanning errors were corrected against several scans of the printed volumes and the King James text (wrong or broken words, capitals, numbers, missing words). Small slips certainly remain.
- Kretzmann 1.2: about 7,000 more corrections: spaces, punctuation and bold type, some words, headings and misplaced passages. About 50 names and words that differed from the King James text, most of them misprints of the book itself, now follow it.
- Kretzmann: footnotes stand at the end of their entry; verse marks damaged in scanning were mended. The topical articles are not included.
- Tyndale: verse numbers were moved in two places (3 John 15 to 14, Revelation 12:18 to 13:1). Pictures and maps are not included.
- Tyndale dictionary: the articles were linked to the verses they are about; pictures, maps, charts and lists of contents were left out.

## Format
SWORD module layout (`zCom4`, zlib, a block per chapter, KJV verse numbers), with one difference: a verse can hold several notes. Each note is the character U+001E, a line of JSON (`v2`, `c2`: where the passage ends;
`a`: author; `y`: year; `src`: work), and HTML. A note that runs into a later chapter has a pointer `{"p":[chapter, verse, number]}` at verse 0 of that chapter. Other SWORD programs will show the JSON as text.
The dictionary is different (`Articles=1` in its .conf): `articles.json` holds `list`, the articles as [title, HTML], and `at`, the numbers of the articles for each verse.
`index.json` lists the files.

Mistakes in the conversion can be reported under Issues.
