# Spécification d'implémentation Apertium pour le kabyle
## `apertium-kab` et `apertium-kab-eng`

| | |
|---|---|
| **Version** | `0.3.0-rev10` (nettoyée, ratifiée) |
| **Date** | 2026-12-11 |
| **Statut** | `ratifiée` par le mainteneur — fait foi pour l'état actuel |
| **Mainteneur** | Athmane Mokraoui (`athmanemokraoui` / `boffire`) |
| **Langue** | kabyle (`kab`, taqbaylit), écriture latine |
| **Dépôts** | `github.com/athmanemokraoui/apertium-kab` · `github.com/athmanemokraoui/apertium-kab-eng` |
| **Référence monolingue** | `5c1da0b554eeccaf28e5111381ca86c1a2ad8c32` — `Publish dev/tags.tsv (D-14)`, 2026-12-11, propre, sync `origin/master` |

**Principe directeur.** Une règle grammaticale, une forme fléchie ou une variante ne doit jamais être inventée pour satisfaire une contrainte informatique. Lorsqu'un choix technique et un fait de langue entrent en conflit, le fait de langue gagne. Une affirmation sans preuve (sortie de cellule, hash de commit, comptage) n'est pas opposable.

**Vocabulaire normatif.** `MUST` / `MUST NOT` = obligation / interdiction ; `SHOULD` / `SHOULD NOT` = recommandation forte / négative ; `MAY` = permission. Exigences identifiées par `KAB-<DOMAINE>-NN`.

**Comment lire ce document.** Le corps (§0–§5) ne dit que ce qui est vrai aujourd'hui. Le journal des révisions (Annexe A) conserve l'historique : corrections d'erreurs, partiels devenus clos, faux positifs rencontrés. Ne pas lire l'annexe comme de l'état actuel.

---

## 0. État actuel

### 0.1 Couverture réelle

Comptage exact depuis le `.lexd` (HEAD ci-dessus) :

| Mesure | Chiffre |
|---|---|
| Lignes `.lexd` (paires analyse ↔ surface) | 20 043 |
| Surfaces distinctes | 14 566 |
| Lemmes totaux | 141 |
| Verbes (`<vblex>`) | 4 lemmes : `ili` (3 057 formes), `ini` (2 985), `bɣu` (2 319), `ni` (1 150) |
| Noms (`<n>`) | 96 lemmes (ex. `abrid` 81 formes ; `akli`, `akud`, `asif`, `awal`, `ayyur` 54 chacun) |
| Autres (fonctionnels, ponctuation) | 41 lemmes |
| Entrées bidix `kab-eng.dix` | ~25 `<e>` |

Lecture : le dictionnaire est **profond mais étroit** — des milliers de formes fléchies pour 141 mots. Côté verbes du kabyle réel (`dev/verbs_clean.tsv` : 2 323 verbes), couverture 4/2 323 = **0,17 %**. La couverture d'un texte réel n'a jamais été mesurée sur un corpus ; les 13 614 paires de tests ne sont pas un corpus.

### 0.2 Tests

Stables à chaque commit de la session : `pairs` 13 614, 0 échec ; `gold` 27, 0 échec ; `analysis-only` 9 748, 0 échec ; `forbidden` 11.

### 0.3 Registres publiés

- `dev/themes.tsv` (23 lignes) : 1 ligne par (lemme, thème) — `prs` / `past` / `impf` / `neg` / `pprs` / `imp`. Table de formes par thème, pas de radicaux abstraits. Découpage des lemmes = celui du `.lexd` (`iqqar` → `ini`, pas `qqar`).
- `dev/tags.tsv` (38 lignes) : 1 ligne par balise — comptage réel, catégorie, définition, correspondance UD quand elle existe. Balises sans équivalent UD documentées : `impf`, `dir`, `dist`, `prox`, `px`, `prn`, `obj`, `iobj`, `ann`, `prt`.

---

## 1. Conventions confirmées

- **Formes** : entièrement fusionnée = `# Dir/LR` (ex. `abagusa`) ; entièrement à tiret = sans marqueur (ex. `beqqu-as-d`). Les formes hybrides (une jonction collée + une à tiret, sans `# Dir/LR`) sont non canoniques et ont été retirées quand un pendant canonique avec même analyse existait (voir §2, D-06).
- **Clitiques** : chaque `<prn>` correspond à un clitique présent en surface, à tiret ou fusionné (D-07 vérifié, 13 629 lignes, 0 anomalie).
- **Thèmes verbaux** : les radicaux ne se déduisent pas entre thèmes (`ini` : `prs` `ini`, `impf` `iqqar` / `ittini`, `neg` `ini` / `inni`). Toute table de thèmes est lexicale, par lemme.
- **Annexion** : quasi absente (`<ann>` : 1 occurrence). Les `u-` initiaux dans le lexique sont des lemmes, pas des formes annexées. Voir §3, D-03.

---

## 2. Défauts clos

| ID | État | Preuve / décision |
|---|---|---|
| D-01 | Clos | `post-kab.dix` vidé du gabarit anglais `a → an` + `vocals`. |
| D-02 | Partiel | Gabarit `.rlx` retiré (règles inertes, balises inexistantes). Règles réelles : voir §3. |
| D-03 | Partiel | Annexion documentée comme absente. Implémentation : voir §3. |
| D-04 | Partiel | Accord sujet ajouté à 40 formes `<impf>` non ambiguës. Reste : 390 lignes (voir §3). |
| D-05 | Clos | `dev/themes.tsv` publié, complet pour le lexique actuel. |
| D-06 | Clos | 3 372 lignes mixtes retirées (classe A 1 688 + classe B 1 526 + variantes `yas` 158), chaque retrait vérifié par pendant canonique même analyse. Faux positifs exclus : formes 3 segments (`beqqunt-t-d`), accords confondus avec clitiques (`beqqun-ak`). |
| D-07 | Clos (vérifié) | 13 629 lignes `<prn>`, 0 anomalie, 0 orphelin. |
| D-08 | Clos | CI monolingue existe, délègue à un workflow qui exécute `make test`. |
| D-09 | Clos (documenté) | Pas de mode prob : `kab.prob` (378 o) depuis `corpus/kab.tagged` (21 lignes, 0 forme ambiguë). La désambiguïsation réelle est la CG. Réouverture si le corpus gagne des formes ambiguës. |
| D-10 | Clos (documenté) | `.tsx` dormant mais cohérent (20/20 noms dans le bidix) ; `.udx` dormant, 25/38 balises ; `.prob` paire = copie du `.prob` monolingue. Ne pas brancher artificiellement. |
| D-11 | Clos | `README` / `README.md` identiques ; contradiction README ↔ `.twol` vide signalée (voir D-03). |
| D-12 | Clos | Voir O-05. |
| D-13 | Clos (reformulé) | Règles speller présentes, intrants absents (`speller/`, `dev/editdist.py`) ; `HAVE_HFSTOSPELL` désactivé par défaut. |
| D-14 | Clos | `dev/tags.tsv` publié, 38 balises validées. |
| O-05 | Clos (deux côtés) | `ni` séparé de `ini` : paradigme propre (`ni` « être enfilé »), bidix mis à jour, tests déplacés. `sni` (« enfiler », causatif) : hors lexique, faute de source avec paradigme. |

---

## 3. Défauts ouverts — sources requises

Ces trois chantiers ne se règlent pas par du nettoyage. Ne pas inventer de règles, de paradigmes ou de formes pour les fermer.

### D-02 — Règles CG réelles
**Besoin** : corpus de phrases kabyles attestées présentant des ambiguïtés réelles à lever, avec l'analyse attendue pour chacune.
**Critère de clôture** : règles `REMOVE` / `SELECT` avec tests + / − par axe (`KAB-CG-03`), toutes adossées à des phrases du corpus.
**Interdit** : règles inventées sans phrase attestée.

### D-03 — Annexion
**Besoin** : paradigme complet sourcé — masculin / féminin, singulier / pluriel, avec et sans clitiques — avec exemples attestés.
**Critère de clôture** : implémentation (twol ou lexique) + tests, sans invention de règle phonologique.
**État** : `<ann>` quasi absent ; `.twol` vide (« No phonological rule yet »).

### D-04 — Accord sujet des 390 `<impf>` restants
**Besoin** : table de paradigme sourcée pour les 4 lemmes verbaux.
**Critère de clôture** : 390 lignes (334 ambiguës + 56 inconnues) traitées ou documentées une par une, avec source.
**Interdit** : heuristique d'affixe pour deviner l'accord.

---

## 4. Cible

Un Apertium kabyle « suffisant » (première cible, révisable) :

| Objectif | Cible | Aujourd'hui |
|---|---|---|
| Lemmes monolingues | 500 (300 noms, 100 verbes sourcés, 100 fonctionnels) | 141 |
| Phrases de test réelles | 100 phrases kabyles attestées, analysées + traduites | 0 (tests = paires isolées) |
| Entrées bidix kab → eng | 500 | ~25 |
| Corpus étiqueté `kab.tagged` | Formes ambiguës présentes (pour un vrai `kab.prob`) | 21 lignes, 0 ambiguë |
| CG (D-02) | Règles attestées + tests | Gabarit retiré |
| Annexion (D-03) | Paradigme sourcé + implémentation | Absente |

**Ordre recommandé** : (1) noms — le plus rentable, paradigmes réguliers ; (2) verbes — un par un, avec paradigme sourcé complet (thèmes + accord + clitiques) ; (3) phrases de test — dès que le lexique dépasse 300 lemmes ; (4) D-02 / D-03 / D-04 — quand les sources arrivent, pas avant.

---

## 5. Règles de travail

1. Aucune forme, règle ou variante inventée. Preuve ou note d'absence.
2. Chaque modification du `.lexd` : sauvegarde `.bak`, vérification du pendant / de l'orphelin, tests à 0 échec avant commit.
3. Chaque commit : message avec l'ID du défaut, le comptage, le résultat des tests. Push + vérification `origin/master` sync.
4. Token GitHub : jamais en clair, jamais dans une cellule — champ masqué, URL à usage unique, puis restauration de l'URL propre.
5. TSV : chaque ligne doit correspondre à surface + analyse, jamais à l'analyse seule.

---

## Annexe A — Journal des révisions

- **rev1–rev4** : brouillon refiguré sur preuves Colab ; D-01/D-02/D-03/D-04/D-06/D-07/D-09/D-10/D-14 confirmés ; D-08 partiellement corrigé.
- **rev5** : D-08 corrigé après preuve `build.yml` (affirmation rev5 sur l'absence de cible `test` reconnue fausse).
- **rev6** : D-08/D-11/D-13 soldés ; recommandation O-05.
- **rev7** : O-05 exécuté (split `ni`/`ini`), duplication `nini`, tests 0 échec.
- **rev8** : O-05 clos des deux côtés ; D-01 clos ; D-02/D-03/D-04 partiels ; D-05 clos.
- **rev9** : D-05/D-06/D-07/D-09/D-10/D-14 clos ; §0.7 couverture (14 566 surfaces, 141 lemmes, bidix ~25).
- **rev10** : version nettoyée et ratifiée. Corps réécrit à partir de l'état actuel uniquement ; historique ci-dessus conservé ; section Cible (§4) ajoutée ; erreurs antérieures (rev5 D-08, premiers greps D-06/D-07) mentionnées comme faux positifs résolus, sans reprendre leur contenu erroné dans le corps.

*Fins de session : D-06 premier grep (7 184 faux positifs, `aberkan-a` etc.) → définition par segments ; D-07 premier comptage (6 798 faux positifs, formes fusionnées) → test avec direction retirée ; D-06 classe B premier test (accords confondus avec clitiques) → définition par clitique attendu + pendant même analyse.*
