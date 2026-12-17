# kabyle-specs

Open, source-grounded technical and linguistic specifications for **Kabyle (Taqbaylit, `kab`)** NLP, orthography, speech, accessibility, and rule-based machine translation - plus shared standards for the wider **Amazigh** language family.

- **Website:** https://kabyle-specs.github.io/
- **Index:** [`manifest.json`](./manifest.json)
- **Maintainers:** Athmane MOKRAOUI and the **kab-l10n** community
- **Status:** Active drafts (`draft` / `analysis`)

---

## Guiding Principles

1. **No invented forms:** Every rule, paradigm, and exception must be backed by a verifiable linguistic source or attested corpus data.
2. **Canonical orthography:** Kabyle defaults to UTF-8 NFC Latin (`kab_Latn`, 33-letter inventory), rejecting non-canonical homoglyphs (`γ`, `ε`, `˚`/`°`).
3. **Family separation:** *Tamazight* is a language family, not a single translatable parent language. Each language (`kab`, `zgh`, `shi`, `shy`, `rif`, `tzm`, etc.) belongs in its own ISO 639-3 repository; `@variant` is reserved for intra-language variation.

---

## Specifications Index

### Orthography, Script & Input
| Specification | File | Updated |
| --- | --- | --- |
| Kabyle Latin Orthography & Character Normalization | [`kabyle-orthography-specs.md`](specs/kabyle-orthography-specs.md) | 2026-09-03 |
| Kabyle Collation Specification | [`kabyle-collation-spec.md`](specs/kabyle-collation-spec.md) | 2026-12-08 |
| Kabyle Keyboard Layout Specification | [`kabyle-keyboard-layout-spec.md`](specs/kabyle-keyboard-layout-spec.md) | 2026-07-29 |
| Kabyle Braille Transcription | [`kabyle-braille-spec.md`](specs/kabyle-braille-spec.md) | 2026-08-24 |
| Kabyle Spirantization and Status of Letter B vs V | [`kabyle-spirantization-specs.md`](specs/kabyle-spirantization-specs.md) | 2026-12-08 |

### Morphology, Syntax & Semantics
| Specification | File | Updated |
| --- | --- | --- |
| Kabyle Nominal State Opposition (*Addad Ilelli* vs *Addad Amaruz*) | [`kabyle-nominal-state-specs.md`](specs/kabyle-nominal-state-specs.md) | 2026-12-04 |
| Kabyle Pronouns and Clitics | [`kabyle-pronouns-clitics-specs.md`](specs/kabyle-pronouns-clitics-specs.md) | 2026-09-05 |
| Kabyle Verb Conjugator Specification | [`kabyle-conjugations-specs.md`](specs/kabyle-conjugations-specs.md) | 2026-08-11 |
| Kabyle Negation Specification | [`kabyle-negation-spec.md`](specs/kabyle-negation-spec.md) | 2026-08-29 |
| Kabyle Lemmatization Specification | [`kabyle-lemmatization-spec.md`](specs/kabyle-lemmatization-spec.md) | 2026-08-16 |
| Kabyle Morphological Tokenizer | [`kabyle-morphological-tokenizer-spec.md`](specs/kabyle-morphological-tokenizer-spec.md) | 2026-07-29 |
| Kabyle Color Terms | [`kabyle-color-specs.md`](specs/kabyle-color-specs.md) | 2026-08-15 |
| Expressing Time in Kabyle (Taqbaylit) | [`kabyle-time-specs.md`](specs/kabyle-time-specs.md) | 2026-08-20 |

### NLP, Machine Translation & Annotation
| Specification | File | Updated |
| --- | --- | --- |
| Kabyle Apertium Implementation Specification | [`kabyle-apertium-spec.md`](specs/kabyle-apertium-spec.md) | 2026-12-17 |
| Amazigh Family Apertium Tagset Standard (v1) | [`amazigh-tagset-v1.md`](specs/amazigh-tagset-v1.md) | 2026-12-17 |
| Kabyle Grammatical Error Correction (GEC) Specification | [`kabyle-gec-spec.md`](specs/kabyle-gec-spec.md) | 2026-09-12 |
| Kabyle Hunspell Dictionary Architecture | [`kabyle-hunspell-dictionary-spec.md`](specs/kabyle-hunspell-dictionary-spec.md) | 2026-08-02 |
| Kabyle Universal Dependencies (UD) | [`kabyle-ud-specification.md`](specs/kabyle-ud-specification.md) | 2026-12-08 |
| Dallet–Kabyle Canonical Lexicon Specification | [`dallet_lexicon_canonical_spec.md`](specs/dallet_lexicon_canonical_spec.md) | 2026-12-08 |

### Speech & Prosody
| Specification | File | Updated |
| --- | --- | --- |
| Kabyle Grapheme-to-Phoneme (`orthography2ipa`) | [`kabyle-g2p-specs.md`](specs/kabyle-g2p-specs.md) | 2026-12-09 |
| Taqbaylit-ToBI: Prosodic and Intonation Specification | [`taqbaylit-tobi.md`](specs/taqbaylit-tobi.md) | 2026-12-11 |

---

## Corpus Reports

| Report | File | Highlights | Updated |
| --- | --- | --- | --- |
| Rapport d'analyse du corpus Tatoeba Kabyle | [`report_tatoeba_kabyle.md`](reports/report_tatoeba_kabyle.md) | 789,712 sentences analyzed; 756,774 pure (95.8%); 85.1% Hunspell coverage | 2026-08-01 |

---

## Repository Structure

```text
.
├── manifest.json     # Machine-readable catalog of specs and reports
├── specs/            # Normative and draft specification documents
└── reports/          # Corpus analyses and validation reports
