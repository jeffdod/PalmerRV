# PalmerRV
The Greek base text by Edwin Palmer, 1882, which lies behind the Revised Version New Testament of 1881, with notes showing deviations from Westcott-Hort.

The Greek text is from _Η ΚΑΙΝΗ ΔΙΑΘΗΚΗ: The Greek New Testament with the Readings Adopted by the Revisers of the Authorised Version and with References in the Margin to Parallel Passages of the Old and the New Testament_, Oxford at the Clarendon Press, 1882.

This work is licensed under the Creative Commons 1.0 Universal license (CC0 1.0). You may use it freely for commercial or non-commercial purposes without prior permission. Giving credit for the work is appreciated but optional.

## Folders

* `Unicode/`: the text in Unicode (NFC), with no Strong's numbers, parsing codes or notes.
* `CCAT/`: the text in CCAT Beta Code, with Strong's numbers and parsing codes.
* `Variants/`: the same as `CCAT/`, plus the Westcott-Hort notes.

## Main text features

* Accents, breathing marks, and punctuation throughout, following Palmer's conventions.
* Attempted to follow Palmer's verse divisions, although this is not always clear in his printed edition, so this represents a best effort.

## Note features

* Notes, found in `Variants/`, show differences between the Palmer Greek base text and the Westcott-Hort _The New Testament in the Original Greek_ of 1881.
* Notes appear inside curly braces, intermixed with the Greek base text.
* Verse division differences from Westcott-Hort are not noted.
* For the sake of brevity, differences due to movable Nu, terminal Sigma, and minor orthographic variations are not shown.
* Words that are spelled differently, but have the same meaning (such as variation in the spelling of names) _are_ noted.

## Note format

A note has the form `{lemma | WH reading}` and appears _before_ the stretch of base text it applies to. The lemma is the base text affected, and what follows `|` is the Westcott-Hort (WH) text that replaces it. The Greek in notes is in Beta Code, usually without diacritics. The `|` separator stands alone between spaces, unlike the Beta Code iota subscript, which is attached to its vowel. Words in notes have no Strong's numbers or parsing codes.

The examples below are shown with the Strong's numbers and parsing codes left out. In Matthew 1:1, Westcott-Hort has DAUEID where Palmer has DABID:

```
01:01 *BI/BLOS GENE/SEWS *)IHSOU= *XRISTOU=, UI(OU= {DABID | WH DAUEID} *DABI/D, UI(OU= *(ABRAA/M.
```

A "WH" label in square brackets, with no text, means Westcott-Hort has the same text as Palmer but puts square brackets around it. "[[WH]]" means double square brackets:

```
05:09 MAKA/RIOI OI( EI)RHNOPOIOI/: O(/TI {AUTOI | [WH]} AU)TOI\ UI(OI\ *QEOU= KLHQH/SONTAI.
```

"om." means Westcott-Hort omits that stretch of the base text:

```
05:31 E)RRE/QH DE\ {OTI | WH om.} O(/TI *(\OS A)\N A)POLU/SH| TH\N GUNAI=KA AU)TOU=, DO/TW AU)TH=| A)POSTA/SION:
```

## Errata in the printed edition

These are places where Palmer's printed edition appears to be in error. The text files in this repository have the reading in the "Should read" column, including where the error is marked only "Possible". Page numbers are PDF page numbers.

| Reference | PDF page | Palmer prints | Should read | Status | Note |
|---|---|---|---|---|---|
| Matthew 16:1 | 49 | Σὰδδουκαῖοι | Σαδδουκαῖοι | Possible | Incorrect accent on the first syllable. |
| Mark 3:21 | 92 | παρ | παρ’ | Confirmed | Apostrophe missing after an elided word. |
| Mark 7:33 | 105 | ἥψατο. | ἥψατο | Confirmed | The period appearing after the word is in error. |
| Luke 6:6 | 150 | ᾖν | ἦν | Possible | Iota subscript where ἦν is expected. |
| Luke 16:12 | 185 | ὑμετέρον | ὑμέτερον | Confirmed | Accent on the wrong syllable. |
| Luke 23:18 | 206 | τούτον, | τοῦτον, | Confirmed | Acute where a circumflex is expected. |
| Acts 9:13 | 293 | πολλὼν | πολλῶν | Confirmed | Grave where a circumflex is expected. |
| Acts 24:14 | 336 | πατρῳῳ | πατρῴῳ | Possible | No accent visible on πατρῴῳ. |
| Acts 26:1 | 339 | Παύλον | Παῦλον | Confirmed | Acute where a circumflex is expected. |
| 1 Corinthians 7:24 | 385 | μένετω | μενέτω | Confirmed | Accent on the wrong syllable. |
| 2 Corinthians 2:1 | 405 | δε | δὲ | Possible | Grave accent missing. |
| 1 Thessalonians 1:9 | 454 | ζώντι | ζῶντι | Confirmed | Acute where a circumflex is expected. |
| 2 Peter 2:13 | 519 | ἀδικούμενοί | ἀδικούμενοι | Possible | Second accent with no enclitic following. |
| Revelation 11:9 | 551 | τεθῇναι | τεθῆναι | Confirmed | Appears to have an iota subscript under the η of τεθῆναι. |
