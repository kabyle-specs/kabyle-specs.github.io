# Spécification d'implémentation — Apertium Kabyle (`apertium-kab` & `apertium-kab-eng`)

* **Version** : `0.5.2` (consolidation linguistique et technique, livrable sur le jeu de balises actuel)
* **Date** : 2026-12-15
* **Auteur** : Athmane Mokraoui
* **Statut** : `CANDIDATE`
* **Références associées (`kabyle-specs.github.io`)** :
  * *Kabyle Nominal State Opposition (Addad Ilelli vs Addad Amaruz)*
  * *Kabyle Pronouns and Clitics*
  * *Kabyle Verb Conjugator Specification*
  * *Kabyle Negation Specification*
  * *Kabyle Latin Orthography & Character Normalization*
  * *Kabyle Hunspell Dictionary Architecture*

## 1. Principes directeurs et conventions

1. **Principe d'or (zéro invention)** : aucune forme fléchie, variante ou règle ne doit être inventée pour contourner une contrainte logicielle. Toute forme ajoutée doit s'appuyer sur une source linguistique ou un corpus vérifié.
2. **Thèmes verbaux explicites (`dev/themes.tsv`)** : les radicaux des 4 thèmes aspectuels ne sont jamais devinés automatiquement ; chaque verbe déclare ses thèmes attestés dans `dev/themes.tsv`.
3. **Automatiser le tronc commun, bloquer les exceptions** : toute règle générative ou syntaxique s'applique par défaut aux classes régulières et est explicitement bloquée par balise sur les exceptions (noms invariables, sous-classe `wa-`, verbes à préfixe `i-`, expressions figées).
4. **Orthographe canonique et clitiques** :
   * Encodage UTF-8 NFC strict (33 lettres latines canoniques ; rejet des faux-amis tels que `γ` grec pour `ɣ`, `ε` grec pour `ɛ`, `˚`/`°` pour `ʷ`).
   * En génération, les clitiques sont **toujours** séparés par un trait d'union (`beqqu-as-d`, `awi-yas-t-id`), jamais collés sans tiret.
   * La tolérance aux saisies informelles (`gh`, `3`, `γ`, `ε`) est isolée dans un mode d'analyse dédié (`kab-norm`) et ne pollue pas le pipeline normatif principal.
5. **Validation continue (`make test`)** : toute modification de `apertium-kab.kab.lexd`, `.twol` ou `.rlx` doit passer `tests/run.py`, `apertium-regtest` et `testvoc` avec zéro échec.

## 2. Structure des fichiers du dépôt (`v0.5.2`)

| Fichier / Dossier | Rôle | Statut cible `v0.5.2` |
| ----- | ----- | ----- |
| `apertium-kab.kab.lexd` | Morphologie et lexique monolingue (`N_INV`, `N_M_WA`, `V_PREF_I`, thèmes) | Actif |
| `apertium-kab.kab.twol` | Morphophonologie (état d'annexion, épenthèse `e`, apophonie, clitiques) | Actif (résout D-03) |
| `apertium-kab.kab.rlx` | Règles de désambiguïsation CG-3 | Actif (résout D-02) |
| `apertium-kab.kab.lsx` | Segmentation / recollage des sous-tokens clitiques (`+`) | Actif pour transfert bilingue |
| `kab.preferences.xml` / `*.genprefs.rlx` | Préférences de génération (norme par défaut vs variantes) | Modèle `apertium-oci` |
| `dev/tags.tsv` | Registre des balises `<sdefs>` | Jeu actuel figé pour `v0.5.2` (migration en `v0.6`) |
| `dev/themes.tsv` | Table des thèmes verbaux explicites | Alimenté depuis `kabyle-verbs` |
| `kab-eng.dix` | Dictionnaire bilingue `apertium-kab-eng` (MWE prioritaires) | Enrichi depuis Tatoeba + TM/Weblate |
| `apertium-kab-eng.kab-eng.lsx` / `.eng-kab.lsx` | Séquences discontinues (`ur … ara`, *phrasal verbs*) | `apertium-separable` (`lsx-proc`) |
| `apertium-kab-eng.kab-eng.lrx` / `.eng-kab.v.lrx` | Sélection lexicale contextuelle + préférences (`-m`) | `apertium-lex-tools` |
| `apertium-kab-eng.kab-eng.t1x` | Règles de transfert structurel + négation + génitif | Actif |
| `*.biprefs.rlx` | Préférences lexicales bilingues (variantes régionales) | Modèle `apertium-oci` |
| `modes.xml` | Définition des modes (`kab-eng`, `eng-kab`, `kab-norm`, variantes) | Élagage HFST |
| `tests/` | `pairs.tsv`, `run.py`, `run_extra.py`, split gelé & contre-exemples | Obligatoire en CI |

## 3. Jeu de balises (`<sdefs>`) — Stratégie `v0.5.2` vs `v0.6`

Afin de ne pas bloquer les gains de couverture de la `v0.5.2`, **le jeu de balises actuel du dépôt est conservé pour la `v0.5.2`** (`<past>`, `<neg>`, `<prs>`, `<impf>`, `<prt>`, `<pprs>`, `<prn><obj>`, `<iobj>`, `<dir>`, `<dem>`, `<px>`). La normalisation complète du jeu de balises est planifiée en chantier dédié pour la **`v0.6`** selon la table de correspondance ci-dessous.

### 3.1 Catégories et traits cibles (`v0.6`)

* **Catégories** : `<n>`, `<np>` (`<ant>`, `<top>`), `<vblex>`, `<adj>`, `<adv>`, `<prn>`, `<pr>`, `<det>`, `<num>`, `<cnjcoo>`, `<cnjsub>`, `<aux>` (copule `d`), `<part>` (particule préverbale, négative, directionnelle), `<ij>`, `<sent>` / `<cm>`.
* **Nom (`<n>`)** : `lemme<n><genre><nombre><état>` (`<m>`/`<f>`, `<sg>`/`<pl>`, `<el>`/`<ann>`).
* **Verbe (`<vblex>`)** : `lemme<vblex><type><thème><pers><genre><nb>` (`<actv>`/`<stat>`, `<pret>`/`<pret_neg>`/`<aor>`/`<impf>`/`<imp>`/`<pp>`).

### 3.2 Table de migration prévue pour la `v0.6`

| Balise actuelle (`v0.5.2`) | Balise cible (`v0.6`) | Portée / Note de migration |
| ----- | ----- | ----- |
| `<past>` | `<pret>` | Prétérit affirmatif (direct, sans inspection contextuelle) |
| `<neg>` *(2 216 entrées verbales)* | `<pret_neg>` | Prétérit négatif |
| `<prs>` | `<aor>` | Aoriste simple (`<impf>` existe déjà dans le dépôt) |
| `<pprs>` | `<pp>` | Participe |
| `<prt>` | `<part>` / `<aux>` | Séparer les particules (`ad`, `ur`, `ara`, `-d`) de la copule `d` |
| `<prn><obj>` | `<prn><do>` | Clitique objet direct |
| `<iobj>` | `<prn><io>` | Clitique objet indirect |
| `<dir>` | `<part><dir>` | Particule directionnelle (`-d`/`-id`, `-n`/`-in`) |
| `<dem>` | `<det><dem>` | Déterminant / pronom démonstratif |
| `<px>` | `<prn><pos>` | Possessif nominal |
| *(état non marqué)* | `<el>` / `<ann>` | Ajout sur `<n>` ; `<el>` par défaut |
| *(aspect non marqué)* | `<actv>` / `<stat>` | Ajout sur `<vblex>` selon `dev/themes.tsv` |

## 4. État libre (`<el>`) vs État d'annexion (`<ann>`) — Résolution D-03

Chaque nom variable est enregistré sous **un seul lemme** (forme de citation à l'état libre). La forme d'annexion est générée via `lexd` + `twol`.

### 4.1 Mutations des noms masculins (`EL → EA`)

| Initiale EL | Classe / Contexte | Mutation standard | Variante classique / dialectale | Exemples |
| ----- | ----- | ----- | ----- | ----- |
| `a-` | `a + CC...` (groupe ou géminée) | `u-` | `we-` | *axxam* → *uxxam / wexxam* ; *aqcic* → *uqcic / weqcic* |
| `a-` | `a + CVC...` (consonne simple + voyelle pleine) | `u-` | `u-` | *adrar* → *udrar* ; *afus* → *ufus* |
| `a-` | **Sous-classe lexicale `N_M_WA`** (marquée mot par mot dans `.lexd`) | `wa-` | `wa-` | *aman* → *waman* ; *awal* → *wawal* |
| `a-` | **Sous-classe `N_M_ALT`** (alternance lexicale attestée) | `u-` / `wa-` | `we-` / `u-` | *argaz* → *urgaz / wergaz* |
| `i-` | `i + CV...` | `yi-` | `yi-` | *isem* → *yisem* ; *izem* → *yizem* |
| `i-` | `i + CC...` | `yi-` | `ye-` | *ixxamen* → *yixxamen / yexxamen* |
| `u-` | Tous contextes | `wu-` | `wu-` | *ul* → *wul* ; *uccen* → *wuccen* |

### 4.2 Mutations des noms féminins (`EL → EA`)

| Préfixe EL | Contexte phonologique | Mutation | Exemples |
| ----- | ----- | ----- | ----- |
| `ta-` | `ta + C1V...` (consonne simple + voyelle) | `t-` | *tamurt* → *tmurt* ; *tameṭṭut* → *tmeṭṭut* |
| `ta-` | `ta + C1C2...` (géminée ou groupe lourd) | `te-` | *taqcict* → *teqcict* ; *tagrest* → *tegrest* |
| `ti-` | `ti + C1V...` | `t-` | *tilelli* → *tlelli* ; *tilawin* → *tlawin* |
| `ti-` | `ti + C1C2...` | `te-` | *tixxamin* → *texxamin* ; *tislit* → *teslit* |
| `tu-` | Tous contextes | `tu-` (invariable) | *tudert* → *tudert* ; *tullas* → *tullas* |

### 4.3 Noms invariables (classe `N_INV` dans `lexd`, protégée de `.twol`)

* Termes de parenté sans voyelle initiale : `baba`, `yemma`, `gma`.
* Initiales consonantiques : `fad`, `laẓ`, `seksu`.
* Noms en `ta-` constante : `tala`, `tama`.
* Emprunts avec article figé (`l-`, `ṣ-`, `ṭ-`, `s-`) : `lweqt`, `ṭṭabla`, `ssuq`.
* Classe fermée féminine invariable en `ta-` : `taddart`, `tafat` (*n tafat*), `tasa`, `tadimt`, `taddart`, `tasga`.

## 5. Morphologie verbale (4 thèmes, accord, voyelle neutre) — Résolution D-04

### 5.1 Les 4 thèmes aspectuels (`dev/themes.tsv`)

1. **Prétérit affirmatif** (`<past>` en `v0.5.2`, `<pret>` en `v0.6`)
2. **Prétérit négatif** (`<neg>` en `v0.5.2`, `<pret_neg>` en `v0.6`) : employé dans `ur + [Prét. Nég.] + ara`
3. **Aoriste simple** (`<prs>` en `v0.5.2`, `<aor>` en `v0.6`) : employé avec `ad` (`ad + [Aor.]`) et au futur négatif avec `ad` (`ur + ad + [Aor.] + ara`)
4. **Aoriste intensif** (`<impf>`) : employé à l'habituel/progressif et dans `ur + [Aor. Int.] + ara`

### 5.2 Accord sujet des verbes d'action (`<actv>`) et règle des préfixes (`y-` / `ye-` / `i-`)

Pour les verbes réguliers (non marqués), les préfixes personnels `3sg.M`, `2sg`/`3sg.F`/`2pl`, `1pl` sont déterminés dans `.twol` par l'attaque du thème verbal :

| Début du thème | `3sg.M` | `2sg` / `3sg.F` / `2pl` | `1pl` | Exemples |
| ----- | ----- | ----- | ----- | ----- |
| **Voyelle** (`V...`) | `y-` | `t-` | `n-` | *yufeg*, *tufeg*, *nufeg*, *yura* |
| **Deux consonnes ou géminée** (`CC...`, non marqués) | `ye-` | `te-` | `ne-` | *yekcem*, *tekcem*, *nekcem*, *yenna*, *yečča*, *yeffeɣ* |
| **Consonne + voyelle** (`CV...`) | `i-` | `t-` | `n-` | *ad iruḥ*, *ad truḥeḍ*, *ad nruḥ* |

* **Exceptions lexicales en `i-` (`V_PREF_I` dans `.lexd`)** : une classe fermée de verbes à attaque `CC...` prenant `i-` au lieu de `ye-` (*irwi*, *izmer*, *imɣur*) est marquée explicitement dans `.lexd` et exclue de l'épenthèse `ye-`.

Tableau complet des désinences (`1sg` / `2sg` avec apophonie `-a → -i` au prétérit : `bna → bniɣ`, `tebniḍ`) :
* `1sg` : `∅ … -eɣ` | `2sg` : `t-/te- … -eḍ` | `3sg.M` : `y-/ye-/i- … ∅` | `3sg.F` : `t-/te- … ∅`
* `1pl` : `n-/ne- … ∅` | `2pl.M` : `t-/te- … -em` | `2pl.F` : `t-/te- … -emt` | `3pl.M` : `∅ … -en` | `3pl.F` : `∅ … -ent`

* **Impératif (`<imp>`)** :
  * `2sg` = `thème` (*ruḥ*, *awi*)
  * `2pl.M` = `thème + -et` (ou `-t` après voyelle : *ruḥet*, *awit*)
  * `2pl.F` = `thème + -emt` (ou `-mt` après voyelle : *ruḥemt*, *awimt*)
  * (Sur l'aoriste pour l'impératif simple, sur `<impf>` pour l'impératif intensif.)
* **Participe (`<pprs>` / `<pp>`)** :
  * Affirmatif = `forme 3sg.M + -n` (`yuran`, `yarun`, `yettarun`).
  * Négatif = `n- + thème (<neg> ou <impf>) + -n` **sans préfixe `y-`** (`ur nurin`, `ur nettarun`).

### 5.3 Verbes d'état (`<stat>`, *imyagen n tɣara*)

* Aux deux aoristes : conjugaison identique aux verbes d'action.
* Au prétérit : **zéro préfixe personnel** et uniquement 5 suffixes :
  * `1sg`: `-eɣ` | `2sg`: `-eḍ` | `3sg.M`: `-∅` | `3sg.F`: `-et` | `1pl/2pl/3pl`: `-it`
* **Contraintes obligatoires** : pas d'apophonie `-a → -i` (`ggami → ggumaɣ`) et maintien strict de la consonne géminée finale devant `-eɣ` (`mellul → melluleɣ`, jamais `*melluɣ`).

## 6. Pronoms, clitiques et allomorphie (`.lexd`, `.twol`, `.lsx`)

### 6.1 Ordre canonique

* **Enclise (indicatif sans particule préverbale)** : `Verbe + IO + DO + [DIR]` (ex. `fkan-as-t-id`, `beqqu-as-d`).
* **Impératif (norme de génération)** : `Verbe_Imp + IO + DO + [DIR]` (ex. `awi-yas-t-id`, `efk-as-t-id`). L'ordre inverse `DO + IO` n'est pas généré par défaut.
* **Proclise (après `ad`, `i`, `ur`/`wer`, `ara`, `la`, `mi`, `ay`, `imi`)** : `Particule + IO + DO + [DIR] + Verbe` (ex. `ad ak-t-id-yini`).
* **Exceptions écartées** : les 3 inversions disputées à l'indicatif (`fukken-t-ak`, `ttaran-t-as`, `ɣlin-t-ak`) ne sont pas généralisées en règle.

### 6.2 Inventaire des clitiques pronominaux et directionnels

| Trait | DO (enclitique / proclitique) | IO (enclitique / proclitique) | Possessif nominal |
| ----- | ----- | ----- | ----- |
| `1sg` | `-iyi` / `-yi` (`yi-`) | `-iyi` / `-yi` (`yi-`) | `-iw` |
| `2sg.M` | `-k` (`k-`) | `-ak` (`ak-`) | `-ik` |
| `2sg.F` | `-kem` (`kem-`) | `-am` (`am-`) | `-im` |
| `3sg.M` | `-t` (`t-`) | `-as` (`as-`) | `-is` / `-s` |
| `3sg.F` | `-tt` (`tt-`) | `-as` (`as-`) | `-is` / `-s` |
| `1pl` | `-aɣ` (`aɣ-` / `ɣ-`) | `-aɣ` (`aɣ-` / `ɣ-`) | `-nneɣ` |
| `2pl.M` | `-ken` (`ken-`) | `-awen` (`awen-`) | `-nwen` |
| `2pl.F` | `-kent` (`kent-`) | `-akent` (`akent-`) | `-nkent` |
| `3pl.M` | `-ten` (`ten-`) | `-asen` (`asen-`) | `-nsen` |
| `3pl.F` | `-tent` (`tent-`) | `-asent` (`asent-`) | `-nsent` |
| `DIR` | Ventif : `-d` / `-id` | Andatif : `-n` / `-in` | — |

### 6.3 Règles d'allomorphie obligatoires dans `.twol`

1. **Directionnels : ventif (`-d` / `-id`) et andatif (`-n` / `-in`)** :
   * **`-id` / `-in`** uniquement après un **clitique d'objet direct (DO)** à finale consonantique (`-t-id`, `-t-in`, `-tt-id`, `-k-id`, `-k-in`, `-kem-id`, `-ken-id`, `-kent-id`, `-ten-id`, `-tent-id`, `ad t-id-yawi`). Le dépôt actuel contient **1 020 formes** à corriger (`255 *-t-d`, `255 *-k-d`, `255 *-t-n`, `255 *-k-n`) vers `-t-id`, `-k-id`, `-t-in`, `-k-in`.
   * **`-d` / `-n`** directement après le verbe (*yura-d*, *yeffeɣ-d*, *yekcem-d*, *iruḥ-n*), après un clitique **IO** (*beqqu-as-d*, *yenna-yas-d*), ou après un DO vocalique (`-yi-d`, `-yi-n`).
2. **Possessif 3sg `-s` / `-is`** : `-s` après voyelle ; `-is` dominant après consonne.
3. **Aphérèse `1pl`** : `aɣ` → `ɣ-` après particule préverbale (avec trait d'union en surface, à distinguer du suffixe sujet 1sg `-ɣ`).
4. **Épenthèse `[j]` sur `ak` / `am` / `as`** : interdite après consonne ; attestée après voyelle (`awi-yas-t-id`, `-yak` / `-yam` en analyse) ; la politique par défaut en génération évite toute épenthèse après consonne.

## 7. Règles CG-3 prioritaires (`apertium-kab.kab.rlx` — Résolution D-02)

1. **Désambiguïsation de `d`** :
   * `d` suivi d'un nom `<el>` → copule (`<aux>`)
   * `d` suivi d'un nom `<ann>` → coordination (`<cnjcoo>`)
   * **`d` devant un nom invariable (`N_INV`, où `<el>` = `<ann>`)** : la syntaxe locale ne suffit pas toujours à trancher. C'est le nom placé **après** `d` qui compte : *tin d yemma* (copule : « celle-là, c'est ma mère ») et *baba d yemma* (coordination : « mon père et ma mère ») ont tous deux un `N_INV` après `d`. **Choix par défaut** : sélectionner la **copule (`<aux>`) par défaut** devant `N_INV` en l'absence d'indice contextuel fort (énumération, verbe transitif précédent), documenter cette limite, et couvrir le cas par les tests *tin d yemma* (copule) et *baba d yemma* (coordination). Les coordinations de parenté figées (*baba d yemma*, *yemma d baba*) sont enregistrées comme expressions polylexicales dans `kab-eng.dix`, prioritaires sur ce défaut ; toute autre paire n'est ajoutée qu'après attestation.
2. **Désambiguïsation `<ann>` vs `<el>`** (notamment sur les noms invariables ou syncrétiques) :
   * Sélectionner `<ann>` après : sujet postverbal, `deg`, `seg`/`si`, `ɣer`, `ɣef`, `fell`, `s` instrumental, `ger`, `zdat`, `ddaw`, `nnig`, `n` génitif, `sin`/`snat` (et `n` après cardinaux > 2).
   * Sélectionner `<el>` après : objet direct postverbal, sujet préverbal topicalisé, copule `d`, `ar`, `qbel`, `mebla`, `amzun d`, vocatif `a`, et `s` directionnel.
3. **Désambiguïsation `ɣ-` vs `-ɣ`** : proclitique `1pl` si précédé d'une particule préverbale et suivi d'un tiret ; suffixe sujet `1sg` en finale de verbe.

## 8. Pipeline d'alimentation, transfert et élagage (`apertium-kab-eng`)

1. **Import monolingue (`apertium-kab`)** :
   * Noms, adjectifs, noms propres : conversion depuis `taqbaylit/hunspell-kab` (`po:`, `st:`, `is:`) + `taqbaylit/kabyle-toponyms` + `taqbaylit/kabyle-named-entities`, validés par fréquence sur `taqbaylit/tatoeba-kabyle-mono-cleaned`.
   * Verbes : croisement avec `taqbaylit/kabyle-verbs` pour peupler `dev/themes.tsv` avec des thèmes attestés uniquement.
2. **Dictionnaire bilingue et `.lrx` (`apertium-kab-eng`)** :
   * Extraction des paires fréquentes et entraînement de `apertium-lexical-training` (`fast_align` + `yasmet`) sur `taqbaylit/tatoeba-en-kab` (langue générale) et `taqbaylit/kabyle-english-TM` + `taqbaylit/weblate-kabyle` (vocabulaire logiciel), en excluant strictement le split de test gelé (§11.1).
3. **Transfert structurel initial (`.t1x`)** :
   * Réordonnancement VSO ↔ SVO, traitement de la négation discontinue `ur … ara`, accord et place des adjectifs, et restitution des pronoms clitiques (`IO`/`DO`/`DIR`).
4. **Calcul syntaxique de l'état d'annexion en génération (`eng → kab`) — Point de décision unique** :
   * `kab-eng.dix` reste sans état figé sur les noms.
   * **Point de décision unique** : `.t1x` attribue `<ann>` ou `<el>` sur les structures qu'il construit directement (sujet postverbal VSO, complément du génitif `n`, objet direct, sujet préverbal SVO) et laisse un état non résolu uniquement lorsque le contexte syntaxique dépend du mot précédent non encore inspecté ; le filet CG-3 pré-générateur (`cg-proc`) résout uniquement ces cas restants (avec repli `<el>` par défaut), sans dupliquer les listes de prépositions entre `.t1x` et `.rlx`.
5. **Élagage HFST de la paire** :
   * Le monolingue `apertium-kab` conserve une couverture maximale, tandis que la compilation de `apertium-kab-eng` élague les transducteurs avec les outils **HFST** sur le vocabulaire présent dans `kab-eng.dix`.

## 9. Préférences de variantes et normes de sortie (`genprefs.rlx`, `biprefs.rlx` & `.v.lrx`)

Sur le modèle d'`apertium-oci`, un seul cœur lexical et morphologique est conservé pour analyser toutes les variantes attestées sans perte de couverture, tandis que la norme de sortie est sélectionnée dynamiquement via `kab.preferences.xml` et les variables de flux (`VAR:...`) :

1. **Préférences de génération monolingues (`apertium-kab.kab.genprefs.rlx`)** :
   * **État d'annexion (`NORM-2010` vs `PHON-CLAS`)** : analyser `uxxam` et `wexxam`, `urgaz` et `wergaz`, `yixxamen` et `yexxamen`, tout en générant par défaut la norme `NORM-2010` (`uxxam`, `urgaz`, `yixxamen`) et en n'activant les formes classiques (`<v:clas>`) que si `VAR:phon_clas` est sélectionné.
   * **Allomorphie des clitiques** : tolérer `-yak` / `-yam` et `-went` en analyse, tout en générant les formes standard par défaut.
2. **Préférences lexicales bilingues (`apertium-kab-eng.eng-kab.biprefs.rlx`)** :
   * Permettre la cohabitation de variantes lexicales régionales (par exemple issues des corpus `bejaia` ou `bouira`) dans le même `kab-eng.dix`, en sélectionnant le lemme cible selon la préférence active (`VAR:...`) ou la norme standard par défaut.
3. **Sélection lexicale par préférences (`apertium-kab-eng.eng-kab.v.lrx` avec `lrx-proc -m`)** :
   * Séparer la désambiguïsation contextuelle (`.lrx` standard) des préférences stylistiques ou terminologiques (emprunt intégré vs néologisme amazigh) pilotées par `preferences.xml`.

## 10. Mécanismes avancés, `.lsx` et garde-fous anti-exceptions

### 10.1 Placement automatique des clitiques en génération
Le dictionnaire bilingue traduit séparément le verbe et ses pronoms. Le transfert (`.t1x` + `.lsx`) place automatiquement les clitiques en **proclise** devant le verbe si une particule préverbale est présente (`ad`, `ur`, `i`, `la`, `ara`, `mi`), et en **enclise `IO + DO + [DIR]`** à l'indicatif sans particule comme à l'impératif (`awi-yas-t-id`).

### 10.2 Bascule automatique de la négation (`ur … ara`) et `apertium-separable` (`.lsx`)
Sur une négation anglaise (`did not`, `does not`, `will not`), le transfert insère l'enveloppe discontinue `ur … ara`, attire les clitiques en proclise après `ur`, bascule le verbe vers le prétérit négatif (passé), l'aoriste intensif (présent/habituel) ou `ad` + aoriste (futur : `ur ad iruḥ ara`), et sélectionne le participe négatif (`ur n-[thème]-n`) dans les relatives. En analyse (`kab → eng`) et pour les *phrasal verbs* anglais (`eng → kab`), `lsx-proc` (`.lsx`) regroupe les séquences discontinues après `apertium-tagger` et `apertium-pretransfer`.

### 10.3 Pont `be + ADJ` ↔ Verbe d'état (`<stat>`)
La transformation automatique de `be + ADJ` anglais en verbe d'état kabyle (sans copule, avec conjugaison `<stat>` sans préfixe au prétérit) ne s'applique **que** lorsque l'entrée cible dans `kab-eng.dix` porte explicitement la balise `<stat>`.

### 10.4 Génitif automatique sur `N1 + N2`
La règle insérant `n` + `<ann>` sur deux noms anglais contigus (`N1 + N2 → N2 n N1<ann>`) ne s'exécute **qu'en dernier recours** : toute expression polylexicale (MWE) déjà enregistrée dans `kab-eng.dix` a priorité absolue.

### 10.5 Mode séparé de tolérance clavier (`kab-norm`)
Un mode distinct (`kab-norm`) accepte en entrée les graphies informelles (`gh`, `3`, `γ`, `ε`, absence de points souscrits) et régénère une sortie en kabyle latin canonique, isolé du mode normatif principal.

### 10.6 Discipline de tests en CI (`apertium-regtest`)
Toute nouvelle règle ajoutée dans `.t1x`, `.rlx`, `.lsx` ou `.twol` doit être accompagnée dans `tests/` d'au moins **2 phrases positives** et **1 contre-exemple négatif** (cas où la règle ne doit pas s'appliquer).

## 11. Critères de réussite de la version `0.5.2`

1. **Constitution et mesure d'un split de test gelé (`tests/frozen_test.tsv`)** :
   * Les **62,8 %** initiaux ayant été mesurés sur les 25 000 premières phrases, définir un split de test représentatif et gelé (échantillon aléatoire stratifié) et y **remesurer la baseline** avant toute nouvelle campagne d'ajout lexical.
   * **Exclusion du corpus déjà exploité** : les 25 000 premières phrases ayant servi à choisir des mots, le split gelé est tiré **hors de ces phrases**, après déduplication, et ne contient aucune phrase identique à l'une d'elles.
   * **Règle d'étanchéité stricte** : le split gelé sert **exclusivement à l'évaluation** et ne doit **jamais** être utilisé pour extraire des mots inconnus ou guider les ajouts lexicaux (qui doivent provenir uniquement du split d'entraînement/développement).
   * **Objectif `v0.5.2`** : atteindre **≥ 75 %** de couverture sur ce split gelé.
2. **Propreté de génération (`testvoc`)** : **0** erreur `#` (forme non générée), **0** erreur `@` (non traduite en bidix sur le split gelé), correction des **1 020 formes** directionnelles (`255 *-t-d`, `255 *-k-d`, `255 *-t-n`, `255 *-k-n`) vers `-t-id`, `-k-id`, `-t-in`, `-k-in`, suppression de la forme `*tfat` (*tafat* est invariable : *n tafat*), et **0** régression sur `tests/run.py`.
3. **Jeu de phrases de référence** : validation de bout en bout sur état d'annexion (`NORM-2010` + `N_INV` + `N_M_WA`), négation `ur … ara`, verbes d'état `<stat>`, clitiques doubles (`awi-yas-t-id`), épenthèse `ye-`/`te-`/`ne-` (`V` / `CC` / `CV` + `V_PREF_I`), et cas `d` + `N_INV` (*tin d yemma*, copule ; *baba d yemma*, coordination).

## 12. Feuille de route (`v0.6+`)

Les chantiers suivants sont volontairement sortis du périmètre `0.5.2` pour être traités dans une phase ultérieure :
* **Migration du jeu de balises (`v0.6`)** : exécution de la table de correspondance du §3.2 (`<past>` → `<pret>`, `<neg>` → `<pret_neg>`, `<prs>` → `<aor>`, `<pprs>` → `<pp>`, `<prt>` → `<part>`/`<aux>`, clitiques).
* **`apertium-anaphora` (`.arx`)** : résolution inter-phrases du *pro-drop* et du genre sur les possessifs/pronoms `3sg` (`-is`, `-as` → *he/she/it*, *his/her/its*).
* **`apertium-recursive` (`.rtx`)** : migration progressive des règles `.t1x` vers une grammaire syntagmatique pondérée (génitifs en chaîne, relatives imbriquées).
* **Parole et prosodie (`kab-ipa` / `Taqbaylit-ToBI`)** : génération phonétique exploitant les frontières morphologiques et géminées.
* **Couplage neuronal & hub inter-amazigh (`kab-shi`, `kab-rif`)** : vérification grammaticale via `hfst-ospell` + CG-3 et réutilisation du socle `lexd` + `twol`.
