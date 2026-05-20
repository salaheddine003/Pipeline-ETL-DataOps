# Pipeline ETL DataOps

> **Auteur** : Salaheddine Abbar  
> **Cours** : DevOps & DataOps — Dr. Abdelhak Touiti  
> **Stack** : Python 3.12 · pandas · PostgreSQL 15 · Docker · pytest · GitHub Actions

---

## Principe fondamental

> **Transformer AVANT de stocker.**  
> Toutes les transformations sont effectuees en pandas. PostgreSQL ne recoit que des donnees propres et validees.

| Etape | Outil | Fichier |
|-------|-------|---------|
| Extract | `pd.read_csv()` | `src/extract.py` |
| Transform | pandas | `src/transform.py` |
| Load | SQLAlchemy + psycopg2 | `src/load.py` |

## Structure du projet

```
tp-devops/
  src/
    extract.py          # E : lit le CSV -> DataFrame brut
    transform.py        # T : clean() + aggregate_by_month() + aggregate_by_category()
    load.py             # L : ecrit les DataFrames dans PostgreSQL
    run.py              # Orchestrateur E->T->L + logging
  data/
    ventes.csv          # Fichier source (10 lignes, 2 invalides intentionnelles)
  tests/
    conftest.py         # Fixtures DataFrames + connexion DB
    test_transforms.py  # Tests unitaires pandas (SANS base de donnees)
    test_load.py        # Tests integration load dans PostgreSQL
  .github/
    workflows/
      ci.yml            # Workflow GitHub Actions
  docker-compose.yml
  requirements.txt
  pytest.ini
```

## Demarrage rapide

### 1. Lancer PostgreSQL avec Docker

```bash
docker-compose up -d
docker ps
docker exec -it etl_warehouse psql -U etl_user -d warehouse -c "\l"
```

### 2. Installer les dependances

```bash
pip install -r requirements.txt
```

### 3. Lancer le pipeline ETL

```bash
python src/run.py
```

### 4. Lancer les tests

```bash
# Tests unitaires pandas uniquement (pas besoin de PostgreSQL)
pytest -v tests/test_transforms.py

# Tests d'integration (necessite PostgreSQL)
pytest -v tests/test_load.py

# Tous les tests avec couverture
pytest -v --cov=src --cov-report=term-missing
```

## Donnees source

| id | client_email | date_vente | montant | categorie |
|----|-------------|------------|---------|-----------|
| 1 | alice@mail.com | 2024-01-05 | 120.50 | Electronique |
| 2 | bob@mail.com | 2024-01-12 | 45.00 | Vetements |
| 3 | alice@mail.com | 2024-01-18 | 320.00 | Electronique |
| 4 | carol@mail.com | 2024-02-03 | 89.90 | Maison |
| 5 | bob@mail.com | 2024-02-14 | 210.00 | Electronique |
| 6 | dave@mail.com | 2024-02-20 | 15.50 | Vetements |
| 7 | *(vide)* | 2024-03-01 | 60.00 | Maison |
| 8 | carol@mail.com | 2024-03-08 | 430.00 | Electronique |
| 9 | alice@mail.com | 2024-03-15 | 75.00 | Maison |
| 10 | eve@mail.com | 2024-03-22 | -10.00 | Vetements |

**Lignes invalides** : ligne 7 (email vide) et ligne 10 (montant negatif) — eliminées par `clean()`.

## Valeurs attendues apres transformation

- Lignes valides apres `clean()` : **8**
- CA total : **1 290,40 EUR**
- CA janvier : 485,50 — CA fevrier : 315,40 — CA mars : 505,00
- Mois distincts : **3**

## Variables d'environnement

| Variable | Valeur par defaut |
|----------|-------------------|
| `DATABASE_URL` | `postgresql://etl_user:etl_secret@localhost:5432/warehouse` |
