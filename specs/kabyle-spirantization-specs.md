# Kabyle — Spirantisation et notation de la lettre `b`
## Spécification linguistique et TAL — v0.9 (corrigée)

> **Statut :** document de travail, v0.9.
> **Principe :** aucune affirmation factuelle sans source vérifiée ou étiquette explicite
> (`[VÉRIFIÉ]`, `[HYPOTHÈSE]`, `[PROPOSITION D'INGÉNIERIE]`, `[NON VÉRIFIÉ]`).
> **Version précédente :** v1.0-RC1 — remplacée par la présente version pour corrections.

---

## 0. Résumé

1. En kabyle, la spirantisation est un phénomène phonétique : les occlusives simples
   laxes se réalisent spirantes, sauf dans des contextes protégés où elles restent occlusives.
2. La notation usuelle est **phonologique** : on écrit `b`, même si la réalisation
   courante est `[β]`. On ne note pas la spirantisation.
3. La lettre `b` ne doit pas être normalisée en `v`. La graphie `v` relève soit
   d'une autre tradition / d'un autre parler, soit d'une confusion à traiter explicitement,
   jamais d'une correction silencieuse.
4. Le cas `/g/` est corrigé dans cette version : la référence Chaker 2004 donne `[ɣ]`,
   pas `[ʝ]`. Toute transcription en `[ʝ]` doit être justifiée séparément et localisée.
5. Les chiffres de corpus de la version précédente sont retirés tant qu'ils ne sont
   pas reproductibles (commit + script + sortie brute).

---

## 1. Périmètre et dialecte de référence

### 1.1 Périmètre

- **Dialecte :** kabyle.
- **Variété de référence :** kabyle de Grande Kabylie / Djurdjura, dit « kabyle classique ».
- **Limite :** cette variété « n'est pas sans connaître de sensibles variations
  (notamment phonétiques) en son sein » [Chaker 2004].

> Ne pas généraliser sans qualification aux parlers de Petite Kabylie, de Kabylie
> orientale, ni aux autres dialectes berbères.

### 1.2 Ce que cette spec ne prétend pas

- Elle ne prétend pas décrire la prononciation exacte de chaque locuteur.
- Elle ne prétend pas trancher les variations inter-parlers.
- Elle ne prétend pas que la graphie usuelle reflète la prononciation réelle.

---

## 2. Principe normatif : notation phonologique, pas phonétique

### 2.1 Règle

**On écrit la consonne sous-jacente, pas sa réalisation spirante.**

| Graphie usuelle | Réalisation courante en kabyle | Statut |
| --- | --- | --- |
| `b` | `[β]` | spirante par défaut |
| `d` | `[ð]` | spirante par défaut |
| `ḍ` | `[ð]` | toujours spirante en kabyle |
| `g` | `[ɣ]` | spirante par défaut, voir §3 |
| `t` | `[θ]` | spirante par défaut |
| `k` | `[ç]` | spirante par défaut |
| `ṭ` | `[tˤ]` / `[t]` occlusive | toujours occlusive |

> La ligne `ḍ → [ð]` et `ṭ → occlusive` est une simplification volontaire de présentation.
> Pour la notation usuelle, le point important est : on écrit `ḍ` et `ṭ`, on ne note pas
> la spirantisation.

### 2.2 Justification sourcée

- `[VÉRIFIÉ — CRB / INALCO 1996]` : « La notation usuelle ne peut être la reproduction
  mécanique des notations scientifiques (phonétique, phonologique ou morpho-phonologique). »
- `[VÉRIFIÉ — CRB / INALCO 1996]` : « La spirantisation étant en principe systématique,
  ce trait phonétique n'a aucune pertinence : il y a correspondance automatique
  "occlusive berbère" ↔ "spirante kabyle, rifain". »
- `[VÉRIFIÉ — CRB / INALCO 1996]` : « Pour une notation usuelle, il est donc inutile de
  tenir compte explicitement de la spirantisation et l'on écrira dans tous les cas :
  `b, d, ḍ, g, t, k`, quelle que soit la réalisation effective. »
- `[VÉRIFIÉ — Naït-Zerrad 1998, rév. Chaker 2002]` : « En kabyle, les consonnes sont en
  règle générale spirantes. Les occlusives ne sont que des variantes contextuelles
  toujours prévisibles (à quelques exceptions près). C'est pour cette raison qu'il n'y a
  pas de distinction entre spirantes et occlusives à l'écrit. »

### 2.3 Conséquence pour le TAL

- La forme canonique / forme de dictionnaire est la forme en `b`.
- `[β]` est une réalisation, pas une entrée lexicale distincte.
- Ne pas créer deux lemmes `b…` et `β…` pour le même mot.

---

## 3. La spirantisation : faits attestés

### 3.1 Tableau de correspondance

| Phonème / graphème | Réalisation spirante de référence | Source |
| --- | --- | --- |
| `/b/` → `b` | `[β]` | Chaker 2004 ; Kossmann & Stroomer 1997 |
| `/d/` → `d` | `[ð]` | Chaker 2004 |
| `/ḍ/` → `ḍ` | `[ð]` | Chaker 2004 ; Naït-Zerrad / Chaker 2002 |
| `/g/` → `g` | `[ɣ]` | Chaker 2004 |
| `/t/` → `t` | `[θ]` | Chaker 2004 |
| `/k/` → `k` | `[ç]` | Chaker 2004 |

> **Correction v0.9 :** la version précédente donnait `/g/ → [ʝ]`.
> Chaker 2004 donne explicitement `g > ǥ ([ɣ])`.
> Si une réalisation `[ʝ]` existe dans un parler donné, elle doit être documentée
> comme variante locale, avec parler + source, et ne doit pas remplacer `[ɣ]`
> dans le tableau général.

### 3.2 Définition

`[VÉRIFIÉ — Kossmann & Stroomer 1997, §23.5.1]`

> « Spirantization implies the development of lax stops into fricatives,
> e.g., b becoming β. »

> « Spirantization is a common feature in the northern part of the Berberophone
> territory. It reaches its culminating points in Riffian and Kabyle. »

### 3.3 Tensive / géminée : jamais spirantisée

`[VÉRIFIÉ — Kossmann & Stroomer 1997, §23.5.1]`

> « Spirantization never affects tense consonants. »

Exemples à vérifier dans un dictionnaire avant republication :

- `bb` reste occlusif / tendu, ne devient pas `[ββ]`.
- `dd`, `gg`, `tt`, `kk` suivent la même règle.

> Ne pas écrire : « les tendues spirantisent parfois ». C'est faux selon les sources
> vérifiées.

### 3.4 Distribution complémentaire

`[VÉRIFIÉ — Kossmann & Stroomer 1997, §23.5.1]`

> « Spirantized and unspirantized lax stops are in complementary distribution. »

Traduction opérationnelle : dans un même parler, la variante occlusive et la variante
spirante d'un même phonème lax ne s'opposent pas librement ; elles dépendent du contexte.

### 3.5 Le cas de `/g/` : prudence

- Chaker 2004 : `[ɣ]`.
- Chaker 2015 : cadre pan-berbère, spirantisation des vélaires, avec palatalisation
  possible dans certains parlers / contextes.
- `[HYPOTHÈSE — À VÉRIFIER]` : une réalisation `[ʝ]` peut exister localement
  (palatalisation / avant voyelle palatale, par exemple), mais **aucune source vérifiée
  dans ce dossier ne permet de l'ériger en réalisation de référence pour le kabyle**.

> Règle éditoriale : tant qu'une variante n'est pas sourcée, elle reste en note,
> jamais dans le tableau principal.

---

## 4. Contextes protégés : quand la consonne reste occlusive

### 4.1 Règle générale

Dans certains contextes consonantiques, la consonne reste occlusive même en kabyle
spirant. Ces variantes sont prévisibles et **ne se notent pas**.

### 4.2 Tableau de référence — source normative complète

Source principale : `[VÉRIFIÉ — Naït-Zerrad 1998, rév. Chaker 2002, §4]`.

| Phonème | Reste occlusif après | Exemples attestés dans la source |
| --- | --- | --- |
| `/b/` | `m` | `mbaɛd`, `ambaḥi`, `tambult` |
| `/d/` | `l`, `n` | `ldi`, `ndu`, `aldun` |
| `/t/` | `l`, `n` | `ntu`, `ltex`, `tament` |
| `/k/` | `f`, `b`, `s`, `l`, `r`, `n`, `ḥ`, `c`, `ɛ` | `efk`, `ibki`, `skef`, `tilkit`, `rkem`, `nkikez`, `ḥku`, `ickir`, `ɛkef` |
| `/g/` | `b`, `j`, `r`, `z`, `ɛ` | `bges`, `rgem`, `ezg`, `jgugel`, `ɛgez` |

Cas particulier `/g/` après `n` :

- Liste donnée par la source : `ngef`, `ngedwi`, `ngedwal`, `ngeḥ`, `nages`, `angaḍ`, `ngeḍwer`.
- Exception signalée par la source : `rgagi` — prononciation à vérifier, ne pas généraliser.

> **Avertissement OCR :** le texte d'Archive.org est un OCR. Les formes `angaḍ` / `ngeḍwer`
> et les symboles `ḥ`, `ɛ`, `c` doivent être vérifiés sur le PDF / l'original avant
> republication. Ne pas copier l'OCR sans contrôle.

### 4.3 Tableau simplifié — Chaker 2004

Chaker 2004 donne une version partielle, utile comme confirmation, mais **pas**
comme liste complète :

- `[t]` après `/l/` ou `/n/` : `ṯamllalt` « œuf », `ddant` « elles sont allées ».
- `[d]` après `/l/` ou `/n/` : `anda` « où ? », `aldun` « plomb ».
- `[k]` après `/r/`, `/l/` : `rku` « pourrir », `tankra` « se lever », `tilkin` « poux ».
- `[g]` après `/r/`, `/n/` : `argu` « rêver », `ngef` « haleter ».

> Ne pas citer Chaker 2004 comme source de la liste complète. La liste complète
> est Naït-Zerrad / Chaker 2002.

### 4.4 Cas à ne pas inventer

- ❌ Ne pas ajouter de contextes « après `s` pour `/g/` » sans source.
- ❌ Ne pas ajouter de contextes « après voyelle » sans source.
- ❌ Ne pas transformer une exception isolée (`rgagi`) en règle.

---

## 5. Assimilation `n + b → m-b` — cas attesté, variante non attestée

### 5.1 Forme attestée

`[VÉRIFIÉ — Naït-Zerrad 1998, rév. Chaker 2002, §4 Assimilation]`

| Écriture | Prononciation | Sens |
| --- | --- | --- |
| `tamurt n baba` | `tamurt m-baba` | « le pays de mon père » |

Règle : `n + b → m-b`.

### 5.2 Forme retirée en v0.9

La version précédente mentionnait « voire avec gémination nasale complète
*tamurt m-maba* ».

**Cette variante est retirée.** Aucune source vérifiée dans ce dossier ne l'atteste.
Si elle existe dans un parler, elle doit être documentée séparément avec :

- parler,
- locuteur / corpus,
- enregistrement ou transcription sourcée.

> Ne pas présenter une forme entendue une fois comme une variante de règle.

### 5.3 Conséquence TAL

- La forme écrite canonique reste `tamurt n baba`.
- La forme `m-baba` est une réalisation de surface, pas une entrée à indexer séparément.
- Ne pas corriger `m-baba` en `m-maba`, ne pas corriger `n baba` en `m baba`.

---

## 6. La lettre `b` dans le lexique : intégrité de la racine

### 6.1 Principe

La graphie `b` fait partie de la racine / du radical. Elle n'est pas un préfixe,
ni une marque flexionnelle à supprimer.

Exemples de travail (à vérifier entrée par entrée dans Dallet avant usage normatif) :

- `b` initial, médial, final doit être conservé dans la lemmatisation.
- Ne pas lemmatiser `abrid` sans `b`, ne pas réduire `b` à une variante de `v`.

### 6.2 Dallet : usage correct

- `[VÉRIFIÉ — existence]` : Dallet 1982, *Dictionnaire kabyle-français*,
  parler des At Mangellat, SELAF, XL + 1052 p.
- `[NON VÉRIFIÉ — contenu]` : le contenu des entrées n'a pas été dépouillé
  en texte intégral dans ce dossier.

> Rôle honnête de Dallet dans cette spec : attester que la graphie `b` est bien
> présente dans le lexique At Mangellat. Pas : établir une règle phonétique.

### 6.3 Exemple à ne pas citer comme preuve Kossmann

La version précédente citait Kossmann & Stroomer §23.5.1 pour un exemple
`taberwiṭ` / « brouette ».

**Cette citation est retirée.** Le §23.5.1 vérifié ne contient pas cet exemple.
Si l'exemple est conservé, il doit être sourcé par un dictionnaire ou un corpus,
avec entrée exacte et page / identifiant.

---

## 7. `b` vs `v` : ne pas normaliser silencieusement

### 7.1 Règle TAL

- **Interdit :** `v → b` automatique et silencieux.
- **Interdit :** `b → v` automatique.
- **Autorisé :** signaler `v` comme forme à examiner, avec contexte et source.

### 7.2 Ce qui est attesté

- `[VÉRIFIÉ]` : la notation usuelle INALCO écrit `b`.
- `[VÉRIFIÉ]` : la réalisation de référence est `[β]`, une fricative bilabiale sonore,
  pas `[v]`.

### 7.3 Ce qui est une hypothèse, pas un fait

`[HYPOTHÈSE — À TESTER, NE PAS PRÉSENTER COMME FAIT]`

- Hypothèse perceptive : certains auditeurs / transcripteurs pourraient rapprocher `[β]`
  de `[v]`.
- Hypothèse typographique : une limitation de clavier / machine à écrire aurait pu
  favoriser `v` dans certaines pratiques.

**Aucune source vérifiée dans ce dossier ne prouve ces hypothèses.**
Elles ne doivent pas apparaître dans la partie normative de la spec.

> Si tu veux garder l'anecdote « machine à écrire », il faut un fac-similé,
> une lettre, un témoignage daté, ou une étude sur les pratiques de transcription.
> Sans cela, c'est une légende plausible, pas une source.

### 7.4 Cas d'usage TAL

| Entrée | Action |
| --- | --- |
| `baba` | garder, forme canonique |
| `vava` | ne pas corriger silencieusement ; marquer `forme à vérifier / variante graphique` |
| `βaba` | transcription phonétique, ne pas indexer comme lemme ; relier à `baba` si le pipeline distingue graphie / phonétique |
| `tamurt n baba` | garder |
| `tamurt m-baba` | réalisation de surface, relier à `tamurt n baba` |

---

## 8. Corpus : chiffres retirés en v0.9

### 8.1 Ce qui est vérifié

- `[VÉRIFIÉ — existence]` : dataset `taqbaylit/tatoeba-kabyle-mono-cleaned`,
  Hugging Face.
- Description de la fiche : « Cleaned and quality-assessed monolingual Kabyle corpus
  extracted from Tatoeba », « Language: Kabyle (kab) — standardized Latin script
  (INALCO 1996 / KIM) », source `Tatoeba sentences.csv`, licence CC BY 2.0 FR.

### 8.2 Ce qui est retiré

Les chiffres suivants de la version précédente sont **retirés** tant qu'ils ne sont
pas reproductibles :

- nombre de phrases,
- nombre d'occurrences,
- nombre de formes uniques,
- pourcentages de formes en `b` / `v` / autres.

### 8.3 Conditions de republication d'un chiffre de corpus

Pour republier un chiffre, fournir ensemble :

1. identifiant exact du dataset + commit / révision,
2. script de comptage complet,
3. définition exacte de « phrase », « occurrence », « forme »,
4. sortie brute du script,
5. date du calcul.

> Sans ces 5 éléments, un pourcentage est une affirmation non vérifiable,
> même si le dataset existe.

---

## 9. Tests de conformité

Ces tests sont des **tests d'ingénierie**, pas des citations linguistiques.
Ils doivent passer avant toute republication.

### 9.1 Tests de graphie

| # | Test | Résultat attendu |
| --- | --- | --- |
| T1 | Entrée `baba` | conservée, non corrigée en `vava` |
| T2 | Entrée `abrid` | `b` conservé dans la racine |
| T3 | Entrée `tamurt n baba` | conservée, non réécrite en `tamurt m-baba` dans l'index |
| T4 | Entrée `vava` | marquée `à vérifier`, jamais corrigée silencieusement |
| T5 | Recherche `baba` | ne retourne pas `vava` comme même lemme sans avertissement |
| T6 | Normalisation | aucune règle `v → b` active par défaut |

### 9.2 Tests de spirantisation

| # | Test | Résultat attendu |
| --- | --- | --- |
| S1 | `/b/` en contexte spirant | réalisation `[β]`, graphie `b` |
| S2 | `/b/` après `m` | réalisation `[b]`, graphie `b` |
| S3 | `/g/` | réalisation de référence `[ɣ]`, graphie `g` |
| S4 | `/g/` après `n` dans `ngef` | réalisation `[g]`, graphie `g` |
| S5 | Consonne tendue `bb` | jamais spirantisée |
| S6 | `/ḍ/` | spirante, graphie `ḍ` |
| S7 | `/ṭ/` | occlusive, graphie `ṭ` |

### 9.3 Tests de non-régression bibliographique

| # | Test | Résultat attendu |
| --- | --- | --- |
| B1 | Toute citation Chaker 2004 | pagination 4055-4066, DOI correct |
| B2 | Toute citation Chaker 2015 | pas de n° de page précis sans édition papier |
| B3 | Toute citation Allaoua 1994 | marquée « contenu non vérifié » tant que l'article n'est pas consulté |
| B4 | Toute citation Dallet 1982 | présentée comme dictionnaire, pas comme règle phonétique |
| B5 | Tout chiffre de corpus | accompagné de commit + script + sortie brute, sinon absent |

---

## 10. Bibliographie — version corrigée

### 10.1 Sources vérifiées en texte intégral

**[1] CRB-INALCO (1996).** *Propositions pour la notation usuelle à base latine
du berbère.* Atelier « Problèmes en suspens de la notation usuelle à base latine
du berbère », 24-25 juin 1996. Synthèse des travaux et conclusions élaborée
par Salem Chaker. Paris, Centre de Recherche Berbère, INALCO.
Texte intégral : Archive.org, *Tira n Tmaziɣt*.
Statut : **VÉRIFIÉ**.
Usage : notation phonologique, spirantisation non notée, `b` écrit `b`.

**[2] Naït-Zerrad, K. (1998), révision Chaker, S. (2002).** *Sur la notation usuelle
du berbère — Éléments d'orthographe.* In *Tira n Tmaziɣt*, CRB-INALCO, p. 42-50.
Texte intégral : Archive.org.
Statut : **VÉRIFIÉ**.
Usage : contextes occlusifs complets, `n + b → m-b`, `ḍ` toujours spirante,
`ṭ` toujours occlusive.

**[3] Chaker, S. (2004).** « Kabylie : La langue ». *Encyclopédie berbère*,
fasc. 26, p. 4055-4066. DOI : `10.4000/encyclopedieberbere.1431`.
Statut : **VÉRIFIÉ**.
Usage : `b > ḇ ([β])`, `g > ǥ ([ɣ])`, contextes protégés partiels,
périmètre Grande Kabylie / Djurdjura.

**[4] Chaker, S. (2015).** « Phonologie & phonétique ». *Encyclopédie berbère*,
fasc. 37, document P33, p. 6220-6258. DOI : `10.4000/encyclopedieberbere.3586`.
Statut : **VÉRIFIÉ (texte intégral, OCR dégradé)**.
Usage : cadrage pan-berbère, spirantisation, blocage contextuel.
Limite : ne pas citer de n° de page précis sans édition papier.

**[5] Kossmann, M. & Stroomer, H. (1997).** « Berber Phonology ».
In Kaye, A. S. (dir.), *Phonologies of Asia and Africa*, Eisenbrauns, p. 461-475.
Dépôt : Université de Leyde, hdl.handle.net/1887/4150.
Statut : **VÉRIFIÉ**.
Usage : §23.5.1, `b → β`, jamais sur tendues, distribution complémentaire.
Limite : ne pas citer §23.5.1 pour un exemple lexical non vérifié.

### 10.2 Sources vérifiées bibliographiquement seulement

**[6] Allaoua, M. (1994).** « Variations phonétiques et phonologiques en kabyle ».
*Études et Documents Berbères*, 1994/1, n° 11, p. 63-76.
DOI : `10.3917/edb.011.0063`.
Statut : **EXISTENCE VÉRIFIÉE, CONTENU NON VÉRIFIÉ**.
Limite : pas de texte intégral libre trouvé. Ne pas citer de page précise.

**[7] Dallet, J.-M. (1982).** *Dictionnaire kabyle-français (parler des At Mangellat)*.
Paris, SELAF, XL + 1052 p. ISBN `2852971437`.
Statut : **EXISTENCE VÉRIFIÉE**.
Limite : dictionnaire, pas règle phonétique. Dépouillement des entrées à faire.

**[8] Achab, R. (1998).** *Langue berbère. Introduction à la notation usuelle
en caractères latins.* Paris, Éditions Hoggar, 131 p.
Statut : **EXISTENCE VÉRIFIÉE**.
Usage : manuel de la notation INALCO, source pédagogique.

### 10.3 Dataset

**[9] `taqbaylit/tatoeba-kabyle-mono-cleaned`, Hugging Face.**
Description : « Cleaned and quality-assessed monolingual Kabyle corpus extracted
from Tatoeba », kabyle (kab), écriture latine standardisée (INALCO 1996 / KIM),
source `Tatoeba sentences.csv`, licence CC BY 2.0 FR.
Statut : **EXISTENCE VÉRIFIÉE, CHIFFRES NON REPRODUCTIBLES EN L'ÉTAT**.
Voir §8.

### 10.4 Référence à corriger / ne pas utiliser

- **« Chaker 1971 »** : la référence correcte dans Chaker 2015 est **« Chaker 1971-72 »**.
  Ne pas citer « Chaker 1971 » seul.
- **Anecdote « machine à écrire / `β` tapé `v` »** : **NON SOURCÉE**. À supprimer
  tant qu'un fac-similé ou un témoignage daté n'est pas fourni.

---

## 11. Changements v1.0-RC1 → v0.9

| Point | Avant | Après |
| --- | --- | --- |
| `/g/` | `[ʝ]` | `[ɣ]`, avec Chaker 2004 comme référence |
| Contextes occlusifs | liste incomplète / mélangée | liste complète Naït-Zerrad / Chaker 2002, Chaker 2004 en confirmation partielle |
| `n + b` | variante `m-maba` mentionnée | variante retirée, seule `m-baba` attestée |
| Chiffres Tatoeba | pourcentages affichés | retirés, conditions de republication en §8.3 |
| `taberwiṭ` / brouette | cité Kossmann §23.5.1 | citation retirée, à re-sourcer |
| Allaoua 1994 | cité avec page précise | marqué « contenu non vérifié » |
| Dallet 1982 | utilisé comme preuve phonétique | repositionné comme dictionnaire |
| Anecdote machine à écrire | présentée comme explication | retirée, classée hypothèse non sourcée |
| `Chaker 1971` | cité seul | corrigé en `Chaker 1971-72`, sans page précise |
| Tests | absents / implicites | tests T1-T6, S1-S7, B1-B5 en §9 |

---

*Fin de la v0.9.*
