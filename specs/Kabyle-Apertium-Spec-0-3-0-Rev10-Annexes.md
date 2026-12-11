# Annexes détaillées — Spec Apertium kabyle `0.3.0-rev10`
## Compagnon de `kabyle-apertium-spec-0.3.0-rev10-clean.md`

**Usage.** La `rev10` nettoyée dit *quoi* et *pourquoi*. Ce fichier dit *comment, avec quels exemples, quels motifs, quels pièges*. Un locuteur ou une IA qui doit travailler sur le dépôt lit la `rev10` d'abord, puis vient chercher ici le détail de la section qui le concerne. Ne pas lire les annexes comme de l'état actuel sans vérifier le § correspondant de la `rev10` — en cas de conflit, la `rev10` fait foi.

---

## Annexe B — Paradigmes verbaux (les 4 lemmes)

Source : `.lexd` à HEAD `5c1da0b`, croisé avec `dev/themes.tsv`. Formes = surfaces attestées, pas des radicaux abstraits.

### `ini` « dire »
| Thème | Formes attestées (exemples) |
|---|---|
| `prs` | `ini`, `inid`, `inin` |
| `past` | `ini`, `inna`, `nenna` |
| `impf` | `iqqar`, `iqqard`, `iqqaren`, `ittini` |
| `neg` | `ini`, `inni`, `nenni` |
| `pprs` | `inin`, `innan` |
| `imp` | `ini`, `inid`, `inimt` |

Ne pas confondre avec `ni` (voir O-05) : `ni` / `niɣ` / `ttnay` appartiennent à `ni`, pas à `ini`.

### `ili` « être »
| Thème | Formes attestées |
|---|---|
| `prs` | `ilin`, `ilind`, `ilinn` |
| `past` | `illa`, `illad`, `illan` |
| `impf` | `itelli`, `itellid`, `itellin` |
| `neg` | `illi`, `illid`, `illin` |
| `pprs` | `illan`, `illand`, `illann` |
| `imp` | `ili`, `ilid`, `ilimt` |

### `ni` « être enfilé » (séparé de `ini`, O-05)
| Thème | Formes attestées |
|---|---|
| `prs` | `nin`, `nind`, `nini` |
| `past` | `nin`, `nind`, `ninn` (`niɣ`, `nin` dans l'ancien paradigme `ini`) |
| `impf` | `ittnay`, `ittnayd`, `ittnayen` |
| `neg` | `nin`, `nind`, `ninn` |
| `pprs` | — (absent ; ne pas inventer) |
| `imp` | `ni`, `nid`, `nimt` |

### `bɣu` « vouloir / aimer »
| Thème | Formes attestées |
|---|---|
| `prs` | `bɣun`, `bɣund`, `bɣunn` |
| `past` | `bɣan`, `bɣand`, `bɣann` |
| `impf` | `beqqu`, `beqqud`, `beqqumt` |
| `neg` | `bɣin`, `bɣind`, `bɣinn` |
| `pprs` | `ibɣan`, `ibɣand`, `ibɣann` |
| `imp` | `bɣu`, `bɣud`, `bɣumt` |

### Règle à ne jamais oublier
Les radicaux ne se déduisent pas entre thèmes. `iqqar` ne se déduit pas de `ini`, `beqqu` ne se déduit pas de `bɣu`. Toute extension à un nouveau verbe exige son paradigme complet sourcé, thème par thème.

---

## Annexe C — Clitiques, directions, possessifs, démonstratifs

### Clitiques pronominaux (attendus par l'analyse `<prn>`)
| Analyse | Clitique canonique | Variantes `y-` (iobj) |
|---|---|---|
| `<obj><p1><sg>` | `yi` | — |
| `<obj><p1><pl>` | `aɣ` | — |
| `<obj><p2><sg><m>` | `k` | — |
| `<obj><p2><sg><f>` | `m` | — |
| `<obj><p2><pl><m>` | `awen` | — |
| `<obj><p2><pl><f>` | `awent` | — |
| `<obj><p3><sg><m>` | `t` | — |
| `<obj><p3><sg><f>` | `tt` | — |
| `<obj><p3><sg>` | `s` | — |
| `<obj><p3><pl>` | `asen` | — |
| `<iobj><p1><sg>` | `yi` | — |
| `<iobj><p1><pl>` | `aɣ` | `yaɣ` |
| `<iobj><p2><sg><m>` | `ak` | `yak` |
| `<iobj><p2><sg><f>` | `am` | `yam` |
| `<iobj><p2><pl><m>` | `awen` | `yawen` |
| `<iobj><p2><pl><f>` | `awent` | `yawent` |
| `<iobj><p3><sg>` | `as` | `yas` |
| `<iobj><p3><pl>` | `asen` | `yasen` |

Table construite depuis les formes canoniques à tiret (`verbe-clitique`, sans direction), 255 occurrences par case principale. C'est cette table qui a servi à définir la classe B de D-06.

### Directions
`<dir><prox>` = `d` ; `<dir><dist>` = `n`. Toujours en fin de forme, après le clitique.

### Conventions de forme (D-06, à appliquer avant tout retrait)
- **Canonique fusionnée** : tout collé + `# Dir/LR` — ex. `abagusa`, `beqquntk`.
- **Canonique à tiret** : tout à tiret, sans marqueur — ex. `beqqu-as-d`, `beqqunt-t-d` (accord + clitique + direction).
- **Mixte classe A** : un segment fusionne clitique + direction — ex. `beqqu-asd` (pendant `beqqu-as-d`). Retirée.
- **Mixte classe B** : premier segment fusionne verbe (+accord) + clitique, puis `-d` / `-n` — ex. `beqquntk-d` (pendant `beqqunt-k-d`), `beqquyas-d` (pendant `beqqu-yas-d`, variante `yas`). Retirée.
- **Faux positifs à ne jamais retirer** :
  - Formes 3 segments : `beqqunt-t-d` (accord + clitique + direction, canonique).
  - Accord confondu avec clitique : `beqqun-ak` (`n` = accord 3pl, `ak` = clitique à tiret, canonique).
  - Formes nominales à tiret : `aberkan-a`, `aberkan-ik`, `aberkan-iw` (démonstratif / possessif, canoniques).
  - Formes sans tiret sans clitique : `beqqu` (forme nue, canonique).

**Procédure de retrait (à réutiliser)** : ne retirer que si le pendant canonique tout-à-tiret existe **avec la même analyse** ; vérifier 0 orphelin ; sauvegarder `.bak` ; tests à 0 échec avant commit.

### Possessifs / démonstratifs nominaux
`aberkan-iw` (px p1 sg), `aberkan-ik` (px p2 sg m), `aberkan-im` (px p2 sg f), `aberkan-is` (px p3 sg), `aberkan-nneɣ` (px p1 pl), `aberkan-nsen` (px p3 pl), `aberkan-a` / `aberkan-agi` (dem prox), `aberkan-ihin` / `aberkan-ina` / `aberkan-nni` (dem dist). Ne pas traiter comme des mixtes.

---

## Annexe D — D-02 / D-03 / D-04 : ce qu'il faut fournir

### D-02 — Règles CG
Fournir : phrases kabyles attestées (source : grammaire, corpus, locuteur cité), chacune avec (1) la phrase, (2) les analyses concurrentes du mot ambigu, (3) l'analyse retenue et pourquoi. Format minimal par cas : `phrase | mot ambigu | analyses | retenue | justification`. Sans ça, aucune règle `REMOVE` / `SELECT` ne sera écrite.

### D-03 — Annexion
Fournir : pour un nom masculin et un nom féminin, les formes libre / annexée au singulier et au pluriel, avec et sans clitique possessif / démonstratif. Format : tableau `lemme | genre | nombre | état | clitique | forme`. Le `.twol` actuel est vide ; ne pas proposer de règle phonologique sans ces formes.

### D-04 — Les 390 `<impf>` restants
État : 40 formes non ambiguës traitées (commit `39c4f07`). Restent 334 ambiguës + 56 inconnues, réparties sur les 4 lemmes. Fournir : table de paradigme sourcée (thème `impf` × personne × nombre × genre) pour chaque lemme. Ne pas utiliser d'heuristique d'affixe : l'accord ne se devine pas depuis la terminaison seule (ex. `n` = accord ou clitique selon le contexte, voir Annexe C).

---

## Annexe E — Workflow de session (pour une IA ou un nouveau contributeur)

1. **Cloner / mettre à jour** : `git clone` puis `git status -sb` (doit être propre, sync `origin/master`).
2. **Inspecter** : cellule Colab → sortie collée → décision. Jamais de correction sans sortie.
3. **Corriger** : script Python qui sauvegarde `.bak`, applique, vérifie (pendant / orphelin / comptage).
4. **Tester** : `python3 tests/run.py` + `python3 tests/run_extra.py` — attendu : `pairs` 13 614 / 0 échec, `gold` 27 / 0, `analysis-only` 9 748 / 0, `forbidden` 11. Si un test casse : restaurer le `.bak`, ne pas committer.
5. **Nettoyer** : `rm -f *.bak` avant `git add`.
6. **Committer** : message `Action (D-XX, état)` + comptage + résultat des tests dans le corps.
7. **Pousser** : token via champ masqué (`getpass`), URL à usage unique, puis restauration de l'URL propre. Vérifier `git status -sb` → `## master...origin/master` sans `[ahead 1]`.
8. **Consigner** : mettre à jour la spec (`rev` + section concernée) avec le hash du commit.

**Interdits** : token en clair ; correction sans preuve ; règle / forme / paradigme inventé ; TSV avec analyse seule (toujours surface + analyse).
