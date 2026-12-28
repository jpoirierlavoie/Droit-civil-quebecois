# Grille des préalables et ancrages d'appel

Carte opérationnelle des neuf verrous préalables. Appuyer le triage initial sur `outils.prescription_recours` (boussole indicative sur 20 catégories et 142 recours nommés), puis **toujours lire la source officielle — ne jamais réciter les résumés de `prescription_recours` ni les textes ci-dessous :** appeler en un lot `lois.get_articles` sur les identifiants `pistes_lois` retournés et les vecteurs ci-après avant toute affirmation juridique au Palier 2 ou 3.

## 0. Triage initial par taxonomie des recours (`outils.prescription_recours`)

* **Interrogation anonymisée :** soumettre un `code` (`REC`..`APP`, p. ex. `CON-07`), une `query` abstraite FR/EN ou `delai_type` (`"decheance"`, `"avis_prealable"`), sans aucun nom de client ni fait identifiant.
* **Vérification législative obligatoire (`RECOURS_INDICATIF_VERIFIER_LOIS` / `RECOURS_DECHEANCE_OU_AVIS_PREALABLE`) :** charger les articles et silos (`pistes_lois[].law`, `pistes_lois[].domain`, `articles`) directement dans `lois.get_articles` (et ouvrir `domains` dans `lois.find_relevant` / `search_text`).
* **Hors corpus et hors périmètre civil :** si `hors_corpus_lois` est non vide (`RECOURS_LOI_HORS_CORPUS_MCP_LOIS`), signaler l'absence au corpus `lois` et demander le texte officiel ; si `hors_perimetre_litige_civil=true` (`FAM-01`..`07`, `APP-06`, `APP-07` — tandis que `FAM-08` *conjoints de fait — enrichissement injustifié* demeure civil), refuser l'avis de fond familial ou pénal tout en signalant les délais critiques dans toute lettre de non-engagement ou d'orientation.
* **Calcul d'échéance :** une fois le point de départ factuel confirmé et la règle lue via `lois`, calculer les dates via `outils.calendrier_deadlines` selon `regimes_calendrier_suggere` (`qc_prescription`, `qc_cpc`, `qc_li`, `ca_li`) ; en repli hors ligne (`gestion-du-mandat`), `calcul_delai.py` ne prend en charge que `qc_cpc`, `qc_prescription` et `qc_li` (ne pas l'utiliser pour `ca_li` : arrêter le calcul fédéral si `outils` est indisponible).

## 1. Grille en neuf temps selon le palier

| Palier | Exigence de contrôle et de rédaction |
|---|---|
| **Palier 1 (Rapide)** | Contrôle mental des pièges temporels et de compétence; escalader vers `lois.get_articles` dès qu'une date ou un seuil mord. |
| **Palier 2 (Fiche)** | Vérifier les 9 temps; n'écrire de façon compacte que les rubriques actives plus la prescription. |
| **Palier 3 (Note complète)** | Exécuter et écrire les 4 groupes de rubriques (Qualification/Délai, Avis/Immmunité, Compétence, Qualité/Fins de non-recevoir), même si une rubrique est vide. |

| # | Préalable | Points à trancher |
|---|---|---|
| 1 | **Qualification du recours** | Rapport de droit, régime spécial ou droit commun, cumul contractuel/extracontractuel (art. 1458 C.c.Q.) |
| 2 | **Délai et nature** | Prescription ou déchéance (art. 2878 C.c.Q.), point de départ factuel, suspension, interruption |
| 3 | **Avis préalable** | Avis de réclamation ou mise en demeure légale, délai, sanction, interaction art. 2930 C.c.Q. |
| 4 | **Régime exclusif / immunité** | LATMP, SAAQ, IVAC ou immunité statutaire écartant le recours civil |
| 5 | **Compétence matérielle** | Cour supérieure, Cour du Québec (seuil indexé art. 35), tribunal spécialisé, clause d'arbitrage |
| 6 | **Compétence territoriale / DIP** | District (art. 41 vs 42 C.p.c.), élection de for, litispendance, livre X C.c.Q. (art. 3148) |
| 7 | **Qualité, intérêt, capacité** | Titulaire du droit (art. 85 C.p.c.), mise en cause obligatoire, représentation par avocat |
| 8 | **Fins de non-recevoir** | Chose jugée, transaction, quittance, renonciation |
| 9 | **Moyens préliminaires** | Déclinatoire, irrecevabilité, abus (art. 51, 166–168 C.p.c.) — délais renvoyés à la gestion du mandat |

## 2. Vecteurs groupés à charger via `lois.get_articles`

### Prescription, déchéance, suspension et interruption (`law="ccq"`)
Lot recommandé : `numbers=["2878", "2884", "2892", "2895", "2896", "2904", "2905", "2906", "2907", "2908", "2909", "2925", "2926", "2926.1", "2927", "2928", "2929", "2930"]`.

* **Piège structurant (2878) :** La prescription ne peut être suppléée d'office; la **déchéance** résulte d'un texte exprès et **doit** être déclarée d'office.
* **Piège du point de départ (2925–2926) :** Le point de départ est presque toujours une question de fait (connaissance suffisante de la faute, du préjudice et du lien causal), objet principal de la recherche jurisprudentielle.
* **Piège de signification (2892) :** Le dépôt interrompt la prescription à condition de **signifier dans les 60 jours** suivant l'expiration du délai.
* **Piège de grâce (2895) :** Trois mois de grâce après rejet étranger au fond (notification de l'avis du jugement).
* **Piège 2926.1 :** Combine 10 ans (préjudice corporel d'acte criminel), imprescriptibilité (enfance, violence sexuelle ou conjugale) et déchéances de 3 ans liées au décès. Ne jamais résumer en une ligne.
* **Piège 2930 :** En préjudice corporel, aucun avis municipal ni délai plus court ne fait échec au livre VIII.

### Compétence, seuils et moyens préliminaires (`law="cpc"` et `"ccq"`)
Lot recommandé (`cpc`) : `numbers=["33", "35", "41", "42", "51", "85", "166", "167", "168", "490", "491", "535.1", "535.2", "535.3", "535.15"]`; plus `law="ccq"`, `numbers=["1458", "3148"]`.

* **Seuil indexé art. 35 `[À VÉRIFIER À LA G.O.Q. — SEUIL INDEXÉ]` :** Cour du Québec exclusive sous `75 000 $`, concurrente de `75 000 $` à moins de `100 000 $` hors intérêts, indexée par tranches de `5 000 $` à la *Gazette officielle* (`art. 35 al. 4 C.p.c.`, non reflétée dans `lois` avant refonte). En Cour du Québec sous art. 35, le **régime simplifié (art. 535.1–535.15)** s'impose (sans protocole, demande `<= 5 pages`, expertise commune sous `50 000 $`). Vérifier le seuil courant à la *Gazette officielle* si le montant approche une borne.
* **Confusion 41 / 42 C.p.c. :** Le domicile du défendeur relève de **41**; **42** n'ajoute que trois fors additionnels au choix du demandeur (contrat, fait générateur/préjudice, immeuble). Élection de for nulle en contrat d'adhésion (art. 41 al. 2).
* **Irrecevabilité (168) :** Non couverte du seul fait de ne pas l'avoir soulevée avant la première conférence de gestion.

## 3. Avis préalables et régimes exclusifs à instancier via `lois.search_text`

Lorsqu'un litige touche une municipalité, un accident, un bâtiment, un emploi, des valeurs mobilières, les Cours fédérales ou la consommation, ne jamais présumer le droit commun : ouvrir explicitement le silo sectoriel correspondant sur `lois.find_relevant` et `lois.search_text` (p. ex. `domains=['core', 'municipal-environnement']`, `['core', 'construction-immobilier']`, `['core', 'travail']`, `['core', 'financier']`, `['cours-federales']` ou `['all']`) et vérifier le radar `other_domains`, sans quoi la portée par défaut `['core']` écartera ces textes sectoriels :

| Piste | Mots-clés `lois.search_text` et `domains` | Exemples de lois au corpus (`lois.list_laws`) |
|---|---|---|
| **Avis préalables** | `"avis préalable"`, `"à peine de déchéance"`, `"quinze jours"` (`domains=['core', 'municipal-environnement']` ou `['core', 'construction-immobilier']`) | `c-19` (cités et villes), `c-27.1` (Code municipal), `b-1.1-r.8` |
| **Régimes exclusifs** | `"recours exclusif"`, `"aucun recours"`, `"immunité"` (`domains=['core', '<silo>']` ou `['all']`) | Lois sectorielles ou fédérales selon la matière |
| **Procédure Cours fédérales** | `domains=['cours-federales']` (ou `['core', 'cours-federales']`) | `ca-f-7` (*Loi sur les Cours fédérales*), `ca-dors-98-106` (*Règles des Cours fédérales*) |
| **Délais de procédure & calcul d'échéance** | *Hors recherche substantielle* | Renvoyer la chaîne et le calcul à `gestion-du-mandat` (`outils.calendrier_deadlines` en régime `qc_prescription` pour la prescription `art. 2879 al. 2 C.c.Q.`, distinct de `qc_li` dont `rollover_saturday=false` par défaut hors `art. 52 al. 2 L.I.`, ou `calcul_delai.py --ans ... --regime prescription`) |
