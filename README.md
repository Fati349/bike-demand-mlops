# bike-demand-mlops

Projet MLOps de bout en bout : prédiction de la demande de vélos en libre-service.
Il couvre la construction des variables, l'entraînement suivi avec MLflow, une API de prédiction (FastAPI),
le suivi de la dérive des données (drift), la conteneurisation (Docker) et l'intégration continue (GitHub Actions).

## Structure du projet

```
bike-demand-mlops/
├── data/                  # non versionné (ou géré avec DVC, optionnel)
├── src/
│   ├── features.py        # construction des variables (réutilisée par l'API !)
│   ├── train.py           # entraînement + suivi MLflow
│   └── evaluate.py        # évaluation du modèle
├── api/
│   ├── main.py            # FastAPI
│   └── schemas.py         # format des requêtes et réponses (Pydantic)
├── monitoring/
│   └── drift_report.py    # rapport de dérive des données
├── tests/                 # tests unitaires et d'intégration
├── Dockerfile
├── docker-compose.yml     # API + MLflow (+ monitoring)
├── requirements.txt
└── .github/workflows/ci.yml
```

## Principe clé

`src/features.py` est **la seule source** de la logique de construction des variables.
Elle est importée à la fois par `train.py` et par l'API, ce qui garantit que les données
vues en production sont transformées exactement comme à l'entraînement (pas de *training/serving skew*).

## Démarrage rapide

```bash
# 1. Environnement
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt

# 2. Entraînement (suivi dans MLflow)
python src/train.py

# 3. Évaluation
python src/evaluate.py

# 4. Lancer l'API en local
uvicorn api.main:app --reload
# Documentation interactive : http://localhost:8000/docs
```

## Avec Docker

```bash
docker compose up --build
```

- API : http://localhost:8000
- MLflow UI : http://localhost:5000

## Monitoring

```bash
python monitoring/drift_report.py
```

Génère un rapport comparant les données de référence (entraînement) aux données récentes de production.

## Tests

```bash
pytest tests/
```

## Intégration continue

Le workflow `.github/workflows/ci.yml` lance les tests à chaque push et pull request.

## Données

Le dossier `data/` n'est pas versionné dans Git. Placez-y le jeu de données
(ou récupérez-le avec `dvc pull` si DVC est configuré).
