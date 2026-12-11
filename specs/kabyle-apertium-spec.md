# Spécification d'implémentation Apertium pour le kabyle (`apertium-kab` & `apertium-kab-eng`)

- **Auteurs** : Athmane Mokraoui (boffire), locuteur natif kabyle, mainteneur des ressources NLP kabyles
- **Date** : 2026-12-11
- **Version** : 2026-12-11-draft
- **État** : `draft` — document normatif de référence pour `apertium-kab` et `apertium-kab-eng`
- **Cible** : Développeurs, linguistes computationnels, contributeurs Apertium, agents IA
- **Mots-clés** : kabyle, taqbaylit, apertium, morphologie, transfert, dictionnaire bilingue, standard apertium, anti-hallucination

---

## Résumé

Ce document fixe les règles techniques, orthographiques, morphosyntaxiques et méthodologiques que **tout contributeur humain ou agent IA** doit respecter pour développer et enrichir :
- [`apertium-kab`](https://github.com/athmanemokraoui/apertium-kab) : le module monolingue kabyle,
- [`apertium-kab-eng`](https://github.com/athmanemokraoui/apertium-kab-eng) : la paire de traduction bidirectionnelle kabyle–anglais.

Cette spécification aligne le kabyle sur les standards éprouvés des modules Apertium matures (gestion modulaire, post-générateur, préférences dialectales sans duplication, sous-lectures `+`, locutions séparables `.lsx`, *trimming* `lt-trim`, `apertium-regtest`, `testvoc`) tout en interdisant les hallucinations morphologiques et orthographiques.

---

## Motivation

Une paire Apertium fiable repose sur un contrat strict entre analyseur monolingue, désambiguïsation, dictionnaire bilingue et transfert structurel. Sans règles formelles :
- les agents IA inventent des formes fléchies kabyles par analogie mécanique (pluriels brisés, états d'annexion, thèmes verbaux erronés),
- l'orthographe kabyle est corrompue (perte de diacritiques, substitution par des homoglyphes grecs, confusion `x` / `ks`),
- des balises non déclarées ou des contournements dans le dictionnaire bilingue cassent la réutilisabilité du module `apertium-kab` pour d'autres futures paires (`kab-fra`, `kab-cat`, `kab-spa`, etc.).

---

## Périmètre

Ce document couvre :
- La séparation des responsabilités et l'architecture standard des fichiers dans `apertium-kab` et `apertium-kab-eng`.
- Les règles d'encodage Unicode, d'alphabet et d'orthographe kabyle.
- Les conventions de lemmatisation, de jeu d'étiquettes (`<sdefs>`) et de segmentation des clitiques/locutions.
- Le protocole strict d'ajout lexical et de gestion des variantes dialectales.
- Les exigences de désambiguïsation (`CG-3`), de sélection lexicale (`.lrx`) et de transfert (`T1X–T3X` / `RTX`).
- Les barrières de qualité obligatoires (`Quality Gates`) avant toute fusion (PR).

### Hors périmètre
- Les modifications du dépôt amont `apertium/apertium-eng` (qui doit être utilisé tel quel).
- La prise en charge de l'écriture néo-tifinagh (`kab_Tfng`) tant qu'elle n'est pas explicitement ouverte dans les dépôts.
- L'exposé théorique complet de la grammaire kabyle (traité dans la littérature linguistique de référence et les autres documents de `kabyle-specs`).

---

## Spécification

### 1. Architecture des dépôts et standards Apertium

#### 1.1 Séparation stricte entre module monolingue et paire

| Dépôt | Rôle | Contenu autorisé | Contenu interdit |
| :--- | :--- | :--- | :--- |
| **`apertium-kab`** | Module monolingue générique (`kab`), réutilisable pour toute paire future | Lexique kabyle, paradigmes morphologiques, post-générateur (`post-kab`), grammaire CG-3 (`.rlx`), préférences dialectales, tagger (`.prob`), tests monolingues | Traductions anglaises, lemmes anglais, règles de transfert bilingues (`.lrx`, `.t1x`–`.t3x`, `.rtx`) |
| **`apertium-kab-eng`** | Paire de traduction (`kab-eng` et `eng-kab`) | Dictionnaire bilingue (`kab-eng.dix`), locutions séparables (`.lsx`), sélection lexicale (`.lrx`), transfert (`.t1x`–`.t3x` / `.rtx`), préférences de paire, tests de paire (`apertium-regtest`, `testvoc`) | Paradigmes morphologiques kabyles/anglais complets, contournements de mots manquants par texte brut |

> **Règle d'or :** Si un mot kabyle manque lors d'un test de traduction dans `apertium-kab-eng`, il doit d'abord être ajouté, documenté et validé dans **`apertium-kab`**, puis relié dans **`apertium-kab-eng`**.

#### 1.2 Découpage interne standard (`apertium-kab`)
Conformément aux modules Apertium matures :
1. **Dictionnaire principal** (`apertium-kab.kab.dix` / `.metadix` ou `.lexd`+`.twol` selon le verrou d'architecture) : morphologie flexionnelle et lexique.
2. **Post-générateur** (`apertium-kab.post-kab.dix`) : ajustements orthographiques et phonétiques de surface *après* génération (élisions, assimilations de frontière telles que `ad + t-` → `a tt-`, gestion des tirets d'enclitiques). Ne jamais polluer les lemmes ou le `bidix` avec des phénomènes purement phonétiques de frontière de mots.
3. **Désambiguïsation** (`apertium-kab.kab.rlx`) : règles VISL CG-3 exécutées avant le tagger statistique (`kab.prob`).
4. **Variantes dialectales sans duplication** : Les variantes régionales ou orthographiques non canoniques ne doivent jamais entraîner la création d'un second dictionnaire. Elles doivent être gérées par :
   - la direction `LR` (accepté en analyse uniquement, normalisé en génération `RL`), et/ou
   - le système standard de préférences Apertium (`kab.preferences.xml` + `apertium-kab.kab.prefs.rlx` / `biprefs.rlx`).

#### 1.3 *Monodix Trimming* (`lt-trim`) dans `apertium-kab-eng`
`apertium-kab` doit rester complet et générique. Dans `apertium-kab-eng`, la chaîne de compilation utilise **`lt-trim`** pour tailler le dictionnaire d'analyse compilé selon les entrées présentes dans `apertium-kab-eng.kab-eng.dix`, afin d'éviter la fuite de symboles `@` non traduits lorsque le lexique monolingue devance le lexique bilingue.

---

### 2. Orthographe, encodage Unicode et norme graphémique (Zéro tolérance)

Les ressources Apertium kabyles suivent strictement la norme latine kabyle définie dans `kabyle-specs` (`kabyle-collation-spec.md`, `kabyle-color-specs.md`, `kabyle-hunspell-dictionary-spec.md`).

1. **Encodage** : UTF-8 sans BOM, normalisation **Unicode NFC** obligatoire dans tous les fichiers sources.
2. **Interdiction absolue des homoglyphes grecs** :
   - Utiliser `ɣ` (`U+0263` LATIN SMALL LETTER GAMMA) et `Ɣ` (`U+0194`) — **jamais** `γ` (`U+03B3`).
   - Utiliser `ɛ` (`U+025B` LATIN SMALL LETTER OPEN E) et `Ɛ` (`U+0190`) — **jamais** `ε` (`U+03B5`).
3. **Intégrité des diacritiques** : Les consonnes `č, ḍ, ǧ, ḥ, ṛ, ṣ, ṭ, ẓ` (et leurs majuscules) sont des graphèmes distincts. **Interdiction formelle** de supprimer un point souscrit ou un caron pour simplifier un paradigme ou une règle.
4. **Règles graphémiques strictes** :
   - `x` note exclusivement la fricative vélaire `/χ/` (ex. *axeddam*). Pour `/ks/`, écrire `ks` (ex. *taksi*, *Miksik*).
   - Les consonnes tendues/géminées s'écrivent par redoublement (`dd`, `tt`, `ww`, `yy`, `qq`, etc.) ; ne pas générer de graphies non standards (`ţ`, `ţţ`) en sortie canonique (`RL`).
5. **Trait d'union et clitiques** : Respecter la convention de segmentation adoptée dans le dépôt pour les enclitiques et particules (ex. `-d`, `-n`, `-as`, `-t`, `-ara` selon règle figée dans la section 3).

---

### 3. Conventions techniques, `<sdefs>` et lemmatisation

#### 3.0 Verrou d'implémentation (à aligner sur l'état du dépôt)
> **Note aux contributeurs et IA :** Avant toute modification, vérifier la configuration active dans `configure.ac`, `Makefile.am` et l'en-tête du dictionnaire. **Ne jamais changer un choix verrouillé sans décision explicite du mainteneur :**
> - **Moteur morphologique** : `[lttoolbox (.dix / .metadix)]` OU `[HFST (.lexd + .twol)]`
> - **Balises d'état nominal** : `[<el> / <ea>]` OU `[<abs> / <cst>]`
> - **Forme de citation verbale** : `[impératif 2sg / aoriste nu]` (ex. `aru`, `awi`, `kcem`)
> - **Moteur de transfert (`kab-eng`)** : `[chunking .t1x/.t2x/.t3x]` OU `[récursif .rtx]`

#### 3.1 Règles sur les symboles (`<sdefs>`)
1. **Standard Apertium** : Tous les symboles doivent suivre les conventions de `List_of_symbols` d'Apertium, en minuscules ASCII uniquement, sans espaces ni caractères spéciaux (`@`, `←`, etc.).
2. **Documentation inline obligatoire** : Chaque déclaration dans `<sdefs>` doit comporter un attribut descriptif `c="..."` (ex. `<sdef n="m" c="Masculine"/>`, `<sdef n="f" c="Feminine"/>`).
3. **Zéro invention de balises** : Aucun contributeur ni agent IA n'est autorisé à introduire un nouveau `<sdef>` dans un paradigme, un fichier `.rlx` ou un transfert sans validation préalable du mainteneur et ajout dans le `<sdefs>` de référence.
4. **Traçabilité UD** : Si des données proviennent d'un corpus Universal Dependencies kabyle, le mapping `UD ↔ Apertium` doit rester strictement bijectif sur les traits retenus.

#### 3.2 Lemmatisation canonique (Kabyle)
- **Nom (`<n>`)** : Singulier à l'état libre au genre lexical du mot (ex. `axxam<n><m><sg><...>`, `tamdint<n><f><sg><...>`). Les *pluriels tantum* prennent leur forme plurielle (ex. `aman<n><m><pl><...>`).
- **Nom propre (`<np>`)** : Sous-catégorie obligatoire : `<ant>` (anthroponyme), `<top>` (toponyme), `<org>` (organisation), `<al>` (autre).
- **Adjectif (`<adj>`)** : Masculin singulier à l'état libre (ex. `amellal<adj><m><sg><...>`, `azegzaw<adj><m><sg><...>`).
- **Verbe (`<vblex>`)** : Forme canonique de citation (aoriste / impératif 2sg, ex. `aru`, `awi`, `zger`). *Ne jamais lemmatiser sur l'inaccompli (`ttaru`) ni sur l'accompli (`yura`).*
  - Les verbes dérivés lexicalisés (factitif `s-`/`ss-`, réciproque `my-`/`m-`, passif `ttwa-`/`ttu-`) possèdent leurs propres entrées lexicales lorsqu'ils ont une traduction anglaise autonome (ex. `kcem` « entrer » vs `sekcem` « faire entrer / insérer »).
- **Prédicat / Copule / Particules** : Catégorisation explicite et stable (`<vbser>` / `<pr>` / `<adv>` / `<part>` selon `<sdefs>` verrouillés) pour les morphèmes grammaticaux à haute fréquence (`d`, `ad`, `ur`, `ara`, `la`/`a`, `n`, `deg`, `i`, `s`, `ɣef`).

#### 3.3 Traits obligatoires et sous-lectures (`+`)
1. **Noms et adjectifs** : `<cat>` + genre (`<m>` | `<f>` | `<mf>`) + nombre (`<sg>` | `<pl>` | `<sp>`) + état (`<el>`/`<ea>` ou `<abs>`/`<cst>`).
2. **Verbes** : `<vblex>` (+ valence `<tv>`/`<iv>` si activée) + aspect/mode (`<aor>`, `<pret>`, `<pret><neg>`, `<impf>`, `<imp>`, `<pp>`, etc.) + personne/genre/nombre (`<p1>`/`<p2>`/`<p3>`, `<m>`/`<f>` aux personnes marquées, `<sg>`/`<pl>`).
3. **Clitiques et contractions (`+`)** : Les formes agglutinées (verbe + pronoms objets directs/indirects + particule directionnelle `d`/`n`, préposition + pronom affixe, nom + possessif) doivent être analysées en **sous-lectures séparées par `+`** (traitées ensuite par `pretransfer` avant le `bidix`), plutôt qu'en entrées figées inanalysables.
4. **Locutions discontinues (`apertium-separable` / `.lsx`)** : Les constructions discontinues — notamment la négation kabyle `ur ... ara` et les verbes anglais à particules (*look ... up*, *turn ... off*) — doivent être modélisées via `.lsx` plutôt que par des contournements ad hoc dans le transfert.

#### 3.4 Compatibilité stricte avec `apertium-eng`
Dans `apertium-kab-eng.kab-eng.dix`, le côté `eng` doit **exactement** correspondre aux lemmes et étiquettes présents dans `apertium-eng` (ex. `<adj><sint>` pour les adjectifs à comparatif synthétique comme *big*, `<adj>` pour les autres, `<vblex>`, `<n><sg>`/`<n><pl>`). **Interdiction** de deviner les balises anglaises sans vérification directe dans `apertium-eng`.

---

### 4. Protocole strict d'ajout lexical (Anti-hallucination)

1. **Interdiction de l'analogie mécanique** :
   - Le kabyle possède de nombreux pluriels internes/brisés (*axxam → ixxamen*, *adrar → idurar*, *afus → ifassen*), des alternances vocaliques d'annexion (*axxam → uxxam*, *aman → waman*, *tamdint → temdint*) et des classes verbales irrégulières.
   - **Règle** : Aucune entrée ne peut être rattachée à un paradigme (`pardef` / classe `lexd`) sans vérification de **toutes** les formes générées (singulier/pluriel, libre/annexion, thèmes verbaux) contre une source lexicographique reconnue, un corpus validé ou un locuteur natif.
2. **Protocole `NEEDS_NATIVE_REVIEW`** :
   - Tout lot lexical produit ou assisté par IA sans attestation source vérifiée doit être explicitement étiqueté `NEEDS_NATIVE_REVIEW` (commentaire dans le fichier ou description de PR) et accompagné de l'expansion complète des formes générées pour relecture.
   - En cas d'incertitude sur un pluriel ou un état d'annexion, **ne pas inventer** : documenter le doute ou restreindre temporairement la direction (`LR`).
3. **Polysémie et spécifications sémantiques `kabyle-specs`** :
   - Respecter les champs sémantiques documentés (par ex. `azegzaw` couvrant « vert » et « bleu » selon `kabyle-color-specs.md`). Les choix de traduction contextuelle en anglais relèvent de `.lrx` et d'entrées directionnelles, jamais de la suppression d'un sens attesté.
4. **Emprunts intégrés vs *code-switching*** :
   - Seuls les emprunts morphologiquement et orthographiquement intégrés au kabyle (ex. *taksi*, *akamyun*, *tilifun*) sont admis dans `apertium-kab`. Le *code-switching* français/arabe non intégré est exclu.

---

### 5. Désambiguïsation (`CG-3`) et transfert (`kab-eng`)

#### 5.1 Contraintes `apertium-kab.kab.rlx`
Toute nouvelle règle `.rlx` doit comporter un commentaire expliquant l'ambiguïté résolue et une phrase d'exemple kabyle réelle. Les axes prioritaires sont :
- La levée d'ambiguïté des préfixes verbaux `t-` (3e fém. sg. vs 2e sg. quand le contexte syntaxique ou les sous-lectures interviennent),
- La distinction **état libre vs état d'annexion** (après préposition `n`, `deg`, `i`, `s`, `ɣef`, et pour le sujet postverbal),
- Les homographies fonctionnelles à haute fréquence (`d` prédicatif vs conjonction vs particule d'orientation),
- Les règles ciblant les sous-lectures (`SUBREADINGS`) sur les formes cliticisées (`+`).

#### 5.2 Sélection lexicale (`.lrx`) et transfert structurel (`apertium-kab-eng`)
Le transfert (`.lrx` + `.t1x`, `.t2x`, `.t3x` ou `.rtx`) doit traiter explicitement les asymétries majeures kabyle ↔ anglais :
1. **Détermination** : Absence d'article défini/indéfini en kabyle ↔ insertion/suppression contextuelle de *the* / *a(n)* / Ø en anglais.
2. **Ordre syntaxique** : Kabyle `VSO` / `SVO` (avec état d'annexion du sujet postverbal) ↔ anglais `SVO` strict.
3. **Négation discontinue** : Kabyle `ur ... ara` ↔ anglais `do/does/did not`, `will not`, `is/are not`.
4. **Génitif** : Construction `N1 n N2` (avec `N2` à l'état d'annexion) ↔ anglais `the N2's N1` / `the N1 of the N2`.
5. **Accord nom–adjectif** : Accord obligatoire en genre, nombre et état lors de la génération `eng→kab` à partir d'un adjectif anglais invariable.

---

### 6. Barrières de qualité (`Quality Gates`)

Aucune Pull Request sur `apertium-kab` ou `apertium-kab-eng` ne doit être fusionnée si l'une des barrières suivantes échoue :

- **QG-1 (Validation formelle Apertium)** : `apertium-validate-dictionary`, `apertium-validate-transfer`, `apertium-validate-interchunk`, `apertium-validate-postchunk` et `apertium-validate-modes` retournent `0`.
- **QG-2 (Compilation & *Trimming*)** : `./autogen.sh && make` compile sans erreur ni avertissement de symbole non déclaré, y compris l'étape `lt-trim` dans `apertium-kab-eng`.
- **QG-3 (Hygiène Unicode & Orthographe)** : Contrôle automatisé confirmant 0 caractère grec (`γ`, `ε`), 0 BOM, encodage UTF-8 NFC, et 0 graphie `x` pour `/ks/`.
- **QG-4 (Tests de non-régression `apertium-regtest`)** : Tout nouveau paradigme, règle `.rlx`, règle `.lrx` ou règle de transfert s'accompagne de cas de test dans `test/` (`input.txt`, `expected.txt` / `gold.txt`) exécutés et validés à 100 %.
- **QG-5 (`testvoc` bidirectionnel)** : L'exécution de `testvoc` (`kab-eng` et `eng-kab`) sur le périmètre modifié ne doit introduire **aucune** nouvelle erreur `#` (échec de génération) ni `@` (échec de transfert lexical).
- **QG-6 (Relecture native / attestation)** : Aucune entrée lexicale kabyle générée par IA n'est fusionnée avec le statut `NEEDS_NATIVE_REVIEW` non résolu.

---

### 7. Questions ouvertes

Les points suivants doivent être figés lors du passage de `draft` à `adopted` :
1. Confirmation du formalisme morphologique retenu dans `apertium-kab` (`lttoolbox` vs `HFST`) et verrouillage du jeu exact de balises d'état nominal (`<el>`/`<ea>` vs `<abs>`/`<cst>`).
2. Normalisation définitive du découpage des enclitiques et assimilations (`ad + t`, `n + w-`) entre l'analyseur principal et `apertium-kab.post-kab.dix`.
3. Choix du format de transfert principal dans `apertium-kab-eng` (`t1x`/`t2x`/`t3x` vs `rtx`) et périmètre des règles `.lsx`.
4. Constitution d'un corpus de référence bilingue libre (`kab-eng`) pour l'évaluation quantitative (`WER`/`BLEU`/`chrF`) et la validation continue.

---

## Références

- Dépôt monolingue : https://github.com/athmanemokraoui/apertium-kab
- Dépôt paire kabyle–anglais : https://github.com/athmanemokraoui/apertium-kab-eng
- Spécifications kabyles associées : https://kabyle-specs.github.io/ (`kabyle-collation-spec.md`, `kabyle-color-specs.md`, `kabyle-hunspell-dictionary-spec.md`)
- Standards officiels Apertium (`List_of_symbols`, `Layouts`, `Why_we_trim`, `Apertium-regtest`, `Apertium-separable`) : https://wiki.apertium.org/
- Modules de référence Apertium : `apertium/apertium-cat`, `apertium/apertium-oci`, `apertium/apertium-eng`, `apertium/apertium-eng-cat`, `apertium/apertium-bre`

---

*Cette spécification fait partie du dépôt `kabyle-specs`. Elle est publiée sous la même licence que le dépôt.*
