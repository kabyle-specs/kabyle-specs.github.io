# Spécification de l'Opposition d'État en Kabyle (Taqbaylit) : État Libre vs. État d'Annexion — v0.3-draft

**Auteurs** : Athmane Mokraoui (boffire), locuteur natif kabyle, mainteneur des ressources NLP kabyles ; structuration algorithmique et synthèse bibliographique (révision v0.3 : normalisation orthographique et interface IPA).  
**Date** : Décembre 2026  
**Version** : 0.3-draft  
**Statut** : Document de spécification normative et algorithmique.  
**Cible** : Développeurs NLP/TAL/TTS/ASR/G2P, ingénieurs en tokenization et lemmatisation, annotateurs de treebanks (Universal Dependencies), lexicographes, éditeurs et concepteurs de filtres anti-hallucination pour LLM.

---

## Résumé

En kabyle (Taqbaylit, ISO 639-3 `kab`), le nom et l'adjectif connaissent une variation morphologique initiale fondamentale opposant deux états : **l'État Libre (*Addad ilelli*, EL / Abs)** et **l'État d'Annexion (*Addad amaruz*, EA / Cons)**. Loin d'être un simple ornement morphophonologique ou une déclinaison casuelle classique, cette opposition constitue le pivot syntaxique de la langue : elle identifie de manière non ambiguë le sujet post-verbal dans l'ordre de base VSO, marque la dépendance prépositionnelle, gouverne l'expansion génitive et résout les homographies fonctionnelles (notamment la particule `d`).

Cette spécification formalise :
1. Les règles morphophonologiques déterministes de mutation de l'initiale nominale ($EL \to EA$), en distinguant explicitement l'orthographe morphologique normative (**`NORM-2010`** : `yi-`, `u-`/`wa-`, `wu-`, `t-`/`te-`) de la tradition phonétique classique (**`PHON-CLAS`** : `yeCC-`, `weCC-`), accompagnées de leurs transcriptions IPA vérifiées sur `orthography2ipa` (`7.145.1a2`).
2. L'interface graphie–phonie expliquant la réduction orale systématique en `[jəCC-]` des formes écrites normatives `yiCC-` (ex. *yixxamen* / *yexxamen* $\to$ `[jəχːɑmən]` vs. sortie littérale `o2i` `[jɪχːɑmən]`).
3. La matrice syntaxique binaire régissant l'alternance d'état, éliminant les hallucinations courantes des modèles neuronaux (inversion sujet/objet, calques prépositionnels).
4. La désambiguïsation formelle de l'homographe `d` (copule ascriptive régissant l'EL vs. coordinateur régissant l'EA).
5. Le schéma d'encodage pour Universal Dependencies via la feature officielle `Definite=Ind|Red`.
6. Les profils de conformité (`NORM-2010`, `LEX-TOLERANT`, `G2P-TTS`), les barrières de qualité et un jeu de test unitaire fondé sur des paires minimales obligatoires pour l'évaluation CI/CD.

**Mots-clés** : kabyle, taqbaylit, état libre, état d'annexion, addad ilelli, addad amaruz, morphophonologie, VSO, syntaxe, Universal Dependencies, Definite, IPA, G2P, tira tasnimeslant, tira tamsislant, NLP.

---

## 1. Introduction et Principes d'Ingénierie NLP

### 1.1 Pourquoi cette spécification ?
Les modèles de langue actuels (LLM), les parseurs statistiques et les moteurs G2P échouent fréquemment sur la morphosyntaxe nominale kabyle pour quatre raisons :
* **Confusion sujet/objet** : En ordre VSO canonique (*Yekcem uqcic* / *Yekcem weqcic*), l'absence de flexion casuelle terminale amène les modèles à produire la forme d'état libre (*\*Yekcem aqcic*), créant des énoncés perçus comme agrammaticaux ou sémantiquement ambigus par les locuteurs natifs.
* **Calques prépositionnels** : Les modèles omettent systématiquement la mutation après préposition (*\*deg axxam* au lieu de *deg uxxam* / *deg wexxam*).
* **Conflit non déclaré entre norme écrite et graphie phonétique** : De nombreux outils rejettent à tort les formes phonétiques classiques (`yexxamen`, `yesnasen`, `wexxam`, `wergaz`) ou, à l'inverse, les formes normatives modernes (`yixxamen`, `yisnasen`, `uxxam`, `urgaz`), alors que les deux traditions sont largement attestées dans les corpus.
* **Erreur de prononciation G2P sur `yiCC-`** : Les convertisseurs graphème-phonème purement locaux lisent littéralement `[jɪCC-]` (ou `[jiCC-]`) les pluriels normatifs en `yiCC-` (ex. `yixxamen` $\to$ `*[jɪχːɑmən]`), alors que la réalisation orale standard est `[jəχːɑmən]`.

Cette spécification comble directement la **Limite L1** identifiée dans la *Spécification du Tokenizer Morphologique pour le Kabyle* (Mokraoui, 2026).

### 1.2 Principes fondamentaux d'implémentation
1. **Intégrité du mot graphique (Pas de sur-segmentation)** : 
   La marque d'annexion ($w-$, $y-$, $u-$, $t-$, $te-$) fait corps avec la base nominale. **Le morphème d'état ne doit jamais être détaché par le tokenizer**. Les formes `uxxam` et `wexxam` constituent chacune un token unique.
2. **Lemmatisation canonique** :
   Le lemme d'entrée dans les dictionnaires, lemmatiseurs et lexiques d'analyse est **toujours l'État Libre (EL)**, quelle que soit la variante orthographique d'annexion rencontrée :
   * `uxxam` / `wexxam` $\to$ lemme : `axxam`
   * `tmeṭṭut` $\to$ lemme : `tameṭṭut`
   * `yirgazen` / `yergazen` $\to$ lemme : `argaz` (ou pluriel `irgazen`)
   * `yisnasen` / `yesnasen` $\to$ lemme : `asnas` (ou pluriel `isnasen`)
3. **Typologie de la feature UD** :
   L'opposition d'état est encodée via le trait officiel UD **`Definite`** (`Definite=Ind` pour l'état libre, `Definite=Red` — *reduced*, état construit — pour l'état d'annexion), découplé du trait `Case`. **Correction (vérifiée sur `universaldependencies.org/u/feat/all.html`)** : il n'existe pas de feature UD dédiée nommée `State` ; la construct state sémitique (arabe, hébreu) est encodée via `Definite=Red`, valeur réutilisée ici par extension typologique pour l'annexion berbère. `Definite=Ind` est une approximation : l'état libre kabyle n'est pas sémantiquement « indéfini » au sens où `Definite` le définit pour l'arabe — voir §8, L07.
4. **Séparation explicite des profils (`NORM-2010`, `LEX-TOLERANT`, `G2P-TTS`)** :
   Tout système conforme doit déclarer s'il génère la norme morphologique moderne (`NORM-2010`), s'il tolère les deux graphies en analyse/recherche (`LEX-TOLERANT`), et comment il projette `yiCC-` vers la phonologie réelle (`G2P-TTS`, voir §3.5).

---

## 2. Sources d'Autorité et Cadre Théorique

La présente spécification s'appuie sur le consensus établi par les travaux majeurs de la linguistique berbère et des instances normatives kabyles :

1. **Mammeri, Mouloud (1976)** — *Tajeṛṛumt n tmaziɣt (tantala taqbaylit)*, Maspero.
   > Source terminologique originelle fixant les concepts de *Addad ilelli* et *Addad amaruz*, et explicitant la règle syntaxique cardinale de la postposition du sujet (*ifsi udfel* vs *adfel ifsi*) ainsi que la notation phonétique classique (`yergazen`).
2. **Chaker, Salem (1983, 1988, 1995)** — *Un parler berbère d'Algérie (Kabylie) : syntaxe* (Thèse d'État) ; *Annexion (État d', linguistique)*, in *Encyclopédie berbère*, V, pp. 686–695 ; *Linguistique berbère : études de syntaxe et de diachronie*, Peeters.
   > Analyse exhaustive de l'état d'annexion comme marqueur de dépendance syntaxique étroite (expansion liée) et description détaillée des classes phonologiques et des invariables.
3. **Mettouchi, Amina & Frajzyngier, Zygmunt (2013)** — *A previously unrecognized typological category: The state distinction in Kabyle (Berber)*, *Linguistic Typology* 17(1), pp. 1–30.
   > Démonstration empirique sur corpus oral que l'alternance d'état n'est pas réductible à un cas morphologique classique (nominatif/accusatif), mais constitue une catégorie typologique autonome régissant la référence et la syntaxe de l'énoncé.
4. **Naït-Zerrad, Kamal (2001)** — *Grammaire moderne du kabyle, tajerrumt tatrart n teqbaylit*, Éditions Karthala.
   > Référence normative pour la transcription orthographique standard et le traitement des groupes consonantiques au féminin ($ta- \to t-$ vs. $te-$), des féminins invariables en `ta-` et des prépositions à État Libre.
5. **Bouamara, Kamal, Hamek, Boussad, Mahrouche, Mohand-Lounis, Meksem, Zahir, Rabehi, Allaoua & Tidjet, Mustapha (2005 / 2009)** — *Ilugan n tira n tmaziɣt*, Université Abderrahmane Mira de Béjaïa.
   > Référentiel universitaire fondant l'orthographe morphologique standardisée (*Tira tasnimeslant* : `i- → yi-` sans exception devant `CC`, `a- → u-`/`wa-`).
6. **Haut Commissariat à l'Amazighité — HCA (2010 / 2011)** — *Aslugen n tira n tmaziɣt (Harmonisation de la notation usuelle de tamazight)*, actes du colloque de Boumerdès, pp. 116–117 et pp. 226–229.
   > Norme institutionnelle contemporaine (`i- → yi-`, `a- → u-`), accompagnée de la remarque fondamentale (*Tamawt 1*, p. 226) dissociant explicitement la régularité graphique de la prononciation orale naturelle (`[jəCC-]`, `[wəCC-]`).
7. **Ministère de l'Éducation nationale (Algérie)** — *Adlis n tmaziɣt — Aseggas wis kraḍ n ulmud alemmas* (Manuel scolaire officiel de tamazight, 3e année moyenne).
   > Formulation pédagogique explicite de la dissociation graphie/oralité : *« Ad nettaru : yirgazen, yimdanen xas neqqar-d [yergazen], [yemdanen]. »*
8. **Achab, Karim (2003, 2012, 2020)** — *Alternation of state in Berber*, in J. Lecarme (ed.), *Research in Afroasiatic Grammar II* ; *La morphologie du nom en kabyle* ; *Anti-Agreement in Amazigh (Berber) as Genitive Constructions*, *McGill Working Papers in Linguistics* 26(1).
   > Modélisation formelle du statut préfixal de la voyelle initiale nominale et des relations de rection génitive ($n$).
9. **Galand, Lionel (1964, 2002)** — *L'énoncé verbal en berbère* ; *Études de linguistique berbère*, Peeters.
   > Théorisation du nom à l'état d'annexion comme « expansion de référence » explicitant l'affixe personnel verbal.
10. **Mihuc, Sarah (2020)** — *Kabyle noun-initial a and the construct state*, *McGill Working Papers in Linguistics* 26(1).
    > Source directement centrée sur la voyelle initiale nominale et l'état construit ; référence de préférence à Achab (2020) pour la règle du sujet préverbal topicalisé (§4.2.2).
11. **Felice, Lydia (2020)** — *On the Case System of Kabyle*, *McGill Working Papers in Linguistics* 26(1).
    > Analyse du marquage casuel du kabyle en lien avec l'alternance d'état ; utilisée en §1.1 et en arrière-plan de la discussion `Case`/`Definite` (§6).
12. **Belkadi, Aicha (2024)** — *On State and Case in Berber: A Typological Perspective*, in *The Handbook of Berber Linguistics*, Springer.
    > Synthèse typologique récente utile en arrière-plan du §6.
13. **Ben Si Saïd, Samir (2020)** — *La voyelle initiale des noms et l'état d'annexion en kabyle (berbère)*, *Canadian Journal of Linguistics / Revue canadienne de linguistique*.
    > Analyse phonologique (cadre CVCV, Lowenstamm 1996) de l'alternance de la voyelle initiale nominale à l'état d'annexion.
14. **Ben Si Saïd, Samir (2022)** — *Noun formation in Kabyle Berber*, *Journal of African Languages and Linguistics* 43(2), pp. 285 sqq.
    > Référence complémentaire pour la morphologie nominale générale.

---

## 3. Morphophonologie de l'Alternance d'État ($EL \to EA$) et Interface IPA

Dans la quasi-totalité des noms kabyles natifs, le passage de l'État Libre (*Addad ilelli*) à l'État d'Annexion (*Addad amaruz*) s'effectue par une modification de la voyelle initiale (pour les masculins) ou de la voyelle post-initiale (pour les féminins préfixés en $t-$).

*(Note sur les transcriptions IPA : les transcriptions ci-dessous ont été vérifiées avec `orthography2ipa` v7.145.1a2 pour `kab` — marqueur de longueur `ː` pour les géminées, relâchement `[ɪ, ʊ]` des voyelles hautes en syllabe fermée, spirantisation `[β, θ, ð, ðˤ, ç, ʝ]` hors géminées et positions post-sonantes comme `[rɡ]` ou `[lk]`, et allophonie `[ɑ]` au contact des uvulaires/emphatiques vs `[æ]` en contexte neutre.)*

### 3.1 Noms masculins

| Voyelle EL | Environnement phonologique | Mutation `NORM-2010` | Mutation `PHON-CLAS` | Exemples EL (`IPA o2i`) | EA `NORM-2010` | EA `PHON-CLAS` | Prononciation orale attendue (IPA) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`a-`** | Base $a + CC...$ (groupe consonantique ou géminée) | $a- \to \mathbf{u-}$ | $a- \to \mathbf{we-}$ | `axxam` `[ɑχːɑm]`<br>`aslem` `[æsləm]`<br>`aqcic` `[ɑqʃiʃ]` | `uxxam`<br>`uslem`<br>`uqcic` | `wexxam`<br>`weslem`<br>`weqcic` | `[ʊχːɑm]` / `[wəχːɑm]`<br>`[ʊsləm]` / `[wəsləm]`<br>`[ʊqʃiʃ]` / `[wəqʃiʃ]` |
| **`a-`** | Base $a + CVC...$ (consonne simple + voyelle pleine) | $a- \to \mathbf{u-}$ | $a- \to \mathbf{u-}$ | `adrar` `[æðrær]`<br>`afus` `[æfus]` | `udrar`<br>`ufus` | `udrar`<br>`ufus` | `[ʊðrær]`<br>`[ufus]` |
| **`a-`** | Mots courts, racines labiales ou voyelles stables | $a- \to \mathbf{wa-}$ | $a- \to \mathbf{wa-}$ | `aman` `[æmæn]`<br>`awal` `[æwæl]` | `waman`<br>`wawal` | `waman`<br>`wawal` | `[wæmæn]`<br>`[wæwæl]` |
| **`a-`** | Alternance dialectale et lexicale documentée | $a- \to \mathbf{u-}$ (norm.) / `wa-` | $a- \to \mathbf{we-} / \mathbf{u-}$ | `argaz` `[ærɡæz]` | `urgaz` | `wergaz` / `urgaz` | `[ʊrɡæz]` / `[wərɡæz]` |
| **`i-`** | Base $i + CV...$ (syllabe ouverte) | $i- \to \mathbf{yi-}$ | $i- \to \mathbf{yi-}$ | `isem` `[isəm]`<br>`izem` `[izəm]`<br>`iɣallen` `[iʁɑlːən]`<br>`iḍan` `[iðˤɑn]` | `yisem`<br>`yizem`<br>`yiɣallen`<br>`yiḍan` | `yisem`<br>`yizem`<br>`yiɣallen`<br>`yiḍan` | `[jisəm]`<br>`[jizəm]`<br>`[jiʁɑlːən]`<br>`[jiðˤɑn]` |
| **`i-`** | Base $i + CC...$ (groupe consonantique ou géminée) | $i- \to \mathbf{yi-}$ *(invariant en écriture)* | $i- \to \mathbf{ye-}$ *(schwa écrit)* | `ixxamen` `[ɪχːɑmən]`<br>`irgazen` `[ɪrɡæzən]`<br>`ismawen` `[ɪsmæwən]`<br>`isnasen` `[ɪsnæsən]`<br>`irden` `[ɪrðən]` | `yixxamen`<br>`yirgazen`<br>`yismawen`<br>`yisnasen`<br>`yirden` | `yexxamen`<br>`yergazen`<br>`yesmawen`<br>`yesnasen`<br>`yerden` | `[jəχːɑmən]` *(o2i brut : `[jɪχːɑmən]`)*<br>`[jərɡæzən]` *(o2i brut : `[jɪrɡæzən]`)*<br>`[jəsmæwən]` *(o2i brut : `[jɪsmæwən]`)*<br>`[jəsnæsən]` *(o2i brut : `[jɪsnæsən]`)*<br>`[jərðən]` *(o2i brut : `[jɪrðən]`)* |
| **`u-`** | Tous contextes (insertion de `w-`) | $u- \to \mathbf{wu-}$ | $u- \to \mathbf{wu-}$ | `ul` `[ul]`<br>`uccen` `[ʊʃːən]` | `wul`<br>`wuccen` | `wul`<br>`wuccen` | `[wul]`<br>`[wʊʃːən]` |

### 3.2 Noms féminins

Les noms féminins commencent par le morphème discontinu $t-...(-t)$. La mutation d'état affecte la voyelle suivant le $t-$ initial :

| Préfixe EL | Environnement phonologique | Mutation $EL \to EA$ | Exemples EL (`IPA o2i`) | Exemple EA | Prononciation orale attendue (IPA) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ta-`** | `ta + C₁V...` (consonne simple + voyelle ; chute régulière) | $ta- \to \mathbf{t-}$ + consonne | `tamurt` `[θæmʊrθ]`<br>`tameṭṭut` `[θæmətˤːuθ]` | `tmurt`<br>`tmeṭṭut` | `[θmʊrθ]`<br>`[θmətˤːuθ]` |
| **`ta-`** | `ta + C₁C₂...` (géminée ou groupe de consonnes lourd) | $ta- \to \mathbf{te-}$ (maintien du schwa d'appui) | `taqcict` `[θɑqʃɪʃθ]`<br>`tagrest` `[θæʝrəsθ]` | `teqcict`<br>`tegrest` | `[θəqʃɪʃθ]`<br>`[θəʝrəsθ]` |
| **`ti-`** | `ti + C₁V...` (syllabe ouverte ; chute de `i`) | $ti- \to \mathbf{t-}$ | `tilelli` `[θiləlːi]`<br>`tilawin` `[θilæwin]` | `tlelli`<br>`tlawin` *(parfois inv. `tilawin`)* | `[θləlːi]`<br>`[θlæwin]` / `[θilæwin]` |
| **`ti-`** | `ti + C₁C₂...` (groupe consonantique ou géminée) | $ti- \to \mathbf{te-}$ (relâchement en schwa) | `tixxamin` `[θɪχːɑmin]`<br>`tislit` `[θɪsliθ]` | `texxamin`<br>`teslit` | `[θəχːɑmin]`<br>`[θəsliθ]` |
| **`tu-`** | Invariable (stabilité du timbre vocalique $u$) | $tu- \to \mathbf{tu-}$ (invariable) | `tudert` `[θuðərθ]`<br>`tullas` `[θʊlːæs]`<br>`tuga` `[θuʝæ]` | `tudert`<br>`tullas`<br>`tuga` | `[θuðərθ]`<br>`[θʊlːæs]`<br>`[θuʝæ]` |

### 3.3 Noms sans alternance d'état (Invariables)

Les catégories suivantes **ne subissent jamais de mutation d'état** et conservent leur forme unique dans tous les environnements syntaxiques :

1. **Termes de parenté dépourvus de voyelle initiale** :
   * `baba` (père), `yemma` (mère), `gma` (frère), `xali` (oncle maternel), `ɛemmi` (oncle paternel).
   * *Exemple* : *Yusa-d **baba*** (sujet post-verbal en forme identique à la citation).
2. **Noms à initiale consonantique native constante** :
   * `fad` `[fæð]` (soif), `laẓ` `[lɑzˤ]` (faim), `seksu` (couscous).
   * *Exemple* : *Yewwi-t **laẓ***.
3. **Noms à initiale $ta-$ constante sans chute** :
   * `tala` `[θælæ]` (fontaine), `tama` (côté).
   * *Exemple* : *ɣer **tala*** (pas de mutation en `*tla`).
4. **Emprunts récents intégrés avec article arabe figé (`l-`, `ṣ-`, `ṭ-`)** :
   * `lweqt` (temps), `lqahwa` (café), `ṭṭabla` (table), `ssuq` (marché).
   * *Exemple* : *deg **ssuq***, *tasarut n **ṭṭabla***.
5. **Noms féminins invariables en `ta-` (classe lexicalisée, Naït-Zerrad 2001)** :
   * `taddart` `[θædːærθ]` (village), `tafat` `[θæfæθ]` (lumière), `tasa` `[θæsæ]` (foie), `tadimt` (couvercle), `tadla` (petite gerbe), `tasga` (côté/région).
   * Ces noms conservent leur forme d'État Libre à l'identique en contexte d'annexion, **sans aucune mutation de la voyelle initiale**, contrairement à des noms de structure syllabique apparemment comparable comme `tagrest` → `tegrest` (§3.2).
   * *Exemple* : *seg **taddart*** (jamais `*seg teddart`), *deg **tafat*** (jamais `*deg tefat`).
   * **Statut** : `LEXICALISÉ — NON DÉRIVABLE`. Cette liste doit être traitée comme un **lexique fermé à valider et compléter par comptage sur corpus** (voir §8, L05), et non comme le résultat d'une règle productive.

### 3.4 Dualité `NORM-2010` vs. `PHON-CLAS` et interface graphie–phonie

L'écart apparent entre `yixxamen` / `yexxamen` ou `uxxam` / `wexxam` ne correspond pas à deux dialectes différents mais à deux conventions de notation :

1. **Syllabation orale (`i + CV` vs. `i + CC`)** :
   * En syllabe ouverte (`i + CV`), `i` se maintient plein : *izem* → *yizem* `[jizəm]`, *iɣallen* → *yiɣallen* `[jiʁɑlːən]`.
   * En syllabe fermée devant groupe biconsonantique ou géminée (`i + CC`), la voyelle initiale s'affaiblit naturellement en schwa `[ə]` à l'oral (alors qu'une lecture graphémique littérale produit un `[ɪ]` relâché) : *yixxamen* / *yexxamen* → `[jəχːɑmən]`, *yisnasen* / *yesnasen* → `[jəsnæsən]`.
2. **Position officielle des standards modernes (`NORM-2010`)** :
   * L'orthographe standardisée (Bouamara et al. 2005/2009 ; HCA 2010/2011 ; Éducation nationale ; presse APS ; Wikipédia/Wiktionnaire kabyles) écrit systématiquement `yi-` et `u-` afin de garantir une règle morphologique sans exception.
   * Elle précise toutefois explicitement que l'oral reste inchangé (HCA 2010, *Tamawt 1*, p. 226 ; manuel 3e AM : *« Ad nettaru : yirgazen, yimdanen xas neqqar-d [yergazen], [yemdanen] »*).
3. **Conséquence pour `orthography2ipa` et les systèmes G2P** :
   * Vérifié sur `orthography2ipa 7.145.1a2` : lorsqu'un moteur G2P graphémique sans contexte syntaxique reçoit directement `yixxamen` ou `yisnasen`, la règle générique de syllabe fermée produit **`[jɪχːɑmən]`** et **`[jɪsnæsən]`**, alors que les formes `yexxamen` et `yesnasen` produisent la prononciation orale cible **`[jəχːɑmən]`** et **`[jəsnæsən]`**. Un système G2P conforme au profil `G2P-TTS` doit donc projeter `#yiCC-` nominal vers `[jəCC-]` en lecture prioritaire.

### 3.5 Profils de conformité pour les systèmes logiciels et éditoriaux

Tout système, jeu de données, lexique ou pipeline conforme à cette spécification DOIT déclarer son profil :

1. **Profil `NORM-2010` (Génération écrite, édition, enseignement, UI/i18n)** :
   * Produit exclusivement les formes normatives (`yi-`, `u-`/`wa-`, `wu-`, `t-`/`te-`), sans alternance non balisée avec `yeCC-` ou `weCC-`.
2. **Profil `LEX-TOLERANT` (Lexiques, moteurs de recherche, lemmatiseurs, correcteurs)** :
   * Reconnaît à la fois les formes `NORM-2010` (`yisnasen`, `uxxam`) et `PHON-CLAS` (`yesnasen`, `wexxam`) et les rattache au même lemme EL.
   * En mode correcteur configuré sur `NORM-2010`, signale `yeCC-` / `weCC-` comme variante stylistique à normaliser, et non comme mot inexistant.
3. **Profil `G2P-TTS` (Synthèse vocale, transcription IPA, alignement ASR)** :
   * Applique la réduction `[jəCC-]` sur les noms masculins annexés en `#yiCC-`, le relâchement `[ɪ, ʊ]` en syllabe fermée, la spirantisation contextuelle et l'abaissement uvulaire/emphatique `[ɑ]`.
   * En ASR, accepte l'alignement de `[jəCC-]` vers `yiCC-` (sortie normalisée) ou `yeCC-` (transcription fidèle).

---

## 4. Matrice Syntaxique Déterministe

Le choix entre État Libre (*Addad ilelli*) et État d'Annexion (*Addad amaruz*) est **strictement conditionné par la syntaxe de la proposition**. Le schéma suivant résume la distribution complémentaire :

```
                                  RÔLE DU NOM DANS L'ÉNONCÉ
                                              │
                    ┌─────────────────────────┴─────────────────────────┐
                    ▼                                                   ▼
         [ ÉTAT D'ANNEXION (EA) ]                            [ ÉTAT LIBRE (EL) ]
         - Sujet post-verbal (VSO)                           - Objet direct verbal (DO)
         - Régime de préposition (sauf 'ar', 's' dir.,       - Sujet pré-verbal / topicalisé (SVO)
           'qbel', 'mebla', 'amzun d')                       - Prédicat après la copule 'd'
         - Complément du nom avec 'n'                        - Régime des prépositions 'ar', 's' dir.,
         - Complément après numéraux                           'qbel', 'mebla', 'amzun d' (§4.2.4)
         - Après le 'd' de coordination ("et")              - Forme isolée / Vocatif avec 'a'
```

*(Dans les exemples ci-dessous, les formes entre barres obliques `u- / we-` ou `yi- / ye-` indiquent respectivement `NORM-2010 / PHON-CLAS`.)*

### 4.1 Déclencheurs OBLIGATOIRES de l'État d'Annexion (EA)

Toute occurrence d'un nom dans l'un des contextes suivants **doit** porter les traits morphologiques de l'État d'Annexion (`Definite=Red`) :

#### 1. Le sujet lexical post-verbal (Ordre VSO canonique)
Lorsque le sujet lexical suit le verbe dont il est l'argument, il apparaît obligatoirement à l'EA (Galand 1964 ; Chaker 1983 ; Mammeri 1976).
* **Correct** : *Yekcem **u**qcic / **w**eqcic.* / *Tekcem **t**meṭṭut.*
* **Violation IA** : `*Yekcem aqcic.` / `*Tekcem tameṭṭut.`

#### 2. Le complément d'une préposition simple liée
Toutes les prépositions kabyles régissent l'état d'annexion : `deg` (dans), `seg` / `si` (de), `ɣer` (vers), `ɣef` (sur), `fell` (sur), `s` (au moyen de), `ger` (entre), `zdat` (devant), `ddaw` (sous), `nnig` (au-dessus). Font exception : `ar`, `s` en emploi directionnel, `qbel`, `mebla`, `amzun d`, qui régissent l'État Libre (Naït-Zerrad 2001 : 54 ; Mammeri 1990 : 93 — voir §4.2.4).
* **Correct** : *deg **u**xxam / **w**exxam*, *ɣer **t**murt*, *seg **y**isariwen*, *s **w**uzzal*.
* **Violation IA** : `*deg axxam`, `*ɣer tamurt`, `*s uzzal`.

#### 3. Le complément déterminatif d'un nom relié par `n` (Génitif)
Le second terme d'un syntagme nominal génitif introduit par la particule de relation $n$ est obligatoirement à l'EA (Achab 2003, 2020).
* **Correct** : *axxam n **u**rgaz / **w**ergaz*, *tasarut n **t**burt*, *aman n **w**anẓar*.
* **Violation IA** : `*axxam n argaz`, `*tasarut n tabburt`.

#### 4. Le complément quantifié après un nom de nombre (Cardinaux)
* Directement après les nombres 1 et 2 : *sin **w**ussan* (deux jours), *snat **n t**lawin* (deux femmes).
* Après les cardinaux supérieurs reliés par la préposition $n$ : *tlata n **w**ussan* (trois jours), *semmus n **y**irgazen / **y**ergazen* (cinq hommes).
* **Violation IA** : `*sin ussan`, `*tlata n ussan`.

#### 5. Après la particule de coordination `d` (« et », « avec »)
Le nom coordonné à un premier constituant via la conjonction `d` se met obligatoirement à l'EA (Chaker 1983).
* **Correct** : *argaz d **u**mcic-is / **w**emcic-is* (l'homme et son chat), *nekk d **t**meṭṭut-iw* (moi et ma femme).
* **Violation IA** : `*argaz d amcic-is`, `*nekk d tameṭṭut-iw`.

---

### 4.2 Déclencheurs OBLIGATOIRES de l'État Libre (EL)

Toute occurrence d'un nom dans l'un des contextes suivants **doit** conserver sa voyelle d'État Libre (`Definite=Ind`) :

#### 1. Le complément d'objet direct du verbe (Accusatif)
L'objet direct verbal n'est jamais à l'état d'annexion, quelle que soit sa position par rapport au verbe.
* **Correct** : *Iwala **a**qcic.* (Il a vu le garçon) / *Yečča **a**ɣrum.* (Il a mangé le pain).
* **Violation IA** : `*Iwala uqcic.` / `*Iwala weqcic.` (Confusion fatale entre sujet et objet).

#### 2. Le sujet pré-verbal topicalisé (Ordre SVO ou clivée)
Lorsque le sujet est placé avant le verbe pour des raisons discursives ou dans une clivée, il est à l'État Libre (Mammeri 1976 ; Mihuc 2020).
* **Correct** : ***A**qcic yekcem.* / *D **a**rgaz i d-yusan.*
* **Violation IA** : `*Uqcic yekcem.` / `*Weqcic yekcem.` / `*D urgaz i d-yusan.`

#### 3. Le prédicat après la copule ascriptive `d`
Dans les prédications non-verbales d'identification ou d'ascription introduites par la copule `d` (Mettouchi 2017), le nom attribut est obligatoirement à l'EL.
* **Correct** : *D **a**qcic.* (C'est un garçon) / *D **t**ameṭṭut.* (C'est une femme).
* **Violation IA** : `*D uqcic.` / `*D weqcic.` (Agrammatical au sens de « c'est un garçon »).

#### 4. Les prépositions régissant l'État Libre (`ar`, `s` directionnel, et autres)
Confirmées par deux sources primaires paginées :

> **Naït-Zerrad (2001 : 54)** : *« toutes les prépositions – excepté **s** « vers » et **ar** « jusqu'à » – sont suivies de l'état d'annexion »*.

> **Mammeri (1990 : 93)** : *« kra n tenzaɣ sselkament ilelli : s (n tnila) id yettilin sdat n teɣri, ar (armi), qbel, mebla, amzun d... »* — « certaines prépositions régissent l'état libre : *s* directionnel (devant voyelle), *ar* (jusqu'à), *qbel* (avant), *mebla* (sans), *amzun d* (comme si)... ».

Liste normative des prépositions à État Libre :
* `ar` (« jusqu'à »)
* `s` en emploi **directionnel** uniquement (« vers » ; à distinguer de `s` instrumental « au moyen de », qui régit l'EA — §4.1.2)
* `qbel` (« avant »)
* `mebla` (« sans »)
* `amzun d` (« comme si »)

* **Correct** : *ar **t**ameddit* (jusqu'au soir), *kecmen-d **s** axxam* (ils sont entrés [en direction de] la maison — `s` directionnel).
* **Violation IA** : `*ar tmeddit`, `*kecmen-d s uxxam` / `*kecmen-d s wexxam` (si `s` est bien en emploi directionnel).

#### 5. La forme d'isolation, de citation et le vocatif
Le mot cité de manière isolée ou précédé de l'interpellation vocative `a` est obligatoirement à l'EL.
* **Correct** : *A **a**qcic !* / *A **t**aqcict !*
* **Violation IA** : `*A uqcic !` / `*A weqcic !`

---

## 5. La Règle de Désambiguïsation de l'Homographe `d`

La particule `d` est la source de la majorité des erreurs d'analyse syntaxique automatique en kabyle. L'état du nom subséquent permet une **désambiguïsation fonctionnelle stricte** :

| Morphème de surface | Catégorie UPOS | Valeur sémantique | État du nom gouverné | Exemple CoNLL-U |
| :--- | :--- | :--- | :--- | :--- |
| **`d` (copule)** | `AUX` (`PartType=Cop`) | Prédication ascriptive : *« c'est », « est »* | **ÉTAT LIBRE (`Definite=Ind`)** | `D aqcic.`<br>*(C'est un garçon)* |
| **`d` (coordinateur)** | `CCONJ` | Conjonction : *« et », « avec »* | **ÉTAT D'ANNEXION (`Definite=Red`)** | `Argaz d uqcic.` / `Argaz d weqcic.`<br>*(L'homme et le garçon)* |

### Règle d'or algorithmique pour les parseurs et linters :
$$\text{Si } [d] + \text{Nom}[Definite=Ind] \implies [d] = \text{\textbf{AUX (copule ascriptive)}}$$
$$\text{Si } [d] + \text{Nom}[Definite=Red] \implies [d] = \text{\textbf{CCONJ (coordination)}}$$

---

## 6. Formalisation dans Universal Dependencies (UD)

En accord avec la révision v0.7 de la *Spécification Kabyle Universal Dependencies* (Mokraoui, 2026), la gestion de l'état nominal est formalisée comme suit :

### 6.1 Features morphologiques (`FEATS`)
* Le trait standard UD **`Definite`** (et non une feature `State` inexistante — voir §1.2) est obligatoirement renseigné sur tout `NOUN`, `ADJ` ou `PROPN` susceptible d'alternance :
  * `Definite=Ind` : État Libre (*Addad ilelli*) — valeur réutilisée par approximation (voir L07).
  * `Definite=Red` : État d'Annexion (*Addad amaruz*), valeur officiellement documentée pour la construct state sémitique.
* Le trait `Case` est articulé avec `Definite` :
  * Sujet post-verbal : `Case=Nom|Definite=Red`
  * Sujet pré-verbal / topicalisé : `Case=Nom|Definite=Ind`
  * Objet direct : `Case=Acc|Definite=Ind`
  * Régime prépositionnel oblique : `Case=Dat|Definite=Red` ou `Case=Acc|Definite=Red`

### 6.2 Exemples d'annotation CoNLL-U

*(Les exemples ci-dessous illustrent le profil `NORM-2010` ; sous `PHON-CLAS`, `uqcic`, `uxxam`, `urgaz` apparaissent respectivement `weqcic`, `wexxam`, `wergaz` avec le même lemme et les mêmes traits UD.)*

#### Exemple 1 : VSO canonique (Sujet post-verbal à l'EA vs. Objet direct à l'EL)
```conllu
# sent_id = state-vso-001
# text = Yečča uqcic aɣrum.
1   Yečča   ečč     VERB   _   Gender=Masc|Mood=Ind|Number=Sing|Person=3|Tense=Past|VerbForm=Fin   0   root   _   _
2   uqcic   aqcic   NOUN   _   Gender=Masc|Number=Sing|Case=Nom|Definite=Red                          1   nsubj  _   _
3   aɣrum   aɣrum   NOUN   _   Gender=Masc|Number=Sing|Case=Acc|Definite=Ind                           1   obj    _   _
4   .       .       PUNCT  _   _                                                                    1   punct  _   _
```

#### Exemple 2 : Régime prépositionnel à l'EA
```conllu
# sent_id = state-prep-002
# text = Yekcem ɣer uxxam.
1   Yekcem  ekcem   VERB   _   Gender=Masc|Number=Sing|Person=3|Tense=Past|VerbForm=Fin   0   root   _   _
2   ɣer     ɣer     ADP    _   _                                                           3   case   _   _
3   uxxam   axxam   NOUN   _   Gender=Masc|Number=Sing|Case=Acc|Definite=Red                 1   obl    _   _
4   .       .       PUNCT  _   _                                                           1   punct  _   _
```

#### Exemple 3 : Désambiguïsation de la copule `d` (+ EL)
```conllu
# sent_id = state-cop-003
# text = D argaz.
1   D       d       AUX    _   PartType=Cop                        2   cop    _   _
2   argaz   argaz   NOUN   _   Gender=Masc|Number=Sing|Definite=Ind   0   root   _   _
3   .       .       PUNCT  _   _                                   2   punct  _   _
```

#### Exemple 4 : Désambiguïsation du coordinateur `d` (+ EA)
```conllu
# sent_id = state-coord-004
# text = Yusa-d urgaz d uqcic.
1   Yusa    as      VERB   _   Gender=Masc|Mood=Ind|Number=Sing|Person=3|Tense=Past|VerbForm=Fin   0   root   _   _
2   -d      d       PART   _   _                                                                    1   advmod _   _
3   urgaz   argaz   NOUN   _   Gender=Masc|Number=Sing|Case=Nom|Definite=Red                          1   nsubj  _   _
4   d       d       CCONJ  _   _                                                                    5   cc     _   _
5   uqcic   aqcic   NOUN   _   Gender=Masc|Number=Sing|Case=Nom|Definite=Red                          3   conj   _   _
6   .       .       PUNCT  _   _                                                                    1   punct  _   _
```

---

## 7. Jeu de Test Obligatoire, Paires Minimales et Barrières de Qualité (CI/CD)

### 7.1 Suite de tests unitaires (`TS01–TS20`)

| ID | Phrase valide (`NORM-2010` / `PHON-CLAS`) | Forme erronée (Hallucination bloquée) | Phénomène testé | Règle violée |
| :--- | :--- | :--- | :--- | :--- |
| **TS01** | `Yekcem uqcic.` / `Yekcem weqcic.` | `*Yekcem aqcic.` | Sujet post-verbal (VSO) | Le sujet postposé doit porter `Definite=Red` |
| **TS02** | `Aqcic yekcem.` | `*Uqcic yekcem.` / `*Weqcic yekcem.` | Sujet pré-verbal (SVO) | Le sujet antéposé doit porter `Definite=Ind` |
| **TS03** | `Iwala uqcic amcic.` / `Iwala weqcic amcic.` | `*Iwala uqcic umcic.` / `*Iwala weqcic wemcic.` | Objet direct (Accusatif) | L'objet direct doit porter `Definite=Ind` |
| **TS04** | `Iwala uqcic amcic.` / `Iwala weqcic amcic.` | `*Iwala aqcic amcic.` | Contraste Sujet vs. Objet | Le sujet VSO doit porter `Definite=Red`, l'objet `Definite=Ind` |
| **TS05** | `Yekcem ɣer uxxam.` / `Yekcem ɣer wexxam.` | `*Yekcem ɣer axxam.` | Préposition `ɣer` | Régime prépositionnel obligatoirement en `Definite=Red` |
| **TS06** | `Seg tmurt ɣer temdint.` | `*Seg tamurt ɣer temdint.` | Prépositions `seg` / `ɣer` | Chute de voyelle féminine obligatoire en `Definite=Red` |
| **TS07** | `Ar tameddit.` | `*Ar tmeddit.` | Préposition `ar` | La préposition `ar` exige `Definite=Ind` (Naït-Zerrad 2001:54 ; Mammeri 1990:93) |
| **TS08** | `Axxam n urgaz.` / `Axxam n wergaz.` | `*Axxam n argaz.` | Complément du nom avec `n` | Régime génitif obligatoirement en `Definite=Red` |
| **TS09** | `Sin wussan.` | `*Sin ussan.` | Numéral cardinal direct | Quantifié post-numéral obligatoirement en `Definite=Red` |
| **TS10** | `Tlata n wussan.` | `*Tlata n ussan.` | Numéral cardinal avec relateur `n` | Expansion quantifiée obligatoirement en `Definite=Red` |
| **TS11** | `D argaz.` | `*D urgaz.` / `*D wergaz.` | Copule ascriptive `d` | La copule `d` exige rigoureusement `Definite=Ind` |
| **TS12** | `Argaz d uqcic.` / `Argaz d weqcic.` | `*Argaz d aqcic.` | Coordination `d` | Le coordonné post-`d` exige rigoureusement `Definite=Red` |
| **TS13** | `A aqcic !` | `*A uqcic !` / `*A weqcic !` | Vocatif avec interpellation `a` | L'interpellation vocative exige `Definite=Ind` |
| **TS14** | `Yusa-d baba.` | `*Yusa-d wbaba.` | Invariable (nom de parenté) | Pas de mutation sur les termes de parenté nus |
| **TS15** | `Deg lweqt-nni.` | `*Deg welweqt-nni.` | Invariable (emprunt avec article) | Pas de mutation sur les emprunts figés en `l-` |
| **TS16** | `Yusa-d si taddart.` | `*Yusa-d si teddart.` | Invariable (classe lexicalisée Naït-Zerrad) | `taddart`, `tafat`, `tasa`, `tadla`, `tadimt`, `tasga` ne mutent jamais après préposition |
| **TS17** | `Aṭas n yisnasen.` *(NORM-2010)* | `*Aṭas n isnasen.` | Norme `iCC-` (`NORM-2010`) | Sous `NORM-2010`, `isnasen` prend obligatoirement `yi-` |
| **TS18** | `yixxamen` $\to$ `[jəχːɑmən]` *(G2P-TTS)* | `*[jɪχːɑmən]` / `*[jiχːɑmən]` | Réduction orale `#yiCC-` | La voyelle fermée devant `CC` se réalise `[ə]` à l'oral |
| **TS19** | `yisnasen` / `yesnasen` $\to$ lemme `asnas` | *(échec sur `yesnasen`)* | Tolérance lexicale (`LEX-TOLERANT`) | Les deux variantes doivent converger vers le même lemme |
| **TS20** | `seg tixxamin` $\to$ `seg texxamin` `[θəχːɑmin]` | `*seg txamin` | Féminin `ti + CC` | Maintien du schwa d'appui `te-` devant groupe consonantique/géminée |

### 7.2 Barrières de qualité

| Barrière | Règle | Sévérité |
| :--- | :--- | :--- |
| `STATE_TRIGGER_CHECK` | Tout nom variable en contexte déclencheur (sujet postposé, prépositions d'annexion, génitif `n`, numéraux, `d` coordinatif) doit être à l'état d'annexion (`Definite=Red`). | `erreur` |
| `STATE_EXCLUSION_CHECK` | Tout nom en objet direct, sujet préverbal, prédicat après `d`, directionnel après `s`, après `ar`/`qbel`/`mebla`/`amzun d`, ou au vocatif doit rester à l'état libre (`Definite=Ind`). | `erreur` |
| `NORM_I_PREFIX` | Sous le profil `NORM-2010`, tout nom masculin en `i-` prend `yi-` à l'état d'annexion, sans substitution par `ye-`. | `erreur` |
| `FEM_I_SYLLABLE_SPLIT` | Un nom féminin en `ti-` doit perdre sa voyelle (`t-`) devant `CV` (*tilelli → tlelli* `[θləlːi]`) et passer à `te-` devant `CC` (*tixxamin → texxamin* `[θəχːɑmin]`). | `erreur` |
| `OPEN_SYLLABLE_I` | Un nom masculin de schéma `i + CV` (*yizem*, *yiɣallen*) ne doit jamais s'écrire ni se prononcer avec `ye-` (`*yezem`, `*[jəzəm]`). | `erreur` |
| `G2P_CLOSED_SCHWA` | Sous `G2P-TTS`, un nom masculin annexé écrit `yiCC-` (*yixxamen*, *yirgazen*, *yisnasen*) doit recevoir `[jəCC-]` en lecture orale prioritaire plutôt que `[jɪCC-]` ou `[jiCC-]`. | `avertissement` |
| `LEMMATIZER_DUAL_ACCEPT` | Sous `LEX-TOLERANT`, les paires (`yiCC-` / `yeCC-`) et (`uCC-` / `weCC-`) doivent pointer vers le même lemme d'état libre. | `erreur` |
| `VERB_NOUN_DISAMBIGUATION` | Un analyseur POS ne doit pas confondre un nom annexé en `yeCC-` (*yesnasen*) avec une forme verbale à préfixe `ye-` (*yesnes*). | `erreur` |
| `PROFILE_CONSISTENCY` | Un même jeu de données ou document normé ne doit pas mélanger silencieusement les profils `NORM-2010` et `PHON-CLAS` sans déclaration explicite. | `avertissement` |
| `INVARIANT_PRESERVATION` | Les invariables (`tu-`, parenté, initiale consonantique, emprunts en `l-`, classe `taddart`/`tafat`...) ne doivent subir aucune mutation d'état. | `erreur` |

---

## 8. Limites Connues et Feuille de Route

| ID | Phénomène | Statut | Solution préconisée |
| :--- | :--- | :--- | :--- |
| **L01** | **Alternance libre $urgaz / wergaz$ et $uxxam / wexxam$** | Documenté | Séparés en profils `NORM-2010` (`urgaz`, `uxxam`) vs `PHON-CLAS` (`wergaz`, `wexxam`), pointant vers le même lemme sous `LEX-TOLERANT`. |
| **L02** | **Adjectifs qualificatifs épithètes** | Partiel | Préciser les règles d'accord d'état : l'adjectif épithète suit généralement l'état du nom qu'il qualifie (*argaz ameqqran* vs *urgaz umeqqran* / *wergaz umeqqran*). |
| **L03** | **Degré d'intégration des emprunts** | Conventionnel | Classifier la frontière exacte entre emprunts intégrés mutables (*ṭṭabla* $\to$ *n ṭṭabla*, néologismes *asnas* $\to$ *yisnasen*) et emprunts récents traités en `X`. |
| **L04** | **Collision acoustique avec préposition $s$** | Phonologique | Traiter la fusion graphique et le sandhi $s + w- \to [f]$ ou $[sw]$ dans une spec G2P dédiée. |
| **L05** | **Classe des féminins invariables en `ta-`** (§3.3.5 : `taddart`, `tafat`, `tasa`, `tadla`, `tadimt`, `tasga`) | Documenté (Naït-Zerrad 2001), non dérivable par règle | Interroger le corpus de 700k phrases pour chaque lemme dans les contextes `deg/seg/ɣer/s + N` afin de mesurer le taux réel de non-mutation et repérer d'éventuels lemmes supplémentaires de la même classe. |
| **L06** | **Prépositions régissant l'État Libre** (§4.2.4 : `ar`, `s` directionnel, `qbel`, `mebla`, `amzun d`) | `RÉSOLU (v0.2)` — confirmé par Naït-Zerrad (2001:54) et Mammeri (1990:93) | Vérifier sur corpus la fréquence de chaque préposition et la distinction `s` directionnel / `s` instrumental. Statut de l'exemple `ar azekka` (adverbe figé ?) toujours à trancher. |
| **L07** | **`Definite=Ind` comme approximation de l'État Libre** (§1.2, §6.1) | Reconnu comme imparfait | Documenter cette réserve dans une future proposition de feature spécifique aux langues berbères auprès du consortium UD. |
| **L07bis** | **Édition « Mammeri (1990 : 93) »** citée en §4.2.4 | Non identifiée précisément | Vérifier s'il s'agit d'une réédition, d'un tirage distinct de Mammeri (1976) ou d'un autre ouvrage avant la v0.4. |
| **L08** | **Désambiguïsation nominale `#yiCC-` en G2P sans POS amont** | Ouvert (`v0.3`) | Un convertisseur purement lexical générant `[jɪCC-]` par défaut sur `#yiCC-` (comme `orthography2ipa 7.145.1a2`) nécessite soit un étiquetage POS amont, soit un candidat lattice `[jəCC-]` prioritaire pour les substantifs pluriels. |
| **L09** | **Néologismes en `iCC-` appris par l'écrit** | À mesurer (`v0.3`) | Évaluer empiriquement si certains locuteurs scolarisés prononcent `[jɪCC-]` sous l'influence de l'écrit sur les néologismes récents (informatique, droit). |

---

## Références

1. **Achab, Karim** (2003). *Alternation of state in Berber*. In Jacqueline Lecarme (ed.), *Research in Afroasiatic Grammar II*. Amsterdam: John Benjamins, pp. 1–18.
2. **Achab, Karim** (2012). *La morphologie du nom en kabyle*. Paris: L'Harmattan.
3. **Achab, Karim** (2020). *Anti-Agreement in Amazigh (Berber) as Genitive Constructions*. *McGill Working Papers in Linguistics*, 26(1).
4. **Belkadi, Aicha** (2024). *On State and Case in Berber: A Typological Perspective*. In *The Handbook of Berber Linguistics*. Berlin: Springer.
5. **Ben Si Saïd, Samir** (2020). *La voyelle initiale des noms et l'état d'annexion en kabyle (berbère)*. *Canadian Journal of Linguistics / Revue canadienne de linguistique*.
6. **Ben Si Saïd, Samir** (2022). *Noun formation in Kabyle Berber*. *Journal of African Languages and Linguistics*, 43(2), pp. 285 sqq.
7. **Bouamara, Kamal, Hamek, Boussad, Mahrouche, Mohand-Lounis, Meksem, Zahir, Rabehi, Allaoua & Tidjet, Mustapha** (2005 / 2009). *Ilugan n tira n tmaziɣt*. Université Abderrahmane Mira de Béjaïa.
8. **Chaker, Salem** (1983). *Un parler berbère d'Algérie (Kabylie) : syntaxe*. Thèse de doctorat d'État, Université de Provence.
9. **Chaker, Salem** (1988). *Annexion (État d', linguistique)*. In *Encyclopédie berbère*, fascicule V, Aix-en-Provence: Édisud, pp. 686–695.
10. **Chaker, Salem** (1995). *Linguistique berbère : études de syntaxe et de diachronie*. Paris/Louvain: Peeters.
11. **Felice, Lydia** (2020). *On the Case System of Kabyle*. *McGill Working Papers in Linguistics*, 26(1).
12. **Galand, Lionel** (1964). *L'énoncé verbal en berbère*. *Cahiers Ferdinand de Saussure*, 21, pp. 33–53.
13. **Galand, Lionel** (2002). *Études de linguistique berbère*. Louvain/Paris: Peeters.
14. **Haut Commissariat à l'Amazighité (HCA)** (2010 / 2011). *Aslugen n tira n tmaziɣt (Harmonisation de la notation usuelle de tamazight)*. Actes du colloque de Boumerdès, pp. 116–117, 226–229.
15. **Mammeri, Mouloud** (1976). *Tajeṛṛumt n tmaziɣt (tantala taqbaylit)*. Paris: Maspero.
16. **Mammeri, Mouloud** (1990). *[Édition ou tirage non identifié précisément — p. 93 citée via source secondaire (thèse, Univ. Abderrahmane Mira de Béjaïa) ; à vérifier avant la v0.4, voir §8 L07bis]*.
17. **Mettouchi, Amina & Frajzyngier, Zygmunt** (2013). *A previously unrecognized typological category: The state distinction in Kabyle (Berber)*. *Linguistic Typology*, 17(1), pp. 1–30.
18. **Mettouchi, Amina** (2017). *Predication in Kabyle (Berber), KAB*. In Mettouchi, Frajzyngier & Chanard (eds), *Corpus-based cross-linguistic studies on Predication* (CorTypo).
19. **Mihuc, Sarah** (2020). *Kabyle noun-initial a and the construct state*. *McGill Working Papers in Linguistics*, 26(1).
20. **Ministère de l'Éducation nationale (Algérie)**. *Adlis n tmaziɣt — Aseggas wis kraḍ n ulmud alemmas* (Manuel scolaire officiel de tamazight, 3e année moyenne).
21. **Mokraoui, Athmane (boffire)** (2026). *Spécification du Tokenizer Morphologique pour le Kabyle (Taqbaylit)*, v0.3-draft.
22. **Mokraoui, Athmane (boffire)** (2026). *Spécification Kabyle Universal Dependencies (UD)*, v0.7.
23. **Naït-Zerrad, Kamal** (2001). *Grammaire moderne du kabyle, tajerrumt tatrart n teqbaylit*. Paris: Éditions Karthala.
24. **Saad-Buzefran, Samiya** (1996). *Amawal n tsenselkimt : Tafransist - Taglizit - Tamaziɣt*. Paris: L'Harmattan.
