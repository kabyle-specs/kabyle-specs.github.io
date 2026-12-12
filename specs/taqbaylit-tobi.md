# Taqbaylit-ToBI : Spécification Prosodique du Kabyle

> **Status** : `draft` · **Version** : `1.0.0-rc3` · **Updated** : `2026-12-11`
> **Basée sur** : `1.0.0-rc2-corrigee` (2026-12-11) — révision à partir de sources kabyles uniquement

> **Domaine** : Phonétique acoustique, intonation, modélisation prosodique TTS/ASR

> **Dépendances** : `orthography-spec.md` (Alphabet standard INALCO), `clitics-spec.md`

> **Portée** : kabyle (Taqbaylit) uniquement. Aucune donnée d'une autre langue ou variété berbère (tarifit, tachelhit, touareg, etc.) n'est utilisée comme preuve dans cette spec.

> **Taxonomie de conformité épistémique :**

> - `[ATTESTÉ]` : relevé dans une source kabyle dont l'existence et le contenu ont été vérifiés. La portée est celle des données étudiées (voir §0.1) ; ne pas généraliser à tous les parlers.
> - `[ADAPTÉ]` : cadre autosegmental-métrique (ToBI) transposé aux régularités du kabyle, ou règle reprise de rc2 dont la source primaire n'a pas été relue.
> - `[PROPOSITION]` : convention d'ingénierie soumise à étalonnage sur corpus (à ne pas figer sans test d'alignement).

> **Journal des corrections (rc3) :**
> - **§0, §3.2** : Chaker (1995a, 1995b) et Mettouchi (2003a) lus en texte intégral. Les règles d'accent de mot isolé (nominal : pénultième ; verbal : dernière voyelle pleine) sont `[ATTESTÉ]` mais limitées à un locuteur de Grande Kabylie (mots isolés et énoncés courts élicités). En récit spontané, l'accent tombe sur la syllabe finale de l'unité intonative, avec des proéminences locales liées à la structure informationnelle (Mettouchi 2018, JoSS). Les deux régimes sont conservés (voir Q8). Ajout des patrons de Chaker : nom thématisé, énumération, coordination et subordination.
> - **§3.2** : clivées : le relativisant est `i` (réalis) ou `ara` (irréel) dans la transcription de Mettouchi ; la clivée n'est pas limitée à `d X` ; le critère est un contraste relatif de F0, pas une hauteur absolue ; ajout du contre-cas (équative + relative, non clivée). La ligne « zone post-focale » est retirée (non décrite dans Mettouchi 2003a ni 2021 ; seule une chute marquée après le pic est attestée). Les valeurs 145/175/252/150 Hz de rc2 sont confirmées par le texte intégral de Mettouchi 2003a (fig. 1, *d aɣrum i nečča*, clivée contrastive élicitée) ; le tableau de valeurs est étendu aux autres figures de 2003a. Elles ne servent pas de seuil, la source 2021 insistant sur le contraste relatif.
> - **§1, §3.3, §4** : les tons de frontière `L-L%`, `L-H%`, `H-H%` contenaient un accent de syntagme que le §1 déclarait non défini ; remplacés par `L%` / `H%`. Les Breaks 3 et 4 sont définis par la frontière non terminale (`/`) ou terminale (`//`) de CorpAfroAs, et non par une durée de pause. Ajout du marqueur d'unité tronquée (`#`) et d'un tier Pauses.
> - **§2, §8** : exemple de négation corrigé : `Ur-ten-id-fkiɣ ara` (`ara` est un mot séparé) ; seule la graphie à trait d'union est admise dans le Tier 1 (`abagus-a`, `beqqunt-k`) ; Break 0 à chaque trait d'union.
> - **§4** : Break 2 mis en réserve (aucune source kabyle ne le définit). Règle d'annexion restreinte à `n` + complément ; attribution à Bader 1984 retirée (non vérifiée).
> - **§6** : tous les multiplicateurs de durée sont `[PROPOSITION]` ; seule l'existence de l'allongement final est attestée.
> - **§9, §10** : références corrigées ; références non retrouvées déplacées en liste « non vérifiées ».

---

## 0. Périmètre et Fondements Théoriques

Le système **Taqbaylit-ToBI** est une formalisation autosegmentale-métrique (AM) de l'intonation et du phrasé prosodique du kabyle (*Taqbaylit*), conçue pour les moteurs TTS neuronaux (FastSpeech 2, VITS, Matcha-TTS), la segmentation ASR et l'annotation de corpus oraux.

Il n'existe pas, à la connaissance des sources vérifiées, d'étude complète et précise de la prosodie du kabyle (Mettouchi 2018, JoSS). Cette spec est donc un cadre d'annotation prudent, pas une description acquise.

1. **Nature de l'accent** : l'accent kabyle est mélodique. Sur 77 mots isolés, la F₀ est le facteur discriminant dans 72 cas (environ 93,5 %) ; l'intensité ne l'est seule que dans 2 cas et la durée dans 1 (Chaker 1995a). L'unité accentuelle est le syntagme nominal ou verbal avec ses clitiques et ne porte qu'une mise en relief mélodique sensible ; l'accent n'est pas distinctif et a une fonction culminative et intégrative. Chaker (1995b) conclut qu'il n'existe probablement qu'un accent de mot en phrase, et que l'accent du mot isolé n'est que l'intonation de l'énoncé déclaratif. Ces données viennent d'un seul locuteur de Grande Kabylie ; Chaker précise que la Petite Kabylie (région de Bougie) diverge probablement. En récit spontané, Mettouchi (2018, JoSS) décrit au contraire un accent sur la syllabe finale de l'unité, avec des proéminences locales liées à la structure informationnelle.
2. **Organisation prosodique** : la parole est segmentée en **Unités Intonatives (UI)**, délimitées par une ou plusieurs de ces marques : allongement final, accélération initiale (*initial rush*), réinitialisation de hauteur (*pitch reset*), pause, voix craquée (*creaky voice*) ; indices internes : déclinaison et parallélisme tonal (isotonie). Une UI porte à sa frontière un ton de frontière, annoté non terminal (`/`), terminal (`//`) ou tronqué (`#`) (Mettouchi 2018 ; Mettouchi 2021 ; Izre'el & Mettouchi 2015).
3. **Structure informationnelle** : dans les clivées à focus étroit, le pic F₀ principal est sur le relativisant (`i` ou `ara`), et le constituant clivé est comprimé (Mettouchi 2003a, 2021). Voir §3.2.
4. **La prosodie est un moyen formel de la grammaire** : pour la clivée, la prosodie fait partie de la définition de la construction (Mettouchi 2021). La syntaxe seule ne suffit donc pas à prédire le contour (voir la directive TTS du §3.2).

### 0.1 Base empirique et limites

- Les données de Mettouchi proviennent d'un parler occidental / centre-occidental (village d'Ait Ikhlef, près de Bouzeguene), recueilli entre 2007 et 2011 (Mettouchi 2018, Rev. Estud. Ling. ; 2021).
- Le corpus de référence compte une heure de récits et de conversations (23 336 morphèmes), soit 2 671 UI non pausales et 3 974 unités avec pauses et inspirations (Mettouchi 2021).
- L'étude des pauses (JoSS 2018) porte sur 41 minutes de monologues d'une seule locutrice (deux contes et un récit personnel), plus 8 minutes de conversation.
- Les données de Chaker (1995a, 1995b) portent sur un seul locuteur de Grande Kabylie, enregistré en chambre sourde : 77 mots isolés, puis 80 énoncés courts de quatre types syntaxiques (26 présentés), de cinq syllabes au plus.
- Les données de Mettouchi (2003a) viennent d'élicitations auprès de deux locuteurs (un homme, une femme ; le texte ne dit pas lequel a produit chaque exemple) et d'enregistrements spontanés réalisés en Kabylie en juin 2002 auprès de deux femmes monolingues de 52 et 55 ans.
- Conséquence : les régularités observées sont `[ATTESTÉ]` pour ce parler, ces genres et ces locuteurs. Toute généralisation diatopique est `[PROPOSITION]` (voir §5).

---

## 1. Architecture des Tiers d'Annotation

Une annotation Taqbaylit-ToBI standard sous Praat (`.TextGrid`) ou en pipeline d'ingénierie comporte 5 pistes synchronisées :

```text
Tier 1 [Interval] : Ortho      ──> NFC-normalized transcription (repository orthography)
Tier 2 [Point]    : Tones      ──> AM tones (pitch accents, boundary tones, compression)
Tier 3 [Point]    : Breaks     ──> Prosodic break indices (0 to 4) and truncation marker (#)
Tier 4 [Interval] : Dialect    ──> Diatopic variety tag (optional metadata)
Tier 5 [Interval] : Pauses     ──> Pause types: SP, INSP, ABI, SP+ABI (optional)
```

> **Note ToBI** : le ToBI standard distingue accents de hauteur, accents de syntagme et tons de frontière. Cette spec ne définit **pas** d'accents de syntagme : aucune source kabyle vérifiée n'en établit l'existence. C'est un choix à justifier explicitement avant toute v1.0 (voir §9, question Q1). En conséquence, les tons de frontière sont notés `L%` et `H%`, sans slot d'accent de syntagme.

---

## 2. Tier 1 : Orthographe Canonique et Alignement

Le Tier 1 applique strictement la spécification orthographique du dépôt (alphabet latin INALCO, 33 caractères, géminées explicites `tt`, `kk`, `ss`, etc.).

1. **Normalisation Unicode** : chaîne strictement normalisée en **NFC**, exempte de sosies typographiques (ex. interdiction des lettres grecques ε, γ).
2. **Segmentation clitique** : les clitiques reliés par des traits d'union dans la norme orthographique constituent une unité graphique unique dans ce Tier. Exemple : `Ur-ten-id-fkiɣ ara` compte **deux** mots graphiques : `Ur-ten-id-fkiɣ` (négation + clitiques + verbe) et `ara` (marque postverbale de négation, mot séparé).
   Seule la graphie à trait d'union est valide dans le Tier 1 : `abagus-a`, `beqqunt-k`, `beqqu-as-d`. Les formes collées (`abagusa`, `beqquntk`) ne sont pas des graphies : ce sont des entrées d'analyse du lexique (marquées `# Dir/LR` dans les annexes Apertium) et doivent être rejetées ou normalisées avant toute annotation.
3. **Graphie et prosodie sont distinctes** : le Tier 1 suit l'orthographe ; la cohésion prosodique est portée par le Tier 3 (Break 0), y compris à travers un espace graphique si une source l'établit.

---

## 3. Tier 2 : Tons et Intonation

### 3.1 Unité porteuse de ton (TBU - Tone-Bearing Unit)

Le kabyle repose sur trois voyelles stables /a, i, u/ ; le schwa [ə] (noté *e*) est un élément de transition sans cible vocalique stable `[ADAPTÉ]` : Chaker (1995a) le traite comme une voyelle neutre non phonologique, exclue du calcul de l'accent.

* **Règle d'ancrage TBU** `[PROPOSITION]` : les cibles tonales (`H`, `L`) s'ancrent prioritairement sur les voyelles pleines (/a, i, u/). Aucune étude d'alignement de F₀ sur le kabyle n'a été retrouvée ; c'est une convention d'ingénierie, à tester.
* **En l'absence de voyelle pleine** `[PROPOSITION]` : l'ancrage s'effectue sur la consonne sonante noyau ([m, n, l, r]) ou s'interpole linéairement entre les voyelles pleines adjacentes.

### 3.2 Accents de hauteur (Pitch Accents)

| Événement prosodique | Description phonologique | Étiquette | Statut |
|---|---|---|---|
| **Accent de mot isolé, nom** | Pic de F₀ sur la pénultième ; 50 nominaux sur 56 (89,3 %) suivent la règle ; un suffixe de pluriel déplace l'accent d'un cran vers la fin (*'argaz* / *ir'gazen*). | `H*` | `[ATTESTÉ]` (Chaker 1995a) — un locuteur, Grande Kabylie, résultats exploratoires. |
| **Accent de mot isolé, groupe verbal** | Pic sur la dernière voyelle pleine (/a, i, u/) du syntagme, à défaut sur la dernière syllabe du noyau verbal ; le schwa non phonologique n'est pas compté. | `H*` | `[ATTESTÉ]` (Chaker 1995a) — même base. |
| **Énoncé déclaratif neutre court (verbe + nom)** | Montée jusqu'à un pic sur la pénultième du nom (état libre ou d'annexion), puis descente vers le médium bas ; un seul pic de phrase. | `H*` | `[ATTESTÉ]` (Chaker 1995b) — élicité, un locuteur ; l'auteur signale des écarts avec certains verbes à voyelle pleine (n° 7, 8, 14, 15). |
| **Nom thématisé (indicateur de thème)** | Pic déplacé sur la dernière syllabe du nom, intensité forte, puis chute nette sur la première syllabe du groupe verbal (par exemple 185 vers 155 à 160 Hz), puis remontée sur la dernière syllabe du verbe. | `H*` puis chute | `[ATTESTÉ]` (Chaker 1995b) — 3 énoncés présentés sur 10. |
| **Énumération** | Nom accentué sur la dernière syllabe, verbe sur la première. | `H*` | `[ATTESTÉ]` (Chaker 1995b) |
| **Verbes sans marque de jonction** | Subordination (complétive) : une seule courbe, niveau maximal sur le second verbe, débit plus rapide (840 contre 1120 ms dans la paire minimale). Coordination : deux pics de niveau égal, le second attiré vers la première syllabe du deuxième verbe. | `H*` | `[ATTESTÉ]` (Chaker 1995b) — 18 énoncés, une paire minimale. |
| **Accent d'unité en parole connectée** | Proéminence sur la syllabe finale de l'UI, plus proéminences locales liées à la structure informationnelle. | `H*` | `[ATTESTÉ]` (Mettouchi 2018, JoSS) — description qualitative, non quantifiée. |
| **Clivée à focus étroit** (`(d) XP i/ara ...`) | Pic F₀ principal sur le relativisant ; F₀ abaissée sur le constituant clivé, proportionnellement à la proéminence du relativisant ; un seul contour pour les deux parties. | `H*` sur le relativisant ; `CMP` sur le constituant clivé | `[ATTESTÉ]` (Mettouchi 2003a, 2021). `CMP` est une étiquette de la spec. |
| **Structure équative + relative (non clivée)** | Pic principal sur la copule et le syntagme nominal, plus haut que sur le relativisant ; souvent répartie sur deux UI, ou interprétée comme modification (restrictive). | `H*` sur `d` + SN | `[ATTESTÉ]` (Mettouchi 2021). |
| **Objet direct dans le groupe prosodique du verbe** | Contour lisse, montant puis descendant. | — | `[ATTESTÉ]` (Mettouchi 2018, Rev. Estud. Ling.) |
| **Objet direct détaché de son verbe** | F₀ et intensité élevées avant la frontière, ton de frontière montant à valeur continuative, souvent une pause ; le nom est repris ensuite. | `H*` puis `H%` | `[ATTESTÉ]` (Mettouchi 2018, Rev. Estud. Ling. ; exemples narratifs). |

#### Règles pour les clivées

- **Relativisant** : `i` (réalis, *de re*) ou `ara` (irréel, *de dicto*) dans la transcription de Mettouchi. Dans une clivée, il n'est jamais omis (contrairement à une relative ordinaire). La forme `ay` de l'orthographe courante n'a pas été retrouvée dans ces sources : alignement à faire avec `orthography-spec.md` (voir Q2).
- **Constituant clivé** : syntagme nominal avec copule `d`, mais aussi syntagme prépositionnel, quantificateur ou adverbe sans copule, et clause clivée non verbale (Mettouchi 2021).
- **Critère relatif, pas absolu** : le critère est le contraste entre le relativisant et le constituant clivé. Dans le cas le moins polémique du corpus, le pic du relativisant reste plus haut que toute syllabe du constituant précédent. Les hauteurs absolues varient beaucoup d'un exemple et d'une étude à l'autre (pics sur `i` de 178 à 358 Hz dans 2003a, de 332 à 472 Hz dans les exemples de 2021) et ne doivent pas servir de seuil.
- **Continuum** : de la focalisation étroite neutre à la focalisation contrastive, la compression du constituant clivé croît avec la proéminence du relativisant ; elle exprime le degré de contraste, il n'y a pas de rupture nette (Mettouchi 2021).
- **Une seule UI** : une clivée est normalement contenue dans une seule UI ; un seul contre-exemple a été relevé (deux UI). Être dans une seule UI ne suffit pas pour être une clivée.
- **Trois types dans les données de 2003a** : (1) ni contrastive ni restrictive, le pic est sur le constituant initial et non sur `i` ; (2) restrictive sans contraste, pic sur `i` plus bas que le pic de l'adverbe restrictif *ala* ; (3) contrastive, pic extrême sur `i`, parfois aux limites de la tessiture. L'auteure relie la hauteur du pic au degré de divergence attendu entre locuteurs (2003a) ; en 2021, elle précise que c'est une proéminence relative.
- **Statut de `i`** : support de détermination (Galand 1984), tête de la structure clivée ; le constituant clivé en est le dépendant (Mettouchi 2003a, d'après Hedberg 2000). L'hypothèse typologique de 2003a (proéminence sur la tête, langue à marquage sur la tête) n'est pas testée : ne pas l'étendre.

Valeurs de référence **non normatives**. Les demi-tons sont calculés par la spec. Les locuteurs diffèrent d'une étude à l'autre : ne pas les fusionner en un seuil.

| Exemple | Source | Valeurs F₀ (Hz) | Lecture |
|---|---|---|---|
| Clivée contrastive élicitée *d aɣrum i nečča* | Mettouchi 2003a, fig. 1 | 145 (1re voyelle), 175 (2e), 252 (`i`), 150 (dernière syllabe, aux 2/3 de la voyelle) | `i` environ +6,3 demi-tons au-dessus de la 2e voyelle ; chute d'environ 9 demi-tons ensuite |
| Contrastive *d lḥağ Rabaḥ i yuɣen sebɛa* | 2003a, fig. 4 | 223 (*d lḥağ Rabaḥ*), 339 (*i yu-*), 169 (*-ɣen sebɛa*) | `i` environ +7,3 demi-tons ; chute de 12 demi-tons |
| Contrastive *d Tahar i yuɣen sebɛa* | 2003a, fig. 5 | 247 (*d Tahar*), 358 (*i*), 337 (*yu-*), 171 (*-ɣen sebɛa*) | `i` environ +6,4 demi-tons |
| Contrastive *jeddi lḥağ Tahar tlata i yuɣ* | 2003a, fig. 6 | 183 (*tlata*), 230 (*i*), 159 (*yuɣ*) | `i` environ +4,0 demi-tons |
| Restrictive sans contraste *ala ɛmar i yesɛa* | 2003a, fig. 3 | 280 (*ala*), 190 (*ɛmar*), 221 (*i*), 183 (*yesɛa*) | `i` environ 4,1 demi-tons sous *ala*, environ +2,6 au-dessus de *ɛmar* |
| Ni contrastive ni restrictive *tlata yergazen i d yegga* | 2003a, fig. 2 | 235 (*tlata*), 192 (*yergazen*), 178 (*i*), 145 (*d yegga*) | pic sur le constituant initial ; `i` environ 4,8 demi-tons sous *tlata* |
| Clivée peu polémique *d nettat ara=am=dd ifkan* | Mettouchi 2021, ex. 12 | 238 (`ara`), 176 (constituant clivé) | environ +5,2 demi-tons |
| Non clivée (équative + relative) | 2021, ex. 13 | 216 (relativisant), 243 (copule + SN) | relativisant environ 2,0 demi-tons plus bas |
| Non clivée (équative + relative) | 2021, ex. 14 | 229 (relativisant), 247 (copule + SN) | relativisant environ 1,3 demi-ton plus bas |

> Le rapprochement entre le type 1 de 2003a et les structures équatives + relatives de 2021 est de la spec, non affirmé par l'auteure.

> **Zone post-focale** : rc2 décrivait un aplatissement mélodique après le relativisant. Mettouchi 2003a et 2021 ne le décrivent pas. Les figures de 2003a montrent une chute marquée après le pic (de 252 à 150 Hz, de 339 à 169 Hz) ; l'aplatissement de toute la proposition suivante n'est pas attesté : ne pas l'implémenter.

> **Directive d'implémentation G2P/TTS** :
> - Ne **jamais** pré-calculer un accent de mot lexical dans le dictionnaire de prononciation.
> - Deux régimes attestés, non réconciliés (voir Q8) : en énoncé court neutre élicité, le pic est sur la pénultième du nom et sur la dernière voyelle pleine du verbe (Chaker 1995a, 1995b) ; en récit spontané, la proéminence est sur la syllabe finale de l'UI (Mettouchi 2018, JoSS). Exposer un paramètre de style (par exemple `accent_regime`) plutôt que de figer l'un des deux. `[PROPOSITION]`
> - Le texte seul ne permet pas de distinguer une clivée d'une structure équative + relative (même forme morphosyntaxique, contours différents, Mettouchi 2021) : prévoir un attribut d'entrée (par exemple `focus=narrow`) ou un défaut non marqué. `[ADAPTÉ]`

### 3.3 Tons de frontière (Boundary Tones)

Les tons de frontière clôturent les Unités Intonatives, aux niveaux Break 3 (non terminal) et Break 4 (terminal).

| Type d'énoncé | Patron mélodique | Étiquette | Statut |
|---|---|---|---|
| **Frontière terminale (`//`)** | Clôture de l'UI, perçue et contrôlée acoustiquement. | `L%` | La distinction terminal / non terminal est `[ATTESTÉ]` (Mettouchi 2018, JoSS ; 2021). La valeur `L` est `[PROPOSITION]`. |
| **Frontière non terminale (`/`)** : continuation, énumération | Ton de frontière continuatif, souvent montant ; intonation de liste fréquente dans le récit personnel. | `H%` | `[ATTESTÉ]` (Mettouchi 2018, JoSS ; Rev. Estud. Ling.) — fréquence non quantifiée. |
| **Unité tronquée (`#`)** | Abandon après hésitation, faux départ ou interruption. | marqueur `#` dans le Tier 3 | `[ATTESTÉ]` (Mettouchi 2018). |
| **Interrogation totale (oui/non)** | Montée terminale. | `H%` | `[PROPOSITION]` — aucune étude kabyle retrouvée. |
| **Interrogation partielle (mots-Q)** | Structure clivée sous-jacente (*D acu...*, *Anwa...*) : vérifier si le pic porte sur le mot-Q ou sur le relativisant, selon la règle clivée du §3.2. | à déterminer | `[PROPOSITION]` |
| **Injonction / Exclamation** | Pic haut suivi d'une chute abrupte en fin de mot prédicatif. | `H+L*` puis `L%` | `[PROPOSITION]` |

Répartition observée dans les monologues d'une locutrice (JoSS 2018), pour information : frontières non terminales 60 à 74 %, terminales 22 à 38 %, tronquées 2 à 4 % selon le texte. Les contes comptent plus de frontières terminales (épisodes nettement délimités) ; le récit personnel plus de frontières non terminales (intonation de liste).

---

## 4. Tier 3 : Indices de Rupture (Break Indices)

### 4.1 Échelle des ruptures

| Break | Définition fonctionnelle | Exemples types | Statut |
|:---:|---|---|:---:|
| **0** | **Cohésion clitique absolue.** Aucune frontière prosodique possible. Pour les clitiques absolutifs : ils sont toujours cliticisés au verbe, ou à un marqueur de négation, de potentiel ou de relativisation qui le précède directement, et ne peuvent en être séparés par une frontière prosodique. | `Ur-ten-id-fkiɣ` | `[ATTESTÉ]` pour les clitiques absolutifs (Mettouchi 2018, Rev. Estud. Ling.) ; `[ADAPTÉ]` pour les autres paradigmes de clitiques et pour la préposition `n` + son complément. |
| **1** | **Frontière de mot standard.** Séparation lexicale ordinaire sans dissociation intonative. `ara` (négation postverbale) est un mot séparé, dans la même UI que le verbe. | `Ur-ten-id-fkiɣ` \| `ara` ; `argaz` \| `ameqqran` | `[ADAPTÉ]` |
| **2** | **Réservé.** Aucune source kabyle vérifiée ne définit un niveau intermédiaire entre le mot et l'UI. Ne pas l'utiliser en annotation de référence ; réservé pour une éventuelle frontière de syntagme, à tester. | — | `[PROPOSITION]` |
| **3** | **Frontière non terminale d'UI (`/`).** Continuation. Indices possibles : allongement final, accélération initiale, réinitialisation de F₀, pause, voix craquée. La pause est facultative. | `Mi d-yekcem` / `yufa-ten` | `[ATTESTÉ]` (Mettouchi 2018 ; 2021) |
| **4** | **Frontière terminale d'UI (`//`).** Clôture d'une phrase prosodique ou d'un tour. | Fin de phrase achevée | `[ATTESTÉ]` (Mettouchi 2018 ; 2021) |
| **#** | **UI tronquée.** Marqueur à part, hors échelle : abandon après faux départ, hésitation ou interruption. | — | `[ATTESTÉ]` |

> **Règle sur l'état d'annexion (*addad amaruz*)** `[ADAPTÉ]` :
> la préposition de génitif `n` est suivie d'un nom à l'état d'annexion. Un nom à l'état d'annexion suit toujours le marqueur dont il fournit la valeur et ne peut être le premier élément d'une structure (Mettouchi & Frajzyngier 2013 ; Mettouchi 2018, Rev. Estud. Ling.). Par inférence, on n'insère pas de rupture entre `n` et son complément.
> - **Interdit** : `*axxam n | wergaz` (Break 3 entre `n` et le nom).
> - **Correct** : `axxam | n wergaz` (Break 1 avant `n`) ; `n wergaz` : Break 0 entre `n` et le nom.
> - **Limite de la règle** : elle ne vaut que pour une préposition et son complément. Un nom à l'état d'annexion peut suivre une frontière d'UI quand il reprend un référent lié à un pronom du verbe (réactivation de référent) ; ce cas n'est pas interdit.

> **Règle de transcription des traits d'union** `[ADAPTÉ]` : poser un Break 0 à chaque trait d'union du Tier 1 (clitiques verbaux, directions, possessifs et déictiques nominaux : `Ur-ten-id-fkiɣ`, `beqqu-as-d`, `wergaz-nni`, `abagus-a`). Pour les possessifs et déictiques, Chaker (1995a) indique qu'ils forment une unité accentuelle avec le nom, mais précise que ce point reste à confirmer.

### 4.2 Tier 5 : Pauses (optionnel)

Types de pause relevés dans les monologues (Mettouchi 2018, JoSS) `[ATTESTÉ]` :

| Étiquette | Définition |
|---|---|
| `SP` | Pause silencieuse (ou inspiration inaudible). Annotée au-dessus de 200 ms, seuil qui exclut les occlusions de consonnes. |
| `INSP` | Inspiration réflexe, détendue, légèrement audible. |
| `ABI` | Inspiration audible contrôlée / volontaire (constriction soutenue du conduit vocal, friction). |
| `SP+ABI` | Pause complexe : pause silencieuse suivie d'une inspiration audible. Fréquente après une frontière terminale dans les contes. |

Faits mesurés (une locutrice, en récit) : durée moyenne d'une pause silencieuse d'environ 460 à 503 ms (médianes 413 à 461 ms) ; durée moyenne d'une inspiration audible d'environ 369 à 406 ms ; environ une unité pausale pour deux UI. Il n'y a donc pas de pause à chaque frontière d'UI. Dans les contes, 60 à 74 % des inspirations audibles sont précédées d'une pause silencieuse, contre 8 % dans le récit personnel. Hypothèse (non établie) : `SP+ABI` après frontière terminale marque l'articulation entre épisodes (paratone) `[PROPOSITION]`.

### 4.3 Groupe prosodique du verbe

Le **groupe prosodique du verbe** est l'unité dont les frontières gauche et droite, marquées par les indices du §0, enferment un verbe avec son affixe sujet obligatoire. Les constructions suivantes sont décrites en discours spontané, avec leur fonction informationnelle `[ATTESTÉ]` (Mettouchi 2018, Rev. Estud. Ling.) ; les crochets sont des frontières prosodiques, `Nabs` un nom à l'état libre, `Nann` un nom à l'état d'annexion :

| Type | Schéma | Fonction |
|:---:|---|---|
| a | `[V (Nabs)]` | continuation de (sous-)topique |
| b | `[V Nann (Nabs)]` | nouvel épisode ou nouveau sous-topique |
| c | `[Nabs V (N)]` | arrière-plan, récapitulation d'une situation saillante |
| d | `Nabs [V (N) (N)]` | changement de perspective ou contraste |
| e | `[V (N) (N)] Nann` | réactivation d'un référent |

Conséquence pour l'annotation : placer correctement les Breaks 3 autour du groupe du verbe est nécessaire pour retrouver ces fonctions.

---

## 5. Tier 4 : Diatopie (Optionnel)

Afin d'éviter une prolifération injustifiée d'inventaires tonals, la variation régionale ne crée pas de règles de tons distinctes, mais renseigne une métadonnée d'énoncé :

| Tag | Zone dialectologique (Naït-Zerrad 2004) | Parler de référence |
|---|---|---|
| `OC` | Occidentale | At Manguellat (Dallet) |
| `EOC` | Extrême-Occidentale | Tizi-Ghenif, Draa El Mizan |
| `OR-abbas` | Orientale (Petite Kabylie) | At Abbas |
| `OR-tiwal` | Orientale (Vallée de la Soummam) | Tiwal, At Aïdel |
| `EOR` | Extrême-Orientale | Aokas (*tasaḥlit*), Melbou |

> **Note** : les données prosodiques vérifiées de cette spec viennent d'Ait Ikhlef (près de Bouzeguene). Les sources n'indiquent pas à quelle zone du tableau ce parler correspond : le rattachement est à décider par l'auteur de la spec. Les trois sources de genre (conte, récit personnel, conversation) devraient aussi être notées en métadonnée, car les profils de pauses et de frontières diffèrent selon le genre.

---

## 6. Phonétique Acoustique & Variance Adaptors (TTS)

> Cette section est de l'ingénierie de synthèse, pas de l'annotation. Toutes les valeurs numériques sont des **valeurs initiales** pour les prédicteurs de durée, `[PROPOSITION]`, à mesurer sur un corpus kabyle avant d'être figées.

| Événement acoustique | Valeur initiale | Base de calcul | Statut |
|---|:---:|---|---|
| **Consonne géminée / tendue** (`tt`, `kk`, `dd`...) | ×1,8 à ×2,3 | Consonne simple équivalente | `[PROPOSITION]` — aucune mesure kabyle vérifiée retrouvée en rc3. |
| **Allongement pré-pausal final** | ×1,3 à ×1,5 | Dernière voyelle pleine avant Break 3/4 | L'allongement final est un indice d'UI `[ATTESTÉ]` (Mettouchi 2018) ; le multiplicateur est `[PROPOSITION]`. |
| **Silence inséré, Break 4** | 250 à 500 ms | Silence intercalaire, synthèse | `[PROPOSITION]` — en récit, la pause silencieuse moyenne est d'environ 460 à 503 ms (une locutrice). |
| **Silence inséré, Break 3** | 0 à 180 ms | Silence intercalaire, synthèse | `[PROPOSITION]` — facultatif ; en dessous du seuil d'annotation de 200 ms de CorpAfroAs. |
| **Frontières Break 0 et 1** | 0 ms | Continuité acoustique | `[ADAPTÉ]` |

> **Pas de définition par la durée** : en annotation, les Breaks 3 et 4 se distinguent par la frontière non terminale (`/`) ou terminale (`//`), pas par un seuil de silence.

> **Note phonétique** : ne pas supposer de contraste phonologique de durée vocalique sans source ; aucune règle d'allongement intrinsèque ne doit être associée aux voyelles isolées en dehors des allongements de frontière.

---

## 7. Directives de Corpus & Données d'Étalonnage

1. **Corpus de référence étalon** : l'étalonnage de Taqbaylit-ToBI s'appuie prioritairement sur le volet kabyle de **CorpAfroAs** (CNRS-LLACAN / Huma-Num). Segmentation en UI et pauses dans Praat, puis annotation morphosyntaxique et diffusion au format ELAN (ELAN-CorpA). **Conversion EAF → TextGrid nécessaire** avant utilisation dans le pipeline Praat. Ne pas promettre un TextGrid Praat prêt à l'emploi.
2. **Procédure de segmentation de référence** (Mettouchi 2018) `[ATTESTÉ]` : deux locuteurs natifs reçoivent la consigne de repérer le contour mélodique et rythmique, pas le contenu ; ils indiquent les frontières par un battement de la main pendant l'écoute dans Praat ; les désaccords sont contrôlés acoustiquement dans Praat ; les pauses silencieuses de plus de 200 ms et les inspirations sont ajoutées ensuite comme unités.
3. **Identifiants d'unité** : reprendre tels quels les identifiants CorpAfroAs (code de langue, initiales de l'annotateur, genre, numéro de fichier, numéro d'unité) pour tracer chaque exemple ; le format exact est à confirmer sur le corpus.
4. **Protocole de validation avant v1.0** `[PROPOSITION]` : annoter les pics de F₀ en valeurs relatives (demi-tons) plutôt qu'absolues ; comparer systématiquement décisions acoustiques et décisions perceptives (recommandé par Mettouchi 2021, qui cite l'outil ANALOR de Avanzi et al. 2008 comme piste d'annotation des pics) ; mesurer l'accord inter-annotateurs sur les frontières d'UI.
5. **Filtrage des corpus de synthèse (Tatoeba, Common Voice)** :
   - Écarter tout énoncé non conforme au validateur `validate_kabyle.py` (`orthography_gate: FAIL`).
   - Marquer les calques syntaxiques d'un tag `source_type: translated` : les structures syntaxiques calquées sur le français faussent les patrons de focalisation indigènes.

---

## 8. Exemples de Référence Annotés (Praat TextGrid)

> Les temps et les étiquettes ci-dessous sont **illustratifs** : ils ne proviennent d'aucun enregistrement. Les blocs sont abrégés (en-têtes d'items réduits).

### Exemple 1 : Énoncé déclaratif neutre avec syntagme génitif

> *Axxam n wergaz-nni meqqwer.* (« La maison de cet homme est grande. »)

```text
File type = "ooTextFile"
Object class = "TextGrid"

xmin = 0.0
xmax = 1.95
tiers? <exists>
size = 3
item []:
    item [1]:
        class = "IntervalTier"
        name = "Ortho"
        intervals: size = 3
            [1]: xmin = 0.00 xmax = 0.45 text = "Axxam"
            [2]: xmin = 0.45 xmax = 1.30 text = "n wergaz-nni"
            [3]: xmin = 1.30 xmax = 1.95 text = "meqqwer"
    item [2]:
        class = "TextTier"
        name = "Tones"
        points: size = 2
            [1]: time = 1.75 mark = "H*"     ; prominence on the unit-final syllable (spontaneous-speech regime, see Q8)
            [2]: time = 1.95 mark = "L%"     ; terminal boundary tone
    item [3]:
        class = "TextTier"
        name = "Breaks"
        points: size = 5
            [1]: time = 0.45 mark = "1"      ; word boundary before the preposition n
            [2]: time = 0.60 mark = "0"      ; n + annexed-state noun: no break allowed
            [3]: time = 1.00 mark = "0"      ; hyphen: demonstrative -nni attached to the noun
            [4]: time = 1.30 mark = "1"      ; word boundary, same intonation unit
            [5]: time = 1.95 mark = "4"      ; terminal intonation unit boundary (//)
```

### Exemple 2 : Structure clivée / Focalisation (*d X ay...*)

> *D argaz ay yuran tabrat.* (« C'est l'homme qui a écrit la lettre. »)

> Le relativisant est écrit `ay` ici ; dans la transcription de Mettouchi, c'est `i` (voir Q2). Le pic est sur le relativisant ; `D argaz` est comprimé, sans pic propre.

```text
File type = "ooTextFile"
Object class = "TextGrid"

xmin = 0.0
xmax = 1.80
tiers? <exists>
size = 3
item []:
    item [1]:
        class = "IntervalTier"
        name = "Ortho"
        intervals: size = 4
            [1]: xmin = 0.00 xmax = 0.60 text = "D argaz"
            [2]: xmin = 0.60 xmax = 0.75 text = "ay"
            [3]: xmin = 0.75 xmax = 1.20 text = "yuran"
            [4]: xmin = 1.20 xmax = 1.80 text = "tabrat"
    item [2]:
        class = "TextTier"
        name = "Tones"
        points: size = 3
            [1]: time = 0.30 mark = "CMP"    ; compressed pitch range on the clefted constituent
            [2]: time = 0.67 mark = "H*"     ; main F0 peak on the relativizer
            [3]: time = 1.80 mark = "L%"     ; terminal boundary tone
    item [3]:
        class = "TextTier"
        name = "Breaks"
        points: size = 4
            [1]: time = 0.60 mark = "1"
            [2]: time = 0.75 mark = "1"      ; same intonation unit: single contour for both parts
            [3]: time = 1.20 mark = "1"
            [4]: time = 1.80 mark = "4"
```

### Exemple 3 : Négation avec clitiques

> *Ur-ten-id-fkiɣ ara.* (« Je ne les ai pas donnés (ici). »)

```text
File type = "ooTextFile"
Object class = "TextGrid"

xmin = 0.0
xmax = 1.60
tiers? <exists>
size = 3
item []:
    item [1]:
        class = "IntervalTier"
        name = "Ortho"
        intervals: size = 2
            [1]: xmin = 0.00 xmax = 1.10 text = "Ur-ten-id-fkiɣ"
            [2]: xmin = 1.10 xmax = 1.60 text = "ara"
    item [2]:
        class = "TextTier"
        name = "Tones"
        points: size = 2
            [1]: time = 1.50 mark = "H*"     ; prominence on the unit-final syllable
            [2]: time = 1.60 mark = "L%"     ; terminal boundary tone
    item [3]:
        class = "TextTier"
        name = "Breaks"
        points: size = 4
            [1]: time = 0.20 mark = "0"      ; ur + clitic: no boundary possible
            [2]: time = 0.45 mark = "0"      ; clitic + clitic
            [3]: time = 0.60 mark = "0"      ; clitic + verb
            [4]: time = 1.10 mark = "1"      ; word boundary before the postverbal negator ara, same intonation unit
```

> Ce dernier exemple ne montre qu'un Break 4 implicite à la fin (`xmax`) ; ajouter `[5]: time = 1.60 mark = "4"` si l'énoncé est annoté seul.

---

## 9. Questions ouvertes

1. **Q1 : accents de syntagme.** Faut-il en définir ? Aucune source kabyle vérifiée ne les établit ; la spec utilise `L%` / `H%` seuls.
2. **Q2 : relativisant `ay` et `i`.** Mettouchi transcrit `i` (réalis) et `ara` (irréel) ; l'orthographe courante utilise aussi `ay`. À aligner avec `orthography-spec.md` et à vérifier sur corpus (tout en respectant la règle : le relativisant n'est jamais omis dans une clivée).
3. **Q3 : zone post-focale.** Aplatissement après le relativisant : non décrit dans Mettouchi 2003a ni 2021 (lus) ; seule une chute marquée après le pic est attestée. Ne pas l'implémenter.
4. **Q4 : questions totales et partielles.** Aucune étude kabyle retrouvée ; tester d'abord si le pic d'une question partielle suit la règle clivée.
5. **Q5 : ancrage tonal (TBU).** Aucun test d'alignement de F₀ sur le kabyle retrouvé.
6. **Q6 : variation diatopique et de genre.** Les profils de frontières et de pauses diffèrent selon le genre (conte, récit, conversation) ; une seule locutrice pour les monologues.
7. **Q7 : Break 2.** Existe-t-il un niveau intermédiaire entre mot et UI en kabyle ? Sinon, le supprimer de l'échelle.
8. **Q8 : accent en phrase.** Chaker (énoncés courts élicités, un locuteur) place le pic sur la pénultième du nom ; Mettouchi (récits spontanés) sur la syllabe finale de l'unité. Tester les deux sur un même corpus, par genre.

---

## 10. Références Bibliographiques

### Références vérifiées (kabyle ; existence confirmée, lecture indiquée entre parenthèses)

1. **Chaker, Salem (1995a).** *« Données exploratoires en prosodie berbère. I. L'accent kabyle »*, *Comptes rendus du GLECS*, vol. 31, p. 27–54 (études présentées en 1987 et 1989). (Lue en rc3 : PDF du Centre de Recherche Berbère, INALCO.)
2. **Chaker, Salem (1995b).** *« Données exploratoires en prosodie berbère. II. Intonation et syntaxe en kabyle »*, *Comptes rendus du GLECS*, vol. 31, p. 55–82. (Lue en rc3 : même PDF.)
3. **Mettouchi, Amina (2003a).** *« Contrastive Focalization on Clefts in Taqbaylit Berber »*, in *Proceedings of IP2003 Interfaces Prosodiques*, Nantes, p. 143–148. (Texte intégral lu en rc3 : PDF du Centre de Recherche Berbère, INALCO.)
4. **Mettouchi, Amina (2003b).** *« Focalisation contrastive et structure de l'information en kabyle (berbère) »*, in François & Lacheret (éds), *Fonctions et moyens d'expression de la focalisation*, Mémoires de la Société de Linguistique de Paris, Nouvelle Série, Peeters, p. 81–97. (Non lue en rc3 ; existence confirmée par la liste de publications de l'auteure.)
5. **Mettouchi, Amina, Lacheret-Dujour, Anne, Silber-Varod, Vered & Izre'el, Shlomo (2007).** *« Only Prosody? Perception of speech segmentation in Kabyle and Hebrew »*, *Nouveaux cahiers de linguistique française*, 28, p. 207–218. (Non lue en rc3 ; existence confirmée par des notices bibliographiques.)
6. **Mettouchi, Amina (2018).** *« Audible breath intakes in monologues »*, *Journal of Speech Sciences*, 7(2), p. 93–106.
7. **Mettouchi, Amina (2018).** *« Prosodic Segmentation and Grammatical Relations: the Direct Object in Kabyle (Berber) »*, *Revista de Estudos da Linguagem*, 26(4), p. 1571–1599. DOI 10.17851/2237-2083.26.4.1571-1599.
8. **Mettouchi, Amina (2018 [2011]).** *« The interaction of state, prosody and linear order in Kabyle (Berber): Grammatical relations and information structure »*, in Tosco (éd.), *AfroAsiatic: Data and Perspectives*, Benjamins (CILT 339), p. 261–285. (Non relue en rc3 : accès bloqué ; citée via Mettouchi 2018, Rev. Estud. Ling.)
9. **Mettouchi, Amina (2021).** *« From a corpus-based to a corpus-driven definition of clefts in Kabyle (Berber): Morphosyntax and prosody »*, *Faits de Langues*, 52/1 (p. 207–226, confirmé par la liste de publications de l'auteure).
10. **Mettouchi, Amina & Frajzyngier, Zygmunt (2013).** *« A previously unrecognized typological category: The state distinction in Kabyle (Berber) »*, *Linguistic Typology*, 17(1), p. 1–30. (Citée via Mettouchi 2018, Rev. Estud. Ling.)
11. **Izre'el, Shlomo & Mettouchi, Amina (2015).** *« Representation of speech in CorpAfroAs: Transcriptional strategies and prosodic units »*, in Mettouchi, Vanhove & Caubet (éds), *Corpus-based Studies of Lesser-described Languages: The CorpAfroAs corpus of spoken Afroasiatic languages*, Benjamins (Studies in Corpus Linguistics 68), p. 13–41.
12. **Avanzi, Mathieu, Lacheret, Anne & Victorri, Bernard (2008).** *« Analor, un outil d'aide pour la modélisation de l'interface prosodie-grammaire »*, *Travaux linguistiques du CerLiCO*, 21, p. 27–46. (Citée via Mettouchi 2021.)

### Références conservées de rc2, non revérifiées en rc3

- **Chaker, Salem (1991).** *« Éléments de prosodie berbère, quelques éléments exploratoires »*, *Études et Documents Berbères*, 8, p. 5–25. (Citée par Mettouchi 2003a pour la règle d'accent ; non consultée. Probablement une version du même travail que Chaker 1995a.)
- **Naït-Zerrad, Kamal (2004).** *« Kabylie : dialectologie »*, *Encyclopédie berbère*, vol. 26, p. 4067–4070. (Utilisée pour le Tier 4.)
- **Bader, Yousef Farhan (1984).** *Kabyle Berber Phonology and Morphology: Outstanding Issues*, PhD Dissertation, University of Illinois at Urbana-Champaign. Et **Bader (1985)**, *« Schwa in Berber »*, *Lingua*, 67, p. 225–249. (Ne plus utiliser comme source de la règle d'annexion.)
- **Louali, Nadia & Boë, Louis-Jean (1993).** Mesures acoustiques des voyelles du berbère (JEP, p. 251–256). (L'attribution à l'allongement pré-pausal n'est plus utilisée.)
- **Louali, Nadia (1999).** *« L'accent en berbère : contraintes phonétiques et pertinence phonologique »*, *Études et Documents Berbères*, 17, p. 107–123.
- **Chalah, Seïdh & Tigziri, Naïma (2007).** *« L'assertion, l'interrogation et l'exclamation dans la langue kabyle »*, *Cahiers de l'ILSL*, 22, p. 31–45. (À lire pour les modalités de phrase, §3.3.)
- **Bendjaballah, Sabrina (2001).** *« The 'negative preterite' in Kabyle Berber »*, *Folia Linguistica*, 34(3-4), p. 184–223. (Traite du prétérit négatif, pas du système vocalique : ne pas citer pour le schwa.)

### Références introuvables (ne pas utiliser)

- **Tigziri, Naïma (2000).** Référence incomplète déjà signalée en rc2.
- **Mettouchi & Lacheret-Dujour (2006)**, *« Prédication seconde et intonation en kabyle »*, *Travaux linguistiques du CerLiCO*, 19 : aucune trace retrouvée ; remplacée par Mettouchi et al. 2007.
- **Caron & Mettouchi (2010)**, CMLF : non retrouvée.
- **Mettouchi (2018)**, *« Prosody and Syntax in Berber »*, *The Oxford Handbook of African Languages* : aucune trace retrouvée ; le chapitre « Berber » de cet ouvrage (2020) est signé Kossmann. Remplacée par les références 6 et 7.
- Dans rc2, **Mettouchi, Frajzyngier & Mengozzi (2015)** pour CorpAfroAs : les éditeurs vérifiés de l'ouvrage sont Mettouchi, Vanhove & Caubet (voir référence 11).
