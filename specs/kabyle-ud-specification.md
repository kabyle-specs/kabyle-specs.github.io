# Kabyle Universal Dependencies — Specification v1.0

**Author:** Athmane Mokraoui (boffire)
**Date:** 8 December 2026 (original specification v0.7: 17 August 2026)

**Language:** Kabyle (Taqbaylit), ISO 639-3 `kab`, Latin script.
**Framework:** Universal Dependencies v2.
**Status:** DRAFT — normative sections are §§1–9. Annexes are informative.
**Scope:** tokenization, UPOS, morphological features, dependency relations, and conformance tests for Kabyle UD annotation.
**Precedence:** in case of conflict between this document and any earlier draft (v0.7–v0.9), this document prevails.

---

## 1. Conventions

### 1.1 Normative language

- **MUST** — required for conformance.
- **MUST NOT** — prohibited.
- **SHOULD** — recommended; deviation MUST be documented.
- **MAY** — permitted.

### 1.2 Notation

- Surface forms are in Latin-script Kabyle.
- `X → Y` means: surface `X` is annotated as `Y`.
- CoNLL-U examples use 1-based token indices. Columns are the standard 10 CoNLL-U columns.
- `MWT` = multiword token (surface token split into several syntactic words).

### 1.3 Out of scope

- Phonology, G2P, speech, dialect variation beyond Central Kabyle, and parser implementation are out of scope.
- This specification does not define a tokenizer implementation; it defines the annotation of tokenized output.

---

## 2. Tokenization

### 2.1 General rule

**MUST:** one whitespace-delimited surface token = one syntactic word, except where §2.2 explicitly requires an MWT or a split.

### 2.2 Splits and MWTs

| Surface | Annotation | Rule |
|---|---|---|
| Verb + subject affix | 1 word, `VERB` | Subject agreement is inflectional; it is never split. |
| Verb + object clitic(s) | Verb + one `PRON` per clitic | Clitics are syntactic words. |
| Verb + directional clitic (`d`, `n`) | Verb + `PART` | Directional clitics are split. |
| Noun + possessive clitic(s) | Noun + one `PRON` per clitic | Possessive clitics are split. |
| Preposition | 1 word, `ADP` | Prepositions are never split, including `deg`. |
| `ur ... ara` (negation) | `ur` + `ara`, two words | See §5.1. |
| `ara` (irrealis relativizer) | **1 word by default**, `SCONJ` | See §5.2. Variant MWT in §5.2.1. |
| `mačči` | 1 word, `PART` | See §5.3. |
| Copula `d` | 1 word, `AUX` | See §4.1. |

### 2.3 Lemmas

**MUST:** the lemma of a noun is its free-state (absolute) form.
**MUST:** the lemma of a verb is its citation stem without person/number/gender affixes.
**SHOULD:** clitic lemmas be the citation form of the clitic.

---

## 3. Part-of-speech tags (UPOS)

### 3.1 Inventory

| UPOS | Use |
|---|---|
| `VERB` | Lexical verbs, including participles (`VerbForm=Part`). |
| `AUX` | Copula `d` only. |
| `PART` | TAM particles (`ad`, and `ra` only in variant B, §5.2.1), directional clitics, `mačči`. |
| `NOUN` | Common nouns. |
| `PROPN` | Proper nouns. |
| `PRON` | Pronouns and pronominal clitics. |
| `DET` | Determiners. |
| `ADJ` | Adjectives. |
| `NUM` | Numerals. |
| `ADV` | Adverbs; `ur`; `ara` (negative). |
| `ADP` | Adpositions. |
| `CCONJ` | Coordinating conjunctions (`neɣ`, `maca`). |
| `SCONJ` | Subordinating conjunctions and relativizers (`mi`, `ma`, `i`, `a`, `ara` irrealis). |
| `INTJ` | Interjections. |
| `PUNCT` | Punctuation. |
| `X` | Unanalyzable tokens only. |

### 3.2 Closed-class decisions

- `ur` → `ADV` (§5.1).
- `ara` negative → `ADV` (§5.1).
- `ara` irrealis → `SCONJ` (§5.2).
- `mačči` → `PART` (§5.3).
- `d` copula → `AUX` (§4.1).
- `i` / `a` complementizer → `SCONJ` (§5.4).
- `i` dative → `ADP`.
- `ad` potential → `PART` (§5.5).

---

## 4. Copula and nonverbal predication

### 4.1 Copula `d`

**MUST:** `d` as ascriptive copula → `AUX`, `PartType=Cop`, relation `cop`.
**MUST:** the nonverbal predicate is the head of the clause, not `d`.

```conllu
# text = Bab n lbiru-nni d amẓallu.
1	Bab	bab	NOUN	_	Gender=Masc|Number=Sing|Case=Nom	0	root	_	_
2	n	an	ADP	_	_	3	case	_	_
3	lbiru	lbiru	NOUN	_	Gender=Masc|Number=Sing|Case=Dat	1	nmod	_	_
4	nni	nni	DET	_	PronType=Dem	3	det	_	_
5	d	d	AUX	_	PartType=Cop	6	cop	_	_
6	amẓallu	amẓallu	NOUN	_	Gender=Masc|Number=Sing|Case=Nom	0	conj	_	_
7	.	.	PUNCT	_	_	6	punct	_	_
```

**Note:** the `conj` relation in the example above is retained from earlier drafts and is under review; it MUST NOT be copied as a pattern for copular clauses without adjudication.

### 4.2 Nonverbal predicate types

- Nominal / adjectival predicate with `d`: head = noun or adjective, `d` = `cop`.
- Prepositional / adverbial / locative predicates: head = the prepositional or adverbial predicate; `d` is absent.
- Existential predication uses the verb `ili` or the negative existential `ulaš`, not `d`.

---

## 5. Negation, relativization, and complementation

### 5.1 Verbal negation: `ur ... ara`

**MUST:** `ur` → `ADV`, `Polarity=Neg`, `advmod`, head = verb.
**MUST:** `ara` (negative, co-occurring with `ur` in the same clause) → `ADV`, `Polarity=Neg`, `advmod`, head = verb.
**MUST NOT:** segment negative `ara` into `a` + `ra`.
**MUST NOT:** treat `ur ... ara` as a single discontinuous morpheme for annotation purposes. `ur` and `ara` are two syntactic words.

**Verb form under negation:** imperfective or negative perfective. The aorist is excluded from declarative negation, except in the negative optative (`awər` + aorist).

```conllu
# text = Ur yekcem ara w-qcic.
1	ur	ur	ADV	_	Polarity=Neg	2	advmod	_	_
2	yekcem	ekcem	VERB	_	Gender=Masc|Mood=Ind|Number=Sing|Person=3|Tense=Past|VerbForm=Fin	0	root	_	_
3	ara	ara	ADV	_	Polarity=Neg	2	advmod	_	_
4	w-qcic	qcic	NOUN	_	Gender=Masc|Number=Sing|Case=Nom	2	nsubj	_	_
5	.	.	PUNCT	_	_	2	punct	_	_
```

### 5.2 Irrealis relativizer: `ara`

**MUST:** `ara` without `ur` in the same clause, introducing an aorist subordinate / relative / cleft clause → `SCONJ`, relation `mark`, head = verb of the subordinate clause.
**MUST NOT:** tag irrealis `ara` as `PART`.
**MUST NOT:** tag irrealis `ara` with `Polarity=Neg`.
**MUST NOT:** put `Mood=Irr` on the verb for irrealis `ara`. The verb carries the aorist stem; the irrealis value is carried by the relativizer.

**Disambiguation rule (normative):**
1. If `ur` occurs in the same clause → `ara` is negative (§5.1).
2. Else, if `ara` introduces an aorist subordinate / relative clause → `ara` is irrealis (§5.2).
3. Else → flag for adjudication. Do not guess.

```conllu
# text = ašu ara n-əčč
# "nothing for us to eat"
1	ašu	ašu	PRON	_	PronType=Int	0	root	_	_
2	ara	ara	SCONJ	_	_	3	mark	_	_
3	n-əčč	əčč	VERB	_	Number=Plur|Person=1|VerbForm=Fin	1	acl:relcl	_	_
```

```conllu
# text = argaz ara yafgen
# "the man who will steal"
1	argaz	argaz	NOUN	_	Gender=Masc|Number=Sing|Case=Nom	0	root	_	_
2	ara	ara	SCONJ	_	_	3	mark	_	_
3	yafgen	afeg	VERB	_	Gender=Masc|Number=Sing|Person=3|VerbForm=Part	1	acl	_	_
```

#### 5.2.1 Variant B (MWT) — permitted, not default

**MAY:** a treebank MAY annotate irrealis `ara` as an MWT `a` + `ra`, where `a` = `SCONJ` + `mark` and `ra` = `PART` + `advmod`.
**MUST:** if Variant B is adopted, it MUST be adopted consistently for the whole treebank and declared in the treebank documentation.
**MUST NOT:** mix Variant A (§5.2) and Variant B in the same treebank without an explicit, documented conversion.

Variant B corresponds to the spelling `a ra` attested in cleft aorist constructions. It is a segmentation hypothesis, not the default.

### 5.3 Ascriptive negation: `mačči`

**MUST:** `mačči` → `PART`, `Polarity=Neg`, `advmod`, head = negated predicate.
**MUST:** `mačči` is distinct from `ur ... ara` and from `ulaš`.
**MUST NOT:** tag `mačči` as `CCONJ`.

**Construction:** `mačči` + `d` + nominal/adjectival predicate; `mačči` also occurs in negative clefts, corrections, and metalinguistic negation.

```conllu
# text = ma d aqdim nɣ mačči d aqdim
# "whether it be old or not"
1	ma	ma	SCONJ	_	_	3	mark	_	_
2	d	d	AUX	_	PartType=Cop	3	cop	_	_
3	aqdim	aqdim	ADJ	_	Gender=Masc|Number=Sing|Case=Nom	0	root	_	_
4	nɣ	nɣ	CCONJ	_	_	7	cc	_	_
5	mačči	mačči	PART	_	Polarity=Neg	7	advmod	_	_
6	d	d	AUX	_	PartType=Cop	7	cop	_	_
7	aqdim	aqdim	ADJ	_	Gender=Masc|Number=Sing|Case=Nom	3	conj	_	_
```

### 5.4 Complementizer / relativizer `i` / `a` / `a ra`

**MUST:** `i`, `a`, and `a ra` in cleft / relative constructions → `SCONJ`, relation `mark`, head = verb of the subordinate clause.

| Complementizer | Verb stem |
|---|---|
| `i` | Perfective |
| `a` | Imperfective |
| `a ra` | Aorist |

**MUST NOT:** confuse complementizer `i` / `a` with dative `i` (`ADP`), free-state prefix `a-`, vocative `a`, or presentative `a`.

```conllu
# text = D nekk a ra y-ldi-n tabburt
# "It is me who will open the door." — spelling "a ra" as in the source
1	D	d	AUX	_	PartType=Cop	2	cop	_	_
2	nekk	nekk	PRON	_	Number=Sing|Person=1|PronType=Prs	0	root	_	_
3	a	a	SCONJ	_	_	5	mark	_	_
4	ra	ra	PART	_	_	5	advmod	_	_
5	y-ldi-n	ldi	VERB	_	VerbForm=Part	2	acl:relcl	_	_
6	tabburt	tabburt	NOUN	_	Gender=Fem|Number=Sing|Case=Acc	5	obj	_	_
```

**Note:** this example preserves the source spelling `a ra`. Under default §5.2, a surface `ara` in the same construction is annotated as one `SCONJ` token; the `a` + `ra` split here is Variant B (§5.2.1).

### 5.5 Potential `ad`

**MUST:** `ad` (potential / future, main clause) → `PART`, `advmod`, head = verb.
**MUST NOT:** tag `ad` as `AUX`.
**MUST NOT:** confuse `ad` (main clause, potential) with `ra` (subordinate aorist, Variant B).

### 5.6 Existential negation: `ulaš`

**MUST:** `ulaš` → negative existential predicate. It is a single syntactic word.
**MUST NOT:** tag `ulaš` as `mačči` or as `ur ... ara`.

---

## 6. Arguments, clitics, and doubling

### 6.1 Subject

- Lexical postverbal subject → `nsubj`.
- Preverbal topicalized subject → `nsubj` (with `dislocated` only for a resumed dislocated NP, §6.4).
- Subject agreement affixes are inflection, never separate words (§2.2).

### 6.2 Objects

- Lexical direct object → `obj`.
- Lexical indirect object → `iobj`.
- Oblique / prepositional argument → `obl` + `case`.

### 6.3 Clitic doubling (normative)

**MUST:** if a lexical nominal and a co-referential object clitic both occur:
- lexical nominal → `obj` / `iobj`;
- clitic → `expl`, head = verb.

**MUST:** if only the clitic occurs (no lexical nominal), the clitic → `obj` / `iobj`, not `expl`.

```conllu
# text = Yefka-yas lqahwa i Xira.
1	Yefka	efk	VERB	_	Gender=Masc|Mood=Ind|Number=Sing|Person=3|Tense=Past|VerbForm=Fin	0	root	_	_
2	yas	yas	PRON	_	Gender=Fem|Number=Sing|Person=3|Poss=Yes|PronType=Prs	1	expl	_	_
3	lqahwa	lqahwa	NOUN	_	Gender=Fem|Number=Sing|Case=Acc	1	obj	_	_
4	i	i	ADP	_	_	5	case	_	_
5	Xira	Xira	PROPN	_	Gender=Fem|Number=Sing	1	iobj	_	_
6	.	.	PUNCT	_	_	1	punct	_	_
```

### 6.4 Dislocation

**MUST:** a resumed dislocated NP → `dislocated`, head = verb.

```conllu
# text = Netta, yekcem.
1	Netta	netta	PRON	_	Number=Sing|Person=3|PronType=Prs	2	dislocated	_	_
2	yekcem	ekcem	VERB	_	Gender=Masc|Mood=Ind|Number=Sing|Person=3|VerbForm=Fin	0	root	_	_
3	.	.	PUNCT	_	_	2	punct	_	_
```

### 6.5 Clitic climbing

Clitics attach to the highest available host among: verb (default), negator `ur`, potential preverb `ad`, cleft pronoun, relativizer.
This rule governs surface attachment; it does not change the dependency relation of the clitic.

---

## 7. Morphological features

### 7.1 General rules

- **MUST:** `Mood` applies only to finite verb forms (`VerbForm=Fin`).
- **MUST NOT:** put `Mood` on a participle (`VerbForm=Part`).
- **MUST NOT:** put `Mood=Irr` on a verb for irrealis `ara` (§5.2).

### 7.2 Verbs

| Feature | Values |
|---|---|
| `Tense` | `Past`, `Pres`, `Fut` |
| `Mood` | `Ind`, `Imp` (finite forms only) |
| `VerbForm` | `Fin`, `Part` |
| `Voice` | `Pass` |
| `Polarity` | `Neg` |
| `Person` | `1`, `2`, `3` |
| `Number` | `Sing`, `Plur` |
| `Gender` | `Masc`, `Fem` |
| `Aspect` | `Prog`, `Perf` — conventional, see §7.5 |

**Participle:** positive participle = `y-...-n` (default 3SG.M prefix + `-n`), invariable. Negative participle = `n-...` with `ur ... ara`.
**Open decision:** whether a participle carries default agreement features (`Person=3`, `Number=Sing`, `Gender=Masc`) or no agreement features. A treebank MUST choose one and document it. Do not mix.

### 7.3 Nouns

| Feature | Values |
|---|---|
| `Gender` | `Masc`, `Fem` |
| `Number` | `Sing`, `Plur` |
| `Case` | See §7.4 |
| `Definite` | `Def`, `Ind` |

### 7.4 Case / state

Kabyle nouns distinguish free state (absolute) and annexed state (construct). State is encoded in `Case`:

| Context | `Case` |
|---|---|
| Annexed state (construct) | `Nom` |
| Free state (absolute) | `Acc` |
| After dative preposition | `Dat` |

This mapping is a working convention of this specification. It MUST be applied consistently.

### 7.5 Conventional features

`Aspect` (`Prog`, `Perf`), causative / reciprocal voice, and the verb-stem extraction tables are **conventions for annotation tooling**, not UD universals. They MAY be used; they MUST NOT be presented as UD requirements.

### 7.6 Particles

- `ur`, `ara` (negative): `Polarity=Neg`.
- `mačči`: `Polarity=Neg`.
- `i` / `a` (relativizer): `PronType=Rel`.
- `d` (copula): `PartType=Cop` on `AUX`.

---

## 8. Dependency relations

### 8.1 Inventory

`acl`, `acl:relcl`, `advcl`, `advmod`, `amod`, `appos`, `case`, `cc`, `ccomp`, `compound`, `conj`, `cop`, `dep`, `det`, `discourse`, `dislocated`, `expl`, `iobj`, `mark`, `nmod`, `nsubj`, `nummod`, `obj`, `obl`, `obl:arg`, `parataxis`, `punct`, `root`, `vocative`, `xcomp`.

### 8.2 Head rules

- Copular clause: head = nonverbal predicate; `d` = `cop` (§4.1).
- Relative clause: head = antecedent; relative verb = `acl` / `acl:relcl`.
- Complement clause: `ccomp`.
- Adverbial clause: `advcl`.
- Negation: `advmod` (§5.1, §5.3).
- Complementizer / relativizer: `mark` (§5.2, §5.4).

### 8.3 Worked example: VSO transitive

```conllu
# text = Yefka w-qcic aɣrum i wemcic.
1	Yefka	efk	VERB	_	Gender=Masc|Mood=Ind|Number=Sing|Person=3|Tense=Past|VerbForm=Fin	0	root	_	_
2	w-qcic	qcic	NOUN	_	Gender=Masc|Number=Sing|Case=Nom	1	nsubj	_	_
3	aɣrum	aɣrum	NOUN	_	Gender=Masc|Number=Sing|Case=Acc	1	obj	_	_
4	i	i	ADP	_	_	5	case	_	_
5	wemcic	emcic	NOUN	_	Gender=Masc|Number=Sing|Case=Dat	1	iobj	_	_
6	.	.	PUNCT	_	_	1	punct	_	_
```

### 8.4 Worked example: restrictive relative, perfective

```conllu
# text = Taqcict-nni i y-ldi-n tawwurt tṛuḥ
# "The girl who opened the door has left."
1	Taqcict-nni	taqcict	NOUN	_	Gender=Fem|Number=Sing|Case=Nom	5	nsubj	_	_
2	i	i	SCONJ	_	_	3	mark	_	_
3	y-ldi-n	ldi	VERB	_	VerbForm=Part	1	acl:relcl	_	_
4	tawwurt	tawwurt	NOUN	_	Gender=Fem|Number=Sing|Case=Acc	3	obj	_	_
5	tṛuḥ	ṛuḥ	VERB	_	Gender=Fem|Mood=Ind|Number=Sing|Person=3|VerbForm=Fin	0	root	_	_
```

---

## 9. Conformance

### 9.1 Test suite

Every annotator MUST pass the following tests before annotating. Each test names the rule it checks.

| ID | Sentence | Rule checked |
|---|---|---|
| T01 | `Yekcem w-qcic.` | VSO, `nsubj` |
| T02 | `W-qcic yekcem.` | Preverbal subject |
| T03 | `Yefka-yas lqahwa i Xira.` | Doubling → `expl` (§6.3) |
| T04 | `D lweḥda.` | Copula → `AUX` + `cop` (§4.1) |
| T05 | `Ur yekcem ara w-qcic.` | Negation → `ADV` + `Polarity=Neg` (§5.1) |
| T06 | `win i d-yekksen.` | Relative, perfective `i` (§5.4) |
| T07 | `D nekk a y-leddi-n tabburt.` | Cleft, imperfective `a` (§5.4) |
| T08 | `deg inegmirs.` | Preposition = 1 token (§2.2) |
| T09 | `axxam n w-qcic.` | Possession / genitive |
| T10 | `lbiru-ines` | Possessive clitic split (§2.2) |
| T11 | Coordination with `neɣ` | `CCONJ` + `cc` + `conj` |
| T12 | `A nnbi !` | Vocative; do not confuse `a` homographs (§5.4) |
| T13 | `Netta, yekcem.` | Dislocation (§6.4) |
| T14 | Suppletive verb | Lemma rule (§2.3) |
| T15 | `Llan wussan.` | Stative verb |
| T16 | `Mačči d aqdim.` | Ascriptive negation (§5.3) |
| T17 | `Ḥaṭan a Amina.` | Presentative — **unspecified; flag, do not guess** |
| T18 | `Yettawi lqahwa i wemcic.` | Aspect convention (§7.5) |
| T19 | `Yettwaqqen w-qcic.` | Passive convention (§7.5) |
| T20 | `Yekcem ɣer wexxam.` | Annexed state (§7.4) |
| T21 | `Ssiweḍ lqahwa i wemcic.` | Integrated loanword |
| T22 | `Mi ara yili yisem d unti.` | Irrealis `ara` → `SCONJ`, no `Polarity=Neg` (§5.2) |
| T23 | `argaz ara yafgen` | Irrealis `ara` + participle → `acl`, no `Mood` (§5.2, §7.1) |
| T24 | `Ur yekcem ara.` vs `Mi ara yili...` | Minimal pair: negative vs irrealis `ara` (§5.1 vs §5.2) |
| T25 | `D nekk a ra y-ldi-n tabburt` | Cleft aorist, `a ra` (§5.4) |
| T26 | `ašu ara n-əčč` | Irrealis relativizer (§5.2) |
| T27 | `ma d aqdim nɣ mačči d aqdim` | Ascriptive negation in coordination (§5.3) |

### 9.2 Validation

**MUST:** every file pass the official UD validator (`validate.py`) before submission.
**MUST:** every file pass a check that no `ara` token carries both `Polarity=Neg` and `SCONJ`, and no participle carries `Mood`.
**SHOULD:** every file be adjudicated by a native speaker and a linguist.

### 9.3 Open decisions (normative status: unresolved)

The following MUST be resolved and documented before a treebank is submitted. They are not resolved by this specification.

1. **Variant A vs Variant B for irrealis `ara`** (§5.2.1). Default is A.
2. **Participle agreement features**: default 3SG.M vs no agreement features (§7.2).
3. **Presentatives** (`ḥa`, `aql`, `a` + suffix): UPOS and relation entirely unspecified (T17).
4. **Analysis of `mi ara yili X d Y`**: copular-verb analysis vs nominal-predicate analysis. The `ara` analysis is settled (§5.2); the clause head is not.
5. **`ad` UPOS**: `PART` is adopted here; confirm against UD validator expectations.
6. **Genitive paradigm**: align possessive segmentation with the long/short genitive paradigm before large-scale annotation.
7. **`a` homographs**: a disambiguation table for the five uses of `a` MUST be written before annotation.

---

## Annex A. Relation to UD_Kabyle-ADPT (informative)

UD_Kabyle-ADPT is the prior Kabyle treebank. Its verified split sizes are: train 1 085 sentences, test 845 sentences, total 1 930 sentences; test split 10 181 words, 8 563 whitespace tokens; 29.5 % of words sit inside a multiword token.

Divergences of this specification from ADPT as previously reported:

| Topic | ADPT (as reported) | This specification |
|---|---|---|
| Copula `d` | `PART` / `ADV` + `advmod` | `AUX` + `cop` |
| Clitic doubling | `obj` / `iobj` / `obl` for clitics | `expl` for redundant clitic |
| Relativizer `i` | `PRON` | `SCONJ` + `mark` |
| Prepositions | Split (`deg` → `ad` + `ag`) | Single `ADP` token |
| `mačči` | `CCONJ` | `PART` + `Polarity=Neg` + `advmod` |
| `ara` negative vs irrealis | Conflated | Distinguished (§5.1 vs §5.2) |

ADPT token-level contents were not re-audited line by line for this specification. Figures above are split sizes only.

## Annex B. Sources (informative)

**Read in full text for this specification:**
- Mettouchi, A. (2021). *Negation in Kabyle (Berber)*. JaLaLit 2, 30–79. DOI 10.6092/jalalit.v2i2.8059. Primary source for §§5.1–5.3, 5.6.
- Mettouchi, A. *Détermination verbale et négation en kabyle*. Presses Sorbonne Nouvelle (OpenEdition). Source for `ara` as `REL`, `M'ara` = `Quand-REL`, aorist as dependent form.
- Achab, K. (2020). *Anti-Agreement in Amazigh (Berber) as Genitive Constructions*. McGill WP 26.1. Source for §§5.4, 7.2 (participle), genitive paradigm.
- Fahloune, K. (2020). *On the status of subject and object markers in Kabyle*. McGill WP 26.1. Source for §6.3 (agreement vs clitic doubling).
- UD Guidelines: `cop`, `expl`, `Mood`.

**Existence / reference verified; content not read in full:**
- Mettouchi, A. (2001). *La grammaticalisation de ara en kabyle*. Travaux du CerLiCO 14, 215–235.
- Mettouchi, A. (2004, 2017a, 2017b). Cited by Mettouchi (2021).
- Baier (2020), Felice (2020), Ouhalla (2005), Chaker (1983), Naït-Zerrad (2001), Mammeri (1976).

**Author declarations (not independently verified):**
- Tokenizer spec v0.3, algorithmic conjugator, G2P, cleaned Tatoeba corpus.

## Annex C. Change log (informative)

| Version | Change |
|---|---|
| v0.7 | First verification pass; `Mood=Irr` proposed for irrealis `ara`. |
| v0.8 | `Mood=Irr` removed; irrealis `ara` = MWT `a` + `ra` proposed. |
| v0.9 | MWT retrograded to variant; default = 1 token `SCONJ`; ADPT splits recouped. |
| **v1.0** | **Rewrite as normative specification.** Journal / verification narrative moved to annexes. Normative rules, conformance tests, and open decisions separated. No change to the linguistic decisions of v0.9. |

---

**Citation:** Mokraoui, Athmane (boffire). 2026. *Kabyle Universal Dependencies — Specification v1.0.* 8 December 2026.

*End of specification.*
