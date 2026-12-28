# Spécification de collation kabyle, écriture latine

## Proposition v0.8

| Champ | Valeur |
| --- | --- |
| Titre | Collation kabyle, écriture latine |
| Version | 0.8 |
| Statut | Proposition normative, en discussion. Ni standard publié, ni règle adoptée par CLDR ou ICU |
| Date | 28 décembre 2026 |
| Auteur | Athmane Mokraoui |
| Langue | kabyle (`kab`), écriture latine |
| Licence proposée | CC BY 4.0 |

Cette version remplace la v0.7. Elle reprend le noyau normatif de la v0.7 et l'appareil critique de la v0.4 : méthode de vérification, journal faits / conventions, critères pour une proposition concurrente, annexes.

Les mots DOIT, NE DOIT PAS et PEUT ont le sens de la RFC 2119.

## 0. Statut normatif

**0.1.** Ce document est une proposition. Il ne décrit pas un standard déjà publié, ni une décision du CLDR, ni une règle déjà adoptée par l'ICU.

**0.2.** Il tranche un ordre, le justifie, distingue ce qui est un fait de ce qui est une convention, et se laisse tester.

**0.3.** Il ne réforme pas l'orthographe. Il ne dit pas comment écrire `r` ou `ṛ`, `ɛ` ou `e`. Il définit seulement comment trier.

**0.4.** Une liste de lettres n'est pas une spec de collation. Un inventaire ne prouve pas un ordre.

## 0bis. Méthode de vérification

Une spec solide ne dit pas « vérifié », elle dit comment, où et quand.

### 0bis.1. Vérifié directement

- **glibc, `localedata/locales/kab_DZ`, section `LC_COLLATE`.** Règles `&A<ɛ<<<Ɛ` et `&Q<ɣ<<<Ɣ` présentes, avec `&G<ğ<<<Ğ` au lieu de `ǧ`. Commentaire interne : « CLDR does not yet have collation rules for this language », et question ouverte sur les lettres suivies de `*`, c'est-à-dire les labiovélarisées.
- **CLDR.** Fichier `common/collation/kab.xml` inexistant. Fichier `common/main/kab.xml` sans élément `<collations>`. Les exemplaires énumèrent un inventaire, pas un ordre.
- **INALCO 1996, synthèse Chaker.** « Propositions pour la notation usuelle à base latine du berbère », juillet 1996. Fixe le choix du latin, l'inventaire et les valeurs des lettres, mais ne contient ni liste ordonnée ni règle de classement.

### 0bis.2. Identifié, mais non vérifié sur document primaire

- **Atelier INALCO, 5-9 octobre 1998.** *La notation usuelle : bilan et compléments aux propositions de juin 1996*. Cité pour l'ordre `ɣ` avant `q` et `ɛ` en dernier. Fascicule original à vérifier directement.
- **Dallet 1982.** *Dictionnaire kabyle-français*. Classement par racines. À vérifier sur les pages introductives.
- **Article HCA 2010 sur les paires minimales `r / ṛ`.** Le chiffre de 23 paires minimales est cité dans la littérature, mais l'auteur reste à identifier. Tant qu'il n'est pas identifié, ce chiffre NE DOIT PAS être présenté comme établi.

### 0bis.3. Règle de preuve

Toute affirmation du type « aucune source ne définit X » est limitée aux sources listées en Annexe A, avec leur niveau de vérification. Elle ne prétend pas à une exhaustivité absolue sans méthode de recherche publiée. Si une source manquante est signalée, elle est ajoutée à l'Annexe A et la spec est révisée si nécessaire.

## 1. Définitions

- **Inventaire** : ensemble des lettres, sans classement.
- **Ordre alphabétique** : classement des lettres.
- **Collation** : comparaison de deux chaînes quelconques : points de code, niveaux, casse, ponctuation, chiffres, caractères étrangers, tests.

Un inventaire ne prouve pas un ordre. Un ordre alphabétique ne suffit pas à définir une collation, mais il en est une source ; tout écart doit être justifié.

## 2. Périmètre

La spec définit le tri de chaînes kabyles en écriture latine. Elle ne définit ni recherche approximative, ni lemmatisation, ni classement par racines, ni tri en tifinagh ou en écriture arabe.

## 3. Ordre normatif

### 3.1. Alphabet : 33 lettres, au niveau primaire

> a < ɛ < b < c < č < d < ḍ < e < f < g < ǧ < h < ḥ < i < j < k < l < m < n < q < ɣ < r < ṛ < s < ṣ < t < ṭ < u < w < x < y < z < ẓ

| Rang | Lettre | Majuscule | Minuscule |
| --- | --- | --- | --- |
| 1 | a | U+0041 | U+0061 |
| 2 | ɛ | U+0190 | U+025B |
| 3 | b | U+0042 | U+0062 |
| 4 | c | U+0043 | U+0063 |
| 5 | č | U+010C | U+010D |
| 6 | d | U+0044 | U+0064 |
| 7 | ḍ | U+1E0C | U+1E0D |
| 8 | e | U+0045 | U+0065 |
| 9 | f | U+0046 | U+0066 |
| 10 | g | U+0047 | U+0067 |
| 11 | ǧ | U+01E6 | U+01E7 |
| 12 | h | U+0048 | U+0068 |
| 13 | ḥ | U+1E24 | U+1E25 |
| 14 | i | U+0049 | U+0069 |
| 15 | j | U+004A | U+006A |
| 16 | k | U+004B | U+006B |
| 17 | l | U+004C | U+006C |
| 18 | m | U+004D | U+006D |
| 19 | n | U+004E | U+006E |
| 20 | q | U+0051 | U+0071 |
| 21 | ɣ | U+0194 | U+0263 |
| 22 | r | U+0052 | U+0072 |
| 23 | ṛ | U+1E5A | U+1E5B |
| 24 | s | U+0053 | U+0073 |
| 25 | ṣ | U+1E62 | U+1E63 |
| 26 | t | U+0054 | U+0074 |
| 27 | ṭ | U+1E6C | U+1E6D |
| 28 | u | U+0055 | U+0075 |
| 29 | w | U+0057 | U+0077 |
| 30 | x | U+0058 | U+0078 |
| 31 | y | U+0059 | U+0079 |
| 32 | z | U+005A | U+007A |
| 33 | ẓ | U+1E92 | U+1E93 |

**Correction par rapport à glibc.** glibc utilise `ğ` U+011F pour la lettre après `G`. Cette spec DOIT utiliser `ǧ` U+01E7. Il s'agit d'une correction de codage, pas d'un changement d'ordre.

### 3.2. Caractères traités hors alphabet

| Caractère | Points de code | Traitement obligatoire |
| --- | --- | --- |
| `ʷ` | U+02B7 | Variante **tertiaire** de `w` |
| `O o` | U+004F, U+006F | Lettre primaire entre `n` et `p` |
| `P p` | U+0050, U+0070 | Lettre primaire entre `o` et `q` |
| `V v` | U+0056, U+0076 | Lettre primaire entre `u` et `w` |

Il n'existe qu'un seul mode : `o`, `p`, `v` sont toujours triés ainsi. Leur présence dans la règle ne les ajoute pas à l'alphabet.

Toute autre lettre, dont `ğ`, `ţ`, `ț`, `ǯ`, suit la collation racine Unicode et NE DOIT PAS être supprimée. `ğ` (U+011F) n'est pas `ǧ` (U+01E7). Les lettres grecques `ε` et `γ` ne sont pas `ɛ` et `ɣ`.

Aucune équivalence floue n'est définie : pas de `gh` / `ɣ`, pas de `dj` / `ǧ`, pas de `ch` / `c` ou `č`. Ces correspondances relèvent d'une couche de recherche floue séparée, si besoin.

## 4. Règles de comparaison

### 4.1. Niveaux

| Niveau | Ce qu'il distingue | Exemple |
| --- | --- | --- |
| Primaire | les lettres | `d` < `ḍ` |
| Secondaire | les variantes diacritiques hors alphabet | `g` < `ğ` |
| Tertiaire | la casse (minuscule d'abord) et `w` / `ʷ` | `abrid` < `Abrid` |
| Quaternaire | espaces et ponctuation | `ass-a` < `assa` |

Un niveau n'intervient que si tous les niveaux précédents sont égaux. Ainsi `ass-a` < `ass-b` : la différence de lettre décide avant le trait d'union.

La casse NE DOIT PAS être laissée « au choix de l'implémentation » entre secondaire et tertiaire. Deux chaînes qui ne diffèrent que par la casse NE DOIVENT PAS être déclarées égales au niveau final.

### 4.2. Espaces, ponctuation et symboles

Les espaces et la ponctuation (traits d'union, apostrophes, points, parenthèses, guillemets) sont ignorés aux niveaux 1 à 3 et comptent au niveau 4. Les symboles (par exemple `+` ou `$`) ne sont **pas** ignorés.

### 4.3. Chiffres

Les nombres précèdent les lettres et se comparent par valeur numérique : `2` < `9` < `10`. Cela exige `[numericOrdering on]` dans la règle ICU.

### 4.4. Normalisation

Les formes précomposées et décomposées d'un même caractère DOIVENT être équivalentes.

### 4.5. Ordre total

Si la collation déclare deux chaînes égales (par exemple `007` et `7`, ou deux formes de normalisation), l'implémentation DOIT les départager par les points de code de leur forme NFC, puis, si ces formes sont identiques, par ceux des chaînes d'origine.

### 4.6. Aucun digramme

Le tri ne contracte aucune suite de lettres. Une consonne tendue (`qq`) se trie comme deux lettres.

### 4.7. Labiovélarisées, traitement provisoire

Les formes `gʷ`, `kʷ`, `xʷ`, `qʷ` ne sont pas des lettres du noyau. Pour la collation, elles sont traitées comme une séquence : lettre de base, puis `ʷ`, variante tertiaire de `w`. Ce traitement est provisoire et révisable. La notation glibc avec `*` NE DOIT PAS être utilisée comme lettre, sauf couche de compatibilité documentée.

## 5. Implémentation de référence

### 5.1. Règle ICU

```icu
[normalization on]
[alternate shifted]
[maxVariable symbol]
[strength 4]
[numericOrdering on]
&C<č<<<Č
&D<ḍ<<<Ḍ
&G<ǧ<<<Ǧ
&H<ḥ<<<Ḥ
&A<ɛ<<<Ɛ
&N<o<<<O<p<<<P
&Q<ɣ<<<Ɣ
&R<ṛ<<<Ṛ
&S<ṣ<<<Ṣ
&T<ṭ<<<Ṭ
&U<v<<<V
&w<<<ʷ
&Z<ẓ<<<Ẓ
```

Une implémentation DOIT appliquer l'intégralité de ces lignes, options comprises. En particulier, sans `[alternate shifted]` et `[strength 4]`, le traitement de la ponctuation du §4.2 n'est pas obtenu. Sans `[numericOrdering on]`, le §4.3 n'est pas obtenu.

### 5.2. Fragment LDML

```xml
<collation type="standard">
  <cr><![CDATA[
    [normalization on]
    [alternate shifted]
    [maxVariable symbol]
    [strength 4]
    [numericOrdering on]
    &C<č<<<Č
    &D<ḍ<<<Ḍ
    &G<ǧ<<<Ǧ
    &H<ḥ<<<Ḥ
    &A<ɛ<<<Ɛ
    &N<o<<<O<p<<<P
    &Q<ɣ<<<Ɣ
    &R<ṛ<<<Ṛ
    &S<ṣ<<<Ṣ
    &T<ṭ<<<Ṭ
    &U<v<<<V
    &w<<<ʷ
    &Z<ẓ<<<Ẓ
  ]]></cr>
</collation>
```

### 5.3. Exemple Python (PyICU)

```python
import unicodedata
import icu

RULES = '''
[normalization on]
[alternate shifted]
[maxVariable symbol]
[strength 4]
[numericOrdering on]
&C<č<<<Č
&D<ḍ<<<Ḍ
&G<ǧ<<<Ǧ
&H<ḥ<<<Ḥ
&A<ɛ<<<Ɛ
&N<o<<<O<p<<<P
&Q<ɣ<<<Ɣ
&R<ṛ<<<Ṛ
&S<ṣ<<<Ṣ
&T<ṭ<<<Ṭ
&U<v<<<V
&w<<<ʷ
&Z<ẓ<<<Ẓ
'''

collator = icu.RuleBasedCollator(RULES)

def sort_key(text):
    return (collator.getSortKey(text), unicodedata.normalize("NFC", text), text)

words = sorted(["ɛeddi", "ṛwiɣ", "aqbayli", "rwiɣ", "aɣrum"], key=sort_key)
```

### 5.4. glibc

La locale `localedata/locales/kab_DZ` a la même place pour `ɛ`, `ɣ` et `ṛ`. Elle reste **non conforme** sur un point au moins : elle utilise `ğ` au lieu de `ǧ`. Correction : remplacer `ğ` U+011F par `ǧ` U+01E7, conserver les places existantes, documenter que cette spec fournit la justification manquante. Aucun changement d'ordre n'est requis dans glibc.

## 6. Conformité

Une implémentation est conforme si, et seulement si, elle produit l'ordre de **tous** les vecteurs ci-dessous et respecte les sections 3 et 4. Elle DOIT publier ses résultats sur ces vecteurs.

Les vecteurs testent le tri. Plusieurs sont des **chaînes artificielles** et aucun ne vaut attestation lexicale ou orthographique.

| ID | Ordre attendu | Objet |
| --- | --- | --- |
| T01 | `a` < `ɛ` < `b` < `c` < `č` < `d` < `ḍ` < `e` | Alphabet, partie 1 |
| T02 | `f` < `g` < `ǧ` < `h` < `ḥ` < `i` < `j` < `k` | Partie 2 |
| T03 | `k` < `l` < `m` < `n` < `q` < `ɣ` < `r` < `ṛ` < `s` | Partie 3 |
| T04 | `s` < `ṣ` < `t` < `ṭ` < `u` < `w` < `x` < `y` < `z` < `ẓ` | Partie 4 |
| T05 | `cz` < `ča` | `č` distinct de `c` |
| T06 | `dz` < `ḍa` | `ḍ` distinct de `d` |
| T07 | `gz` < `ǧa` | `ǧ` distinct de `g` |
| T08 | `hz` < `ḥa` | `ḥ` distinct de `h` |
| T09 | `sz` < `ṣa` | `ṣ` distinct de `s` |
| T10 | `tz` < `ṭa` | `ṭ` distinct de `t` |
| T11 | `zz` < `ẓa` | `ẓ` distinct de `z` |
| T12 | `az` < `ɛa` | `ɛ` distinct, après `a` |
| T13 | `anebdu` < `aqbayli` < `aɣrum` < `argaz` | `n` < `q` < `ɣ` < `r` |
| T14 | `yeqqar` < `yeɣra` | `q` < `ɣ` en position médiane |
| T15 | `aɛrab` < `abrid` < `aman` | `ɛ` < `b` < `m` en 2e position |
| T16 | `rz` < `ṛa` | `ṛ` distinct, après `r` |
| T17 | `rwel` < `ṛṛay` | `r` < `ṛ` en 1re position |
| T18 | `r` < `R` < `ṛ` < `Ṛ` | Casse de `r` et `ṛ` |
| T19 | `an` < `ao` < `ap` < `aq` < `aɣ` | Place de `o` et `p` |
| T20 | `au` < `av` < `aw` | Place de `v` |
| T21 | `w` < `ʷ` < `W` | Place de `ʷ` (tertiaire) — **PASS (ICU 74.2, voir §8)** |
| T22 | `agu` < `agʷni` < `agzul` | `ʷ` proche de `w` |
| T23 | `abrid` < `Abrid` | Minuscule d'abord |
| T24 | `ass a` < `ass-a` < `assa` < `ass-b` | Espace et trait d'union (quaternaire) — **PASS (ICU 74.2, voir §8)** |
| T25 | `a+b` < `ab` | Symbole décalé (`[maxVariable symbol]`, quaternaire) — **PASS (ICU 74.2, voir §8)** |
| T26 | `2` < `9` < `10` < `a` | Tri numérique |
| T27 | `ḍ` précomposé (U+1E0D) = `d` + U+0323 au niveau de la collation | Normalisation |

Un tri qui échoue sur T01, T12, T14 ou T15 n'est pas une variante acceptable, c'est une autre collation.

## 7. Justification des décisions

Cette section est le cœur de la solidité de la spec. Elle sépare ce que la linguistique impose de ce que la proposition choisit.

| ID | Décision | Type | Justification |
| --- | --- | --- | --- |
| D1 | `ɛ` distinct de `e` | Fait phonologique | Consonne pharyngale, radicale, distinctive. Ne peut pas fusionner avec la voyelle neutre `e`. |
| D2 | `ɛ` après `a` | Convention normative | Précédent glibc déjà déployé. Place `ɛ` comme consonne radicale forte en tête d'ordre, non comme variante de `e`. Évite une rupture rétroactive. |
| D3 | `ɣ` distinct de `g` et `q` | Fait phonologique | Fricative vélaire ou uvulaire, distinctive. |
| D4 | `ɣ` après `q` | Convention normative | Précédent glibc. Regroupement morphologique : la géminée de `ɣ` se réalise `qq` (`yeɣra / yeqqar`). |
| D5 | `č ḍ ǧ ḥ ṣ ṭ ẓ` après leur base, distinctes | Convention normative | Lettres dérivées par diacritique, classées après leur base, pour regrouper les paires. |
| D6 | `ṛ` distinct, après `r` | Convention normative, **débattue** | Locale glibc. L'emphase peut distinguer des mots, mais sa notation varie selon les auteurs. |
| D7 | `ʷ` hors alphabet, proche de `w` | Convention provisoire | Pas de consensus sur un statut de lettre à part entière. Traitement déterministe provisoire. |
| D8 | Place de `o p v` | Convention normative | Hors de l'alphabet recommandé. Place fixe pour l'interopérabilité. |
| D9 | Niveaux, ponctuation, chiffres, ordre total | Convention normative | Besoins informatiques. |

**Point essentiel : D1 et D3 sont des faits. D2 et D4 sont des choix.** Un relecteur peut contester D2 et D4 sans contester D1 et D3. La spec ne demande pas de croire que la phonétique impose à elle seule la place exacte de `ɛ` ou de `ɣ`.

**Le regroupement `Q / Ɣ` ne suffit pas à trancher.** Un regroupement peut être ordonné dans les deux sens : `Q < Ɣ` ou `Ɣ < Q`. La géminée `qq` de `yeɣra / yeqqar` rend `Q < Ɣ` plausible, elle ne le prouve pas. La spec tranche en faveur de `Q < Ɣ` pour les raisons de D4, et assume la divergence avec les ordres qui font le choix inverse.

**Écart avec les ordres publiés.** Dallet 1982, l'atelier INALCO 1998 et Naït-Zerrad 2010 placent `ɣ` avant `q` et `ɛ` en dernier. La spec s'en écarte pour trier comme la locale déjà distribuée sur ces deux lettres. Ce choix n'est pas fondé sur un argument linguistique.

**Statut de `ṛ`.** Sa notation varie : la synthèse de 1996 ne la prévoit qu'en cas d'opposition, Dallet classe `ṛ` avec `r`, et Naït-Zerrad propose de ne plus le noter. La spec en fait une lettre distincte pour suivre la locale. Elle NE DIT PAS comment écrire `r` ou `ṛ`.

**Écart avec Dallet.** Dallet classe aussi `ẓ` avec `z`. La spec garde `ẓ` distinct.

## 8. Vérification ICU 74.2 / PyICU 2.17 (T21, T24, T25)

Les trois vecteurs en suspens de la v0.8 ont été exécutés avec `icu.RuleBasedCollator` sur **ICU 74.2 / PyICU 2.17** (`[strength 4]`, soit `strength=3` dans l'API C ICU indexée à partir de 0) : **3/3 PASS**.

| Cas | Résultat | Clés de tri hexadécimales (`getSortKey`) | Mécanisme vérifié |
| --- | --- | --- | --- |
| **T21** (`w` < `ʷ` < `W`) | **PASS** | `w` : `56 01 05 01 05 01 1c 00`<br>`ʷ` : `56 01 05 01 c6 01 1c 00`<br>`W` : `56 01 05 01 e0 01 1c 00` | Différence **tertiaire** exacte : `05` (`w`) < `c6` (`ʷ`) < `e0` (`W`). |
| **T24** (`ass a` < `ass-a` < `assa` < `ass-b`) | **PASS** | `ass a` : `2a 4e 4e 2a 01 08 01 08 01 1e 04 1c 00`<br>`ass-a` : `2a 4e 4e 2a 01 08 01 08 01 1e 05 0e 1c 00`<br>`assa` : `2a 4e 4e 2a 01 08 01 08 01 1f 00`<br>`ass-b` : `2a 4e 4e 2c 01 08 01 08 01 1e 05 0e 1c 00` | Différence **quaternaire** entre espace (`1e 04 1c`), trait d'union (`1e 05 0e 1c`) et absence de caractère (`1f`) ; différence **primaire** pour `b` (`2c` > `2a`). |
| **T25** (`a+b` < `ab`) | **PASS** | `a+b` : `2a 2c 01 06 01 06 01 1c 0c 7a 1c 00`<br>`ab` : `2a 2c 01 06 01 06 01 1d 00` | Avec `[maxVariable symbol]`, `+` est décalé sous `[alternate shifted]` et séparé au niveau **quaternaire** (`1c 0c 7a 1c` < `1d`). |

### Décision explicite sur `maxVariable` (T25)

- **Défaut ICU (`maxVariable=punct`, v0.8 initiale)** : `a+b` < `ab` passe également, mais au niveau **primaire** (`a+b` : `2a 0c 7a 2c 01 07 01 07 01 1e 00` vs `ab` : `2a 2c 01 06 01 06 01 1d 00`), ce qui place `a+b` avant tout mot commençant par `a` + lettre (`aa`…`az`).
- **Choix retenu (`[maxVariable symbol]`, v0.8.1)** : `+` est traité comme caractère variable décalé au niveau **quaternaire**, afin que `a+b` reste regroupé au voisinage de `ab` conformément à l'intention normative de la v0.8.

## 9. Sources

| Source | Nature | Consultation | Limite |
| --- | --- | --- | --- |
| J.-M. Dallet, *Dictionnaire kabyle-français*, SELAF, 1982 | Ordre | Numérisation OCR | Édition papier non vérifiée |
| CRB-INALCO, atelier 5-9 octobre 1998, synthèse Naït-Zerrad | Ordre | PDF du CRB, texte extrait | Police mal décodée ; `ṣ` non visible ; `ṛ` entre parenthèses |
| K. Naït-Zerrad, actes HCA, Boumerdès 2010, publiés en 2011, p. 73 | Ordre et proposition | PDF du HCA | Proposition d'auteur, pas norme adoptée |
| S. Chaker, synthèse, propositions pour la notation usuelle, INALCO, 1996 | Notation | Texte en ligne | Aucun ordre de tri |
| glibc, `localedata/locales/kab_DZ` | Collation partielle | Fichier maître | Aucune source linguistique citée |
| Unicode CLDR | Inventaire pour `kab` | Dépôt officiel | Pas de fichier `common/collation/kab.xml` |

## 10. Maintenance, révision, critères pour une proposition concurrente

**10.1. Versionnage.** Toute modification de l'ordre primaire crée une version majeure. Toute correction de codage, de documentation ou de test crée une version mineure. Le journal des changements DOIT être publié.

**10.2. Pour être examinée, une proposition concurrente DOIT fournir :**

1. La liste complète des lettres avec points de code Unicode, majuscule et minuscule.
2. L'ordre primaire complet, pas seulement la place de `ɛ` et `ɣ`.
3. La règle ICU ou CLDR correspondante, complète, y compris pour `o`, `p`, `v` si elle les revendique.
4. Le traitement de `o`, `p`, `v`, de la casse, de la ponctuation, des chiffres et des labiovélarisées.
5. Les vecteurs de test du §6, avec résultats attendus, couvrant toutes les transitions.
6. Une implémentation ou un script de test reproductible, avec sa sortie.
7. Le journal des décisions, avec séparation faits / conventions, comme au §7.
8. La méthode de vérification des sources citées, avec niveau de vérification, comme au §0bis.

**10.3.** Une proposition qui ne fournit pas ces 8 éléments n'est pas rejetée par mépris. Elle est classée comme `liste d'alphabet`, non comme `spec de collation`, et ne peut pas être comparée ligne à ligne à la présente spec.

**10.4.** Les décisions se prennent sur tests et implémentations, pas sur l'autorité d'un auteur, ni sur la longueur d'un document.

## Annexe A. Ordres divergents attestés, informatifs

Cette annexe ne fait pas partie de la norme. Elle documente pourquoi une standardisation est nécessaire.

| Ordre | Place de `ɛ` | Place de `ɣ` | Statut réel | Vérification |
| --- | --- | --- | --- | --- |
| Proposition présente, glibc `kab_DZ` | Après `a` | Après `q` | Implémentation existante, justification fournie ici | Vérifié directement, fichier maître |
| INALCO 1996, synthèse Chaker | Aucun ordre | Aucun ordre | Convention de notation, pas de classement | Vérifié directement, PDF CRB |
| INALCO octobre 1998, bilan et compléments | En dernier | Avant `q` | Ordre issu des compléments de 1998, repris par Naït-Zerrad 2010 | Identifié, fascicule 1998 à vérifier directement |
| CLDR, exemplaires | Dans l'inventaire, après `e` | Dans l'inventaire, après `ǧ` | Inventaire, pas ordre de tri | Vérifié : pas de fichier de collation, pas de `<collations>` |
| Dallet 1982 | À vérifier | À vérifier | Classement par racines, `r/ṛ` et `z/ẓ` regroupés | Non vérifié directement sur l'édition papier |

Aucun de ces ordres, sauf glibc, ne fournit de règle ICU, de niveaux de collation, ni de vecteurs de test. C'est la lacune que la présente proposition comble.

La compatibilité avec Dallet ou avec l'ordre INALCO 1998 PEUT être assurée par une variante nommée explicitement, par exemple `kab-u-co-dallet` ou `kab-x-inalco98`, déclarée non par défaut, avec sa règle complète et ses vecteurs.

## Annexe B. Ce que cette spec ne prétend pas

- Elle ne prétend pas que Chaker ou Mammeri ont fixé un ordre de collation.
- Elle ne prétend pas que le CLDR a déjà adopté cet ordre.
- Elle ne prétend pas que la phonétique impose à elle seule la place exacte de `ɛ` et de `ɣ`.
- Elle ne prétend pas trancher les variantes dialectales ou les choix orthographiques hors collation.
- Elle ne prétend pas que la liste des sources de l'Annexe A est exhaustive.

## Historique

- **v0.8 (8 décembre 2026)** : fusion. Noyau normatif de la v0.7 (mode unique, tri numérique, symboles non ignorés, ordre total) + appareil critique de la v0.4 (§0bis, §7 faits/conventions, §10 critères, annexes). T21, T24, T25 marqués comme à vérifier par test ICU publié.
- **v0.8.1 (28 décembre 2026)** : vérification publiée sur **ICU 74.2 / PyICU 2.17** (`T21`, `T24`, `T25` = 3/3 **PASS**, clés `getSortKey` consignées au §8) et ajout explicite de `[maxVariable symbol]` pour classer `+` en différence quaternaire.
- **v0.7 (8 décembre 2026)** : `ṛ` redevient une lettre distincte après `r` ; alphabet de 33 lettres ; mode unique pour `o p v` ; tri numérique ; symboles précisés ; ordre total ; vecteurs refaits.
- **v0.6 (8 décembre 2026)** : retour à l'ordre glibc pour `ɛ` (après `a`) et `ɣ` (après `q`).
- **v0.5 (8 décembre 2026)** : `ɣ` avant `q`, `ɛ` en fin ; `ṛ` variante secondaire de `r`.
- **v0.4 (5 décembre 2026)** : ordre aligné sur glibc ; modes noyau / étendu ; §0bis ; journal faits/conventions ; critères pour proposition concurrente.
- **v0.1 à v0.3** : versions préparatoires.

---

Question ouverte aux relecteurs : un dictionnaire kabyle doit-il avoir une section `Ṛ` séparée ?
