# Spécification d'implémentation — Apertium Kabyle (`apertium-kab` & `apertium-kab-eng`)

* **Version** : `0.5.5`

* **Date** : 2026-12-27

* **Mots-clés normatifs** : Les termes **DOIT**, **NE DOIT PAS** et **PEUT** ont le sens de la RFC 2119.

* **Auteur** : Athmane Mokraoui

* **Statut** : `CANDIDATE`

* **Objectif** : Fournir une spécification linguistique et technique autonome permettant à un humain ou à une IA de comprendre les règles du kabyle écrit standard et de les reproduire fidèlement dans Apertium (`lexd`, `twol`, `rlx`, `lsx`, `dix`, `t1x`/`t3x`, `pregen.rlx`).

* **Références associées (`kabyle-specs.github.io`)** :

  * *Kabyle Nominal State Opposition (Addad Ilelli vs Addad Amaruz)*

  * *Kabyle Pronouns and Clitics*

  * *Kabyle Verb Conjugator Specification*

  * *Kabyle Negation Specification*

  * *Kabyle Latin Orthography & Character Normalization*

  * *Kabyle Hunspell Dictionary Architecture*

  * *Spécification de collation kabyle, écriture latine (Proposition v0.8)*

## 0bis. Méthode de vérification

Conformément à la discipline de la *Spécification de collation kabyle v0.8*, chaque règle normative distingue explicitement son niveau de preuve :

* **Vérifié directement** : comportement confirmé dans les fichiers sources (`apertium-kab.kab.lexd`, `.twol`, `.rlx`, `apertium-kab-eng.kab-eng.dix`, `.t1x`, `eng-kab.pregen.rlx`, `modes.xml`), les binaires compilés (`kab.automorf.bin`, `kab.autogen.bin`, `eng.automorf.bin`), la suite automatisée (`tests/run.py`, `tests/run_extra.py`), ou le split gelé étanche (`tests/frozen_test.tsv`, `5 000` paires hors `train[:25000]`).

* **Identifié (source externe)** : règle issue de la littérature linguistique kabyle citée (Chaker, Mettouchi, Manseri, Basset & Picard, Dallet, Naït-Zerrad, Azedine Idir), non re-prouvée automatiquement sur chaque entrée hors tests dédiés.

* **Anomalie connue** : incohérence vérifiée dans un dépôt ou un outil *upstream* (`apertium-eng`, étiquetages hérités dans `kab.lexd`), isolée explicitement afin de ne pas être propagée.

## 1. Principes directeurs et conventions

1. **Principe d'or (zéro invention)** : aucune forme fléchie, variante ou règle n'est inventée pour contourner une contrainte logicielle. Toute forme ajoutée repose sur une source linguistique ou un corpus vérifié. Les variantes régionales ou orales non standards sont exclues du générateur normatif (de même que les emprunts explicitement bannis comme `yemken`).

2. **Thèmes verbaux explicites (`dev/themes.tsv`)** : les radicaux des 4 thèmes aspectuels ne sont jamais devinés automatiquement. Chaque verbe déclare ses thèmes attestés dans `dev/themes.tsv`.

3. **Automatiser le tronc commun, bloquer les exceptions** : toute règle générative ou syntaxique s'applique par défaut aux classes régulières et est explicitement bloquée par balise sur les exceptions (noms invariables `N_INV`, sous-classe `N_M_WA`, verbes à préfixe `V_PREF_I`, expressions figées).

4. **Orthographe canonique (`kab_Latn`) et clitiques** :

   * Encodage UTF-8 NFC strict. Les **33 lettres canoniques** de `kab_Latn` (points de code alignés sur la *Spécification de collation kabyle v0.8* §3.1) **DOIVENT** être exactement :
     `a ɛ b c č d ḍ e f g ǧ h ḥ i j k l m n q ɣ r ṛ s ṣ t ṭ u w x y z ẓ`
     *(rejet strict des faux-amis : `γ` grec ≠ `ɣ` U+0263, `ε` grec ≠ `ɛ` U+025B, `ğ` turc U+011F ≠ `ǧ` U+01E7 ; les scripts de mining **NE DOIVENT PAS** utiliser de classes larges type `À-ÿ` qui capturent `é`/`à`/`ç` ou `o`/`p`/`v` hors noms propres et emprunts non berbérisés).*

   * **Statut de `ʷ` (U+02B7) — génération normative vs collation** : dans le générateur normatif kabyle (`kab_Latn`), le signe `ʷ` **NE DOIT PAS** être généré ; un `ʷ`, `˚` ou `°` dans une entrée kabyle est une erreur à signaler, jamais à convertir silencieusement (à ne pas confondre avec le tachelhit `shi_Latn`, où `ʷ` est légitime, ex. `akkʷ`). Cette interdiction concerne la *génération normative* et ne contredit pas la *Spécification de collation kabyle v0.8* (§3.2 / §4.7), qui trie provisoirement `ʷ` comme variante tertiaire de `w` lorsqu'elle reçoit une chaîne arbitraire en entrée.

   * En génération, les clitiques sont **toujours** séparés par un trait d'union (`beqqu-as-d`, `awi-yas-t-id`), jamais collés sans tiret.

   * La tolérance aux saisies informelles (`gh`, `3`, `γ`, `ε`) est isolée dans un mode d'analyse dédié (`kab-norm`) et ne pollue pas le pipeline normatif principal.

   * Un éventuel mode **`kab_Tfng`** (néo-tifinagh) sera branché ultérieurement par transducteur `Latn ↔ Tfng` sans dupliquer le cœur morphologique (voir `amazigh-tagset-v1.md`).

5. **Validation continue** : toute modification de `.lexd`, `.twol`, `.rlx`, `.dix`, `.lsx` ou `.t1x` doit passer les suites automatisées (`tests/run.py`, `tests/run_extra.py`, `tests/eng-kab-morphosyntax.tsv`, `tests/eng-kab-pregen.tsv`) et la CI GitHub Actions (`.github/workflows/ci.yml`), avec évaluation sur split gelé étanche (`tests/frozen_test.tsv`, `5 000` paires hors `train[:25000]`).

6. **Séparation des langues amazighes** : **Tamazight** est une famille de langues (code ISO 639-2/639-5 **`ber`**) et non une langue parente traduisible via `_variante`. Chaque langue (`kab`, `rif`, `shi`, `shy`, `zgh`, `tzm`) dispose de son propre dépôt monolingue ISO 639-3 ; le mécanisme `@variante` est réservé aux variations internes d'une même langue (modèle `apertium-oci`).

## 2. Architecture et fichiers du dépôt

| Fichier / Dossier | Rôle | Statut | 
| ----- | ----- | ----- | 
| `apertium-kab.kab.lexd` | Morphologie et lexique monolingue (`N_INV`, `N_M_WA`, `V_PREF_I`, thèmes) | `[EN PLACE]` | 
| `apertium-kab.kab.twol` | Morphophonologie (état d'annexion, épenthèse `e`, apophonie, clitiques, assimilations) | `[EN PLACE]` | 
| `apertium-kab.kab.rlx` | Règles de désambiguïsation CG-3 | `[EN PLACE]` | 
| `apertium-kab.kab.lsx` | Segmentation / recollage des sous-tokens clitiques (`+`) | `[PRÉVU]` | 
| `kab.preferences.xml` / `*.genprefs.rlx` | Préférences de génération (norme par défaut vs variantes) | `[PRÉVU]` | 
| `dev/tags.tsv` | Registre canonique des balises `<sdefs>` | `[EN PLACE]` | 
| `dev/themes.tsv` | Table explicite des thèmes verbaux (`1 155` lemmes / `6 064` lignes) | `[EN PLACE]` | 
| `dev/families.xml` | Déclaration de la famille amazighe (`id="ber"`) | `[EN PLACE]` | 
| `dev/extract_candidates.py` & `dev/apply_candidates.py` | Extraction sur split mining (`train[:25000]`) + filtrage NFC/liste noire + double-check round-trip `autogen` | `[EN PLACE]` | 
| `kab-eng.dix` | Dictionnaire bilingue `apertium-kab-eng` (MWE prioritaires) | `[EN PLACE]` | 
| `apertium-kab-eng.kab-eng.lsx` / `.eng-kab.lsx` | Séquences discontinues (`ur … ara`, *phrasal verbs*) | `[EN PLACE]` | 
| `apertium-kab-eng.kab-eng.lrx` / `.eng-kab.v.lrx` | Sélection lexicale contextuelle + préférences (`-m`) | `.lrx` `[EN PLACE]` ; `.v.lrx` `[PRÉVU]` | 
| `apertium-kab-eng.kab-eng.t1x` / `.eng-kab.t1x` | Transfert structurel, négation, génitif, `ADJ`/`NUM`/`vbmod` | `[EN PLACE]` | 
| `apertium-kab-eng.eng-kab.t3x` | Postchunk (`macci_d` → `mačči d`, gestion des blancs) | `[EN PLACE]` | 
| `apertium-kab-eng.eng-kab.pregen.rlx` | Pré-génération CG-3 (`<ann>` après `ANN_PREPS`, garde-fou `N_INV`, `*word` préservé via `cg-proc -n`) | `[EN PLACE]` | 
| `*.biprefs.rlx` | Préférences lexicales bilingues (variantes régionales) | `[PRÉVU]` | 
| `modes.xml` | Modes (`kab-eng`, `eng-kab`, élagage HFST, repliement espaces `$ {2,}^ → $ ^`) ; `kab-norm` / variantes | `[EN PLACE]` (`kab-norm` `[PRÉVU]`) | 
| `tests/` | `pairs.tsv`, `analyze_only.tsv`, `gold.tsv`, `forbidden.tsv`, `run.py`, `run_extra.py`, `eng-kab-morphosyntax.tsv`, `eng-kab-pregen.tsv`, `frozen_test.tsv`, `eval_frozen.py` | `[EN PLACE]` (`apertium-regtest`, `testvoc` `[PRÉVU]`) | 
| `pology/lang/kab/rules/` | Règles KDE/Lokalize dérivées (`annex-state.rules`, `orthography.rules`, `typography.rules`, `terminology.rules`) | `[EN PLACE]` | 

## 3. Jeu de balises (`<sdefs>`) — Stratégie `v0.5.x` vs `v0.6`

Le jeu de balises actuel est **gelé pour `v0.5.x`** afin de stabiliser la couverture (`<past>`, `<neg>`, `<prs>`, `<impf>`, `<prt>`, `<pprs>`, `<prn><obj>`, `<iobj>`, `<dir>`, `<dem>`, `<px>`, `<vbdo>`). La normalisation complète est planifiée pour la **`v0.6`** (alignée sur `amazigh-tagset-v1.md`).

### 3.1 Catégories et ordre canonique des traits (`v0.6`)

* **Catégories** : `<n>`, `<np>` (`<ant>`, `<top>`), `<vblex>`, `<adj>`, `<adv>`, `<prn>`, `<pr>`, `<det>`, `<num>`, `<cnjcoo>`, `<cnjsub>`, `<aux>` (copule `d`), `<part>` (particules préverbales, négatives, directionnelles), `<ij>`, `<sent>` / `<cm>`.

* **Nom (`<n>`)** : `lemme<n><genre><nombre><état>[<px>]` (`<m>`/`<f>`, `<sg>`/`<pl>`, `<el>`/`<ann>`). Lorsque état d'annexion et possessif se cumulent, l'ordre canonique vérifié dans `apertium-kab.kab.lexd` **DOIT** être strictement **`<ann><px>`** (`16` attestations, `0` pour `<px><ann>`, ex. `ameltaɣ<n><m><pl><ann><px><p3><sg>:yimeltaɣen-is`).

* **Verbe (`<vblex>`)** : `lemme<vblex><type><thème><pers><nb><genre>` (`<actv>`/`<stat>`, `<pret>`/`<pret_neg>`/`<aor>`/`<impf>`/`<imp>`/`<pp>`/`<pp><neg>`).

### 3.2 Table de migration `v0.5.x → v0.6`

| Balise `v0.5.x` | Balise cible `v0.6` | Portée / Note | 
| ----- | ----- | ----- | 
| `<past>` | `<pret>` | Prétérit affirmatif | 
| `<neg>` | `<pret_neg>` | Prétérit négatif (libère `<neg>` pour `<pp><neg>`) | 
| `<prs>` | `<aor>` | Aoriste simple (`<impf>` inchangé) | 
| `<pprs>` | `<pp>` | Participe | 
| `<prt>` | `<part>` / `<aux>` | Sépare les particules (`ad`, `ur`, `ara`, `-d`) de la copule `d` | 
| `<prn><obj>` | `<prn><do>` | Clitique objet direct | 
| `<iobj>` | `<prn><io>` | Clitique objet indirect | 
| `<dir>` | `<part><dir>` (+ `<prox>`/`<dist>`) | Particule directionnelle | 
| `<dem>` | `<det><dem>` / `<prn><dem>` | Selon fonction syntaxique (`CG-3`) | 
| `<px>` | `<prn><pos>` | Possessif nominal | 
| *(état non marqué)* | `<el>` / `<ann>` | État libre par défaut sur `<n>` | 
| *(aspect non marqué)* | `<actv>` / `<stat>` | Selon `dev/themes.tsv` | 

## 4. Morphologie nominale et état d'annexion (`<el>` vs `<ann>`)

Chaque nom variable est enregistré sous **un seul lemme** (forme de citation à l'état libre). La forme d'annexion est générée via `lexd` + `twol`.

### 4.1 Mutations des noms masculins (`EL → EA`)

| Initiale EL | Classe / Contexte | Mutation standard | Variante classique / dialectale | Exemples | 
| ----- | ----- | ----- | ----- | ----- | 
| `a-` | `a + CC...` (groupe ou géminée) | `u-` | `we-` | *axxam* → *uxxam / wexxam* ; *aqcic* → *uqcic / weqcic* | 
| `a-` | `a + CVC...` (consonne simple + voyelle pleine) | `u-` | `u-` | *adrar* → *udrar* ; *afus* → *ufus* | 
| `a-` | Sous-classe lexicale **`N_M_WA`** | `wa-` | `wa-` | *aman* → *waman* ; *awal* → *wawal* | 
| `a-` | Sous-classe **`N_M_ALT`** (alternance attestée) | `u-` / `wa-` | `we-` / `u-` | *argaz* → *urgaz / wergaz* | 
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

### 4.3 Noms invariables (classe `N_INV`, protégée de `.twol`)

* **Parenté sans voyelle initiale** : `baba`, `yemma`, `gma`.

* **Initiales consonantiques** : `fad`, `laẓ`, `seksu`.

* **Noms en `ta-` constante** : `tala`, `tama`.

* **Emprunts non berbérisés à article figé (`l-`, `ṣ-`, `ṭ-`, `s-`)** : `lweqt`, `ṭṭabla`, `ssuq`. À l'inverse, les **emprunts berbérisés** à préfixe `(t)a-`, `(t)i-`, `(t)u-` (ex. *akamyun*, *taktabt*, *itrakturen*, *timdinin*) suivent toute la morphologie régulière et n'entrent **pas** dans `N_INV`.

* **Classe fermée féminine invariable en `ta-`** : `taddart`, `tafat` (*n tafat*, jamais `*n tfat` — à distinguer de `tfat`/`tfateḍ`, conjugaison du verbe *fat* « passer »), `tasa`, `tadimt`, `tasga`.

### 4.4 Pluriels, voyelles constantes et dérivation nominale

* **Voyelles initiales alternantes vs constantes (`[+C]`)** : distinction phonologique (Basset & Picard) entre voyelles soumises à la réduction à l'état d'annexion / alternance `a- → i-` au pluriel, et voyelles constantes.

* **Pluriels** : prise en charge des pluriels **externes** (suffixation + alternance initiale), **internes / brisés** (ex. *taddart → tuddar*), **mixtes** et **supplétifs**. En kabyle standard, le pluriel généré canonique de `tameṭṭut<n><f><pl>` est **`tilawin`** (`lxalat` étant également attesté en usage ; la forme régularisée `timeṭṭutan` est restreinte à `Dir/LR` en analyse uniquement). Piège lexical à ne pas confondre : **`tudrin`** est le pluriel de `taddart` (*village*), jamais de `tudert` (*vie*).

* **Opposition collectif vs nom d'unité** : dérivation collectif ↔ nom d'unité féminin (`ta-…-t`).

* **Dérivation nominale (`V → N`)** : nom d'action (*masdar*), nom d'agent (`am-`/`im-`, féminin `tam-…-t`), diminutifs / féminisations (`ta-…-t`).

* **Possession inaliénable (parenté)** : paradigme possessif spécifique sur une classe fermée (`baba`, `yemma`, `gma`, etc.) avec épenthèse **`-t-`** au pluriel (`gma-tneɣ`, `gma-twen`, `gma-tkent`, `gma-tsen`, `gma-tsent`), à distinguer d'un nom commun à finale vocalique comme `tama` (`tama-w`, `tama-nneɣ`).

* **Numéraux** : opposition masculin/féminin sur les premiers cardinaux (`yiwen`/`yiwet`, `sin`/`snat`), et construction avec `n` + `<ann>` au-delà.

## 5. Morphologie verbale (4 thèmes, accord, dérivation)

### 5.1 Les 4 thèmes aspectuels (`dev/themes.tsv`)

1. **Prétérit affirmatif** (`<past>` / `<pret>`).

2. **Prétérit négatif** (`<neg>` / `<pret_neg>`) : employé dans `ur + [Prét. Nég.] + ara`.

3. **Aoriste simple** (`<prs>` / `<aor>`) : employé avec `ad` (`ad + [Aor.]`) et au futur négatif (`ur + ad + [Aor.] + ara`).

4. **Aoriste intensif** (`<impf>`) : habituel/progressif et `ur + [Aor. Int.] + ara`.

5. **Emplois syntaxiques clés** :

   * **Aoriste nu (*bare / framed / chained aorist*, Manseri 1999)** : en position non initiale (après impératif, prétérit ou subordonnée temporelle), un verbe à l'aoriste sans `ad` hérite de la valeur aspectuo-temporelle du cadre précédent.

   * **Modaux impersonnels (`ilaq`, `yessefk`)** : suivis de `ad` + aoriste (ou intensif).

### 5.2 Accord sujet des verbes d'action (`<actv>`) et préfixes (`y-` / `ye-` / `i-`)

Pour les verbes réguliers, les préfixes personnels (`3sg.M`, `2sg`/`3sg.F`/`2pl`, `1pl`) dépendent dans `.twol` de l'attaque du thème :

| Début du thème | `3sg.M` | `2sg` / `3sg.F` / `2pl` | `1pl` | Exemples | 
| ----- | ----- | ----- | ----- | ----- | 
| **Voyelle** (`V...`) | `y-` | `t-` | `n-` | *yufeg*, *tufeg*, *nufeg*, *yura* | 
| **Deux consonnes ou géminée** (`CC...`, réguliers) | `ye-` | `te-` | `ne-` | *yekcem*, *tekcem*, *nekcem*, *yenna*, *yečča*, *yeffeɣ* | 
| **Consonne + voyelle** (`CV...`) | `i-` | `t-` | `n-` | *ad iruḥ*, *ad truḥeḍ*, *ad nruḥ* | 

* **Exceptions lexicales en `i-` (`V_PREF_I`)** : verbes à attaque `CC...` prenant `i-` au lieu de `ye-` (*irwi*, *izmer*, *imɣur*), marqués explicitement dans `.lexd`.

* **Désinences** (`1sg`/`2sg` avec apophonie `-a → -i` au prétérit : `bna → bniɣ`, `tebniḍ`) :

  * `1sg` : `∅ … -eɣ` | `2sg` : `t-/te- … -eḍ` | `3sg.M` : `y-/ye-/i- … ∅` | `3sg.F` : `t-/te- … ∅`

  * `1pl` : `n-/ne- … ∅` | `2pl.M` : `t-/te- … -em` | `2pl.F` : `t-/te- … -emt` | `3pl.M` : `∅ … -en` | `3pl.F` : `∅ … -ent`

* **Impératif (`<imp>`)** : `2sg` = `thème` (*ruḥ*, *awi*) ; `2pl.M` = `thème + -et/-t` ; `2pl.F` = `thème + -emt/-mt`.

* **Prohibitif asymétrique (Mettouchi 2018)** : l'aoriste simple est exclu à l'impératif négatif. La forme standard combine **`ur` + thème d'aoriste intensif (`<impf>`) + désinences d'impératif** (`-∅`, `-et`, `-emt`) + `ara`.

* **Participe (`<pprs>` / `<pp>`)** : affirmatif = `3sg.M + -n` (`yuran`, `yarun`, `yettarun`) ; négatif = `n- + thème (<neg> ou <impf>) + -n` **sans préfixe `y-`** (`ur nurin`, `ur nettarun`).

### 5.3 Verbes d'état (`<stat>`, *imyagen n tɣara*)

* Aux deux aoristes : conjugaison identique aux verbes d'action.

* Au prétérit : **zéro préfixe personnel**, 5 suffixes : `1sg: -eɣ` | `2sg: -eḍ` | `3sg.M: -∅` | `3sg.F: -et` | `1pl/2pl/3pl: -it`.

* **Contraintes** : pas d'apophonie `-a → -i` (`ggami → ggumaɣ`) ; maintien de la géminée finale devant `-eɣ` (`mellul → melluleɣ`, jamais `*melluɣ`).

### 5.4 Dérivation verbale et alternances morphophonologiques (`.twol`)

* **Dissimilation de labialité du réciproque** : `/m-/` → `[n]` devant toute racine contenant une labiale (`b`, `f`, `m`, `w`).

* **Harmonie de sibilance du causatif (`s-`/`ss-`)** : assimilation avec les sifflantes, chuintantes et emphatiques de la racine.

* **Alternance simple / tendue (gémination morphologique)** : marque de l'aoriste intensif (`<impf>`), du passif (`ttw-`/`ttu-`) et de certains dérivés nominaux (`ɣ → qq`, `y → gg`, `w → bb`).

* **Épenthèse du schwa `e` et assimilations** : insertion de `e` dans les groupes lourds (`CCC`, `CC#`), assimilations de voisement/emphase aux frontières. Aucune labialisation notée `ʷ` en kabyle.

## 6. Pronoms, clitiques et allomorphie (`.lexd`, `.twol`, `.lsx`)

### 6.1 Ordre canonique

* **Enclise (indicatif sans particule préverbale)** : `Verbe + IO + DO + [DIR]` (`fkan-as-t-id`, `beqqu-as-d`).

* **Impératif (norme de génération)** : `Verbe_Imp + IO + DO + [DIR]` (`awi-yas-t-id`, `efk-as-t-id`). L'ordre inverse `DO + IO` n'est pas généré par défaut.

* **Proclise (après `ad`, `i`, `ur`/`wer`, `ara`, `la`, `mi`, `ay`, `imi`)** : `Particule + IO + DO + [DIR] + Verbe` (`ad ak-t-id-yini`).

* **Exceptions écartées** : les inversions disputées à l'indicatif (`fukken-t-ak`, `ttaran-t-as`, `ɣlin-t-ak`) ne sont pas généralisées.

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

   * **`-id` / `-in`** uniquement après un **DO** à finale consonantique (`-t-id`, `-t-in`, `-tt-id`, `-k-id`, `-k-in`, `-kem-id`, `-ken-id`, `-kent-id`, `-ten-id`, `-tent-id`, `ad t-id-yawi`).

   * **`-d` / `-n`** directement après le verbe, un **IO**, ou un DO vocalique (`-yi-d`, `-yi-n`).

   * **`d-` préverbal** : après une particule préverbale (`ad`, `ur`), le ventif se place **avant** le verbe avec trait d'union (`ad d-yas`, `ur d-ttaseɣ ara`, `ur d-iruḥ ara`) ; à l'accompli affirmatif sans particule, il suit le verbe (`yusa-d`). Pour *come*, `eng-kab` génère toujours le ventif.

2. **Possessif 3sg `-s` / `-is`** : `-s` après voyelle ; `-is` dominant après consonne. Balise canonique dans `apertium-kab.kab.lexd` : **`<px><p3><sg>` épicène** (sans `<m>` ni `<f>`).

3. **Aphérèse `1pl`** : `aɣ` → `ɣ-` après particule préverbale (avec tiret, distinct du suffixe sujet 1sg `-ɣ`).

4. **Épenthèse `[j]` sur `ak`/`am`/`as`** : interdite après consonne ; attestée après voyelle (`awi-yas-t-id`, `-yak`/`-yam` en analyse) ; aucune épenthèse après consonne en génération.

## 7. Règles CG-3 et syntaxe fine (`apertium-kab.kab.rlx`)

1. **Désambiguïsation de `d`** :

   * `d` + `<el>` → copule (`<aux>`), sauf si le nom sert de sujet de prédication non verbale (`<ann>`, Mettouchi & Frajzyngier).

   * `d` + `<ann>` → coordination (`<cnjcoo>`).

   * **`d` devant `N_INV` (`<el>` = `<ann>`)** : copule (`<aux>`) par défaut (*tin d yemma*) ; coordinations figées (*baba d yemma*) déclarées comme MWE dans `kab-eng.dix`.

2. **Désambiguïsation `<ann>` vs `<el>`** :

   * **`<ann>`** après : sujet postverbal (même non adjacent), objet direct lexical redoublé par clitique objet, `deg`, `seg`/`si`, `ɣer`, `ɣef`, `fell`, **`s` instrumental**, `ger`, `zdat`, `ddaw`, `nnig`, prépositions composées (ex. *sennig*), `n` génitif, morphèmes relationnels (`bu`, `m`, `we`, `at`, `sut`), cardinaux `1–10` et composés terminés par `1–10` (`n` au-delà).

   * **`<el>`** après : objet direct postverbal non redoublé, sujet préverbal topicalisé, copule `d` (prédicat), `ar`, `qbel`, `mebla`, `amzun d`, vocatif `a` (devant consonne) / `ay` (devant voyelle), et **`s` directionnel**.

   * **Verbes labiles (> 250 lemmes)** : sans clitique objet, `[N_ABS V]` indique un sujet intransitif ; après le verbe, l'état nominal départage sujet (`<ann>`) et objet (`<el>`).

3. **Double valeur de `s` (`kab → eng`)** : `s` + `<ann>` → instrumental (*with*) ; `s` + `<el>` → directionnel (*towards / to*).

4. **Désambiguïsation `ɣ-` vs `-ɣ`** : proclitique `1pl` après particule préverbale et suivi d'un tiret ; suffixe sujet `1sg` en finale de verbe.

5. **Effacement de `n` génitif en surface** : constructions de parenté courantes (*mmi-s ɛemmi*, *axxam jeddi*) à traiter en MWE, règle `CG-3`/`.lsx` ou dans `kab-norm`.

6. **Clivées et focalisation (`d X i ...`)** : `<el>` sur le constituant focalisé à gauche, proclise des clitiques après `i`/`ara`, participe (négatif `n-…-n` sans `y-` sous `ur`) si le sujet est focalisé.

7. **Homographes grammaticaux et verbaux prioritaires** :

   * **`ara`** : négatif si `ur` apparaît à gauche dans la même clause ; sinon relatif/subordonnant devant aoriste ou proclitique.

   * **Thème verbal sous `ur … ara` et `ad`** : `<neg>` (`<pret_neg>`) / `<impf>` / participe négatif sous `ur` ; `<prs>` (`<aor>`) après `ad`.

   * **`i`** : datif devant `<ann>` ; relatif/focalisateur devant verbe, participe ou proclitique.

   * **`<n>` vs `<adj>` vs `<vblex><stat>`** : `<adj>` après `<n>` ; `<n>` après préposition sans nom tête ; `<vblex><stat>` après pronom sujet ou sous `ur … ara`.

   * **Syncrétisme `t-` (`2sg` vs `3sg.F`)** : résolu par pronom sujet (`kečč`/`kemm` vs `nettat`), vocatif `a ...` ou sujet féminin singulier.

   * **`ar`, `a` vocatif, `ma`/`mi`/`imi` et majuscule initiale** : `ar` préposition devant `<el>` vs conjonction devant verbe ; `a` vocatif en début de clause devant `<el>` ; interrogatif (avec `?`) vs subordonnant ; bloquer `<np>` par défaut sur les noms communs majusculés en début de phrase.

## 8. Pipeline d'alimentation, transfert et élagage (`apertium-kab-eng`)

1. **Sources monolingues (`apertium-kab`)** : `taqbaylit/hunspell-kab`, `taqbaylit/kabyle-toponyms`, `taqbaylit/kabyle-named-entities`, validés sur `taqbaylit/tatoeba-kabyle-mono-cleaned`.

2. **Dictionnaire bilingue et `.lrx`** : extraction depuis `taqbaylit/tatoeba-en-kab` (`train[:25000]`, hors split gelé), `taqbaylit/kabyle-english-TM` et `taqbaylit/weblate-kabyle`. Pour l'analyse en lot : utiliser **`kab-morph`** (HFST) côté kabyle et **`apertium-destxt | lt-proc -w eng.automorf.bin`** côté anglais, avec double-check round-trip `autogen` obligatoire. Côté `apertium-eng`, respecter la graphie britannique (`r="LR"` `recognise`, en gardant `r="RL"` `recognize` si besoin).

3. **Transfert structurel (`.t1x`)** : réordonnancement VSO ↔ SVO, négation `ur … ara`, accord/place `ADJ`/`NUM`, modaux (`vbmod.*`, `yessefk`/`laq`), interrogatifs (`anwa`/`anta`/`acu`/`anda`/`ayen`/`melmi` + `i`), fusion `DET.pos + NOM → NOM-possessif`.

4. **Point de décision unique `<ann>`/`<el>` en génération (`eng → kab`)** : `.t1x` attribue l'état sur les constructions directes ; `eng-kab.pregen.rlx` (`cg-proc -n`) résout les cas restants avec garde-fou `N_INV` et repli `<el>`.

   * **Séparation `d<pr>` vs `d<prt>`** : `eng-kab.pregen.rlx` **DOIT** déclencher `<ann>` après **`d<pr>`** (« et », présent dans `LIST ANN_PREPS`), et **NE DOIT PAS** déclencher `<ann>` après la copule **`d<prt>`** (qui laisse `<el>`).

5. **Repliement d'espaces après suppression de tokens (`modes.xml`)** : lorsqu'une règle `t1x` supprime une unité lexicale via `<action/>` vide (ex. `REGLA: DROP DET`, `REGLA: DROP ADJ_OWN`), Apertium conserve les deux blancs adjacents (`103` doubles espaces / `500` phrases observés avant correctif). Le pipeline `eng-kab` **DOIT** appliquer `s/\$ {2,}\^/$ ^/g` dans le filtre `sed` post-`t3x` de `modes.xml` (ne modifie ni l'indentation, ni les tabulations, ni les superblanks HTML).

6. **Élagage HFST** : le monolingue reste complet ; la paire élague les transducteurs sur `kab-eng.dix` (conséquence : un mot connu de `apertium-kab` mais absent de `kab-eng.dix` sort en `*`, non en `@`, et n'est pas vu sous sa catégorie lexicale par `t1x`).

## 9. Préférences de variantes et normes de sortie (`[PRÉVU]`)

Sur le modèle d'`apertium-oci`, un seul cœur lexical analyse les variantes attestées et la norme de sortie est pilotée par `kab.preferences.xml` :

1. **`apertium-kab.kab.genprefs.rlx`** : `NORM-2010` par défaut (`uxxam`, `urgaz`, `yixxamen`) vs `VAR:phon_clas` (`wexxam`, `wergaz`, `yexxamen`).

2. **`apertium-kab-eng.eng-kab.biprefs.rlx`** : cohabitation de variantes lexicales régionales dans `kab-eng.dix`.

3. **`apertium-kab-eng.eng-kab.v.lrx` (`lrx-proc -m`)** : séparation entre désambiguïsation contextuelle et choix stylistiques/terminologiques.

## 10. Mécanismes avancés, `.lsx`, transfert `eng ↔ kab` et `kab-norm`

### 10.1 Placement automatique des clitiques

Traduction séparée du verbe et des pronoms dans le `bidix`. Le transfert (`.t1x` + `.lsx`) place les clitiques en **proclise** devant le verbe après particule préverbale (`ad`, `ur`, `i`, `la`, `ara`, `mi`) et en **enclise `IO + DO + [DIR]`** à l'indicatif nu et à l'impératif (`awi-yas-t-id`).

### 10.2 Catalogue `.lsx` (`apertium-separable` / `lsx-proc`)

* **`kab-eng.lsx`** : négation verbale discontinue `ur + [clitiques?] + VERB + ara` ; extensions cibles `ur … ula d`, `ur … acemma`, `ur … yiwen`.

* **`eng-kab.lsx` (*phrasal verbs*, format bidix RL `<r>verb<g><b/>part</g><s n="vblex"/></r>`)** :

  * **Actifs** : *look for*, *wake up*, *come back*, *go out*, *get out*, *get up*, *come in*, *go back*, *get back*, *sit down*, *stand up*, *shut up*, *turn off*.

  * **Extensions cibles** : *hurry up*, *find out*, *give up*, *turn on* (avec liaison aux directionnels `-d`/`-id` vs `-n`/`-in`).

### 10.3 Règles de transfert `eng ↔ kab` (`.t1x`)

* **`kab-eng.t1x` `[EN PLACE]`** : `UR + AD + VERB`, `UR + VERB`, `DROP ARA`, `DROP AY`, `PRN + D`, `PR + PX`, `NOM (strip ann)`, `ADJ (strip gender/number)`, `VBSER (ili)`, `IMAN`, `YESSEFK/LAQ + AD + VERB` (`must`), `ITG + I` (`who is` / suppression du `i` relatif).

* **`eng-kab.t1x` `[EN PLACE]`** : `PRN + BE + ADJ (stat)`, `HOW + FAR`, `DO + PRN + VERB`, `PRN + DO + NOT + VERB` (`ur … ara`), `ADJ NOM → NOM ADJ`, `NUM (sp)`, `vbmod.*`, prohibitif `don't + V!` → `ur + <impf_imp> + ara`, réfléchis `iman-*`.

* **Contraintes vérifiées dans `kab-eng.t1x`** :

  * **Validité `transfer.dtd`** : `<choose>` englobe toujours `<out><chunk>…</chunk></out>`, jamais `<lu>` à l'intérieur d'un `<chunk>`.

  * **Cibles `tl` `<adj>` (verbes d'état `r="LR"` → `<adj>` / `<adj><sint>`)** : dans **toutes** les règles verbales (`AD+VERB`, `D+VERB`, `YESSEFK/LAQ+AD+VERB`, etc.), tester `a_vtype == adj`, supprimer `<inf>`/`<pres>`/`<past>` et préserver `<a_sint>`, en insérant `be<vbser.inf>` après `will`/`must`.

  * **Cibles `tl` `<num>` (`REGLA: NOM`)** : tester `a_pos == num` pour émettre `<num><pl>` au lieu de `<n><sg>` (ex. `tlatin` → `thirty<num><pl>`).

* **Chantiers prioritaires** : fusion complète `DET.pos + NOM → NOM-possessif`, progressif `be + V-ing → la + <impf>`, futur `will + V → ad + <aor>`, réduction du *pro-drop* en `eng-kab`, restitution du pronom sujet et présent négatif en `kab-eng` (`ur ssineɣ ara` → *I don't know*).

### 10.3bis Pièges techniques vérifiés (`t1x` / `lt-trim`)

* **`<cat-item lemma="..."/>`** : dans Apertium `t1x`, l'attribut `lemma` matche le lemme **source** (`sl`), jamais le lemme cible (`tl`).

* **Règles sur mot source absent du bidix** : `lt-trim` élaguant avant `t1x`, toute règle ciblant un mot anglais absent du bidix requiert une entrée `r="RL"` dans `kab-eng.dix`. Si ce mot peut aussi apparaître isolément hors du motif multi-mots, une règle de repli `DROP` **DOIT** empêcher les fuites de génération (ex. `#iman` sur `own<adj>`).

* **Virgule collée sans espace (`ADJ , ADJ NOM`)** : la sortie du séparateur vide après la virgule peut absorber le premier `<b/>` ; vérifier la surface finale générée (un `<b/><b/>` entre `nom` et `adj1` produit un espace simple correct sur `asmel ilelli`).

### 10.4 Garde-fous syntaxiques et anomalies connues

* **Pont `be + ADJ` ↔ Verbe d'état (`<stat>`)** : activé **uniquement** si l'entrée cible porte explicitement `<stat>` dans `kab-eng.dix`.

* **Génitif automatique `N1 + N2 → N2 n N1<ann>`** : appliqué en dernier recours ; toute MWE de `kab-eng.dix` est prioritaire.

* **Indénombrables** : on **NE DOIT PAS** forcer de pluriel artificiel sur `tudert` (ne jamais utiliser `tudrin`, pluriel de `taddart`) ni sur `tayri`.

* **Verbes d'état vs `<adj>` (`mecṭuḥ`, `ḥmu`)** : ces entrées sont enregistrées comme `<vblex>` d'état dans `apertium-kab.kab.lexd` ; leur émission en `<adj>` côté `eng-kab` génère directement `#mecṭuḥ` / `#ḥmu` dans le benchmark gelé (à résoudre côté transfert, sans créer de faux `<adj>` dans le monolingue).

* **Anomalies d'étiquetage corrigées (`c4b4d97` / `d598e54`)** : `ɣas` (`<cnjsub>`) et `nezzeh` (`<adv>`) ont été purgés de leurs anciens paradigmes verbaux fictifs (`-162` lignes `<vblex>`) et ne doivent pas être réintroduits comme `<vblex>`.

### 10.5 Mode séparé de normalisation clavier (`kab-norm`) — `[PRÉVU]`

Pipeline isolé du mode normatif : `texte brut → normalisation permissive (spellrelax / HFST) → kab.automorf.bin → CG-3 → kab.autogen.bin → kab_Latn UTF-8 NFC`.

| Catégorie | Entrée non standard | Cible canonique | Condition | 
| ----- | ----- | ----- | ----- | 
| Faux-amis grecs | `γ`, `ε` | `ɣ`, `ɛ` | Remplacement direct UTF-8 NFC | 
| Signe `ʷ` et substituts | `ʷ`, `˚`, `°` | aucune | Rejeter et signaler ; test négatif dans `tests/forbidden.tsv` | 
| Digraphes / chiffres | `gh`, `3`, `tc`, `dj` | `ɣ`, `ɛ`, `č`, `ǧ` | Vérifié dans `kab.automorf.bin` | 
| Points souscrits absents | `d`, `h`, `r`, `s`, `t`, `z` | `ḍ`, `ḥ`, `ṛ`, `ṣ`, `ṭ`, `ẓ` | Uniquement si forme attestée non ambiguë | 
| Clitiques détachés | `abrid iw` | `abrid-iw` | Aligné avec `pology/lang/kab/rules/orthography.rules` | 

### 10.6 Discipline de tests (`apertium-regtest`)

Toute nouvelle règle `.t1x`, `.rlx`, `.lsx` ou `.twol` devrait inclure au moins **2 phrases positives** et **1 contre-exemple négatif**.

## 11. État vérifié et critères de validation (instantané `2026-12-26`)

Évaluation étanche sur **`tests/frozen_test.tsv`** (`5 000` paires échantillonnées avec `random.Random(42).sample` sur `train[25000:]` de `taqbaylit/tatoeba-en-kab`, jamais utilisées pour l'extraction lexicale) et sur le corpus Tatoeba tachelhit `abdelhaqueidali/Tashelhit-Tifinagh-Latin-Parallel-Tatoeba-Dataset` (`shi_tifinagh.tsv`, licence CC-BY 2.0, `[:18000]` exploration, `[18000:]` réservé).

| Composant / Direction | Couverture / Scores vérifiés | Tests automatisés | Maturité | 
| ----- | ----- | ----- | ----- | 
| `apertium-kab` (monolingue) | Couverture `automorf` non élagué : **`86,28 %`** (`29 316 / 33 978`) | `run.py` **`10 703/10 703`**, `run_extra.py` **`0` échec** (`29` gold, `33` analysis-only, `13` forbidden) | Pré-release solide | 
| `kab-eng` (`5 000` paires) | `* = 6 068` · `@ = 0` · `# = 12` · `TER = 89,73 %` · `chrF++ = 23,11` · `BLEU = 3,54` | CI verte (`eval_frozen.py`), `PROBLEMS` + OFTC (`83af8c7`) | Incubateur / *nursery* | 
| `eng-kab` (`5 000` paires) | `* = 4 844` · `@ = 3` · `# = 103` · `TER = 96,65 %` · `chrF++ = 20,52` · `BLEU = 2,30` | `morphosyntax`: **`54/54`**, `pregen`: **`18/18`**, doubles espaces `103 → 0` / 500 phrases, `PROBLEMS` + OFTC (`83af8c7`) | Incubateur / *nursery* | 
| `apertium-shi` (monolingue) | Couverture `shi_latn` (`[:18000]`) : **`50,94 %`** (`40 640 / 79 782`) | `tests/run.py` **`103/103`**, CI verte (zéro `γ`/`ε`/`˚`/`°`) | Socle fonctionnel | 
| `apertium-kab-shi` (hub `ber`) | `bidix` `172/208` LR · `176/213` RL · `58/58` formes bout en bout propres | `test_transfer.py` **`2/2`** (`ur + V + ara` ↔ `ur + V`), live Render | Socle fonctionnel | 
| `pology/lang/kab/rules/` | 408 règles `annex-state` + orthographe/typo/termino | `posieve check-rules -slang:kab` | En place | 

**Critères de passage avant tag `v0.5.5` finale** : 0 erreur `#` hors limites *upstream* (`#Kabyle`), 0 régression sur toutes les suites ci-dessus (`apertium-kab` `d598e54`, `apertium-kab-eng` `83af8c7`), et ajout progressif d'`apertium-regtest` / `testvoc`.

## 12. Feuille de route (`v0.6+`)

* **Migration des balises (`v0.6`)** : exécution du §3.2 alignée sur `amazigh-tagset-v1.md` (support optionnel `kab_Tfng`).

* **Hub inter-amazigh (`ber`)** : le socle **`apertium-kab-shi`** (`kab|shi` et `shi|kab`) est opérationnel et en ligne sur Render via `kabyle-specs/apertium-html-tools` (`ENABLE_EXPERIMENTAL_BER=1`) ; extension progressive par **paradigmes `.lexd`** et validation par lots TSV (plutôt que forme par forme), puis ouverture ultérieure vers `rif`, `shy`, `zgh`.

* **`apertium-anaphora` (`.arx`)** : résolution inter-phrases du *pro-drop* et du genre `3sg` sur textes multi-phrases (nécessite correctifs *upstream* : activation de `check_agreement()`, blocage d'auto-référence, transmission de `tl_tags` à `add_word()`, pré-segmentation des clitiques).

* **`apertium-recursive` (`.rtx`)** : migration progressive de `.t1x` pour les génitifs en chaîne et relatives imbriquées.

* **Approche hybride (RBMT + NMT)** : *bootstrapping* de données synthétiques propres + post-édition déterministe couplée à `CG-3` et Pology.

* **Parole et prosodie (`kab-ipa` / `Taqbaylit-ToBI`)** : exploitation des frontières morphologiques, géminées et spirantisation.

## 13. Extensions d'architecture proposées pour Apertium *upstream* (`PROPOSAL`)

| Proposition | Fichier / Hook cible | Problème résolu | Statut | 
| ----- | ----- | ----- | ----- | 
| **1. Mobilité déclarative des clitiques** | `clitics.xml` / `clx-proc` autonome | Centralise enclise ↔ proclise, ordre (`IO + DO + [DIR]`) et jonction (`-`, espace, collé) | Proposition (prototyper en binaire autonome hors `lttoolbox`) | 
| **2. Pré-génération syntaxique officielle** | `pregen.rlx` dans `Makefile.am` / `modes.xml` | Standardise la résolution des mutations initiales contextuelles avant `autogen.bin` | Implémenté localement (`eng-kab`, `18/18`) | 
| **3. Normalisation d'entrée standardisée** | `lang.norm.xml` + `/normalize` dans `apertium-apy` | Nettoie UTF-8 NFC, faux-amis, digraphes et diacritiques hors générateur normatif | Proposition | 
| **4. Taxonomie de familles de langues** | `families.xml` dans `apertium-apy` / `apertium-html-tools` | Distingue les familles non traduisibles (`ber`) des variantes `_variante` | Implémenté localement (`52/52` Jest, Render live) | 

**Quick wins *upstream* identifiés** : dans `apertium-separable/src/lsx_processor.cc` (bloc `if (postgen)`), corriger `tmp = lu_queue[i];` en `tmp = lu_queue[src];` ; dans `apertium-anaphora` (`score.cc` / `main`), activer `check_agreement()`, bloquer `antecedent_LU.id == anaphor.id` et transmettre `tl_tags` à `add_word()`.

## 14. Journal des décisions — Faits linguistiques vs Conventions d'implémentation

Sur le modèle du §7 de la *Spécification de collation kabyle v0.8*, cette table distingue ce que la langue kabyle impose de ce que l'architecture Apertium choisit.

| Décision | Type | Justification | 
| ----- | ----- | ----- | 
| Opposition `<el>` vs `<ann>` | Fait morphosyntaxique | Marque structurale du kabyle (sujet postverbal, génitif `n`, prépositions) | 
| Prohibitif asymétrique (`ur + <impf> + imp`) | Fait morphosyntaxique | Aoriste simple exclu à l'impératif négatif (Mettouchi 2018) | 
| Ordre clitique `IO + DO + [DIR]` (enclise / proclise) | Fait morphosyntaxique | Ordre canonique standard ; trait d'union orthographique | 
| Exclusions normatives (`yemken`, `timeṭṭutan` `Dir/LR`, `ʷ` en génération) | Convention normative | Standardisation du générateur `kab_Latn` (distincte du tri de chaînes arbitraires) | 
| Jeu de balises `v0.5.x` gelé avant migration `v0.6` | Convention technique | Stabilisation de la couverture avant refactoring aligné `amazigh-tagset-v1.md` | 
| Ordre `<ann><px>` | Convention d'implémentation | Alignement strict sur les `16` entrées existantes de `apertium-kab.kab.lexd` | 
| `d<pr>` → `<ann>` vs `d<prt>` → `<el>` en `pregen.rlx` | Convention technique | Évite toute collision entre coordination et copule en génération `eng-kab` | 
| Entrée bidix `r="RL"` + repli `DROP` | Convention technique | Contrainte de `lt-trim` qui élague avant `t1x` | 
| Repliement `s/\$ {2,}\^/$ ^/g` dans `modes.xml` | Convention technique | Compense les blancs laissés par `<action/>` vide dans `t1x` sans altérer l'HTML | 
