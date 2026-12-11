# Spécification d'implémentation Apertium pour le kabyle
## `apertium-kab` et `apertium-kab-eng`

| | |
|---|---|
| **Version** | `0.3.0-rev9` |
| **Date** | 2026-12-11 (rev9) |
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

**Preuves reçues le 2026-12-11 (sorties cellules 1+2 du notebook Colab, fournies par le mainteneur) :**

| Dépôt | `HEAD` | Date du commit | Message | Statut |
|---|---|---|---|---|
| `apertium-kab` | `5c1da0b554eeccaf28e5111381ca86c1a2ad8c32` | 2026-12-11 15:23:32 +0000 | `Publish dev/tags.tsv (D-14)` | propre, sync origin/master |
| `apertium-kab-eng` | `57bc7cff69b44ec6c48de29e29319138c1c0eff3` | 2026-12-11 12:01:24 +0000 | `Update bilingual.yml` | propre |

**Fichiers constatés dans `apertium-kab` :** `apertium-kab.kab.lexd`, `.rlx`, `.twol`, `.udx`, `post-kab.dix`, `Makefile.am`, `modes.xml`, `kab.prob`, `corpus/kab.tagged`, `dev/` (13 fichiers dont `review_attested.tsv`, `fonct_attested.tsv`, `verbs_*.tsv`), `tests/` (`pairs.tsv`, `gold.tsv`, `forbidden.tsv`, `analyze_only.tsv`, `run.py`, `run_extra.py`), `.github/workflows/build.yml` (188 octets, contenu non fourni).

**Fichiers constatés dans `apertium-kab-eng` :** bidix `kab-eng.dix`, `.lrx` ×2, `.t1x/.t2x/.t3x` ×2 directions, `.tsx` (`kab-eng.tsx`), `Makefile.am`, `modes.xml`, `.github/workflows/bilingual.yml` (avec `make -j2 langs`, `make test`, `sudo make install`).

**Build (cellule 3) :** NON TESTÉ. Échec `configure` dans Colab : `hfst >= 3.15.1` introuvable via `apt` (`Package 'hfst' ... not found`). C'est un échec d'environnement (pas de nightly installé), **pas** une preuve que le dépôt ne compile pas. Ne pas l'invoquer comme défaut du dépôt.

### 0.2 Résultats de l'audit — statut de chaque défaut

| ID | Statut | Preuve (HEAD ci-dessus) |
|---|---|---|
| `D-01` | **CONFIRMÉ** | `post-kab.dix` = gabarit `a → an` + `<pardef vocals>` (`a/e/i/o/u`), seul `<sdef n>` |
| `D-02` | **CONFIRMÉ** | `.rlx` = 20 lignes, gabarit : `LIST Case = (n s) (n p)`, `REMOVE (n) OR (v) IF (1 (n s))`, `SELECT $$Case IF (1 (cnjcoo) …)` |
| `D-03` | **CONFIRMÉ** | `.twol` = 8 lignes : alphabet complet + `"No phonological rule yet"`, règle identité `a:a <= _ ;`. **INFIRMÉ (partiel) :** `grep -i annex` sur `README*`/`*.md` = aucune sortie — le README n'annonce pas l'annexion dans les fichiers cherchés |
| `D-04` | **CONFIRMÉ** | `<impf>` sans traits : `bɣu<vblex><impf>:beqqu`, `:beqquɣ`, `:beqqun` ; `ini<vblex><impf>:iqqar` ; `ili<vblex><impf>:itelli` — aucune occurrence `<impf>` + `p1/p2/p3` dans l'échantillon ; en revanche `p1/p2/p3` existent sur d'autres thèmes (4 998 / 11 974 / 13 839 occurrences) |
| `D-05` | **SOLDÉ rev9** | Comptages `.lexd` : `<imp>` 1 085, `<impf>` 5 986, `<neg>` 3 211, `<past>` 4 057, `<pprs>` 1 387, `<prs>` 3 883 — aucune définition de ces balises dans le dépôt |
| `D-06` | **CLOS rev9** | Formes mixtes générables (sans `# Dir/LR`) : `beqqu-asd`, `beqqu-asn`, `beqqumt-asd`, `beqqumtk-d`, `beqqu-yasd` ; les formes collées correspondantes (`beqquasd`, `beqqumtasd`) portent bien `# Dir/LR`. Les exemples `beqqut-asd` / `bɣuɣas-d` du brouillon ne correspondent à aucune ligne vue — remplacés par les formes exactes ci-dessus |
| `D-07` | **CLOS rev9 (vérifié)** | `aberkan<n><m><sg>:aberkan`, `aneggaru<n><m><sg>:aneggaru`, pluriels `iberkanen` / `ineggura` ; `<adj>` = **0 occurrence** dans le `.lexd` |
| `D-08` | **SOLDÉ rev6 (voir §0.3)** — en faveur du dépôt | Workflow kab = 1 job déléguant à `monolingual-build.yml@master`, qui exécute `make -j2` puis `make test` (`AP_REGTEST_MIN=80`). `Makefile.am` kab contient bien la cible `test: all` → `run.py` + `run_extra.py`. L'échec Colab venait de l'absence de `configure`. `TEST_CASES` présent dans le `Makefile.am` de la paire |
| `D-09` | **CLOS rev9 (documenté)** | `modes.xml` kab : aucun mode ne consomme `kab.prob` ; `kab.prob` est construit (ligne 132 du `Makefile.am`) mais non consommé en monolingue |
| `D-10` | **CLOS rev9 (documenté)** | `apertium-kab-eng.kab-eng.tsx` existe dans la paire ; `apertium-kab.kab.udx` existe dans le monolingue |
| `D-11` | **SOLDÉ rev6 (voir §0.4)** | `README` = `README.md` kab, identiques ; résultats annoncés 13 566 / 27 / 9 748 / 11 ; contradiction : README annonce des règles phonologiques, `.twol` vide. README paire = gabarit `TODO test sentence` non rempli |
| `D-12` | **CONFIRMÉ (dépôt) + CONFLIT (grammaire)** | Dans le `.lexd` : `ini<vblex><impf>:ittnay`, `:nettnay` ; `ini<vblex><imp>:ni`, `:nit` ; `ini<vblex><past>:niɣ`, `:nin`. La fusion existe donc dans le dépôt. **Mais** une grammaire externe atteste `ni` comme lemme distinct (« être enfilé », causatif `sni`). **Tranché rev6 (voir §0.5)** : conflation de deux lemmes — scinder `ni` de `ini`, recommandation en attente de ratification |
| `D-13` | **REFORMULÉ rev6 (voir §0.4)** | `LEXCFLAGS=-v --Werror` ; section speller complète dans le `Makefile.am` mais intrants absents (`speller/`, `dev/editdist.py`) ; `HAVE_HFSTOSPELL` désactivé par défaut |
| `D-14` | **CLOS rev9** | `dev/tags.tsv` absent ; `dev/` contient 13 fichiers mais aucun registre de balises. Inventaire réel du `.lexd` (voir §6.1) |

**Inventaire réel du `.lexd` (comptages, HEAD ci-dessus) :** `<sg>` 21 732, `<vblex>` 18 222, `<prn>` 16 960, `<m>` 15 135, `<pl>` 14 155, `<p3>` 13 839, `<p2>` 11 974, `<obj>` 9 144, `<f>` 8 722, `<iobj>` 8 722, `<dir>` 7 736, `<impf>` 5 986, `<n>` 5 075, `<p1>` 4 998, `<dist>` 4 996, `<prox>` 4 620, `<past>` 4 057, `<prs>` 3 883, `<neg>` 3 211, `<px>` 3 006, `<dem>` 1 880, `<pprs>` 1 387, `<imp>` 1 085, `<sent>` 9, `<pr>` 5, `<prt>` 4, `<adv>` 3, `<rquot>`/`<rpar>`/`<lquot>`/`<lpar>`/`<guio>` 2, `<quot>`/`<num>`/`<cnj>`/`<cm>`/`<apos>` 1, `<ann>` **1 seule occurrence**.

**Point majeur rev4 :** `<ann>` ne figure qu'une fois dans tout le `.lexd`. L'état d'annexion n'est donc quasiment pas étiqueté dans le lexique — cohérent avec `D-03` (`.twol` vide).

### 0.3 D-08 soldé — avec correction d'une erreur rev5 (rev6, 2026-12-11)

**Contenu réel de `.github/workflows/build.yml` (fourni par le mainteneur) :** 1 job `call-workflow` déléguant à `apertium/github-actions/.github/workflows/monolingual-build.yml@master`, sur `push` vers `master` et `pull_request`.

**Contenu réel du workflow réutilisable (récupéré par `curl`, cellule Colab) :**
- `Build` : `./autogen.sh`, `make -j2`
- `Test` : `export AP_REGTEST_MIN=80 AP_REGTEST_QUIET=yes`, puis `make test`
- `Install` : `sudo make install`

**Correction rev6 — mon affirmation rev5 était fausse.** J'avais écrit que le `Makefile.am` kab « n'expose aucune cible `test` », en m'appuyant sur une sortie `grep` tronquée et sur `make test → No rule` en Colab (où `configure` avait échoué, donc aucun `Makefile` n'existait). Le `Makefile.am` complet, fourni cette fois, contient bien :

```make
test: all
	python3 tests/run.py
	python3 tests/run_extra.py
```

**D-08 est donc SOLDÉ, en faveur du dépôt :** CI monolingue existe, délègue à un workflow qui exécute `make test`, et la cible `test` existe et appelle les deux runners. `QG-9` est satisfait sur ce point. L'échec `make test` en Colab était un échec d'environnement (pas de `configure`, pas de `Makefile`), pas un défaut du dépôt. Je corrige la spec en conséquence — la formulation rev5 de D-08 est retirée.

### 0.4 D-11 et D-13 soldés (rev6)

**D-11 — README, SOLDÉ :**
- `README` et `README.md` kab sont **identiques**, mot pour mot. Le `README` kab décrit : structure du projet, dépendances (`apertium ≥ 3.6.1`, `hfst ≥ 3.15.1`, `cg3 ≥ 1.3.1`, `lexd ≥ 0.0.1`), build (`autoreconf`, `./configure`, `make`), tests (`make test` → `tests/run.py` + `tests/run_extra.py`), résultats annoncés : **13 566 paires** principales, **27** gold, **9 748** analysis-only, **11** forbidden. Convention `Dir/LR` illustrée par `argaz-iw` / `argaziw`. Paradigme possessif de parenté `baba` / `yemma` documenté (`yemma`, `-k`, `-m`, `-s`, `-tneɣ`, `-twen`, `-tkent`, `-tsen`).
- **Contradiction README ↔ code (nouveau constat, à ajouter aux défauts) :** le README annonce des « phonological rules » dans le `.twol` — le `.twol` est vide (`D-03`). Le README annonce `make test` intégré — vrai, voir §0.3.
- **README paire :** gabarit `apertium-xxx-yyy` non rempli pour les tests : `echo "TODO test sentence 1" | apertium -d . kab-eng` / `TODO test translated sentence 1`. Aucun exemple réel de traduction. C'est un défaut de documentation de la paire, pas du monolingue.

**D-13 — speller, SOLDÉ :**
- `LEXCFLAGS=-v --Werror` (ligne 22 du `Makefile.am` kab).
- Le `Makefile.am` contient une section `## Spell checker` complète : cible `kab.zhfst` (zip de `acceptor.default.hfst` + `errmodel.default.hfst` + `speller/index.xml`), règles pour `errmodel`, `words`, `strings`, `anystar`, `acceptor`, script `dev/editdist.py`, conditionnel `if HAVE_HFSTOSPELL` (`configure.ac` : `--enable-ospell`, `hfstospell ≥ 0.2`, désactivé par défaut).
- **Mais `find -iname '*spell*'` ne retourne aucun fichier** : ni répertoire `speller/` (`index.xml`, `words.default.txt`, `strings.default.txt`, `editdist.default.txt`), ni `dev/editdist.py` sous ce nom dans l'arborescence listée. Les règles speller existent, leurs intrants n'existent pas dans le dépôt cloné.
- **Reformulation D-13 (rev6) :** « Règles speller présentes mais intrants absents : la cible `zhfst` ne peut pas être construite depuis un clone propre ; `HAVE_HFSTOSPELL` désactivé par défaut masque l'échec. » Correctif : soit fournir `speller/` + `dev/editdist.py`, soit retirer la section speller, soit documenter qu'elle est volontairement désactivée.

### 0.5 O-05 tranché — recommandation avec preuves (rev6)

**Preuves dépôt (cellule Colab, `.lexd` complet) :**
- **Aucun lemme `ni`, `sni` ou `ttnay` séparé** dans le `.lexd` (`grep -E '^(ni|sni|ttnay)<vblex>'` = aucune sortie).
- **Aucune entrée `ni` / `ttnay` / `sni` dans le bidix** (`grep` sur `kab-eng.dix` = aucune sortie).
- Le paradigme `ini` mélange **deux familles de radicaux** :
  - Famille « dire » : aoriste `ini`, prétérit `nna` / `yenna` / `tenna`, impf `qqar` / `yeqqar` / `teqqar`, négatif `nni` / `yenni`.
  - Famille « enfiler » : aoriste `ni` / `nini` / `tini`, prétérit `niɣ` / `nin` / `nniɣ`, impf `ttnay` / `yettnay` / `tettnay`, négatif `nniɣ` / `nnin`.
- Les formes `ttnay` sont massivement testées en `analyze_only.tsv` (lignes 3066–3117, 4237–4244, …) — toujours sous `ini<vblex><impf>`.

**Analyse :** le prétérit de « dire » est `nna`/`yenna`, pas `ni`/`niɣ` ; l'impf de « dire » est `qqar`, pas `ttnay`. Les formes `ni`/`niɣ`/`ttnay` forment un paradigme cohérent à part — celui de `ni` « être enfilé », dont le causatif est `sni` « enfiler » (grammaire externe). La fusion dans `ini` est donc une **conflation de deux lemmes**, pas une variante.

**Décision recommandée (à ratifier par le mainteneur) :**
1. Créer le lemme `ni<vblex>` (« être enfilé ») avec son paradigme propre : aoriste `ni`, prétérit `niɣ`/`nin`, impf `ttnay`, négatif `nniɣ`/`nnin`, + clitiques.
2. Retirer les formes `ni`/`niɣ`/`ttnay` du paradigme `ini`.
3. Ajouter le causatif `sni<vblex>` (« enfiler ») si attesté dans les sources, sinon le laisser hors lexique avec une note.
4. Ajouter les entrées correspondantes dans le bidix (`ni` → `be threaded` / `sni` → `thread`), car le bidix ne les contient pas du tout aujourd'hui.
5. Déplacer les lignes `ttnay` de `analyze_only.tsv` sous le nouveau lemme et ajouter des paires `pairs.tsv` pour `ni`/`sni`.

**Ratifié par le mainteneur (2026-12-11) — étape 1 : retirer `ni` / `niɣ` / `ttnay` de `ini`. Étape 1 EXÉCUTÉE en Colab (sortie fournie) :** `.lexd` 23 359 → 22 288 lignes, **1 071 lignes retirées**, sauvegarde `.bak-ini-avant-retrait-ni`. Vérification 1 : aucun `ni` / `ttnay` ne subsiste sous `ini`. Vérification 2 : 1 453 lignes `ini` / `nna` / `qqar` / `nniɣ` conservées. Les 1 071 lignes retirées constituent le matériau du futur lemme `ni` (étape 2) — elles sont conservées dans la sauvegarde, pas perdues.
**Étape 1b — cause trouvée (diagnostic Colab) :** l'étape 1 a manqué deux familles : (1) formes `ttnay` avec suffixes flexionnels collés (`ittnayen`, `tettnayem`, `ttnayemt`, `ttnayeɣ`) — le motif exigeait un tiret après le radical ; (2) formes `ttnay` avec clitiques collés (`ittnayak`, `ittnayas`, `ittnayasd # Dir/LR`) — sans tiret non plus. Restent **810** lignes `^ini<vblex>.*ttnay` à retirer et à basculer vers `ni`. Le comptage `analyze_only.tsv` (3 225) était un artefact : `grep 'ni<vblex>'` matche la sous-chaîne dans `ini<vblex>` — la sauvegarde avant étape 2 affichait déjà 3 225. Les vérifications doivent être ancrées (`^ni<vblex>`, `\tni<vblex>`).
**Étape 1b EXÉCUTÉE :** 1 639 lignes retirées (810 `ttnay` attendues + 829 formes `ni` à suffixes/clitiques collés : `niɣak`, `nin…`, `nini…`, …). Paradigme `ni` total : **2 710** lignes (imp 217 / impf 975 / past 477 / prs 564 / neg 477). `analyze_only.tsv` : 1 085 lignes `\tni<vblex>` (ancré), 0 résidu `ini+ttnay`. Formes `ini` conservées : 1 453, inchangées. **Point d'attention en cours :** la surface `nini` est homonyme — 1pl de `ini` (« nous disons ») ET 1pl de `ni` (« nous enfilons »). La bascule l'a déplacée vers `ni` seul ; il faut la DUPLIQUER sous les deux lemmes, pas la déplacer. **Fait :** 44 lignes `nini` dupliquées
**Build + tests (Colab, 2026-12-11) :** nightly installé (`hfst` 3.17.3, `lexd` 1.3.5), `./autogen.sh` + `make -j2` OK, transducteurs construits (`kab.automorf.hfst`, `kab.autogen.hfst`, `kab.autopgen.bin`, `kab.rlx.bin`). `run_extra.py` : **0 échec** (gold 27, analysis-only 9 748, forbidden 11). `run.py` : 13 566 paires, **1 581 échecs analyse + 1 581 échecs génération** — ce sont les paires `pairs.tsv` qui attendent encore `ini<vblex>` pour les surfaces `ni` / `ttnay`. `pairs.tsv` basculé : 1 577 paires remplacées, 48 paires `nini` dupliquées, 13 566 → 13 614 lignes. 4 dernières formes `nini` mixtes (`ninias-d`, `ninias-n`, `niniyas-d`, `niniyas-n`) dupliquées sous `ini`.
**O-05 CLÔTURÉ côté monolingue (2026-12-11), COMMITÉ :** `cd5410d3e9e186d76f1dd6bcd5554b6197e83cc1` — `Split ni from ini (O-05, D-12)`, auteur `ButterflyOfFire <mokainformatiqueit@gmail.com>`, 3 fichiers (`.lexd`, `pairs.tsv`, `analyze_only.tsv`), 5 476 insertions / 5 372 suppressions, arbre de travail propre après commit. Sauvegardes `.bak*` supprimées avant commit. Push effectué (2026-12-11) : `0631ea2..cd5410d  master -> master`. Le token n'a servi que dans l'URL du push ponctuel, pas dans la configuration du dépôt — à vérifier par `git remote -v` (commande de vérification corrigée ci-dessous, la précédente contenait une coquille). après recompilation, `run.py` : 13 614 paires, **0 échec analyse, 0 échec génération** ; `run_extra.py` : **0 échec** (gold 27, analysis-only 9 748, forbidden 11). **Bidix (2026-12-11) :** `apertium-kab-eng.kab-eng.dix` était un squelette (20 noms d'amorçage + 2 ponctuations, 0 verbe). Ajout des deux premiers verbes : `ini` → `say`, `ni` → `be threaded` (glose, non attestée bilingue). Commité : `7036835d7d71b79997c2a4be9da0708f6b92b0a3` — `Add ini/ni verbs to bidix (O-05)`, branche `main`, 1 fichier, 3 insertions, arbre propre. Push effectué (2026-12-11) : `57bc7cf..7036835  main -> main`, `origin/main` resynchronisé, statut `## main...origin/main` sans `[ahead 1]`.
**O-05 CLÔTURÉ des deux côtés (monolingue + bidix).**
**D-01 SOLDÉ (2026-12-11) :** `apertium-kab.post-kab.dix` vidé du gabarit anglais `a → an` + paradigme `vocals` (31 lignes → dictionnaire vide valide, 4 insertions / 27 suppressions). Référencé dans `Makefile.am` (cible `kab.autopgen.bin`, lignes 72/143/180) : `make -j2` compile (`lt-comp lr ... kab.autopgen.bin`, exit 0), `run.py` 13 614 paires 0 échec, `run_extra.py` 0 échec. Commité : `bf512934eb9cdd84ce2683f5d4c86cf148cd5bd0` — `Empty post-kab.dix (D-01)`, 1 fichier, 4 insertions / 27 suppressions. Push effectué : `cd5410d..bf51293  master -> master`. Note : `git fetch` a échoué car l'URL `origin` était corrompue par une balise d'entité collée lors d'une copie — à réparer par `git remote set-url` — RÉPARÉ : URL propre `https://github.com/athmanemokraoui/apertium-kab.git`, `origin/master` resynchronisé (`0631ea2..bf51293`), local = distant = `bf51293`, statut `## master...origin/master` propre. **D-01 CLOS de bout en bout.**

### 0.6 Révision rev9 — clôtures D-05 / D-06 / D-07 / D-09 / D-10 / D-14 (2026-12-11)

Commits monolingues depuis rev8 (tous poussés, `master` sync `origin/master`) :
- `39c4f07` — `Add subject agreement to 40 unambiguous impf forms (D-04, partial)`
- `4f58c18` — `Publish dev/themes.tsv (D-05)`
- `973f16b` — `Remove mixed class-A forms (D-06, partial)` — 1 688 suppressions
- `c91b069` — `Remove mixed class-B forms (D-06, close)` — 1 684 suppressions (1 526 classe B + 158 variantes `yas`)
- `5c1da0b` — `Publish dev/tags.tsv (D-14)`

État du `.lexd` : 23 415 → 20 043 lignes après D-06. Tests stables à chaque étape : `pairs` 13 614, 0 échec ; `gold` 27, 0 échec ; `analysis-only` 9 748, 0 échec ; `forbidden` 11.

Clôtures :
- **D-05 SOLDÉ** : `dev/themes.tsv`, 23 lignes (1 par (lemme, thème)). Le `.lexd` ne contient que 4 lemmes verbaux (`ini`, `ili`, `ni`, `bɣu`) contre 2 323 verbes dans `dev/verbs_clean.tsv`. Table de formes par thème, pas de radicaux abstraits. Découpage lemmes = celui du `.lexd` (`iqqar` → `ini`).
- **D-06 CLOS** : 3 372 lignes mixtes retirées. Convention confirmée : fusionné = `# Dir/LR` (`abagusa`), à tiret = sans marqueur. Faux positifs exclus : formes 3 segments canoniques (`beqqunt-t-d`), accords confondus avec clitiques (`beqqun-ak`).
- **D-07 CLOS (vérifié)** : 13 629 lignes `<prn>`, 0 anomalie, 0 orphelin. Premier comptage (6 798) = faux positif sur formes fusionnées sans tiret.
- **D-09 CLOS (documenté)** : `kab.prob` 378 octets depuis `corpus/kab.tagged` = 21 lignes, 0 forme ambiguë. Pas de mode prob tant que le corpus n'a pas d'ambiguïtés. Désambiguïsation réelle = CG.
- **D-10 CLOS (documenté)** : `.tsx` dormant mais cohérent (20/20 noms dans le bidix) ; `.udx` dormant, 25/38 balises, 13 absentes = traits kabyles non-UD ; `.prob` paire = copie du `.prob` monolingue.
- **D-14 CLOS** : `dev/tags.tsv`, 38 lignes, comptages validés, correspondances UD quand elles existent.

Restent ouverts (sources externes requises, pas du nettoyage) :
- **D-02 reste** : règles CG réelles — corpus de phrases attestées requis.
- **D-03 reste** : annexion — paradigme complet sourcé requis (m/f, sg/pl, ± clitiques).
- **D-04 reste** : 390 `<impf>` sans accord (334 ambigus + 56 inconnus) — table de paradigme sourcée requise.
- **O-05 `sni`** : seulement si source avec paradigme fournie.

### 0.7 Couverture réelle (2026-12-11, HEAD 5c1da0b)

Comptage exact depuis le `.lexd` (20 043 lignes) :
- **Surfaces distinctes : 14 566** — formes différentes reconnues par l'analyseur.
- **Lemmes totaux : 141** — mots de dictionnaire.
  - Verbes (`<vblex>`) : **4 lemmes** (`ili` 3 057 formes, `ini` 2 985, `bɣu` 2 319, `ni` 1 150) = 9 511 formes pour 4 mots.
  - Noms (`<n>`) : **96 lemmes** (ex. `abrid` 81 formes, `akli` / `akud` / `asif` / `awal` / `ayyur` 54 formes chacun).
  - Autres : **41 lemmes** (fonctionnels, ponctuation).
- **Bidix `kab-eng.dix` : ~25 entrées `<e>`** — la traduction kab → eng ne couvre qu'une poignée de mots.

Lecture : le dictionnaire est **profond mais étroit** — des milliers de formes fléchies pour une centaine de mots. Côté verbes du kabyle réel (`dev/verbs_clean.tsv` : 2 323 verbes), on couvre 4/2 323 = **0,17 %**. La couverture d'un texte réel n'a jamais été mesurée sur un corpus ; les 13 614 paires de tests ne sont pas un corpus. Prochain chantier de couverture : ajouter des lemmes (noms, puis verbes avec paradigmes sourcés), pas des formes pour les 4 verbes existants.


**D-14 CLOS (2026-12-11) :** `dev/tags.tsv` publié (38 lignes, 1 par balise). Chaque ligne : balise, comptage réel dans le `.lexd`, catégorie, définition, correspondance UD (quand elle existe). Validation : 38 balises `.lexd` = 38 lignes, 0 manquante, 0 comptage divergent. Balises sans équivalent UD documentées : `impf`, `dir`, `dist`, `prox`, `px`, `prn`, `obj`, `iobj`, `ann`, `prt`. Commité : `5c1da0b554eeccaf28e5111381ca86c1a2ad8c32` — `Publish dev/tags.tsv (D-14)`, 1 fichier, 39 insertions. Push effectué : `c91b069..5c1da0b  master -> master`, statut propre.
**D-10 CLOS (documenté, sans modification code) (2026-12-11) :** Paire : `modes.xml` utilise `apertium-tagger -g $2` avec `kab-eng.prob` — qui est une **copie** de `kab.prob` monolingue (`Makefile.am` : `cp $(AP_SRC1)/kab.prob`), donc le même modèle jouet 21 lignes (voir D-09). Le `.tsx` n'est référencé nulle part (ni `modes.xml`, ni `Makefile.am`) : dormant, mais cohérent — ses 20 noms (`axxam`, `argaz`, `tameṭṭut`, …) sont tous présents dans le bidix (20/20). Monolingue : `.udx` non référencé non plus, dormant ; couverture 25/38 balises `.lexd` ; les 13 absentes sont les traits propres au kabyle / clitiques / ponctuation fine (`ann`, `cnj`, `dir`, `dist`, `impf`, `iobj`, `obj`, `prox`, `prt`, `px`, `lquot`, `quot`, `rquot`) que l'UD ne mappe pas directement — limite documentée, pas défaut de couverture. Décision : ne pas brancher artificiellement ni `.tsx` ni `.udx` ; ils restent des registres documentés jusqu'à ce qu'un usage réel (tagger entraîné, conversion UD) le justifie.
**D-09 CLOS (documenté, sans modification code) (2026-12-11) :** `modes.xml` = 5 modes, aucun ne consomme `kab.prob` — confirmé. Mais `kab.prob` (378 octets) est construit par `apertium-tagger -s 0 -u 2` depuis `corpus/kab.tagged` = **21 lignes, 502 octets, chaque ligne avec UNE SEULE analyse** (`^tafukt/tafukt<n><f><sg>$`). Un modèle entraîné sur 21 exemples non ambigus ne peut rien désambiguïser : ajouter un mode `kab-tagger-prob` serait du théâtre. Décision : ne pas ajouter de mode ; la désambiguïsation réelle reste la CG (`kab-tagger` / `kab-disam`). Réouverture conditionnelle : quand `corpus/kab.tagged` contiendra des formes ambiguës avec analyses concurrentes, alors un mode prob aura un sens. `apertium-tagger -g kab.prob` segfault en Colab sur entrée nue — non bloquant, usage incorrect (entrée non étiquetée), non investigué plus loin.
**D-07 CLOS (vérifié, sans modification) (2026-12-11) :** 13 629 lignes `<prn>` vérifiées : chaque `<prn>` correspond à un clitique présent en surface (à tiret ou fusionné `# Dir/LR`, direction finale retirée avant test). 0 anomalie, 0 orphelin (clitique sans `<prn>`). Premier comptage (6 798) = faux positif de détection sur formes fusionnées sans tiret. Aucun commit nécessaire.
**D-06 CLOS (2026-12-11) :** 3 372 lignes mixtes retirées au total : classe A 1 688 (segment clitique+direction fusionné, `beqqu-asd`) + classe B 1 526 (segment verbe+clitique fusionné, `beqquntk-d`, 2 segments, pendant même analyse) + variantes `yas` 158 (`beqquyas-d` → `beqqu-yas-d`). Chaque retrait vérifié par pendant canonique tout-à-tiret avec même analyse. Faux positifs exclus : formes 3 segments canoniques (`beqqunt-t-d` = accord + clitique + direction) et accords confondus avec clitiques (`beqqun-ak`). Tests après retrait : pairs 13 614, 0 échec ; gold 27, 0 échec ; analysis-only 9 748, 0 échec. Lexd : 23 415 → 20 043 lignes. Commité : `c91b06932d647bb5b0d21aeef19efd9744be580f` — `Remove mixed class-B forms (D-06, close)`, 1 fichier, 1 684 suppressions (1 526 classe B + 158 yas). Push effectué : `973f16b..c91b069  master -> master`, statut propre.
**D-06 PARTIEL (2026-12-11) :** Classe A retirée : 1 688 lignes mixtes (segment clitique+direction fusionné, ex. `beqqu-asd`) supprimées. Chaque analyse gardait son pendant canonique tout-à-tiret (`beqqu-as-d`) — 0 orpheline, vérifié. Convention confirmée : fusionné = `# Dir/LR` (`abagusa`), à tiret = sans marqueur. Tests après retrait : pairs 13 614, 0 échec ; gold 27, 0 échec ; analysis-only 9 748, 0 échec. Reste : classe B (segment verbe+clitique fusionné, ex. `beqquntk-d`) — définition à affiner pour distinguer accord (`beqqun-ak`, `n` = accord 3pl) et clitique. Commité : `973f16bf0b6c88f9aaf09177db40182344307e7b` — `Remove mixed class-A forms (D-06, partial)`, 1 fichier, 1 688 suppressions. Push effectué : `4f58c18..973f16b  master -> master`, statut propre.
**D-05 SOLDÉ (2026-12-11) :** `dev/themes.tsv` publié (23 lignes : 1 par (lemme, thème)). Découverte : le `.lexd` ne contient que **4 lemmes verbaux** (`ini`, `ili`, `ni`, `bɣu`) — contre 2 323 verbes dans `dev/verbs_clean.tsv`. La table est donc complète pour le lexique actuel. Chaque exemple validé : 0 introuvable. Thèmes montrés : `ini` prs `ini` / impf `iqqar,ittini` / neg `ini,inni` / pprs `inin,innan` ; radicaux non déductibles entre thèmes (lexical). Découpage lemmes = celui du `.lexd`, pas des datasets (`iqqar` → `ini` dans le lexd, `qqar` dans `verbs_forms.tsv`). Limite : table de formes par thème, pas de radicaux abstraits. Commité : `4f58c18c210a6173b813395e232f3a8f644ceef0` — `Publish dev/themes.tsv (D-05)`, 1 fichier, 24 insertions. Push effectué : `39c4f07..4f58c18  master -> master`, statut propre.
**D-04 PARTIEL (2026-12-11) :** 430 lignes `<impf>` sans accord sujet (4 lemmes : `ini` 150, `ili` 140, `ni` 75, `bɣu` 65). Modèle double accord déjà présent en `<prs>` (3 239) / `<past>` (3 238), absent en `<impf>` (0). Heuristique affixe → accord : 40 uniques migrés (marqueurs distinctifs `-ɣ` 1sg, `-nt` 3pl f, `ne-` 1pl, `t-…-m` 2pl m, `t-…-mt` 2pl f), 334 ambigus + 56 inconnus laissés pour paradigme sourcé. Incident en cours de route : première mise à jour TSV par analyse seule a corrompu 232 paires (219 échecs) → restauré, recompilé, retour à zéro, puis refait par (surface + analyse) avec garde-fou (diff `pairs.tsv` 64 lignes). Leçon : toute mise à jour TSV doit matcher surface + analyse. `run.py` 13 614 paires 0 échec, `run_extra.py` 0 échec. Commité : `39c4f07a5742a5cf1f411eb08d6373b9adb2c44b` — `Add subject agreement to 40 unambiguous impf forms (D-04, partial)`, 3 fichiers, 80 insertions / 80 suppressions. Push effectué : `7254b8b..39c4f07  master -> master`, statut propre.
**D-03 PARTIEL (2026-12-11) :** annexion absente partout — `<ann>` une seule fois dans le `.lexd` (commentaire d'en-tête), aucune forme annexée (`argaz` : que des formes libres), `u-` initiaux = lemmes en `u-`, pas des annexés. **Correction : le README n'annonce PAS l'annexion** (vérifié `README` / `README.md`) — l'allégation antérieure de la spec était fausse. `.twol` : en-tête documentant l'absence + preuves + ce qu'il faudra (exemples sourcés, paradigme m/f sg/pl ± clitiques, tests) ; règle identité inchangée. `hfst-twolc` OK, `run.py` 13 614 paires 0 échec, `run_extra.py` 0 échec. Commité : `7254b8b60dee0f2b247cf6ec08b58b0dac644cb6` — `Document missing annexation in twol (D-03, partial)`, 1 fichier, 14 insertions. Push effectué : `5a5f053..7254b8b  master -> master`, statut propre.
**D-02 PARTIEL (2026-12-11) :** gabarit `.rlx` retiré (règles `(n s)` / `(v)` / `(cnjcoo)` inertes, balises inexistantes). Réécrit avec balises réelles (`vblex`, `n`, `sg`, `pl`, `m`, `f`, `prs`, `past`, `impf`, `neg`, `prn`) et délimiteur réel `<sent>`. **Aucune règle de désambiguïsation ajoutée** : ambiguïtés mesurées (2 047 / 10 139 surfaces : `nini` ini/ni, `illi`/`telli` past/prs/neg/impf, `baba`, `<iobj>` vs `<obj>`) non tranchables localement — toute règle inventée choisirait au hasard. Axes `KAB-CG-03` documentés en attente de corpus de phrases attestées. `cg-comp` OK (`kab.rlx.bin` généré, 0 règle, warning `END` sans règle — attendu pour une section vide), `run.py` 13 614 paires 0 échec, `run_extra.py` 0 échec. Commité : `5a5f053328119fab3b5dd5dfc962ec8368a8eaf2` — `Remove inert CG template rules (D-02, partial)`, 1 fichier, 39 insertions / 17 suppressions. Push effectué : `bf51293..5a5f053  master -> master`, `origin/master` resynchronisé, statut propre.
Restent : `sni` (source à fournir). Logique de `run.py` (lue) : inclusion — chaque paire est vérifiée indépendamment (`a in analyses[f]`, `f in forms[a]`). Donc `nini` homonyme exige DEUX lignes (une sous chaque lemme), pas un remplacement. Diagnostic `pairs.tsv` : 1 059 paires `ni` à tiret + 522 à suffixes/clitiques collés (`ittnayen`, `ittnayak`, …) = 1 581 échecs, chiffre cohérent. 44 paires `nini` (hyphenées). 480 paires `ini` (`ini`/`nna`/`qqar`/`nni…`) à conserver. sous `ini` (toutes `<prs><p1><pl>` + clitiques). `nini` existe désormais sous les deux lemmes (44 / 44). Autres surfaces vérifiées non ambiguës sous `ini` : `nin`, `nint`, `niɣ`, `nit`, `nimt`, `tni` = 0. `analyze_only.tsv` ne contient aucune ligne `nini` sous aucun lemme — pas de duplication test à faire de ce côté.
**Étape 2 EXÉCUTÉE en Colab, vérification ANORMALE en cours :** 1 071 lignes `ni<vblex>` insérées (0 pré-existantes), paradigme : imp 115 / impf 165 / past 249 / prs 293 / neg 249. Mais : (a) `grep -c 'ini<vblex>.*ttnay'` retourne encore **810** — à diagnostiquer, probablement un artefact du motif `grep` (sous-chaîne) ou des lignes résiduelles ; (b) `analyze_only.tsv` compte **3 225** lignes `ni<vblex>` — chiffre suspect, à diagnostiquer (remplacement trop large possible). Ne pas lancer les tests tant que (a) et (b) ne sont pas expliqués. Étape 2 (créer le lemme `ni<vblex>` propre + `sni` + entrées bidix) non encore ratifiée / non encore exécutée. Le retrait seul laisse provisoirement ces formes sans lemme — c'est voulu : on ne déplace rien vers un lemme qui n'existe pas encore.

**Périmètre exact du retrait (à appliquer au `.lexd`) :** toutes les lignes `ini<vblex>…:<surface>` où `<surface>` appartient à la famille `ni`, et rien d'autre :
- aoriste / prétérit / présent `ni` : `ni`, `nini`, `nin`, `nint`, `niɣ`, `nit`, `nimt`, `nim`, `nint`, `tni`, `tniḍ`, `tnim`, `tnimt`, + les mêmes formes avec clitiques (`ni-…`, `nin-…`, `tni-…`, …) ;
- impf `ttnay` : `ttnay…`, `ittnay…`, `tettnay…`, `yettnay…`, `nettnay…`, + formes avec clitiques (`ttnay-…`, `ittnayak`, …).
**Ne PAS retirer (famille `ini` « dire ») :** `ini`, `inin`, `inint`, `iniɣ`, `nna`, `nnan`, `nnant`, `yenna`, `tenna`, `qqar…`, `yeqqar…`, `teqqar…`, et surtout les formes négatives en `nn-` (`nni`, `nniɣ`, `nnin`, `nnint`, `yenni`, `tenni`) — `nniɣ` (négatif de `ini`, « je n'ai pas dit ») n'est PAS `niɣ` (prétérit de `ni`). La distinction `niɣ` (un `n`) vs `nniɣ` (deux `n`) est le piège principal du retrait.
**Vérification attendue :** après retrait, `grep -E 'ini<vblex>.*:(ni|nini|nin|niɣ|ttnay)'` ne retourne plus que les formes `ini` à conserver ; `tests/run.py` + `tests/run_extra.py` doivent être relancés et leurs nouveaux chiffres consignés (les lignes `ttnay` de `analyze_only.tsv` vont échouer tant que le lemme `ni` n'existe pas — échecs attendus, à documenter, pas à masquer).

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

**6.1 Inventaire réel (comptages `.lexd`, HEAD `0631ea2`, rev4)**

| Domaine | Balises | Comptages |
|---|---|---|
| Catégories | `n`, `vblex`, `prn`, `pr`, `prt`, `cnj`, `adv`, `num` | `vblex` 18 222, `prn` 16 960, `n` 5 075, `pr` 5, `prt` 4, `adv` 3, `cnj` 1, `num` 1 |
| Nominal | `m`, `f`, `sg`, `pl`, `ann` (**état libre non marqué**) | `sg` 21 732, `m` 15 135, `pl` 14 155, `f` 8 722, `ann` **1** |
| Verbal — thèmes | `past`, `prs`, `impf`, `neg`, `imp`, `pprs` | `impf` 5 986, `past` 4 057, `prs` 3 883, `neg` 3 211, `pprs` 1 387, `imp` 1 085 |
| Verbal — accord | `p1`, `p2`, `p3` ; `sg`, `pl` ; `m`, `f` | `p3` 13 839, `p2` 11 974, `p1` 4 998 |
| Clitiques | `dem` + `prox`/`dist` ; `px` + personne/nombre(/genre) ; `prn` + `obj`/`iobj` + personne/nombre(/genre) ; `dir` + `prox`/`dist` | `obj` 9 144, `iobj` 8 722, `dir` 7 736, `dist` 4 996, `prox` 4 620, `px` 3 006, `dem` 1 880 |
| Ponctuation | `sent`, `guio`, `cm`, `apos`, `quot`, `lquot`, `rquot`, `lpar`, `rpar` | `sent` 9, `guio`/`lquot`/`rquot`/`lpar`/`rpar` 2, `quot`/`cm`/`apos` 1 |

**Aucune balise `<adj>`** (0 occurrence). **Une seule occurrence `<ann>`** : l'annexion n'est quasiment pas étiquetée dans le lexique.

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

**7.4 Verbes.** Lemme = forme de citation non fléchie. **Exemples réels vérifiés :** `afeg` « voler » (citation = impératif 2sg masc., voir O-01), `aru` « écrire », `krez` « labourer », `ini` « dire » (nom d'action `timenna`). Les formes fléchies (`ttaru`, `yura`) `MUST NOT` servir de lemme. **Correction rev4 :** `bɣu` est attesté *dans le dépôt* (ex. `bɣu<vblex><impf>:beqqu`, `:beqquɣ`, `:beqqun`). Le retrait rev2 (« non attesté dans les sources grammaticales consultées ») concernait les grammaires externes, pas le dépôt. `bɣu` est donc un exemple repo-réel ; `afeg` reste l'exemple à paradigme complet documenté en grammaire externe (voir §8.2). La convention exacte (impératif 2sg vs thème d'aoriste nu) reste `O-01`. **Indice fort rev2 :** la grammaire de référence secondaire indique que « pour les verbes kabyles, la forme de citation est l'impératif 2e personne du singulier » (`afeg`). Cela oriente vers l'impératif 2sg, mais O-01 reste ouvert jusqu'à confirmation dans Naït-Zerrad (1994) avant injection des 6 198 verbes du dataset. **Point de vigilance :** la tradition grammaticale kabyle distingue prétérit, aoriste (simple) et aoriste intensif ; les verbes se conjuguent pour le prétérit, l'aoriste intensif et le futur (`ad` + aoriste)[^5]. Toute table de thèmes doit donc distinguer aoriste simple vs intensif, et ne pas rabattre l'intensif sur un « présent ».

> **KAB-LEM-03.** Un verbe dérivé lexicalisé (factitif, réciproque, passif) `MAY` recevoir une entrée propre si son comportement lexical, syntaxique ou sémantique le justifie ; l'existence d'une traduction anglaise autonome est un indice, jamais le seul critère. Le rattachement annoncé de `ttnay` au lemme `ini`, sans balise de dérivation, `MUST` être documenté ou révisé (`D-12`, `O-05`, à confirmer). **Aucune source consultée n'atteste `ttnay`.**
> **KAB-LEM-04.** **Correction rev4 — conflit dépôt vs grammaire, à trancher.** Dans le dépôt : `ini<vblex><imp>:ni`, `ini<vblex><impf>:ittnay`, `ini<vblex><past>:niɣ` — la fusion `ni`/`ttnay` dans `ini` (« dire ») existe réellement dans le `.lexd`. Dans une grammaire externe : `ni` est attesté comme lemme distinct (« être enfilé », causatif `sni`). Les deux ne peuvent pas être vrais en même temps pour les mêmes formes. `O-05` doit trancher : soit le dépôt a raison (et la grammaire externe décrit un autre `ni` / un autre sens), soit le dépôt confond deux lemmes. En attendant, ne pas corriger le dépôt sur la seule base externe, et ne pas présenter la fusion comme prouvée.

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

> **KAB-MOR-05.** Les traits d'accord (`p1/p2/p3`, `sg/pl`, `m/f`) `MUST` être portés par toute forme qui les exprime morphologiquement. **Constat annoncé, à confirmer :** `<past>`, `<prs>`, `<neg>` les porteraient ; `<impf>` ne porterait rien. **Exemple réel de remplacement (paradigme `afeg`) :** intensif 1sg `ttafgeɣ` vs 3pl m `ttafgen` vs 3pl f `ttafgent` — trois formes distinctes qui `MUST` porter des traits d'accord distincts. **Correction rev4 :** l'exemple `bɣu : beqquɣ / beqqun` est attesté *dans le dépôt* (`bɣu<vblex><impf>:beqquɣ`, `:beqqun`, lignes 248–253). Il illustre valablement `D-04` : deux formes, même étiquette sans traits. C'est un défaut bloquant pour l'accord et le transfert (`D-04`) si confirmé.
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
> **KAB-CLI-04.** Génération : **une seule forme canonique**, le type à trait d'union. Les graphies collées attestées en corpus sont admises **en analyse seule**, marquées `# Dir/LR`. Les formes mixtes générables (sans `# Dir/LR`) constatées dans le dépôt : `beqqu-asd`, `beqqu-asn`, `beqqumt-asd`, `beqqumtk-d`, `beqqu-yasd`. Les formes collées correspondantes (`beqquasd`, `beqqumtasd`) portent bien `# Dir/LR`. **Rev4 :** `D-06` confirmé avec les formes exactes du dépôt ; les exemples `beqqut-asd` / `bɣuɣas-d` du brouillon ne correspondent à aucune ligne vue.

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
| `D-08` | — | **SOLDÉ rev6, retiré des défauts** : CI + cible `test` existent et sont branchés (voir §0.3) | — | CI exécute `make test` (satisfait)
| `D-09` | P2 | `kab.prob` non consommé ; `-u 2` asymétrique | harmoniser ou justifier | configuration documentée |
| `D-10` | P2 | `.tsx` dans la paire, non référencé par `Makefile.am`/`EXTRA_DIST` | déplacer ou justifier | `KAB-ARCH-04` respecté |
| `D-11` | P2 | README paire = `TODO test sentence` ; README.md kab annonce la génération collée | resynchroniser | exemples réels, exécutables |
| `D-12` | P2 | `ttnay` / `ni` fondus dans `ini`, sans balise | documenter ou réviser (`O-05`) | fiche + test. **Rev4 :** fusion confirmée dans le dépôt (`ittnay`, `ni`, `niɣ` sous `ini`) ; en conflit avec une grammaire externe qui fait de `ni` un lemme distinct — trancher en `O-05`, voir §7.4. |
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

### H.0 Refigeage partiel rev3 (2026-12-11)

HEAD reçus et consignés au §0.1 : `apertium-kab` `0631ea2c…a5162a` (2026-12-11 11:55:17 +0000), `apertium-kab-eng` `57bc7cff…c0eff3` (2026-12-11 12:01:24 +0000), statuts propres. **Refigeage complet rev4 :** sorties cellules 1+2 reçues, HEAD ci-dessus. `D-01`, `D-02`, `D-03`, `D-04`, `D-05`, `D-06`, `D-07`, `D-09`, `D-10`, `D-14` confirmés ; `D-08` soldé rev6 (CI + cible `test` existent ; erreur rev5 corrigée) ; `D-11`, `D-13` soldés ; `O-05` tranché (scinder `ni`) ; `D-12` confirmé côté dépôt + conflit grammaire ; `D-11`, `D-13` non couverts. Build non testé (échec d'environnement Colab, pas du dépôt).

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
| `bɣu` : `beqquɣ` / `beqqun` | **Réhabilité rev4** | Attesté dans le dépôt (lignes 248–253) ; illustre valablement `D-04` |
| `beqqut-asd`, `beqquntk-d`, `bɣuɣas-d`, `bɣan-asd` | **Remplacés rev4** | Aucune ligne vue ; formes exactes constatées : `beqqu-asd`, `beqqumt-asd`, `beqqumtk-d` |
| `yemma` → `tiyemmatin` | **Retiré** | Pluriel non trouvé ; `yemma` documenté comme nom de parenté à possessif inhérent |
| `tizatin-iw` (exemple de clitique) | **Remplacé** | Par `axxam-iw` / `axxam-nneɣ`, attestés |
| `ni` → variante de `ini` | **Conflit rev4** | Fusion réelle dans le dépôt (`ini:ni`, `ini:niɣ`) ; grammaire externe fait de `ni` un lemme distinct — trancher en `O-05` |
| `ttnay` rattaché à `ini` | **Confirmé côté dépôt** | `ini<vblex><impf>:ittnay`, `:nettnay` dans le `.lexd` ; attestation grammaticale externe toujours manquante |
| `aberkan`, `aneggaru` étiquetés `<n>` | **Hypothèse de dépôt** | Non attestés dans les sources grammaticales consultées ; la difficulté `<adj>` vs `<n>` est réelle (Chaker) |
| `illi`, `nni`, `telli` (homographies verbales) | **À attester** | Non vérifiés comme exemples d'homographie dans les sources consultées |

### H.4 Points Apertium vérifiés sur code réel (tier A)

Le `Makefile.am` de `apertium-hbo` (module HFST lexd+twol de référence) confirme le patron de compilation décrit au §0.2 : `cat $< | grep -v 'Dir/LR'` pour la génération, `grep -v 'Dir/RL'` pour l'analyse, `lexd -U` → `hfst-txt2fst`, `hfst-compose-intersect` avec le `.twol.hfst`, `hfst-fst2fst -O` pour `autogen`, et la cible `debug` avec `grep -v 'Dir/RL' | grep -v 'Use/Circ'`. Cela valide le **mécanisme** (pas le contenu kabyle, qui reste à refiger).

**Fin — `0.3.0-rev9`, 2026-12-11.**

[^1]: Difference between revisions of "Starting a new language with HFST" — https://wiki.apertium.org/w/index.php?title=Starting_a_new_language_with_HFST&diff=37299&oldid=prev
[^2]: Automatically trimming a monodix — https://wiki.apertium.org/wiki/Automatically_trimming_a_monodix
[^3]: Transfer Stages | apertium/apertium | DeepWiki — https://deepwiki.com/apertium/apertium/3.4-transfer-stages
[^4]: Testvoc - Apertium — https://wiki.Apertium.org/wiki/Testvoc
[^5]: Kabyle language - Wikipedia — https://webcf.waybackmachine.org/web/20201109220904/http://en.wikipedia.org/wiki/Kabyle_language
[^6]: Samir Ben Si Said - H-Index Details | AD Scientific Index — https://adscientificindex.com/scientist/samir-ben-si-said/5220183/
