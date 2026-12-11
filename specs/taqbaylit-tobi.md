# Taqbaylit-ToBI : Spécification Prosodique du Kabyle

> **Status** : `draft` · **Version** : `1.0.0-rc2-corrigee` · **Updated** : `2026-12-11`
> **Basée sur** : `1.0.0-rc1` (2026-09-09) — corrections de vérification web appliquées

> **Domaine** : Phonétique acoustique, intonation, modélisation prosodique TTS/ASR

> **Dépendances** : `orthography-spec.md` (Alphabet standard INALCO), `clitics-spec.md`

> **Taxonomie de conformité épistémique :**

> - `[ATTESTÉ]` : Validé par des mesures acoustiques ou la littérature empirique vérifiée (Chaker, Mettouchi, Tigziri, Louali).
> - `[ADAPTÉ]` : Cadre autosegmental-métrique standard (ToBI, Cat_ToBI) transposé aux régularités du kabyle.
> - `[PROPOSITION]` : Convention d'ingénierie soumise à étalonnage sur corpus (à ne pas figer sans test d'alignement).

> **Journal des corrections (rc2) :**
> - **§0, §3.2, Exemple 2** : pic focal de la clivée déplacé de X vers le marqueur `i / ay` (Mettouchi 2003a). C'était l'erreur la plus grave de la rc1.
> - **§6** : géminées rétrogradées de `[ATTESTÉ]` à `[ADAPTÉ]` ; attribution Tigziri 2000 / Louali 1999 non vérifiée.
> - **§7** : CorpAfroAs — segmentation Praat puis diffusion ELAN (.eaf) ; conversion EAF → TextGrid nécessaire.
> - **§9** : bibliographie corrigée — Chaker en deux articles, Mettouchi 2003a / 2003b, Bader thèse 1984 Illinois + article 1985, Tigziri 2000 marquée non vérifiée.
> - **§0, §3.2** : « pas d'accent lexical » reformulé en « accent de mot mélodique, non contrastif, à fonction culminative / démarcatrice ».

---

## 0. Périmètre et Fondements Théoriques

Le système **Taqbaylit-ToBI** est une formalisation autosegmentale-métrique (AM) de l'intonation et du phrasé prosodique du kabyle (*Taqbaylit*), conçue pour les moteurs TTS neuronaux (FastSpeech 2, VITS, Matcha-TTS), la segmentation ASR et l'annotation de corpus oraux.

Le kabyle ne possède **pas d'accent lexical fixe contrastif** (*stress-accent*). L'accentuation y est **démarcative et phrastique** :

1. **Nature de l'accent** : L'accent de mot est mélodique (F₀), non contrastif, à fonction culminative / démarcatrice. Chaker (1995) trouve la F₀ discriminante dans 72 cas sur 77 (93,5 %). L'accent « n'a pas de fonction distinctive fondamentale en berbère ; il n'a de rôle que culminatif » (Chaker 1995). Des travaux récents signalent toutefois des traces de proéminence lexicale débattues : ne pas présenter le débat comme clos.
2. **Organisation prosodique** : Structurée en **Unités Intonatives (UI / Intonation Units)** délimitées par des mouvements mélodiques périphériques, des réinitialisations de registre (*pitch reset*) et des pauses (Mettouchi & Lacheret-Dujour 2006 ; Mettouchi 2018).
3. **Structure informationnelle** : Dans les structures clivées (*d X i/ay...*), le pic F₀ majeur se situe sur le marqueur de clivée `i / ay`, **pas** sur le constituant focalisé sémantiquement X, suivi d'un aplatissement mélodique post-focal (Mettouchi 2003a). Voir §3.2 et Exemple 2.

---

## 1. Architecture des Tiers d'Annotation

Une annotation Taqbaylit-ToBI standard sous Praat (`.TextGrid`) ou en pipeline d'ingénierie comporte 4 pistes (Tiers) synchronisées :

```text
Tier 1 [Interval] : Ortho      ──> Transcription NFC normalisée (spec dépôt)
Tier 2 [Point]    : Tones      ──> Tons AM (Pitch Accents et Boundary Tones)
Tier 3 [Point]    : Breaks     ──> Degrés de rupture prosodique (0 à 4)
Tier 4 [Interval] : Dialect    ──> Tag de zone diatopique (optionnel / métadonnée)
```

> **Note ToBI** : Le ToBI standard distingue pitch accents, phrase accents et boundary tones. Cette spec ne définit pas de phrase accents : c'est un choix à justifier explicitement avant toute v1.0, pas un détail.

---

## 2. Tier 1 : Orthographe Canonique et Alignement

Le Tier 1 applique strictement la spécification orthographique du dépôt (alphabet latin INALCO, 33 caractères, géminées explicites `tt`, `kk`, `ss`, etc.).

1. **Normalisation Unicode** : Chaîne strictement normalisée en **NFC** exempte de sosies typographiques (ex. interdiction des lettres grecques ε, γ).
2. **Segmentation clitique** : Les clitiques préverbaux et postverbaux reliés par des traits d'union (`-`) dans la norme orthographique constituent une unité graphique unique dans ce Tier (`Ur-ten-id-fkiɣ-ara`).

---

## 3. Tier 2 : Tons et Intonation

### 3.1 Unité porteuse de ton (TBU - Tone-Bearing Unit)

En kabyle, le contraste phonologique repose sur trois voyelles stables /a, i, u/. Le schwa [ə] (noté *e*) est un élément de transition sans cible vocalique stable (Kossmann 1995, Bendjaballah 2001).

* **Règle d'ancrage TBU** `[ATTESTÉ]` : Les cibles tonales ($H, L$) s'ancrent prioritairement sur les **voyelles pleines** (/a, i, u/).
* **En l'absence de voyelle pleine** `[ADAPTÉ]` : L'ancrage F₀ s'effectue sur la consonne sonante noyau ([m, n, l, r]) ou s'interpole linéairement entre les voyelles pleines adjacentes.

### 3.2 Accents de hauteur (Pitch Accents)

Le kabyle n'étant pas une langue à accent de mot lexical récurrent, Taqbaylit-ToBI traite l'accent de hauteur comme un marqueur de tête de syntagme ou de focus :

| Événement prosodique | Description phonologique | Étiquette ToBI | Statut |
|---|---|---|---|
| **Prominence nominale** | Élévation mélodique sur la pénultième syllabe du syntagme nominal isolé ou en tête. | `H*` (ou `L+H*`) | `[ATTESTÉ]` (Chaker 1995) |
| **Prominence verbale** | Élévation mélodique sur la dernière voyelle pleine du syntagme verbal. | `H*` | `[ATTESTÉ]` (Chaker 1995) |
| **Focus / Clivée** (*d X i/ay...*) | **Pic F₀ majeur sur le marqueur de clivée `i / ay`, pas sur le XP focalisé.** Le XP reste plus bas. Chute abrupte après le pic sur `i / ay`. Exemple Mettouchi 2003a : 145 Hz → 175 Hz → **252 Hz sur `i`** → 150 Hz. | `H*` sur `i / ay` (ou `L+H*` sur `i / ay` si montée depuis le XP) | `[ATTESTÉ]` (Mettouchi 2003a) |
| **Zone post-focale** | Aplatissement mélodique et compression dynamique sur la proposition clivée suivant le marqueur. | `_` (désaccentuation) / cible basse `L` | `[ATTESTÉ]` (Mettouchi 2003a) |

> **Règle corrigée — ne pas inverser :** Ne jamais placer le pic principal de la clivée sur X par défaut. Pour les clivées non contrastives ou restrictives, le pic sur `i / ay` existe aussi, mais plus modéré. La hauteur du pic signale le degré de divergence / contraste, pas la présence du focus.

> **Directive d'implémentation G2P/TTS** : Ne **jamais** pré-calculer un accent de mot lexical dans le dictionnaire de prononciation. L'accentuation s'infère en aval du parseur morphosyntaxique :
> - Syntagme nominal → Pénultième syllabe.
> - Complexe verbal → Dernière voyelle pleine du radical/affixe.

### 3.3 Tons de frontière (Boundary Tones)

Les tons de frontière clôturent les Unités Intonatives (UI / IP) au niveau Break 3 et Break 4 :

| Type d'énoncé | Patron mélodique | Étiquette ToBI | Statut |
|---|---|---|---|
| **Déclaration conclusive** | Chute finale sous la ligne de déclinaison. | `L-L%` | `[ADAPTÉ]` — référence Tigziri 2000 non vérifiée, voir §9 |
| **Continuation / Énumération** | Montée modérée en fin d'Unité Intonative non finale. | `L-H%` | `[ATTESTÉ]` (Mettouchi 2018) |
| **Interrogation totale (oui/non)** | Montée abrupte terminale en fin d'IP. | `H-H%` | `[ADAPTÉ]` |
| **Interrogation partielle (mots-Q)** | Structure clivée sous-jacente (*D acu...*, *Anwa...*) : pic focal initial sur le mot interrogatif puis retombée basse. | `L+H*` initial, terminal `L-L%` | `[ADAPTÉ]` — à aligner sur la règle clivée §3.2 : vérifier si le pic porte sur le mot-Q ou sur `i / ay` |
| **Injonction / Exclamation** | Pic haut suivi d'une chute abrupte en fin de mot prédicatif. | `H+L* L-L%` | `[PROPOSITION]` |

---

## 4. Tier 3 : Indices de Rupture (Break Indices)

L'échelle des ruptures s'aligne sur la syntaxe prosodique kabyle (Mettouchi 2018, Bader 1984) :

| Break | Définition fonctionnelle | Exemples types | Statut |
|:---:|---|---|:---:|
| **0** | **Cohésion clitique absolue.** Aucune frontière prosodique possible. Unité du mot prosodique (ω). Concerne les indices pronominaux, directionnels et morphèmes pré/post-verbaux. | `Ur-ten-id-fkiɣ-ara` | `[ATTESTÉ]` (Mettouchi 2001) |
| **1** | **Frontière de mot standard.** Séparation lexicale ordinaire sans dissociation intonative. | `argaz` \| `ameqqran` | `[ADAPTÉ]` |
| **2** | **Frontière syntagmatique faible.** Limite de syntagme phonologique (φ) interne à une Unité Intonative (ex. pause structurelle après un topique court ou avant un syntagme prépositionnel lourd). | `[axxam]` \| `[n wergaz]` | `[ADAPTÉ]` — référence Bader corrigée, voir §9 |
| **3** | **Frontière intermédiaire d'Unité Intonative (UI).** Pause mineure, allongement pré-pausal sans chute F₀ terminale (continuation). | `Mi d-yekcem,` \| `yufa-ten...` | `[ATTESTÉ]` (Mettouchi & Lacheret 2006) |
| **4** | **Frontière majeure d'Unité Intonative (IP).** Clôture complète d'un tour de parole ou d'une phrase prosodique avec ton de frontière définitif et silence. | Fin de phrase achevée | `[ADAPTÉ]` |

> ⚠️ **Règle critique sur l'état d'annexion (*addad amaruz*)** `[ATTESTÉ]` :
> La préposition de génitif `n` est proclitique et forme une unité prosodique insécable avec le substantif à l'état d'annexion qui la suit (Bader 1984).
> - **Interdit :** `*axxam n | wergaz` (Break 2 ou 3 entre `n` et le nom).
> - **Correct :** `axxam | n wergaz` (Rupture éventuelle Break 1 ou 2 *avant* la préposition `n`).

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

---

## 6. Phonétique Acoustique & Variance Adaptors (TTS)

Valeurs numériques physiques pour l'initialisation des prédicteurs de durée des moteurs neuronaux :

| Événement acoustique | Multiplicateur de durée | Base de calcul | Validation empirique |
|---|:---:|---|---|
| **Consonne géminée / tendue** (`tt`, `kk`, `dd`...) | **×1.8 à ×2.3** | Consonne simple équivalente | `[ADAPTÉ]` — ordre de grandeur compatible avec la littérature berbère (géminées ≈ 2× les simples, ex. 136,5 ms vs 66,6 ms), mais mesure kabyle propre à citer. Attribution Tigziri 2000 / Louali 1999 non vérifiée. |
| **Allongement pré-pausal final** | **×1.3 à ×1.5** | Dernière voyelle pleine avant Break 3/4 | `[ATTESTÉ]` (Louali & Boë 1993) |
| **Pause de frontière Break 4** | ≥ 250 ms | Silence intercalaire | `[ADAPTÉ]` (CorpAfroAs) |
| **Pause de frontière Break 3** | 80 ms - 180 ms | Silence intercalaire | `[ADAPTÉ]` (CorpAfroAs) |
| **Frontières Break 0 et 1** | 0 ms | Continuité acoustique absolue | `[ATTESTÉ]` |

> ❌ **Note phonétique à nuancer** : Le kabyle ne possède pas d'opposition longue / brève à l'intérieur d'une même voyelle (pas de /a/ vs /a:/). En revanche, les trois voyelles périphériques *i, a, u* se comportent structurellement comme des voyelles longues, et le schwa comme une voyelle courte. Ne pas formuler « aucun contraste de durée » sans cette nuance. Aucune règle d'allongement intrinsèque ne doit être associée aux voyelles isolées en dehors des allongements pré-pausaux de frontière.

---

## 7. Directives de Corpus & Données d'Étalonnage

1. **Corpus de référence étalon** : L'entraînement et l'étalonnage de Taqbaylit-ToBI doivent s'appuyer prioritairement sur les enregistrements en accès ouvert du corpus **CorpAfroAs - Volet Kabyle (CNRS-LLACAN / Huma-Num)**. Segmentation prosodique réalisée avec Praat, puis annotation diffusée en format ELAN (.eaf). **Conversion EAF → TextGrid nécessaire** avant utilisation dans le pipeline Praat. Ne pas promettre un TextGrid Praat prêt à l'emploi.
2. **Filtrage des corpus de synthèse (Tatoeba, Common Voice)** :
   - Écarter tout énoncé non conforme au validateur `validate_kabyle.py` (`orthography_gate: FAIL`).
   - Marquer les calques syntaxiques d'un tag `source_type: translated` : les structures syntaxiques calquées sur le français faussent les patrons de focalisation indigènes.

---

## 8. Exemples de Référence Annotés (Praat TextGrid)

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
        intervals: size = 4
            [1]: xmin = 0.00 xmax = 0.45 text = "Axxam"
            [2]: xmin = 0.45 xmax = 1.30 text = "n wergaz-nni"
            [3]: xmin = 1.30 xmax = 1.95 text = "meqqwer"
    item [2]:
        class = "TextTier"
        name = "Tones"
        points: size = 4
            [1]: time = 0.20 mark = "H*"     ; Pénultième de syntagme nominal
            [2]: time = 0.85 mark = "H*"     ; Pénultième de syntagme déterminé
            [3]: time = 1.55 mark = "H*"     ; Prédicat verbal/adjectival
            [4]: time = 1.95 mark = "L-L%"   ; Ton de frontière déclaratif
    item [3]:
        class = "TextTier"
        name = "Breaks"
        points: size = 3
            [1]: time = 0.45 mark = "1"      ; Frontière nominale avant préposition
            [2]: time = 1.30 mark = "1"      ; Pas de rupture forte
            [3]: time = 1.95 mark = "4"      ; Clôture d'Unité Intonative
```

### Exemple 2 : Structure clivée / Focalisation (*d X ay...*) — CORRIGÉ

> *D argaz ay yuran tabrat.* (« C'est l'homme qui a écrit la lettre. »)

> **Correction par rapport à la rc1 :** le pic principal n'est plus sur `argaz`, il est sur `ay`. `argaz` garde une proéminence modérée, pas le pic focal.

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
            [1]: time = 0.35 mark = "H*"     ; Proéminence modérée sur argaz, pas le pic principal
            [2]: time = 0.65 mark = "L+H*"   ; Pic focal majeur sur ay / i
            [3]: time = 1.80 mark = "L-L%"   ; Clôture basse
    item [3]:
        class = "TextTier"
        name = "Breaks"
        points: size = 4
            [1]: time = 0.60 mark = "1"
            [2]: time = 0.75 mark = "0"      ; Cohésion ay + proposition clivée
            [3]: time = 1.20 mark = "1"
            [4]: time = 1.80 mark = "4"
```

---

## 9. Références Bibliographiques Normatives — CORRIGÉES

1. **Bader, Yousef Farhan (1984).** *Kabyle Berber Phonology and Morphology: Outstanding Issues*, PhD Dissertation, University of Illinois at Urbana-Champaign.
1bis. **Bader, Yousef (1985).** *« Schwa in Berber »*, *Lingua*, vol. 67, p. 225–249.
2. **Bendjaballah, Sabrina (2001).** *« The 'negative preterite' in Kabyle Berber »*, *Folia Linguistica*, vol. XXXIV, n° 3-4, p. 184–223. — Attention : la rc1 citait à tort un article sur le système vocalique sous cette référence. À vérifier avant d'utiliser pour la section voyelles.
3. **Caron, Bernard & Mettouchi, Amina (2010).** *« Unités prosodiques et unités syntaxiques dans deux langues afro-asiatiques : le haoussa et le kabyle »*, *Congrès Mondial de Linguistique Française (CMLF)*.
4. **Chaker, Salem (1995).** *« Données exploratoires en prosodie berbère. I : L'accent en kabyle »*, *Comptes rendus du GLECS*, vol. 31, p. 27–54.
4bis. **Chaker, Salem (1995).** *« Données exploratoires en prosodie berbère. II : Intonation et syntaxe en kabyle »*, *Comptes rendus du GLECS*, vol. 31, p. 55–82.
5. **Kossmann, Maarten (1995).** *« Schwa en berbère »*, *Afrikanistische Arbeitspapiere (AAP)*, vol. 43, p. 89–106.
6. **Louali, Nadia & Boë, Louis-Jean (1993).** *« Mesures acoustiques des voyelles du berbère : application au système vocalique kabyle »*, *Actes des Journées d'Étude sur la Parole (JEP)*, p. 251–256.
7. **Louali, Nadia (1999).** *« L'accent en berbère : contraintes phonétiques et pertinence phonologique »*, *Études et Documents Berbères*, vol. 17, p. 107–123.
8. **Mettouchi, Amina (2003a).** *« Contrastive Focalization on Clefts in Taqbaylit Berber »*, in *Proceedings of IP2003 Interfaces Prosodiques*, Nantes, p. 143–148.
8bis. **Mettouchi, Amina (2003b).** *« Focalisation contrastive et structure de l'information en kabyle (berbère) »*, in *Fonctions et moyens d'expression de la focalisation*, *Mémoires de la Société de Linguistique de Paris*, Nouvelle Série 13, Peeters, p. 81–97.
9. **Mettouchi, Amina & Lacheret-Dujour, Anne (2006).** *« Prédication seconde et intonation en kabyle »*, *Travaux linguistiques du CerLiCO*, vol. 19.
10. **Mettouchi, Amina (2018).** *« Prosody and Syntax in Berber »*, in Tucker Childs, G. (ed.), *The Oxford Handbook of African Languages*, Oxford University Press.
11. **Mettouchi, A., Frajzyngier, Z., & Mengozzi, A. (2015).** *Corpus-based Studies of Lesser-described Languages: The CorpAfroAs corpus of spoken Afroasiatic languages*, John Benjamins.
12. **Naït-Zerrad, Kamal (2004).** *« Kabylie : dialectologie »*, *Encyclopédie berbère*, vol. 26, p. 4067–4070.
13. **Tigziri, Naïma (2000).** Référence **non vérifiée** — titre, volume et pagination de la rc1 introuvables après deux passes de recherche. Ne pas utiliser comme source `[ATTESTÉ]` tant que le PDF / la référence exacte n'est pas retrouvée.
13bis. **Chalah, Seïdh & Tigziri, Naïma (2007).** *« L'assertion, l'interrogation et l'exclamation dans la langue kabyle (étude de quelques exemples) »*, *Cahiers de l'ILSL*, n° 22, p. 31–45. — Remplacement provisoire vérifiable pour les modalités de phrase.
