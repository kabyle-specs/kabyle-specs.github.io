# L'état d'annexion (addad amaruz) en kabyle (Taqbaylit) : spécification morphologique, conventions orthographiques et interface graphie-phonie

**Auteurs :** Proposition communautaire (*kabyle-specs*) — synthèse normative, morphophonologique et computationnelle  
**Date :** 4 décembre 2026  
**Version :** 2026-12-04  
**Cible :** Linguistes computationnels, développeurs NLP/TTS/ASR, ingénieurs i18n/l10n, éditeurs, lexicographes, concepteurs d'outils éducatifs et annotateurs de corpus  

---

## Résumé

En kabyle (Taqbaylit, code ISO 639-3 `kab`), la catégorie grammaticale de l'état (*addad*) oppose une forme de citation dite **état libre** (*addad ilelli*) à une forme contextuelle dite **état d'annexion** (*addad amaruz*), marquée à l'initiale de la plupart des noms commençant par une voyelle (`a-`, `i-`, `u-` ; `ta-`, `ti-`).  

Ce document établit la spécification standard de l'état d'annexion pour le kabyle : les contextes syntaxiques qui le déclenchent ou l'excluent, les règles morphologiques de formation selon le genre et le schème syllabique, l'articulation entre l'orthographe morphologique normative (`yi-`, `u-`) et la réalisation phonétique ou orthographe classique (`ye-`, `we-`), ainsi que les profils de conformité et barrières de qualité destinés aux systèmes logiciels, corpus et publications.

**Mots-clés :** kabyle, taqbaylit, état d'annexion, addad amaruz, addad ilelli, morphologie nominale, IPA, tira tasnimeslant, tira tamsislant, barrières de qualité

---

## État

`draft` — non encore discuté ni adopté. Corrections et vérification par locuteur natif bienvenues.

---

## Motivation

L'état d'annexion constitue l'un des pivots grammaticaux les plus fréquents du kabyle, mais son traitement dans les outils numériques et les chaînes éditoriales souffre de quatre défauts récurrents :

1. **Confusion des contextes syntaxiques** : traitement uniforme de prépositions homographes qui gouvernent tantôt l'annexion, tantôt l'état libre (ex. `d` coordinatif vs. `d` prédicatif ; `s` instrumental vs. `s` directionnel).
2. **Conflit entre norme écrite et oralité** : rejet mutuel entre la graphie morphologique moderne (`yixxamen`, `yisnasen`, `uxxam`, `urgaz`) et la graphie phonétique classique (`yexxamen`, `yesnasen`, `wexxam`, `wergaz`), alors que les deux traditions sont massivement attestées dans les corpus.
3. **Erreur de génération vocale (G2P / TTS)** : lecture littérale `[jɪ-]` ou `[ji-]` des séquences écrites `yiCC-` (ex. `*[jɪχːɑmən]` ou `*[jiχːɑmən]` au lieu de `[jəχːɑmən]`), produisant une prononciation non conforme à l'usage oral naturel.
4. **Silence des analyseurs et moteurs de recherche** : échec de lemmatisation lorsque les variantes orthographiques historiques (`yesnasen`, `yergazen`, `wexxam`) ne sont pas rattachées au même lemme que les formes normatives (`yisnasen`, `yirgazen`, `uxxam`).

Cette spécification fixe un cadre unique permettant aux implémentations de séparer clairement **syntaxe**, **norme graphique**, **tolérance lexicale** et **réalisation phonologique**.

---

## Périmètre

### Dans le périmètre
* Les noms kabyles variables en état (masculins en `a-`, `i-`, `u-` ; féminins en `ta-`, `ti-`) ainsi que les classes invariables (*irmeskilen n waddad*).
* Les contextes syntaxiques déclencheurs et non déclencheurs en phrase kabyle standard.
* La normalisation des profils écrits, l'indexation lexicographique/NLP et la conversion graphème-phonème (G2P/IPA) des formes annexées.

### Hors périmètre
* Les dialectes amazighs hors domaine kabyle (ex. parlers touaregs, chleuh, rifain ou chaoui ayant d'autres réalisations ou pertes de semi-voyelle).
* Les assimilations consonantiques inter-mots en chaîne parlée rapide (ex. *n wergaz* réalisé `[ɡːwərɡæz]`, *deg yexxamen* réalisé `[dəɡːəχːɑmən]`).
* Les toponymes, anthroponymes et locutions figées dont l'état initial est lexicalisé hors productivité syntaxique.

---

## Spécification

### 1. Contextes syntaxiques : déclencheurs et exclusions

Un nom variable prend obligatoirement l'**état d'annexion** (*addad amaruz*) dans les quatre positions suivantes :

1. **Sujet lexical postposé au verbe** (*asemmād imsegzi*) :
   * *Yusa-d urgaz.* (« L'homme est venu. »)
   * *Iḍher-d yitri.* (« L'étoile est apparue. »)
2. **Complément d'une préposition gouvernant l'annexion** :
   * Notamment : `n`, `deg` (`di`), `i`, `s` (instrumental/moyen), `d` (coordination/accompagnement), `akked`, `ɣef`, `ɣer`, `seg`, `gar`, `am`, `ddaw`, `nnig`, `deffir`, `sdat`, `sdaxel`, `sdeffir`, `seddaw`, `sennig`, `sɣur`.
   * *Axxam n yidles*, *deg yixxamen*, *yedda d umeddakel-is*, *s ufus*.
3. **Complément d'un numéral (à partir de 2) ou d'un quantificateur** (avec ou sans `n` explicite) :
   * *Sin wudmawen*, *xemsa n yixxamen*, *aṭas n yisnasen*.
4. **Complément des morphèmes nominaux de relation/possession** (`bu`, `mm`, `at`, `sut`) :
   * *At uxxam / At wexxam*, *Bu tcacit*, *Mm umendil*.

#### Exclusions critiques (état libre obligatoire)
Un nom reste à l'**état libre** (*addad ilelli*) dans les cas suivants, même lorsqu'il suit un mot grammatical :
* **Complément d'objet direct** : *Yečča aɣrum* (jamais `*uɣrum`).
* **Prédicat nominal après la particule prédicative `d`** : *D argaz*, *D isnasen* (à distinguer de `d` coordinatif « avec, et » qui exige l'annexion : *argaz d urgaz*).
* **Complément directionnel après `s` (« vers »)** : *Yerza-d s axxam-is* (à distinguer de `s` instrumental « au moyen de » : *s ufus*).
* **Prépositions régissant l'état libre** : `ar` / `al` (« jusqu'à », *ar asif*), `mebla` / `melba` (« sans », *mebla idrimen*), `war` (« sans », *war awal*).
* **Position thématisée (antéposée) en tête d'énoncé** : *Argaz-nni, yusa-d.*

---

### 2. Règles morphologiques de la norme écrite moderne (*Tira tasnimeslant*)

Selon le consensus académique et institutionnel contemporain (Bouamara et al. 2005/2009 ; HCA *Aslugen* 2010/2011 ; manuels scolaires algériens), la forme écrite normative privilégie la régularité morphologique :

#### 2.1 Noms masculins

| Voyelle initiale (`addad ilelli`) | Règle normative (`addad amaruz`) | Exemples (`ilelli → amaruz`) | Remarques |
| :--- | :--- | :--- | :--- |
| **`i-`** | **`i- → yi-`** (invariable en écriture normative) | *izem → yizem*, *idis → yidis*, *iɣallen → yiɣallen*, *irgazen → yirgazen*, *ixxamen → yixxamen*, *ismawen → yismawen*, *isnasen → yisnasen* | S'applique quel que soit le nombre de consonnes suivant `i-`. |
| **`a-`** (type 1 : alternance vocalique) | **`a- → u-`** | *afus → ufus*, *amaziɣ → umaziɣ*, *axxam → uxxam*, *argaz → urgaz*, *amergu → umergu* | Forme normative unique pour les noms à chute/contraction vocalique. |
| **`a-`** (type 2 : maintien avec `w-`) | **`a- → wa-`** | *awal → wawal*, *asif → wasif*, *aman → waman*, *akal → wakal*, *addal → waddal* | Concerne notamment des noms courts, collectifs ou à radical particulier. |
| **`u-`** | **`u- → wu-`** | *ul → wul*, *udem → wudem*, *uccen → wuccen*, *ussan → wussan*, *ungalen → wungalen* | Préfixation systématique de `w-`. |

#### 2.2 Noms féminins

Contrairement au masculin en `i-`, la norme écrite moderne distingue ici la structure syllabique (`C₁V` vs. `C₁C₂`) :

| Préfixe (`addad ilelli`) | Contexte consonantique | Règle normative (`addad amaruz`) | Exemples (`ilelli → amaruz`) |
| :--- | :--- | :--- | :--- |
| **`ta-`** | `ta + C₁V...` (syllabe ouverte) | **`ta- → t-`** (chute de `a`) | *tamurt → tmurt*, *tameṭṭut → tmeṭṭut*, *talaba → tlaba* |
| **`ta-`** | `ta + C₁C₂...` (groupe consonantique / géminée) | **`ta- → te-`** (maintien du schwa `e`) | *tamɣart → temɣart*, *taqcict → teqcict*, *taɣrast → teɣrast* |
| **`ti-`** | `ti + C₁V...` (syllabe ouverte) | **`ti- → t-`** (chute de `i`) | *tilelli → tlelli*, *tirugza → trugza*, *tisekrin → tsekrin*, *tifunasin → tfunasin* |
| **`ti-`** | `ti + C₁C₂...` (groupe consonantique / géminée) | **`ti- → te-`** (maintien du schwa `e`) | *timɣarin → temɣarin*, *tiqcicin → teqcicin*, *tixxamin → texxamin* |

#### 2.3 Noms invariables (*Irmeskilen n waddad*)
Restent morphologiquement inchangés à l'état d'annexion :
* Les noms féminins commençant par **`tu-`** (*tudert*, *tuddar*, *tuget*, *tuzzar*).
* Les noms masculins commençant par une **consonne** (*fad*, *laẓ*, *lḥeqq*, *zzher*, y compris la majorité des emprunts non intégrés par voyelle prothétique).
* Certains noms féminins courts ou figés (*tala*, *taluft*, *tamemt*, *tizi*).

---

### 3. Interface graphie-phonie et tradition *Tira tamsislant*

La divergence principale entre la norme moderne et l'usage oral ou classique porte sur les **noms masculins à groupe consonantique initial (`iCC-` et `aCC-`)** :

1. **Réalisation phonétique réelle (`iCC-`)** :
   * Lorsque `i-` est suivi d'une consonne simple en syllabe ouverte (`iCV`), la voyelle reste pleine : `[jizəm]` (*yizem*), `[jiʁɑlːən]` (*yiɣallen*).
   * Lorsque `i-` est suivi d'un groupe biconsonantique ou d'une consonne géminée (`iCC`), la fermeture syllabique réduit la voyelle initiale à un schwa `[ə]` à l'oral (alors qu'une lecture graphémique littérale produirait un `[ɪ]` relâché) :
     * *ixxamen* (`[ɪχːɑmən]`) → `[jəχːɑmən]`
     * *irgazen* (`[ɪrɡæzən]`) → `[jərɡæzən]`
     * *ismawen* (`[ɪsmæwən]`) → `[jəsmæwən]`
     * *isnasen* (`[ɪsnæsən]`) → `[jəsnæsən]`
2. **Réalisation phonétique réelle (`aCC-`)** :
   * Un nom comme *axxam* (`[ɑχːɑm]`) ou *argaz* (`[ærɡæz]`) se réalise à l'oral `[ʊχːɑm]` / `[wəχːɑm]` et `[ʊrɡæz]` / `[wərɡæz]` selon le registre et l'entourage consonantique.
3. **Conséquence historique sur l'écriture (*Tira tamsislant*)** :
   * La tradition phonétique (Mammeri 1976, Chaker 1988/1996, lexiques techniques des années 1990 comme Saad-Buzefran 1996, ainsi qu'une partie de la presse et de la littérature) transcrit directement ce schwa : **`yexxamen`**, **`yergazen`**, **`yesnasen`**, **`wexxam`**, **`wergaz`**.
   * La norme moderne (Bouamara et al. 2005/2009, HCA 2010/2011, Éducation nationale) écrit **`yixxamen`**, **`yirgazen`**, **`yisnasen`**, **`uxxam`**, **`urgaz`**, mais **prescrit explicitement de ne pas altérer la prononciation orale** (*HCA 2010, Tamawt 1 : « deg ususru nezmer ad d-nessiwel akken nennum »* ; manuels scolaires : *« Ad nettaru : yirgazen, yimdanen xas neqqar-d [yergazen], [yemdanen] »*).

---

### 4. Table de correspondance canonique et variantes attestées

*(Les transcriptions IPA ci-dessous suivent les conventions `orthography2ipa` pour le kabyle : marqueur de longueur `ː` pour les géminées, relâchement `[ɪ, ʊ]` en syllabe fermée, et allophonie `[ɑ]` au contact des uvulaires/emphatiques vs `[æ]` en contexte neutre.)*

| État libre (*Addad ilelli*) | IPA (état libre) | Classe | Graphie normative (`NORM-2010`) | Variante phonétique (`PHON-CLAS`) | Prononciation orale attendue (IPA) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *izem* | `[izəm]` | Masc. `i + CV` | **yizem** | *yizem* | `[jizəm]` |
| *iɣallen* | `[iʁɑlːən]` | Masc. `i + CV` | **yiɣallen** | *yiɣallen* | `[jiʁɑlːən]` |
| *ixxamen* | `[ɪχːɑmən]` | Masc. `i + CC` | **yixxamen** | *yexxamen* | `[jəχːɑmən]` |
| *irgazen* | `[ɪrɡæzən]` | Masc. `i + CC` | **yirgazen** | *yergazen* | `[jərɡæzən]` |
| *ismawen* | `[ɪsmæwən]` | Masc. `i + CC` | **yismawen** | *yesmawen* | `[jəsmæwən]` |
| *isnasen* | `[ɪsnæsən]` | Masc. `i + CC` | **yisnasen** | *yesnasen* | `[jəsnæsən]` |
| *afus* | `[æfus]` | Masc. `a + CV` | **ufus** | *ufus* | `[ufus]` |
| *axxam* | `[ɑχːɑm]` | Masc. `a + CC` | **uxxam** | *wexxam* | `[ʊχːɑm]` / `[wəχːɑm]` |
| *argaz* | `[ærɡæz]` | Masc. `a + CC` | **urgaz** | *wergaz* | `[ʊrɡæz]` / `[wərɡæz]` |
| *awal* | `[æwæl]` | Masc. `a → wa` | **wawal** | *wawal* | `[wæwæl]` |
| *ul* | `[ul]` | Masc. `u-` | **wul** | *wul* | `[wul]` |
| *tamurt* | `[θæmʊrθ]` | Fém. `ta + CV` | **tmurt** | *tmurt* | `[θmʊrθ]` |
| *taqcict* | `[θɑqʃɪʃθ]` | Fém. `ta + CC` | **teqcict** | *teqcict* | `[θəqʃɪʃθ]` |
| *tilelli* | `[θiləlːi]` | Fém. `ti + CV` | **tlelli** | *tlelli* | `[θləlːi]` |
| *tixxamin* | `[θɪχːɑmin]` | Fém. `ti + CC` | **texxamin** | *texxamin* | `[θəχːɑmin]` |
| *tudert* | `[θuðərθ]` | Fém. `tu-` (inv.) | **tudert** | *tudert* | `[θuðərθ]` |

---

### 5. Profils de conformité pour les systèmes logiciels et éditoriaux

Tout système, jeu de données, dictionnaire ou guide éditorial conforme à cette spécification DOIT déclarer explicitement le ou les profils qu'il implémente :

1. **Profil `NORM-2010` (Génération écrite, édition, enseignement, UI/i18n)**
   * Les générateurs de texte, localisations logicielles, grammaires scolaires et publications standardisées DOIVENT produire exclusivement les formes normatives (`yi-`, `u-`/`wa-`, `wu-`, `t-`/`te-`).
   * Un document produit sous ce profil NE DOIT PAS alterner arbitrairement entre *yixxamen* et *yexxamen* ou entre *uxxam* et *wexxam*.

2. **Profil `LEX-TOLERANT` (Lexiques, moteurs de recherche, lemmatiseurs, correcteurs)**
   * Les index lexicaux, lemmatiseurs et analyseurs morphologiques DOIVENT reconnaître à la fois les formes `NORM-2010` (`yisnasen`, `uxxam`) et les variantes `PHON-CLAS` (`yesnasen`, `wexxam`) et les normaliser vers le même lemme canonique (*asnas*, *axxam*).
   * Un correcteur orthographique configuré en mode `NORM-2010` DEVRAIT proposer le remplacement de `yeCC-` / `weCC-` vers `yiCC-` / `uCC-` à titre d'avertissement stylistique, et NON rejeter le mot comme inexistant.

3. **Profil `G2P-TTS` (Synthèse vocale, transcription IPA, alignement ASR)**
   * Tout module G2P recevant un nom masculin à l'état d'annexion de schéma `#yiCC-` DOIT privilégier la réduction syllabique `[jəCC-]` (ex. `[jəχːɑmən]`, `[jəsnæsən]`) plutôt qu'une lecture littérale `[jɪCC-]`.
   * Les modèles ASR DOIVENT accepter la correspondance acoustique `[jəCC-]` aussi bien vers la graphie `yiCC-` (en sortie normalisée) que `yeCC-` (en transcription fidèle).

---

### 6. Variantes lexicales et cas particuliers documentés

Certains noms admettent une double morphologie d'annexion attestée même au sein des ouvrages normatifs :
* **Double forme `u- / wa-`** : *afud → ufud / wafud* ; *annar → unnar / wannar* ; *aɣyul → uɣyul / waɣyul* (selon les parlers).
* **Rôle distinctif de la tension consonantique (gémination)** : *adaynin → udaynin* (`[uðæjnin]`, sans gémination) vs. *addaynin → waddaynin* (`[wədːæjnin]`, avec gémination `dd`).
* **Emprunts non intégrés vs. intégrés** : un emprunt débutant par une consonne (*tilifun*, *lbabūr*, *lǧiran*) est invariable à l'état d'annexion, alors qu'un néologisme ou emprunt morphologiquement intégré en `a-`/`i-` (*asnas → usnas / yisnasen*, *aselkim → uselkim / yiselkimen*) suit intégralement la règle productive.

---

## Barrières de qualité

Pour les implémenteurs développant des validateurs, parseurs, dictionnaires, corpus ou systèmes vocaux kabyles, les contrôles suivants sont recommandés :

| Barrière | Règle | Sévérité |
| :--- | :--- | :--- |
| `STATE_TRIGGER_CHECK` | Un nom variable suivant une préposition d'annexion (`n`, `deg`, `i`, `s` instrumental, `d` coordinatif, `ɣef`, `ɣer`, `seg`) ou postposé au verbe comme sujet doit être à l'état d'annexion. | `erreur` |
| `STATE_EXCLUSION_CHECK` | Un nom en fonction d'objet direct, de prédicat après `d`, de directionnel après `s`, ou après `ar`, `mebla`, `war` doit rester à l'état libre. | `erreur` |
| `NORM_I_PREFIX` | Sous le profil `NORM-2010`, tout nom masculin commençant par `i-` à l'état libre doit s'écrire `yi-` à l'état d'annexion, sans substitution par `ye-`. | `erreur` |
| `FEM_I_SYLLABLE_SPLIT` | Un nom féminin en `ti-` doit perdre sa voyelle (`t-`) devant `CV` (*tilelli → tlelli* `[θləlːi]`) et passer à `te-` devant `CC` (*tixxamin → texxamin* `[θəχːɑmin]`). | `erreur` |
| `OPEN_SYLLABLE_I` | Un nom masculin de schéma `i + CV` (ex. *izem*, *iɣallen*) ne doit jamais s'écrire ni se prononcer avec `ye-` (`*yezem`, `*[jəzəm]`). | `erreur` |
| `G2P_CLOSED_SCHWA` | Un moteur G2P/TTS recevant un nom masculin écrit `yiCC-` (ex. *yixxamen*, *yirgazen*, *yisnasen*) doit placer `[jəCC-]` en lecture nominale prioritaire plutôt que `[jɪCC-]` ou `[jiCC-]`. | `avertissement` |
| `LEMMATIZER_DUAL_ACCEPT` | Un lemmatiseur ou moteur de recherche doit rattacher les paires (`yiCC-` / `yeCC-`) et (`uCC-` / `weCC-`) au même lemme libre. | `erreur` |
| `VERB_NOUN_DISAMBIGUATION` | Un analyseur POS ne doit pas confondre un nom annexé en `yeCC-` (ex. *yesnasen*) avec une forme verbale conjuguée à préfixe `ye-` (ex. *yesnes*). | `erreur` |
| `PROFILE_CONSISTENCY` | Un même jeu de données ou document normé ne doit pas mélanger silencieusement les profils `NORM-2010` et `PHON-CLAS` sans déclaration explicite. | `avertissement` |
| `INVARIANT_PRESERVATION` | Les noms féminins en `tu-` (*tudert* `[θuðərθ]`), les noms à initiale consonantique (*fad*, *laẓ*) et les formes figées (*tala*, *tizi*) ne doivent pas subir d'altération d'état. | `erreur` |
| `PROVENANCE_PRESERVATION` | Les citations ou corpus patrimoniaux antérieurs à la normalisation contemporaine doivent conserver leur graphie source (`yeCC-`, `weCC-`) ou documenter toute conversion vers `NORM-2010`. | `info` |

---

## Questions ouvertes

1. **Dérivation néologique en `iCC-`** : Certains néologismes récents (ex. en informatique ou en droit) étant parfois appris d'abord par l'écrit, observe-t-on chez une fraction des locuteurs scolarisés une tendance à réaliser `[jɪCC-]` / `[jiCC-]` plutôt que `[jəCC-]` ?
2. **Double indexation dans les bases lexicales ouvertes** : Pour les lexiques électroniques destinés au grand public, convient-il d'afficher la variante `PHON-CLAS` entre parenthèses ou barre oblique aux côtés de `NORM-2010` (ex. *yisnasen / yesnasen*) ou uniquement dans un champ de variantes caché ?
3. **Normalisation des emprunts partiellement intégrés** : Quel seuil morphophonologique retenir pour décider si un emprunt commençant par `a-` ou `i-` bascule dans la flexion d'annexion productive ?

---

## Références

* **HCA (Haut Commissariat à l'Amazighité)**, *Aslugen n tira n tmaziɣt (Harmonisation de la notation usuelle de tamazight)*, actes du colloque de Boumerdès, 2010 / 2011, p. 116–117 et p. 226–229.
* **Kamal Bouamara, Boussad Hamek, Mohand-Lounis Mahrouche, Zahir Meksem, Allaoua Rabehi, Mustapha Tidjet**, *Ilugan n tira n tmaziɣt*, Université Abderrahmane Mira de Béjaïa, 2005 / 2009.
* **Ministère de l'Éducation nationale (Algérie)**, *Adlis n tmaziɣt — Aseggas wis kraḍ n ulmud alemmas* (Manuel scolaire officiel de tamazight, 3e année moyenne).
* **Mouloud Mammeri**, *Tajerrumt n tmaziɣt (tantala taqbaylit)*, François Maspero, Paris, 1976.
* **Salem Chaker**, « Annexion (État d') », *Encyclopédie berbère*, vol. V, 1988 ; *Manuel de linguistique berbère II*, 1996 ; « Propositions pour la notation usuelle à base latine du berbère », *Études et Documents Berbères*, n° 14, 1996.
* **Samiya Saad-Buzefran**, *Amawal n tsenselkimt : Tafransist - Taglizit - Tamaziɣt*, L'Harmattan, Paris, 1996.
* **Moussa Imarazen**, *Manuel de syntaxe berbère*, Haut Commissariat à l'Amazighité (HCA).
* **Ramdane Achab**, « Entretien sur la standardisation orthographique du kabyle », *La Dépêche de Kabylie*, 2014.
* **Mohammed Agaoua**, *Ticredt n waddad n yisem deg tmeslayt n At Ɛebbas*, étude morphophonologique, 2026.

---

Cette spécification fait partie du dépôt `kabyle-specs`. Elle est publiée sous la même licence que le dépôt.
