# Curriculum DBT

## Niveau 1 — Fondamentaux

### Q1 — Théorie : Modèles DBT
**Question :** Qu'est-ce qu'un modèle DBT ? Quelle est la différence entre une `view`, une `table` et une `incremental` materialization ?
**Réponse attendue :**
- Un modèle DBT est un fichier `.sql` qui contient un SELECT — DBT s'occupe de créer l'objet en base.
- `view` : recréée à chaque run, aucun stockage, lente à lire.
- `table` : recréée entièrement à chaque run, données stockées, rapide à lire.
- `incremental` : n'insère/met à jour que les nouvelles lignes, idéal pour les grandes tables.
**Indice :** `{{ config(materialized='table') }}` en haut du fichier SQL.
**Points :** 10 XP

### E1 — Exercice : Premier modèle staging
**Contexte :** Tu as une source `raw.orders` avec les colonnes : `id`, `cust_id`, `amt`, `stat`, `ts_created`.
**Consigne :** Crée un modèle `stg_orders.sql` qui renomme les colonnes proprement et caste les types.
**Correction :**
```sql
-- models/staging/stg_orders.sql
{{ config(materialized='view') }}

SELECT
    id           AS order_id,
    cust_id      AS customer_id,
    amt          AS amount,
    stat         AS status,
    ts_created   AS created_at
FROM {{ source('raw', 'orders') }}
```
**Critères de réussite :** `{{ source() }}` utilisé (pas un nom de table hardcodé), colonnes renommées, materialized='view' pour staging.
**Points :** 25 XP

---

### Q2 — Théorie : Sources et Ref
**Question :** Quelle est la différence entre `{{ source('schema', 'table') }}` et `{{ ref('model') }}` dans DBT ?
**Réponse attendue :**
- `source()` référence une table externe (raw data, hors DBT), définie dans `sources.yml`. Permet la freshness check et la documentation.
- `ref()` référence un autre modèle DBT. DBT en déduit le DAG et garantit l'ordre d'exécution.
**Indice :** Le DAG (Directed Acyclic Graph) représente les dépendances entre modèles.
**Points :** 10 XP

### E2 — Exercice : Chaîne de modèles
**Contexte :** Tu as `stg_orders` (staging) et tu veux créer `int_orders_enriched` (intermediate) qui joint orders et customers.
**Consigne :** Écris `int_orders_enriched.sql` qui joint `stg_orders` et `stg_customers` sur `customer_id`.
**Correction :**
```sql
-- models/intermediate/int_orders_enriched.sql
{{ config(materialized='view') }}

SELECT
    o.order_id,
    o.amount,
    o.status,
    o.created_at,
    c.customer_name,
    c.country
FROM {{ ref('stg_orders') }} o
LEFT JOIN {{ ref('stg_customers') }} c
    ON o.customer_id = c.customer_id
```
**Critères de réussite :** `ref()` utilisé pour les deux modèles (pas de nom de table hardcodé).
**Points :** 25 XP

---

## Niveau 2 — Core

### Q3 — Théorie : Tests DBT
**Question :** Quels sont les 4 tests génériques DBT et que vérifient-ils ? Comment les déclarer dans un fichier `.yml` ?
**Réponse attendue :**
- `unique` : chaque valeur est unique dans la colonne.
- `not_null` : aucune valeur NULL.
- `accepted_values` : les valeurs appartiennent à une liste définie.
- `relationships` : intégrité référentielle (FK vers une autre table).
**Indice :**
```yaml
columns:
  - name: order_id
    tests:
      - unique
      - not_null
```
**Points :** 10 XP

### E3 — Exercice : Tests sur un modèle
**Contexte :** Modèle `stg_orders(order_id, customer_id, amount, status, created_at)`.
**Consigne :** Écris le fichier `stg_orders.yml` avec les tests appropriés pour chaque colonne.
**Correction :**
```yaml
version: 2

models:
  - name: stg_orders
    columns:
      - name: order_id
        tests:
          - unique
          - not_null
      - name: customer_id
        tests:
          - not_null
          - relationships:
              to: ref('stg_customers')
              field: customer_id
      - name: amount
        tests:
          - not_null
      - name: status
        tests:
          - accepted_values:
              values: ['pending', 'completed', 'cancelled', 'refunded']
      - name: created_at
        tests:
          - not_null
```
**Critères de réussite :** unique + not_null sur la PK, relationships sur la FK, accepted_values sur le status.
**Points :** 25 XP

---

### Q4 — Théorie : Snapshots
**Question :** À quoi servent les snapshots DBT ? Quand choisir `strategy='timestamp'` vs `strategy='check'` ?
**Réponse attendue :** Les snapshots capturent l'évolution historique d'une table (SCD Type 2). `timestamp` utilise une colonne `updated_at` pour détecter les changements — c'est plus fiable et performant. `check` compare toutes les colonnes listées — utile si la source n'a pas de colonne `updated_at`, mais plus lent.
**Indice :** DBT ajoute automatiquement `dbt_valid_from`, `dbt_valid_to`, `dbt_scd_id`.
**Points :** 10 XP

### E4 — Exercice : Snapshot complet
**Contexte :** Table source `raw.products(product_id, name, price, category, updated_at)`.
**Consigne :** Crée un snapshot `snap_products.sql` avec la stratégie timestamp.
**Correction :**
```sql
{% snapshot snap_products %}
{{
  config(
    target_schema='snapshots',
    unique_key='product_id',
    strategy='timestamp',
    updated_at='updated_at',
    invalidate_hard_deletes=True,
  )
}}

SELECT
    product_id,
    name,
    price,
    category,
    updated_at
FROM {{ source('raw', 'products') }}

{% endsnapshot %}
```
**Critères de réussite :** `unique_key` défini, `strategy='timestamp'`, `updated_at` pointant vers la bonne colonne, `invalidate_hard_deletes=True` pour gérer les suppressions.
**Points :** 25 XP

---

## Niveau 3 — Avancé

### Q5 — Théorie : Macros
**Question :** Qu'est-ce qu'une macro DBT ? Donne un exemple concret où une macro évite la duplication de code.
**Réponse attendue :** Une macro est une fonction Jinja réutilisable définie dans `macros/`. Elle évite de répéter la même logique dans plusieurs modèles. Exemple classique : une macro `cents_to_dollars(column)` qui divise par 100 et arrondit, réutilisée dans tous les modèles financiers.
**Indice :** `{% macro nom(arg) %} ... {% endmacro %}` dans `macros/nom.sql`.
**Points :** 10 XP

### E5 — Exercice : Créer et utiliser une macro
**Contexte :** Plusieurs modèles ont besoin de convertir des timestamps UTC en heure de Paris.
**Consigne :** Crée une macro `to_paris_time(column)` et utilise-la dans un modèle.
**Correction :**
```sql
-- macros/to_paris_time.sql
{% macro to_paris_time(column) %}
    TIMESTAMP(DATETIME({{ column }}, 'Europe/Paris'))
{% endmacro %}
```
```sql
-- models/stg_events.sql
SELECT
    event_id,
    {{ to_paris_time('event_timestamp') }} AS event_timestamp_paris,
    event_type
FROM {{ source('raw', 'events') }}
```
**Critères de réussite :** Macro dans `macros/`, paramètre correct, utilisée avec `{{ }}` dans le modèle.
**Points :** 25 XP

---

### Q6 — Théorie : Packages DBT
**Question :** Qu'est-ce que `dbt_utils` et cite 3 fonctions utiles qu'il apporte.
**Réponse attendue :** `dbt_utils` est un package communautaire (dbt-labs) qui étend DBT avec des macros et tests réutilisables. Fonctions utiles :
1. `dbt_utils.generate_surrogate_key(['col1', 'col2'])` — génère une clé de substitution MD5.
2. `dbt_utils.union_relations([ref('a'), ref('b')])` — union de plusieurs modèles avec harmonisation des colonnes.
3. `dbt_utils.date_spine(...)` — génère une séquence de dates (utile pour les tables de dimensions dates).
**Indice :** `packages.yml` à la racine du projet DBT.
**Points :** 10 XP

### E6 — Exercice : Surrogate key
**Contexte :** Modèle `int_orders_enriched` sans clé de substitution stable.
**Consigne :** Ajoute une surrogate key basée sur `order_id` et `customer_id` en utilisant `dbt_utils`.
**Correction :**
```sql
-- packages.yml (à la racine)
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.0.0", "<2.0.0"]

-- modèle
SELECT
    {{ dbt_utils.generate_surrogate_key(['order_id', 'customer_id']) }} AS sk_order,
    order_id,
    customer_id,
    amount,
    status
FROM {{ ref('stg_orders') }}
```
**Critères de réussite :** `packages.yml` correct, `generate_surrogate_key` avec liste de colonnes.
**Points :** 25 XP

---

## Niveau 4 — Real-world

### Q7 — Théorie : CI/CD DBT
**Question :** Comment mettre en place un CI basique pour un projet DBT ? Que doit-il vérifier avant un merge ?
**Réponse attendue :** Un pipeline CI pour DBT doit : (1) lancer `dbt compile` pour vérifier la syntaxe, (2) lancer `dbt test` sur un schéma de test (slim CI avec `--select state:modified+`), (3) vérifier la documentation avec `dbt docs generate`. En GitHub Actions, on utilise `dbt-core` installé via pip, avec des secrets pour les credentials GCP/BQ.
**Indice :** `--select state:modified+` ne teste que les modèles modifiés et leurs dépendants.
**Points :** 10 XP

### E7 — Exercice : GitHub Actions pour DBT
**Contexte :** Projet DBT avec BigQuery comme warehouse.
**Consigne :** Écris un fichier `.github/workflows/dbt-ci.yml` minimaliste qui lance les tests sur chaque Pull Request.
**Correction :**
```yaml
name: DBT CI

on:
  pull_request:
    branches: [main]

jobs:
  dbt-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dbt
        run: pip install dbt-bigquery

      - name: Authenticate GCP
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - name: DBT compile
        run: dbt compile --profiles-dir .

      - name: DBT test (modified only)
        run: dbt test --select state:modified+ --profiles-dir .
        env:
          DBT_TARGET: ci
```
**Critères de réussite :** Trigger sur PR, authentification GCP via secret, compile + test, `--select state:modified+`.
**Points :** 25 XP
