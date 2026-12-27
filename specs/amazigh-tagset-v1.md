# Standard de balises Apertium — Famille amazighe (`amazigh-tagset-v1`)

* **Version** : `1.1` (`DRAFT` — socle cible `v0.6` pour `apertium-kab` et les futurs dépôts amazighs)

* **Date** : 2026-12-27

* **Auteur** : Athmane Mokraoui

* **Modèle architectural** : harmonisation multi-langues inspirée des transducteurs **turciques** d'Apertium (\~20 FST sur un jeu de balises partagé, support biscriptal sans duplication lexicale), couplée à **`CG-3`** (modèle celtique pour les mutations initiales) et à `preferences.xml` (modèle occitan/norvégien pour les variantes *internes* d'une même langue).

## 1. Principes communs

1. **Un dépôt ISO 639-3 par langue** : *Tamazight* est une **famille** (jamais un parent traduisible via `_variante`). Chaque langue dispose de son propre paquet (`apertium-kab`, `apertium-zgh`, `apertium-shi`, `apertium-shy`, `apertium-rif`, `apertium-tzm`, etc.).

2. **Variantes internes uniquement via `@variante`** : réservé aux variations orthographiques ou régionales à l'intérieur d'une même langue (ex. `kab` standard vs `kab@clas`), jamais entre langues distinctes.

3. **Un seul cœur morphologique par langue (biscriptal)** : pour les langues écrites en plusieurs alphabets (ex. **néo-tifinagh** et **latin** pour `zgh` et `shi`), un unique lexique + `.twol` est couplé à un transducteur de translittération plutôt que dupliqué en deux dictionnaires.

4. **Balises canoniques Apertium en priorité** : chaque symbole doit correspondre aux conventions `<sdefs>` existantes d'Apertium avant d'introduire un trait spécifique à l'amazigh.

## 2. Catégories grammaticales (POS)

| Balise | Catégorie | Emploi / Notes | 
| ----- | ----- | ----- | 
| `<n>` | Nom commun | Inclut collectif, nom d'unité, *masdar* et nom d'agent | 
| `<np>` | Nom propre | Sous-types `<ant>` (anthroponyme), `<top>` (toponyme), `<org>`, `<al>` | 
| `<vblex>` | Verbe lexical | Verbes d'action (`<actv>`) et d'état (`<stat>`) | 
| `<aux>` | Auxiliaire / copule | Copule prédicative `d` (séparée de `<cnjcoo>` et `<part>`) | 
| `<adj>` | Adjectif | Adjectifs qualificatifs distincts des `<vblex><stat>` | 
| `<adv>` | Adverbe | Adverbes de temps, lieu, manière, quantité | 
| `<prn>` | Pronom | Indépendants (`<tn>`/`<subj>`), démonstratifs, interrogatifs, clitiques (`<do>`, `<io>`, `<pos>`) | 
| `<det>` | Déterminant | Démonstratifs (`<dem>`), indéfinis (`<ind>`), possessifs (`<pos>`) | 
| `<pr>` | Préposition | `deg`, `seg`/`si`, `ɣer`, `ɣef`, `s`, `n`, `ar`, `mebla`, `ger`, `zdat`, `ddaw`, `nnig`, etc. | 
| `<num>` | Numéral | Cardinaux (`yiwen`/`yiwet`, `sin`/`snat`, etc.) et ordinaux (`<ord>`) | 
| `<cnjcoo>` | Conjonction de coordination | `d` coordination, `neɣ`, `maca`, `acku` (selon analyse) | 
| `<cnjsub>` | Conjonction de subordination | `mi`, `imi`, `ma`, `akken`, `xas`, `ar` conjonction | 
| `<part>` | Particule | Préverbales (`ad`, `la`, `ara`), négation (`ur`/`ara`), vocatif (`a`), directionnels (`<dir>`) | 
| `<ij>` | Interjection | Salutations, exclamations | 
| `<sent>` / `<cm>` | Ponctuation | Fin de phrase / virgule | 

## 3. Schémas morphologiques canoniques

### 3.1 Nom (`<n>`)

`lemme<n><genre><nombre><état>[<prn><pos>]`

* **Genre** : `<m>` (masculin) | `<f>` (féminin) | `<mf>` (épicène, si attesté)

* **Nombre** : `<sg>` (singulier) | `<pl>` (pluriel) | `<sp>` (singulier/pluriel identiques)

* **État** : `<el>` (état libre, *addad ilelli*, valeur par défaut) | `<ann>` (état d'annexion, *addad amaruz*)

* **Possessif nominal (optionnel)** : placé **après** l'état d'annexion (`<ann><prn><pos>`, aligné sur `apertium-kab.kab.lexd` où `<ann><px>` est attesté `16` fois contre `0` pour `<px><ann>`, ex. `ameltaɣ<n><m><pl><ann><px><p3><sg>:yimeltaɣen-is` en `v0.5.x`).

* **Optionnel (classes lexicales internes, non exposées en sortie bilingue)** : invariabilité (`N_INV`), alternances (`N_M_WA`, `N_M_ALT`), collectif (`<coll>`).

Exemples :

* `axxam<n><m><sg><el>` → *axxam* | `axxam<n><m><sg><ann>` → *uxxam*

* `tameṭṭut<n><f><sg><el>` → *tameṭṭut* | `tameṭṭut<n><f><sg><ann>` → *tmeṭṭut*

### 3.2 Verbe (`<vblex>`)

`lemme<vblex><type><thème><pers><nb><genre>` *(en mode impératif : `<imp><pers><nb><genre>` ; aligné sur l'ordre majoritaire d'`apertium-kab@cee2dba` : 50 413 lignes `<p3><sg><f>` contre 13)*

* **Type** : `<actv>` (verbe d'action) | `<stat>` (verbe d'état, *imyagen n tɣara*)

* **Thème / mode** :

  * `<pret>` : prétérit affirmatif

  * `<pret_neg>` : prétérit négatif (employé sous `ur … ara`)

  * `<aor>` : aoriste simple (employé avec `ad` et à l'impératif morphologique)

  * `<impf>` : aoriste intensif (habituel / progressif)

  * `<imp>` : impératif (`p2`)

  * `<pp>` : participe (`<pp><neg>` pour le participe négatif `n-…-n` sans `y-`, **après** renommage de l'ancien `<neg>` en `<pret_neg>`)

* **Personne** : `<p1>` | `<p2>` | `<p3>`

* **Nombre** : `<sg>` | `<pl>`

* **Genre** : `<m>` | `<f>` | `<mf>` *(pour `p1.sg`, `p1.pl`, `p2.sg` selon la langue)*

* **Dérivation (optionnel)** : `<caus>` (causatif `s-`/`ss-`), `<pass>` (passif `ttw-`/`ttu-`), `<recip>` (réciproque `m-`/`n-`).

### 3.3 Pronoms et clitiques (`<prn>`, `<part>`)

* **Objet direct (DO)** : `<prn><do><pers><nb><genre>` (ex. `-t` → `p3.sg.m`, `-tt` → `p3.sg.f`, `-k` → `p2.sg.m`)

* **Objet indirect (IO)** : `<prn><io><pers><nb><genre>` (ex. `-as` → `p3.sg.mf`, `-ak` → `p2.sg.m`)

* **Possessif nominal** : `<prn><pos><pers><nb><genre>` (ex. `-iw`, `-ik`, `-im`, `-is`/`-s`, `-nneɣ`, `-nwen`, `-nsen`)

* **Directionnels** :

  * Ventif (`-d` / `-id`) : `<part><dir><prox>` *(proche / vers le locuteur)*

  * Andatif (`-n` / `-in`) : `<part><dir><dist>` *(éloigné / loin du locuteur)*

* **Préverbaux / négation** : `ad` (`<part><fut>` ou `<part>`), `la` (`<part><prog>`), `ur` (`<part><neg>`), `ara` (`<part><neg>` ou `<rel>` selon `CG-3`).

## 4. Règles d'accord inter-langues (pour `kab`, `zgh`, `shi`, `shy`, `rif`, `tzm`)

1. **Ordre fixe des balises** : pour les verbes, toujours **`POS → type → thème/mode → personne → nombre → genre`** (ex. `<vblex><actv><pret><p3><sg><f>`, aligné sur `apertium-kab@cee2dba`) ; pour les noms, **`POS → genre → nombre → état [→ possessif]`** (ex. `<n><f><sg><ann>` ou `<n><m><pl><ann><prn><pos><p3><sg>`). Un ordre identique permet de partager des règles `CG-3` et des patrons `.rtx` entre paires amazighes (`kab-shy`, `kab-shi`, `zgh-shi`, etc.).

2. **Séparation analyse / génération** : les balises internes utilisées pour piloter `.twol` (ex. `N_INV`, `N_M_WA`, `V_PREF_I`, `[+C]`) restent **internes à `.lexd`/`.twol`** et ne fuient jamais vers le dictionnaire bilingue.

3. **Marquage systématique de `<el>`/`<ann>`** : indispensable dans toute langue amazighe du Nord pour réutiliser `CG-3` (`pregen.rlx`) et Pology.

4. **Gestion de l'écriture (néo-tifinagh ↔ latin)** :

   * Le lemme interne de référence peut être conservé en latin canonique UTF-8 NFC (ou en néo-tifinagh Unicode IRCAM pour `zgh` selon la préférence du dépôt), avec un **transducteur de translittération sans perte hors casse** pour l'analyse/génération dans l'autre script.

   * **Rejet strict des faux-amis** dans les entrées latines normalisées : `γ` grec → `ɣ` (U+0263), `ε` grec → `ɛ` (U+025B), `ğ` turc (U+011F) ≠ `ǧ` (U+01E7).

   * **Labiovélarisation (`ʷ`, U+02B7)** : dans les langues qui l'utilisent (ex. `shi_Latn`, `zgh_Latn`), `˚`/`°` se normalise en `ʷ`. En revanche, en **génération normative `kab_Latn`** (33 lettres canoniques alignées sur la *Spécification de collation kabyle v0.8*), `ʷ`, `˚` et `°` sont rejetés et signalés ; la spec de collation les traite uniquement en entrée arbitraire (variante tertiaire provisoire de `w`).

## 5. Table de correspondance `apertium-kab` (`v0.5.x` → `amazigh-tagset-v1`)

| `apertium-kab` (`v0.5.x`) | `amazigh-tagset-v1` (`v0.6+`) | Action de migration | 
| ----- | ----- | ----- | 
| `<past>` | `<pret>` | Renommage direct | 
| `<neg>` *(1 150 lemmes / 16 169 lignes)* | `<pret_neg>` | **Étape 1** : renommer d'abord l'ancien `<neg>` en `<pret_neg>` ; **Étape 2** : réemployer `<neg>` pour la négation seule (`<part><neg>`, `<pp><neg>`), jamais comme thème verbal | 
| `<prs>` | `<aor>` | Renommage direct | 
| `<impf>` | `<impf>` | Conservé | 
| `<pprs>` | `<pp>` | Renommage direct | 
| `<prt>` | `<part>` / `<aux>` | Séparer les particules de la copule `d` | 
| `<prn><obj>` | `<prn><do>` | Renommage direct | 
| `<prn><iobj>` | `<prn><io>` | Renommage direct (attesté dans `kab.lexd`, ex. `efk<vblex><impf><p3><sg><m><prn><iobj><p3><pl>:yettak-asen`) | 
| `<dir>` | `<part><dir>` (+ `<prox>`/`<dist>`) | `<prox>` / `<dist>` déjà présents sur `cee2dba` (séparation ventif / andatif) | 
| `<dem>` | `<det><dem>` ou `<prn><dem>` | Selon fonction syntaxique (`CG-3`) | 
| `<px>` | `<prn><pos>` | Renommage direct (conserver l'ordre `<ann><pos>`) | 
| *(non marqué)* | `<el>` / `<ann>` | Ajout sur `<n>` (`<el>` par défaut) | 
| *(non marqué)* | `<actv>` / `<stat>` | Ajout sur `<vblex>` via `dev/themes.tsv` | 

## 6. Checklist avant d'ouvrir un nouveau dépôt `apertium-<iso>`

* \[ \] Code **ISO 639-3** vérifié (`shy`, `shi`, `zgh`, `rif`, `tzm`, etc.).

* \[ \] Copie du fichier `dev/tags.tsv` alignée sur `amazigh-tagset-v1`.

* \[ \] Choix du **script principal** et, si biscriptal (`zgh`, `shi`), transducteur **tifinagh ↔ latin** branché avant duplication de lexique.

* \[ \] Squelette minimal `tests/pairs.tsv` + tests de régression : **≥ 2 positifs + 1 négatif** pour l'état d'annexion, les 4 thèmes verbaux, et les clitiques (`IO + DO + [DIR]`).

* \[ \] Séparation claire **`[EN PLACE]`** vs **`[PRÉVU]`** dans le README et la spec du dépôt.

## 7. Couche d'écriture (`ISO 15924`) & contrat biscriptal (`Latn ↔ Tfng`)

Afin d'éviter les confusions d'étiquetage entre langues et écritures (comme `tzm_Tfng` utilisé à tort pour `zgh_Tfng` dans les premières versions de NLLB-Seed/FLORES+), **chaque langue déclare explicitement son code ISO 639-3 et son script par défaut** :

| Langue | Code par défaut | Mode biscriptal optionnel | Note d'usage | 
| ----- | ----- | ----- | ----- | 
| Kabyle | **`kab_Latn`** | `kab_Tfng` *(futur / optionnel)* | Norme courante en latin UTF-8 NFC ; tifinagh activable par transducteur sans dupliquer le lexique | 
| Amazighe standard marocain | **`zgh_Tfng`** | `zgh_Latn` *(optionnel)* | Standard IRCAM en néo-tifinagh (Wikipédia `zgh`, FLORES+/OLDI Seed) | 
| Chleuh / Tachelhit | **`shi_Latn`** / **`shi_Tfng`** | *bidirectionnel* | Ressources publiques déjà actives dans les deux écritures | 
| Rifain / Tarifit | **`rif_Latn`** | `rif_Tfng` *(optionnel)* | Usages écrits principalement latins en ligne et en diaspora | 
| Chaoui / Tachawit | **`shy_Latn`** | `shy_Tfng` *(optionnel)* | Très proche de `kab` ; idéal pour un hub `kab-shy` | 

### Contrat minimal du transducteur `Latn ↔ Tfng` (`HFST` / `.twol` / `.xfscript`)

1. **Un seul cœur morphologique** par langue (`lexd` + `.twol` + `CG-3`) ; le script est branché en entrée (`automorf`) et en sortie (`autogen`) via `modes.xml`.

2. **Labialisation** : `ⴳⵯ` ↔ `gʷ` (ou `gw`), `ⴽⵯ` ↔ `kʷ` (ou `kw`) pour les langues qui notent la labiovélarisation (`shi`, `zgh`) ; non applicable à la génération normative `kab_Latn`.

3. **Distinctions sensibles** : `ⵛ`/`c`, `ⵞ`/`č`, `ⵊ`/`j`, `ⴵ`/`ǧ` selon la convention de chaque langue (`kab` vs `zgh`).

4. **Casse** : le tifinagh étant unicaméral, la conversion `Tfng → Latn` doit ignorer la casse en analyse et préserver les noms propres / majuscules de phrase.

5. **Clitiques & tirets** : préserver le séparateur `-` (ex. `ⴰⵡⵉ-ⵢⴰⵙ-ⵜ-ⵉⴷ` ↔ `awi-yas-t-id`).

6. **Schwa `ⴻ`** : `ⴻ` ↔ `e` explicite en `zgh` ; tolérance configurable en analyse selon les habitudes du corpus.

## 8. État synthétique des corpus ouverts (aide à la priorisation)

| Langue | Corpus / ressources publics notables | Intérêt pour un prochain dépôt Apertium | 
| ----- | ----- | ----- | 
| **Kabyle (`kab`)** | `taqbaylit/*` (verbes, Hunspell, Tatoeba, TM/Weblate), Wikipédia, `Tamazight-NLP` | **Référence active** (`apertium-kab` / `apertium-kab-eng`) | 
| **Amazighe standard marocain (`zgh`)** | **FLORES+ / OLDI Seed corrigés 2025** (`997` dev, `1 012` devtest, `6 193` Seed), `Tamazight-NLP/IRCAM-CORPUS`, `ircam-conjugations`, `ircam-dglai`, `BSC-LT/MULTI_corpus`, Wikipédia `zgh` | **Très fort** (benchmarks propres + tables de conjugaison) | 
| **Chleuh / Tachelhit (`shi`)** | `Tashelhit-Tifinagh-Latin-Parallel-Tatoeba-Dataset` (`44.1k`), `English-Tashlhit-Dictionary` (`58.8k`), `mt560` (`15.3k`), **DATASHI** (2026), `Pontoon` / `translatewiki`, Wikipédia `shi` | **En place** (`apertium-shi` : `50,94 %`, `103/103` tests ; hub `apertium-kab-shi` : `58/58` bout en bout, en ligne sur Render) | 
| **Rifain / Tarifit (`rif`)** | `tarifit-spanish-public-services`, `tarifit-catalan-public-services`, `tarifit-pbc-corpus`, Tatoeba, Wikipédia `rif` | **Moyen / émergent** (petits bitextes ciblés, bon test `.twol`) | 
| **Chaoui / Tachawit (`shy`)** | Tatoeba (`shy`), Lingua Libre, Wikipédia `shy` | **Faible en volume**, mais **meilleure proximité** avec `kab` pour un hub `kab-shy` | 
