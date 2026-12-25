# Translation testing

This checklist applies to proposed dictionary changes for [Chashma](https://github.com/Khayom1/Chashma). It describes a proposed release gate, not a claim that automated validation is already implemented.

## 1. Validate dictionary data

- Check each of the six ordered language pairs between Tajik, Russian and English.
- Require non-empty source and target text, valid language identifiers, a stable entry identifier, and a meaning or context when a word is ambiguous.
- Normalize Unicode to NFC and trim surrounding whitespace before duplicate checks. Preserve meaningful Tajik letters such as ғ, ӣ, қ, ӯ, ҳ and ҷ; do not strip diacritics.
- Flag exact duplicates using the language pair, normalized source, normalized target and meaning identifier. Treat a word with distinct meanings as separate entries, not as a duplicate.
- Flag conflicting translations for bilingual review; automatic structure checks cannot establish semantic correctness.

## 2. Validate answer choices

The guidance on ambiguity builds on [Discussion #5](https://github.com/maximjohnsonov-del/Chashma-Community/discussions/5), including Khayom1's proposal to group valid translations by meaning and exclude valid synonyms from distractors.

- Add context wherever the displayed word has multiple meanings.
- Accept every valid answer for the intended meaning. If the current game supports only one correct option, show just one valid translation and exclude all other valid synonyms from distractors.
- Require unique displayed answer options after normalization. If there are too few genuinely incorrect distractors, skip the question rather than penalizing the player unfairly.
- Verify that a wrong choice for the intended context remains wrong, while a valid synonym is never presented as an incorrect choice.

## 3. Reproducible checks

| Case | Expected result |
| --- | --- |
| Identical entry repeated | Exact duplicate flagged |
| Same spelling, distinct documented senses | Both entries retained |
| Missing translation | Entry rejected |
| Canonically equivalent Unicode spellings | Equivalent for matching |
| Two valid synonyms in a single-choice question | Only one shown as a correct choice; neither used as a distractor |
| Ambiguous word without context | Flagged for review or omitted |
| Wrong translation reported by a player | Bilingual review and a regression case before closure |

## 4. Release checklist

- [ ] Run structural checks against the entire changed dictionary; block release for missing required fields, unresolved exact duplicates or invalid answer sets.
- [ ] Review changed or disputed meanings with a bilingual reviewer.
- [ ] Exercise all language directions and test the question timer and answer selection on mobile.
- [ ] Record device, browser and game version for reproducible UI problems.
- [ ] Verify fixes against the original report before closing it.

When reporting a failure, include the entry ID if available, original word, language direction, context, displayed answers, expected translation and version. Do not include personal information.
