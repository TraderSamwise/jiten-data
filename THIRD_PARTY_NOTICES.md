# Third-Party Notices

This repository — the committed CSV datasets **and** the pre-built dictionary databases
distributed as GitHub Release assets — is derived from the open Japanese-language data
sources below. Each retains its own license, and those licenses require the attribution
reproduced here. The combined datasets in this repository are released under
**CC BY-SA 4.0** (see [LICENSE](LICENSE)), consistent with the ShareAlike terms of the
upstream sources.

---

## Dictionary data — JMdict, JMnedict, KANJIDIC2, KRADFILE

© Electronic Dictionary Research and Development Group (EDRDG).

The Japanese–English dictionary (JMdict), proper-name dictionary (JMnedict), kanji
dictionary (KANJIDIC2), and radical decomposition data (KRADFILE) are the property of the
EDRDG and are used in conformance with the group's license. They are the basis of the
`dictionary*.db` release assets and of the JLPT and counter CSV datasets in this repo.

- License: **Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)**
- <https://www.edrdg.org/edrdg/licence.html>
- <https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project>

JSON conversion via **jmdict-simplified** (<https://github.com/scriptin/jmdict-simplified>),
which redistributes the EDRDG data under CC BY-SA.

## Kanji stroke order — KanjiVG

© Ulrich Apel and the KanjiVG project. Stroke data included in the stroke database.

- License: **Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)**
- <https://kanjivg.tagaini.net/> · <https://github.com/KanjiVG/kanjivg>

## English synonyms — WordNet

Keyword synonyms in the extended database are derived from Princeton University's **WordNet**.

> WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved.
>
> THIS SOFTWARE AND DATABASE IS PROVIDED "AS IS" AND PRINCETON UNIVERSITY MAKES NO
> REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED. By way of example, but not limitation,
> PRINCETON UNIVERSITY MAKES NO REPRESENTATIONS OR WARRANTIES OF MERCHANTABILITY OR FITNESS
> FOR ANY PARTICULAR PURPOSE OR THAT THE USE OF THE LICENSED SOFTWARE, DATABASE OR
> DOCUMENTATION WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER
> RIGHTS.

- <https://wordnet.princeton.edu/>

## Pitch-accent data — Kanjium

Pitch-accent information is derived from the **Kanjium** project by Toshiro Mifune (`mifunetoshiro`).

- <https://github.com/mifunetoshiro/kanjium>

## JLPT vocabulary classification

`jlpt-words.csv` and `jlpt-audit-*.csv` (see [jlpt-words-README.md](jlpt-words-README.md))
combine, under **CC BY-SA 4.0**:

- **Jonathan Waller's JLPT vocabulary lists**, via
  [`mjuhanne/yomichan-jlpt-vocab`](https://github.com/mjuhanne/yomichan-jlpt-vocab)
- **JPDB frequency data** via [`MarvNC/jpdb-freq-list`](https://github.com/MarvNC/jpdb-freq-list)
- JMdict frequency tags (EDRDG, above)

## Counter datasets

`counter-readings.csv` and `noun-counter-mappings.csv` are original derived works built from
JMdict entries (EDRDG, above) using phonological rules plus manual/LLM audit — see the
methodology in [README.md](README.md). Released under **CC BY-SA 4.0**.

## Pronunciation audio

Word-pronunciation audio in the audio database is **synthesized with Google Cloud
Text-to-Speech (WaveNet)**; it is not scraped from human-recording services. Use is subject
to the [Google Cloud Platform Terms of Service](https://cloud.google.com/terms).

## Acknowledgements

The kanji keyword and primitive-decomposition data included in the stroke database is
inspired by and credits James W. Heisig's *Remembering the Kanji* method.
