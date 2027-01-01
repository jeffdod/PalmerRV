# PalmerRV
The Greek base text by Edwin Palmer, 1882, which lies behind the Revised Version New Testament of 1881, with notes showing deviations from Westcott-Hort.

The Greek text is from _Η ΚΑΙΝΗ ΔΙΑΘΗΚΗ: The Greek New Testament with the Readings Adopted by the Revisers of the Authorised Version and with References in the Margin to Parallel Passages of the Old and the New Testament_, Oxford at the Clarendon Press, 1882.

This work is licensed under the Creative Commons 1.0 Universal license (CC0 1.0). You may use it freely for commercial or non-commercial purposes without prior permission. Giving credit for the work is appreciated but optional.

## Main text features

* Accepts, breathing marks, and puncutation throughout, following Palmer's conventions.
* Attempted to follow Palmer's verse divisions, although this is not always clear in his printed edition, so this represents a best effort.

## Note features

* Notes show differences between the Palmer Greek base text and the Westcott-Hort _The New Testament in the Original Greek_ of 1881.
* Notes appear inside curly braces, intermixed with the Greek base text.
* Verse division differences from Westcott-Hort are not noted.
* For the sake of brevity, differences due to movable Nu, terminal Sigma, and minor orthographic variations are not shown.
* Words that are spelled differently, but have the same meaning (such as variation in the spelling of names) _are_ noted.

## Note format

Below you can see what a note typically looks like, embedded in a verse-per-line format verse, as shown for Matthew 1:1.

01:01 Βίβλος γενέσεως Ἰησοῦ Χριστοῦ, υἱοῦ {δαβιδ ¦ WH δαυειδ} Δαβίδ, υἱοῦ Ἁβραάμ.

Within the text of the verse, you will see the note surrounded by curly braces. A note appears _before_ the stretch of base text that it goes with. For example, in the note above, the Greek word Δαβίδ in the Palmer base text has a note that precedes it.

While the base text contains diacritics and punctuation, the note text removes these for the sake of clarity. Diacritics are only shown in rare cases in the note text if it's necessary to distinguish the word differences.

So in the example above, the note {δαβιδ ¦ WH δαυειδ} indicates that the word "δαβιδ" in the Palmer base text is replaced by the Westcott-Hort (WH) word "δαυειδ". The portion of the note that comes before the broken vertical bar "¦" symbol shows you what stretch of base text is affected by the variant, and of course the text that comes after the "¦" character shows the WH text that replaces it.

Here's another note example that demonstrates a type of shorthand notation in the notes:

05:09 μακάριοι οἱ εἰρηνοποιοί· ὅτι {αυτοι ¦ \[WH\]} αὐτοὶ υἱοὶ Θεοῦ κληθήσονται.

In this note, no text is listed for Westcott-Hort. Instead, the "WH" Westcott-Hort label appears with square brackets around it. This indicates that at this point, Westcott-Hort has the same text as Palmer, but places square brackets around it. Some notes will also show "\[\[WH\]\]" to show that Westcott-Hort places double square brackets around a stretch of text.

Finally, notice the "om." notation in this note:

05:31 ἐρρέθη δὲ {οτι ¦ WH om.} ὅτι Ὃς ἂν ἀπολύσῃ τὴν γυναῖκα αὐτοῦ, δότω αὐτῇ ἀποστάσιον·

In this case, the "om." notation indicates that Westcott-Hort _omits_ the given stretch of Palmer base text.

## Folders

* `Unicode/`: corrected text in Unicode (NFC), with no Strong's numbers, parsing codes or notes.
* `CCAT/`: corrected text in CCAT Beta Code, with Strong's numbers and parsing codes.
* `Variants/`: the same as `CCAT/`, plus the Westcott-Hort notes.

In `Variants/` a note has the form `{lemma | WH reading}` and appears before the base text it applies to. The Greek in notes is also in Beta Code. The `|` separator stands alone between spaces, unlike the Beta Code iota subscript, which is attached to its vowel. Words in notes have no Strong's numbers or parsing codes.

The sections above describe the files in the top-level directory, which do not yet include the corrections.
