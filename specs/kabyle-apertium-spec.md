# Spécification d'implémentation Apertium pour le kabyle
## `apertium-kab` et `apertium-kab-eng`

| | |
|---|---|
| **Version** | `0.3.0-rev2` |
| **Date** | 2026-12-11 |
| **Statut** | `proposed` — soumise à ratification du mainteneur |
| **Mainteneur** | Athmane Mokraoui (`athmanemokraoui` / `boffire`) |
| **Langue** | kabyle (`kab`, taqbaylit), écriture latine |
| **Dépôts** | `github.com/athmanemokraoui/apertium-kab` · `github.com/athmanemokraoui/apertium-kab-eng` |
| **Spécifications parentes** | `kabyle-specs` (`kabyle-specs.github.io`) |
| **Public** | mainteneurs, linguistes, développeurs Apertium, agents IA |

**Principe directeur.** Une règle grammaticale, une forme fléchie ou une variante ne doit jamais être inventée pour satisfaire une contrainte informatique. Lorsqu'un choix technique et un fait de langue entrent en conflit, le fait de langue tranche et le choix technique est révisé.

**Vocabulaire normatif.** `MUST` / `MUST NOT` = obligation / interdiction ; `SHOULD` / `SHOULD NOT` = recommandation forte / négative ; `MAY` = permission. Les exigences sont identifiées par `KAB-<DOMAINE>-NN`, les défauts par `D-NN`, les décisions encore ouvertes par `O-NN`. Ces identifiants `MUST` être référencés dans les PR et les messages de commit concernés.

**Avertissement de méthode (rev1).** Cette révision ne reprend pas comme acquises les affirmations du brouillon sur le contenu exact des dépôts : sans `git clone` / lecture directe horodatée dans cette session, les lignes, hashes et exemples de formes du §0 restent **à refiger**. Voir l'Annexe G (journal de vérification). Le reste de la spec (contrat, architecture, barrières) reste applicable dès lors que le §0 est refigé.

---

## 0. État des dépôts — À REFIGER AVANT RATIFICATION

### 0.1 Méthode

> **KAB-META-01.** Le hash de référence `MUST` être figé par `git rev-parse HEAD` dans chaque dépôt au moment de la ratification, et consigné ici. Toute divergence entre le §0 et le dépôt à la date de ratification `MUST` être résolue avant ratification.
> **KAB-META-02.** Aucune section de ce document ne `MUST` être interprétée comme une description d'un fichier non lu au §0.1. Les sections concernées portent la mention `[NON VÉRIFIÉ]`.
> **KAB-META-03 (rev1).** Une affirmation du type « fichier lu, N lignes, hash X » `MUST` être accompagnée de la commande, de la date et du `HEAD` correspondants. Un relevé sans ces traces n'est pas opposable et ne peut pas fonder un défaut P0/P1.

**À compléter à la ratification :** pour chaque dépôt, `HEAD`, date du clone, liste des fichiers lus intégralement / partiellement / non lus, et résultat de `make` / `make test` si exécuté. Tant que ce tableau n'est pas rempli, les constats D-01 à D-14 ci-dessous sont des **hypothèses à confirmer**, pas des faits établis.

### 0.2 `apertium-kab` — chaîne de compilation attendue (à confirmer sur le `Makefile.am` réel)

Le brouillon décrit une chaîne **lexd + twol → HFST → lttoolbox**. Cette architecture est cohérente avec l'outillage Apertium pour un module HFST : un fichier morphotactique (`lexd`/`lexc`) définit la combinatoire des morphèmes et un fichier `twol` les règles à deux niveaux, compilés par `hfst-twolc`[^1]. La conversion HFST → binaire lttoolbox via AT&T est également un chemin documenté de `lt-comp`.

**Point à vérifier impérativement :** l'ordre exact des filtres `grep -v 'Dir/LR'` / `Dir/RL` / `Use/Circ`, les noms de cibles (`.deps/kab.{RL,LR}.hfst`, `kab.autogen/automorf`, `kab.autopgen.bin`, `kab.rlx.bin`, `kab.prob`, cible `debug`), et l'existence réelle de `speller/*` et `dev/editdist.py`. Sans lecture du `Makefile.am` réel, ne pas affirmer la séquence de commandes.

Marqueurs de direction attendus dans le `.lexd` : `# Dir/LR` (analyse seule), `Dir/RL`, `Use/Circ`. **À vérifier :** lequel est documenté dans l'en-tête du fichier.

### 0.3 Modes monolingues (à confirmer sur `modes.xml` réel)

Modes attendus d'après le brouillon : `kab-morph` (`lt-proc -w`), `kab-gener` (`lt-proc -g`), `kab-tagger` (`lt-proc -w` → `cg-proc -w`), `kab-disam` (`lt-proc -w` → `cg-conv -a` → `vislcg3`), `kab-twol` (HFST). **À vérifier :** qu'aucun mode monolingue ne consomme `kab.prob` ni `kab.autopgen.bin`, et que `modes.xml` passe `apertium-validate-modes`.

### 0.4 `apertium-kab-eng` — trimming et pipeline (à confirmer)

Trimming asymétrique décrit dans le brouillon :

- `kab → eng` : composition HFST de l'analyseur kabyle avec les préfixes du bidix (`autobil.prefixes`), puis `lt-comp lr`.
- `eng → kab` : `lt-trim` sur l'analyseur lttoolbox anglais.

C'est cohérent avec la documentation Apertium : le trimming consiste à prendre l'intersection du monodix et du bidix[^2], et `lt-trim` est l'outil nommé pour ce cas. **Correction rev1 (voir §4) :** avec un analyseur taillé, le testvoc analyseur → bidix (marques `@`) n'a plus lieu d'être ; il reste nécessaire de chasser les `#` (échecs de transfert/génération).

Pipeline `kab-eng` attendu : `lt-proc -w` → `cg-proc -w` → `apertium-tagger` → `apertium-pretransfer` → `lt-proc -b` → `lrx-proc -m` → `apertium-transfer` (t1x) → `apertium-interchunk` (t2x) → `apertium-postchunk` (t3x) → `lt-proc` (génération) → `lt-proc -p` (post-génération). Les trois stades de transfert correspondent bien à la documentation : `t1x` = transfert, `t2x` = interchunk, `t3x` = postchunk[^3].

**À vérifier :** l'asymétrie exacte de l'option `-u 2` du tagger entre les deux directions, le contenu réel du bidix unique, l'existence et la validation des `.t1x/.t2x/.t3x`, `.lrx`, `.tsx`, et le contenu réel de `TEST_CASES` (19 paires annoncées).

### 0.5 CI (à confirmer)

À vérifier : absence réelle de workflow dans `apertium-kab`, contenu réel de `bilingual.yml` (dépôt nightly, `apertium-all-dev`, ordre des `autogen.sh`, présence/absence de `make test` dans chaque dépôt, `make -j2 langs`, `make test`, `sudo make install`).

### 0.6 Absences annoncées (à confirmer, à ne pas combler d'office)

Aucun `.lsx` ni `lsx-proc` ; aucun mécanisme de préférences ; ni `apertium-regtest` ni `testvoc` ; aucune règle twol ; aucune règle CG kabyle ; aucun contrôle Unicode automatisé ; aucun registre de balises exploitable par machine. **Chacune de ces absences doit être confirmée par `ls` / `grep` sur le `HEAD` refigé avant d'être invoquée comme défaut.**

---

## 1. Objet et périmètre

**1.1** Le document fixe le contrat entre analyse morphologique, désambiguïsation, sélection lexicale, transfert, génération et post-traitement, pour les deux dépôts.

**1.2 Hors périmètre :** modification de `apertium/apertium-eng` ; néo-tifinagh (`kab_Tfng`) ; grammaire théorique exhaustive ; normalisation sociolinguistique des variétés kabyles. Les décisions de grammaire relèvent de `kabyle-specs` et de la littérature ; ce document définit leur transposition technique.

**1.3** La paire `kab-eng`/`eng-kab` est **considérée comme bidirectionnelle et active** : les deux modes sont construits, installés et testés (§0.4). Toute exigence bidirectionnelle de ce document s'applique donc pleinement — sous réserve de confirmation du §0.

---

## 2. Architecture et responsabilités

| Dépôt | Contenu attendu | Contenu interdit |
|---|---|---|
| `apertium-kab` | lexique, morphotactique (`.lexd`), morphophonologie (`.twol`), CG (`.rlx`), post-générateur kabyle, modèle de tagger (`.prob`), mapping UD (`.udx`), tests monolingues, journaux de provenance | lemmes anglais, traductions, règles propres à une paire |
| `apertium-kab-eng` | bidix, `.lrx`, `.t1x/.t2x/.t3x`, modes, tests de paire | paradigmes kabyles ou anglais redéfinis, contournements masquant une lacune du monolingue |

> **KAB-ARCH-01.** Un lexème kabyle manquant à l'analyse `MUST` être ajouté à `apertium-kab` après validation ; il `MUST NOT` être simulé dans le seul bidix. Réciproquement, le lexique monolingue `MAY` être plus large que la couverture du bidix.
> **KAB-ARCH-02.** Un trait décrivant une propriété du kabyle `MUST` être défini dans le monolingue. Une décision propre à la paire `MUST` rester dans la paire.
> **KAB-ARCH-03.** `apertium-kab` `MUST` rester indépendant de l'anglais (réutilisation `kab-fra`, `kab-cat`, …). Aucun identifiant anglais, aucun test dépendant d'`apertium-eng` dans ce dépôt.
> **KAB-ARCH-04.** Le tagset et le modèle de tagger relèvent du monolingue. Le fichier `apertium-kab-eng.kab-eng.tsx` est en infraction avec cette règle (`D-10`, à confirmer) : il `MUST` être déplacé, ou sa présence justifiée par une décision écrite.
> **KAB-ARCH-05.** Le moteur (§0.2) est **verrouillé**. Changer de moteur, de format source ou de jeu de balises `MUST NOT` se faire par simple édition d'un commentaire ou d'une option : cela exige une décision de conception, un plan de migration, des tests de non-régression et l'accord écrit du mainteneur.

---

## 3. Chaîne de compilation

> **KAB-BUILD-01.** Les cibles et commandes du §0.2 font foi **après refigeage**. Toute modification du `Makefile.am` `MUST` être accompagnée de la mise à jour du §0.2 dans la même PR.
> **KAB-BUILD-02.** La sémantique de `Dir/LR`, `Dir/RL` et `Use/Circ` `MUST` être documentée dans l'en-tête du `.lexd`. À vérifier : seul `Dir/LR` l'est-il aujourd'hui ?
> **KAB-BUILD-03.** Une forme admise en analyse mais non canonique en génération `MUST` porter `# Dir/LR`. Le filtre est textuel (`grep -v`) : ce marqueur `MUST NOT` apparaître dans un commentaire d'une ligne qui doit rester générable.
> **KAB-BUILD-04.** Les binaires lttoolbox sont dérivés des transducteurs HFST via AT&T. Toute règle qui dépend d'un symbole multicharactère `MUST` être vérifiée après conversion `hfst-fst2txt | lt-comp lr`, pas seulement sur le `.hfst`.
> **KAB-BUILD-05.** La cible `debug` `MUST` rester fonctionnelle : elle est le seul support d'expansion exhaustive du lexique (§12, QG-6).
> **KAB-BUILD-06.** Les cibles `zhfst`/speller référencent `speller/*` et `dev/editdist.py`, absents du relevé annoncé. Elles `MUST` être soit complétées, soit retirées, soit explicitement désactivées (`D-13`, à confirmer). `LEXCFLAGS`, non utilisé, `SHOULD` être supprimé.

---

## 4. Trimming et cohérence monolingue ↔ bilingue

**4.1 État.** Le trimming est en place des deux côtés, par deux techniques différentes (§0.4, à confirmer). Il n'y a pas de décision à prendre sur l'opportunité, seulement sur la maintenance.

> **KAB-TRIM-01.** Côté anglais, `lt-trim` s'applique à un analyseur lttoolbox. Côté kabyle, le trimming `MUST` rester la composition HFST avec `autobil.prefixes` suivie de `lt-comp lr` ; on `MUST NOT` prétendre que `lt-trim` opère directement sur un `.hfst`.
> **KAB-TRIM-02.** Un générateur `MUST NOT` être taillé dans une chaîne de transfert ordinaire : la sortie du bidix est modifiée par le transfert avant génération. Les `autogen.bin` sont copiés tels quels — cela `MUST` rester ainsi.
> **KAB-TRIM-03.** Lemmes, casse et balises `MUST` être identiques entre monodix et bidix. Les caractères littéraux `+` et `#` dans un lemme `MUST` être signalés et testés explicitement (limites connues de l'outillage).
> **KAB-TRIM-04.** Une entrée du bidix sans analyse correspondante dans le monolingue est un défaut, pas une solution. Un contrôle automatisé `MUST` produire la liste des entrées bidix non analysables par `kab.automorf.bin` (QG-6).
> **KAB-TRIM-05 (rev1, corrigé).** Le trimming ne dispense ni des tests de génération, ni des tests de transfert. Avec un analyseur taillé, il n'y a plus lieu d'attendre de marques `@` analyseur → bidix : l'analyseur ne contient que ce que le bidix contient[^4]. En revanche il reste nécessaire de chasser les `#`, qui signalent souvent des bogues de transfert[^2].

---

## 5. Orthographe, Unicode, intégrité graphémique

> **KAB-UNI-01.** UTF-8 sans BOM, normalisation **NFC** pour tous les fichiers sources canoniques.
> **KAB-UNI-02.** L'alphabet de référence est celui déclaré dans `apertium-kab.kab.twol` : `A B C Č D Ḍ E Ɛ F G Ǧ Ɣ H Ḥ I J K L M N O P Q R Ṛ S Ṣ T Ṭ U V W X Y Z Ẓ` et bas-de-casse correspondantes. Toute extension `MUST` être justifiée et ajoutée simultanément au `.twol`, au registre (§6) et aux tests. **À vérifier :** cet alphabet est-il bien celui du `.twol` réel ? Le `.twol` annoncé comme quasi vide (8 lignes) ne peut pas à la fois déclarer un alphabet complet et ne contenir « aucune règle » — incohérence à lever au refigeage (voir Annexe G).
> **KAB-UNI-03.** Homoglyphes interdits dans les données canoniques :

| Correct | Interdit |
|---|---|
| `ɣ` U+0263 · `Ɣ` U+0194 | `γ` U+03B3 · `Γ` U+0393 |
| `ɛ` U+025B · `Ɛ` U+0190 | `ε` U+03B5 · `Ε` U+0395 |
| `č ḍ ǧ ḥ ṛ ṣ ṭ ẓ` (précomposés NFC) | formes décomposées NFD, `ţ` U+0163, `ḍ`/`ḥ`… en séquence |

> **KAB-UNI-04.** La suppression d'un diacritique pour réutiliser un paradigme est interdite. Une graphie sans diacritique `MAY` être admise **en analyse seule** (`# Dir/LR`) si une politique explicite l'autorise ; elle `MUST NOT` devenir la forme canonique de génération.
> **KAB-UNI-05.** `x` note la fricative vélaire/uvulaire ; `ks` note la séquence /ks/ ; la gémination est notée par redoublement. Le contrôle `x`/`ks` `MUST` s'appuyer sur une liste d'entrées vérifiées, jamais sur une règle naïve (faux positifs garantis).
> **KAB-UNI-06.** Le contrôle est un script versionné (`dev/check_unicode.py`) qui `MUST` produire un rapport TSV : `fichier · ligne · colonne · codepoint · règle · extrait`. Une sortie « zéro caractère interdit » sans rapport détaillé n'est pas recevable. Les exceptions (documentation Unicode, tests négatifs) `MUST` être listées explicitement dans le script.

---

## 6. Registre des symboles morphologiques

**6.1 Inventaire annoncé** (source déclarée : `apertium-kab.kab.lexd`, en-tête + lexiques lus ; à régénérer exhaustivement, cf. `D-14`).

| Domaine | Balises annoncées |
|---|---|
| Catégories | `n`, `vblex`, `prn`, `pr`, `prt`, `cnj`, `adv`, `num` |
| Nominal | `m`, `f`, `sg`, `pl`, `ann` (**état libre non marqué**) |
| Verbal — thèmes | `past`, `prs`, `impf`, `neg`, `imp`, `pprs` |
| Verbal — accord | `p1`, `p2`, `p3` ; `sg`, `pl` ; `m`, `f` |
| Clitiques | `dem` + `prox`/`dist` ; `px` + personne/nombre(/genre) ; `prn` + `obj`/`iobj` + personne/nombre(/genre) ; `dir` + `prox`/`dist` |
| Ponctuation | `sent`, `guio`, `cm`, `apos`, `quot`, `lquot`, `rquot`, `lpar`, `rpar` |

**Avertissement rev1 :** cet inventaire ne peut pas être tenu pour vérifié tant que l'extraction n'a pas été rejouée sur le `HEAD` refigé. En particulier, l'absence de `<adj>` dans la liste alors que le §7.3 discute d'adjectifs étiquetés `<n>` est cohérente, mais doit être confirmée.

**6.2** L'attribut `c` sur `<sdef>` est **valide** : `<!ATTLIST sdef c CDATA #IMPLIED>` dans `lttoolbox/dix.dtd` (à confirmer sur la version de `lttoolbox` réellement utilisée). Il est déjà utilisé dans `apertium-kab.post-kab.dix` d'après le brouillon. La question est close sous réserve de cette confirmation ; il `SHOULD` être renseigné pour toute balise déclarée dans un `.dix`.

> **KAB-TAG-01.** Le registre canonique est un fichier exploitable par machine `dev/tags.tsv` (`balise · domaine · définition · source · statut · date`), accompagné d'un extracteur qui le confronte aux balises réellement présentes dans le `.lexd`, le `.rlx`, le bidix et les `.t*x`. Tout écart est bloquant.
> **KAB-TAG-02.** Les noms de balises lexicales sont en minuscules ASCII, sans espace. Cette restriction ne s'applique pas aux conventions de structure du flux Apertium.
> **KAB-TAG-03.** Aucune balise nouvelle `MUST NOT` être introduite sans : vérification qu'une balise existante ne convient pas, définition grammaticale, entrée au registre, contrôle de compatibilité (lexd/twol/rlx/bidix/transfert/udx), tests, accord du mainteneur.
> **KAB-TAG-04.** Les jeux `<el>/<ea>` et `<abs>/<cst>` sont **écartés**. La convention est `<ann>` marqué, état libre non marqué (§8.1). Les introduire serait une rupture de contrat.
> **KAB-TAG-05.** `apertium-kab.kab.udx` existe (à confirmer). Le mapping UD ↔ Apertium `MUST` être documenté (un-à-un, un-à-plusieurs, traits sans équivalent, information perdue) et couvert par des tests. Une bijection stricte n'est pas exigée. `[NON VÉRIFIÉ : contenu du .udx]`

---

## 7. Lemmatisation

**7.1 Noms.** Lemme = **singulier état libre**, genre lexical explicite ; pluriel tantum comme lemme après validation lexicographique. Exemples annoncés : `axxam<n><m><sg>` / `irgazen` au pluriel ; `aqcic<n><m><sg>` et `taqcict` rattachée au même lemme avec `<f>` ; `yemma` est un nom de parenté à possessif inhérent : sans suffixe, il vaut déjà « ma mère » (`∅ baba` = « mon père », `baba-s` = « son père »). **Retrait rev2 :** le pluriel `tiyemmatin` annoncé dans le brouillon n'a été trouvé dans aucune source consultée ; ne pas l'utiliser comme exemple. **À attester forme par forme** : les autres exemples ne sont pas des preuves en eux-mêmes.

> **KAB-LEM-01.** Deux lemmes distincts produisant la même forme de surface sont conservés s'ils sont linguistiquement distincts. **Retrait rev2 :** l'exemple `tizit` / `tizitt` → `tizatin` du brouillon est **retiré**. `tizit` est attesté comme « moustique » (féminin), mais aucun pluriel `tizatin` n'a été trouvé dans les sources consultées. **Exemple réel de remplacement :** `iri` « col » a deux pluriels à sens distincts, `iran` « bord » et `irawen` « responsabilité » — un doublon apparent `MUST` être prouvé par les sources avant suppression ; une homographie `MUST NOT` être « nettoyée » pour réduire l'ambiguïté.
> **KAB-LEM-02.** Un nom dont le singulier n'est pas usuel `MUST` être documenté comme tel dans la fiche lexicale, avec source.

**7.2 Noms propres.** Aucune entrée de nom propre dans le relevé annoncé. Convention retenue : `<np>` plus un sous-type parmi `ant`, `top`, `org`, `al`. Activation conditionnée à l'existence d'entrées et d'un besoin de transfert (`O-03`). Les sous-types inutilisés `MUST NOT` être déclarés « au cas où ».

**7.3 Adjectifs.** Lemme = masculin singulier état libre. **Constat annoncé, à confirmer :** `aberkan` et `aneggaru` seraient actuellement étiquetés `<n>` (`D-07`). La décision `<adj>` vs `<n>` `MUST` être tranchée avant l'ajout massif d'adjectifs, car elle conditionne l'accord en `eng→kab` (§11.3).

**7.4 Verbes.** Lemme = forme de citation non fléchie. **Exemples réels vérifiés :** `afeg` « voler » (citation = impératif 2sg masc., voir O-01), `aru` « écrire », `krez` « labourer », `ini` « dire » (nom d'action `timenna`). Les formes fléchies (`ttaru`, `yura`) `MUST NOT` servir de lemme. **Retrait rev2 :** `bɣu` comme exemple de lemme n'est pas attesté dans les sources consultées ; il est remplacé par `afeg`, dont le paradigme complet est documenté (voir §8.2). La convention exacte (impératif 2sg vs thème d'aoriste nu) reste `O-01`. **Indice fort rev2 :** la grammaire de référence secondaire indique que « pour les verbes kabyles, la forme de citation est l'impératif 2e personne du singulier » (`afeg`). Cela oriente vers l'impératif 2sg, mais O-01 reste ouvert jusqu'à confirmation dans Naït-Zerrad (1994) avant injection des 6 198 verbes du dataset. **Point de vigilance :** la tradition grammaticale kabyle distingue prétérit, aoriste (simple) et aoriste intensif ; les verbes se conjuguent pour le prétérit, l'aoriste intensif et le futur (`ad` + aoriste)[^5]. Toute table de thèmes doit donc distinguer aoriste simple vs intensif, et ne pas rabattre l'intensif sur un « présent ».

> **KAB-LEM-03.** Un verbe dérivé lexicalisé (factitif, réciproque, passif) `MAY` recevoir une entrée propre si son comportement lexical, syntaxique ou sémantique le justifie ; l'existence d'une traduction anglaise autonome est un indice, jamais le seul critère. Le rattachement annoncé de `ttnay` au lemme `ini`, sans balise de dérivation, `MUST` être documenté ou révisé (`D-12`, `O-05`, à confirmer). **Aucune source consultée n'atteste `ttnay`.**
> **KAB-LEM-04.** **Correction rev2 — fusion `ni` → `ini` RETIRÉE.** Une source grammaticale atteste `ni` comme lemme distinct (« être enfilé », causatif `sni` « enfiler »), alors que `ini` signifie « dire » (nom d'action `timenna`). Fusionner `ni` dans `ini` serait donc une erreur lexicale, pas une variante. Toute assimilation `ni`/`ini` `MUST` être prouvée par une source explicite, sinon les deux lemmes restent séparés.

**7.5 Particules.** Une entrée par fonction attestée, jamais de catégorisation en bloc. Les homographes fonctionnels (`d`, `n`, `i`, `s`, `a`, `as`) `MUST` être traités un par un, avec distribution attestée, et recevoir des analyses distinctes lorsque le comportement grammatical diffère. Le lexique `Fonct` annoncé (`d<prt>`, `n<pr>`, `ur<prt>`, `ara<prt>`, `ad<prt>`, …) est le point de départ, pas un modèle à étendre par analogie.

---

## 8. Traits, thèmes verbaux, clitiques

### 8.1 Noms

Ordre canonique : `<n> <genre> <nombre> [<ann>] [<clitiques>]`. L'état libre est non marqué ; l'état d'annexion porte `<ann>`.

> **KAB-MOR-01.** L'annexion `MUST` être décrite par règles `twol`, pas par duplication d'entrées de surface. Le `.twol` est annoncé comme vide (`D-03`, à confirmer) : c'est le chantier morphologique prioritaire.
> **KAB-MOR-02.** Les règles twol opèrent sur le **côté surface** du transducteur lexd (composition-intersection). Un trait présent du seul côté lexical, comme `<ann>`, n'y est pas visible. L'annexion `MUST` donc être marquée côté surface par un diacritique multicharactère déclaré dans l'alphabet du `.twol`, et consommé par une règle qui le réalise en `0`. Nom et forme du diacritique `MUST` être consignés au registre et dans l'en-tête du `.twol`.
> **KAB-MOR-03.** Chaque règle twol `MUST` porter un nom explicite, un commentaire énonçant l'environnement, la source linguistique, et au moins un test positif et un test négatif dans `tests/`. Les alternances à couvrir `MUST` être établies d'après Ben Si Saïd (2020) et Naït-Zerrad, puis attestées — jamais déduites de la forme du lemme. Ben Si Saïd (2020) porte bien sur « la voyelle initiale des noms et l'état d'annexion en kabyle »[^6].
> **KAB-MOR-04.** Le tableau des environnements déclencheurs (après préposition, après `n` génitif, sujet post-verbal, contextes numéraux, etc.) `MUST` être rempli et sourcé avant écriture des règles. Il est volontairement laissé vide ici : le remplir sans source violerait le principe directeur.

**Exemples réels vérifiés (à utiliser comme tests twol, après confirmation dans Ben Si Saïd / Naït-Zerrad) :** `argaz` → `wergaz` (schéma `aCC-` → `weC-`) ; `amaziɣ` → `umaziɣ` (`a` → `u`) ; `tamurt` → `tmurt` (chute de la voyelle féminine) ; `aman` → `waman` (`aCV-` → `waCV-`). **Contextes vérifiés :** sujet post-verbal transitif (`Yewwet weqcic aydi` « le garçon a frappé un chien ») ; après préposition `n` (`kas n waman` « un verre d'eau ») ; après préposition (`deg uxxam` « dans la maison »). **Variante à ne pas normaliser à tort :** `axxam` admet `uxxam` (plus courant) et `wexxam` selon les sources pédagogiques ; `urgaz` coexiste avec `wergaz` — ces variantes `MUST` être traitées comme variantes attestées, pas comme erreurs.

### 8.2 Verbes

> **KAB-MOR-05.** Les traits d'accord (`p1/p2/p3`, `sg/pl`, `m/f`) `MUST` être portés par toute forme qui les exprime morphologiquement. **Constat annoncé, à confirmer :** `<past>`, `<prs>`, `<neg>` les porteraient ; `<impf>` ne porterait rien. **Exemple réel de remplacement (paradigme `afeg`) :** intensif 1sg `ttafgeɣ` vs 3pl m `ttafgen` vs 3pl f `ttafgent` — trois formes distinctes qui `MUST` porter des traits d'accord distincts. **Retrait rev2 :** l'exemple `bɣu : beqquɣ / beqqun` du brouillon n'est attesté dans aucune source consultée. C'est un défaut bloquant pour l'accord et le transfert (`D-04`) si confirmé.
> **KAB-MOR-06.** Un trait `MUST NOT` être déclaré obligatoire pour une catégorie qui ne l'exprime pas.
> **KAB-MOR-07.** Une table de correspondance **thème du dataset ↔ balise Apertium ↔ étiquette linguistique** `MUST` être publiée dans `dev/themes.tsv` avant toute nouvelle injection verbale. Les noms actuels (`prs`, `neg`, `pprs`) ne sont pas auto-explicites et `MUST` être définis sans ambiguïté (`D-05`, `O-02`).

Table à compléter et à valider contre `taqbaylit/kabyle-verbs` (135 patterns annoncés) :

| Thème linguistique | Balise actuelle (annoncée) | Statut |
|---|---|---|
| accompli / prétérit | `past` | à confirmer |
| aoriste (simple) | `prs` ? | **à confirmer — nommage suspect** |
| inaccompli / intensif | `impf` | à confirmer + traits manquants (`D-04`) |
| parfait négatif | `neg` | à confirmer |
| impératif | `imp` | conforme (à confirmer) |
| participe | `pprs` (+ `past`/`prs`/`neg`) | à confirmer |

**Correction de vocabulaire rev1 :** ne pas appeler l'intensif un « présent ». En kabyle, l'aoriste intensif couvre des valeurs de présent perfect / présent continu / passé continu selon contexte[^5] ; la balise doit donc porter le thème, pas une valeur temporelle anglaise.

### 8.3 Clitiques — représentation retenue

La représentation en place est **la concaténation de balises dans une lecture unique**, sans sous-lectures `+` :

```
yenna-yas → ini<vblex><past><p3><sg><m><prn><iobj><p3><sg>
argaz-nni → argaz<n><m><sg><dem><dist>
axxam-iw → axxam<n><m><sg><px><p1><sg>  (cf. `axxam-nneɣ` « notre maison »)
```

> **KAB-CLI-01.** Cette représentation est **verrouillée** pour 0.3.0. Le passage à des sous-lectures `+` `MUST NOT` être entrepris sans décision de conception, vérification du comportement d'`apertium-pretransfer`, et migration complète des tests, du bidix et du transfert.
> **KAB-CLI-02.** L'ordre des slots `MUST` être fixé et documenté : nominal `<dem>` | `<px>` ; verbal `<prn><obj|iobj>` puis `<dir>`. Les combinaisons attestées seules sont admises.
> **KAB-CLI-03.** Chaque clitique `MUST` avoir une fiche (forme, fonction, position, combinaisons, source). Les formes `-d`, `-n`, `-as`, `-t`, `-ara` `MUST NOT` être traitées comme une liste générique d'enclitiques.
> **KAB-CLI-04.** Génération : **une seule forme canonique**, le type à trait d'union. Les graphies collées attestées en corpus sont admises **en analyse seule**, marquées `# Dir/LR`. Les formes mixtes (`beqqut-asd`, `beqquntk-d`, `bɣuɣas-d`, `bɣan-asd`) annoncées comme dépourvues du marqueur sont en infraction (`D-06`, à confirmer par grep sur le `HEAD` refigé). **Rev2 :** aucune de ces formes mixtes n'a été trouvée dans les sources grammaticales consultées ; elles restent des hypothèses de dépôt, pas des exemples attestés.

### 8.4 Négation discontinue `ur … ara`

> **KAB-NEG-01.** Aucun module `.lsx` n'est introduit en 0.3.0. La négation est traitée par CG-3 (§10) et transfert (§11.3), à partir des entrées `ur<prt>` et `ara<prt>` existantes (à confirmer).
> **Exemples réels vérifiés :** `urareɣ` « j'ai joué » → `ur urareɣ ara` « je n'ai pas joué » ; impératif `aru` « écris » → `ur ttaru ara` « n'écris pas » (intensif obligatoire) ; prétérit négatif `ur yeddi ara` « il n'est pas allé » (thème `yeddi`, distinct du prétérit positif `yedda`).

> **KAB-NEG-02.** L'introduction d'`apertium-separable` `MAY` être proposée ultérieurement, à condition de démontrer sur cas kabyles réels : représentabilité, gestion des mots intercalés, position exacte dans le pipeline, interaction avec CG et pré-transfert, tests positifs **et** faux appariements. Une construction discontinue n'implique pas mécaniquement `.lsx`.

---

## 9. Protocole d'ajout lexical — anti-hallucination

> **KAB-LEX-01.** Aucune forme fléchie `MUST NOT` être créée par analogie avec un autre lexème. L'apparence du lemme ne détermine pas la classe : `axxam→ixxamen`, `adrar→idurar`, `afus→ifassen` sont des cas à attester, pas des règles productives.
> **KAB-LEX-02.** Vérification minimale avant rattachement à un paradigme — nom : sg/pl, EL/EA, genre, variantes ; adjectif : accords attestés ; verbe : thèmes et formes personnelles requis ; clitique : distribution et position. Une forme de citation ne prouve pas un paradigme.
> **KAB-LEX-03.** Chaque entrée `MUST` être reliée à une ligne de provenance dans `dev/review_attested.tsv` (noms), `dev/fonct_attested.tsv` (mots fonctionnels) ou le journal équivalent pour les verbes, avec source identifiable et date. **À confirmer :** ces fichiers existent-ils réellement dans le dépôt ?
> **KAB-LEX-04.** Hiérarchie des preuves : (1) ouvrage de référence — Naït-Zerrad, Chaker, Bouamara, Ben Si Saïd ; (2) dataset attesté sous licence compatible (`taqbaylit/kabyle-verbs`, CC-BY-4.0) ; (3) corpus validé ; (4) consultation de locuteur compétent documentée. Wiktionnaire kabyle, Glosbe, Tamsirt et chaînes de localisation sont des ressources de **découverte**, jamais des preuves grammaticales à elles seules.
> **KAB-LEX-05.** Tout lot généré ou substantiellement assisté par IA sans attestation vérifiée `MUST` porter `NEEDS_NATIVE_REVIEW`, avec : entrées, paradigmes attribués, **expansion des formes générées**, sources consultées, incertitudes restantes. Une telle entrée `MUST NOT` entrer dans le lexique de production avant résolution.
> **KAB-LEX-06.** En cas de doute sur un pluriel, un état ou un thème : documenter l'incertitude et restreindre temporairement la génération (`# Dir/LR`) plutôt qu'inventer.
> **KAB-LEX-07.** Polysémie : un sens attesté `MUST NOT` être supprimé pour simplifier une traduction anglaise unique. Les choix contextuels relèvent du `.lrx` ou du transfert.
> **KAB-LEX-08.** Emprunts intégrés vs insertions ponctuelles (français, arabe) : la distinction `MUST` être documentée dans la fiche. Elle porte sur le périmètre du lexique normatif, pas sur le comportement du pipeline face à un mot inconnu, qui reste celui des modes Apertium.

---

## 10. Désambiguïsation

**10.1 État annoncé, à confirmer.** Le `.rlx` serait le gabarit `apertium-init` inchangé : `LIST Case = (n s) (n p)`, `REMOVE (n) OR (v) IF (1 (n s))`, `SELECT $$Case IF (1 (cnjcoo) …)`. Les balises `(n s)`, `(v)`, `(cnjcoo)` **n'existent pas** dans le jeu kabyle : ces règles ne matcheraient jamais. La désambiguïsation monolingue serait de fait un no-op (`D-02`).

**10.2 Ordre.** `cg-proc` **avant** `apertium-tagger` dans les deux modes de la paire : verrouillé (à confirmer sur `modes.xml` réel).

> **KAB-CG-01.** Le `.rlx` `MUST` être réécrit avec les balises réelles (§6.1) avant tout ajout de couverture lexicale massif. Une règle qui référence une balise absente du registre est un défaut bloquant, détectable automatiquement (QG-1).
> **KAB-CG-02.** Toute règle CG `MUST` documenter : ambiguïté visée, lectures candidates, contexte de sélection, exemple kabyle attesté, explication, **un test positif et un test négatif**.
> **KAB-CG-03.** Axes prioritaires, déduits des ambiguïtés réellement présentes dans le lexique : préfixe `t-` (2sg vs 3sg féminin vs dérivé) ; `n` (préposition vs directionnel vs 1pl) ; `d` (particule vs directionnel) ; homographies verbales massives (`illi`, `nni`, `telli` entre `past`/`prs`/`neg`/`impf`) ; clitiques `-s` / `-t`. Chaque axe `MUST` être formulé à partir de données, pas de la seule liste. **Les exemples `illi`/`nni`/`telli` sont à attester** : ne pas les traiter comme des cas prouvés.
> **KAB-CG-04.** `kab.prob` est construit mais consommé par aucun mode monolingue, et l'option `-u 2` diffère entre les deux modes de la paire. La configuration `MUST` être harmonisée ou l'asymétrie justifiée par écrit (`D-09`, à confirmer).

---

## 11. Paire kabyle ↔ anglais

> **KAB-PAIR-01.** Les lemmes, la casse et les balises du côté anglais `MUST` être vérifiés dans la ressource `apertium-eng` effectivement utilisée en CI. Deviner une balise anglaise est interdit. `[NON VÉRIFIÉ : contenu du bidix]`
> **KAB-PAIR-02.** Une règle `.lrx` `MUST` préciser lectures concurrentes, indices contextuels, choix, portée, et cas de non-application. Elle `MUST NOT` compenser une analyse morphologique erronée ni encoder une règle grammaticale relevant du monolingue.
> **KAB-PAIR-03.** Le transfert est **T1X/T2X/T3X**, verrouillé. RTX n'est pas retenu. Toute règle `MUST` être accompagnée d'exemples validés **dans les deux directions**.
> **KAB-PAIR-04.** Axes de couverture à traiter (non des règles validées) : détermination anglaise (insertion/omission/choix) ; ordre des constituants kabyle attesté, sans réduire la langue à un ordre unique ; négation `ur … ara` selon temps, aspect et auxiliaire anglais ; génitif en `n` ; accord adjectival en `eng→kab`, qui dépend de `D-07` et de `D-04`.
> **KAB-PAIR-05.** Post-génération : `apertium-kab.post-kab.dix` contient le gabarit anglais `a → an` et alimente `eng-kab.autopgen.bin` (à confirmer). Il `MUST` être vidé de toute règle non justifiée par un phénomène kabyle attesté (`D-01`). Une règle de post-génération `MUST` citer le phénomène de surface qu'elle traite et fournir un test.

---

## 12. Barrières de qualité

Aucune PR ne peut être fusionnée si elle introduit une régression non expliquée ou si une barrière applicable échoue. Les barrières sont calées sur les outils **réellement présents**.

**QG-1 — Validation formelle.**
`.dix` → `apertium-validate-dictionary` ; `.t1x/.t2x/.t3x` → `apertium-validate-transfer` / `-interchunk` / `-postchunk` ; `modes.xml` → `apertium-validate-modes` ; `.rlx` → `cg-comp` + contrôle d'appartenance des balises au registre ; `.lexd`/`.twol` → compilation `lexd` et `hfst-twolc` **sans avertissement non expliqué**. Il n'existe pas de validateur XML pour lexd/twol : la compilation est la validation.

**QG-2 — Compilation reproductible.**
`./autogen.sh && make` dans `apertium-kab` ; `./autogen.sh --with-lang1 --with-lang2 && make` dans la paire. Le dépôt nightly étant une cible mouvante, la CI `MUST` journaliser les versions installées (`lttoolbox`, `hfst`, `lexd`, `vislcg3`, `apertium`, `apertium-lex-tools`) et les publier comme artefact.

**QG-3 — Hygiène Unicode.** `dev/check_unicode.py`, rapport détaillé (§5, `KAB-UNI-06`).

**QG-4 — Tests monolingues.**
`python3 tests/run.py` et `python3 tests/run_extra.py` `MUST` passer (existence à confirmer). Le harness existant (`tests/pairs.tsv`, `analyze_only.tsv`, `gold.tsv`, `forbidden.tsv`) est l'outil de référence ; `apertium-regtest` n'est pas utilisé et n'est pas exigé. Distinction conservée : `pairs.tsv` = comportement accepté actuel ; `gold.tsv` = sortie idéale visée. **Une mise à jour de `pairs.tsv` `MUST` être relue linguistiquement et justifiée ligne par ligne dans la PR** ; un alignement automatique sur la sortie observée est interdit. `forbidden.tsv` `MUST` contenir au moins un cas négatif par règle twol et par règle CG ajoutées.

**QG-5 — Tests de paire.**
`make test` `MUST` passer dans les deux directions. `TEST_CASES` (19 mots isolés annoncés) `MUST` être étendu à des phrases couvrant les axes du `KAB-PAIR-04` ; un test de mots isolés ne prouve pas un transfert (`D-08`).

**QG-6 — Couverture lexique ↔ bidix (rev1, corrigé).**
`testvoc` au sens classique repose sur l'expansion d'un monodix lttoolbox ; il n'est pas applicable tel quel à un lexique lexd. Le contrôle équivalent `MUST` être outillé sur la cible `debug` (§0.2) : expansion des formes, passage analyse → bidix → transfert → génération, et rapport des marqueurs (`#` échec de génération/transfert, `*` forme non analysée). **Les `@` (correspondance bidix manquante) ne sont pas attendus comme erreurs dans un système à analyseur taillé** : l'analyseur taillé ne contient par construction que ce que le bidix contient[^4]. Le critère de fusion est **aucune nouvelle erreur non expliquée dans le périmètre modifié**, pas l'absence absolue de marqueurs. Avec trimming, le sens du test analyse→bidix `MUST` être interprété selon §4.

**QG-7 — Revue linguistique.** `NEEDS_NATIVE_REVIEW` résolu avant fusion des entrées concernées ; les changements techniques indépendants `MAY` être fusionnés séparément si l'indépendance est démontrée.

**QG-8 — Métriques de couverture.** Toute publication `MUST` indiquer corpus et licence, provenance et date, nombre de tokens et tokeniseur, traitement des noms propres/emprunts/code-switching, définition exact d'un token couvert, exclusions, version du système. **Règle du mainteneur, reprise telle quelle : seul le gain par formes uniques (net, particules et homographes exclus) est publiable ; le gain par lemme est une borne supérieure et `MUST NOT` être publié comme un gain.** WER, BLEU, chrF ne remplacent pas la validation linguistique.

**QG-9 — CI.** Un workflow `MUST` exister dans `apertium-kab` (build + QG-3 + QG-4). `bilingual.yml` `MUST` exécuter `make test` dans `apertium-kab` avant `make -j2 langs`. En l'état annoncé, un CI vert ne couvre que 19 mots isolés (`D-08`, à confirmer).

---

## 13. Registre des défauts et décisions

### 13.1 Défauts annoncés (à confirmer sur le `HEAD` refigé avant ratification pour les P0/P1)

| ID | Prio | Constat annoncé (preuve à joindre) | Action | Critère d'acceptation |
|---|---|---|---|---|
| `D-01` | **P0** | `post-kab.dix` = gabarit anglais `a→an`, alimente `eng-kab.autopgen.bin` | vider le gabarit ; n'ajouter que des règles kabyles sourcées | test de surface sur `a` + mot à initiale vocalique ; plus aucune règle non justifiée |
| `D-02` | **P0** | `.rlx` = gabarit ; `(n s)`, `(v)`, `(cnjcoo)` inexistantes → règles inertes | réécrire avec le jeu réel | au moins une règle par axe `KAB-CG-03`, chacune avec test + et − |
| `D-03` | P1 | `.twol` : 8 lignes, `"No phonological rule yet"` ; README annonce l'annexion | implémenter l'annexion (§8.1) et corriger le README | règles nommées + sourcées + testées ; README aligné |
| `D-04` | P1 | `<impf>` sans personne/nombre/genre | ajouter les traits d'accord | migration lexd + bidix + tests ; QG-4/QG-5 verts |
| `D-05` | P1 | thèmes `prs`/`neg`/`pprs` non définis | publier `dev/themes.tsv` | table validée contre le dataset ; définitions au registre |
| `D-06` | P1 | formes mixtes sans `# Dir/LR` (`beqqut-asd`, `beqquntk-d`, `bɣuɣas-d`, `bɣan-asd`) | grep exhaustif + marquage | aucune forme non canonique générable |
| `D-07` | P1 | `aberkan`, `aneggaru` étiquetés `<n>` (allégation de dépôt, non attestée dans les sources grammaticales consultées) | trancher `<adj>` vs `<n>`, migrer | décision écrite + tests d'accord `eng→kab`. **Contexte rev2 :** la question est réellement débattue — Chaker (1995, cité dans la littérature) considère les adjectifs comme une sous-classe des noms en kabyle — ce qui explique la difficulté, sans la trancher pour Apertium. |
| `D-08` | P1 | pas de workflow kab ; `make test` monolingue absent de la CI ; 19 mots isolés | QG-9 + extension de `TEST_CASES` | CI exécute les tests monolingues et des phrases |
| `D-09` | P2 | `kab.prob` non consommé ; `-u 2` asymétrique | harmoniser ou justifier | configuration documentée |
| `D-10` | P2 | `.tsx` dans la paire, non référencé par `Makefile.am`/`EXTRA_DIST` | déplacer ou justifier | `KAB-ARCH-04` respecté |
| `D-11` | P2 | README paire = `TODO test sentence` ; README.md kab annonce la génération collée | resynchroniser | exemples réels, exécutables |
| `D-12` | P2 | `ttnay` fondu dans `ini`, `ni` fondu dans `ini`, sans balise | documenter ou réviser (`O-05`) | fiche + test. **Rev2 :** `ni` est attesté comme lemme distinct (« être enfilé »), pas comme variante de `ini` (« dire ») — voir §7.4. |
| `D-13` | P3 | cibles speller/`zhfst` sans `speller/` ; `LEXCFLAGS` inutilisé | compléter, retirer ou désactiver | build propre |
| `D-14` | P2 | pas de registre machine-readable ; `Dir/RL`/`Use/Circ` non documentés ; pas de contrôle Unicode | `dev/tags.tsv` + extracteur + `check_unicode.py` + en-tête lexd | QG-1/QG-3 outillés |

**Règle rev1 :** aucun défaut P0/P1 ne peut être déclaré « constaté » sans la preuve jointe (extrait de fichier + `HEAD` + commande). Tant que la preuve n'est pas jointe, le défaut reste « annoncé ».

### 13.2 Décisions encore ouvertes

| ID | Question | Procédure de clôture |
|---|---|---|
| `O-01` | forme de citation verbale (impératif 2sg vs aoriste nu) | vérifier contre Naït-Zerrad (1994) ; impact sur 6 198 verbes ; décision écrite avant injection |
| `O-02` | renommage éventuel des thèmes (`prs`→`aor`, `past`→`pret`…) | table `dev/themes.tsv` + coût de migration bidix/tests ; arbitrage mainteneur |
| `O-03` | sous-types de noms propres activés | au premier lot de noms propres attestés |
| `O-04` | politique de variantes (collé/tiret, régionalismes) et asymétrie analyse/génération | spécification orthographique parente + décision |
| `O-05` | statut des dérivés lexicalisés (`ttnay`) | analyse linguistique sourcée + test de traduction |
| `O-06` | corpus parallèle libre de référence et protocole d'évaluation | candidat : corpus eng–kab Tatoeba ; licence, post-édition, protocole reproductible |

Toute autre question du brouillon 0.3.0 est **close par le §0** : moteur, balises d'état, transfert, `lt-trim`, `.lsx`, ordre CG/tagger, attribut `c`, UD, préférences, sous-lectures `+` — sous réserve du refigeage du §0.

---

## 14. Procédure de contribution (humains et agents IA)

Avant toute modification : lire cette spécification et les spécifications parentes ; lire les fichiers et la chaîne de compilation concernés ; identifier la couche responsable ; vérifier les formes auprès des sources (`KAB-LEX-04`) ; ne rien créer par analogie ; ajouter ou mettre à jour les tests ; exécuter les barrières applicables ; décrire les incertitudes.

Une PR `MUST` contenir : résumé, fichiers touchés, identifiants `KAB-*` / `D-*` / `O-*` concernés, justification linguistique ou technique, sources et exemples, tests ajoutés et résultats, limites connues, statut de revue native le cas échéant.

> **KAB-CONTRIB-01.** Un agent IA `MUST NOT` prétendre avoir lu un fichier, exécuté une commande, vérifié une forme ou obtenu une validation humaine s'il ne l'a pas réellement fait. Il `MUST` distinguer explicitement ce qui est observé, ce qui est déduit et ce qui reste à vérifier.
> **KAB-CONTRIB-02.** Un agent `MUST NOT` modifier le moteur, le jeu de balises, la convention de clitiques ou le format de transfert sans décision préalable du mainteneur (`KAB-ARCH-05`, `KAB-TAG-04`, `KAB-CLI-01`, `KAB-PAIR-03`).

---

## 15. Sources

**Apertium (consultées): ** `wiki.apertium.org` — *Apertium system architecture*, *Lt-trim*, *Apertium separable*, *Regression testing*, *Testvoc*, *Liste de symboles*, *Part-of-speech tagging* ; `github.com/apertium/lttoolbox` — `lttoolbox/dix.dtd` (attributs `sdef`, `pardef`, `e`) ; `github.com/apertium/apertium`.
**Kabyle (à consulter pour toute affirmation linguistique) :** Ben Si Saïd, S. (2020), « La voyelle initiale des noms et l'état d'annexion en kabyle (berbère) », *CJL/RCL* 65(2), 155–180, DOI 10.1017/cnj.2020.3 · Naït-Zerrad, K. (1994), *Manuel de conjugaison kabyle : 6000 verbes, 176 conjugaisons*, L'Harmattan · Chaker, Bouamara, Mansouri · dataset `taqbaylit/kabyle-verbs` (CC-BY-4.0) · `kab.wiktionary.org`, Glosbe, `tamsirt.numidya.net/cours` (découverte et attestation, non preuves grammaticales).
**Internes :** `kabyle-collation-spec.md`, `kabyle-color-specs.md`, `kabyle-hunspell-dictionary-spec.md` `[NON VÉRIFIÉ]`.

---

## Annexe A — Fiche lexicale (alignée sur `dev/*.tsv`)

```yaml
lemma: ""            # EL sg (nom/adj) ; citation non fléchie (verbe)
pos: ""              # balise du registre
paradigm: ""
features: []         # balises dans l'ordre canonique
forms: []            # formes attestées, avec source par forme
senses: []
variants: []         # admises en analyse seule -> # Dir/LR
region: ""
sources: []          # ouvrage/dataset/corpus/locuteur + date
status: proposed     # proposed | attested | needs_native_review | production
needs_native_review: true
notes: ""
```

## Annexe B — Fiche de règle

```yaml
id: KAB-RULE-0001
domain: ""           # twol | cg | lrx | t1x | t2x | t3x | postgen
statement: ""
environments: []
exceptions: []
examples: []         # attestés, sourcés
sources: []
implementation: {component: "", file: "", rule_name: ""}
tests: {positive: [], negative: []}
review: {reviewer: "", date: "", decision: ""}
```

## Annexe C — Formats de test

`tests/pairs.tsv` : `forme<TAB>analyse_attendue` · `tests/analyze_only.tsv` : formes admises en analyse seule · `tests/gold.tsv` : sortie idéale · `tests/forbidden.tsv` : sorties qui ne doivent **jamais** être produites. Paire : `TEST_CASES` au format `kab:eng`, phrases exigées en plus des mots.

## Annexe D — Checklist de PR

- [ ] Couche responsable identifiée ; identifiants `KAB-*`/`D-*`/`O-*` référencés
- [ ] Fichiers et modes réellement utilisés vérifiés (pas de description spéculative)
- [ ] Aucune forme inventée par analogie ; sources identifiables
- [ ] Balises présentes dans `dev/tags.tsv`
- [ ] Formes non canoniques marquées `# Dir/LR`
- [ ] QG-1 à QG-5 exécutées ; QG-6 sur le périmètre modifié
- [ ] `pairs.tsv` modifié = justifié ligne par ligne
- [ ] `NEEDS_NATIVE_REVIEW` résolu pour les entrées concernées
- [ ] §0 mis à jour si la chaîne de compilation change

## Annexe E — Commandes de référence

```bash
# inventaire réel des balises (à verser dans dev/tags.tsv)
grep -o '<[a-z0-9]*>' apertium-kab.kab.lexd | sort | uniq -c | sort -rn
# formes non canoniques générables (D-06)
grep -nE ':[^ ]*(asd|asn|k-d|k-n|t-d|t-n)( |$)' apertium-kab.kab.lexd | grep -v 'Dir/LR'
# annexion réellement implémentée (D-03)
grep -c '<ann>' apertium-kab.kab.lexd ; grep -c '<=' apertium-kab.kab.twol
# bug du post-générateur (D-01)
echo "^a<prt>$ ^argaz<n><m><sg>$" | lt-proc -g kab.autogen.bin | lt-proc -p kab.autopgen.bin
# tests
make test                                   # monolingue
make test                                   # paire (les deux directions)
# refigeage du §0 (obligatoire avant ratification)
git rev-parse HEAD; git log -1 --format=%ci; git status --short
```

## Annexe F — Changements par rapport au brouillon `0.3.0-draft`

1. Ajout du §0 « état vérifié », avec méthode, limites et hash.
2. Les 14 questions ouvertes sont closes par le code, sauf 6 (`O-01`…`O-06`).
3. §3–4 réécrits : chaîne combinée lexd/twol→HFST→lttoolbox, trimming asymétrique réel.
4. §8.3 réécrit : clitiques en balises concaténées, pas de sous-lectures `+`.
5. `regtest`/`testvoc` remplacés par le harness réel ; `testvoc` classique explicitement déclaré inapplicable tel quel et remplacé par un contrôle outillé sur la cible `debug`.
6. Ajout du registre de défauts `D-01`…`D-14`, avec preuve, action et critère d'acceptation.
7. Barrières Unicode et registre de balises transformées en scripts versionnés avec format de rapport.
8. Suppression des fichiers et mécanismes spéculatifs (préférences, `.lsx` imposé) et de la mise en garde infondée sur `c="…"`.

## Annexe G — Journal de vérification (rev1, 2026-12-11)

**Ce que j'ai pu vérifier :**

- **Apertium — architecture HFST.** Un transducteur HFST repose sur un fichier morphotactique (`lexc`) + un fichier `twol`/`xfst`, compilé par `hfst-twolc`[^1]. La chaîne lexd+twol→HFST→lttoolbox est donc plausible et cohérente avec l'outillage.
- **Apertium — trimming / testvoc.** Le trimming est l'intersection monodix ∩ bidix[^2] ; avec `lt-trim`, il n'y a plus besoin de tester l'étape analyseur → bidix (marques `@`), car l'analyseur ne contient que ce que le bidix contient[^4]. Il reste nécessaire de chasser les `#`, souvent dus à des bogues de transfert[^2]. **→ Correction appliquée en §4 / QG-6.**
- **Apertium — transfert.** Trois stades : transfert (`.t1x`), interchunk (`.t2x`), postchunk (`.t3x`)[^3]. Conforme à la spec.
- **Kabyle — Ben Si Saïd (2020).** L'article porte bien sur « la voyelle initiale des noms et l'état d'annexion en kabyle »[^6]. Référence conservée.
- **Kabyle — thèmes verbaux.** La tradition distingue prétérit, aoriste intensif et futur (`ad` + aoriste)[^5]. **→ Correction appliquée :** ne pas appeler l'intensif un « présent » ; distinguer aoriste simple vs intensif dans `dev/themes.tsv`.

**Ce que je n'ai pas pu vérifier (et que la spec ne doit donc pas affirmer comme fait) :**

- Contenu réel, lignes, hashes et `HEAD` des deux dépôts GitHub (aucun clone/lecture directe dans cette session).
- Les exemples de formes (`tizit/tizitt`, `beqqut-asd`, `aberkan`, `ttnay`, `illi/nni/telli`, `axxam→ixxamen`, etc.) : plausibles comme illustrations, mais non attestés ici.
- L'alphabet exact du `.twol` réel, le contenu du `.udx`, du bidix, des `.t*x`, des tests et des `README`.
- **Incohérence interne relevée :** un `.twol` de 8 lignes annoncé comme vide ne peut pas en même temps déclarer l'alphabet complet du §5. À lever au refigeage : soit l'alphabet est ailleurs (en-tête lexd ?), soit le `.twol` n'est pas vide.

**Conséquence :** en l'état, ne pas ratifier sur la base du §0 du brouillon. Refiger le §0 (KAB-META-03), joindre les preuves des P0/P1, puis solder `D-01`/`D-02` avant publication — sinon la spec interdit formellement ce que le dépôt ferait tourner.


## Annexe H — Exemples vérifiés vs retirés (rev2, 2026-12-11)

### H.1 Hiérarchie des sources utilisées

| Tier | Sources | Statut |
|---|---|---|
| **A — primaire Apertium** | Wiki Apertium (`Testvoc`, `Apertium and Constraint Grammar`) ; `Makefile.am` de `apertium-hbo` (code réel, consulté en ligne) | Fait foi pour l'outillage |
| **B — linguistique à comité / thèse** | Ben Si Saïd (2020) ; Mettouchi (2014) ; Taine-Cheikh | Fait foi pour la grammaire, à consulter en texte intégral |
| **C — grammaire secondaire** | `Kabyle grammar` (Wikipedia, synthèse de la littérature) | Utile pour les paradigmes, **à recouper** avec Naït-Zerrad avant de figer un exemple dans un test |
| **D — pédagogique** | Bubblegum, Amazighia, Polyglot Club | Découverte / illustration seulement, **jamais** preuve grammaticale à elle seule |

### H.2 Exemples vérifiés (utilisables dans les tests)

| Phénomène | Exemple vérifié | Source (tier) |
|---|---|---|
| Pluriel externe | `argaz` → `irgazen` « hommes » | C |
| Pluriel interne | `adrar` → `idurar` « montagnes » | C |
| Pluriel mixte | `afus` → `ifassen` « mains » ; `izi` → `izan` « mouches » | C |
| Pluriel à sens distinct | `iri` → `iran` « bord » / `irawen` « responsabilité » | C |
| Pluriel tantum | `aman` « eau », `medden` « gens » (pas de singulier) | C |
| Genre / féminin | `aqcic` « garçon » → `taqcict` « fille » | C |
| Annexion `aCC-` → `weC-` | `argaz` → `wergaz` ; `azrem` → `wezrem` « serpent » | C |
| Annexion `a` → `u` | `amaziɣ` → `umaziɣ` ; `adrar` → `udrar` ; `ameqqran` → `umeqqran` | C |
| Annexion féminine | `tamurt` → `tmurt` ; `tamɣart` → `temɣart` | C |
| Annexion `aCV-` → `waCV-` | `aman` → `waman` ; `asif` → `wasif` « rivière » | C |
| Sujet post-verbal | `Yewwet weqcic aydi` « le garçon a frappé un chien » | C |
| Après `n` | `kas n waman` « un verre d'eau » | C |
| Paradigme complet | `afeg` : prétérit `ufeg`, prétérit négatif `ufig`, aoriste `afeg`, intensif `ttafeg` ; 1sg `ufgeɣ / ufigeɣ / afgeɣ / ttafgeɣ` ; 3pl m `ufgen / ufigen / afgen / ttafgen` | C |
| Citation verbale | forme de citation = impératif 2sg (`afeg`) | C, à confirmer en B (Naït-Zerrad) |
| Verbes fort/faible | `aru` : prétérit `uriɣ`, aoriste `aruɣ`, intensif `ttaruɣ` ; `krez` : `kerzeɣ / ad kerzeɣ / kerrzeɣ` | C |
| Négation | `ur urareɣ ara` ; `ur yeddi ara` (nég. de `yedda`) ; `ur ttaru ara` (impératif négatif, intensif) | C |
| Directionnels | `iruḥ-d` « il est venu » / `iruḥ-n` « il est allé » ; `awi-d aman` / `awi-n aman` | C |
| Possessifs suffixés | `axxam-iw` « ma maison », `axxam-nneɣ` « notre maison » ; `baba-s` « son père », `yemma-k` « ta mère » | C |
| Objet direct/indirect | `yuɣ-it` « il l'a acheté » ; `yenna-yas` « il lui a dit » ; `yefka-yas-t` « il le lui a donné » | C |
| Démonstratifs | `axxam-agi` « cette maison-ci » ; `axxam-nni` « cette maison-là / déjà connue » | C |
| Prédicatif `d` | `d taqcict` « c'est une fille » ; `nekk d argaz` « je suis un homme » ; suivi d'un nom à l'état libre | C |
| Dérivation causative | `kcem` → `ssekcem` « introduire » ; `ɣer` → `ssɣer` « enseigner » ; `ni` « être enfilé » → `sni` « enfiler » | C |
| Dérivation réciproque/passive | `zer` → `mzer` « se voir mutuellement » ; `krez` → `ttwakrez` « être labouré » | C |

### H.3 Exemples retirés ou corrigés (ne plus utiliser)

| Exemple du brouillon | Décision rev2 | Motif |
|---|---|---|
| `tizit` / `tizitt` → `tizatin` | **Retiré** | `tizit` = « moustique » attesté, mais aucun pluriel `tizatin` trouvé ; remplacé par `iri` → `iran` / `irawen` |
| `bɣu` : `beqquɣ` / `beqqun` | **Retiré** | Non attesté dans les sources consultées ; remplacé par le paradigme complet de `afeg` |
| `beqqut-asd`, `beqquntk-d`, `bɣuɣas-d`, `bɣan-asd` | **Conservés comme hypothèses de dépôt uniquement** | Non trouvés dans les sources grammaticales ; à confirmer par grep sur le `HEAD` refigé |
| `yemma` → `tiyemmatin` | **Retiré** | Pluriel non trouvé ; `yemma` documenté comme nom de parenté à possessif inhérent |
| `tizatin-iw` (exemple de clitique) | **Remplacé** | Par `axxam-iw` / `axxam-nneɣ`, attestés |
| `ni` → variante de `ini` | **Retiré, correction** | `ni` attesté comme lemme distinct (« être enfilé ») vs `ini` (« dire ») |
| `ttnay` rattaché à `ini` | **Hypothèse non attestée** | Aucune source consultée n'atteste `ttnay` |
| `aberkan`, `aneggaru` étiquetés `<n>` | **Hypothèse de dépôt** | Non attestés dans les sources grammaticales consultées ; la difficulté `<adj>` vs `<n>` est réelle (Chaker) |
| `illi`, `nni`, `telli` (homographies verbales) | **À attester** | Non vérifiés comme exemples d'homographie dans les sources consultées |

### H.4 Points Apertium vérifiés sur code réel (tier A)

Le `Makefile.am` de `apertium-hbo` (module HFST lexd+twol de référence) confirme le patron de compilation décrit au §0.2 : `cat $< | grep -v 'Dir/LR'` pour la génération, `grep -v 'Dir/RL'` pour l'analyse, `lexd -U` → `hfst-txt2fst`, `hfst-compose-intersect` avec le `.twol.hfst`, `hfst-fst2fst -O` pour `autogen`, et la cible `debug` avec `grep -v 'Dir/RL' | grep -v 'Use/Circ'`. Cela valide le **mécanisme** (pas le contenu kabyle, qui reste à refiger).

**Fin — `0.3.0-rev2`, 2026-12-11.**

[^1]: Difference between revisions of "Starting a new language with HFST" — https://wiki.apertium.org/w/index.php?title=Starting_a_new_language_with_HFST&diff=37299&oldid=prev
[^2]: Automatically trimming a monodix — https://wiki.apertium.org/wiki/Automatically_trimming_a_monodix
[^3]: Transfer Stages | apertium/apertium | DeepWiki — https://deepwiki.com/apertium/apertium/3.4-transfer-stages
[^4]: Testvoc - Apertium — https://wiki.Apertium.org/wiki/Testvoc
[^5]: Kabyle language - Wikipedia — https://webcf.waybackmachine.org/web/20201109220904/http://en.wikipedia.org/wiki/Kabyle_language
[^6]: Samir Ben Si Said - H-Index Details | AD Scientific Index — https://adscientificindex.com/scientist/samir-ben-si-said/5220183/
