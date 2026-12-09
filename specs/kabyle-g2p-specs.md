# La phonologie du kabyle (Taqbaylit) en transcription phonétique internationale (API) : spécification orthography2ipa

**Auteurs** : Athmane Mokraoui (boffire), locuteur natif kabyle, mainteneur des ressources NLP kabyles ; structuration phonologique, recherche documentaire et vérification native.

**Date** : 9 décembre 2026

**Version** : 2026-12-09 — version corrigée après validation native Chemini (Aït Weghlis)

**Cible** : Linguistes computationnels, développeurs TTS/ASR, ingénieurs phonétiques, chercheurs en linguistique berbère.

**Variété de référence** : Chemini, Aït Weghlis. Les autres variétés sont signalées comme variantes, non comme norme.

---

## Résumé

Le kabyle (Taqbaylit, code ISO 639-3 `kab`) possède un système phonologique caractéristique du berbère nordique, dont la marque distinctive est la **spirantisation** et une riche allophonie vocalique conditionnée par l'environnement consonantique. Ce document expose la spécification complète du grapheme-to-phoneme (G2P) pour l'alphabet latin berbère standard (INALCO 1996), avec un inventaire graphémique de 33 lettres natives (plus `p` et `v`, réservées aux emprunts), des règles allophoniques détaillées, et des limites documentées pour les extensions futures.

**Corrections majeures de cette version (2026-12-09) :**
1. **Asymétrie /k/ vs /g/ après /r/** : /k/ spirantise ([ç]), /g/ ne spirantise pas ([g]).
2. **Glide épenthétique en Chemini = [j] partout**, quelle que soit la voyelle précédente. La règle « antérieure → [j], postérieure → [w] » est retirée pour la variété de référence.
3. **Distinction *kem* clitique [k] vs *kemm* autonome [ç]**.
4. **/n/ + glide : forme de référence sans assimilation** en Chemini (Aït Weghlis). Les formes assimilées [ww], [pp], [bbʷ], [ggʷ], [jj], [kk], [gg] sont des **variantes idiolectales / familiales**, non catégoriques par village.
5. **Correction bibliographique** : Bedar & Chergui (2024) = *Journal of African Languages and Literatures*, co-autrice Amel Chergui (pas *Glottometrics*, pas Hamza Chergui).

**Mots-clés** : kabyle, taqbaylit, phonologie, API, spirantisation, allophonie, G2P, orthography2ipa, TTS, ASR.

---

## 1. Introduction

Le kabyle est une langue chamito-sémitique (afro-asiatique) du groupe berbère, parlée par 5 à 7 millions de locuteurs en Algérie (Kossmann & Stroomer 1997, p. 461). Sa phonologie se distingue par :

1. **Une opposition tension/détension** (consonnes longues vs. consonnes brèves), notée par le redoublement de la lettre.
2. **La spirantisation** : les occlusives lâches /b d t k g ḍ/ deviennent des fricatives [β ð θ ç ʝ ðˤ] en position post-vocalique et initiale (sauf exceptions documentées).
3. **Un système vocalique à trois phonèmes** (/a i u/) avec réalisations allophoniques étendues.
4. **Des assimilations nasales** conditionnées par le point d'articulation du segment suivant (limitées à [ŋ] et [m] ; l'allophone palatal [ɲ] n'est pas attesté intra-morphémique en kabyle standard).

Ce document est la spécification de référence pour le module `orthography2ipa` du kabyle. Il décrit l'inventaire graphémique, les phonèmes sous-jacents, les allophones, et les règles contextuelles qui déterminent la surface phonétique.

**Principe de lecture :** quand une forme est donnée sans étiquette, c'est la forme de référence Chemini (Aït Weghlis). Les variantes sont explicitement étiquetées **[variante]**.

---

## 2. Sources primaires

### 2.1 Kossmann & Stroomer (1997) — Phonologie berbère
**Maarten G. Kossmann & Harry J. Stroomer**, *Berber Phonology*, in A. S. Kaye (ed.), *Phonologies of Asia and Africa*, vol. 1, Eisenbrauns, 1997, pp. 461-475.

Source primaire absolue. Décrit l'opposition tension/détension (p. 465) et la spirantisation générale (p. 466) : « Spirantization never affects tense consonants ».

**Caveat sourcing** : Kossmann & Stroomer ne consacrent pas de section spécifique au kabyle. Seuls le tashelhit (§23.6), le rifain (§23.7) et le touareg (§23.8) sont traités en détail. Les règles kabyles de ce document sont donc des extensions analogiques du rifain, corroborées par des sources kabyles spécifiques et par la vérification native.

### 2.2 Bedar, Quellec & Tifrit (2022) — Occlusivation post-sonorante
**Amazigh Bedar, Lucie Quellec & Ali Tifrit**, *Post-sonorant occlusivization in Kabyle*, 19th Meeting of the French Phonology Network (RFP 2022), Porto, 7-9 juin 2022.

Étude basée sur le kabyle de Chemini (sud-est de Béjaïa), avec données comparatives de Aït Mengellat, Boghni et Makouda. Confirme :
- L'occlusivation de /β/ après /n, m/ mais pas /r, l/.
- L'occlusivation de /θ, ð/ après /l, n, m/ mais pas /r/.
- L'occlusivation de /ç/ après /r, l, n, m/.
- L'occlusivation de /ʝ/ après /r, l, n/ mais pas /m/.
- La débuccalisation de /mʝ/ → [mh] devant /u/.

**Note v2026-12-09 :** le point « occlusivation de /ʝ/ après /r/ » est confirmé par la validation native Chemini : *argaz* [arɡaz], *targa* [tarɡa], *amergu* [amerɡu].

### 2.3 Bedar & Chergui (2024) — Assimilation nasale-glide [CORRIGÉ]
**Amazigh Bedar & Amel Chergui**, *An element-based analysis of nasal-glide assimilation in the Taqbaylit prepositional phrase*, *Journal of African Languages and Literatures* 5, 2024, pp. 1-23. DOI 10.6093/jalalit.vi5.10878.

**Correction par rapport aux versions antérieures :** ce n'est ni *Glottometrics 58*, ni « Hamza Chergui ». Voir Références.

Documente que la séquence /n/ + glide à travers une frontière de morphème (préposition *n* + nom à glide initial) peut aboutir à des segments assimilés [ww], [pp], [ppʷ], [bbʷ], [ggʷ] pour /nw/ et [jj], [kk], [gg] pour /nj/ selon les locuteurs / localités. **Ce n'est pas un simple allophone [ɲ]**.

**Statut dans cette spec (v2026-12-09) :** ces formes assimilées sont des **variantes**, non la norme Chemini (Aït Weghlis). La forme de référence Chemini est **sans assimilation** : [nw], [nj]. Voir §13.1.

### 2.4 Bedar, Quellec & Voeltzel (2021) — Glides épenthétiques
**Amazigh Bedar, Lucie Quellec & Laurence Voeltzel**, *Epenthetic glides in Taqbaylit*, *Journal of African Languages and Literatures* 2, 2021, pp. 1-29. DOI 10.6092/jalalit.v2i2.8019.

Source pour les glides épenthétiques à la frontière hôte + clitique / particule. **Correction v2026-12-09 :** pour la variété de référence Chemini, le glide épenthétique est **[j] par défaut**, quelle que soit la voyelle précédente. Voir §12.1 et §13.2.

### 2.5 Karaoui, Djeradi & Djeradi (2024) — Fricatives kabyles
**Fazia Karaoui, Amar Djeradi & Rachida Djeradi**, *Acoustic Characterization of the Noise Sources for the Kabyle Fricatives Consonants*, AIJR (ICAECE'2023 abstracts), DOI 10.21467/abstracts.163, pp. 123-125.

Confirme l'inventaire des fricatives kabyles : [s, f, ʃ, v, ʒ, z, ħ, h, ʕ, ç, ʝ].

### 2.6 Chaker (1996) — Standard orthographique
**Salem Chaker**, *Propositions pour la notation usuelle à base latine du berbère*, Centre de Recherche Berbère – INALCO, Paris, 1996.

Source primaire pour l'orthographe standard. Son tableau consonantique liste les paires occlusive/spirante (b/β, t/θ, d/ð, k/ç, g/ʝ) et prescrit le redoublement de lettre pour noter la tension.

### 2.7 Mammeri (1976) — Codification
**Mouloud Mammeri**, *Précis de grammaire berbère (kabyle)*, Paris, 1976 (rééd. Fichier TAL, 1983).

### 2.8 Wang (2020) — Syllabification
**Beini Wang**, *Syllabification and Schwa Epenthesis in Kabyle*, McGill Working Papers in Linguistics 26.1, 2020.

Démontre que tous les schwas kabyles sont épenthétiques (réparation de clusters mal formés) et que les géminées ne sont jamais brisées par épenthèse.

### 2.9 Vérification native (MOKRAOUI 2026, mise à jour déc. 2026)
Sessions de jugement de locuteur natif (Athmane Mokraoui), parler Chemini, Aït Weghlis.

Décisions clés validées déc. 2026 :
- **/g/ après /r/ = [g]** : *argaz* [arɡaz], *irgazen* [irɡazen], *targa* [tarɡa], *amergu* [amerɡu].
- **/k/ après /r/ = [ç]** : *taberkant* [θabərçant].
- **Glide épenthétique = [j]** : *aru-as* [arujas], *ur yaru ara* [ur jaru jara], *ur yeddi ara* [ur jeddi jara], *ur yuri ara* [ur juri jara]. La variante [wara] est d'autres parlers, pas Chemini.
- **Clitique *kem* [k] vs autonome *kemm* [ç]** : *Ansi-kem* [kem] ; *kemm* [çemː], *kemmi* [çemːi].
- **/n/ + glide sans assimilation (référence Chemini)** : *yiwen n wass* [yiwen nwass], *yiwen n yifer* [yiwen njifer], *n yeɣriben* [n jeɣriben].
- **/i/ + préfixe verbal → [g]** : *i ixedmen* [igxedmen], *imi icennu* [imi gcennu].
- **Assimilation /n/ + glide = variantes** : [ww], [pp], [bbʷ], [ggʷ], [jj], [kk], [gg] existent chez d'autres locuteurs ; variation idiolectale / familiale, non catégorique par village, non déterminée par l'éducation de façon binaire.

---

## 3. Inventaire graphémique

Le kabyle standard utilise l'alphabet latin berbère de 33 lettres (Chaker, INALCO 1996). Les lettres `p` et `v`, réservées aux emprunts, sont hors de ce décompte mais figurent dans les tableaux ci-dessous.

### 3.1 Voyelles et semi-voyelles

| Grapheme | Phonème | Exemple | Réalisation |
|----------|---------|---------|-------------|
| a | /a/ | *axam* | [ɑχːɑm] |
| e | /ə/ | *tameṭṭut* | [θamətˤːθ] |
| i | /i/ | *tifinaɣ* | [θifinɑʁ] |
| u | /u/ | *tawwurt* | [θawwurθ] |
| y | /j/ | *Ayyur* | [ɑjːur] |
| w | /w/ | *tawwurt* | [θawwurθ] |

### 3.2 Consonnes simples

| Grapheme | Phonème | Articulation | Notes |
|----------|---------|--------------|-------|
| b | /b/ | bilabiale occlusive | Spirantise en [β] |
| c | /ʃ/ | alvéolo-palatale fricative | |
| č | /t͡ʃ/ | alvéolo-palatale affriquée | |
| d | /d/ | dentale occlusive | Spirantise en [ð] |
| ḍ | /dˤ/ | dentale emphatique occlusive | Spirantise en [ðˤ] |
| f | /f/ | labio-dentale fricative | |
| g | /ɡ/ | vélaire occlusive | Spirantise en [ʝ], sauf après /r/ et autres blocages §4.1.1 |
| ǧ | /d͡ʒ/ | alvéolo-palatale affriquée | |
| ɣ | /ɣ/ | uvulaire fricative | Réalisée [ʁ] en kabyle |
| h | /h/ | glottale fricative | |
| ḥ | /ħ/ | pharyngale fricative | |
| j | /ʒ/ | postalvéolaire fricative | |
| k | /k/ | vélaire occlusive | Spirantise en [ç], y compris après /r/ |
| l | /l/ | alvéolaire latérale | |
| m | /m/ | bilabiale nasale | |
| n | /n/ | alvéolaire nasale | S'assimile en [ŋ, m] ; sans assimilation devant glide en Chemini |
| p | /p/ | bilabiale occlusive | Uniquement emprunts |
| q | /q/ | uvulaire occlusive | |
| r | /r/ | alvéolaire vibrante | |
| ṛ | /rˤ/ | alvéolaire vibrante emphatique | |
| s | /s/ | alvéolaire fricative | |
| ṣ | /sˤ/ | alvéolaire fricative emphatique | |
| t | /t/ | dentale occlusive | Spirantise en [θ] |
| ṭ | /tˤ/ | dentale occlusive emphatique | Non spirantisée |
| v | /v/ | labio-dentale fricative | Uniquement emprunts |
| x | /χ/ | uvulaire fricative sourde | |
| z | /z/ | alvéolaire fricative | |
| ẓ | /zˤ/ | alvéolaire fricative emphatique | |
| ɛ | /ʕ/ | pharyngale fricative sonore | |

### 3.3 Consonnes géminées (tension)

| Grapheme | Phonème | Réalisation | Principe |
|----------|---------|-------------|----------|
| bb | /bː/ | [bː] | **Jamais spirantisée** |
| dd | /dː/ | [dː] | **Jamais spirantisée** |
| tt | /tː/ | [tː] | **Jamais spirantisée** |
| kk | /kː/ | [kː] | **Jamais spirantisée** |
| gg | /ɡː/ | [ɡː] | **Jamais spirantisée** |
| ḍḍ | /dˤː/ | [dˤː] | **Jamais spirantisée** |
| ṭṭ | /tˤː/ | [tˤː] | **Jamais spirantisée** |
| ff | /fː/ | [fː] | |
| ll | /lː/ | [lː] | |
| mm | /mː/ | [mː] | |
| nn | /nː/ | [nː] | |
| rr | /rː/ | [rː] | |
| ṛṛ | /rˤː/ | [rˤː] | |
| ss | /sː/ | [sː] | |
| ṣṣ | /sˤː/ | [sˤː] | |
| zz | /zː/ | [zː] | |
| ẓẓ | /zˤː/ | [zˤː] | |
| cc | /ʃː/ | [ʃː] | |
| čč | /t͡ʃː/ | [t͡ʃː] | |
| ǧǧ | /d͡ʒː/ | [d͡ʒː] | |
| ɣɣ | /ɣː/ | [ʁː] | Réalisée [ʁː] |
| ḥḥ | /ħː/ | [ħː] | |
| qq | /qː/ | [qː] | |
| ɛɛ | /ʕː/ | [ʕː] | |
| xx | /χː/ | [χː] | |
| ww | /wː/ | [wː] | |
| yy | /jː/ | [jː] | |
| pp | /pː/ | [pː] | Emprunts |
| jj | /ʒː/ | [ʒː] | |
| hh | /hː/ | [hː] | |

---

## 4. Les allophones et les règles contextuelles

### 4.1 La spirantisation (trait signature)

La spirantisation est le processus par lequel les occlusives **lâches** (non-géminées) deviennent des fricatives. Les occlusives **tendues** (géminées) résistent systématiquement — **sans exception**.

| Phonème | Allophone | Contexte | Exemple |
|---------|-----------|----------|---------|
| /b/ | [β] | Post-vocalique, initiale | *abrid* [æβrið] |
| /d/ | [ð] | Post-vocalique, intervocalique | *adrar* [aðrar] |
| /t/ | [θ] | Post-vocalique, initiale | *tafat* [θafaθ] |
| /k/ | [ç] | Post-vocalique, initiale, post-/r/ | *kra* [çræ], *taberkant* [θabərçant] |
| /ɡ/ | [ʝ] | Post-vocalique, initiale, post-/m/ — **mais pas post-/r/** | *igenni* [iʝənni], *tamga* [θamʝa] |
| /dˤ/ | [ðˤ] | Post-vocalique, initiale | |

#### 4.1.1 Blocages de la spirantisation [CORRIGÉ v2026-12-09]

| Règle | Phonème | Contexte bloqué | Exemple |
|-------|---------|-----------------|---------|
| KAB_BLOCK_SPIRANT_B_AFTER_M | /b/ | Après /m/ | *zembil* [zəmbil] |
| KAB_BLOCK_SPIRANT_D_AFTER_N | /d/ | Après /n/ | *anda* [anda] |
| KAB_BLOCK_SPIRANT_T_AFTER_N | /t/ | Après /n/ | *anta* [anta] |
| KAB_BLOCK_SPIRANT_T_AFTER_L_FINAL | /t/ | Finale après /l/ | *tamellalt* [θaməllalt] |
| KAB_BLOCK_SPIRANT_DH_EMPH_AFTER_N | /dˤ/ | Après /n/ | |
| KAB_BLOCK_SPIRANT_D_AFTER_L | /d/ | Après /l/ | *Ldi* [ldi] |
| KAB_BLOCK_SPIRANT_T_AFTER_M | /t/ | Après /m/ | *tasemmumt* [tasemmumt] |
| KAB_BLOCK_SPIRANT_D_AFTER_M | /d/ | Après /m/ | *tamda* [θamda] |
| KAB_BLOCK_SPIRANT_D_WORD_INITIAL | /d/ | Initiale absolue | *d-ittun* [dittun] |
| KAB_BLOCK_SPIRANT_K_AFTER_CONSONANT | /k/ | Après toute consonne **sauf** /r, rˤ/ | *taberkant* [ç] mais *ankal* [ankal] |
| KAB_BLOCK_SPIRANT_G_AFTER_CONSONANT | /ɡ/ | Après toute consonne **sauf** /m/ | *argaz* [arɡaz], *targa* [tarɡa] mais *tamga* [θamʝa] |
| KAB_BLOCK_SPIRANT_G_AFTER_R | /ɡ/ | Après /r, rˤ/ | *argaz* [arɡaz], *amergu* [amerɡu] |

**Correction v2026-12-09 :** l'ancienne formulation « /g/ après consonne sauf /m, r, rˤ/ » est fausse. La formulation correcte est : /g/ spirantise après /m/, mais **pas** après /r/. /k/, au contraire, spirantise après /r/.

**Note sur /k/ et /ɡ/ après /r/** : Bedar et al. (2022) documentent l'occlusivation de /ʝ/ après /r/. La vérification native Chemini (Aït Weghlis) confirme : *taberkant* → [ç], *argaz* → [ɡ].

#### 4.1.2 Exceptions lexicales et morphologiques pour /k/

| Forme | Prononciation | Type d'exception | Contexte |
|-------|---------------|------------------|----------|
| *kem* | [kem] | Pronom clitique | Standalone (objet, f.sg) — clitique |
| *kent* | [kent] | Pronom clitique | Standalone (objet, f.pl) — clitique |
| *k-* + voyelle | [k-] | Préfixe clitique | Pronom objet préverbal (ex. *k-ufiɣ*, *k-walaɣ*) |
| *kullec* | [kulːəʃ] | Emprunt lexical | Arabe *kull* — conserve [k] |

**Distinction décisive (v2026-12-09) :**
| Forme | Prononciation | Statut |
|---|---|---|
| *kem* (clitique) | [kem] | [k] conservé |
| *kemm* (pronom autonome) | [çemː] | [ç] — spirantise normalement |
| *kemmi* (pronom autonome) | [çemːi] | [ç] — spirantise normalement |

**Tout autre /k/ initiaux, médians ou post-vocaliques spirantise en [ç]** : *kra* [çræ], *kečč* [çət͡ʃː], *kcem* [çcem], *kteb* [çteb], *aksum* [açum]. Le pronom suffixe *-k* (m.sg) spirantise également : *a-k* [aç], *iyi-k* [ijiç].

### 4.1.3 Clitiques suffixes pronominaux — frontière orthographique vs phonologique

En orthographe INALCO, les pronoms objets et possessifs sont attachés au mot hôte par un tiret (ex. *fell-i*, *Nniɣ-ak*, *tessawleḍ-as*). Ce tiret est **un marqueur morphologique, pas une frontière phonologique**. Le clitique suffixe forme une unité phonologique avec le mot hôte.

**Conséquence pour le G2P** : Un tokenizer qui segmente sur le tiret produit deux unités prosodiques indépendantes (*fəlː* + *i* au lieu de *fəlli*), ce qui est phonologiquement incorrect. Ces formes nécessitent une **pré-tokenisation morphologique** avant l'application des règles G2P.

**Inventaire des suffixes clitiques attestés** (fréquences du corpus Tatoeba kabyle) :

| Suffixe | Fréquence | Fonction | Exemple |
|---------|-----------|----------|---------|
| *-nni* | ~71k | Défini éloigné | *adlis-nni* |
| *-d* | ~32k | Ventive | *yusa-d* |
| *-is* | ~21k | Possessif 3sg m | *aɣrum-is* |
| *-a* | ~18k | Déictique proche | *iseggasen-a* |
| *-s* | ~16k | Objet 3sg m/f | *ɣur-s* |
| *-as* | ~13k | Objet datif 3sg | *Tessawleḍ-as* |
| *-iw* | ~12k | Possessif 1sg | *tmeṭṭut-iw* |
| *-ik* | ~9k | Possessif 2sg m | *wemddakel-ik* |
| *-k* | ~8k | Objet 2sg m | *tikti-k* |
| *-iyi* | ~7k | Objet 1sg | *ssuref-iyi* |
| *-i* | ~7k | Objet 1sg (post-voyelle) | *fell-i* |
| *-t* | ~7k | Objet 3sg f | *yeǧǧa-t* |
| *-tt* | ~4k | Objet 3sg f renforcé | *neǧǧa-tt* |
| *-nneɣ* | ~5k | Possessif 1pl | *tmurt-nneɣ* |
| *-aɣ* | ~3k | Objet 1pl | *Tesselmad-aɣ* |
| *-agi* | ~3k | Déictique renforcé | *axxam-agi* |
| *-ak* | ~3k | Objet 2sg m (post-voyelle) | *Nniɣ-ak* |
| *-am* | ~2k | Objet 2sg f (post-voyelle) | *fell-am* |
| *-asen* | ~4k | Objet datif 3pl m | *gar-asen* |
| *-kent* | ~2k | Objet 2pl f | *deg-kent* |
| *-awen* | ~1k | Objet datif 2pl m | *fell-awen* |
| *-kem* | ~1k | Objet 2sg f | *Ansi-kem* |
| *-ken* | ~1k | Objet 2pl m | *Aqli-ken* |

**Règle générale** : Le tiret est transparent phonologiquement. Les règles de spirantisation, d'assimilation et de gémination s'appliquent à l'ensemble *mot+clitique* comme s'il s'agissait d'une seule unité lexicale.

### 4.2 Allophonie vocalique

#### 4.2.1 Retraction de /a/

| Règle | Contexte | Réalisation | Exemple |
|-------|----------|-------------|---------|
| KAB_A_BACKING | Avant emphatique/uvulaire | [ɑ] | *axxam* [ɑχːɑm] |
| KAB_A_BACKING_PRECEDING | Après emphatique/uvulaire | [ɑ] | |
| KAB_A_DEFAULT | Défaut | [æ] | *amcic* [æmçiç] |

#### 4.2.2 Fermeture en syllabe fermée

| Règle | Voyelle | Réalisation | Contexte |
|-------|---------|-------------|----------|
| KAB_I_CLOSED | /i/ | [ɪ] | Avant cluster consonantique |
| KAB_U_CLOSED | /u/ | [ʊ] | Avant cluster consonantique |

### 4.3 Assimilations nasales

L'assimilation nasale en kabyle standard est **limitée aux contextes vélaire et labial**. L'allophone palatal [ɲ] n'est **pas attesté** en position intra-morphémique (voir §8.12).

| Règle | Phonème | Réalisation | Contexte | Exemple |
|-------|---------|-------------|----------|---------|
| KAB_N_VELAR_ASSIM | /n/ | [ŋ] | Avant dorsale (k, g, q, χ, ɣ) | *ankal* [aŋkal] |
| KAB_N_LABIAL_ASSIM | /n/ | [m] | Avant labiale (b, p, f, m) | *anba* [amba] |

**Pas d'assimilation devant glide en Chemini (référence)** : *yiwen n wass* [yiwen nwass], *yiwen n yifer* [yiwen njifer]. Voir §13.1 pour les variantes assimilées.

### 4.4 Réalisation de /ɣ/

| Règle | Phonème | Réalisation | Contexte | Exemple |
|-------|---------|-------------|----------|---------|
| KAB_GH_UVULAR_REALIZATION | /ɣ/ | [ʁ] | Toutes positions | *tifinaɣ* [θifinɑʁ] |
| KAB_GH_GEM_UVULAR_REALIZATION | /ɣː/ | [ʁː] | Toutes positions | |

---

## 5. Tableau récapitulatif des règles pour les moteurs G2P

| ID de règle | Type | Phonèmes cibles | Surface | Condition | Priorité |
|-------------|------|-----------------|---------|-----------|----------|
| KAB_BLOCK_SPIRANT_B_AFTER_M | Blocage | /b/ | [b] | Précédé par /m/ | Haute |
| KAB_BLOCK_SPIRANT_D_AFTER_N | Blocage | /d/ | [d] | Précédé par /n/ | Haute |
| KAB_BLOCK_SPIRANT_T_AFTER_N | Blocage | /t/ | [t] | Précédé par /n/ | Haute |
| KAB_BLOCK_SPIRANT_T_AFTER_L_FINAL | Blocage | /t/ | [t] | Finale, précédé par /l/ | Haute |
| KAB_BLOCK_SPIRANT_DH_EMPH_AFTER_N | Blocage | /dˤ/ | [dˤ] | Précédé par /n/ | Haute |
| KAB_BLOCK_SPIRANT_D_AFTER_L | Blocage | /d/ | [d] | Précédé par /l/ | Haute |
| KAB_BLOCK_SPIRANT_T_AFTER_M | Blocage | /t/ | [t] | Précédé par /m/ | Haute |
| KAB_BLOCK_SPIRANT_D_AFTER_M | Blocage | /d/ | [d] | Précédé par /m/ | Haute |
| KAB_BLOCK_SPIRANT_D_WORD_INITIAL | Blocage | /d/ | [d] | Initiale absolue | Haute |
| KAB_BLOCK_SPIRANT_K_AFTER_CONSONANT | Blocage | /k/ | [k] | Précédé par consonne (sauf /r, rˤ/) | Haute |
| KAB_BLOCK_SPIRANT_G_AFTER_CONSONANT | Blocage | /ɡ/ | [ɡ] | Précédé par consonne (sauf /m/) — **inclut /r, rˤ/** | Haute |
| KAB_BLOCK_SPIRANT_G_AFTER_R | Blocage | /ɡ/ | [ɡ] | Précédé par /r, rˤ/ | Haute |
| KAB_BLOCK_SPIRANT_K_CLITIC | Blocage (non modélisé) | /k/ | [k] | Formes clitiques *kem, kent, k-* + voyelle — à gérer via liste d'exceptions. *kemm* / *kemmi* autonomes ne sont pas concernés : ils spirantisent. *kullec* seul est couvert via `KAB_BLOCK_SPIRANT_K_BEFORE_U`. | Haute (prévue) |
| KAB_SPIRANT_K | Spirantisation | /k/ | [ç] | Post-vocalique, initiale (sauf clitiques), post-/r/ | Basse |
| KAB_SPIRANT_B | Spirantisation | /b/ | [β] | Post-vocalique, initiale | Basse |
| KAB_SPIRANT_D | Spirantisation | /d/ | [ð] | Post-vocalique, intervocalique | Basse |
| KAB_SPIRANT_T | Spirantisation | /t/ | [θ] | Post-vocalique, initiale | Basse |
| KAB_SPIRANT_G | Spirantisation | /ɡ/ | [ʝ] | Post-vocalique, initiale, post-/m/ — **pas post-/r/** | Basse |
| KAB_SPIRANT_DH_EMPH | Spirantisation | /dˤ/ | [ðˤ] | Post-vocalique, initiale | Basse |
| KAB_GH_UVULAR_REALIZATION | Allophonie | /ɣ/ | [ʁ] | Toutes positions | Basse |
| KAB_GH_GEM_UVULAR_REALIZATION | Allophonie | /ɣː/ | [ʁː] | Toutes positions | Basse |
| KAB_A_BACKING | Allophonie | /a/ | [ɑ] | Avant emphatique/uvulaire | Basse |
| KAB_A_BACKING_PRECEDING | Allophonie | /a/ | [ɑ] | Après emphatique/uvulaire | Basse |
| KAB_A_DEFAULT | Allophonie | /a/ | [æ] | Défaut (pas de backing) | Basse |
| KAB_I_CLOSED | Allophonie | /i/ | [ɪ] | Avant cluster consonantique | Basse |
| KAB_U_CLOSED | Allophonie | /u/ | [ʊ] | Avant cluster consonantique | Basse |
| KAB_N_VELAR_ASSIM | Assimilation | /n/ | [ŋ] | Avant dorsale | Basse |
| KAB_N_LABIAL_ASSIM | Assimilation | /n/ | [m] | Avant labiale | Basse |
| KAB_GLIDE_EPENTHETIC_J | Glide | hiatus | [j] | Hôte + clitique / *ara* en Chemini — **toujours [j]** | Basse |

**Ordre d'application** : Les règles de blocage (HIGH) s'appliquent avant les règles de spirantisation (LOW). Les règles allophoniques vocaliques et nasales s'appliquent en dernier.

---

## 6. Exemples de dérivation complète

### 6.1 Exemples natifs

| Orthographe | Phonémique | Règles actives | Phonétique | Glossaire |
|-------------|------------|----------------|------------|-----------|
| *abrid* | /a-b-r-i-d/ | SPIRANT_B, A_DEFAULT | [æβrið] | chemin |
| *adrar* | /a-d-r-a-r/ | SPIRANT_D, A_DEFAULT | [aðrar] | montagne |
| *tafat* | /t-a-f-a-t/ | SPIRANT_T (×2), A_DEFAULT | [θafaθ] | lumière |
| *tawwurt* | /t-a-wː-u-r-t/ | SPIRANT_T (×2), U_CLOSED | [θawwurθ] | porte |
| *tameṭṭut* | /t-a-m-e-tˤː-u-t/ | SPIRANT_T (×2), A_DEFAULT | [θamətˤːθ] | femme |
| *igenni* | /i-ɡ-e-nː-i/ | SPIRANT_G | [iʝənni] | ciel |
| *kra* | /k-r-a/ | SPIRANT_K, A_DEFAULT | [çræ] | quelque |
| *kečč* | /k-e-cː/ | SPIRANT_K | [çət͡ʃː] | toi (emphatique) |
| *kcem* | /k-c-e-m/ | SPIRANT_K | [çcem] | entre ! |
| *kteb* | /k-t-e-b/ | SPIRANT_K | [çteb] | écris ! |
| *taberkant* | /t-a-b-e-r-k-a-n-t/ | SPIRANT_T (×2), SPIRANT_K (post-/r/), A_DEFAULT | [θabərçant] | (nom propre) |
| *argaz* | /a-r-ɡ-a-z/ | **BLOCK_G_AFTER_R**, A_DEFAULT | **[arɡaz]** | homme |
| *irgazen* | /i-r-ɡ-a-z-e-n/ | **BLOCK_G_AFTER_R** | **[irɡazen]** | hommes |
| *targa* | /t-a-r-ɡ-a/ | **BLOCK_G_AFTER_R** | **[tarɡa]** | rigole / canal |
| *amergu* | /a-m-e-r-ɡ-u/ | **BLOCK_G_AFTER_R** | **[amerɡu]** | (nom) |
| *tamga* | /t-a-m-ɡ-a/ | SPIRANT_T, SPIRANT_G (post-/m/), A_DEFAULT | [θamʝa] | source |
| *zembil* | /z-e-m-b-i-l/ | BLOCK_B_AFTER_M, A_DEFAULT | [zəmbil] | panier |
| *anda* | /a-n-d-a/ | BLOCK_D_AFTER_N, A_DEFAULT | [anda] | où |
| *anta* | /a-n-t-a/ | BLOCK_T_AFTER_N, A_DEFAULT | [anta] | laquelle (f.) |
| *tamellalt* | /t-a-m-e-lː-a-l-t/ | SPIRANT_T (initiale), BLOCK_T_AFTER_L_FINAL, A_DEFAULT | [θaməllalt] | œuf |
| *Ldi* | /l-d-i/ | BLOCK_D_AFTER_L | [ldi] | ouvre ! |
| *tasemmumt* | /t-a-s-e-m-m-u-m-t/ | SPIRANT_T (initiale), BLOCK_T_AFTER_M | [tasemmumt] | (nom propre) |
| *tamda* | /t-a-m-d-a/ | BLOCK_D_AFTER_M, SPIRANT_T, A_DEFAULT | [θamda] | mare |
| *d-ittun* | /d-i-tː-u-n/ | BLOCK_D_WORD_INITIAL | [dittun] | ils sont venus |
| *tifinaɣ* | /t-i-f-i-n-a-ɣ/ | SPIRANT_T (initiale), GH_UVULAR, A_BACKING_PRECEDING | [θifinɑʁ] | tifinagh |
| *bbeɣ* | /bː-e-ɣ/ | GH_UVULAR | [bːəʁ] | plonger |
| *axxam* | /a-xː-a-m/ | A_BACKING (avant /χː/), A_BACKING_PRECEDING (après /χː/) | [ɑχːɑm] | maison |
| *ankal* | /a-n-k-a-l/ | N_VELAR_ASSIM, BLOCK_K_AFTER_CONSONANT, A_DEFAULT | [aŋkal] | (nom propre) |
| *anba* | /a-n-b-a/ | N_LABIAL_ASSIM | [amba] | fils de... |
| *kem* | /k-e-m/ | BLOCK_K_CLITIC | [kem] | toi (f.sg, clitique) |
| *kemm* | /k-e-mː/ | SPIRANT_K | **[çemː]** | toi (f.sg, autonome) |
| *kemmi* | /k-e-mː-i/ | SPIRANT_K | **[çemːi]** | toi (f.sg, autonome) |
| *kent* | /k-e-n-t/ | BLOCK_K_CLITIC | [kent] | vous (f.pl, clitique) |
| *k-ufiɣ* | /k-u-f-i-ɣ/ | BLOCK_K_CLITIC | [kufiɣ] | je t'ai trouvé(e) |
| *k-walaɣ* | /k-w-a-l-a-ɣ/ | BLOCK_K_CLITIC | [kwalaɣ] | je t'ai vu(e) |
| *kullec* | /k-u-lː-e-c/ | BLOCK_K_CLITIC | [kulːəʃ] | tout (emprunt arabe) |
| *aru-as* | /a-r-u-a-s/ | GLIDE_J | **[arujas]** | écris-lui |
| *ur yaru ara* | /u-r-j-a-r-u-a-r-a/ | GLIDE_J | **[ur jaru jara]** | il n'a pas écrit |
| *ur yeddi ara* | /u-r-j-e-dː-i-a-r-a/ | GLIDE_J | **[ur jeddi jara]** | il n'est pas venu |
| *yiwen n wass* | /j-i-w-e-n-n-w-a-sː/ | **pas d'assimilation (référence)** | **[yiwen nwass]** | un jour |
| *yiwen n yifer* | /j-i-w-e-n-n-j-i-f-e-r/ | **pas d'assimilation (référence)** | **[yiwen njifer]** | une feuille |
| *n yeɣriben* | /n-j-e-ɣ-r-i-b-e-n/ | **pas d'assimilation (référence)** | **[n jeɣriben]** | des étrangers |
| *i ixedmen* | /i-i-x-e-d-m-e-n/ | **/i/ + préfixe → [g]** | **[igxedmen]** | celui qui travaille |
| *imi icennu* | /i-m-i-i-c-e-nː-u/ | **/i/ + préfixe → [g]** | **[imi gcennu]** | quand il chante |

### 6.2 Exemples d'emprunts (non spirantisés)

| Orthographe | Phonémique | Phonétique | Origine |
|-------------|------------|------------|---------|
| *itiknikanen* | /i-t-i-k-n-i-k-a-n-e-n/ | [itiknikanen] | français *techniciens* |
| *pulu* | /p-u-l-u/ | [pulu] | français *poulet* |
| *villa* | /v-i-lː-a/ | [villa] | français *ville* |

---

## 7. Notes dialectales et variétés

### 7.1 Chemini vs. Boghni/Makouda

Bedar, Quellec & Tifrit (2022) documentent un clivage dialectal concernant l'occlusivation post-/m/ :

| Contexte | Chemini / Aït Mengellat | Boghni / Makouda | Ce document |
|----------|------------------------|------------------|-------------|
| /mθ/ | [mt] | [mθ] | [mt] (Chemini) |
| /mð/ | [md] | [mð] | [md] (Chemini) |
| /mβ/ | [mb] | [mb] | [mb] (tous) |
| /mç/ | [mk] | [mk] | [mk] (tous) |
| /mʝ/ devant /u/ | [mh] | [mh] | [mʝ] (non modélisé) |

**Recommandation** : Ce document suit le modèle Chemini/Aït Mengellat. Pour une couverture complète, un paramètre dialectal `dialect: "chemini" | "boghni" | "makouda"` serait nécessaire.

### 7.2 Variation post-/r/ [CORRIGÉ]

La variation post-/r/ n'est **pas** symétrique :

- /k/ après /r/ → [ç] : *taberkant* [θabərçant]
- /g/ après /r/ → [g] : *argaz* [arɡaz], *targa* [tarɡa], *amergu* [amerɡu]

C'est la règle de référence Chemini. D'autres variétés kabyles peuvent différer ; elles doivent être documentées comme variantes, non comme norme.

### 7.3 Variation /n/ + glide : variantes, pas dialectes catégoriques

Les réalisations assimilées [ww], [pp], [ppʷ], [bbʷ], [ggʷ], [jj], [kk], [gg] existent, mais **elles ne définissent pas des dialectes homogènes par village**. La validation native (déc. 2026) montre une variation **idiolectale / familiale** : deux locuteurs du même secteur peuvent dire [nwass] et [wwass]. L'éducation et le parler à la maison influencent le choix, sans règle binaire.

**Conséquence pour l'implémentation :** ne pas coder un paramètre `village → réalisation`. Coder une forme de référence (sans assimilation, Chemini Aït Weghlis) + une liste de variantes libres.

---

## 8. Limites connues (documentées, non modélisées)

### 8.1 Alternances morphophonologiques de gémination
- ⟨ww⟩ → [bb] (certains contextes morphologiques)
- ⟨yy⟩ → [ɡɡ]
- ⟨ɣɣ⟩ → [qq]
**Statut** : Lexical/morphologique. Nécessite un lexique ou un analyseur morphologique.

### 8.2 Sandhi aux frontières de mots et de clitiques
- /n/ + /w/ → variantes assimilées (voir §13.1)
- /d/ + /t/ → [ts] (sandhi inter-mots)
- Clitiques suffixes : pré-tokenisation morphologique requise (voir §4.1.3, §12.1)
**Statut** : Voir §13 pour les règles validées en Chemini.

### 8.3 Allophonie vocalique complète
Les réalisations [e] pour /i/ et [o] pour /u/ ne sont que partiellement couvertes. Leur distribution exacte n'est pas modélisée.
**Statut** : Nécessite une analyse syllabique complète.

### 8.4 Accent
L'accent kabyle est largement prédictible et non distinctif. Il n'est pas marqué dans cette spécification.

### 8.5 Emprunts récents
Les emprunts français récents (surtout techniques) peuvent échapper à la spirantisation. Nécessite une étiquette d'emprunt ou un lexique d'exceptions.

### 8.6 Débuccalisation de /mʝ/ devant /u/
Dans toutes les variétés étudiées par Bedar et al. (2022), /mʝ/ devant /u/ se débuccalise en [mh]. Limitation architecturale du moteur orthography2ipa.

### 8.7 Variation dialectale post-/m/
Seul le modèle Chemini/Aït Mengellat est implémenté. Nécessite un paramètre dialectal.

### 8.8 Contextes ouverts de vérification
- Intervocalique *-ti-* (ex. *asiti*, *susiti*)
- Clusters *sk-* (type *askar*)
- *tirmitin* est confirmé [θɪrmiθin], mais les emprunts comme *itiknikanen* conservent leurs occlusives.

### 8.9 Clitique /k/ — EXCEPTIONS DOCUMENTÉES, NON ENCORE MODÉLISÉES
Le pronom objet /k/ conserve [k] dans : *kem* [kem], *kent* [kent], *k-ufiɣ* [kufiɣ], *k-walaɣ* [kwalaɣ]. **Le pronom autonome *kemm* / *kemmi* spirantise** : [çemː], [çemːi]. Le pronom suffixe /-k/ spirantise : *a-k* [aç], *iyi-k* [ijiç].
**Statut** : À gérer via `word_exceptions` ou rescorer. Le schéma `allophone_rules` actuel ne dispose pas de correspondance lexicale.

### 8.10 Spirantisation en finale absolue
Aucune règle générale de blocage en finale absolue. Seul /t/ après /l/ en finale est bloqué. À vérifier.

### 8.11 Absence de spirantisation de /tˤ/
Aligné sur Kossmann & Stroomer (1997, p. 466). ṭ = invariant [tˤ].

### 8.12 Absence d'assimilation palatale [ɲ] intra-morphémique
[ɲ] n'est pas attesté intra-morphémique. *afenjal*, *yenjer* → [nʒ], pas [ɲ]. La séquence /n+j/ à travers une frontière de morphème est un sandhi (voir §13.1), pas une règle allophonique simple.

---

## 9. Évaluation et écart de conventions avec VoxCommunis

PER brut de 0,2084 (20,84 %) contre VoxCommunis (~44 600 mots). Ce chiffre reflète largement un **écart de conventions de notation**, pas la qualité phonologique.

| Catégorie | Nombre | % des erreurs | Nature |
|-----------|--------|---------------|--------|
| `geminate_mismatch` | 22 899 | 51,3 % | Géminées `CC` vs `Cː` |
| `other` | 14 402 | 32,3 % | Voyelles, timbre /a/, frontières de clitiques |
| `o2i_stop_for_spirant` | 4 079 | 9,1 % | Spirante vs occlusive |
| `o2i_plain_for_emphatic` | 2 498 | 5,6 % | Emphatiques précomposées vs base + `ˤ` |

Après normalisation (géminées, emphatiques, timbres vocaliques), le PER effectif est estimé bien inférieur à 0,10.

Pour comparer : normaliser les géminées (`CC` → `Cː`), les emphatiques (précomposées → base + `ˤ`), les voyelles (`ɪ`/`ʊ` vs `i`/`u`, `æ`/`ɑ`), et ignorer le schwa épenthétique si le système cible ne le marque pas.

---

## 10. Recommandations pour l'implémentation

### 10.1 Architecture du moteur G2P
1. **Pré-tokenisation morphologique** : regrouper les clitiques suffixes avec leur hôte. Ne pas regrouper les préfixes `d-`, `t-`, `n-`, `y-`.
2. **Tokenisation graphemique** : segmenter en unités graphemiques (simples + géminées).
3. **Mapping phonémique** : grapheme → phonème sous-jacent.
4. **Exceptions lexicales /k/** : appliquer *kem, kent, k-* + voyelle, *kullec* avant les règles générales. Ne pas appliquer à *kemm* / *kemmi*.
5. **Règles de blocage** : tester d'abord les `BLOCK_` (priorité haute), y compris `BLOCK_G_AFTER_R`.
6. **Règles de spirantisation** : appliquer les `SPIRANT_` si aucun blocage.
7. **Glide épenthétique** : insérer [j] en cas d'hiatus hôte + clitique / *ara* en Chemini.
8. **Règles allophoniques** : backing vocalique, fermeture, assimilation nasale.
9. **Post-traitement** : gérer /i/ + préfixe verbal → [g] (voir §13.3) et les variantes /n/ + glide si le moteur doit les générer.

### 10.2 Jeu de données de test recommandé

| Catégorie | Exemples attendus | Nombre |
|-----------|-------------------|--------|
| Spirantisation simple | *abrid, adrar, tafat, kra, igenni* | 20 |
| Blocage post-nasal | *zembil, anda, anta, tasemmumt, tamda* | 10 |
| Blocage post-/l/ | *tamellalt, Ldi* | 5 |
| Blocage post-/m/ pour /k,g/ | *tamga* (exception /g/), *ankal* (blocage /k/) | 5 |
| Spirantisation post-/r/ pour /k/ | *taberkant* | 5 |
| **Blocage post-/r/ pour /g/** | ***argaz, irgazen, targa, amergu*** | **5** |
| Blocage initial /d/ | *d-ittun, iyi-d-* | 5 |
| Géminées non spirantisées | *abba, igenni, axxam* | 10 |
| Backing vocalique | *axxam, tifinaɣ* | 10 |
| Assimilation nasale | *ankal, anba* | 10 |
| Exceptions clitiques /k/ | *kem, kent, k-ufiɣ, kullec, kemm, kemmi* | 6 |
| Emprunts | *itiknikanen, pulu, villa* | 5 |
| Glide épenthétique [j] | *aru-as, ur yaru ara, ur yeddi ara* | 5 |
| /n/ + glide sans assimilation | *yiwen n wass, yiwen n yifer, n yeɣriben* | 5 |
| /i/ + préfixe → [g] | *i ixedmen, imi icennu* | 5 |

### 10.3 Intégration avec le TTS kabyle
- Modèle de placement du schwa (Wang 2020).
- Lexique de fréquence pour les emprunts.
- Analyseur morphologique pour clitiques et alternances de gémination.
- **Défaut TTS Chemini** : sans assimilation /n/ + glide, glide [j], /g/ post-/r/ = [g]. Les variantes assimilées ne sont générées que si l'utilisateur / le profil locuteur les demande.

---

## 11. Conclusion

La phonologie du kabyle, centrée sur la spirantisation et l'opposition tension/détension, est modélisable par un système de règles G2P à condition de respecter l'ordre d'application (blocages avant spirantisations) et de documenter les limites.

Cette version corrige trois erreurs qui auraient faussé tout TTS chemini : l'asymétrie /k/ vs /g/ après /r/, le glide épenthétique, et la distinction *kem* / *kemm*. Elle clarifie aussi que la variation /n/ + glide est une variation de locuteurs, pas une carte dialectale catégorique.

---

## 12. Mises à jour post-validation native (août 2026)

### 12.1 Pré-tokenisation des clitiques suffixes [CORRIGÉ v2026-12-09]

Le tiret orthographique marque une frontière **morphologique**, non **phonologique**.

**Algorithme :**
1. **Ne pas regrouper** les particules préverbales : `d-`, `t-`, `n-`, `y-`. Leur regroupement crée des digrammes fantômes (ex. `d-jebden` → `djebden` interprété comme /d͡ʒ/).
2. **Regrouper systématiquement** les suffixes clitiques : `-t`, `-tt`, `-as`, `-ak`, `-am`, `-is`, `-iw`, `-nni`, `-iyi`, `-d`, etc.
3. **Insertion d'un glide [j]** en cas d'hiatus à la frontière clitique en Chemini.

**Correction v2026-12-09 :** l'ancienne règle « après voyelle antérieure → [j], après voyelle postérieure → [w] » est **retirée pour Chemini**. Validation native :
- *aru-as* → [arujas] (pas [aruwas])
- *ur yaru ara* → [ur jaru jara] (pas [wara])
- *ur yeddi ara* → [ur jeddi jara]
- *ur yuri ara* → [ur juri jara]
- La variante [wara] existe chez d'autres locuteurs / parlers, pas comme norme Chemini.

**Exemples validés :**

| Orthographe | Tokenizer naïf | Tokenizer corrigé | IPA attendue | Statut |
|---|---|---|---|---|
| `twalam-t` | `twalam` + `t` | `twalamt` | `θwælæmt` | Validé |
| `Tefka-ak-t` | `Tefka` + `ak` + `t` | `Tefkayakt` | `θəfkæjæçθ` | Validé |
| `Yenɣa-iyi` | `Yenɣa` + `iyi` | `Yenɣayi` | `jəŋʁɑji` | Validé (pas de double glide) |
| `iqmec-as` | `iqmec` + `as` | `iqmecas` | `ɪqməʃæs` | Validé (variation libre avec `iqmeʃɛsse`) |
| `Ad d-jebden` | — | `Ad d-jebden` | `æð dʒəβðən` | Préfixe conservé |
| `aru-as` | `aru` + `as` | `arujas` | `[arujas]` | **Validé déc. 2026** |

**Note** : le clitique `-as` en position oblique (`iqmec-as`) présente une variation libre entre forme fusionnée réduite (`iqmeʃɛsse`) et forme segmentée (`ɪqməʃæs`).

### 12.2 Règle morphophonémique : préfixe `t-` + initiale radicale `t-` → `t͡s`

La séquence `Tett-` / `tett-` en début de mot résulte de la rencontre préfixe `t-` + radicale `t-`. Elle ne se réalise pas comme géminée /tː/, mais comme affriquée /t͡s/.

| Orthographe | Incorrecte | Correcte |
|---|---|---|
| `Tettidiremt` | `θətːiðirəmt` | `θət͡siðirəmt` |
| `tettaruḍ` | `θətːæruðˤ` | `θət͡særuðˤ` |
| `Tettawimt` | `θətːæwɪmt` | `θət͡sæwɪmt` |

**Implémentation :** pré-traitement orthographique (`Tett` → `Tets`, `tett` → `tets`) + post-traitement phonétique (`θəθs` → `θət͡s`). Le pré-traitement seul ne suffit pas.

**Attention :** ne pas généraliser en règle *tt* → [ts]. Les géminées /tː/ restent [tː] (ex. *tamellalt*, *tameṭṭut*). La règle ne s'applique qu'à la rencontre morphologique préfixe + radical.

### 12.3 Exceptions clitiques pour /k/ — IMPLEMENTATION PENDING

| Forme | Prononciation | Type | Statut dans kab.json |
|---|---|---|---|
| `kem` | [kem] | Pronom clitique standalone | Non implémenté (produit [çem]) |
| `kent` | [kent] | Pronom clitique standalone | Non implémenté (produit [çent]) |
| `k-ufiɣ` | [kufiɣ] | Préfixe préverbal | Non implémenté (produit [çufiɣ]) |
| `k-walaɣ` | [kwalaɣ] | Préfixe préverbal | Non implémenté (produit [çwalaɣ]) |
| `kullec` | [kulːəʃ] | Emprunt lexical arabe | Couvert par `KAB_BLOCK_SPIRANT_K_BEFORE_U` |
| `kemm` | **[çemː]** | Pronom autonome | **Ne pas bloquer — spirantise** |
| `kemmi` | **[çemːi]** | Pronom autonome | **Ne pas bloquer — spirantise** |

**Recommandation** : Ajouter un champ `word_exceptions` au schéma `orthography2ipa`, ou gérer via `LatticeRescorer`.

### 12.4 Suppression des digrammes non standard du grapheme map

Ne pas reconnaître comme graphemes valides : `gh` (/ɣ/ → `ɣ`), `ch` (/ʃ/ → `c`), `dj` (/d͡ʒ/ → `ǧ`), `tch` (/t͡ʃ/ → `č`), `ts` (affriquée non standard), `dz` (affriquée non standard). Le corpus Tatoeba kabyle ne les utilise pas.

### 12.5 Validation des règles allophoniques existantes

| ID de règle | Exemple testé | Résultat O2I | Jugement natif |
|---|---|---|---|
| `KAB_SPIRANT_T` | `tafat` | `θafaθ` | Correct |
| `KAB_SPIRANT_D` | `adlis` | `æðlis` | Correct |
| `KAB_SPIRANT_B` | `Bubbaɣ` | `βʊbːɑʁ` | Correct |
| `KAB_SPIRANT_K` | `kra` | `çræ` | Correct |
| `KAB_SPIRANT_G` | `tamga` | `θamʝa` | Correct |
| `KAB_BLOCK_SPIRANT_T_AFTER_M` | `twalamt` | `t` (pas `θ`) | Correct |
| `KAB_BLOCK_SPIRANT_K_AFTER_CONSONANT` | `ankal` | `k` (pas `ç`) | Correct |
| `KAB_A_BACKING` | `aɣerbaz` | `ɑɣər...` | Correct |
| `KAB_A_DEFAULT` | `azul` | `æzul` | Correct |
| `KAB_GH_UVULAR_REALIZATION` | `Bubbaɣ` | `...ʁ` | Correct |
| `KAB_N_VELAR_ASSIM` | `ankal` | `aŋkal` | Correct |
| `KAB_N_LABIAL_ASSIM` | `anba` | `amba` | Correct |

### 12.6 Changement de qualité recommandé

**Ancien** : `QualityTier.RESEARCH`
**Nouveau** : `QualityTier.RESEARCH` (conservé), avec annotation :

> « Noyau allophonique validé par jugement natif Chemini (Aït Weghlis). Pré-tokenisation clitique et exceptions lexicales /k/ à implémenter au niveau moteur. Variantes /n/ + glide non catégoriques. »

Le passage à `PRODUCTION` nécessite : implémentation native des exceptions /k/, couverture du sandhi inter-mots (§13), validation sur gold set indépendant.

---

## 13. Sandhi, glides et assimilations aux frontières de morphèmes [NOUVEAU v2026-12-09]

Statut : section normative pour la variété de référence Chemini (Aït Weghlis). Les variantes sont étiquetées **[variante]**.

Étiquettes :
- **[A]** attesté dans un article.
- **[L]** jugement de locuteur natif (Chemini, Aït Weghlis, MOKRAOUI 2026, sauf indication contraire).
- **[?]** non vérifié ou interprétation à confirmer.

### 13.1 Préposition /n/ + glide — forme de référence sans assimilation [L]

À l'état d'annexion, un nom en `a-` ou `u-` reçoit un glide initial `w-`, et un nom en `i-` reçoit `j-` (*axxam* → *wəxxam*, *ixxamən* → *jəxxamən*) [A].

**En Chemini (Aït Weghlis), la préposition /n/ ne s'assimile pas au glide :**

| Séquence | Forme de référence Chemini | Exemple |
|---|---|---|
| /nw/ | [nw] | *yiwen n wass* [yiwen nwass] |
| /nj/ | [nj] | *yiwen n yifer* [yiwen njifer] ; *n yeɣriben* [n jeɣriben] |

**Variantes attestées chez d'autres locuteurs [A] / [variante] :**

| Séquence | Variantes | Exemple |
|---|---|---|
| /nw/ | [ww], [pp], [ppʷ], [bbʷ], [ggʷ] | /afus n wə-rgaz/ → [afus wwərgaz], [afus ppərgaz], [afus ppʷərgaz], [afus bbʷərgaz], [afus ggʷərgaz] |
| /nj/ | [jj], [kk], [gg] | /axxam n jə-sli/ → [axxam jjəsli], [axxam kkəsli], [axxam ggəsli] |

Règles de distribution [A] :
- La labialisation ([ppʷ], [bbʷ], [ggʷ]) n'apparaît qu'avec /nw/, jamais avec /nj/.
- Le résultat est souvent identique à celui de la gémination du glide correspondant, mais pas toujours.

**Modélisation :** ces variantes sont **idiolectales / familiales**, non catégoriques par village. Ne pas coder `village → réalisation`. Coder : défaut = sans assimilation (Chemini) ; variantes = liste libre activable par profil locuteur.

**Points ouverts [?] :**
- Une variante *bbeɣriben* a été signalée, mais l'étude 2024 ne donne aucune réalisation labialisée ou en [bb] pour /nj/. À vérifier (localité, nature exacte du son).
- *deg yiwen n wass* : à confirmer comme « pas d'assimilation » en Chemini.

### 13.2 Glides épenthétiques à la frontière hôte + clitique [L]

En Chemini, quand un hôte terminé par une voyelle est suivi d'un élément à initiale vocalique, le glide inséré est **[j]**, quelle que soit la voyelle précédente.

| Contexte | Glide Chemini | Exemples validés |
|---|---|---|
| Hôte + clitique | [j] | *jənna=as* [jənnajas] ; *aru-as* [arujas] ; *θaziba=aki* [θazibajaki] |
| Verbe + *ara* | [j] | *ur yeddi ara* [ur jeddi jara] ; *ur yaru ara* [ur jaru jara] ; *ur yuri ara* [ur juri jara] |

**Ancienne règle retirée :** « après voyelle antérieure → [j], après voyelle postérieure → [w] » — fausse pour Chemini (*aru-as* = [arujas], pas [aruwas]).

**Variante externe :** [wara] pour *ur yeddi ara* existe chez des locuteurs d'autres régions. Ne pas l'intégrer comme variante Chemini.

Stratégie alternative pour *ara* : chute de la voyelle finale du verbe ([uriẓrara]) [A]. À tester en Chemini.

Cas non testés : *ur yeddi ara* est validé ; *yenna-yasen* [?].

### 13.3 Préfixe verbal de 3e personne du masculin singulier

Le préfixe est un /j/ sous-jacent. Il se réalise [jə] devant deux consonnes (*jə-xðəm*) et [i] devant consonne + voyelle (*i-nuða*). Après une voyelle, il devient un glide : *aha j-ru* → [ahajru] (Chemini) [A].

### 13.4 Rencontre de /i/ final et du préfixe verbal [L]

Le locuteur natif prononce [g] quand un mot en `i` précède un verbe dont le préfixe `i-` est le préfixe verbal :

| Écrit | Prononcé |
|---|---|
| *i ixedmen* | [igxedmen] |
| *imi icennu* | [imi gcennu] |
| *armi icewwel* | [armi gcewwel] |

Contrastes du même locuteur :
- *armi i tent-rra* → *armi tent-rra* : la particule *i* fusionne avec le *i* final, sans [g].
- *i yiman-ik* → [i jiman-iç] : le `y` écrit d'un nom reste un glide [j], sans [g].
- *i yiwen* : le `y` écrit reste un glide, sans [g].

Interprétation proposée **[?]** : le [g] n'apparaît que devant le préfixe verbal (/j/ sous-jacent), pas pour toute rencontre de deux `i`. Une implémentation doit distinguer un `i-` préfixe verbal d'un `i-` initial de nom ou d'une particule. Le cas d'un nom à initiale `i-` (pluriel en *i-*) après un mot en `i` n'a pas été testé.

**Statut implémentation :** non modélisé par défaut. À traiter en post-traitement morphologique si le parseur distingue le préfixe verbal.

### 13.5 Spirantisation et frontières de clitiques [L]

| Écrit | Prononcé | Remarque |
|---|---|---|
| *kullec* | [k] occlusif | exception |
| *taberkant* | [ç] après `r` | *taberkant* [θabərçant] |
| *argaz* | **[g] occlusif après `r`** | **Correction v2026-12-09 : pas [ʝ]** |
| clitique *-kem* / *kem-* | [k] occlusif | *Ansi-kem* [kem], *k-ufiɣ* [kufiɣ] |
| pronom autonome *kemm*, *kemmi* | [ç] | *kemm* [çemː], *kemmi* [çemːi] |
| clitique possessif *-ik* dans *yiman-ik* | [iç] | suffixe *-k* spirantise |

### 13.6 Points ouverts

- Nom à initiale `i-` après `i` [?].
- Cas à tester : *Neẓẓa kra n waddagen*, *ur teddi ara d tilawt*, *Ur yeddi ara deg ssuma n tmaggirt*, *Yenna-yasen daɣen*, *ur kem-id-ṭṭifeɣ ara*.
- Affriquées [ts] et [dz] pour *tt* et *zz* (mentionnées par Wikipédia, non sourcées) [?] — **ne pas généraliser** : *tett-* → [t͡s] est une rencontre morphologique, pas une réalisation de /tː/ (voir §12.2).
- Réalisation exacte de *bbeɣriben* [?].

---

## Références

1. **Kossmann, Maarten G. & Harry J. Stroomer**, *Berber Phonology*, in A. S. Kaye (ed.), *Phonologies of Asia and Africa*, vol. 1, Eisenbrauns, 1997, pp. 461-475. [https://hdl.handle.net/1887/4150](https://hdl.handle.net/1887/4150)

2. **Karaoui, Fazia; Djeradi, Amar; Djeradi, Rachida**, *Acoustic Characterization of the Noise Sources for the Kabyle Fricatives Consonants*, AIJR (ICAECE'2023 abstracts), DOI 10.21467/abstracts.163, pp. 123-125. [https://books.aijr.org/index.php/press/catalog/download/163/81/3171-1](https://books.aijr.org/index.php/press/catalog/download/163/81/3171-1)

3. **Bedar, Amazigh; Quellec, Lucie; Tifrit, Ali**, *Post-sonorant occlusivization in Kabyle*, 19th Meeting of the French Phonology Network (RFP 2022), Porto, Portugal, 7-9 June 2022. [https://hal.science/hal-03691265](https://hal.science/hal-03691265)

4. **Bedar, Amazigh & Amel Chergui**, *An element-based analysis of nasal-glide assimilation in the Taqbaylit prepositional phrase*, *Journal of African Languages and Literatures* 5, 2024, pp. 1-23. DOI 10.6093/jalalit.vi5.10878. **[Référence corrigée v2026-12-09 : pas *Glottometrics*, pas Hamza Chergui.]**

5. **Bedar, Amazigh; Quellec, Lucie; Voeltzel, Laurence**, *Epenthetic glides in Taqbaylit*, *Journal of African Languages and Literatures* 2, 2021, pp. 1-29. DOI 10.6092/jalalit.v2i2.8019.

6. **Chaker, Salem**, *Propositions pour la notation usuelle à base latine du berbère*, Centre de Recherche Berbère – INALCO, Paris, 1996. [https://www.centrederechercheberbere.fr/tl_files/doc-pdf/notation.pdf](https://www.centrederechercheberbere.fr/tl_files/doc-pdf/notation.pdf)

7. **Mammeri, Mouloud**, *Précis de grammaire berbère (kabyle)*, Paris, 1976 (rééd. Fichier TAL, 1983).

8. **Wang, Beini**, *Syllabification and Schwa Epenthesis in Kabyle*, McGill Working Papers in Linguistics 26.1, McGill University, 2020. [http://people.linguistics.mcgill.ca/~mcgwpl/McGWPL/2020v26n01/2020_26_1_Wang.pdf](http://people.linguistics.mcgill.ca/~mcgwpl/McGWPL/2020v26n01/2020_26_1_Wang.pdf)

9. **Dallet, Jean-Marie**, *Dictionnaire kabyle-français: parler des At Mengellat, Algérie*, SELAF, Paris, 1982.

10. **Naït-Zerrad, Kamal**, *Grammaire moderne du kabyle / tajerrumt tatrart n teqbaylit*, Karthala, Paris, 2001.

11. **Souag, Lameen**, *Kabyle in Arabic Script: A History without Standardisation*, in Creating Standards, De Gruyter, 2019, pp. 273-296. DOI 10.1515/9783110639063-011. [https://shs.hal.science/halshs-02945641](https://shs.hal.science/halshs-02945641)

12. **MOKRAOUI, Athmane (boffire)**, *Native-speaker verification sessions for the Kabyle orthography2ipa spec*, 2026. Jugements de locuteur natif non publiés.

13. **MOKRAOUI, Athmane (boffire)**, *Kabyle corpus audit for cluster attestation and orthographic contamination*, 2026. Données corpus sur HuggingFace : [https://huggingface.co/boffire](https://huggingface.co/boffire)

14. **MOKRAOUI, Athmane (boffire)**, *Sessions de validation native du tokenizer clitique et des règles allophoniques du module kabyle orthography2ipa*, août 2026. Corpus de test : boffire/tatoeba-kabyle-mono-cleaned (756 774 phrases, échantillon 5 000).

15. **MOKRAOUI, Athmane (boffire)**, *Validation native Chemini (Aït Weghlis), décembre 2026* : asymétrie /k/ vs /g/ post-/r/, glide [j], distinction *kem* / *kemm*, /n/ + glide sans assimilation (référence) et variantes assimilées, /i/ + préfixe → [g].

---

*Document rédigé dans le cadre du développement des ressources phonétiques pour la langue kabyle. Les attestations natives sont signalées comme telles et n'engagent que leurs auteurs. Les limites connues sont documentées explicitement pour permettre l'amélioration itérative de la spécification.*
