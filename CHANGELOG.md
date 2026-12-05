# Journal des modifications / Changelog

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et [Semantic Versioning](https://semver.org/).

## [3.6.0] — 2026-12-04

### Ajouté
- **Intégration de `outils.prescription_recours` (`MCP-Outils` `v3.1.0` — 16 outils sur 7 familles, 38 outils MCP au total) :**
  - Routage et garde-fous d'orientation dans `skills/recherche-juridique` (`SKILL.md`, `references/grille-prealables.md`, `references/recherche-legislative.md`), `skills/phase-ouverture-dossier/SKILL.md`, `skills/redaction-juridique/references/acte-demande-introductive.md` et les personas `agents/avocat-adverse.md` et `agents/avocat-conseil.md` : repérage indicatif sur 20 catégories et 142 recours nommés avec lecture obligatoire des articles ciblés (`pistes_lois` + silos) dans `lois`, détection des textes hors corpus (`hors_corpus_lois`), signalement des dossiers hors périmètre civil (`hors_perimetre_litige_civil`) et enchaînement vers `outils.calendrier_deadlines`.
  - Mise à jour de `verifier.py`, `scripts/regenerer_cache_mcp.py`, `verifier_tout.py` (serveur simulé, sondes négatives `T2.4.16`, validation de cache `T3.2.3`/`T3.2.4` et nouveau contrat E2E `T3.3.9`), `evals/scenarios.json` (`RJ-13`, `PH1-05` — 124 scénarios), `README.md`, `NOTICE`, `SECURITY.md`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` et alignement semver `3.6.0` sur les 6 manifestes.

---

## [3.5.0] — 2026-11-27

### Retiré
- **Retrait complet de la compatibilité OpenAI / ChatGPT / Codex :**
  - Suppression des manifestes `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json` et `plugin.json` (Agent Plugins 1.0) ainsi que du script `scripts/empaqueter_plugin_chatgpt.py` et des tâches d'archive ChatGPT dans `.github/workflows/verify.yml`, `.github/workflows/release.yml` et `.github/PULL_REQUEST_TEMPLATE.md`.
  - Retrait des mentions OpenAI, ChatGPT, Codex et `spawn_agent` dans `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`, les 10 `skills/*/SKILL.md` (incluant `SAFETY-KERNEL`), les 11 feuilles `references/` affectées, `evals/` et `verifier.py` (`verifier_tout.py`).
  - Conservation intacte de la branche dédiée `claude-directory` pour l'examen Anthropic Directory en cours.

### Modifié
- **Alignement semver `3.5.0`** sur les 6 manifestes restants (`.antigravity-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `gemini-extension.json`, `mcp_config.json`, `.mcp.json`), `evals/scenarios.json`, `verifier.py`, `verifier_tout.py` (`.claude-plugin/plugin.json`) et la documentation.

## [3.4.1] — 2026-11-27

### Corrigé
- **Conformité Anthropic Claude Directory (`LOCAL_CODE_UNKNOWN_KEY`, `PRIVACY_URL_MISSING`, `LOCAL_CODE_FILE_TYPE`) :**
  - Suppression de la clé racine non reconnue `recommendedCategories` dans `.mcp.json` (durcie dans `verifier.py` et `evals/test_verifier.py`).
  - Ajout des champs officiels du répertoire Anthropic (`displayName`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl`, `termsOfServiceUrl`) dans `.claude-plugin/plugin.json` avec validation dédiée dans `verifier.py`.

### Ajouté
- **Empaqueteur Claude Directory (`scripts/empaqueter_plugin_claude.py`) :** produit le paquet épuré sous `dist/claude-directory/` et met à jour la branche locale `claude-directory` par plomberie Git sans modifier l'arbre de travail (`--apply --update-branch`), en excluant les scripts `.py`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` et `evals/` pour la validation communautaire sur `claude.ai/directory/manage` tout en conservant les 4 scripts Python sur `main`.
- **Alignement semver `3.4.1`** sur l'ensemble des manifestes, `evals/`, la documentation et les flux CI (`.github/workflows/verify.yml`, `.github/PULL_REQUEST_TEMPLATE.md`).

---

## [3.4.0] — 2026-11-27

### Modifié
- **Authentification unifiée des trois connecteurs (`lois`, `juris`, `outils`) via `acces.poirierlavoie.ca` (`MCP-Acces` `v1.2.0`, `MCP-Outils` `v3.0.0`, `MCP-Legislation` `v2.2.4`, `MCP-Jurisprudence` `v2.3.5`, `MCP-Socle` `v0.8.8`) :**
  - Le connecteur `outils` requiert désormais l'admission au Barreau du Québec via `acces.poirierlavoie.ca` et bascule sur OAuth 2.1 (`/mcp/oauth` par défaut dans `.mcp.json`, `mcp_config.json`, `gemini-extension.json`, et `/mcp` `404` non-oracle pour CLI/API/scripts), sans aucune journalisation des requêtes ni écriture sur les 4 bases D1 en lecture seule.
  - **Clé API CanLII facultative à l'admission (`/demande`) :** la clé CanLII personnelle n'est requise que pour les recherches en direct sur `juris` (configurable sur `/demande` ou plus tard dans `/moi`) ; `lois` et `outils` fonctionnent sans clé CanLII.
  - **Portée universelle `"tous"` :** remplacement de `"les_deux"` par `"tous"` sur `/moi` et OAuth 2.1 (tout en conservant la rétrocompatibilité de `"les_deux"` pour les jetons D1 existants), et relèvement du quota journalier `local` par défaut à `3 000/j` (`actif`) / `300/j` (`limite`).
  - **Auto-hébergement autonome des fourches :** suppression de l'ancienne liste fermée d'hôtes `HTTP Host` sur `MCP-Outils` (déblocage des déploiements `*.workers.dev`), repli autonome par secret statique sans `DB_IDENTITE` (`MCP_TOKEN`/`MCP_SHARED_SECRET`) et ajout des guides bilingues d'auto-hébergement dans les trois dépôts de connecteurs.
- Alignement semver `3.4.0` sur les 9 manifestes, `SAFETY-KERNEL`, `README.md`, `SECURITY.md`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`, `evals/`, `verifier.py`, `verifier_tout.py` et les scripts de synchronisation/empaquetage.

---

## [3.3.2] — 2026-11-27

### Modifié
- Alignement de version `3.3.2` sur l'ensemble des manifestes, `evals/scenarios.json`, `evals/README.md`, `evals/test_verifier.py`, `README.md`, `SECURITY.md`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` et `scripts/synchroniser_plugin_gemini.py`.
- Harmonisation du point de terminaison de santé `MCP-Outils` (`/healthz` → `/health`) et de l'en-tête `USER_AGENT_VERIFICATEUR` (`VERSION_ATTENDUE`) dans `verifier_tout.py`.
- Compatibilité inter-dépôts dans `scripts/regenerer_cache_mcp.py` (`data/tools-list.reference.json` et lecture `inputSchema` / `inputSchemaJson`).
- Consolidation des vérifications statiques dupliquées de `verifier_tout.py` (`T1.1.1`–`T1.1.9`, `T1.3.compound_id_64_chars`, `T3.1.1`–`T3.1.3`, `T3.4.1`, `T3.4.3`) sur `verifier.verifier(repo_root)` (avec couverture hexadécimale étendue à `.claude-plugin/{plugin,marketplace}.json`) et exécution en Palier 1 et Palier 3 autonomes.
- Retrait des docstrings et commentaires narratifs dans les scripts Python et fichiers `.github/` tout en conservant les directives techniques (`# type: ignore`, `# noqa`, shebangs, `# vX.Y.Z` Dependabot).

### Supprimé
- Retrait du code mort : `LEGACY_PLUGIN_ALLOW_MIGRATION` dans `verifier.py`, `TestResult.details` et `--check-linters` dans `verifier_tout.py`.

---

## [3.3.1] — 2026-11-26

### Corrigé
- Suppression de l'import inutilisé `import sys` dans `scripts/regenerer_cache_mcp.py` (résolution de l'alerte CodeQL #26 `py/unused-import`).
- Mise à jour de la documentation, des manifestes et des avis légaux (`README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `NOTICE`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`) : ajout explicite des **6 sous-agents de contre-épreuve (`agents/`)**, correction du chemin des scripts locaux (`skills/*/scripts/*.py`), distinction entre les 3 manifestes de configuration MCP (`/mcp/oauth`) et les 6 manifestes de plateforme/place de marché, mention du repli optionnel `pypdf` dans `inspecter_piece.py`, retrait de `regenerer_cache_mcp.py --apply` des consignes utilisateur finales et ajout des séries statistiques et économiques dans `NOTICE`.

### Modifié
- Activation de `python verifier.py --release` dans le flux CI `.github/workflows/verify.yml` ainsi que dans les listes de contrôle `CONTRIBUTING.md` et `.github/PULL_REQUEST_TEMPLATE.md`.
- Alignement de parité semver `3.3.1` sur l'ensemble des 9 manifestes, `evals/scenarios.json`, `evals/README.md`, `evals/test_verifier.py`, `verifier.py`, `verifier_tout.py` et `scripts/synchroniser_plugin_gemini.py`.

---

## [3.3.0] — 2026-11-26

### Ajouté
- **Banc de contre-épreuve sans contexte (`agents/*.md` + `produit-contre-epreuve-banc.md`, `60e` feuille) :** intégration de 6 personas sans historique (`avocat-analyste`, `avocat-adverse`, `verificateur-dossier`, `avocat-conseil`, `parajuriste-inventaire`, `coordonnateur-revue`) couvrant les 4 modes (`LOT_PIECES` dès `>= 6` pièces, `REMUE_MENINGES` opt-in Palier 2, `AUTOPSIE_ADVERSE` et `CONTRE_EPREUVE` au Palier 3 avec contrôle des aveux `2852 C.c.Q.`), avec accès MCP hybride (`lois` + `outils` anonymisés, `juris` réservé à l'Éléphant), pare-feu par liste blanche sous `etat-dossier/banc/`, porte de triage obligatoire (`FORTIFIER` / `DÉSAMORCER` / `CIBLE D'INSTRUCTION` / `RISQUE ASSUMÉ`) et repli nuage honnête (**Paquet Contre-épreuve — Nouvel onglet vierge** sans drapeau `requires_local_executor`).
- **Option `--extraire-texte` dans `skills/analyse-et-strategie/scripts/inspecter_piece.py` :** extraction stdlib du texte visible `.docx` (excluant `w:del` et `w:vanish`), `.xlsx` (`sharedStrings.xml`, feuilles masquées, formules), `.eml` et PDF natifs vers `etat-dossier/banc/texte-extrait/`.
- **Raccordement complet dans les 5 phases et 3 services :** mise à jour des tables `## Enchaînements` et branches (`phase-ouverture-dossier`, `phase-introduction-reponse`, `phase-interrogatoires-instruction`, `phase-preparation-audience`, `phase-jugement-et-suites`) ainsi que `analyse-et-strategie`, `redaction-juridique` et `production-et-conformite`.
- **Contrôles statiques, empaquetage et évaluations (`118` → `122` scénarios) :** validation complète de `agents/*.md` dans `verifier.py`, inclusion de `agents/` dans `scripts/synchroniser_plugin_gemini.py` et `scripts/empaqueter_plugin_chatgpt.py`, ajout de `AS-18` à `AS-21` dans `evals/scenarios.json` et des tests `--extraire-texte` / `agents/` dans `evals/executer_evals.py` et `evals/test_verifier.py`.

### Modifié
- **Validation pratique complète des 27 derniers fichiers `[NON VALIDÉ PAR LA PRATIQUE]` (`marqueurs=0`, `python verifier.py --release` conforme) :** audit systématique sur les sources primaires (`lois`) et levée de l'ensemble des marqueurs sur les 18 feuilles de référence restantes (`contrat-civil-commercial`, `contrat-ententes-judiciaires`, `arg-argumentation-ecrite`, `cahier-des-procedures`, `acte-moyens-preliminaires`, `acte-demandes-cours-instance`, `acte-reconvention-intervention-garantie`, `acte-injonction`, `acte-saisie-avant-jugement`, `acte-mesures-provisionnelles-autres`, `acte-pourvoi-controle-judiciaire`, `acte-retractation-jugement`, `acte-execution-et-oppositions`, `preuve-directe`, `preuve-documents-judiciaires`, `preuve-indirecte`, `produit-fiche-preuve-et-temoins`, `recherche-precedents-internes`) ainsi que sur les 5 orchestrateurs `phase-*` et leurs 4 feuilles `branche-*.md`, incluant le registre maître interne à 4 onglets (`produit-matrice-allegations.md`, `produit-chronologie.md`, *Cahier de procès* personnel distinct du *Cahier des procédures* reflet du plumitif) et le routage strict vers les formulaires judiciaires prescrits (`contrat-protocole-instance.md`, `contrat-ententes-judiciaires.md`).

## [3.2.1] — 2026-11-25

### Modifié
- **Synchronisation avec `MCP-Legislation` `v2.2.0` (Vagues 1 à 3 — `134` textes, `50` matières) :** mise à jour de `skills/recherche-juridique/references/recherche-legislative.md`, `skills/recherche-juridique/SKILL.md`, `skills/production-et-conformite/references/controle-acte-de-procedure.md`, `skills/redaction-juridique/references/arg-memoire-et-expose-appel.md`, `README.md`, `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` et `evals/` pour refléter l'ajout des *Lois constitutionnelles de 1867 et de 1982* (`ca-const-1867`, `ca-const-1982`), des textes sectoriels de Vague 2 et du silo criminel/pénal fédéral de Vague 3 (`ca-c-46` *Code criminel*, `ca-c-38.8` *LRCDAS*, `ca-y-1.5` *LSJPA*, confinés hors de `core` dans le domaine `penal` ; *Loi de l'impôt sur le revenu* exclue).

## [3.2.0] — 2026-11-25

### Ajouté
- **Première passe complète des 16 fiches `[FICHE À RÉDIGER]`** dans `analyse-et-strategie` (`preuve-directe.md`, `preuve-indirecte.md`, `preuve-documents-judiciaires.md`, `produit-fiche-preuve-et-temoins.md`), `production-et-conformite` (`cahier-des-procedures.md`) et `redaction-juridique` (`acte-demandes-cours-instance.md`, `acte-execution-et-oppositions.md`, `acte-injonction.md`, `acte-mesures-provisionnelles-autres.md`, `acte-moyens-preliminaires.md`, `acte-pourvoi-controle-judiciaire.md`, `acte-reconvention-intervention-garantie.md`, `acte-retractation-jugement.md`, `acte-saisie-avant-jugement.md`, `arg-argumentation-ecrite.md`, `contrat-ententes-judiciaires.md`), passées à `[NON VALIDÉ PAR LA PRATIQUE]` avec vecteurs législatifs et renvois `outils` actualisés.
- **Couverture complète de la suite `evals/scenarios.json` (`79` → `118` scénarios) :** ajout de `39` scénarios (`AS-05` à `AS-17`, `DP-03`, `PC-10`, `RJ-09` à `RJ-12`, `RD-25` à `RD-44`) couvrant l'ensemble des feuilles de référence restantes sans collision d'identifiants avec `PC-09` et `RJ-08`.

### Corrigé
- Renvoi exact à l'`art. 41 al. 3 C.p.c.` dans `skills/redaction-juridique/references/contrat-civil-commercial.md` (clause d'élection de for dans un contrat d'adhésion ou de consommation).

---

## [3.1.1] — 2026-11-25

### Ajouté
- Synchronisation complète avec **`MCP-Outils` `v2.2.0`** (`15` outils sur `outils` sur `6` familles : `taux_boc_rates`, `indice_ipc`, `loyer_tal`, hiérarchies GLEIF L1/L2/REPEX, lots RQA et `prime_plus_margin` sur `interets_1619`).
- Synchronisation complète avec **`MCP-Jurisprudence` `v2.3.0`** (`12` outils sur `juris`, portant le catalogue total du greffon à **`37` outils MCP** sous le plafond strict `<= 64` caractères) : ajout de `list_exempt_cases` (`58` car. sous Claude Code) et `check_exempt_cases` (`59` car. sous Claude Code ; contrôle automatique de dispense de reproduction et règles procédurales sur les `27` listes compilées, `QCCA`/`QCCS`/`QCCQ`/`TAT`/`TDP`/`TP`/`TMF`/`CF`/`COMC`) dans `production-et-conformite` (`SKILL.md`, `cahier-des-sources.md`), `phase-preparation-audience`, `recherche-juridique`, `redaction-juridique`, `evals/scenarios.json` (`PC-09`), `verifier.py`, `verifier_tout.py` et `scripts/regenerer_cache_mcp.py`.
- Alignement de `recherche-juridique` (`references/recherche-legislative.md`, `references/grille-prealables.md`, `SKILL.md`), de `verifier_tout.py` (`MockMcpServer` + `T4.4`) et de la suite `evals/` (`RJ-08`, précision QCCA sur `RJ-06`, `PC-09`, 79 scénarios) sur la **quarantaine à 8 domaines** (`core` par défaut, `cours-federales`, `financier`, `construction-immobilier`, `municipal-environnement`, `travail`, `penal`, `propriete-intellectuelle`, paramètres `domains`, `jurisdiction`, `forum`, radar `other_domains` et note marginale fédérale pondérée) de `MCP-Legislation`.

### Modifié
- Remplacement de `assets/logo.svg` par une fleur de lys royale bleue (`#003DA5`) originale publiée sous licence `Apache-2.0`, et mise à jour correspondante de [`NOTICE`](NOTICE) et [`README.md`](README.md).
- Polissage des manifestes : `"authentication": "ON_USE"` dans `.agents/plugins/marketplace.json`, description v3 à `37` outils dans `gemini-extension.json`, confirmation documentée de la préséance multi-outils de `.antigravity-plugin/plugin.json` sur `plugin.json` racine et mise à niveau semver `3.1.1` sur l'ensemble des manifestes et `evals/scenarios.json`.

---

## [3.1.0] — 2026-11-24

### Ajouté
- Auto-connexion **OAuth 2.1 PKCE `S256`** sans configuration préalable (`/mcp/oauth` par défaut dans `.mcp.json`, `mcp_config.json` et `gemini-extension.json`, `"settings": []` sur Gemini CLI) avec repli documenté sur `/mcp` (`Bearer` / `?key=`) et `acces.poirierlavoie.ca/moi`.
- Compatibilité universelle ChatGPT Web & Desktop (`.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, `scripts/empaqueter_plugin_chatgpt.py`), OpenAI Codex et API OpenAI Responses.
- Manifeste dédié Antigravity `.antigravity-plugin/plugin.json` (`https://antigravity.google/schemas/v1/plugin.json`) et alignement du manifeste racine `plugin.json` sur le standard portable **Agent Plugins 1.0** (`https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`).
- Licence **Apache-2.0** (`LICENSE`) assortie du fichier d'attribution et de non-revendication [`NOTICE`](NOTICE) (incluant la réserve de propriété du Barreau du Québec sur le symbole du membre `assets/logo.svg`).
- Fichiers de gouvernance et documentation open source : [`AGENTS.md`](AGENTS.md) (synchronisé octet pour octet avec [`CLAUDE.md`](CLAUDE.md) et [`GEMINI.md`](GEMINI.md) sous `20 Ko`), [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CHANGELOG.md`](CHANGELOG.md) et [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
- Validation CI de l'archive ChatGPT dans `.github/workflows/verify.yml` et publication automatisée de `dist/droit-civil-quebecois-chatgpt-universal.zip` (reproductible, permissions Unix `0755`/`0644`) et `.sha256` dans `.github/workflows/release.yml`.

### Modifié
- Mise à jour de `assets/logo.svg` vers le symbole vectoriel du membre du Barreau du Québec (et ajout de `icon` dans `.claude-plugin/plugin.json` et `$schema` dans `.claude-plugin/marketplace.json`), plus migration de `gemini-extension.json` vers `type: "http"` + `url`.
- Mise à jour de `scripts/synchroniser_plugin_gemini.py` (promotion `.antigravity-plugin/plugin.json` -> `plugin.json`, `Path.home()`, `DCQ_PLUGIN_SRC_DIR`), `scripts/empaqueter_plugin_chatgpt.py` (archive déterministe, liste d'exclusion élargie et parité `plugin.json`), `scripts/regenerer_cache_mcp.py`, `README.md`, `SECURITY.md`, des gabarits `.github/` et des suites `verifier.py` (parité `evals/scenarios.json`, syntaxe de tous les `.py`, liens Markdown), `verifier_tout.py` et `evals/test_verifier.py`.

### Sécurité
- Durcissement des scripts stdlib locaux (`inspecter_piece.py`, `controler_document.py`, `verifier_cotes.py`) contre les bombes de décompression (`zlib`, flux PDF `/ObjStm`, chunks PNG `zTXt`/`iTXt`, `word/document.xml` et plafond de taille de fichier).
- Permissions exécutables `100755` appliquées dans Git sur les scripts Python et délais/annulation de concurrence ajoutés aux flux CI (`verify.yml`, `codeql.yml`, `trivy.yml`).

---

## [3.0.1] — 2026-11-19

### Corrigé
- Remédiation d'audit et de tests de résistance (`calcul_delai.py`, `verifier_cotes.py`, `inspecter_piece.py`, réessai `403` sur requêtes libres `query`, élimination du dernier `except` nu).

---

## [3.0.0] — 2026-11-19

### Modifié
- Architecture v3.0.0 : **10 compétences** (5 orchestrateurs de phase `phase-*` + 5 compétences de service), **59 feuilles de référence**, **4 scripts Python stdlib**, noyau `SAFETY-KERNEL` v3 (incluant honnêteté perceptuelle et isolement des pièces non fiables), suivi `etat-dossier/` avec dégradation nuage, suite `evals/` à 77 scénarios, et prise en charge du corpus PDF Vague 1 (`110` textes dont directives QCCS/QCCQ et orientations AMF).

---

## [2.1.0] — 2026-11-18

### Ajouté
- Intégration de `MCP-Acces` (`acces.poirierlavoie.ca`), clé API CanLII personnelle obligatoire (**BYOK strict**), OAuth 2.1 et préambule Deep Research (`Claude Research` & `Gemini Deep Research`).

---

## [2.0.2] — 2026-11-16

### Corrigé
- Corrections des délais d'assignation et de présentation dans les fiches de procédure.

---

## [2.0.1] — 2026-11-16

### Amélioré
- Optimisation des descriptions YAML de compétences pour le déclenchement multi-modèles.

---

## [2.0.0] — 2026-11-16

### Modifié
- Refonte complète du greffon en architecture modulaire à 10 compétences et validation statique dédiée.

---

## [1.5.0] — 2026-11-15

### Ajouté
- Gouvernance GitHub (workflows `CodeQL`, `Scorecard`, `Trivy`, `Release`, `Vérification`, gabarits d'issues et `SECURITY.md`).
