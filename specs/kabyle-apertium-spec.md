# Spécification d'implémentation — Apertium Kabyle (`apertium-kab` & `apertium-kab-eng`)

* **Version** : `0.5.4` (alignement vérifié sur `apertium-kab` `master` \[incl. `1a018e8`, `dev/families.xml` `id="ber"`, `feat/kab-anelmad-waddal-nettissin-nekkenti`, `feat/kab-qabel-adv-iteddun`, `feat/kab-prohibitive-impf-imp`, `feat/kab-idarren-tawacult-els-ssiwel-ered`\] & `apertium-kab-eng` `main` \[incl. `8cb66fe`, `pro-drop`, `keep/those/yet`, `feat/eng-kab-phrasal-verbs-lsx`, `fix/eng-kab-next-iteddun`, `feat/eng-kab-prohibitive-impf-imp`\], + 8 règles standards issues de la littérature, sans variantes régionales ni `yemken`)

* **Date** : 2026-12-20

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

2. **Thèmes verbaux explicites (`dev/themes.tsv`)** : les radicaux des 4 thèmes aspectuels ne sont jamais devinés automatiquement. **Cible** : chaque verbe déclare ses thèmes attestés dans `dev/themes.tsv` (`[PARTIEL]`).

3. **Automatiser le tronc commun, bloquer les exceptions** : toute règle générative ou syntaxique s'applique par défaut aux classes régulières et est explicitement bloquée par balise sur les exceptions (noms invariables, sous-classe `wa-`, verbes à préfixe `i-`, expressions figées).

4. **Orthographe canonique et clitiques** :

   * Encodage UTF-8 NFC strict (33 lettres latines canoniques ; rejet des faux-amis tels que `γ` grec pour `ɣ`, `ε` grec pour `ɛ`, `˚`/`°` pour `ʷ`).

   * En génération, les clitiques sont **toujours** séparés par un trait d'union (`beqqu-as-d`, `awi-yas-t-id`), jamais collés sans tiret.

   * La tolérance aux saisies informelles (`gh`, `3`, `γ`, `ε`) est isolée dans un mode d'analyse dédié (`kab-norm`) et ne pollue pas le pipeline normatif principal.

   * **Écriture par défaut** : **`kab_Latn`** (latin canonique UTF-8 NFC). Un éventuel mode **`kab_Tfng`** (néo-tifinagh) sera branché ultérieurement par transducteur `Latn ↔ Tfng` sans dupliquer le cœur morphologique (voir `amazigh-tagset-v1.md`).

5. **Validation continue (`make test`)** : toute modification de `apertium-kab.kab.lexd`, `.twol` ou `.rlx` doit passer `tests/run.py` / `tests/run_tests.py` (`[EN PLACE]`). La CI GitHub Actions (`.github/workflows/ci.yml`) est **`[EN PLACE]`** sur les deux dépôts (`apertium-kab` et `apertium-kab-eng`, incl. `tests/frozen_test.tsv` 5 000 paires + `tests/eval_frozen.py`) ; `apertium-regtest` et `testvoc` restent **`[PRÉVU]`**.

6. **Séparation des langues amazighes** : **Tamazight** est une famille de langues et ne doit pas être modélisée comme une langue parente traduisible via `_variante`. Chaque langue (`kab`, `rif`, `shi`, `shy`, etc.) dispose de son propre dépôt monolingue et de son code ISO 639-3 ; le mécanisme `@variante` est réservé aux variations internes d'une même langue (sur le modèle d'`apertium-oci`).

## 2. Structure des fichiers du dépôt (`v0.5.4` — statuts vérifiés)

| Fichier / Dossier | Rôle | Statut | 
| ----- | ----- | ----- | 
| `apertium-kab.kab.lexd` | Morphologie et lexique monolingue (`N_INV`, `N_M_WA`, `V_PREF_I`, thèmes) | `[EN PLACE]` (1 155 lemmes verbaux sur `cee2dba` ; import de 4 913 verbes écarté de `master`) | 
| `apertium-kab.kab.twol` | Morphophonologie (état d'annexion, épenthèse `e`, apophonie, clitiques, assimilations) | `[EN PLACE]` (résout D-03) | 
| `apertium-kab.kab.rlx` | Règles de désambiguïsation CG-3 | `[EN PLACE]` (résout D-02) | 
| `apertium-kab.kab.lsx` | Segmentation / recollage des sous-tokens clitiques (`+`) | `[PRÉVU]` (absent des dépôts publics) | 
| `kab.preferences.xml` / `*.genprefs.rlx` | Préférences de génération (norme par défaut vs variantes) | `[PRÉVU]` (modèle `apertium-oci`, absent des dépôts) | 
| `dev/tags.tsv` | Registre des balises `<sdefs>` | `[EN PLACE]` (jeu figé pour `v0.5.x`, migration en `v0.6`) | 
| `dev/themes.tsv` | Table des thèmes verbaux explicites | `[EN PLACE]` (`6 064` lignes / `1 155` lemmes ; `51` sans `<impf>`, `372` avec `<pprs>`) | 
| `kab-eng.dix` | Dictionnaire bilingue `apertium-kab-eng` (MWE prioritaires) | `[EN PLACE]` (enrichi depuis Tatoeba + TM/Weblate) | 
| `apertium-kab-eng.kab-eng.lsx` / `.eng-kab.lsx` | Séquences discontinues (`ur … ara`, *phrasal verbs*) | `[EN PLACE]` (`apertium-separable` / `lsx-proc`) | 
| `apertium-kab-eng.kab-eng.lrx` / `.eng-kab.v.lrx` | Sélection lexicale contextuelle + préférences (`-m`) | `.lrx` `[EN PLACE]` ; `.v.lrx` `[PRÉVU]` (absent) | 
| `apertium-kab-eng.kab-eng.t1x` / `.eng-kab.t1x` | Règles de transfert structurel + négation + génitif + `ADJ`/`NUM`/`vbmod` | `[EN PLACE]` | 
| `apertium-kab-eng.eng-kab.t3x` | Postchunk (`macci_d` → `mačči d`, gestion des espaces de chunks) | `[EN PLACE]` | 
| `apertium-kab-eng.eng-kab.pregen.rlx` | Pré-génération CG-3 (`<ann>` après `ANN_PREPS`, garde-fou `19 N_INV`, `*word` préservé via `sed -u -E` + `cg-proc -n`) | `[EN PLACE]` (`main`, `18/18`) | 
| `*.biprefs.rlx` | Préférences lexicales bilingues (variantes régionales) | `[PRÉVU]` (modèle `apertium-oci`, absent) | 
| `modes.xml` | Définition des modes (`kab-eng`, `eng-kab`, `kab-norm`, variantes) | `[EN PLACE]` (`kab-eng`, `eng-kab`, élagage HFST) ; `kab-norm` / variantes `[PRÉVU]` | 
| `tests/` | `pairs.tsv` (`10 716`), `analyze_only.tsv` (`33`), `gold.tsv` (`29`), `forbidden.tsv` (`13`), `run.py`, `run_extra.py`, `eng-kab-morphosyntax.tsv` (`54/54`), `eng-kab-pregen.tsv` (`18/18`) | `[EN PLACE]` (incl. `frozen_test.tsv` 5 000 paires, `eval_frozen.py` et CI GitHub Actions ; `apertium-regtest`, `testvoc` `[PRÉVU]`) | 
| **Intégration externe : `pology/lang/kab/rules/`** | Règles KDE/Lokalize dérivées (`annex-state.rules` 408 règles, `orthography.rules`, `typography.rules`, `terminology.rules`) | Validé par `posieve` | 

## 3. Jeu de balises (`<sdefs>`) — Stratégie `v0.5.x` vs `v0.6`

Afin de ne pas bloquer les gains de couverture, **le jeu de balises actuel du dépôt est conservé pour la branche `v0.5.x`** (`<past>`, `<neg>`, `<prs>`, `<impf>`, `<prt>`, `<pprs>`, `<prn><obj>`, `<iobj>`, `<dir>`, `<dem>`, `<px>`, plus `<vbdo>` côté `kab-eng.dix`). La normalisation complète est planifiée pour la **`v0.6`** selon la table ci-dessous.

### 3.1 Catégories et traits cibles (`v0.6`)

* **Catégories** : `<n>`, `<np>` (`<ant>`, `<top>`), `<vblex>`, `<adj>`, `<adv>`, `<prn>`, `<pr>`, `<det>`, `<num>`, `<cnjcoo>`, `<cnjsub>`, `<aux>` (copule `d`), `<part>` (particule préverbale, négative, directionnelle), `<ij>`, `<sent>` / `<cm>`.

* **Nom (`<n>`)** : `lemme<n><genre><nombre><état>` (`<m>`/`<f>`, `<sg>`/`<pl>`, `<el>`/`<ann>`).

* **Verbe (`<vblex>`)** : `lemme<vblex><type><thème><pers><nb><genre>` (`<actv>`/`<stat>`, `<pret>`/`<pret_neg>`/`<aor>`/`<impf>`/`<imp>`/`<pp>`/`<pp><neg>`), aligné sur l'ordre majoritaire de `cee2dba` (`<p3><sg><f>`).

### 3.2 Table de migration prévue pour la `v0.6`

| Balise actuelle (`v0.5.x`) | Balise cible (`v0.6`) | Portée / Note de migration | 
| ----- | ----- | ----- | 
| `<past>` | `<pret>` | Prétérit affirmatif (direct, sans inspection contextuelle) | 
| `<neg>` *(1 150 lemmes sur 16 169 lignes)* | `<pret_neg>` | Prétérit négatif (étape 1 avant réemploi de `<neg>` dans `<pp><neg>`) | 
| `<prs>` | `<aor>` | Aoriste simple (`<impf>` existe déjà dans le dépôt) | 
| `<pprs>` | `<pp>` | Participe | 
| `<prt>` | `<part>` / `<aux>` | Séparer les particules (`ad`, `ur`, `ara`, `-d`) de la copule `d` | 
| `<prn><obj>` | `<prn><do>` | Clitique objet direct | 
| `<iobj>` | `<prn><io>` | Clitique objet indirect | 
| `<dir>` | `<part><dir>` (+ `<prox>`/`<dist>`) | Particule directionnelle (`<prox>`/`<dist>` déjà présents sur `cee2dba`) | 
| `<dem>` | `<det><dem>` / `<prn><dem>` | Déterminant ou pronom démonstratif (selon fonction syntaxique `CG-3`) | 
| `<px>` | `<prn><pos>` | Possessif nominal | 
| *(état non marqué)* | `<el>` / `<ann>` | Ajout sur `<n>` ; `<el>` par défaut | 
| *(aspect non marqué)* | `<actv>` / `<stat>` | Ajout sur `<vblex>` selon `dev/themes.tsv` | 

## 4. Morphologie nominale et état d'annexion (`<el>` vs `<ann>`) — Résolution D-03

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

* Emprunts non berbérisés avec article figé (`l-`, `ṣ-`, `ṭ-`, `s-`) : `lweqt`, `ṭṭabla`, `ssuq`. À l'inverse, les **emprunts berbérisés** (à préfixe `(t)a-`, `(t)i-`, `(t)u-`, ex. *akamyun*, *taktabt*, *itrakturen*, *timdinin*, Imarazene HCA) intègrent toute la morphologie nominale régulière (genre, pluriel et état d'annexion) et ne doivent **pas** entrer dans `N_INV`.

* Classe fermée féminine invariable en `ta-` : `taddart`, `tafat` (*n tafat*, jamais `*n tfat` — ne pas confondre avec `tfat` / `tfateḍ`, conjugaison régulière du verbe *fat* « passer »), `tasa`, `tadimt`, `tasga`.

### 4.4 Pluriels, voyelles constantes et dérivation nominale

* **Voyelles initiales alternantes vs constantes (`[+C]`)** : distinction phonologique (Basset & Picard) entre les voyelles initiales soumises à la syncope/réduction à l'état d'annexion et à l'alternance `a- → i-` au pluriel, et les voyelles constantes stables.

* **Pluriels** : prise en charge des pluriels **externes** (suffixation + alternance initiale), **internes / brisés** (apophonie vocalique interne, ex. *taddart → tuddar*) et **mixtes**. Les pluriels supplétifs ou à lemme propre (ex. *tilawin* / *tameṭṭut*) doivent être reliés proprement dans le bidix sans perdre `<pl>`.

* **Opposition collectif vs nom d'unité** : dérivation régulière collectif (souvent masculin) ↔ nom d'unité féminin (`ta-…-t`).

* **Dérivation nominale (`V → N`)** : nom d'action (*masdar*), nom d'agent (`am-`/`im-` et féminin `tam-…-t`), diminutifs / féminisations (`ta-…-t`).

* **Possession inaliénable (parenté)** : paradigme possessif spécifique sur une classe fermée (`baba`, `yemma`, `gma`, etc.).

* **Numéraux** : opposition masculin/féminin sur les premiers cardinaux (`yiwen`/`yiwet`, `sin`/`snat`) et construction avec `n` + `<ann>` au-delà.

## 5. Morphologie verbale (4 thèmes, accord, dérivation) — Résolution D-04

### 5.1 Les 4 thèmes aspectuels (`dev/themes.tsv`)

1. **Prétérit affirmatif** (`<past>` en `v0.5.x`, `<pret>` en `v0.6`)

2. **Prétérit négatif** (`<neg>` en `v0.5.x`, `<pret_neg>` en `v0.6`) : employé dans `ur + [Prét. Nég.] + ara`

3. **Aoriste simple** (`<prs>` en `v0.5.x`, `<aor>` en `v0.6`) : employé avec `ad` (`ad + [Aor.]`) et au futur négatif avec `ad` (`ur + ad + [Aor.] + ara`)

4. **Aoriste intensif** (`<impf>`) : employé à l'habituel/progressif et dans `ur + [Aor. Int.] + ara`

5. **Aoriste nu enchaîné / cadré et modaux impersonnels** :

   * **Aoriste nu (*bare / framed / chained aorist*, Manseri 1999)** : en position non initiale (après impératif, prétérit ou subordonnée temporelle), un verbe à l'aoriste sans `ad` hérite de la valeur aspectuo-temporelle du cadre précédent.

   * **Modaux impersonnels (`ilaq`)** : conjugués à la `3sg.M` au prétérit (valeur impersonnelle non passée) et suivis de `ad` + aoriste (ou intensif).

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

* **Impératif (`<imp>`)** : `2sg` = `thème` (*ruḥ*, *awi*) ; `2pl.M` = `thème + -et/-t` ; `2pl.F` = `thème + -emt/-mt`.

* **Prohibitif asymétrique (Mettouchi 2018)** : l'aoriste simple est exclu à l'impératif négatif. La forme standard combine **`ur` + thème d'aoriste intensif (`<impf>`) + désinences d'impératif** (`-∅`, `-et`, `-emt`), à appliquer côté `apertium-kab.kab.rlx` comme côté `eng-kab.t1x` (*Don't + V!* → `ur + <impf_imp> + ara`).

* **Participe (`<pprs>` / `<pp>`)** : affirmatif = `3sg.M + -n` (`yuran`, `yarun`, `yettarun`) ; négatif = `n- + thème (<neg> ou <impf>) + -n` **sans préfixe `y-`** (`ur nurin`, `ur nettarun`).

### 5.3 Verbes d'état (`<stat>`, *imyagen n tɣara*)

* Aux deux aoristes : conjugaison identique aux verbes d'action.

* Au prétérit : **zéro préfixe personnel** et uniquement 5 suffixes : `1sg: -eɣ` | `2sg: -eḍ` | `3sg.M: -∅` | `3sg.F: -et` | `1pl/2pl/3pl: -it`.

* **Contraintes obligatoires** : pas d'apophonie `-a → -i` (`ggami → ggumaɣ`) et maintien strict de la consonne géminée finale devant `-eɣ` (`mellul → melluleɣ`, jamais `*melluɣ`).

### 5.4 Dérivation verbale et alternances morphophonologiques (`.twol`)

* **Dissimilation de labialité du réciproque** : le préfixe réciproque `/m-/` se dissimile en **`[n]`** devant toute racine contenant une consonne labiale (`b`, `f`, `m`, `w`).

* **Harmonie d'antériorité / sibilance du causatif (`s-`/`ss-`)** : assimilation du préfixe causatif avec les consonnes sifflantes/chuintantes et emphatiques de la racine.

* **Alternance simple / tendue (gémination morphologique)** : marque centrale de l'aoriste intensif (`<impf>`), du passif (`ttw-`/`ttu-`) et de certains dérivés nominaux. Alternances consonantiques standards : **`ɣ → qq`**, **`y → gg`**, **`w → bb`**.

* **Épenthèse du schwa `e`, assimilations et labialisation** : insertion de `e` dans les groupes consonantiques lourds (`CCC`, `CC#`), assimilations de voisement/emphase aux frontières (autour de `n`, `s`, `deg`/`seg`), et préservation du trait de labialisation (`kʷ`, `gʷ`, `qʷ`, `xʷ`, `ɣʷ`).

* **Spirantisation / occlusion** : documentée pour les développements phonétiques et prosodiques (`kab-ipa` en `v0.6+`) et la compréhension des graphies informelles (`kab-norm`).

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

   * **`-id` / `-in`** uniquement après un **clitique d'objet direct (DO)** à finale consonantique (`-t-id`, `-t-in`, `-tt-id`, `-k-id`, `-k-in`, `-kem-id`, `-ken-id`, `-kent-id`, `-ten-id`, `-tent-id`, `ad t-id-yawi`). Vérifié sur `apertium-kab@cee2dba` : les **1 020 formes** (`255` chacune en `-t-id`, `-k-id`, `-t-in`, `-k-in`) sont **déjà corrigées**.

   * **`-d` / `-n`** directement après le verbe, après un clitique **IO** ou après un DO vocalique (`-yi-d`, `-yi-n`).

2. **Possessif 3sg `-s` / `-is`** : `-s` après voyelle ; `-is` dominant après consonne.

3. **Aphérèse `1pl`** : `aɣ` → `ɣ-` après particule préverbale (avec trait d'union en surface, à distinguer du suffixe sujet 1sg `-ɣ`).

4. **Épenthèse `[j]` sur `ak` / `am` / `as`** : interdite après consonne ; attestée après voyelle (`awi-yas-t-id`, `-yak` / `-yam` en analyse) ; aucune épenthèse après consonne en génération.

## 7. Règles CG-3 et syntaxe fine (`apertium-kab.kab.rlx` — Résolution D-02)

1. **Désambiguïsation de `d`** :

   * `d` suivi d'un nom `<el>` → copule (`<aux>`), sauf lorsque le nom sert de **sujet de la prédication non verbale** auquel cas il porte `<ann>` (Mettouchi & Frajzyngier).

   * `d` suivi d'un nom `<ann>` → coordination (`<cnjcoo>`).

   * **`d` devant un nom invariable (`N_INV`, où `<el>` = `<ann>`)** : sélectionner la **copule (`<aux>`) par défaut** (*tin d yemma*), et enregistrer les coordinations figées (*baba d yemma*, *yemma d baba*) comme MWE dans `kab-eng.dix`.

2. **Désambiguïsation `<ann>` vs `<el>`** :

   * Sélectionner `<ann>` après : sujet postverbal (**même séparé du verbe par d'autres constituants**), **objet direct lexical redoublé par un clitique objet sur le verbe (*clitic doubling*)**, `deg`, `seg`/`si`, `ɣer`, `ɣef`, `fell`, **`s` instrumental**, `ger`, `zdat`, `ddaw`, `nnig`, prépositions composées par agglutination (ex. *sennig*, Azedine Idir 2024), `n` génitif, **morphèmes relationnels (`bu`, `m`, `we`, `at`, `sut`, Mettouchi & Frajzyngier)**, et **cardinaux de `1` à `10` ainsi que les composés se terminant par `1–10`** (ex. *yiwen weqcic*, *snat teqcicin* ; `n` au-delà).

   * Sélectionner `<el>` après : objet direct postverbal **non redoublé par un clitique**, sujet préverbal topicalisé, copule `d` (prédicat), `ar`, `qbel`, `mebla`, `amzun d`, vocatif **`a`** (devant consonne) / **`ay`** (devant voyelle), et **`s` directionnel**.

* **Verbes labiles (> 250 lemmes, Chaker 1984 ; Mettouchi & Schiattarella)** : en l'absence de clitique objet, **`[N_ABS V]`** indique un sujet (emploi intransitif), tandis qu'après le verbe l'état nominal départage sujet (**`<ann>`**) et objet (**`<el>`**).

3. **Double valeur sémantique de `s` (`kab → eng`)** :

   * `s` + `<ann>` → instrumental (*with*, ex. *s waman*).

   * `s` + `<el>` → directionnel (*towards / to*, ex. *s akal*).

4. **Désambiguïsation `ɣ-` vs `-ɣ`** : proclitique `1pl` si précédé d'une particule préverbale et suivi d'un tiret ; suffixe sujet `1sg` en finale de verbe.

5. **Assimilation / effacement de la préposition `n` (« de ») en surface** (ASJP, 2024) :

   * Dans certaines constructions possessives courantes de parenté, `n` s'efface en surface (ex. *mmi-s ɛemmi* « le fils de mon oncle », *axxam jeddi* « la maison du grand-père »). À traiter en MWE dans `kab-eng.dix`, en règle `CG-3` / `.lsx` ou dans le mode `kab-norm`, afin de préserver la relation génitive même lorsque `n` est absent à l'écrit.

6. **Clivées et focalisation (`d X i ...`)** :

   * Coordination obligatoire de trois contraintes : état libre (`<el>`) sur le constituant focalisé à gauche, proclise des clitiques après `i`/`ara`, et sélection du participe (négatif `n-…-n` sans `y-` sous `ur`) lorsque le sujet est focalisé.

7. **Désambiguïsation d'homographes grammaticaux et verbaux prioritaires (`apertium-kab.kab.rlx`)** :

   * **`ara` (négation vs relatif futur)** : lecture négative si `ur` apparaît à gauche dans la même clause ; sinon lecture relative/subordonnante devant verbe à l'aoriste ou clitique en proclise.

   * **Thème verbal sous `ur … ara` et `ad`** : imposer `<neg>` (`<pret_neg>`) / `<impf>` / participe négatif sous `ur` (lever les syncrétismes `<past>`/`<neg>`) ; imposer `<prs>` (`<aor>`) après `ad` (même séparé par des clitiques en proclise).

   * **`i` (datif vs relatif / focalisateur)** : préposition devant nom `<ann>` ; relatif/focalisateur devant verbe, participe ou proclitique verbal (notamment en clivée `d X i ...`).

   * **`<n>` vs `<adj>` vs `<vblex><stat>`** : `<adj>` après un nom `<n>` (épithète) ; `<n>` après préposition sans nom tête ; `<vblex><stat>` ou prédicat après pronom sujet ou sous `ur … ara`.

   * **Syncrétisme verbal `t-` (`2sg` vs `3sg.F`)** : désambiguïsation par pronom sujet (`kečč`/`kemm` vs `nettat`), vocatif `a ...` à gauche ou sujet nominal féminin singulier.

   * **`ar`, `a` vocatif, `ma`/`mi`/`imi` et majuscule initiale** : `ar` préposition devant `<el>` vs conjonction devant verbe ; `a` vocatif en début de clause devant `<el>` ; interrogatif (si `?`) vs subordonnant pour `ma`/`mi`/`imi` ; bloquer `<np>` par défaut sur les noms communs majusculés en début de phrase.

## 8. Pipeline d'alimentation, transfert et élagage (`apertium-kab-eng`)

1. **Import monolingue (`apertium-kab`)** : `taqbaylit/hunspell-kab`, `taqbaylit/kabyle-toponyms`, `taqbaylit/kabyle-named-entities`, validés sur `taqbaylit/tatoeba-kabyle-mono-cleaned` ; **1 155 lemmes verbaux** actuellement sur `master` (`cee2dba`).

2. **Dictionnaire bilingue et `.lrx`** : extraction depuis `taqbaylit/tatoeba-en-kab` (hors split gelé), `taqbaylit/kabyle-english-TM` et `taqbaylit/weblate-kabyle`.

3. **Transfert structurel initial (`.t1x`)** : réordonnancement VSO ↔ SVO, négation `ur … ara`, accord/place des adjectifs (`REGLA: ADJ`), nombres (`REGLA: NUM`), verbes modaux (`vbmod.*`) et fusion **`DET.pos + NOM → NOM-possessif`** (priorité `eng-kab`).

4. **Calcul syntaxique de l'état d'annexion en génération (`eng → kab`) — Point de décision unique** : `.t1x` attribue `<ann>`/`<el>` sur les structures construites directement ; le filet CG-3 pré-générateur (`cg-proc`) résout les cas restants (repli `<el>`).

5. **Élagage HFST de la paire** : le monolingue reste complet ; la paire `apertium-kab-eng` élague les transducteurs sur `kab-eng.dix`.

## 9. Préférences de variantes et normes de sortie (`genprefs.rlx`, `biprefs.rlx` & `.v.lrx`) — `[PRÉVU]`

Sur le modèle d'`apertium-oci`, un seul cœur lexical analyse les variantes attestées et la norme de sortie est pilotée par `kab.preferences.xml` (`VAR:...`) :

1. **`apertium-kab.kab.genprefs.rlx`** : `NORM-2010` par défaut (`uxxam`, `urgaz`, `yixxamen`) vs `VAR:phon_clas` (`wexxam`, `wergaz`, `yexxamen`).

2. **`apertium-kab-eng.eng-kab.biprefs.rlx`** : cohabitation de variantes lexicales régionales dans `kab-eng.dix`.

3. **`apertium-kab-eng.eng-kab.v.lrx` (`lrx-proc -m`)** : séparation entre désambiguïsation contextuelle et choix stylistiques/terminologiques.

## 10. Mécanismes avancés, `.lsx`, transfert `eng ↔ kab` et `kab-norm`

### 10.1 Placement automatique des clitiques en génération

Le dictionnaire bilingue traduit séparément le verbe et ses pronoms. Le transfert (`.t1x` + `.lsx`) place automatiquement les clitiques en **proclise** devant le verbe lorsqu'une particule préverbale est présente (`ad`, `ur`, `i`, `la`, `ara`, `mi`), et en **enclise `IO + DO + [DIR]`** à l'indicatif sans particule comme à l'impératif (`awi-yas-t-id`).

### 10.2 Catalogue `.lsx` (`apertium-separable` / `lsx-proc`)

* **Côté `kab-eng.lsx` (séquences discontinues kabyles)** :

  * Négation verbale : `ur + [clitiques?] + VERB + ara` → regroupement en bloc négatif avant transfert.

  * Extensions cibles : `ur … ula d` (*not even*), `ur … acemma` (*nothing / not anything*), `ur … yiwen` (*nobody*).

* **Côté `eng-kab.lsx` (*phrasal verbs* anglais)** :

  * Déjà actifs (`main`, format bidix RL `<r>verb<g><b/>part</g><s n="vblex"/></r>`) : *look for*, *wake up*, *come back*, *go out*, *get out*, *get up*, *come in*, *go back*, *get back*, *sit down*.

  * Extensions prioritaires : *stand up* et *hurry up* (bloqués par le trimming de `eng-kab.automorf.bin`), *find out*, *give up*, *turn on / off* (en reliant les verbes de déplacement à `-d`/`-id` ventif vs `-n`/`-in` andatif).

### 10.3 Catalogue de transfert structurel `eng ↔ kab` (`.t1x` / `.t2x`)

* **En place (`v0.5.x`)** :

  * `kab-eng.t1x` : `UR + AD + VERB`, `UR + VERB`, `DROP ARA`, `DROP AY`, `PRN + D`, `PR + PX`, `NOM (strip ann)`, `ADJ (strip gender/number)`, `VBSER (ili)`, `IMAN`.

  * `eng-kab.t1x` : `PRN + BE + ADJ (stat)`, `HOW + FAR`, `DO + PRN + VERB (question)`, `PRN + DO + NOT + VERB (ur … ara)`, `ADJ NOM → NOM ADJ`, `NUM (force sp)`, `vbmod.*` dans `verb`, règles UI prioritaires.

* **Priorités immédiates (`v0.5.x` → `v0.6`)** :

  * **Fusion `DET.pos + NOM → NOM-possessif`** (`my/your/his/her/our/their + N` → `N-iw/-ik/-im/-is/-nneɣ/-nwen/-nsen`), plus gros levier de réduction des `*` et du `TER` en `eng-kab`.

  * **Progressif anglais (`be + V-ing`)** → `la` + aoriste intensif (`<impf>`).

  * **Futur / irrealis (`will + V` / `want to + V`)** → `ad` + aoriste (`<prs>`/`<aor>`) avec proclise des clitiques.

  * **Réduction du *pro-drop* en `eng-kab`** : omettre le pronom sujet redondant hors emphase (ex. *Nekk ẓriɣ* → *Ẓriɣ*).

  * **Insertion du pronom sujet (*pro-drop*) et présent négatif en `kab-eng`** : restituer le pronom sujet anglais à partir de la désinence verbale et rendre au présent les verbes d'état / connaissance niés (ex. *ur ssineɣ ara* → *I don't know*).

### 10.4 Garde-fous syntaxiques

* **Pont `be + ADJ` ↔ Verbe d'état (`<stat>`)** : la transformation en verbe d'état kabyle (sans copule, prétérit sans préfixe personnel) ne s'applique **que** si l'entrée cible dans `kab-eng.dix` porte explicitement `<stat>`.

* **Génitif automatique `N1 + N2 → N2 n N1<ann>`** : appliqué **en dernier recours** ; toute expression polylexicale (MWE) dans `kab-eng.dix` a priorité absolue.

### 10.5 Mode séparé de normalisation clavier (`kab-norm`) — `[PRÉVU]`

Pipeline dédié (isolé du mode normatif principal dans `modes.xml`) : `texte brut → normalisation permissive (spellrelax / HFST) → kab.automorf.bin → CG-3 (si ambigu) → kab.autogen.bin → kabyle latin UTF-8 NFC`.

| Catégorie d'entrée | Exemple non standard | Forme canonique cible | Condition de sécurité | 
| ----- | ----- | ----- | ----- | 
| Faux-amis grecs / encodage | `γ`, `ε`, `˚` / `°` | `ɣ`, `ɛ`, `ʷ` | Remplacement direct UTF-8 NFC | 
| Digraphes / chiffres informels | `gh`, `3`, `tc`, `dj` | `ɣ`, `ɛ`, `č`, `ǧ` | Vérifié dans `kab.automorf.bin` | 
| Points souscrits absents | `d`, `h`, `r`, `s`, `t`, `z` | `ḍ`, `ḥ`, `ṛ`, `ṣ`, `ṭ`, `ẓ` | Uniquement si forme canonique attestée & non ambiguë | 
| Clitiques détachés | `abrid iw` | `abrid-iw` | Aligné avec `pology/lang/kab/rules/orthography.rules` | 

### 10.6 Discipline de tests en CI (`apertium-regtest`)

Toute nouvelle règle ajoutée dans `.t1x`, `.rlx`, `.lsx` ou `.twol` doit être accompagnée dans `tests/` d'au moins **2 phrases positives** et **1 contre-exemple négatif** (cas où la règle ne doit pas s'appliquer).

## 11. Critères de réussite `v0.5.x` et état vérifié au 2026-12-19

1. **Évaluation sur dépôts publics (`apertium-kab@55c6c3a` + `feat/kab-pprs-top-verbs` @ `4dd959f` & `apertium-kab-eng@d0ebfed` + `feat/eng-kab-into-and-must` @ `bff067d`)** :

   * Étanchéité stricte : split d'évaluation (`5 000` paires hors `train[:25000]`, `SEED=42`) dédié à la mesure, jamais utilisé pour l'extraction lexicale. *(Le fichier `tests/frozen_test.tsv` et le script `tests/eval_frozen.py` sont désormais commités et exécutés en CI GitHub Actions.)*

   * **Couverture morphologique (`kab.automorf.bin` non élagué, après `feat/kab-pprs-top-verbs` @ `4dd959f`)** : **`86,28 %`** (`29 316 / 33 978`, inconnus = `4 662`, soit `−129` inconnus sur la session ; précédemment `85,90 %` après `feat/kab-proclitics-lr` et `79,17 %` sur `cee2dba` — `random.Random(42).sample` de 5 000 paires sur `train[25000:]` de `taqbaylit/tatoeba-en-kab`).

   * **Métriques bilingues mesurées (`apertium-kab@cee2dba` + `apertium-kab-eng@feat/det-pos-nom`, 5 000 paires)** :

     * `kab-eng` (après merges `fix/kab-eng-prodrop-state-neg`, `fix/kab-eng-lrx-zer-elem`, `feat/kab-eng-bidix-batch`, `feat/kab-eng-nom-px-dem`, `feat/kab-eng-verb-clitics` et `feat/kab-eng-proclitics` : proclitiques `ur`/`ad`, clitiques verbaux, possessifs/démonstratifs nominaux, bidix `623` entrées, nettoyage `wi`/`ttxil`/`wiyaḍ`, doublons `126 → 0`, `'did not'` vs réf `do/does not` `25 → 8`) : **`* = 6 449 | @ = 0 | # = 12 {'#Kabyle': 10, '#Kabyle-*nni': 1, '#french': 1}`** — **TER = 90,92 % | chrF++ = 21,44 | BLEU = 2,99** (précédemment : `* = 7 836 | TER = 91,91 % | chrF++ = 17,93 | BLEU = 1,68`).

     * `kab-eng` *(branche poussée `feat/kab-eng-bidix-batch-2` : +63 entrées vérifiées depuis `train[:25000]`, 11 adjectifs `<sint>`, règle `verb_adj` `be<vbser> + <adj><a_sint>`)* : **`* = 6 179 | @ = 0 | # = 35 {'Kabyle': 10, 'thirty': 3, 'glad': 2, 'surprised': 2, 'seven': 2, 'useful': 2, 'late': 2, 'proud': 2}`** — **TER = 90,86 % | chrF++ = 22,03 | BLEU = 3,12**.

     * `eng-kab` *(après merges `feat/det-pos-nom`, `fix/eng-kab-gen-errors`, `fix/eng-kab-eg-do-support` & `feat/kab-eng-bidix-batch`)* : **`* = 7 974 | @ = 3 | # = 339 {'#bɣu': 29, '#awessar': 25, '#aqcic': 22, '#laq': 13, '#bɛed': 13, '#amezwaru': 13, '#seqdec': 11, '#tudert': 8, '#ili': 8, '#asemmaḍ': 8}`** — **TER = 109,08 % | chrF++ = 16,71 | BLEU = 0,57** *(soit **−453 `#`** depuis `792`, `* −184`)*.

     * `eng-kab` *(branches poussées `fix/eng-kab-top-gen-errors` + `feat/kab-noun-plurals-arrac-itran` + `feat/kab-eng-bidix-batch-2` : correctifs `bɣu`/`laq`/`fhem`/`sseqdec` → `<prs>`, `PRN+BE+ADJ`, `REGLA: ADJ`, `sseqdec` bidirectionnel, pluriels `arrac`/`warrac` et `itran`, +63 entrées bidix)* : **`* = 7 830 | @ = 3 | # = 205 {'bɛed': 13, 'aqcic': 13, 'tudert': 8, 'zdat': 6, 'tawacult': 6, 'eg': 5, 'cfu': 5, 'awi': 5}`** — **TER = 108,90 % | chrF++ = 16,98 | BLEU = 0,58** *(soit **−134 `#`** depuis `339`, `* −144`)*.

     * **Ambiguïtés `/` en génération (`eng-kab`)** :

       * `train[:2000]` : `1 193` → `195` → **`142` (−88,1 %)** après `fix/kab-canonical-gen-dir-lr` (`2e1fe71`) et `dir-lr-2` (`dba9b9f`).

       * `train[:4000]` : `202` → **`114` (−43,6 %)** après `fix/kab-canonical-gen-dir-lr-3` (`8f71bba`).

     * **`kab-eng` (état précédent, `main` + `apertium-kab` `master`)** : `* = 6 833` (regex incluant `-`) `| @ = 0 | # = 35` — TER = 90,85 % | chrF++ = 22,05 | BLEU = 3,12.

     * **`kab-eng` (après `feat/kab-idarren-tawacult-els-ssiwel-ered`)** : `* = 5 986 | @ = 0 | # = 35` — TER = 90,82 % | chrF++ = 22,27 | BLEU = 3,19.
     * **`kab-eng` (dernier état mergé, 2026-12-20, incl. `yessefk`/`anta`, règle modale `YESSEFK/LAQ + AD + VERB` et suppression `i` relatif après `anwa`/`anta`/`acu`/`anda`/`ayen`/`melmi`)** : **`* = 6 620 | @ = 0 | # = 35`** — **TER = 90,27 % | chrF++ = 22,34 | BLEU = 3,27**.

     * **`eng-kab` (bilan `d0ebfed` + `55c6c3a`, avant la session `pregen.rlx`)** : `* = 5 990 | @ = 3 | # = 194 {'laq': 18, 'tudert': 7, 'zdat': 6, 'tawacult': 6, 'zmer': 6, 'beddel': 5, 'cfu': 5, 'ḍru': 4, 'anelmad': 4, 'awessar': 4}` — TER = 104,12 % | chrF++ = 19,09 | BLEU = 1,70 (`27/27`).

     * **`eng-kab` (`bff067d` + `7dd0e84`)** : `* = 5 667 | @ = 3 | # = 187` — TER = 103,07 % | chrF++ = 19,40 | BLEU = 1,88 (`34/34` ; `18/18`).

     * **`eng-kab` (après `feat/eng-kab-phrasal-verbs-lsx`)** : `* = 5 592 | @ = 3 | # = 176 {'tudert': 7, 'zdat': 6, 'tawacult': 6, 'ssiwel': 5, 'cfu': 5, 'ɛreḍ': 4, 'awessar': 4, '20*th': 4, 'addal': 4, '3#0': 3, 'els': 3, 'aḍar': 3}` — TER = 97,85 % | chrF++ = 19,53 | BLEU = 2,08 (`47/47` ; `18/18`).

     * **`eng-kab` (après `feat/kab-idarren-tawacult-els-ssiwel-ered`)** : `* = 5 594 | @ = 3 | # = 160` — TER = 97,81 % | chrF++ = 19,57 | BLEU = 2,09 (`54/54` ; `18/18`).
     * **`eng-kab` (dernier état mergé, 2026-12-20, incl. `cfu`/`ssiwel`/`ɛreḍ`/`tikli<f>`/`tawessart`/`nniḍen`, `towards`/`these`/`else`, `a lot`/`let`, 6 réfléchis `iman-*`, `someone`/`every`, `stand up`/`shut up`/`turn off`, regex `#` sans chiffres isolés)** : **`* = 5 352 | @ = 3 | # = 117 {'tudert': 7, 'tawacult': 6, 'ssiwel': 4, 'ḥmu': 3, 'cfu': 3, 'tama': 3, 'ezg': 3, 'amaynut': 3, 'amellal': 3, 'ečč': 3, 'izen': 3, 'gma': 3}`** — **TER = 97,59 % | chrF++ = 19,84 | BLEU = 2,16** (`eng-kab-morphosyntax.tsv` : **`54/54`** ; `eng-kab-pregen.tsv` : **`18/18`**).

     * **Validation monolingue (`apertium-kab`)** : `tests/run.py` **`10 716 / 10 716`** (0 échec analyse/génération) et `tests/run_extra.py` **`gold: 29, analysis-only: 33, forbidden: 13`** (**`0` échec**, `0` génération inattendue).

     * **Positionnement qualité (bilan honnête)** : `apertium-kab` est au niveau **pré-release solide** (`86,28 %` de couverture) ; `kab-eng` (`TER 90,27 %`, `chrF++ 22,34`, `BLEU 3,27`) et `eng-kab` (`TER 97,59 %`, `chrF++ 19,84`, `BLEU 2,16`) restent au niveau **alpha / incubateur** (non comparables aux paires romanes proches WMT 2024 type espagnol–asturien/aragonais/aranais ; priorité à la chute des `*`, au *pro-drop*, au progressif `be + V-ing` et aux participes attributifs).

   * **Note technique sur les marqueurs `*` vs `@` (analyseur élagué)** : la paire `apertium-kab-eng` élague `automorf.bin` sur `kab-eng.dix`. Par conséquent, un mot connu d'`apertium-kab` mais absent de `kab-eng.dix` sort en **`*`** (et **non** en **`@`**). Un score `@ = 0` est donc normal, et les `*` bilingues mélangent les inconnus monolingues et bilingues.

2. **Propreté avant tag `v0.5.4` finale** :

   * **0** erreur `#` (hors limites upstream `apertium-eng` telles que `#Kabyle`).

   * **1 020 formes directionnelles** (`-t-id`, `-k-id`, `-t-in`, `-k-in`) : **corrigées et vérifiées** sur `cee2dba`.

   * **0** régression sur `tests/run.py` (`10 716/10 716`), `tests/run_extra.py` (`0` échec), `tests/eng-kab-morphosyntax.tsv` (`54/54`) et `tests/eng-kab-pregen.tsv` (`18/18` ; `frozen_test.tsv`, `apertium-regtest` et `testvoc` : `[PRÉVU]`).

3. **Outillage dérivé (KDE / Pology)** : `lang/kab/rules/` (`CMakeLists.txt`, `rules.info`, `annex-state.rules` 408 règles, `orthography.rules`, `typography.rules`, `terminology.rules`) validé par `posieve check-rules -slang:kab`.

## 12. Feuille de route (`v0.6+`) & Stratégie face aux modèles neuronaux

* **Migration du jeu de balises (`v0.6`)** : exécution de la table du §3.2, alignée sur le standard inter-langues **`amazigh-tagset-v1.md`** (avec support biscriptal `kab_Latn` / `kab_Tfng` optionnel).

* **`apertium-anaphora` (`.arx`)** : résolution inter-phrases du *pro-drop* et du genre `3sg` (`-is`, `-as` → *he/she/it*, *his/her/its*) sur **textes multi-phrases** (impact négligeable sur le split Tatoeba de phrases isolées). Vérification du code C++ (`main` / `score.cc`) : `check_agreement()` est désactivé (`return 1`), `tl_tags` est parsé mais non transmis à `add_word()`, aucun garde-fou `antecedent_LU.id == anaphor.id` n'empêche l'auto-référence, et le moteur n'écrit qu'**un seul `/ref` par LU** (pré-segmentation des clitiques requise).

* **`apertium-recursive` (`.rtx`)** : migration progressive de `.t1x` vers une grammaire syntagmatique pondérée (entropie maximale non supervisée, modèles *Bayatli et al., 2020*) pour les génitifs en chaîne et relatives imbriquées.

* **Approche hybride (RBMT + NMT)** : utilisation d'`apertium-kab` / `apertium-kab-eng` pour (1) le *bootstrapping* de données synthétiques propres vers des modèles multilingues (ex. `NLLB-200`) et (2) la vérification/post-édition déterministe (orthographe, état d'annexion, clitiques, terminologie) couplée à `CG-3` et Pology.

* **Parole et prosodie (`kab-ipa` / `Taqbaylit-ToBI`)** : exploitation des frontières morphologiques, géminées et spirantisation.

* **Hub inter-amazigh (`kab-shi`, `kab-rif`)** : réutilisation du socle `lexd` + `twol` entre langues amazighes proches.

## 13. Propositions d'extensions d'architecture pour le cœur d'Apertium (statut : `PROPOSAL`)

Sur le modèle des contributions pionnières de l'occitan et du norvégien (`preferences.xml`, `genprefs.rlx`, `biprefs.rlx`, `/pairprefs` dans `apertium-apy`), quatre briques génériques portées par le kabyle peuvent être prototypées localement puis proposées *upstream* à la communauté Apertium :

| Proposition | Fichier / Hook cible | Problème résolu | Bénéfice multi-langues | 
| ----- | ----- | ----- | ----- | 
| **1. Mobilité déclarative des clitiques** | `clitics.xml` / `.clx` | Évite de disperser la bascule enclise ↔ proclise, l'ordre (`IO + DO + [DIR]`) et la jonction (`-`, espace, collé) entre `.t1x`, `.lsx` et `.twol` | Amazigh, roman (pt/es/it), slave du Sud, sémitique | 
| **2. Étape officielle de pré-génération syntaxique** | `pregen.rlx` dans `Makefile.am` / `modes.xml` | Standardise la résolution des mutations initiales dépendantes du contexte syntaxique juste avant `autogen.bin` (point de décision unique `<el>`/`<ann>`) | Amazigh, langues celtiques (gallois, breton, irlandais) | 
| **3. Normalisation d'entrée standardisée** | `lang.norm.xml` + endpoint `/normalize` dans `apertium-apy` | Pendant côté *entrée* de `/pairprefs` : nettoie UTF-8 NFC, faux-amis Unicode, digraphes informels (`gh`, `3`) et diacritiques oubliés sans polluer le générateur principal | Toutes les langues peu dotées à saisie informelle | 
| **4. Taxonomie de familles de langues** | `families.xml` dans `apertium-apy` / `apertium-html-tools` | Distingue les familles non traduisibles (*Tamazight*, *Scandinave*) des variantes `_variante` rattachées à un parent traduisible | Familles amazighes, scandinaves et macro-langues ISO | 

Priorité de prototypage réaliste : **`pregen.rlx`** (`apertium-kab-eng` `main`, `18/18`) et **`families.xml`** (`id="ber"` dans `apertium-kab/dev/families.xml` et `kabyle-specs/apertium-html-tools` **`52/52` Jest PASS**, avec `apertium-shy`, `apertium-shi` et `apertium-rif` chargés en mode expérimental via `ENABLE_EXPERIMENTAL_BER=1` et `fix/docker-install-ber-modes`, en ligne sur Render) sont **désormais implémentés et mergés** ; prochaine étape *upstream* : **`apertium-apy`**.

**Constats d'audit C++ (`apertium-separable` 0.7.1 & `apertium-anaphora`)** :

* **`clx-proc` autonome plutôt qu'extension de `LSXProcessor`** : `lsx-comp` ayant migré dans `lttoolbox` (≥ 3.7.0) et `LSXProcessor` étant un simple exécuteur FST (`<w/>`, `<t/>`, `<$>`, `<$_>`, `<$->`), la voie la plus propre consiste à réutiliser son squelette de flux (`lu_queue`, `blank_queue`, `bound_blank_queue`, `at_null`) dans un binaire dédié **`clx-proc`** piloté par `clitics.xml` (sans toucher à `lttoolbox`).

* **Quick wins *upstream* (PR courtes)** : dans `apertium-separable/src/lsx_processor.cc` (bloc `if (postgen)`), corriger `tmp = lu_queue[i];` en `tmp = lu_queue[src];` (bug d'indexation lors d'un réordonnancement) ; dans `apertium-anaphora` (`score.cc` / `main`), activer `check_agreement()`, bloquer `antecedent_LU.id == anaphor.id`, et transmettre `tl_tags` à `add_word()`.
