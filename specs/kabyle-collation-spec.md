# Spécification de collation kabyle, écriture latine

## Proposition v0.4

Cette spec est une proposition normative. Elle ne décrit pas un standard déjà publié, ni une décision du CLDR, ni une règle déjà adoptée par l'ICU. Elle tranche, elle justifie ce qui est un fait et ce qui est une convention, et elle se laisse tester.

Elle remplace la v0.3. Les changements de la v0.4 sont listés en fin de document.

| Champ | Valeur |
| --- | --- |
| Titre | Collation kabyle, écriture latine |
| Version | 0.4 |
| Statut | Proposition normative, en discussion |
| Date | 5 décembre 2026 |
| Auteur | Athmane Mokraoui |
| Langue | kabyle, code `kab` |
| Territoire visé | `kab_DZ`, avec applicabilité générale à `kab` |
| Écriture | Latine uniquement |
| Licence proposée | CC BY 4.0 pour le texte, avec implémentations libres |

## 0. Statut normatif et mode d'emploi

**0.1.** Ce document est une proposition. Il ne décrit pas un standard déjà publié, ni une décision du CLDR, ni une règle déjà adoptée par l'ICU.

**0.2.** Il reprend l'ordre déjà codé dans glibc pour `kab_DZ`, c'est-à-dire `ɛ` après `A` et `ɣ` après `Q`, le justifie, le corrige sur un point de codage, aligne les règles ICU sur le traitement des signes ignorables au primaire, et le rend implémentable et testable.

**0.3.** Il ne prétend pas que la phonétique impose à elle seule la place exacte de `ɛ` et de `ɣ`. Les places de `ɛ` et de `ɣ` sont des choix normatifs assumés, voir §5. Un relecteur peut les contester sans contester le statut de `ɛ` et `ɣ` comme lettres distinctes.

**0.4.** Toute proposition concurrente qui ne fournit pas les éléments du §10 n'est pas comparable à la présente spec. Une liste de lettres n'est pas une spec de collation. Un inventaire n'est pas un ordre.

## 0bis. Méthode de vérification

Cette section distingue ce qui a été vérifié directement de ce qui reste à vérifier. Une spec solide ne dit pas « vérifié », elle dit comment, où et quand.

**0bis.1. Sources vérifiées directement le 5 décembre 2026 :**

- Fichier maître glibc `localedata/locales/kab_DZ`, section `LC_COLLATE`, consulté à son URL publique. Constat : règles `&A<ɛ<<<Ɛ` et `&Q<ɣ<<<Ɣ` présentes, avec `&G<ğ<<<Ğ` au lieu de `ǧ`. Commentaire interne : « CLDR does not yet have collation rules for this language » et question ouverte sur les lettres suivies de `*`, c'est-à-dire les labiovélarisées.
- CLDR : fichier `common/collation/kab.xml` inexistant, réponse 404. Fichier `common/main/kab.xml` sans élément `<collations>`. Les exemplaires (`exemplarCharacters`) énumèrent un inventaire, pas un ordre.
- Synthèse INALCO 1996, PDF officiel du CRB : « Propositions pour la notation usuelle à base latine du berbère », synthèse de Salem Chaker, juillet 1996. Constat : fixe le choix du latin, l'inventaire et les valeurs des lettres, mais ne contient ni liste ordonnée des lettres ni règle de classement. Sur `Ɛ`, la seule justification donnée est graphique : « La lettre grecque "epsilon" a l'avantage de rappeler le 'ayn arabe ».

**0bis.2. Sources identifiées mais non encore vérifiées sur document primaire :**

- Synthèse INALCO octobre 1998 : atelier « Aménagement linguistique de la langue berbère » (CRB-INALCO, 5–9 octobre 1998 ; synthèse Achab, Bounfour, Chaker, Naït-Zerrad, *La notation usuelle : bilan et compléments aux propositions de juin 1996*). Citée dans la littérature berbérisante (notamment Naït-Zerrad 2010) pour l'ordre `ɣ` avant `q` et `ɛ` en fin d'alphabet (sans `ṛ` à l'origine). À vérifier directement sur le fascicule original de 1998.
- Ordre du Dictionnaire Dallet 1982. Classement par racines, avec regroupement connu de `r/ṛ` et `z/ẓ` dans l'introduction. À vérifier directement sur les pages introductives (tome I, p. XXVI et XXXII ; tome II, p. XII–XIII). Ne fonde aucune règle normative dans cette spec.
- Table URNOP 2016. PDF inaccessible lors de la vérification. Confiance moyenne. Ne fonde aucune règle normative.

**0bis.3. Règle de preuve.** Toute affirmation du type « aucune source ne définit X » est limitée aux sources listées en Annexe A et en Bibliographie, avec leur niveau de vérification. Elle ne prétend pas à une exhaustivité absolue sans méthode de recherche publiée. Si une source manquante est signalée, elle est ajoutée à l'Annexe A avec son niveau de vérification, et la spec est révisée si nécessaire.

## 1. Objet, périmètre, non-objectifs

**1.1. Objet.** Définir un ordre total, déterministe et implémentable pour trier des chaînes kabyles en écriture latine, dans les dictionnaires, les moteurs de recherche, les bases de données, les tris de fichiers et les interfaces.

**1.2. Périmètre.** Écriture latine. Texte contemporain. Noyau de 33 lettres, plus extension à 36 lettres pour textes mixtes avec emprunts, voir §4. Labiovélarisées : voir §6.8, traitement provisoire comme séquences.

**1.3. Non-objectifs.** Pas de réforme orthographique. Pas de normalisation de la prononciation. Pas de collation pour le néo-tifinagh. Pas de collation pour l'écriture arabe. Pas de choix lexical, pas de lemmatisation, pas de recherche approximative, pas d'équivalences floues du type `ch` vers `c` ou `č`. Pas de décision sur la graphie des parlers autres que kabyle.

## 2. Conventions de lecture

**2.1.** Les mots `DOIT`, `NE DOIT PAS`, `DEVRAIT`, `PEUT` ont le sens de la RFC 2119. `DOIT` désigne une exigence de conformité.

**2.2.** `Niveau primaire` désigne la distinction de lettre. `Niveau secondaire` désigne une distinction qui ne change pas la lettre, utilisée ici uniquement pour les diacritiques hors alphabet en repli racine. `Niveau tertiaire` désigne la casse (et le statut exposant de `ʷ`). `Niveau quaternaire` désigne les distinctions résiduelles (espaces, traits d'union, apostrophes et signes ignorés aux niveaux 1 à 3 sous `[alternate shifted]`).

**2.3.** Les noms de lettres sont donnés en minuscules. La casse ne change jamais l'ordre primaire.

**2.4.** Dans cette spec, `inventaire` désigne l'ensemble des lettres. `Ordre` désigne leur classement pour le tri. Un inventaire ne prouve pas un ordre. Les exemplaires CLDR, les tables pédagogiques et les articles encyclopédiques fournissent des inventaires, pas des ordres de collation.

## 3. Alphabet normatif et codage

**3.1.** Chaque lettre DOIT être encodée par le point de code Unicode indiqué. Les substituts grecs ou visuellement proches NE DOIVENT PAS être utilisés.

| Rang | Majuscule | Minuscule | Point de code majuscule | Point de code minuscule |
| --- | --- | --- | --- | --- |
| 1 | A | a | U+0041 | U+0061 |
| 2 | Ɛ | ɛ | U+0190 | U+025B |
| 3 | B | b | U+0042 | U+0062 |
| 4 | C | c | U+0043 | U+0063 |
| 5 | Č | č | U+010C | U+010D |
| 6 | D | d | U+0044 | U+0064 |
| 7 | Ḍ | ḍ | U+1E0C | U+1E0D |
| 8 | E | e | U+0045 | U+0065 |
| 9 | F | f | U+0046 | U+0066 |
| 10 | G | g | U+0047 | U+0067 |
| 11 | Ǧ | ǧ | U+01E6 | U+01E7 |
| 12 | H | h | U+0048 | U+0068 |
| 13 | Ḥ | ḥ | U+1E24 | U+1E25 |
| 14 | I | i | U+0049 | U+0069 |
| 15 | J | j | U+004A | U+006A |
| 16 | K | k | U+004B | U+006B |
| 17 | L | l | U+004C | U+006C |
| 18 | M | m | U+004D | U+006D |
| 19 | N | n | U+004E | U+006E |
| 20 | Q | q | U+0051 | U+0071 |
| 21 | Ɣ | ɣ | U+0194 | U+0263 |
| 22 | R | r | U+0052 | U+0072 |
| 23 | Ṛ | ṛ | U+1E5A | U+1E5B |
| 24 | S | s | U+0053 | U+0073 |
| 25 | Ṣ | ṣ | U+1E62 | U+1E63 |
| 26 | T | t | U+0054 | U+0074 |
| 27 | Ṭ | ṭ | U+1E6C | U+1E6D |
| 28 | U | u | U+0055 | U+0075 |
| 29 | W | w | U+0057 | U+0077 |
| 30 | X | x | U+0058 | U+0078 |
| 31 | Y | y | U+0059 | U+0079 |
| 32 | Z | z | U+005A | U+007A |
| 33 | Ẓ | ẓ | U+1E92 | U+1E93 |

**3.2.** Correction par rapport à glibc. glibc utilise actuellement `ğ` U+011F pour la lettre après `G`. Cette spec DOIT utiliser `ǧ` U+01E7. Il s'agit d'une correction de codage, pas d'un changement d'ordre. Toute implémentation qui trie `ğ` U+011F comme `ǧ` est non conforme, sauf couche de compatibilité explicitement documentée.

**3.3.** Les lettres `č`, `ḍ`, `ǧ`, `ḥ`, `ṛ`, `ṣ`, `ṭ`, `ẓ`, `ɛ`, `ɣ` sont des lettres à part entière. Elles NE DOIVENT PAS être réduites à leur lettre de base au niveau primaire. `ɛ` n'est pas une variante de `e`, `ɣ` n'est pas une variante de `g` ou de `q`, `ṛ` n'est pas une variante de `r`.

**3.4. Note sur l'inventaire CLDR.** Les exemplaires CLDR pour `kab` énumèrent un inventaire qui inclut `p` dans les caractères standard et `o`, `v` dans les auxiliaires. Cela ne fait pas de `p` un phonème natif du noyau, et ne fixe pas l'ordre de `o`, `p`, `v`. Un inventaire pour l'affichage et la saisie n'est pas une collation. C'est pourquoi la présente spec place `O`, `P`, `V` ensemble dans le mode étendu, avec des positions fixes, voir §4.2, au lieu de reprendre tel quel le découpage standard / auxiliaire du CLDR.

## 4. Ordre normatif

**4.1. Noyau, 33 lettres, ordre primaire.**

> A < Ɛ < B < C < Č < D < Ḍ < E < F < G < Ǧ < H < Ḥ < I < J < K < L < M < N < Q < Ɣ < R < Ṛ < S < Ṣ < T < Ṭ < U < W < X < Y < Z < Ẓ

**4.2. Extension, 36 lettres, pour textes mixtes.** Les lettres `O`, `P`, `V` ne sont pas des phonèmes natifs du kabyle. Elles apparaissent dans des emprunts et des noms propres. Dans le mode étendu, elles ont une place fixe :

> A < Ɛ < B < C < Č < D < Ḍ < E < F < G < Ǧ < H < Ḥ < I < J < K < L < M < N < O < P < Q < Ɣ < R < Ṛ < S < Ṣ < T < Ṭ < U < V < W < X < Y < Z < Ẓ

**4.3.** Une implémentation DOIT déclarer si elle applique le mode noyau ou le mode étendu. En mode noyau, `O`, `P`, `V` DOIVENT être traités comme caractères étrangers, triés selon la collation racine, et ce comportement DOIT être documenté. Une implémentation NE DOIT PAS mélanger silencieusement les deux modes.

**4.4.** Aucune autre lettre latine ne fait partie de l'ordre normatif. Les lettres accentuées ou diacritées hors alphabet — notamment les graphies de corpus anciens ou spécialisés telles que `ţ` (U+0163) / `ț` (U+021B), `ǯ` (U+01EF), les consonnes spirantes soulignées de Dallet (`b̠`, `d̠`, `g̠`, `k̠`, `t̠`) ainsi que `é` ou `à` — relèvent de la collation racine et NE DOIVENT PAS être inventées comme lettres kabyles du noyau.

## 5. Journal des décisions : faits contre conventions

Cette section est le cœur de la solidité de la spec. Elle sépare ce que la linguistique impose de ce que la proposition choisit.

| ID | Décision | Type | Justification | Options rejetées |
| --- | --- | --- | --- | --- |
| D1 | `ɛ` distinct de `e` | Fait phonologique | Consonne pharyngale, radicale, distinctive. Ne peut pas fusionner avec la voyelle neutre `e`. | Fusion `ɛ = e` |
| D2 | `ɛ` après `A` | Convention normative | Précédent glibc `kab_DZ` déjà déployé dans les systèmes GNU/Linux. Place `ɛ` comme consonne radicale forte en tête d'ordre, non comme variante de `e`, et évite une rupture rétroactive. | `ɛ` après `E`, `ɛ` en dernier |
| D3 | `ɣ` distinct de `g` et `q` | Fait phonologique | Fricative vélaire ou uvulaire, distinctive. | Fusion `ɣ = g`, fusion `ɣ = q` |
| D4 | `ɣ` après `Q` | Convention normative | Précédent glibc. Regroupement morphologique : la géminée de `ɣ` se réalise `qq` (racine `ƔR` : `yeɣra / yeqqar`). `Q` lettre de base, `Ɣ` lettre ajoutée. | `ɣ` avant `Q`, `ɣ` après `Ǧ` |
| D5 | `ǧ` après `G` | Convention normative | Lettre dérivée par diacritique, classée après sa base, comme `č` après `C`, `ḍ` après `D`. | `ǧ` loin de `G` |
| D6 | `ṛ`, `ṣ`, `ṭ`, `ẓ` après leur base | Convention normative | Emphatiques, classées après leur base non emphatique, pour regrouper les paires. | Ordre purement phonétique par point d'articulation |
| D7 | `O`, `P`, `V` hors noyau | Fait + convention | Pas de phonèmes natifs. En mode étendu, place fixe pour l'interopérabilité. | Intégration silencieuse dans le noyau |
| D8 | Labiovélarisées hors alphabet, traitées comme séquences | Convention provisoire | Pas de consensus sur un statut de lettres à part entière. Traitement déterministe alignant `ʷ` sur `w`, ce qui regroupe `agʷni` et `agwni` au niveau primaire, voir §6.8. | Création de lettres `gʷ`, `kʷ` sans décision documentée |

**5.1.** Le point essentiel : D1 et D3 sont des faits. D2 et D4 sont des choix. Un relecteur peut contester D2 et D4 sans contester D1 et D3. La spec ne demande pas de croire que la phonétique impose à elle seule la place exacte de `ɛ` ou de `ɣ`. Elle demande d'adopter une place précise, documentée, testable, pour que les outils trient pareil.

**5.2.** Le regroupement `Q / Ɣ` ne suffit pas à lui seul à trancher le sens `Q < Ɣ` contre `Ɣ < Q`. Un regroupement peut être ordonné dans les deux sens. La présente spec tranche en faveur de `Q < Ɣ` pour les raisons de D4, et assume la divergence avec les ordres qui font le choix inverse.

**5.3. Précision bibliographique (INALCO 1996 vs 1998).** La synthèse INALCO de juillet 1996 (Chaker) vérifiée directement ne contient aucun ordre de collation. En revanche, l'ordre plaçant `ɣ` avant `q` et `ɛ` en dernier est issu de l'atelier ultérieur d'octobre 1998 (*Aménagement linguistique de la langue berbère*, CRB-INALCO), repris ensuite dans des publications comme Naït-Zerrad (2010). La v0.4 distingue proprement ces deux textes. Voir §0bis et Annexe A.

## 6. Règles de collation

**6.1. Tri lettre à lettre.** Le tri est lettre à lettre, de gauche à droite. Il n'y a pas de digramme ni de trigramme contracté dans le noyau. La tension se note par redoublement et se trie comme deux lettres identiques successives. `qq` se trie comme `q` suivi de `q`, pas comme une lettre unique.

**6.2. Casse.** Au niveau primaire, `a` et `A` sont égaux. Au niveau tertiaire, la minuscule précède la majuscule. Une implémentation DOIT être déterministe : deux chaînes qui ne diffèrent que par la casse NE DOIVENT PAS être déclarées égales au niveau final. Exemple : `abrid` avant `Abrid`, `aɛrab` avant `Aɛrab`. La casse NE DOIT PAS être laissée « au choix de l'implémentation » entre secondaire et tertiaire.

**6.3. Espaces, traits d'union, apostrophes.** Ces signes sont ignorés aux niveaux 1 à 3 (`[alternate shifted]`) et pris en compte au niveau quaternaire (`[strength 4]`). Le tri est donc fondé sur les lettres, et non sur la segmentation graphique des clitiques (`ass-a`, `axxam-is`, `yenna-yas`). Exemple : `ass-a` et `assa` sont égaux aux niveaux 1 à 3, donc tous deux antérieurs à `ass-b`, et sont départagés au niveau quaternaire (`ass-a < assa` selon le comportement UCA `shifted`).

**6.4. Ponctuation et symboles.** Ponctuation, guillemets, parenthèses et symboles sont ignorés aux niveaux 1 à 3 sous `[alternate shifted]` et départagés au quaternaire, sauf si l'application documente un autre comportement. Ils NE DOIVENT PAS créer de lettre.

**6.5. Chiffres.** Les chiffres arabes `0` à `9` se trient avant les lettres, dans l'ordre numérique, sauf option de tri numérique documentée. Les chiffres en toutes lettres se trient comme des lettres.

**6.6. Caractères inconnus.** Tout caractère hors alphabet et hors ponctuation usuelle DOIT être trié selon la collation racine Unicode, et ce repli DOIT être documenté. Une implémentation NE DOIT PAS supprimer silencieusement un caractère.

**6.7. Égalité.** Deux chaînes sont égales au sens de la collation si et seulement si elles sont égales à tous les niveaux définis (jusqu'au niveau quaternaire inclus). L'égalité de collation n'implique pas l'égalité orthographique.

**6.8. Labiovélarisées, traitement provisoire.** Les formes labiovélarisées, notées `gʷ`, `kʷ`, `xʷ`, `qʷ` dans la littérature, et `g*`, `k*`, `x*` dans le commentaire glibc, ne sont pas des lettres du noyau dans cette version. Pour la collation, elles DOIVENT être traitées comme une séquence de deux unités : lettre de base, puis `ʷ` U+02B7, trié au primaire et au secondaire comme `w` (`& w <<< ʷ`), avec distinction tertiaire `w < ʷ < W`. Exemple : `agʷni` se trie après `agu` et avant `agzul`, et `agwni < agʷni` au niveau tertiaire. Ce traitement est provisoire et révisable. La notation glibc avec `*` NE DOIT PAS être utilisée comme lettre dans l'implémentation de cette spec, sauf couche de compatibilité documentée.

## 7. Normalisation et encodage

**7.1.** L'entrée DOIT être normalisée en NFC avant tri, sauf si l'implémentation documente une autre forme et prouve l'équivalence sur les vecteurs du §9.

**7.2.** Les formes décomposées, par exemple `c` + caron combinant (`U+030C`) ou `d` + point souscrit combinant (`U+0323`), DOIVENT trier de manière identique à leur forme précomposée correspondante (`č`, `ḍ`).

**7.3.** Les substituts grecs `ε`, `γ` NE DOIVENT PAS être acceptés comme `ɛ`, `ɣ`. Une couche de nettoyage PEUT les convertir, mais elle DOIT être distincte du tri et documentée comme telle.

**7.4.** Aucune équivalence floue n'est définie par cette spec. Les correspondances du type `ch` vers `c` ou `č`, `gh` vers `ɣ`, `dj` vers `ǧ` sont ambiguës et NE DOIVENT PAS être intégrées à la collation. Elles relèvent, si besoin, d'une couche de recherche floue séparée, avec ses propres règles et ses propres tests.

## 8. Implémentations de référence

### 8.1. Règle ICU, mode noyau

```icu
[normalization on]
[alternate shifted]
[strength 4]
& A < ɛ <<< Ɛ
& C < č <<< Č
& D < ḍ <<< Ḍ
& G < ǧ <<< Ǧ
& H < ḥ <<< Ḥ
& Q < ɣ <<< Ɣ
& R < ṛ <<< Ṛ
& S < ṣ <<< Ṣ
& T < ṭ <<< Ṭ
& w <<< ʷ
& Z < ẓ <<< Ẓ
```

*Note technique :* Dans CLDR/ICU, le comportement par défaut des caractères variables (traits d'union, espaces, ponctuation) est `non-ignorable` et la force par défaut est tertiaire (`3`). Les directives `[alternate shifted]` et `[strength 4]` sont donc indispensables pour satisfaire le §6.3 et le §6.4.

### 8.2. Règle ICU, mode étendu

Ajouter au §8.1 :

```icu
& N < o <<< O < p <<< P
& U < v <<< V
```

Sans ces deux lignes, le mode étendu n'est pas implémenté. Une règle qui annonce `O`, `P`, `V` sans les définir est non conforme.

**8.3.** La règle du §8.1 est une adaptation de la collation racine. Toute implémentation DOIT tester la règle complète, y compris les directives d'attributs (`[normalization on]`, `[alternate shifted]`, `[strength 4]`) et `& w <<< ʷ`.

### 8.4. Fragment CLDR, LDML

```xml
<collation>
  <cr><![CDATA[
    [normalization on]
    [alternate shifted]
    [strength 4]
    & A < ɛ <<< Ɛ
    & C < č <<< Č
    & D < ḍ <<< Ḍ
    & G < ǧ <<< Ǧ
    & H < ḥ <<< Ḥ
    & Q < ɣ <<< Ɣ
    & R < ṛ <<< Ṛ
    & S < ṣ <<< Ṣ
    & T < ṭ <<< Ṭ
    & w <<< ʷ
    & Z < ẓ <<< Ẓ
  ]]></cr>
</collation>
```

**8.5. Correction glibc.** Dans `localedata/locales/kab_DZ`, remplacer le symbole `ğ` U+011F par `ǧ` U+01E7, conserver les `reorder-after` existants pour `A / Ɛ` et `Q / Ɣ`, et documenter que la présente spec fournit la justification manquante dans le fichier actuel. Aucun changement d'ordre n'est requis dans glibc, seulement une correction de point de code et une documentation. Le commentaire sur les labiovélarisées reste ouvert : voir §6.8 pour le traitement provisoire proposé par cette spec.

## 9. Conformité et vecteurs de test

**9.1.** Une implémentation est conforme si et seulement si elle satisfait 9.2, 9.3 et 9.4.

**9.2.** Elle utilise les points de code du §3, la normalisation du §7, et l'ordre du §4.

**9.3.** Elle trie dans l'ordre indiqué toutes les chaînes du tableau ci-dessous, dans le mode qu'elle déclare.

**9.4.** Elle est déterministe : deux exécutions sur la même entrée donnent le même ordre.

### 9.5. Vecteurs discriminants

| ID | Chaîne attendue | Mode | Ce que le test prouve |
| --- | --- | --- | --- |
| T01 | `aman` < `ɛli` | Noyau + étendu | `A < Ɛ` en 1re lettre (contre `Ɛ < A`, `Ɛ` après `E` ou en dernier) |
| T02 | `aɛrab` < `abrid` | Noyau + étendu | `Ɛ < B` et `Ɛ` consonne pleine non ignorée (`arab > abrid`) |
| T03 | `abrid` < `acu` | Noyau + étendu | `B < C` |
| T04 | `acu` < `ačamar` | Noyau + étendu | `C < Č` |
| T05 | `ačamar` < `adrar` | Noyau + étendu | `Č < D` |
| T06 | `adrar` < `aḍar` | Noyau + étendu | `D < Ḍ`, `Ḍ` distinct de `D` |
| T07 | `tḍegger` < `tečča` < `tfuk` | Noyau + étendu | `Ḍ < E < F` en 2e lettre |
| T08 | `afus` < `agzul` | Noyau + étendu | `F < G` |
| T09 | `agzul` < `aǧenwi` | Noyau + étendu | `G < Ǧ`, `Ǧ` distinct de `G` |
| T10 | `aǧenwi` < `ahil` | Noyau + étendu | `Ǧ < H` |
| T11 | `ahil` < `aḥbib` | Noyau + étendu | `H < Ḥ`, `Ḥ` distinct de `H` |
| T12 | `tḥemmel` < `tili` < `tjerred` | Noyau + étendu | `Ḥ < I < J` en 2e lettre |
| T13 | `ajdid` < `akal` < `alim` < `aman` < `anebdu` < `aqbayli` | Noyau + étendu | `J < K < L < M < N < Q` en 2e lettre |
| T14 | `aqbayli` < `aɣrum` | Noyau + étendu | `Q < Ɣ` (contre `Ɣ < Q` et contre `Ɣ` après `Ǧ`) |
| T15 | `aɣrum` < `argaz` | Noyau + étendu | `Ɣ < R` (contre `Ɣ` en dernier) |
| T16 | `argaz` < `aṛumi` | Noyau + étendu | `R < Ṛ`, `Ṛ` distinct de `R` |
| T17 | `aṛumi` < `asif` | Noyau + étendu | `Ṛ < S` |
| T18 | `asif` < `aṣemmiḍ` | Noyau + étendu | `S < Ṣ`, `Ṣ` distinct de `S` |
| T19 | `aṣemmiḍ` < `atrar` | Noyau + étendu | `Ṣ < T` |
| T20 | `atrar` < `aṭas` | Noyau + étendu | `T < Ṭ`, `Ṭ` distinct de `T` |
| T21 | `taṭṭucin` < `tudert` < `twizi` | Noyau + étendu | `Ṭ < U < W` en 2e lettre |
| T22 | `awal` < `axxam` < `ayefki` < `azrem` < `aẓru` | Noyau + étendu | `W < X < Y < Z < Ẓ` en 2e lettre |
| T23 | `abrid` < `Abrid` | Noyau + étendu | Casse au tertiaire, minuscule avant majuscule |
| T24 | `yeqqar` < `yeɣra` | Noyau + étendu | `Q < Ɣ` en position médiane (géminée `qq` de la racine `ƔR` avant `ɣ`) |
| T25 | `ass-a` < `assa` < `ass-b` | Noyau + étendu | Trait d'union ignoré au primaire (`assa < ass-b`), départagé au quaternaire (`ass-a < assa`) |
| T26 | `agu` < `agʷni` < `agzul` | Noyau + étendu | Labiovélarisée provisoire : `gʷ` trié comme `g + w` (`u < w < z` en 3e lettre) |
| T27 | `agwni` < `agʷni` | Noyau + étendu | Distinction tertiaire entre `w` et `ʷ` (`w < ʷ`) |
| T28 | `an` < `ao` < `ap` < `aqbayli` | Étendu | Mode étendu : `N < O < P < Q` |
| T29 | `au` < `av` < `awal` | Étendu | Mode étendu : `U < V < W` |

**9.6.** Toute implémentation DOIT publier ses résultats sur ces vecteurs. Un tri qui passe T01, T02, T14, T15 et T24 passe le cœur de la proposition (`A < Ɛ < B` et `Q < Ɣ < R`). Un tri qui échoue sur l'un d'eux n'est pas une variante acceptable, c'est une autre collation.

**9.7.** Les listes triées complètes, de 200 mots et plus, avec emprunts en mode étendu, seront publiées dans le dépôt de test accompagnant la spec. La présente version fixe les vecteurs discriminants couvrant chaque transition du noyau ainsi que les niveaux tertiaire et quaternaire.

## 10. Maintenance, révision, critères pour une proposition concurrente

**10.1. Versionnage.** Toute modification de l'ordre primaire crée une version majeure. Toute correction de codage, de documentation ou de test crée une version mineure. Le journal des changements DOIT être publié.

**10.2. Pour être examinée, une proposition concurrente DOIT fournir :**

1. La liste complète des lettres avec points de code Unicode, majuscule et minuscule.
2. L'ordre primaire complet, pas seulement la place de `Ɛ` et `Ɣ`.
3. La règle ICU ou CLDR correspondante, complète, y compris pour `O`, `P`, `V` si elle les revendique.
4. Le traitement de `O`, `P`, `V`, de la casse, de la ponctuation (`alternate`), des chiffres et des labiovélarisées.
5. Les vecteurs de test du §9, avec résultats attendus, couvrant toutes les transitions en 2e lettre ou médiane.
6. Une implémentation ou un script de test reproductible.
7. Le journal des décisions, avec séparation faits / conventions, comme au §5.
8. La méthode de vérification des sources citées, avec niveau de vérification, comme au §0bis.

**10.3.** Une proposition qui ne fournit pas ces 8 éléments n'est pas rejetée par mépris. Elle est classée comme `liste d'alphabet`, non comme `spec de collation`, et ne peut pas être comparée ligne à ligne à la présente spec.

**10.4.** Le canal de discussion est public, avec dépôt, tickets et tests. Les décisions se prennent sur tests et implémentations, pas sur l'autorité d'un auteur, ni sur la longueur d'un document.

## Annexe A. Ordres divergents attestés, informatifs

Cette annexe ne fait pas partie de la norme. Elle documente pourquoi une standardisation est nécessaire. Elle distingue vérifié directement et non vérifié.

| Ordre | Place de `Ɛ` | Place de `Ɣ` | Statut réel | Vérification |
| --- | --- | --- | --- | --- |
| Proposition présente, glibc `kab_DZ` | Après `A` | Après `Q` | Implémentation existante, justification fournie ici | Vérifié directement, fichier maître |
| INALCO 1996, synthèse Chaker | Aucun ordre | Aucun ordre | Convention de notation, pas de classement | Vérifié directement, PDF CRB |
| INALCO octobre 1998, bilan et compléments | En dernier | Avant `Q` | Ordre issu des compléments de 1998 (repris par Naït-Zerrad 2010) | Identifié, fascicule 1998 à vérifier directement |
| CLDR, exemplaires | Dans l'inventaire, après `e` | Dans l'inventaire, après `ǧ` | Inventaire, pas ordre de tri | Vérifié : pas de fichier de collation, pas de `<collations>` |
| Wikipédia, caractères exemplaires | Après `E` | Après `Ǧ` | Liste de lettres, pas règle de tri | Informatif seulement |
| URNOP 2016 | 20e, après `Ḍ` | 21e, après `Ɛ` | Ordre de translittération arabe, pour orthophonistes | Non vérifié directement, confiance moyenne |
| Dallet 1982 | À vérifier | À vérifier | Classement par racines (`r/ṛ` et `z/ẓ` regroupés) | Non vérifié directement sur l'édition papier |

**A.1.** Aucun de ces ordres, sauf glibc, ne fournit de règle ICU, de niveaux de collation, ni de vecteurs de test. C'est la lacune que la présente proposition comble.

**A.2.** La compatibilité dictionnairique avec Dallet ou avec l'ordre INALCO 1998 PEUT être assurée par une variante nommée explicitement (par exemple `kab-u-co-dallet` ou `kab-x-inalco98`), déclarée non par défaut, avec sa règle complète et ses vecteurs.

## Annexe B. Ce que cette spec ne prétend pas

- Elle ne prétend pas que Chaker ou Mammeri ont fixé un ordre de collation.
- Elle ne prétend pas que le CLDR a déjà adopté cet ordre.
- Elle ne prétend pas que la phonétique impose à elle seule la place exacte de `Ɛ` et de `ɣ`.
- Elle ne prétend pas trancher les variantes dialectales ou les choix orthographiques hors collation.
- Elle ne prétend pas que la liste des sources de l'Annexe A est exhaustive. Elle est limitée aux sources vérifiées ou signalées, avec leur niveau de vérification.

## Bibliographie, sources vérifiables

Sources normatives et de référence :

- Chaker, S. Propositions pour la notation usuelle à base latine du berbère. Atelier 24-25 juin 1996, Centre de Recherche Berbère, INALCO. Synthèse, juillet 1996. PDF officiel du CRB. Vérifié directement. Ne contient aucun ordre de collation.
- CRB-INALCO (Achab, R., Bounfour, A., Chaker, S., Naït-Zerrad, K.). Atelier « Aménagement linguistique de la langue berbère », 5-9 octobre 1998 : *La notation usuelle : bilan et compléments aux propositions de juin 1996*. À vérifier directement sur le fascicule original.
- glibc. `localedata/locales/kab_DZ`. Ordre codé pour `Ɛ` après `A` et `ɣ` après `Q`, avec `ğ` U+011F à corriger en `ǧ` U+01E7. Vérifié directement, fichier maître.
- Unicode CLDR. `common/main/kab.xml` sans élément `<collations>`, `common/collation/kab.xml` inexistant, 404. Vérifié le 5 décembre 2026. Exemplaires : inventaire, pas ordre.
- Dallet, J.-M. Dictionnaire kabyle-français, parler des At Mangellat. Paris, SELAF, 1982 (et tome II Français-Kabyle, 1985). Classement par racines, à vérifier directement en introduction.
- Mammeri, M. Tajeṛṛumt n tmaziɣt, tantala taqbaylit. Paris, Maspero, 1976.
- Naït-Zerrad, K. Codification de l'orthographe kabyle et berbère en général, critique et position. Actes du colloque international, standardisation de l'écriture amazighe, HCA, Boumerdès, 2010.

Sources informatives seulement, non normatives :

- Wikipédia, Alphabet berbère latin, et Berber Latin alphabet. Énumérations d'inventaire, sans règle de tri. Ne pas citer comme autorité normative.
- Izermrane, A. Alphabet kabyle à l'usage des orthophonistes. URNOP, 2016. Ordre de translittération, non normatif pour la collation. Non vérifié directement.

## Historique des révisions

- **v0.4 (5 décembre 2026)** : correction des vecteurs incohérents de la v0.3 (`yeqqar < yeɣra` et `taṭṭucin < tudert < twizi`), extension des vecteurs discriminants à toutes les transitions du noyau (T01–T29) avec lexique kabyle authentique. Ajout explicite de `[normalization on]`, `[alternate shifted]`, `[strength 4]` et `& w <<< ʷ` dans les règles ICU/CLDR pour satisfaire §6.3, §6.4 et §6.8. Mise à jour de l'exemple §6.3 (`ass-a` / `assa`). Rétablissement de la distinction documentaire entre INALCO 1996 et l'atelier INALCO d'octobre 1998. Mention explicite des graphèmes historiques hors noyau (`ţ`, `ț`, `ǯ`, spirantes soulignées) au §4.4. Génération et validation automatisées par script Python.
- **v0.3 (5 décembre 2026)** : ajout §0bis Méthode de vérification, §3.4 sur l'inventaire CLDR, §6.8 labiovélarisées, §7.4 refus des équivalences floues, §6.2 casse déterministe, critères portés à 8 éléments.
- **v0.2 (5 décembre 2026)** : statut reformulé en proposition normative, journal des décisions faits/conventions, règle ICU complète.
- **v0.1 (22 août 2026)** : version initiale.
