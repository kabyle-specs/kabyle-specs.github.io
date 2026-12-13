# Spécification d'implémentation — Apertium Kabyle
## `apertium-kab` et `apertium-kab-eng`

| | |
|---|---|
| **Version** | `0.3.0-rev11` |
| **Date** | 2026-12-13 |
| **Statut** | `alignée sur 2dbef22` — à ratifier par le mainteneur |
| **Mainteneur** | Athmane Mokraoui (`athmanemokraoui` / `boffire`) |
| **Langue** | Kabyle (`kab`, taqbaylit), écriture latine |
| **Dépôts** | `github.com/athmanemokraoui/apertium-kab` · `github.com/athmanemokraoui/apertium-kab-eng` · `github.com/athmanemokraoui/apertium-kab-portal` |
| **Référence monolingue** | `2dbef22` (`2dbef22511cf86368089409a78a768514b0a4b04`) |

---

## Le principe d'or (zéro invention)

> **Une règle grammaticale, une forme fléchie ou une variante ne doit jamais être inventée pour satisfaire une contrainte informatique.**
> Lorsqu'un choix technique et un fait de langue entrent en conflit, **le fait de langue gagne**. Toute affirmation doit s'appuyer sur une source linguistique ou une mesure vérifiée (comptage, test, commit).

---

## 1. Où en est le projet aujourd'hui ?

Le dictionnaire actuel est **profond mais étroit** : il gère finement la morphologie (plus de 10 000 formes fléchies), mais pour seulement **141 mots**.

| Mesure (commit `2dbef22`) | État actuel |
|---|---|
| Entrées morphologiques (`.lexd`) | 10 266 lignes (7 601 formes de surface distinctes) |
| Mots distincts (lemmes) | 141 au total |
| — Verbes (`<vblex>`) | 4 (`ili`, `ini`, `bɣu`, `ni`) |
| — Noms (`<n>`) | 97 (dont `taddart` ajouté via le portail) |
| — Mots outils et ponctuation | 40 |
| Dictionnaire bilingue (`kab-eng.dix`) | ~25 entrées (`23` lexicales + `2` ponctuations) |
| Tests automatisés (`make test`) | **0 échec** (`10 242` paires, `27` cas *gold*, `13` formes interdites, `0` *analysis-only*) |

**Ce qui fonctionne déjà :**
- L'analyse et la génération morphologiques des mots présents dans `apertium-kab.kab.lexd` passent tous les tests (`make test`).
- Le portail communautaire (`apertium-kab-portal`) permet à n'importe qui de proposer un mot avec sa traduction anglaise ; lorsqu'un mainteneur ajoute le label `approved`, une Pull Request est ouverte automatiquement sur `apertium-kab` et testée par la CI.

---

## 2. Règles linguistiques et conventions actuelles

Pour garder un lexique propre et cohérent, le projet applique ces conventions :

1. **Écriture des clitiques avec tiret uniquement** : on écrit `beqqu-as-d`, jamais les formes collées sans tiret (comme `abagusa` ou `beqquasd`), qui ont toutes été retirées du lexique et des tests (**D-15**, **D-16**).
2. **Thèmes verbaux explicites** : les radicaux verbaux ne sont pas devinés automatiquement entre les temps/aspects (par exemple `ini` donne `ini`, `iqqar` / `ittini`, `inni`). Chaque verbe dispose de sa table explicite dans `dev/themes.tsv`.
3. **Traductions en anglais sur le portail** : l'interface du portail est disponible en taqbaylit, français et anglais, mais les traductions demandées pour les nouveaux mots sont en anglais afin de pouvoir alimenter directement la paire bilingue `apertium-kab-eng`.
4. **État d'annexion absent pour l'instant** : la balise `<ann>` n'est pas encore implémentée (`0` occurrence ; les mots commençant par `u-` dans le lexique actuel sont des lemmes distincts, pas des formes annexées).

---

## 3. Comment améliorer Apertium Kabyle (par ordre de priorité)

Voici la feuille de route concrète vers une première version « suffisante » :

| Priorité | Objectif | Aujourd'hui | Cible v1 |
|---|---|---|---|
| **1. Ajouter des noms** | Enrichir le vocabulaire (paradigmes réguliers : singulier, pluriel, genre) | 97 | 300 |
| **2. Ajouter des verbes sourcés** | Intégrer les verbes un par un avec leur paradigme complet vérifié (thèmes, accords, clitiques) | 4 | 100 |
| **3. Compléter les mots outils** | Conjonctions, prépositions, pronoms, adverbes | 40 | 100 |
| **4. Enrichir le dictionnaire bilingue** | Relier chaque mot kabyle à son équivalent anglais dans `apertium-kab-eng` | ~25 | 500 |
| **5. Constituer un vrai corpus de test** | Phrases kabyles réelles, attestées, analysées et traduites (au-delà des mots isolés) | 0 phrase | 100 phrases |

### Comment contribuer selon votre profil ?
- **Vous parlez kabyle (sans connaissances techniques)** : proposez des mots (en priorité des **noms** avec leur genre et leur pluriel, et leur traduction anglaise) via le portail communautaire `apertium-kab-portal`.
- **Vous êtes linguiste ou connaissez bien la grammaire** : aidez à documenter les trois chantiers ouverts ci-dessous à partir de sources fiables et d'exemples attestés.
- **Vous êtes développeur / mainteneur** : relisez les issues du portail, placez les entrées dans le bon `LEXICON` de `apertium-kab.kab.lexd`, ajoutez la correspondance dans `apertium-kab-eng` et vérifiez que `make test` reste à `0` échec.

---

## 4. Les 3 grands chantiers ouverts (sources requises)

Ces trois points **ne peuvent pas être résolus uniquement par du code** : ils attendent des données linguistiques vérifiées.

1. **Règles de désambiguïsation contextuelle — CG (`D-02`)**
   - *Manque* : un corpus de phrases kabyles attestées contenant de vraies ambiguïtés grammaticales, avec l'analyse attendue pour chaque mot.
   - *Règle* : aucune règle `.rlx` ne doit être écrite « à l'aveugle » sans phrase attestée pour la prouver.
2. **État d'annexion (`D-03`)**
   - *Manque* : un paradigme complet et sourcé (masculin/féminin, singulier/pluriel, avec et sans clitiques) accompagné d'exemples attestés.
   - *État* : le fichier `.twol` est volontairement vide en attendant ces sources.
3. **Accords sujet manquants à l'imperfectif (`D-04`)**
   - *Manque* : une table de paradigme sourcée pour les 4 verbes actuels afin de traiter les `2 452` lignes `<impf>` qui n'ont pas encore de marque d'accord sujet avant `<prn>` (sans utiliser d'heuristique devinée).

---

## 5. Règles de contribution technique (mainteneurs)

1. **Aucune forme inventée** : en cas de doute sur une flexion, documenter l'absence plutôt que de deviner.
2. **Vérification systématique** : toute modification de `apertium-kab.kab.lexd` doit être accompagnée d'une sauvegarde `.bak` locale, d'un passage à `0` échec de `make test` (`tests/run.py` et `tests/run_extra.py`), et de la mise à jour de `dev/tags.tsv` si nécessaire.
3. **Sécurité GitHub** : ne jamais enregistrer un token GitHub en clair dans un fichier ou une URL persistante.

---

## Annexe — Historique des assainissements déjà réalisés

Pour éviter de refaire des vérifications déjà menées, voici ce qui est clos dans le dépôt (`2dbef22`) :
- **D-01** : nettoyage du gabarit anglais resté par erreur dans `post-kab.dix`.
- **D-05 / D-14** : publication des registres `dev/themes.tsv` (23 lignes) et `dev/tags.tsv` (38 balises validées, comptages régénérés sur `2dbef22`).
- **D-06 / D-15 / D-16** : suppression des formes mixtes ou fusionnées jugées fautives (`3 372` lignes mixtes + `5` formes D-15 + `9 743` formes fusionnées `# Dir/LR`), ainsi que des paires de test obsolètes correspondantes (`tests/pairs.tsv` ramené à `10 242` et `tests/analyze_only.tsv` à `0`).
- **D-08** : CI monolingue active (`make test`).
- **D-09 / D-10 / D-11 / D-13** : état du tagger probabiliste (`kab.prob`, `corpus/kab.tagged`), des fichiers dormants (`.tsx`, `.udx`) et du speller documenté sans branchement artificiel.
- **O-05** : séparation propre des verbes `ni` (« être enfilé ») et `ini` (« dire ») des deux côtés (monolingue et bilingue).
