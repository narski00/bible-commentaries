# Bible commentaries

Freely licensed Bible commentaries, converted by verse for a Bible reading app. The files are under [Releases](../../releases).

| File | Work | Terms |
|---|---|---|
| `Kretzmann.zip` | Paul E. Kretzmann, *Popular Commentary of the Bible* (Concordia Publishing House, St. Louis, 1921–24), from the text of the [Kretzmann Project](https://kretzmannproject.org) | Public domain |
| `Jacobs.zip` | *The Lutheran Commentary* on the New Testament, edited by Henry Eyster Jacobs (12 volumes, Christian Literature Co., New York, 1895–98), from scans at the [Internet Archive](https://archive.org) | Public domain |
| `TyndaleNotes.zip` | *Tyndale Open Study Notes*, copyright © 2022 by Tyndale House Publishers | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `TyndaleDictionary.zip` | *Tyndale Open Bible Dictionary*, copyright © 2023 by Tyndale House Publishers | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `Fathers.zip` | Church fathers and some later writers: about 92,000 excerpts by verse, and 33 whole commentaries, with the translators' names, from the [Historical Christian Faith](https://github.com/HistoricalChristianFaith) project's Commentaries Database and Writings Database | Public domain, see below |
| `LatinDict.zip` | A Latin-English dictionary: Lewis and Short, *A Latin Dictionary* (1879), from the [Perseus Digital Library](http://www.perseus.tufts.edu); parsing of the word forms made with Morpheus (Perseus; Johan Winge's fork); short meanings from [Wiktionary](https://en.wiktionary.org) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `LSJ.zip` | Liddell, Scott and Jones, *A Greek-English Lexicon*, the words of the Greek Bible: Translators Formatted full LSJ Bible lexicon (TFLSJ) of [STEPBible](https://www.stepbible.org), Tyndale House Cambridge; only the layout was changed | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `FinAgricola.zip`, `FinAgricolaNyk.zip` | Two Bible texts: Mikael Agricola, *Se Wsi Testamentti* (1548) and the parts of the Old Testament he translated (1551–52), in his own spelling and in today's, from [finbible.net](https://finbible.net) | Public domain; the source says its texts may be freely copied |
| `FinBiblia1642.zip` | A Bible text: *Biblia, Se on: Coco Pyhä Ramattu Suomexi* (1642), the first whole Bible in Finnish, with the Apocrypha, from the [Corpus of Old Literary Finnish](https://kaino.kotus.fi/korpus/vks/meta/biblia/biblia_coll_rdf.xml) of the Institute for the Languages of Finland (Kotus) | Text: public domain; digital text: Kotus, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `FinBiblia.zip` | A Bible text: *Biblia* (1776), with the Apocrypha: the [CrossWire](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=FinBiblia) module by Tero Favorin, mended with the copy of [finbible.net](https://finbible.net) | Public domain |

Church fathers: old printed translations whose copyright has expired (mostly the Oxford Library of Fathers and the Ante-Nicene and Nicene and Post-Nicene Fathers), and translations by AI that the project has given to the public domain. The AI translations, about a third of the excerpts, are marked (`mt`). Excerpts whose source or rights were unclear were left out. If you hold rights to something here, please open an issue and it will be removed.

Adapted from Tyndale Open Bible Dictionary. The original work by Tyndale House Publishers is available for free at http://www.tyndaleopenresources.com. The converted file is under the same licence, CC BY-SA 4.0.

Adapted from Tyndale Open Study Notes. The original work by Tyndale House Publishers is available for free at http://www.tyndaleopenresources.com. The converted file is under the same licence, CC BY-SA 4.0.

## What was changed
- Only the form: the text is divided by verse and packed. The wording is that of the sources, apart from the scanning errors mended in Kretzmann.
- Kretzmann 1.1: about 4,700 scanning errors were corrected against several scans of the printed volumes and the King James text (wrong or broken words, capitals, numbers, missing words). Small slips certainly remain.
- Kretzmann 1.2: about 7,000 more corrections: spaces, punctuation and bold type, some words, headings and misplaced passages. About 50 names and words that differed from the King James text, most of them misprints of the book itself, now follow it.
- Kretzmann: footnotes stand at the end of their entry; verse marks damaged in scanning were mended. The topical articles are not included.
- Tyndale: verse numbers were moved in two places (3 John 15 to 14, Revelation 12:18 to 13:1). Pictures and maps are not included.
- Tyndale dictionary: the articles were linked to the verses they are about; pictures, maps, charts and lists of contents were left out.
- The Lutheran Commentary: made again from two to four scans of each volume, with the Greek and damaged places read from pictures of the pages. In samples there is about one small slip (punctuation, a letter, now and then a number in a reference) in 15 to 50 places. Some footnotes in Mark, the letters to Timothy and Titus, Philemon and Hebrews have lost their mark and stand at the end of the entry.
- Church fathers: excerpts were selected, some replaced by an older translation of the same passage, and titles shortened. The whole works were divided by verse; editors' footnotes and prefaces were left out. The divisions were made by a program and checked by samples, so some passages may stand at a neighbouring verse. Augustine on the Psalms is the shortened edition; Origen on Matthew and John are only in part.
- Church fathers 1.1: the translator and the year of the first edition were added, from the old volumes and the project's own notes; where they are not known, that is left open. 61 excerpts from a modern translation (Clement, Stromata, book 3) were removed.
- Latin dictionary: the entries of Lewis and Short are unchanged in wording; the inflected forms were linked to their lemmas and parsing, and the first Wiktionary meanings of each lemma shortened. It has its own layout (`Dictionary=la` in its .conf), read only by the app.
- Biblia 1642: the wording is that of the source, in the spelling of 1642 and with its own verse numbers. Prefaces, headings, marginal notes and the notes on where an epistle was written were left out, and the spaces before punctuation removed. Where the print joins verses, they are left joined. Which verse of other Bibles each belongs beside was worked out by a program.
- Biblia 1642 1.1: made anew from Kotus's corpus; about 35 verses that were joined in the earlier source and some 150 shifted numbers are now as in the print.
- Biblia 1776 (version 2.3; not a CrossWire release): CrossWire's 2.1 was compared with finbible.net's copy verse by verse. Ecclesiastes had the text of 1933/38 and Baruch 3 one verse in every place; 1 Samuel 24:1 was missing; some 45 verses had lost or doubled words. These were replaced. Verses that stood joined at the end of a chapter now have their own numbers, John 1 and 1 Kings 22 are no longer a row off, and chapter summaries, notes and stray signs inside verses were removed.
- Biblia 1642 1.2: the places of some verses of the Apocrypha beside other Bibles were corrected; the text is unchanged.
- Agricola: the wording is that of the source. Verses are numbered after the Finnish Bible of 1933/38, matched by a program, so a verse may here and there stand one off; headings, prefaces and reference marks were left out. Verses that the source joins stand together.

## Format
The Agricola files and `FinBiblia1642.zip` are ordinary Bible modules (`zText4`; `FinBiblia.zip` is one too, `zText`), with one line of their own in the .conf (`Numbering`), read only by the app. The rest of this section is about the others.

SWORD module layout (`zCom4`, zlib, a block per chapter, KJV verse numbers), with one difference: a verse can hold several notes. Each note is the character U+001E, a line of JSON (`v2`, `c2`: where the passage ends;
`a`: author; `y`: year; `src`: work), and HTML. A note that runs into a later chapter has a pointer `{"p":[chapter, verse, number]}` at verse 0 of that chapter. Other SWORD programs will show the JSON as text.
The dictionary is different (`Articles=1` in its .conf): `articles.json` holds `list`, the articles as [title, HTML], and `at`, the numbers of the articles for each verse.
`Fathers.zip` also holds the whole works: `works.json` lists them with the sections for each chapter ([first verse, last verse, section number]), with `tr`, a table of [translator, year, edition] to which `q` in a note or a work points; `works.dat` holds the sections as [heading, HTML], 20 at a time, zlib-compressed.
`index.json` lists the files.

Mistakes in the conversion can be reported under Issues.
