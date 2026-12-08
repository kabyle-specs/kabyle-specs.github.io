# Propositions d'amélioration — Spécification du lexique canonique Dallet–Kabyle

**Document de travail pour la v0.3**

**Base :** Spécification v0.2.0 du 2026-09-11

**Date de rédaction :** 2026-12-08

**Statut :** Proposition — ne remplace pas la v0.2 tant qu'elle n'est pas validée

---

## 0. Principe général

La v0.2 décrit très bien **ce qui est observé** dans `dictionary.json`.
Ce qui manque pour une v0.3, ce n'est pas plus de chiffres, c'est de la **décidabilité**.

Deux implémentations conformes à la v0.2 peuvent aujourd'hui produire deux exports différents.

L'objectif de ce document est de rendre chaque règle :
- testable,
- reproductible,
- non ambiguë,
- traçable.

---

## 1. Rendre le schéma vraiment implémentable

### 1.1 Problème

La v0.2 fournit un exemple JSONL, pas un schéma formel.

Points non tranchés :
- `entry_id` est-il toujours l'UUID source ?
- Que faire en cas de doublon d'UUID ?
- Quand `lemma.value` est-il `null` ?
- Quand `lemma.value` est-il égal à `surface_original` ?
- Que faire sur les 12,5 % d'articles sans `dalletNames` ?

### 1.2 Proposition

Ajouter un JSON Schema formel avec :
- types,
- champs requis / optionnels,
- enums fermées,
- contraintes de format.

### 1.3 Règles à figer pour `lemma`

```text
Règle proposée :

lemma.value = surface_nfc par défaut
lemma.status = source-attested si lemma.value == name source
lemma.status = candidate si lemma.value est transformé par une règle
lemma.value = null uniquement si :
  - entry_type == redirect
  - ou entry_type == editorial_information sans forme lexicale
```

### 1.4 Règles à figer pour `dallet_names`

```text
Si dalletNames présent :
  form.dallet_names = copie exacte de la source

Si dalletNames absent :
  form.dallet_names = []
  provenance.dallet_names_missing = true

Interdiction :
  ne pas copier silencieusement `name` dans `dallet_names`
  pour masquer l'absence.
```

La source déclare elle-même la tâche restante :
`restore all article.dalletNames`.
L'absence doit rester visible.

---

## 2. Clarifier `entry_type` vs traits secondaires

### 2.1 Problème

La hiérarchie à un seul `entry_type` fait perdre de l'information.

Un article peut être à la fois :
- `lexical_entry`
- ET porteur de `subArticles`
- ET porteur de `compound`
- ET porteur de `info`
- ET porteur de `etymologicalReferences`

La règle actuelle force à choisir un seul type.

Or dans le corpus observé :
- `etymologicalReferences` coexiste avec `meanings` dans 3 693 / 3 698 cas
- `see + meanings` : 462 cas
- `alternativeForms + meanings` : 875 cas

### 2.2 Proposition

Conserver `entry_type` pour compatibilité v0.2, et ajouter `entry_traits`.

```json
{
  "entry_type": "lexical_entry",
  "entry_traits": [
    "has_subarticles",
    "has_etymology",
    "has_editorial_info",
    "has_compound"
  ],
  "primary_type_reason": "meanings present, rule 8"
}
```

### 2.3 Valeurs possibles de `entry_traits`

| Trait | Condition |
|---|---|
| `has_redirect` | `redirectToId` présent |
| `has_subarticles` | `subArticles` présent |
| `has_compound` | `compound` présent |
| `has_alternative_forms` | `alternativeForms` présent |
| `has_cross_reference` | `see` présent |
| `has_etymology` | `etymologicalReferences` présent |
| `has_editorial_info` | `info` ou `mark` présent |
| `has_standardized_form` | `standardizedForm` présent |

Avantage : aucune perte d'information, sans casser la hiérarchie v0.2.

---

## 3. Le point le plus bloquant : modéliser `senses`

### 3.1 Problème

La v0.2 parle de `meanings`, mais ne définit jamais la structure d'un sens.

Or c'est là que se jouent les vrais problèmes :
- un `meanings` = 1 traduction ? 1 sens ? 1 bloc ?
- comment séparer traductions, gloses, notes, exemples ?
- comment gérer les sens numérotés dans Dallet ?
- comment lier un exemple à un sens précis ?

Sans `sense_id` stable, il est impossible de faire plus tard :
- la résolution de renvoi ambigu (quel sens visé ?)
- l'alignement CoNLL-U
- la validation native sens par sens

### 3.2 Proposition : structure de sens

```json
{
  "sense_id": "2fd8de45-9234-49a8-af88-1cf3b97d1b2b#1",
  "sense_index": 1,
  "translations_fr": ["Peigner", "Se peigner"],
  "gloss_fr": null,
  "notes_fr": [],
  "examples": [
    {
      "kabyle": "...",
      "translation_fr": "...",
      "source_field": "meanings[0].examples[0]"
    }
  ],
  "validation": {
    "status": "source-attested",
    "needs_review": false
  },
  "provenance": {
    "source_field": "meanings[0]"
  }
}
```

### 3.3 Règles

```text
1. sense_id = entry_id + "#" + sense_index
   sense_index commence à 1, dans l'ordre source.

2. Ne jamais fusionner deux `meanings` source
   en un seul sens sans règle explicite et versionnée.

3. Si la segmentation en sens est incertaine :
   conserver le bloc source tel quel,
   sense_index = 1,
   validation.status = needs-native-review.

4. Un exemple appartient toujours à un sense_id,
   jamais directement à une entrée.
```

---

## 4. Spécifier les relations

### 4.1 Problème

La table des relations en section 10 liste 8 relations, mais ne précise pas :
- la cible : `entry_id`, forme textuelle, ou source externe ?
- la cardinalité : 1-1, 1-N, N-N ?
- la résolution : résolue / non résolue / ambiguë ?
- la direction et la relation inverse éventuelle ?

### 4.2 Questions à trancher

#### `alternativeForms` — 877 articles concernés

- Est-ce une relation vers une autre entrée ?
- Ou juste une forme textuelle dans la même entrée ?
- Si c'est textuel, faut-il une résolution par forme ?

#### `see` — 463 articles concernés

- Renvoi vers un ID ou vers une forme textuelle ?
- Si textuel, quelle règle de résolution ?
- Que faire en cas de plusieurs candidats ?

#### `etymologicalReferences` — 3 698 articles concernés

- Référence à quoi ?
  - arabe ?
  - berbère ?
  - autre entrée Dallet ?
  - source externe ?
- Faut-il typer la langue source ?

#### `inArticles` — 31 articles concernés

- Relation inverse de quoi exactement ?
- Faut-il la générer automatiquement ?

### 4.3 Proposition : champs obligatoires pour chaque relation

```json
{
  "relation_id": "...",
  "relation_type": "cross-reference",
  "source_entry_id": "...",
  "target_entry_id": null,
  "target_form_text": "...",
  "target_kind": "entry_id | form_text | external_source",
  "cardinality": "1-N",
  "resolution_status": "resolved | unresolved | ambiguous",
  "is_inverse_generated": false,
  "status": "source-attested",
  "provenance": {
    "source_field": "see"
  }
}
```

### 4.4 Règle

```text
Ne jamais inventer un target_entry_id
à partir d'une forme textuelle sans règle de résolution
explicite, versionnée et testée.

Si la résolution est ambiguë :
  target_entry_id = null
  resolution_status = ambiguous
  validation.status = needs-native-review
```

---

## 5. Racines : trancher le format de `root_id`

### 5.1 Problème

L'exemple v0.2 donne :

```json
{
  "root_id": "M-C-Ḍ",
  "display": "M C Ḍ"
}
```

Mais la source donne `roots[j].name`, par exemple `MCḌ`.

Questions non tranchées :
- `root_id` est-il normalisé ?
- Sans tirets ? En majuscules ? En NFC ?
- Deux racines affichées différemment mais identiques après normalisation fusionnent-elles ?
- `root_id` est-il global ou par lettre ?
- Que faire des racines avec `ʷ`, `ḱ`, `ţ` ?

### 5.2 Proposition

```text
root_id = lettre + ":" + forme_normalisée_sans_espaces
Exemple : M:MCḌ

root_display = forme source exacte
root_normalized = forme NFC + règles explicites du normalization_profile
```

### 5.3 Règles

```text
1. root_id n'est jamais une preuve morphologique.
   C'est un identifiant de famille Dallet.

2. Deux familles Dallet ne fusionnent jamais
   automatiquement sur la base d'une normalisation,
   sauf règle explicite et validée.

3. Toute fusion doit être stockée comme annotation séparée,
   jamais en écrasant root_display source.

4. root_id doit être dérivable à 100 % :
   test bloquant si un article n'a pas de root_id.
```

---

## 6. Normalisation : un `normalization_profile` versionné

### 6.1 Problème

La section 18 dit « à définir », mais c'est bloquant.

Sans profil versionné, `surface_normalized` n'est pas reproductible.
Deux personnes appliqueront deux conversions différentes pour `ţ` / `ḱ` / `ġ`.

### 6.2 Caractères critiques observés

| Caractère | Occurrences | Statut à trancher |
|---|---:|---|
| `ţ` | 1 079 | KEEP / CONVERT / UNDECIDED |
| `ʷ` | 772 | Marqueur de labio-vélarisation ? |
| `ḱ` | 681 | KEEP / CONVERT / UNDECIDED |
| `ġ` | 308 | KEEP / CONVERT / UNDECIDED |
| `ḋ` | 249 | KEEP / CONVERT / UNDECIDED |
| `ḃ` | 226 | KEEP / CONVERT / UNDECIDED |
| `ṫ` | 182 | KEEP / CONVERT / UNDECIDED |

Le `nonUnicodeCharacterSet` déclaré par la source (7 entrées) ne couvre pas tout ça.
`ţ`, le plus fréquent, n'y figure pas explicitement.

### 6.3 Proposition : objet `normalization_profile`

```json
{
  "normalization_profile": "dallet-v0.3-2026-12",
  "unicode": "NFC",
  "char_map": {
    "ţ": "UNDECIDED",
    "ʷ": "KEEP as labialization marker",
    "ḱ": "UNDECIDED",
    "ġ": "UNDECIDED",
    "ḋ": "UNDECIDED"
  },
  "rules_applied": ["strip", "nfc"],
  "rules_not_applied": ["lowercase_lemma", "remove_diacritics"],
  "goal": "fidelity-to-dallet | interoperability-contemporary-orthography"
}
```

### 6.4 Règle de fond

Il faut séparer deux objectifs différents :

```text
1. Fidélité à Dallet
   -> surface_original + surface_nfc

2. Interopérabilité avec l'orthographe contemporaine Kabyle Specs
   -> surface_normalized_contemporary (nouveau champ proposé)

Ne pas utiliser un seul `surface_normalized` ambigu
pour les deux objectifs.
```

### 6.5 Règles de conservation

```text
surface_original : intact, jamais modifié
surface_nfc : NFC seulement
  -> 0 forme non-NFC observée sur 28 309 formes
surface_normalized : uniquement règles explicitement adoptées
surface_candidate_standard : jamais `verified` sans validation
```

---

## 7. POS : règle de conflit et interdiction de trancher

### 7.1 Problème

La hiérarchie v0.2 donne une priorité, mais pas de résolution de conflit.

Cas non couverts :
- `nature = adj.` ET `conjugations` présent
- `nature = subst.` ET `pluralForms` + `feminineForms` présents
- `nature` dit `NOUN`, `annexation` suggère autre chose

### 7.2 Proposition : conserver les preuves

```json
{
  "pos": ["VERB"],
  "pos_sources": [
    {
      "source": "nature",
      "value": "vb. de qual.",
      "weight": 1
    },
    {
      "source": "conjugations",
      "value": "present",
      "weight": 2
    }
  ],
  "pos_conflict": false,
  "pos_decision_rule": "nature wins over structural when explicit-nature present"
}
```

### 7.3 Règle de conflit proposée

```text
1. Si `nature` explicite reconnue est présente :
   elle l'emporte sur les preuves structurelles,
   sauf si un annotateur humain la corrige.

2. Si plusieurs preuves structurelles coexistent
   et suggèrent des POS différentes :
   pos = liste des candidats,
   pos_conflict = true,
   validation.status = needs-native-review.

3. Si seules des preuves faibles sont présentes
   (genre + pluriel par exemple) :
   interdiction de trancher NOUN vs ADJ automatiquement.

   Mauvais :
   pos = ["NOUN"] avec confidence 0.72

   Bon :
   pos = ["NOUN", "ADJ"]
   validation.status = needs-native-review
```

### 7.4 Confiances

Les valeurs `0.98 / 0.95 / 0.90 / 0.72` de la v0.2 ne sont **pas calibrées**.

Recommandation v0.3 :
- ne pas publier ces décimales comme des probabilités
- utiliser trois niveaux ordinaux : `fort / moyen / faible`
- ou conserver les décimales uniquement en interne
- calibration empirique à faire sur les articles où plusieurs preuves coexistent

---

## 8. Qualité : passer de compteurs à tests

### 8.1 Problème

La section 15 liste 15 contrôles, mais ce sont des compteurs, pas des tests qui échouent.

### 8.2 Proposition : tests bloquants

| Test | Niveau |
|---|---|
| `entry_id` unique | Bloquant |
| `surface_original` non vide | Bloquant |
| `root_id` dérivable pour 100 % | Bloquant |
| `redirect_target_id` existe ou `missing-target` explicite | Bloquant |
| `entry_type == redirect` implique `redirectToId` présent | Bloquant |
| `entry_type == lexical_entry` implique `redirectToId` absent | Bloquant |

### 8.3 Proposition : warnings

| Test | Niveau |
|---|---|
| `senses` vide + `entry_type == lexical_entry` | Warning, compté |
| Caractère hors inventaire | Warning + liste des 20 premiers |
| `pos = VERB` sans `conjugations`, `verbalNouns`, ni `nature` | Suspect |
| Doublon de forme | À classifier, pas juste compter |

### 8.4 Doublons de formes — 1 204 observés

Ne pas se contenter du compteur. Classifier :

```text
- homonyme légitime
- variante orthographique
- variante dialectale
- doublon d'import
- renvoi vs entrée lexicale
- indéterminé -> needs-native-review
```

---

## 9. Renvois : précisions à ajouter

Rappel v0.2 :
- 1 433 redirects
- 374 missing-target = 26,1 %
- 0 cycle, 0 auto-référence
- 81 cibles à sens multiples

### 9.1 Règles à conserver

```text
- cible 1 sens -> resolved, héritage OK
- cible N sens -> resolved-ambiguous-senses, senses = [], needs-native-review
- cible absente -> missing-target, alerte en tête de rapport
- ne jamais supprimer l'entrée source
- ne jamais remplacer sa forme par celle de la cible
```

### 9.2 À ajouter

```text
1. Que faire des chaînes de renvois ?
   A -> B -> C
   Faut-il résoudre en transitif ou seulement en direct ?
   Proposition : résolution directe par défaut,
   résolution transitive en option explicite, avec profondeur max.

2. Que faire si la cible est elle-même un redirect ?
   Proposition : resolution_status = resolved-via-redirect,
   avec target_final_id distinct de target_direct_id.

3. Faut-il hériter du `root` de la cible ?
   Proposition : non par défaut.
   La racine de la source vient de sa position structurelle,
   pas de la cible.
```

---

## 10. Validation native : passer des strates à un protocole

### 10.1 Ce que la v0.2 donne déjà

Strates :
- entrées lexicales
- renvois
- familles courtes / moyennes / larges
- catégories fortes / faibles
- ambiguïtés
- variantes

### 10.2 Ce qui manque

- combien d'items par strate ? 30 ? 100 ?
- qui valide ? Locuteur At Mangellat ? Linguiste ? Les deux ?
- qu'est-ce qu'un désaccord ?
- comment le résoudre ?
- où stocker les corrections ?

### 10.3 Proposition : schéma d'annotation

```text
annotation_id
item_id (entry_id ou sense_id)
reviewer_id
reviewer_profile: native_speaker / linguist / both
decision: confirm / correct / reject / unsure
corrected_value
comment
source_consulted
review_date
```

### 10.4 Règle

```text
Sans sense_id (section 3), la validation native restera
au niveau entrée, trop grossière.

La validation doit pouvoir porter sur :
- une entrée
- un sens
- une relation
- une forme
- une catégorie grammaticale
```

---

## 11. Export et interopérabilité

### 11.1 CSV

Ajouter au CSV v0.2 :
- `entry_traits`
- `pos_conflict`
- `pos_sources_summary`
- `sense_count`
- `normalization_profile`

### 11.2 SQLite

Préciser les clés et contraintes :

```text
entries(entry_id PK, entry_type, form_original, form_nfc, lemma, root_id FK, validation_status)
senses(sense_id PK, entry_id FK, sense_index, translations_fr_json, examples_json)
forms(form_id PK, entry_id FK, surface_original, surface_nfc, form_kind)
roots(root_id PK, letter, root_display, root_normalized, family_size)
relations(relation_id PK, relation_type, source_entry_id FK, target_entry_id FK, status, resolution_status)
evidence(evidence_id PK, entry_id FK, category, status, source_field, confidence)
provenance(entry_id PK/FK, source_article_id, source_field_json, collected_at)
annotations(annotation_id PK, item_id, reviewer_id, decision, corrected_value, review_date)
```

### 11.3 Règle

```text
Aucun outil cible (UD, Hunspell, G2P, conjugaison)
ne doit devenir la seule copie de la donnée source.

Tout export est dérivé du corpus canonique.
```

---

## 12. Priorités pour la v0.3

Si un seul cycle de travail est possible, traiter dans cet ordre :

### Priorité 1 — Bloquant pour la v1.0
1. Schéma JSON formel + `sense_id`
2. `normalization_profile` versionné + table de décision pour `ţ ʷ ḱ ġ ḋ`
3. Spécification des relations `see` / `alternativeForms` / `etymologicalReferences`

### Priorité 2 — Évite la perte d'information
4. `entry_traits` en plus de `entry_type`
5. Format figé de `root_id` + règles de non-fusion

### Priorité 3 — Évite de publier des analyses fausses
6. Règle de conflit POS + interdiction de trancher NOUN / ADJ sur preuves faibles
7. Remplacement des confiances décimales non calibrées par niveaux ordinaux

### Priorité 4 — Rend le pipeline vérifiable
8. Tests bloquants / warnings au lieu de simples compteurs
9. Protocole de validation native avec schéma d'annotation

---

## 13. Critères d'acceptation proposés pour la v0.3

Une implémentation conforme à la v0.3 doit :

- [ ] valider chaque ligne contre un JSON Schema formel
- [ ] produire un `sense_id` stable pour chaque sens
- [ ] produire un `root_id` dérivable pour 100 % des articles
- [ ] conserver `entry_traits` en plus de `entry_type`
- [ ] appliquer un `normalization_profile` versionné et explicite
- [ ] ne jamais inventer un `target_entry_id` à partir d'une forme textuelle sans règle de résolution
- [ ] distinguer `resolved` / `resolved-ambiguous-senses` / `missing-target` / `resolved-via-redirect`
- [ ] ne jamais trancher NOUN vs ADJ sur preuves faibles seules
- [ ] produire un rapport d'audit avec tests bloquants / warnings, pas seulement des compteurs
- [ ] être reproductible à partir de la source brute + code versionné + `normalization_profile`

---

## 14. Questions ouvertes conservées de la v0.2

À ne pas résoudre silencieusement :

1. Distinction nom / adjectif avec seulement genre + pluriel
2. Conversion des noms verbaux vers UD
3. Formes d'annexion manquantes — source : `toDoTasks: ["create articles for annexed state"]`
4. Calibration des scores de confiance
5. Alignement transcription Dallet historique vs orthographe contemporaine
6. Licence / attribution pour redistribution
7. `dalletNames` incomplet — source : `restore all article.dalletNames`

---

*Fin du document — Proposition v0.3*
