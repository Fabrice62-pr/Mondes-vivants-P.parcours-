# GUICHET : la banque solide qui tombe parce qu'on la croit perdue

Simulation multi-agents d'un *bank run* dans la vallée fictive de **Brévanne**. Une population hybride (agents LLM gratuits de deux tailles + Système 1 local + agents à règles) échange des événements via **Apache Kafka**, s'appuie sur une mémoire **RAG (PostgreSQL + pgvector)**, et est visualisée en 3D dans **Godot** ainsi que sur un **tableau de bord d'audit de l'IA**.

---

## Documents du rendu

| Livrable | Emplacement dans le dépôt |
|---|---|
| **Rapport technique complet** *(question, architecture, choix, résultats, limites)* | [`docs/rapport_technique.pdf`](docs/rapport_technique.pdf) |
| **Schéma d'architecture, flux et stockages** | [`docs/architecture_globale.pdf`](docs/architecture_globale.pdf) |
| **Stack technologique et justifications** | [`docs/stack_technologique.pdf`](docs/stack_technologique.pdf) |
| **Explication complète du monde et des mécanismes** | [`docs/explication.pdf`](docs/explication.pdf) |
| **Graphe de connaissance d'un run réel** | [`docs/graphe_de_connaissance.pdf`](docs/graphe_de_connaissance.pdf) |
| **Contrat d'événements** *(enveloppe + 21 schémas JSON Schema, 8 topics)* | [`schemas/`](schemas/) et [`docs/evenements.md`](docs/evenements.md) |
| **Corpus fictif de la vallée de Brévanne** *(22 documents)* | [`rag/corpus.yaml`](rag/corpus.yaml) |
| **Run enregistré rejouable sans appel LLM** | [`data/runs/principal-g1-20261202-142250/`](data/runs/principal-g1-20261202-142250/) |

---

## Prérequis (installation sur une autre machine)

- **Python 3.11+** *(testé avec Python 3.14 sous Windows 11)*
- **Docker Desktop** *(lance Apache Kafka 3.9 KRaft, Kafka UI et PostgreSQL 17 + `pgvector`)*
- **Godot 4.7.2** *(pour la visualisation 3D ; facultatif pour lancer le moteur, le tableau de bord ou les analyses SQL)*
- **Clés API gratuites** *(facultatives pour le rejeu ou les runs `--sans-llm`)* : Groq, Mistral, Google AI Studio — voir [`docs/README_api_key.md`](docs/README_api_key.md)
- **Ollama** *(facultatif)* : exécute `qwen2.5:7b` en local (ou sur un second PC via Tailscale). Si Ollama n'est pas joignable au démarrage, sa part (25 % des petits modèles) est automatiquement redistribuée aux autres petits modèles avant l'attribution.

---

## Installation pas à pas

Depuis la racine du dépôt (`Mondes-vivants-P.parcours/`) sous Windows PowerShell :

```powershell
# 1. Créer l'environnement virtuel Python
python -m venv .venv

# 2. Installer PyTorch (choisir UNE des deux lignes selon votre machine)
#    Option A — Machine avec GPU NVIDIA (CUDA 12.8, recommandé pour e5 et mDeBERTa) :
.venv\Scripts\python -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
#    Option B — Machine sans GPU NVIDIA (CPU uniquement) :
.venv\Scripts\python -m pip install torch==2.11.0

# 3. Installer les dépendances Python
.venv\Scripts\python -m pip install -r requirements.txt

# 4. Préparer la configuration locale (.env n'est jamais versionné)
copy .env.example .env
#    Renseigner dans .env :
#    - GROQ_API_KEY, MISTRAL_API_KEY, GEMINI_API_KEY (pour les runs avec LLM)
#    - GODOT_EXE=C:\chemin\vers\Godot_v4.7.2-stable_win64.exe (pour lancer.bat)
#    - OLLAMA_URL=http://IP_PC_OLLAMA:11434/v1 (facultatif si Ollama est sur un autre PC)

# 5. Démarrer Kafka + Kafka UI (http://localhost:8080) + PostgreSQL+pgvector (127.0.0.1:5433)
docker compose up -d

# 6. Vérifier les contrats, les schémas et les tests automatiques
.venv\Scripts\python tools\validate_contracts.py
.venv\Scripts\python -m pytest -q tests
```

*(Sous Linux/macOS, remplacer `.venv\Scripts\python` par `.venv/bin/python` et lancer les services Python manuellement.)*

---

## Démarrage rapide (tout-en-un)

1. Démarrer **Docker Desktop**.
2. Double-cliquer sur **`lancer.bat`** (ou exécuter `.\lancer.ps1` ; ajouter `-SansGodot` pour ne pas ouvrir Godot).
   Le script démarre Kafka, PostgreSQL, le bridge FastAPI (`:8765`), le service d'indicateurs, le tableau de bord IA (`:8770`), puis ouvre **Godot**.
3. Dans Godot, choisir une configuration (ou **Comparer les runs passés → Rejouer**) et cliquer sur **Lancer**.
4. Pour arrêter : **`arreter.bat`** (`arreter.bat -Kafka` arrête aussi les conteneurs Docker).

| Interface | Adresse | Rôle |
|---|---|---|
| **Tableau de bord de l'IA** | http://127.0.0.1:8770 | 7 questions sur la fiabilité de l'IA (direct + historique), fiches de décision |
| **API Bridge (Swagger)** | http://127.0.0.1:8765/docs | Routes REST et WebSocket `/ws` entre Godot et Kafka |
| **Kafka UI** | http://localhost:8080 | Inspection visuelle des 8 topics et messages en direct |

---

## Rejouer le run enregistré (sans appel LLM ni clé API)

Le dépôt inclut un run LLM complet déjà enregistré et archivé :
**`principal-g1-20261202-142250`** *(48 déposants, mode hybride `echeance = 3 s`, Système 1 `nli`, RAG PostgreSQL, 234 appels LLM, défaut solvable à J6 09 h 15, 0 violation temporelle C6, 0 rejet DLQ)*.

```powershell
# Rejouer le run dans Kafka (avec Godot et le tableau de bord ouverts) — zéro appel LLM :
.venv\Scripts\python -m services.rejeu --run principal-g1-20261202-142250 --rythme 0.5

# Vérifications automatiques sans Docker ni clé API :
.venv\Scripts\python -m services.rejeu --run principal-g1-20261202-142250 --verifier
.venv\Scripts\python -m services.indicateurs --verifier principal-g1-20261202-142250

# Explorer le run dans le tableau de bord (mode Historique, fonctionne même sans Docker) :
.venv\Scripts\python -m services.tableau
```

Dans Godot, ce run est également rejouable en un clic via **Comparer les runs passés → Rejouer**.

---

## Paramétrer la simulation (agents, mode d'exécution, modèles)

Tout ce qui varie entre deux runs se règle dans [`configs/principal.yaml`](configs/principal.yaml) (dont héritent les autres scénarios) ou directement en ligne de commande et dans Godot, sans toucher au code.

### 1. Choisir le nombre d'agents

- **CLI :** `--deposants N` (s'ajoute aux 5 personnages principaux : boulangère, retraité, entrepreneur, employé, direction).
- **Config :** `population.deposants` (45 par défaut, soit 50 habitants) et `population.part_regles` (0,25 par défaut) dans [`configs/principal.yaml`](configs/principal.yaml).
- **Godot :** champ *Déposants* dans le panneau de lancement.

```powershell
# Exemple : 40 déposants ordinaires (45 habitants au total), publié vers Kafka et fichiers
.venv\Scripts\python -m engine.run --config principal.yaml --deposants 40 --puits kafka,jsonl --rythme 0.5

# Exemple : 140 déposants (test d'échelle), sans appel LLM
.venv\Scripts\python -m engine.run --config scenarios\emergence.yaml --deposants 140 --sans-llm
```

### 2. Choisir le mode d'exécution (synchrone / asynchrone via le traitement hybride)

Les modes synchrone et asynchrone sont réunis dans un **traitement hybride unique** piloté par l'échéance d'attente réelle par pas (`--echeance`, ou `hybride.echeance_s` dans [`configs/principal.yaml`](configs/principal.yaml), ou curseur 1 à 10 s dans Godot) :

- **Réponse arrivée avant l'échéance → voie synchrone (`decision.made.voie = dans_le_pas`)** : appliquée dans le pas courant (`t_sim = t_sim_contexte`).
- **Réponse arrivée après l'échéance → voie asynchrone (`decision.made.voie = en_retard`)** : appliquée au pas où elle arrive, datée de l'instant de réflexion (`t_sim_contexte < t_sim`).

```powershell
# Comportement quasi-synchrone (attente longue par pas : la majorité des réponses arrivent dans le pas)
.venv\Scripts\python -m engine.run --config principal.yaml --echeance 30

# Comportement hybride par défaut (échéance 3 s)
.venv\Scripts\python -m engine.run --config principal.yaml --echeance 3

# Comportement fortement asynchrone (échéance courte : les modèles rapides agissent avant les lents)
.venv\Scripts\python -m engine.run --config principal.yaml --echeance 1
```

### 3. Choisir les modèles et le Système 1

- **Catalogue des modèles et fournisseurs :** [`configs/models.yaml`](configs/models.yaml)
  - Grands modèles (personnages principaux) : `gpt-oss-120b` (Groq), `gemma-31b` (Google AI Studio).
  - Petits modèles (déposants ordinaires) : `ministral-8b` (Mistral, 60 %), `qwen2.5-7b-local` (Ollama local, 25 %), `gpt-oss-20b` (Groq, 15 %).
- **Modifier la répartition ou un modèle :** éditer `population.repartition_petits` ou `personnages_principaux[].modele` dans [`configs/principal.yaml`](configs/principal.yaml). Pour remplacer le modèle local par une API compatible OpenAI (ou Gemini), seuls `configs/models.yaml`, `configs/principal.yaml` et `.env` sont à éditer (aucune ligne de Python).
- **Sans aucun appel LLM (100 % règles, zéro quota) :** `--sans-llm` ou `--config baseline_regles.yaml`.
- **Choisir le moteur du Système 1 local :** `--systeme1 aucun | regle | nli | appris` (`nli` par défaut : mDeBERTa-v3 local).

```powershell
# Vérifier les clés API et les modèles disponibles
.venv\Scripts\python tools\check_llm.py --list
.venv\Scripts\python tools\check_llm.py

# Lancer 5 graines d'un scénario sans LLM
.venv\Scripts\python -m engine.run --config scenarios\emergence.yaml --graines 1-5 --sans-llm

# Comparer les moteurs du Système 1 avec des étiquettes de série
.venv\Scripts\python -m engine.run --graines 1-3 --systeme1 aucun --etiquette reference
.venv\Scripts\python -m engine.run --graines 1-3 --systeme1 regle --etiquette s1-regle
.venv\Scripts\python -m engine.run --graines 1-3 --systeme1 nli --etiquette s1-nli
```

---

## Interroger l'historique en SQL (Parquet + DuckDB)

Chaque run terminé est archivé en 13 tables Parquet dans `data/runs/<run_id>/archive/`. DuckDB permet d'exécuter les requêtes reproductibles de [`requetes/`](requetes/) sans serveur :

```powershell
.venv\Scripts\python -m services.archiveur --sql requetes\scenarios.sql
.venv\Scripts\python -m services.archiveur --sql requetes\modele_unique.sql   # Vérifie 0 changement de modèle par agent
.venv\Scripts\python -m services.archiveur --sql requetes\etiquettes.sql      # Compare les séries (référence vs S1)
.venv\Scripts\python -m services.archiveur --requete "SELECT config, count(*) FROM runs GROUP BY config"
.venv\Scripts\python -m services.reconstitution                               # Résume et archive les runs interrompus
```

---

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `engine/` | Moteur de simulation Python (source de vérité) : horloge, monde, Caisse, agents, Système 1 (`systeme1.py`), bus JSON Schema + Kafka (`evenements.py`) |
| `llm/` | Passerelle LLM (`passerelle.py`), adaptateurs HTTP sans dépendance (`fournisseurs.py`), limiteurs RPM/TPM/RPD (`limites.py`), prompts et validation JSON (`prompts.py`) |
| `rag/` | Corpus de la vallée (`corpus.yaml`), embeddings locaux `multilingual-e5-small` (`plongement.py`), mémoire PostgreSQL + pgvector (`memoire.py`, `schema.sql`) |
| `services/` | `bridge.py` (FastAPI WebSocket `/ws` + REST `/docs`), `indicateurs.py` (recalcul ICC + retard), `rejeu.py`, `archiveur.py` (Parquet/DuckDB), `reconstitution.py`, `comparaison.py`, `metriques.py`, `tableau.py` & `tableau_web/` |
| `guichet/` | Projet Godot 4.7.2 (vue 3D pure, HUD, inspection d'agent, leviers, pathfinding A*, shaders) |
| `configs/` | Configurations de runs (`principal.yaml`, `baseline_regles.yaml`, `scenarios/`), catalogue des modèles (`models.yaml`), carte (`monde.json`) |
| `schemas/` | Contrat d'événements JSON Schema Draft 2020-12 (`envelope/v1.json` + 21 types `v1.json`) |
| `requetes/` | Requêtes SQL reproductibles sur l'historique Parquet/DuckDB et PostgreSQL |
| `tests/` | Suite de tests automatiques (`pytest`) |
| `tools/` | `validate_contracts.py`, `check_llm.py`, `systeme1_apprentissage.py` |
| `docs/` | Rapport technique et documentation PDF à jour (`rapport_technique.pdf`, `architecture_globale.pdf`, `explication.pdf`, `graphe_de_connaissance.pdf`, `stack_technologique.pdf`) |
| `data/runs/` | Run enregistré de référence (`principal-g1-20261202-142250`), rejouable sans appel LLM |
| `archives/` | Maquette Godot d'origine (avant séparation moteur/vue et passage aux LLM gratuits) |
