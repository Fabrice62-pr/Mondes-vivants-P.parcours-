# GUICHET : la banque solide qui tombe parce qu'on la croit perdue

> **Vidéo de démonstration d'un scénario :** https://drive.google.com/file/d/1RdlLd8Xet6egqGIKsTHvSJsM4BOTxhBf/view?usp=sharing

Simulation multi-agents d'une **ruée bancaire autoréalisatrice** (*bank run*) dans la vallée fictive de **Brévanne**. Une population hybride (agents LLM gratuits de deux tailles, Système 1 local et agents à règles) échange des événements via **Apache Kafka**, s'appuie sur une mémoire **RAG (PostgreSQL + pgvector)**, et est visualisée en 3D dans **Godot** ainsi que sur un **tableau de bord d'audit de l'IA**.

**Navigation rapide :** [Documents & Rapport](#documents-du-rendu) · [Architecture & Stockages](#architecture-globale-et-stockages) · [Modèle de temps](#modèle-de-temps-hybride-synchrone--asynchrone) · [Choix techniques & Mesures](#justification-des-principaux-choix-techniques) · [Contrat d'événements](#contrat-dévénements-topics-et-schémas) · [Corpus fictif](#corpus-fictif-de-la-vallée-de-brévanne) · [Run rejouable sans LLM](#rejouer-le-run-enregistré-sans-appel-llm-ni-clé-api) · [Installation & Lancement](#installation-sur-une-autre-machine)

---

## Documents du rendu

| Livrable | Fichier dans le dépôt |
|---|---|
| **Rapport technique complet** *(problématique, architecture, choix, résultats, limites)* | [`docs/rapport_technique.pdf`](docs/rapport_technique.pdf) |
| **Schéma d'architecture, diagrammes de séquence et déploiement** | [`docs/architecture_globale.pdf`](docs/architecture_globale.pdf) |
| **Stack technologique détaillée** | [`docs/stack_technologique.pdf`](docs/stack_technologique.pdf) |
| **Présentation complète du monde, de la banque et de l'IA** | [`docs/explication.pdf`](docs/explication.pdf) |
| **Graphe de connaissance reconstruit sur un run réel** | [`docs/graphe_de_connaissance.pdf`](docs/graphe_de_connaissance.pdf) |
| **Contrat d'événements** *(enveloppe + 21 schémas JSON Schema)* | [`schemas/`](schemas/) et [`docs/evenements.md`](docs/evenements.md) |
| **Corpus fictif de Brévanne** *(22 documents)* | [`rag/corpus.yaml`](rag/corpus.yaml) |
| **Run enregistré rejouable sans appel LLM** | [`data/runs/principal-g1-20261202-142250/`](data/runs/principal-g1-20261202-142250/) |

---

## Architecture globale et stockages

Le **moteur Python** est l'unique source de vérité ; **Kafka** diffuse les événements vers des consommateurs découplés (**Bridge FastAPI → Godot**, **Service d'indicateurs**, **Tableau de bord IA**). Godot ne calcule rien de déterminant pour les résultats : la simulation tourne à l'identique sans interface graphique.

![Architecture globale en 5 couches de GUICHET](docs/architecture_globale.svg)

*Voir aussi les diagrammes de séquence détaillés (observation, commande, décision) et le déploiement deux PC dans [`docs/architecture_globale.pdf`](docs/architecture_globale.pdf).*

### Parcours d'une décision jusqu'à l'écran
1. **Moteur (`engine/moteur.py`)** : à chaque pas de 15 min simulées (`pas()`), un déposant ayant reçu une nouvelle information passe par le **Système 1 local** (`mDeBERTa-v3` NLI). Si le retrait est pressenti ou ambigu, le moteur interroge le **RAG** (`PostgreSQL + pgvector`, 4 souvenirs + 2 documents) puis soumet la requête en parallèle à la **Passerelle LLM** (`llm/passerelle.py`).
2. **Bus & Kafka (`engine/evenements.py`)** : chaque événement (`llm.called`, `decision.made`, `memory.written`, `agent.moved`, `belief.updated`, `indicator.computed`, `state.snapshot`) est validé contre son schéma JSON, écrit en JSONL et publié dans Kafka (rejet vers `guichet.dlq` en cas d'erreur).
3. **Bridge → Godot (`services/bridge.py`, `guichet/scripts/`)** : le bridge lit Kafka, horodate `t_proc` et pousse les événements par WebSocket `/ws` à Godot, qui met à jour la scène 3D (couleurs, déplacements A*, inspection). Dans l'autre sens, un levier actionné dans Godot est validé en **Pydantic strict** puis publié sur `guichet.commands`.

### Lieux de stockage

| Donnée | Stockage & port | Rétention | Justification |
|---|---|---|---|
| **État courant du monde** | RAM du moteur + topic compacté `guichet.state` | Durée du run | Accès immédiat à chaque pas ; rattrapage instantané de Godot à la (re)connexion |
| **Flux d'événements** | Apache Kafka 3.9 KRaft (`localhost:9092`, UI `:8080`) | 7 j *(DLQ : 30 j)* | Diffusion découplée à plusieurs consommateurs indépendants |
| **Souvenirs & corpus RAG** | PostgreSQL 17 + `pgvector` (`127.0.0.1:5433`) | Permanente | Filtrage SQL strict (`run_id`, `agent_id`, `t_sim ≤ t`) + distance cosinus exacte dans une même requête |
| **Historique brut** | `data/runs/<run_id>/events.jsonl` et `etats.jsonl` | Permanente | Source du **rejeu fidèle** sans appel LLM (`services/rejeu.py`) et de la reconstitution |
| **Tables d'analyse** | 13 tables Parquet + vues DuckDB (`data/archive.duckdb`) | Permanente | Requêtes SQL reproductibles multi-runs (`requetes/*.sql`) sans serveur, partagées avec le tableau de bord |
| **Paramètres & secrets** | `configs/*.yaml` (versionné) et `.env` (local ignoré) | Versionnée / locale | Reproductibilité des runs ; aucune clé API dans Git, le Bridge ou Godot |

---

## Modèle de temps hybride (synchrone + asynchrone)

Un **traitement hybride unique** réunit les voies synchrone et asynchrone dans un même run, gouverné par l'échéance réelle par pas (`hybride.echeance_s = 3 s` par défaut, réglable via `--echeance` ou dans Godot) :

![Chronogramme du modèle de temps hybride](docs/temps_hybride.svg)

- **4 horodatages explicites :** `t_sim` (minutes simulées depuis J1 08 h 00), `t_emit` (heure réelle UTC d'émission), `t_proc` (heure réelle de traitement par le consommateur) et `t_sim_contexte` (instant simulé observé par l'agent au lancement de sa réflexion).
- **Piloter synchrone / asynchrone :** une échéance longue (ex. `--echeance 30`) fait basculer la majorité des réponses en voie synchrone (`dans_le_pas`) ; une échéance courte (`--echeance 1`) bascule en voie asynchrone (`en_retard`), où les modèles rapides agissent avant les lents.

---

## Justification des principaux choix techniques

| Choix structurant | Options envisagées | Décision retenue et raison | Ce que ça coûte & mesures d'appui |
|---|---|---|---|
| **1. Pas de framework multi-agents** | CrewAI, AutoGen, LangGraph, Mesa vs moteur Python dédié | **Moteur Python maison** (`engine/moteur.py`) + `urllib` standard (`llm/fournisseurs.py`). Contrôle complet sur l'horloge simulée, l'échéance de 3 s, la graine et le garde-fou temporel C6 sans boîte noire. | **Coût :** développement et maintenance propres.<br>**Appui :** code compact (`caisse.py` 51 l., `passerelle.py` 208 l.) couvert par **83 tests `pytest`**. |
| **2. Mix LLM gratuits + Ollama local (PC 2)** | API payante (Claude abandonnée), tout local, fournisseur unique vs 3 API gratuites + Ollama PC 2 | Gratuité totale + cumul de quotas (Groq limité à 1 000 req/j/modèle) + paire de même famille (`gpt-oss-120b` vs `20b`) pour isoler la taille + `Qwen2.5 7B` local via Tailscale (zéro quota). Attribution **figée pour tout le run**. | **Coût :** 2 adaptateurs HTTP (`openai` + `gemini_native`, Google renvoyant HTTP 500 sur OpenAI pour Gemma 4), non-reproductibilité stricte.<br>**Mesures :** `ministral-8b` 99 % (7 947 appels, 1,7 s) ; `gpt-oss-120b` ~100 % (497 appels, 0,9 s) ; `gpt-oss-20b` 66 % (quotas) ; `Gemma 31B` 23 % (134 appels). |
| **3. Système 1 local + 25 % règles** | 100 % LLM à chaque pas vs règles simples (`regle`) vs NLI local (`nli`) vs classifieur `appris` | 25 % de déposants les moins sociables en règles (`R-seuil`) + tri local asymétrique **mDeBERTa-v3 NLI** : décide seul un « non » sûr ≥ 85 %, escalade *toujours* un retrait ou un doute vers le LLM. | **Coût :** pas de nouvelle phrase LLM quand S1 décide seul.<br>**Mesures (H8, 140 dép., 3 graines) :** réf. = 617 appels (3/3 défauts) ; `regle` = 27 appels mais **0/3 défauts** (supprime la panique) ; `nli` = 419 appels (÷ 1,47), garde **3/3 défauts** et divise le retard moyen par 7 (62 min vs 429 min) → **H8 réfutée** mais compromis utile. |
| **4. Granularité des événements** | Positions frame par frame et croyances à chaque pas vs événements sémantiques | `agent.moved` (départ → arrivée), `belief.updated` uniquement si Δ ≥ 0,05, `llm.called` sans le prompt complet. | **Coût :** interpolation A* dans Godot ; conservation de `etats.jsonl` pour le rejeu.<br>**Gain :** ~1 000× moins de messages sur les trajets ; ~3 500–4 000 événements par run complet. |
| **5. Quatre stockages spécialisés** | Base unique PostgreSQL, ChromaDB (remplacé le 27/10), Neo4j vs pile spécialisée | **Kafka** (flux) + **PostgreSQL+pgvector** (remplace ChromaDB pour combiner filtre SQL exact `run_id/agent_id/t_sim ≤ t` et cosinus) + **JSONL** (rejeu) + **Parquet/DuckDB** (analytique SQL sans serveur). Graphe reconstruit en SQL sans Neo4j. | **Coût :** 2 moteurs (PostgreSQL Docker + DuckDB) + archivage de fin de run.<br>**Gain :** recherche exacte sans index HNSW risquant de fausser le filtre temporel ; mêmes calculs SQL (`services/metriques.py`) en direct et historique. |
| **6. Conception du RAG** | Tout en prompt, fenêtre glissante, requête fixe vs `e5-small` local + score Park et al. | Embeddings locaux `multilingual-e5-small` (384D) sur les 3 dernières notes → top-12 SQL reclassé par `similarité + 0,5×importance + 0,5×fraîcheur` (demi-vie 24 h) → **4 souvenirs (max 1 réflexion) + 2 docs**. | **Coût :** dépendance GPU pour la vitesse ; sensibilité au biais du corpus.<br>**Mesures :** `max_reflexions = 1` supprime le ressassement (4/4 « attendre » avant) ; dans le run du 3/11, `direction-actuelle` est cité par 7/8 retirants. |
| **7. Bridge FastAPI + WebSocket** | Client Kafka natif dans Godot, polling HTTP, gRPC vs passerelle FastAPI | `WebSocketPeer` natif fiable dans Godot, Swagger `/docs` intégré, validation **Pydantic `_Strict`** (`extra="forbid"`), isolation des clés API. | **Coût :** un service Python en plus (automatisé par `lancer.bat`) ; 1 moteur actif par bridge.<br>**Gain :** reconnexion auto de Godot toutes les 2 s + rattrapage immédiat. |
| **8. Passerelle LLM en bibliothèque** | Microservice externe sur `guichet.llm.requests` vs bibliothèque multithread dans le moteur | Attente bornée directe (`concurrent.futures.wait` sur `echeance_s`) et ordre `seq` garanti depuis le fil principal. | **Coût :** couplage au processus moteur ; topic `guichet.llm.requests` provisionné mais inutilisé (limite assumée). |

---

## Contrat d'événements (topics et schémas)

Tous les messages suivent l'enveloppe [`schemas/envelope/v1.json`](schemas/envelope/v1.json) et leur schéma dédié [`schemas/<type>/v1.json`](schemas/), validés par `jsonschema` (`Draft202012Validator` dans `engine/evenements.py`). Tout message non conforme est copié dans **`guichet.dlq`** (conservation 30 jours) avec ses erreurs de validation sans arrêter la simulation.

```json
{
  "event_id": "uuid-deterministe", "type": "decision.made", "version": 1,
  "run_id": "principal-g1-20261202-142250", "seq": 1234,
  "t_sim": 4335, "t_emit": "2026-12-02T14:25:10Z", "t_proc": "2026-12-02T14:25:10Z",
  "producer": "moteur", "causes": ["uuid-cause"],
  "payload": { "agent_id": "dep_024", "type": "llm", "action": "retirer", "voie": "dans_le_pas", "t_sim_contexte": 4335 }
}
```

- **Clé de partition :** `agent_id` (ordre strict garanti par habitant) ; ordre global par `(t_sim, producer, seq)`.
- **Politique de version :** ajout optionnel → `v1` conservée ; changement incompatible → création de `v2.json` (en conservant `v1` pour les archives).
- **21 types d'événements (`schemas/*/v1.json`) :**
  - *Run & temps :* `run.started`, `run.ended`, `clock.tick`, `state.snapshot`
  - *Habitants :* `agent.moved`, `conversation.held`, `belief.updated`, `decision.made`, `memory.written`
  - *Banque :* `queue.changed`, `withdrawal.served`, `counter.exchanged`, `caisse.updated`, `caisse.defaulted`
  - *Information & leviers :* `article.published`, `communique.published`, `command.issued`
  - *IA & contrôle :* `llm.called`, `incident.raised`, `temporal.violation`, `indicator.computed`

| Topic Kafka | Partitions · Rétention | Producteur(s) | Consommateur(s) | Contenu |
|---|---|---|---|---|
| `guichet.events` | 3 · 7 j | Moteur (ou Rejeu) | Bridge, Indicateurs, Tableau | Vie de la vallée (17 types) |
| `guichet.state` | 1 · **compacté** | Moteur (ou Rejeu) | Bridge, Indicateurs | Dernière photo `state.snapshot` |
| `guichet.commands` | 3 · 7 j | Bridge | Moteur, Rejeu | Commandes `command.issued` depuis Godot / REST |
| `guichet.llm.responses` | 3 · 7 j | Moteur (Passerelle) | Bridge, Tableau | Coûts et issues `llm.called` |
| `guichet.indicators` | 3 · 7 j | Moteur, Indicateurs | Bridge, Tableau | `icc`, `basculement`, `icc_flux`, `icc_2h` |
| `guichet.incidents` | 3 · 7 j | Moteur (Passerelle) | Bridge, Tableau | Pannes et replis `incident.raised` |
| `guichet.dlq` | 1 · **30 j** | Moteur, Bridge, Indicateurs | Inspection manuelle | Messages mal formés (rebuts) |
| `guichet.llm.requests` | 3 · 7 j | *Aucun (provisionné)* | *Aucun (provisionné)* | Prévu pour découpler ultérieurement la passerelle |

---

## Corpus fictif de la vallée de Brévanne

Le monde simulé (`configs/monde.json`) met en scène la **Caisse Coopérative de Brévanne** (3 agences, 5 lieux de rencontre, 5 quartiers) : elle conserve **15 %** des dépôts en réserves liquides et **8 %** de fonds propres (bilan graine 1 : `896 900` de dépôts, `134 535` de réserves, `834 117` de prêts, `71 752` de fonds propres). Elle peut donc faire **défaut d'illiquidité tout en restant solvable**.

Le corpus public utilisé par le RAG ([`rag/corpus.yaml`](rag/corpus.yaml)) rassemble **22 documents fictifs** antérieurs au run (`t_sim_doc = null`), volontairement équilibrés entre éléments rassurants, inquiétants et neutres :

| Thème | Documents dans `rag/corpus.yaml` (22 au total) |
|---|---|
| **La Caisse & ses règles (7)** | `caisse-histoire` (fondée en 1952), `caisse-fonctionnement` (réserves fractionnaires), `caisse-statuts-retraits`, `caisse-solidite` (notée « solide »), `caisse-gros-clients` (plafond 10 %/client), `garantie-loi`, `conseil-epargne` |
| **Précédents & crises (5)** | `rumeur-1998` (éteinte en 1 semaine), `crise-2008` (transparence réussie), `val-morin-2009` (faillite d'une banque solvable voisine), `precedent-plafond` (effet contre-productif du plafonnement), `banques-paniques` |
| **Gouvernance & médias (3)** | `direction-actuelle` (communication rare, prêts Zone artisanale), `presse-locale` (*L'Écho de Brévanne*), `reseaux-locaux` |
| **Vie locale & économie (7)** | `agences-horaires`, `cafe-bourg`, `boulangerie`, `zone-artisanale`, `marche-hebdo`, `economie-vallee`, `ecole-parents` |

---

## Rejouer le run enregistré (sans appel LLM ni clé API)

Le dépôt inclut un run LLM complet enregistré et archivé : **[`data/runs/principal-g1-20261202-142250/`](data/runs/principal-g1-20261202-142250/)** (5,73 Mo).

- **Bilan mesuré :** 48 déposants (`principal.yaml`, graine 1, mode hybride `echeance = 3 s`, Système 1 `nli`, RAG PostgreSQL), **4 042 événements**, **501 pas**, **234 appels LLM** (89 réussis, 12 replis / 13 incidents tracés), **115 / 213 décisions prises seules par le Système 1**, **265 souvenirs**, **0 violation temporelle C6**, **0 rejet DLQ**, **défaut solvable à J6 09 h 15** (8 retraits, 41 perdants).
- **Vérification automatique :** `services.rejeu --verifier` → `identique: true` ; `services.indicateurs --verifier` → `ecart_max: 0.0` sur 501 pas ; `requetes/modele_unique.sql` → `0` anomalie.

```powershell
# 1. Rejouer le run dans Kafka (avec Godot et le tableau de bord ouverts) — zéro appel LLM :
.venv\Scripts\python -m services.rejeu --run principal-g1-20261202-142250 --rythme 0.5

# 2. Vérifications automatiques sans Docker ni clé API :
.venv\Scripts\python -m services.rejeu --run principal-g1-20261202-142250 --verifier
.venv\Scripts\python -m services.indicateurs --verifier principal-g1-20261202-142250

# 3. Ouvrir le tableau de bord sur l'historique du run (fonctionne même sans Docker) :
.venv\Scripts\python -m services.tableau
```

Dans Godot, ce run est également rejouable en un clic via **Comparer les runs passés → Rejouer**.

---

## Installation sur une autre machine

### Prérequis
- **Python 3.11+** *(testé en 3.14 sous Windows 11)*
- **Docker Desktop** *(Apache Kafka 3.9 KRaft, Kafka UI, PostgreSQL 17 + `pgvector`)*
- **Godot 4.7.2** *(pour la vue 3D ; facultatif pour le moteur CLI, le tableau de bord et les analyses SQL)*
- **Clés API gratuites** *(facultatives pour le rejeu ou `--sans-llm`)* : Groq, Mistral, Google AI Studio — voir [`docs/README_api_key.md`](docs/README_api_key.md)
- **Ollama** *(facultatif)* : exécute `qwen2.5:7b` localement ou via Tailscale (`OLLAMA_URL`). Si Ollama est absent au démarrage, sa part (25 % des petits modèles) est automatiquement redistribuée avant l'attribution.

### Installation pas à pas (Windows PowerShell)

```powershell
# 1. Créer l'environnement virtuel Python
python -m venv .venv

# 2. Installer PyTorch (choisir A ou B selon votre machine)
#    Option A — GPU NVIDIA (CUDA 12.8, recommandé pour e5 et mDeBERTa) :
.venv\Scripts\python -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
#    Option B — Sans GPU NVIDIA (CPU uniquement) :
.venv\Scripts\python -m pip install torch==2.11.0

# 3. Installer les dépendances Python
.venv\Scripts\python -m pip install -r requirements.txt

# 4. Préparer .env (ignoré par Git)
copy .env.example .env
#    Renseigner GROQ_API_KEY, MISTRAL_API_KEY, GEMINI_API_KEY, GODOT_EXE (et OLLAMA_URL si PC distant)

# 5. Démarrer Kafka + Kafka UI (:8080) + PostgreSQL+pgvector (:5433)
docker compose up -d

# 6. Valider les contrats JSON Schema et lancer les 83 tests automatiques
.venv\Scripts\python tools\validate_contracts.py
.venv\Scripts\python -m pytest -q tests
```

### Démarrage tout-en-un et interfaces

Double-cliquer sur **`lancer.bat`** (ou `.\lancer.ps1` ; ajouter `-SansGodot` sans Godot) après avoir lancé Docker Desktop. Pour arrêter : **`arreter.bat`** (`arreter.bat -Kafka` arrête aussi Docker).

| Interface | Adresse | Rôle |
|---|---|---|
| **Tableau de bord de l'IA** | http://127.0.0.1:8770 | 7 questions sur la fiabilité de l'IA (direct + historique), fiches de décision |
| **API Bridge (Swagger)** | http://127.0.0.1:8765/docs | Routes REST et WebSocket `/ws` entre Godot et Kafka |
| **Kafka UI** | http://localhost:8080 | Inspection visuelle des 8 topics et messages en direct |

---

## Paramétrer un run (nombre d'agents, mode, modèles)

Tout ce qui varie entre deux runs se règle dans [`configs/principal.yaml`](configs/principal.yaml), en ligne de commande ou dans Godot :

```powershell
# 1. Nombre d'agents (--deposants, s'ajoute aux 5 personnages principaux)
.venv\Scripts\python -m engine.run --config principal.yaml --deposants 40 --puits kafka,jsonl --rythme 0.5

# 2. Mode d'exécution (synchrone / asynchrone via l'échéance hybride --echeance)
.venv\Scripts\python -m engine.run --config principal.yaml --echeance 30   # quasi-synchrone (dans_le_pas)
.venv\Scripts\python -m engine.run --config principal.yaml --echeance 3    # hybride par défaut
.venv\Scripts\python -m engine.run --config principal.yaml --echeance 1    # fortement asynchrone (en_retard)

# 3. Modèles et Système 1 (catalogue dans configs/models.yaml, répartition dans configs/principal.yaml)
.venv\Scripts\python -m engine.run --config principal.yaml --sans-llm                     # 100 % règles, zéro quota
.venv\Scripts\python -m engine.run --graines 1-3 --systeme1 nli --etiquette s1-nli        # choix S1 : aucun|regle|nli|appris
.venv\Scripts\python -m engine.run --config scenarios\emergence.yaml --graines 1-5 --sans-llm

# 4. Vérifier les clés API et requêter l'historique Parquet en SQL (DuckDB)
.venv\Scripts\python tools\check_llm.py
.venv\Scripts\python -m services.archiveur --sql requetes\modele_unique.sql
.venv\Scripts\python -m services.archiveur --sql requetes\scenarios.sql
```

---

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `engine/` | Moteur de simulation Python (source de vérité) : horloge, monde, Caisse, agents, Système 1 (`systeme1.py`), bus JSON Schema + Kafka (`evenements.py`) |
| `llm/` | Passerelle LLM (`passerelle.py`), adaptateurs HTTP sans dépendance (`fournisseurs.py`), limiteurs RPM/TPM/RPD (`limites.py`), prompts et validation JSON (`prompts.py`) |
| `rag/` | Corpus fictif (`corpus.yaml`), embeddings locaux `multilingual-e5-small` (`plongement.py`), mémoire PostgreSQL + pgvector (`memoire.py`, `schema.sql`) |
| `services/` | `bridge.py` (FastAPI `/ws` + `/docs`), `indicateurs.py`, `rejeu.py`, `archiveur.py` (Parquet/DuckDB), `reconstitution.py`, `comparaison.py`, `metriques.py`, `tableau.py` & `tableau_web/` |
| `guichet/` | Projet Godot 4.7.2 (vue 3D pure, HUD, inspection d'agent, leviers, pathfinding A*, shaders) |
| `configs/` | Configurations de runs (`principal.yaml`, `baseline_regles.yaml`, `scenarios/`), catalogue des modèles (`models.yaml`), carte (`monde.json`) |
| `schemas/` | Contrat d'événements JSON Schema Draft 2020-12 (`envelope/v1.json` + 21 types `v1.json`) |
| `requetes/` | Requêtes SQL reproductibles sur l'historique Parquet/DuckDB et PostgreSQL |
| `tests/` | 83 tests automatiques (`pytest`) |
| `tools/` | `validate_contracts.py`, `check_llm.py`, `systeme1_apprentissage.py` |
| `docs/` | Rapport technique (`rapport_technique.pdf`), documentation PDF à jour et schémas SVG (`architecture_globale.svg`, `temps_hybride.svg`) |
| `data/runs/` | Run enregistré de référence (`principal-g1-20261202-142250`), rejouable sans appel LLM |
| `archives/` | Maquette Godot d'origine (avant séparation moteur/vue et passage aux LLM gratuits) |
