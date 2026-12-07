# HOKODREAM Analytics

> **Projet fil rouge Data Analyst** — Python · SQL · PostgreSQL · Streamlit · Power BI

**FR** — Projet portfolio pour analyser les performances des contenus Instagram de HOKODREAM (vidéo / drone FPV). Le collecteur Python récupère déjà les métadonnées des publications sur plusieurs pages via l’API officielle.

**EN** — A data analytics portfolio project for HOKODREAM’s Instagram content. A Python client already collects paginated post metadata. Storage, dashboards and a synthetic-data demo are planned.

## État du projet

**Disponible dans le dépôt**

- [Collecteur Python](src/hokodream_analytics/instagram_client.py) : récupère l’identifiant, le type et la date de publication via l’API Instagram. Il suit les liens de pagination et rassemble les publications dans une seule liste.
- [Test automatisé de pagination](tests/test_instagram_client.py) : simule deux pages et vérifie que les cinq publications sont récupérées, sans appel réseau ni jeton réel.

**À venir** : valider les métriques d’engagement accessibles, transformer les données, les stocker dans PostgreSQL et construire les tableaux de bord Streamlit et Power BI. Une démo sur données synthétiques est prévue pour présenter le projet sans accès à l’API.

## Problème métier

Quels types de contenus HOKODREAM produisent de l'engagement ? Comment comparer les Reels, photos et autres publications sans interpréter à tort des métriques incomplètes ou des publications d'âges différents ?

Le collecteur récupère actuellement des métadonnées, pas des métriques d’engagement. Les données de démonstration seront identifiées comme synthétiques.

## Architecture cible

```text
Instagram (si API autorisée) ─┐
                              ├─> Collecte Python ─> Qualité / transformations ─> PostgreSQL
Données démo / CSV ───────────┘                                           │
                                                                         ├─> SQL / KPI
                                                                         ├─> Streamlit
                                                                         └─> Power BI Desktop
```

Ce schéma décrit l’architecture cible. À ce stade, seule la collecte Instagram est implémentée.

## Démarrage sur Windows

Prérequis : **Git**, **Python 3.12 ou plus récent**, **VS Code**. PostgreSQL sera installé lorsqu'on abordera la base de données.

```powershell
cd hokodream-analytics
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest
```

Si `py -3.12` n'est pas disponible, vérifie la version installée avec `py -0p`, puis adapte la commande. Le test de pagination peut être exécuté sans identifiants Instagram.

Voir [`docs/INSTALLATION_WINDOWS.md`](docs/INSTALLATION_WINDOWS.md) pour publier le dépôt sur GitHub et les commandes exactes.

## Documentation

- [Cahier des charges détaillé](docs/cahier_des_charges.md)
- [Roadmap et première mission](docs/roadmap.md)
- [Architecture et limites](docs/architecture.md)
- [Décisions et risques](docs/decisions.md)
- [Dictionnaire de données](docs/data_dictionary.md) (à compléter)
- [Définitions KPI](docs/kpi_definitions.md) (à compléter)

## Environnement, coût et sécurité

- Objectif de démarrage : **0 € de dépenses supplémentaires**.
- Aucun token, mot de passe, fichier `.env` réel ou donnée sensible ne doit être versionné.
- Seules des données synthétiques et autorisées seront rendues publiques.
- La collecte réelle nécessite un jeton Instagram valide, fourni via la variable d’environnement `INSTAGRAM_ACCESS_TOKEN`.
- Ce dépôt n'inclut pas de licence open source pour le moment : le choix sera fait explicitement avant toute réutilisation par des tiers.

## Objectif portfolio

Présenter une démarche complète : question métier, sources et qualité de données, Python / pandas, modélisation SQL, visualisations, interprétation, tests et limites. **Comprendre et pouvoir défendre tous les choix techniques.**
