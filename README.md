# Kaiju | Crisis Manager

Plateforme de gestion de crise pour Tokyork, une ville fictive régulièrement frappée par des kaijus. Trois rôles d'officiers (Quarter Coordinator, Logistics Coordinator, City Director) réservent, partagent et transfèrent des ressources critiques entre 5 quartiers, sous contrainte d'adjacence géographique, de seuil de rétention minimum, et d'un niveau de catastrophe (1 à 5, par quartier) qui débloque progressivement les actions permises. Les mises à jour de stock, les conflits entre demandes concurrentes et les changements de niveau sont diffusés en temps réel via WebSocket.

![Kaiju Crisis Manager](images/dashboard.png)

## Application déployée

- **https://kaiju-crisis.netlify.app/**

## Stack

- **Backend** : Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, JWT
- **Frontend** : React 19, TypeScript, Vite, Tailwind CSS v4
- **Temps réel** : WebSocket
- **Tests** : pytest

## Documentation

- [`docs/documentation-technique.md`](docs/documentation-technique.md) : comment le code est organisé, endpoint par endpoint, fichier par fichier
- [`docs/business-rules.md`](docs/business-rules.md) : le détail des règles métier (rétention, permissions) et leur justification
- [`docs/api-contract.md`](docs/api-contract.md) : le contrat exact de chaque endpoint et des événements WebSocket
- [`docs/api-tests.md`](docs/api-tests.md) : commandes `curl` pour tester l'API à la main
- [`docs/kaiju-recap.md`](docs/kaiju-recap.md) : récapitulatif des règles du sujet (quartiers, rôles, niveaux, ressources)
- [`docs/erd.pdf`](docs/erd.pdf) : diagramme entité-relation de la base

## Lancer le projet en local

Prérequis : Docker, Python 3.12, Node 22, pnpm.

### 1. Base de données

```bash
docker-compose up -d
```

Démarre Postgres sur `localhost:5433` (voir `docker-compose.yml`).

### 2. Backend

```bash
cd backend
cp .env.example .env      # renseigner DATABASE_URL et SECRET_KEY
pip install -r requirements.txt
alembic upgrade head
python -m app.seed        # peuple les 5 quartiers, 10 ressources, stocks initiaux
uvicorn app.main:app --reload --port 8000
```

API disponible sur `http://localhost:8000`, documentation interactive sur `http://localhost:8000/docs`.

### 3. Frontend

```bash
cd frontend
cp .env.example .env      # VITE_API_URL doit pointer vers le backend (ex: http://localhost:8000)
pnpm install
pnpm dev
```

Application sur `http://localhost:5173`.

## Tests

```bash
cd backend && pytest
```

30 tests couvrant l'authentification, l'adjacence, la rétention, la matrice de permissions par niveau, les transferts, les réquisitions et le contrat d'API. Détail dans `docs/documentation-technique.md`.

## Structure du dépôt

```
backend/    API FastAPI, modèles SQLAlchemy, migrations Alembic, tests
frontend/   Application React (Vite + Tailwind)
docs/       Documentation du projet
```
