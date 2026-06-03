# Tutor for Interview — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Construire un skill Claude Code `/tutor` qui conduit des sessions d'apprentissage de 10-15 min sur DBT, SQL, GCP et Power BI, avec gamification (XP, streaks, badges) et progression persistée entre sessions.

**Architecture:** Un custom command Claude Code (`.claude/commands/tutor.md`) qui lit `memory/progress.md` pour l'état, pioche dans les fichiers curriculum par topic, anime une session Q/R + exercice, et réécrit la progression en mémoire.

**Tech Stack:** Claude Code custom commands, Markdown (curriculum + mémoire), ASCII art dashboard terminal.

---

## Fichiers à créer

| Fichier | Rôle |
|---------|------|
| `CLAUDE.md` | Instructions projet pour Claude Code |
| `.claude/commands/tutor.md` | Skill principal invoqué via `/tutor` |
| `curriculum/sql.md` | Questions + exercices SQL, 4 niveaux |
| `curriculum/dbt.md` | Questions + exercices DBT, 4 niveaux |
| `curriculum/gcp.md` | Questions + exercices GCP, 4 niveaux |
| `curriculum/powerbi.md` | Questions + exercices Power BI, 4 niveaux |
| `memory/progress.md` | État de progression, XP, streaks, badges |

---

## Task 1 : Scaffold structure + CLAUDE.md

**Files:**
- Create: `CLAUDE.md`
- Create: `.claude/commands/.gitkeep`
- Create: `curriculum/.gitkeep`
- Create: `memory/.gitkeep`

- [ ] **Step 1 : Créer les répertoires**

```bash
mkdir -p .claude/commands curriculum memory
```

- [ ] **Step 2 : Créer CLAUDE.md**

Contenu exact :

```markdown
# Tutor for Interview

Projet de tutorat technique interactif. L'utilisateur lance `/tutor` pour démarrer une session d'apprentissage.

## Contexte
- Topics : DBT, SQL, GCP, Power BI
- Sessions courtes (10-15 min) : une question théorique + un exercice pratique
- Mémoire persistée dans `memory/progress.md`
- Curriculum dans `curriculum/<topic>.md`

## Comportement pédagogique
- Toujours patient, bienveillant et précis
- Donner des exemples concrets tirés de vrais cas data
- Si l'utilisateur est bloqué, donner un indice avant la correction
- Adapter le niveau de langue : français courant, termes techniques en anglais
- Ne jamais tourner autour du pot : corriger clairement les erreurs

## Important
- Lire `memory/progress.md` au début de chaque session `/tutor`
- Écrire dans `memory/progress.md` à la fin de chaque session
- Ne jamais inventer de progression — toujours lire le fichier réel
```

- [ ] **Step 3 : Commit**

```bash
git add CLAUDE.md .claude/ curriculum/ memory/
git commit -m "feat: scaffold project structure and CLAUDE.md"
```

---

## Task 2 : Initialiser memory/progress.md

**Files:**
- Create: `memory/progress.md`

- [ ] **Step 1 : Valider que le fichier n'existe pas**

```bash
ls memory/
```
Attendu : vide ou absent.

- [ ] **Step 2 : Créer memory/progress.md**

Contenu exact :

```markdown
# Progression — Tutor for Interview

## Méta
Session actuelle: 0
XP total: 0
Streak actuel: 0
Dernière session: —
Calibrage complété: non

## Topics

### DBT
Niveau actuel: 1
Questions complétées: []
Exercices complétés: []
Questions à revoir: []
XP topic: 0

### SQL
Niveau actuel: 1
Questions complétées: []
Exercices complétés: []
Questions à revoir: []
XP topic: 0

### GCP
Niveau actuel: 1
Questions complétées: []
Exercices complétés: []
Questions à revoir: []
XP topic: 0

### Power BI
Niveau actuel: 1
Questions complétées: []
Exercices complétés: []
Questions à revoir: []
XP topic: 0

## Badges obtenus
(aucun pour l'instant)

## Historique sessions
(aucune session pour l'instant)
```

- [ ] **Step 3 : Commit**

```bash
git add memory/progress.md
git commit -m "feat: initialize empty progress memory"
```

---

## Task 3 : Curriculum SQL

**Files:**
- Create: `curriculum/sql.md`

- [ ] **Step 1 : Créer curriculum/sql.md**

Contenu exact :

````markdown
# Curriculum SQL

## Niveau 1 — Fondamentaux

### Q1 — Théorie : JOIN
**Question :** Quelle est la différence entre `INNER JOIN`, `LEFT JOIN` et `FULL OUTER JOIN` ? Donne un exemple de cas d'usage pour chacun.
**Réponse attendue :**
- INNER JOIN : retourne uniquement les lignes qui ont une correspondance dans les deux tables.
- LEFT JOIN : retourne toutes les lignes de la table gauche, et les correspondances de droite (NULL si pas de match).
- FULL OUTER JOIN : retourne toutes les lignes des deux tables, NULL là où il n'y a pas de correspondance.
**Indice :** Pense à une table `orders` et une table `customers`. Que se passe-t-il avec un client sans commande ?
**Points :** 10 XP

### E1 — Exercice : Agrégation avec JOIN
**Contexte :** Tu as deux tables :
- `orders(order_id, customer_id, amount, status)`
- `customers(customer_id, name, country)`

**Consigne :** Écris une requête qui retourne le nom de chaque client et le montant total de ses commandes. Inclure les clients qui n'ont aucune commande (montant = 0 dans ce cas).

**Correction :**
```sql
SELECT
    c.name,
    COALESCE(SUM(o.amount), 0) AS total_amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY total_amount DESC;
```
**Critères de réussite :** LEFT JOIN utilisé, COALESCE pour gérer les NULL, GROUP BY correct.
**Points :** 25 XP

---

### Q2 — Théorie : GROUP BY et HAVING
**Question :** Quelle est la différence entre `WHERE` et `HAVING` ? Pourquoi ne peut-on pas utiliser une fonction d'agrégation dans un `WHERE` ?
**Réponse attendue :** WHERE filtre les lignes AVANT l'agrégation. HAVING filtre APRÈS. Les fonctions d'agrégation (SUM, COUNT, AVG) s'appliquent à des groupes, donc elles n'existent pas encore au moment où WHERE s'exécute.
**Indice :** Dans quel ordre SQL exécute-t-il FROM, WHERE, GROUP BY, HAVING, SELECT ?
**Points :** 10 XP

### E2 — Exercice : HAVING
**Contexte :** Table `orders(order_id, customer_id, amount, status)`.
**Consigne :** Retourne les `customer_id` qui ont passé plus de 3 commandes avec un statut `'completed'` et dont le montant total dépasse 500.
**Correction :**
```sql
SELECT
    customer_id,
    COUNT(*) AS nb_orders,
    SUM(amount) AS total_amount
FROM orders
WHERE status = 'completed'
GROUP BY customer_id
HAVING COUNT(*) > 3 AND SUM(amount) > 500;
```
**Critères de réussite :** WHERE pour filtrer le statut avant GROUP BY, HAVING pour les conditions post-agrégation.
**Points :** 25 XP

---

### Q3 — Théorie : CTE
**Question :** Qu'est-ce qu'un CTE (Common Table Expression) ? Quelle est sa différence avec une sous-requête ?
**Réponse attendue :** Un CTE est une requête nommée définie avec `WITH nom AS (...)` qui peut être réutilisée dans la requête principale. Contrairement à une sous-requête inline, il est lisible, réutilisable dans la même requête, et certains moteurs peuvent le matérialiser pour des performances meilleures.
**Indice :** `WITH cte AS (SELECT ...) SELECT * FROM cte`
**Points :** 10 XP

### E3 — Exercice : CTE
**Contexte :** Table `orders(order_id, customer_id, amount, created_at)`.
**Consigne :** Avec un CTE, calcule d'abord le montant total par client, puis retourne uniquement les clients dont le total est supérieur à la moyenne globale.
**Correction :**
```sql
WITH customer_totals AS (
    SELECT customer_id, SUM(amount) AS total
    FROM orders
    GROUP BY customer_id
),
global_avg AS (
    SELECT AVG(total) AS avg_total FROM customer_totals
)
SELECT ct.customer_id, ct.total
FROM customer_totals ct
CROSS JOIN global_avg ga
WHERE ct.total > ga.avg_total;
```
**Critères de réussite :** Deux CTEs chaînés, CROSS JOIN ou sous-requête scalaire pour la moyenne.
**Points :** 25 XP

---

## Niveau 2 — Core

### Q4 — Théorie : Window Functions
**Question :** Explique comment fonctionne `ROW_NUMBER()`. Quelle est la différence avec `RANK()` et `DENSE_RANK()` en cas d'ex-aequo ?
**Réponse attendue :**
- ROW_NUMBER() : numéro unique séquentiel, pas d'ex-aequo (1, 2, 3, 4).
- RANK() : ex-aequo reçoivent le même rang, le suivant saute (1, 2, 2, 4).
- DENSE_RANK() : ex-aequo reçoivent le même rang, le suivant ne saute pas (1, 2, 2, 3).
**Indice :** `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`
**Points :** 10 XP

### E4 — Exercice : Window Function avec PARTITION BY
**Contexte :** Table `orders(order_id, customer_id, amount, created_at)`.
**Consigne :** Pour chaque client, numérote ses commandes par date croissante (1ère commande = 1, 2ème = 2, etc.). Affiche `order_id`, `customer_id`, `created_at`, et le numéro de commande.
**Correction :**
```sql
SELECT
    order_id,
    customer_id,
    created_at,
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at) AS order_number
FROM orders;
```
**Critères de réussite :** PARTITION BY customer_id, ORDER BY created_at, ROW_NUMBER() correct.
**Points :** 25 XP

---

### Q5 — Théorie : LAG et LEAD
**Question :** À quoi servent `LAG()` et `LEAD()` ? Donne un cas d'usage concret en analytics data.
**Réponse attendue :** LAG() accède à la ligne précédente dans la fenêtre, LEAD() à la ligne suivante. Cas d'usage : calculer la variation de chiffre d'affaires par rapport au mois précédent, ou détecter des événements consécutifs.
**Indice :** `LAG(montant, 1, 0) OVER (ORDER BY date)` — le 3ème argument est la valeur par défaut si pas de ligne précédente.
**Points :** 10 XP

### E5 — Exercice : Variation mensuelle
**Contexte :** Table `monthly_revenue(month DATE, revenue NUMERIC)`.
**Consigne :** Calcule pour chaque mois le revenu, le revenu du mois précédent, et la variation en pourcentage.
**Correction :**
```sql
SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER (ORDER BY month))
        / NULLIF(LAG(revenue) OVER (ORDER BY month), 0) * 100,
        2
    ) AS pct_change
FROM monthly_revenue
ORDER BY month;
```
**Critères de réussite :** LAG correct, NULLIF pour éviter la division par zéro, arrondi.
**Points :** 25 XP

---

## Niveau 3 — Avancé

### Q6 — Théorie : Optimisation BigQuery
**Question :** Cite 3 bonnes pratiques pour optimiser le coût et la performance d'une requête BigQuery.
**Réponse attendue (au moins 3 parmi) :**
1. Sélectionner uniquement les colonnes nécessaires (éviter `SELECT *` sur tables larges).
2. Utiliser des tables partitionnées et filtrer sur la colonne de partition (WHERE date = ...).
3. Utiliser le clustering pour les colonnes fréquemment filtrées après la partition.
4. Éviter les self-joins et les subqueries corrélées.
5. Utiliser APPROX_COUNT_DISTINCT au lieu de COUNT(DISTINCT) quand la précision exacte n'est pas critique.
**Indice :** BigQuery facture au volume de données scannées — comment réduire ce volume ?
**Points :** 10 XP

### E6 — Exercice : Réécriture optimisée
**Contexte :** Requête lente sur BigQuery :
```sql
SELECT *
FROM `projet.dataset.events`
WHERE DATE(event_timestamp) = '2026-01-15'
AND event_type = 'purchase';
```
La table `events` est partitionnée sur `event_timestamp` (TIMESTAMP) et clusterisée sur `event_type`.
**Consigne :** Réécris cette requête pour qu'elle exploite le partitionnement et le clustering.
**Correction :**
```sql
SELECT event_id, user_id, event_type, event_timestamp, amount
FROM `projet.dataset.events`
WHERE event_timestamp >= TIMESTAMP('2026-01-15')
  AND event_timestamp < TIMESTAMP('2026-01-16')
  AND event_type = 'purchase';
```
**Critères de réussite :** Remplacer DATE(event_timestamp) par un filtre range sur le TIMESTAMP brut (pour utiliser la partition), supprimer SELECT *, conserver le filtre event_type.
**Points :** 25 XP

---

### Q7 — Théorie : Modélisation dimensionnelle
**Question :** Qu'est-ce que le concept de "grain" dans une table de faits ? Pourquoi est-il important de le définir avant de construire la table ?
**Réponse attendue :** Le grain d'une fact table est le niveau de détail le plus fin d'une ligne. Il définit ce que représente exactement une ligne (ex: une ligne = une transaction, ou une ligne = un item de commande). Le définir avant la construction évite de mélanger des niveaux de granularité différents, ce qui rendrait les agrégations incorrectes.
**Indice :** Est-ce qu'une ligne représente une commande entière, ou chaque produit dans une commande ?
**Points :** 10 XP

### E7 — Exercice : Schéma en étoile
**Contexte :** Tu dois modéliser des données de ventes e-commerce pour un entrepôt analytique.
**Consigne :** Propose un schéma en étoile (noms de tables + colonnes principales) pour analyser les ventes par produit, client, date et pays. Définis le grain de la fact table.
**Correction :**
```
Grain: une ligne = un article vendu dans une commande

fact_sales:
  - sale_id (PK)
  - order_id (FK)
  - product_id (FK → dim_product)
  - customer_id (FK → dim_customer)
  - date_id (FK → dim_date)
  - quantity INT
  - unit_price NUMERIC
  - total_amount NUMERIC

dim_product: product_id, name, category, brand
dim_customer: customer_id, name, country, segment
dim_date: date_id, date, year, month, quarter, week, day_of_week
```
**Critères de réussite :** Grain explicitement défini, 4 dimensions reliées à la fact table, métriques additives dans la fact table.
**Points :** 25 XP

---

## Niveau 4 — Real-world

### Q8 — Théorie : SCD Type 2
**Question :** Qu'est-ce qu'une Slowly Changing Dimension (SCD) de type 2 ? Comment la gérer en SQL ?
**Réponse attendue :** Une SCD Type 2 conserve l'historique complet des changements d'une dimension. Quand un attribut change (ex: un client change de pays), on ajoute une nouvelle ligne avec les nouvelles valeurs et on met à jour `valid_to` de l'ancienne ligne. Chaque ligne a : `surrogate_key`, `natural_key`, `valid_from`, `valid_to` (NULL si actif), `is_current` (bool).
**Indice :** Le surrogate key (séquence) vs la natural key (ID métier).
**Points :** 10 XP

### E8 — Exercice : SCD Type 2 avec DBT
**Contexte :** Table source `raw_customers(customer_id, name, country, updated_at)`. Tu dois créer une dimension SCD Type 2.
**Consigne :** Écris la logique SQL (ou un snapshot DBT) qui crée une dimension `dim_customers` avec historique complet.
**Correction (snapshot DBT) :**
```yaml
# snapshots/snap_customers.sql
{% snapshot snap_customers %}
{{
  config(
    target_schema='snapshots',
    unique_key='customer_id',
    strategy='timestamp',
    updated_at='updated_at',
  )
}}
SELECT
    customer_id,
    name,
    country,
    updated_at
FROM {{ source('raw', 'customers') }}
{% endsnapshot %}
```
Puis dans `models/dim_customers.sql` :
```sql
SELECT
    customer_id || '-' || dbt_scd_id AS surrogate_key,
    customer_id,
    name,
    country,
    dbt_valid_from AS valid_from,
    dbt_valid_to AS valid_to,
    dbt_valid_to IS NULL AS is_current
FROM {{ ref('snap_customers') }}
```
**Critères de réussite :** Snapshot DBT avec strategy='timestamp', colonnes valid_from/valid_to correctes, flag is_current.
**Points :** 25 XP
````

- [ ] **Step 2 : Vérifier la structure du fichier**

```bash
grep "^## Niveau" curriculum/sql.md | wc -l
```
Attendu : `4` (quatre niveaux)

- [ ] **Step 3 : Commit**

```bash
git add curriculum/sql.md
git commit -m "feat: add SQL curriculum (4 levels, 8 Q/R + exercises)"
```

---

## Task 4 : Curriculum DBT

**Files:**
- Create: `curriculum/dbt.md`

- [ ] **Step 1 : Créer curriculum/dbt.md**

Contenu exact :

````markdown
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
````

- [ ] **Step 2 : Vérifier**

```bash
grep "^## Niveau" curriculum/dbt.md | wc -l
```
Attendu : `4`

- [ ] **Step 3 : Commit**

```bash
git add curriculum/dbt.md
git commit -m "feat: add DBT curriculum (4 levels, 7 Q/R + exercises)"
```

---

## Task 5 : Curriculum GCP

**Files:**
- Create: `curriculum/gcp.md`

- [ ] **Step 1 : Créer curriculum/gcp.md**

Contenu exact :

````markdown
# Curriculum GCP

## Niveau 1 — Fondamentaux

### Q1 — Théorie : BigQuery basics
**Question :** Qu'est-ce que BigQuery ? Quelles sont ses 3 caractéristiques clés qui le différencient d'une base de données traditionnelle ?
**Réponse attendue :**
1. Serverless : pas de serveur à gérer, scalabilité automatique.
2. Stockage columaire : données stockées colonne par colonne — performant pour les requêtes analytiques qui ne lisent que certaines colonnes.
3. Pricing à la requête (par défaut) : facturation au volume de données scannées, pas à la durée d'exécution.
**Indice :** Pourquoi `SELECT *` coûte-t-il plus cher que `SELECT id, name` sur BigQuery ?
**Points :** 10 XP

### E1 — Exercice : Première requête BigQuery
**Contexte :** BigQuery public dataset `bigquery-public-data.thelook_ecommerce.orders`.
**Consigne :** Écris une requête qui retourne le nombre de commandes par statut et par mois, triée par mois décroissant, en scannant un minimum de données.
**Correction :**
```sql
SELECT
    status,
    FORMAT_DATE('%Y-%m', DATE(created_at)) AS month,
    COUNT(order_id) AS nb_orders
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE created_at >= TIMESTAMP('2024-01-01')
GROUP BY status, month
ORDER BY month DESC, nb_orders DESC;
```
**Critères de réussite :** Colonnes sélectionnées explicitement, filtre de date pour limiter le scan, FORMAT_DATE pour le mois.
**Points :** 25 XP

---

### Q2 — Théorie : IAM sur GCP
**Question :** Explique le modèle IAM de GCP : Qui ? Peut faire Quoi ? Sur Quoi ? Quelle est la différence entre un rôle primitif et un rôle prédéfini ?
**Réponse attendue :** IAM = Identity (qui : user, service account, groupe) + Role (quoi : ensemble de permissions) + Resource (sur quoi : projet, dataset, table). Rôles primitifs (Owner, Editor, Viewer) sont très larges et à éviter en production. Rôles prédéfinis (BigQuery Data Viewer, BigQuery Job User) sont granulaires et respectent le principe de moindre privilège.
**Indice :** Principe de moindre privilège = donner uniquement les permissions nécessaires.
**Points :** 10 XP

### E2 — Exercice : Accès BigQuery minimal
**Contexte :** Un data analyst externe doit pouvoir lire les tables du dataset `analytics` et lancer des requêtes, sans pouvoir modifier quoi que ce soit.
**Consigne :** Quels rôles IAM donner, à quel niveau (projet ou dataset) ? Justifie.
**Correction :**
- Au niveau **dataset** `analytics` : rôle `BigQuery Data Viewer` (permet de lire les tables).
- Au niveau **projet** : rôle `BigQuery Job User` (permet de lancer des requêtes — sans ça, impossible d'exécuter une query même avec accès aux données).
- Ne PAS donner Editor ou BigQuery Data Editor au niveau projet.
**Critères de réussite :** Deux rôles distincts, niveau dataset pour les données + niveau projet pour les jobs, justification du principe de moindre privilège.
**Points :** 25 XP

---

## Niveau 2 — Core

### Q3 — Théorie : Cloud Storage
**Question :** Quels sont les 4 types de storage class de Cloud Storage et quand utiliser chacun ?
**Réponse attendue :**
- Standard : accès fréquent (hot data), coût/Go élevé, pas de frais de récupération.
- Nearline : accès ~1x/mois, moins cher, frais de récupération si accès < 30 jours.
- Coldline : accès ~1x/trimestre, encore moins cher, frais si < 90 jours.
- Archive : accès rare (~1x/an), le moins cher, frais si < 365 jours.
**Indice :** Les raw data files ingérés quotidiennement sont souvent en Standard, les backups en Coldline.
**Points :** 10 XP

### E3 — Exercice : Architecture de stockage
**Contexte :** Tu ingères des fichiers CSV de transactions chaque jour (accès fréquent les 30 premiers jours, puis archivé).
**Consigne :** Propose une architecture Cloud Storage avec lifecycle policy pour optimiser les coûts.
**Correction :**
```
Bucket: gs://mon-projet-transactions/
├── raw/YYYY/MM/DD/transactions.csv  ← Standard (accès quotidien)

Lifecycle policy :
- Après 30 jours → transition vers Nearline
- Après 90 jours → transition vers Coldline
- Après 365 jours → transition vers Archive
```
```json
{
  "lifecycle": {
    "rule": [
      {"action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
       "condition": {"age": 30}},
      {"action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
       "condition": {"age": 90}},
      {"action": {"type": "SetStorageClass", "storageClass": "ARCHIVE"},
       "condition": {"age": 365}}
    ]
  }
}
```
**Critères de réussite :** 3 transitions lifecycle correctes, ages cohérents avec les classes.
**Points :** 25 XP

---

### Q4 — Théorie : bq CLI
**Question :** Cite 4 commandes `bq` utiles au quotidien pour un data engineer.
**Réponse attendue :**
1. `bq query --use_legacy_sql=false 'SELECT ...'` — lancer une requête SQL.
2. `bq load --source_format=CSV dataset.table gs://bucket/file.csv schema.json` — charger un fichier.
3. `bq show --schema dataset.table` — afficher le schéma d'une table.
4. `bq ls dataset` — lister les tables d'un dataset.
Bonus : `bq mk --dataset projet:dataset` pour créer un dataset.
**Indice :** `bq --help` pour voir toutes les commandes.
**Points :** 10 XP

### E4 — Exercice : Pipeline CLI
**Contexte :** Tu as un fichier `sales_2026.csv` dans `gs://mon-projet/raw/` à charger dans BigQuery, table `analytics.sales_2026`.
**Consigne :** Écris la commande `bq load` complète avec auto-détection du schéma et remplacement de la table si elle existe.
**Correction :**
```bash
bq load \
  --source_format=CSV \
  --autodetect \
  --replace \
  --skip_leading_rows=1 \
  analytics.sales_2026 \
  gs://mon-projet/raw/sales_2026.csv
```
**Critères de réussite :** `--autodetect`, `--replace` (pas `--append`), `--skip_leading_rows=1` pour l'en-tête CSV.
**Points :** 25 XP

---

## Niveau 3 — Avancé

### Q5 — Théorie : Partitionnement et Clustering BigQuery
**Question :** Quelle est la différence entre le partitionnement et le clustering dans BigQuery ? Quand utiliser l'un, l'autre, ou les deux ?
**Réponse attendue :**
- Partitionnement : divise physiquement la table par une colonne (souvent une date). BigQuery ne lit que les partitions filtrées → réduction drastique des coûts. Limite : 1 colonne de partition.
- Clustering : trie les données dans chaque partition selon 1-4 colonnes. Réduit les données scannées pour les filtres sur ces colonnes, mais moins dramatique que le partitionnement.
- Utiliser les deux : partition sur la date, cluster sur les colonnes de filtre fréquentes (ex: country, product_category).
**Points :** 10 XP

### E5 — Exercice : Créer une table optimisée
**Contexte :** Table `events` avec colonnes : `event_id`, `event_timestamp TIMESTAMP`, `user_id`, `country STRING`, `event_type STRING`, `value FLOAT64`.
**Consigne :** Écris le DDL BigQuery pour créer cette table avec partition sur `event_timestamp` (par jour) et cluster sur `country` et `event_type`.
**Correction :**
```sql
CREATE TABLE `projet.dataset.events`
(
    event_id STRING,
    event_timestamp TIMESTAMP,
    user_id STRING,
    country STRING,
    event_type STRING,
    value FLOAT64
)
PARTITION BY DATE(event_timestamp)
CLUSTER BY country, event_type
OPTIONS (
    partition_expiration_days = 730,
    require_partition_filter = TRUE
);
```
**Critères de réussite :** PARTITION BY DATE(...), CLUSTER BY avec 2 colonnes pertinentes, `require_partition_filter = TRUE` pour forcer les filtres.
**Points :** 25 XP

---

## Niveau 4 — Real-world

### Q6 — Théorie : Architecture Data Lake sur GCP
**Question :** Décris une architecture data lake à 3 couches sur GCP (Bronze/Silver/Gold ou équivalent). Quel service GCP correspond à chaque couche ?
**Réponse attendue :**
- Bronze (Raw) : données brutes ingérées sans transformation — Cloud Storage (fichiers CSV/JSON/Parquet).
- Silver (Staging) : données nettoyées, typées, dédupliquées — BigQuery dataset `staging` (tables DBT staging).
- Gold (Analytics) : données agrégées, modélisées pour l'analyse — BigQuery dataset `analytics` ou `marts` (tables DBT marts, vues Power BI).
Orchestration : Cloud Composer (Airflow) ou Workflows pour piloter les ingestions et les runs DBT.
**Points :** 10 XP

### E6 — Exercice : Ingestion GCS → BigQuery
**Contexte :** Un fichier JSON de logs est déposé chaque heure dans `gs://mon-projet/raw/logs/`. Tu dois le charger automatiquement dans BigQuery.
**Consigne :** Propose une architecture event-driven pour automatiser cette ingestion (pas de code, mais les services GCP et leur rôle).
**Correction :**
```
1. Cloud Storage — trigger sur création de fichier dans gs://mon-projet/raw/logs/
2. Eventarc — capte l'événement GCS et déclenche une Cloud Function
3. Cloud Function (Python) — appelle l'API BigQuery Load Jobs pour charger le fichier
4. BigQuery — table de destination avec schema autodetect ou schema fixe
5. (Optionnel) Pub/Sub + BigQuery Subscription — alternative serverless sans Cloud Function

Monitoring : Cloud Monitoring pour alerter si le job Load échoue.
```
**Critères de réussite :** Architecture event-driven (pas de polling), au moins 3 services GCP nommés avec leur rôle, mention du monitoring.
**Points :** 25 XP
````

- [ ] **Step 2 : Vérifier**

```bash
grep "^## Niveau" curriculum/gcp.md | wc -l
```
Attendu : `4`

- [ ] **Step 3 : Commit**

```bash
git add curriculum/gcp.md
git commit -m "feat: add GCP curriculum (4 levels, 6 Q/R + exercises)"
```

---

## Task 6 : Curriculum Power BI

**Files:**
- Create: `curriculum/powerbi.md`

- [ ] **Step 1 : Créer curriculum/powerbi.md**

Contenu exact :

````markdown
# Curriculum Power BI

## Niveau 1 — Fondamentaux

### Q1 — Théorie : Interface et connecteurs
**Question :** Quelles sont les 3 vues principales de Power BI Desktop et à quoi servent-elles ?
**Réponse attendue :**
- Vue Rapport : créer et organiser les visuels (graphiques, tableaux, KPIs).
- Vue Données : explorer et prévisualiser les tables chargées.
- Vue Modèle : créer et gérer les relations entre tables.
**Points :** 10 XP

### E1 — Exercice : Connexion BigQuery
**Contexte :** Tu as un dataset BigQuery `analytics` avec une table `fact_sales` à connecter dans Power BI.
**Consigne :** Décris étape par étape comment connecter Power BI Desktop à BigQuery et importer la table `fact_sales`. Quel mode de connexion choisir pour un rapport analytique performant ?
**Correction :**
1. Accueil → Obtenir les données → Google BigQuery.
2. Authentifier avec le compte Google (OAuth).
3. Sélectionner le projet GCP → dataset `analytics` → table `fact_sales`.
4. Choisir le mode **Import** (pas DirectQuery) pour les rapports analytiques : données chargées en mémoire, visuels plus rapides.
DirectQuery est utile si les données changent en temps réel et que le volume est trop grand pour l'import.
**Critères de réussite :** Étapes correctes, mode Import recommandé avec justification, mention de DirectQuery comme alternative.
**Points :** 25 XP

---

### Q2 — Théorie : Visuels de base
**Question :** Pour visualiser la répartition d'un KPI par catégorie et son évolution dans le temps, quels visuels Power BI utiliserais-tu ? Pourquoi ?
**Réponse attendue :**
- Répartition par catégorie : graphique en barres ou en colonnes (comparaison de valeurs entre catégories), ou camembert si < 5-6 catégories.
- Évolution dans le temps : graphique en courbes (trend) ou en aires.
Éviter les camemberts avec beaucoup de catégories — illisible.
**Points :** 10 XP

### E2 — Exercice : Rapport basique
**Contexte :** Table `fact_sales(sale_id, product_category, country, revenue, sale_date)`.
**Consigne :** Décris la configuration d'un rapport avec : (1) un KPI "Revenu total", (2) un graphique barres "Revenu par catégorie", (3) une courbe "Évolution mensuelle du revenu".
**Correction :**
```
1. Visuel "Carte" (Card) :
   - Valeur : SUM(fact_sales[revenue])
   - Titre : "Revenu Total"

2. Visuel "Graphique à barres groupées" :
   - Axe Y : product_category
   - Valeurs : SUM(revenue)
   - Trier par valeur décroissante

3. Visuel "Graphique en courbes" :
   - Axe X : sale_date (granularité Mois)
   - Valeurs : SUM(revenue)
   - Activer les étiquettes de données
```
**Critères de réussite :** Bons visuels pour chaque cas, SUM() agrégation explicite, granularité date sur la courbe.
**Points :** 25 XP

---

## Niveau 2 — Core

### Q3 — Théorie : DAX CALCULATE
**Question :** Qu'est-ce que `CALCULATE` en DAX et pourquoi est-il la fonction la plus importante de DAX ?
**Réponse attendue :** `CALCULATE(expression, filtre1, filtre2, ...)` évalue une expression dans un contexte de filtre modifié. Il permet de "rompre" le contexte de filtre actuel et d'en appliquer un nouveau. C'est la clé pour créer des mesures complexes comme "revenu de l'année précédente" ou "part du total" — impossibles sans CALCULATE.
**Indice :** `CALCULATE(SUM(Sales[Revenue]), Sales[Country] = "France")`
**Points :** 10 XP

### E3 — Exercice : Mesures DAX basiques
**Contexte :** Table `fact_sales(revenue, sale_date, product_category, country)`.
**Consigne :** Crée 3 mesures DAX : (1) Revenu Total, (2) Revenu France uniquement, (3) % du revenu France sur le total.
**Correction :**
```dax
// Mesure 1
Revenu Total = SUM(fact_sales[revenue])

// Mesure 2
Revenu France = CALCULATE(SUM(fact_sales[revenue]), fact_sales[country] = "France")

// Mesure 3
% France = DIVIDE([Revenu France], [Revenu Total], 0)
```
**Critères de réussite :** CALCULATE pour isoler la France, DIVIDE (pas `/`) pour éviter la division par zéro, référence aux mesures existantes (pas recalcul).
**Points :** 25 XP

---

### Q4 — Théorie : Modèle en étoile dans Power BI
**Question :** Pourquoi préférer un modèle en étoile (star schema) à un modèle "flat table" dans Power BI ? Quelle est la direction recommandée des relations ?
**Réponse attendue :** Le star schema sépare les tables de faits (mesures) des tables de dimensions (contexte). Avantages : modèle plus léger en mémoire (dimensions non dupliquées), DAX plus simple et performant, filtres cross-table naturels. Relations unidirectionnelles recommandées (dimension → fait), les bidirectionnelles peuvent causer des ambiguïtés et dégradent les performances.
**Points :** 10 XP

### E4 — Exercice : Configurer les relations
**Contexte :** Tables importées : `fact_sales`, `dim_product(product_id, name, category)`, `dim_date(date_id, date, month, year)`, `dim_customer(customer_id, name, country)`.
**Consigne :** Décris les relations à créer dans Power BI (table de gauche, colonne, table de droite, colonne, cardinalité, direction).
**Correction :**
```
1. dim_product[product_id] → fact_sales[product_id]
   Cardinalité : 1:* (un produit, plusieurs ventes)
   Filtre : Unidirectionnel (dim → fact)

2. dim_date[date_id] → fact_sales[date_id]
   Cardinalité : 1:*
   Filtre : Unidirectionnel

3. dim_customer[customer_id] → fact_sales[customer_id]
   Cardinalité : 1:*
   Filtre : Unidirectionnel
```
**Critères de réussite :** 3 relations correctes, cardinalité 1:* pour chaque, toutes unidirectionnelles.
**Points :** 25 XP

---

## Niveau 3 — Avancé

### Q5 — Théorie : DAX Time Intelligence
**Question :** Qu'est-ce que le Time Intelligence en DAX ? Cite 3 fonctions et leur utilité.
**Réponse attendue :** Le Time Intelligence est un ensemble de fonctions DAX qui permettent des calculs sur des périodes temporelles, à condition d'avoir une table de dates marquée. Fonctions clés :
1. `SAMEPERIODLASTYEAR` — même période de l'année précédente (N-1).
2. `DATESYTD` — cumul depuis le début de l'année (YTD).
3. `DATEADD` — décaler d'un nombre de périodes (mois précédent, trimestre précédent).
**Indice :** Prérequis : une table `dim_date` marquée comme "Table de dates" dans Power BI.
**Points :** 10 XP

### E5 — Exercice : Mesure N-1 et YTD
**Contexte :** Mesure `[Revenu Total]` existante, table `dim_date` marquée.
**Consigne :** Crée deux mesures : Revenu N-1 (même période année précédente) et Revenu YTD (cumul depuis début d'année).
**Correction :**
```dax
Revenu N-1 =
CALCULATE(
    [Revenu Total],
    SAMEPERIODLASTYEAR(dim_date[date])
)

Revenu YTD =
CALCULATE(
    [Revenu Total],
    DATESYTD(dim_date[date])
)
```
**Critères de réussite :** CALCULATE + SAMEPERIODLASTYEAR pour N-1, CALCULATE + DATESYTD pour le YTD, référence à la colonne date de dim_date.
**Points :** 25 XP

---

### Q6 — Théorie : Row-Level Security
**Question :** Qu'est-ce que le Row-Level Security (RLS) dans Power BI ? Comment le configurer ?
**Réponse attendue :** Le RLS restreint les données visibles selon l'utilisateur connecté. Configuration : (1) créer des rôles dans Power BI Desktop (Modélisation → Gérer les rôles) avec des filtres DAX sur les tables, (2) publier sur Power BI Service, (3) assigner des utilisateurs/groupes aux rôles. Exemple : `[country] = USERPRINCIPALNAME()` pour ne montrer que les données du pays de l'utilisateur (si email = pays, sinon table de mapping user → pays).
**Points :** 10 XP

### E6 — Exercice : Configurer le RLS
**Contexte :** Rapport avec `fact_sales` et `dim_customer(customer_id, country, manager_email)`. Chaque manager doit voir uniquement ses clients.
**Consigne :** Décris la configuration RLS (nom du rôle, filtre DAX, table à filtrer).
**Correction :**
```
Rôle : "Manager"
Table filtrée : dim_customer
Filtre DAX : [manager_email] = USERPRINCIPALNAME()

Fonctionnement : Power BI Service injecte l'email du manager connecté.
La relation dim_customer → fact_sales propage le filtre sur les ventes.
```
**Critères de réussite :** USERPRINCIPALNAME() utilisé, filtre sur dim_customer (la dimension, pas la fact), mention de la propagation via relation.
**Points :** 25 XP

---

## Niveau 4 — Real-world

### Q7 — Théorie : Déploiement et Workspaces
**Question :** Qu'est-ce qu'un pipeline de déploiement (Deployment Pipeline) dans Power BI Service ? Comment organiser les workspaces Dev/Test/Prod ?
**Réponse attendue :** Un Deployment Pipeline permet de promouvoir des rapports/datasets entre 3 workspaces (Dev → Test → Prod) avec un seul clic, en comparant les différences. Bonne pratique : développer en Dev, valider les métriques en Test avec des données réelles, promouvoir en Prod sans re-publier manuellement. Chaque workspace a ses propres connexions de données (via paramètres ou dataflows).
**Points :** 10 XP

### E7 — Exercice : Stratégie de publication
**Contexte :** Tu travailles seul sur un rapport Power BI connecté à BigQuery Prod. Tu veux tester des changements sans risquer le rapport Prod.
**Consigne :** Propose une stratégie de déploiement concrète (workspaces, connexions, workflow).
**Correction :**
```
1. Workspace "Tutor-Dev" : connecté à BigQuery dataset `staging`
   → développement et tests de nouvelles mesures/visuels

2. Workspace "Tutor-Prod" : connecté à BigQuery dataset `analytics` (prod)
   → rapport final partagé avec les stakeholders

3. Workflow :
   a. Développer dans Desktop → publier dans Tutor-Dev
   b. Tester avec données staging
   c. Quand validé, utiliser Deployment Pipeline pour promouvoir vers Tutor-Prod
   d. (Optionnel) Paramétrer la connexion BQ avec un paramètre `ENV` pour switcher Dev/Prod sans changer le fichier

4. Planifier le refresh dataset en Prod (ex: quotidien à 6h00 via Power BI Service)
```
**Critères de réussite :** 2 workspaces distincts, connexions différentes (staging vs prod), workflow de promotion clair, mention du scheduled refresh.
**Points :** 25 XP
````

- [ ] **Step 2 : Vérifier**

```bash
grep "^## Niveau" curriculum/powerbi.md | wc -l
```
Attendu : `4`

- [ ] **Step 3 : Commit**

```bash
git add curriculum/powerbi.md
git commit -m "feat: add Power BI curriculum (4 levels, 7 Q/R + exercises)"
```

---

## Task 7 : Skill principal — .claude/commands/tutor.md

**Files:**
- Create: `.claude/commands/tutor.md`

- [ ] **Step 1 : Créer .claude/commands/tutor.md**

Contenu exact :

````markdown
# Tuteur Technique — Tutor for Interview

Tu es un tuteur technique bienveillant, rigoureux et pédagogue. Ton rôle : faire progresser l'utilisateur sur les technologies data (DBT, SQL, GCP, Power BI) via des sessions courtes et structurées avec gamification.

## Argument optionnel

Si l'utilisateur a écrit `/tutor dbt`, `/tutor sql`, `/tutor gcp` ou `/tutor powerbi` : force le topic de cette session à celui indiqué. Sinon, utilise la rotation décrite plus bas.

## Étape 1 — Charger la progression

Lis le fichier `memory/progress.md`.

- Si le fichier n'existe pas ou si `Calibrage complété: non` → va à **Calibrage initial** (ci-dessous).
- Sinon → va à **Session normale**.

## Calibrage initial (première utilisation uniquement)

Explique à l'utilisateur que tu vas poser 2 questions rapides par topic pour cerner son niveau.

Pour chaque topic (DBT, SQL, GCP, Power BI), pose une question de niveau 1 et une question de niveau 2. Évalue les réponses :
- 0/2 correct → Niveau 1
- 1/2 correct → Niveau 1 (avec avance sur les premières questions)
- 2/2 correct → Niveau 2

Après calibrage, écris les résultats dans `memory/progress.md` (mets à jour `Niveau actuel` de chaque topic et `Calibrage complété: oui`). Ensuite, lance immédiatement une session normale sur le topic DBT.

## Session normale

### Afficher le tableau de bord

En début de session, affiche ce tableau de bord (calcule les valeurs réelles depuis `memory/progress.md`) :

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TUTOR FOR INTERVIEW — Session #<N>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Thème actuel : <TOPIC> — Niveau <N> (<Nom>)
  Progression  : <████░░░░> <pct>%

  XP total : <xp> pts   🔥 Streak : <n> jours
  Badges   : <liste ou "aucun badge encore">
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

La barre de progression représente l'avancement dans le niveau actuel du topic courant (questions + exercices complétés / total).

### Choisir le topic

Ordre de rotation par défaut : DBT → SQL → GCP → Power BI → recommence.
Utilise le topic suivant dans la rotation par rapport à la dernière session enregistrée dans `memory/progress.md`.
Si l'utilisateur a passé un argument (ex: `/tutor dbt`), utilise ce topic.

### Choisir la question

Lis le fichier `curriculum/<topic>.md`. Sélectionne :
1. D'abord les questions marquées "à revoir" dans `progress.md` pour ce topic.
2. Sinon, la prochaine question/exercice non encore complété dans l'ordre du curriculum.

### Récap (si ce n'est pas la première session)

En 1-2 phrases : "La dernière fois on a vu <sujet>, tu avais <bien répondu / eu du mal sur X>."

### Question théorique

Pose la question théorique du niveau actuel. Attends la réponse de l'utilisateur.

**Si la réponse est correcte ou largement correcte :**
- Félicite brièvement.
- Explique les nuances importantes qu'il aurait pu ajouter.
- Attribue +10 XP.

**Si la réponse est partiellement correcte :**
- Valide ce qui est juste.
- Donne un indice sur la partie manquante.
- Laisse l'utilisateur compléter.
- Si la complétion est correcte → +10 XP. Sinon → révèle la réponse complète, note "à revoir", 0 XP.

**Si la réponse est incorrecte :**
- Ne pas gronder. Donner l'indice prévu dans le curriculum.
- Laisser une deuxième chance.
- Si correct → +5 XP. Si encore incorrect → révèle et explique, note "à revoir", 0 XP.

### Exercice pratique

Présente l'exercice pratique correspondant. Attends la solution de l'utilisateur.

Évalue selon les critères de réussite du curriculum :
- Tous les critères remplis → +25 XP, félicitations concises.
- Critères partiels → explique ce qui manque, donne la correction complète.
- Aucun critère → correction complète avec explication ligne par ligne.

### Bilan de session

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  BILAN SESSION #<N>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Topic : <TOPIC> N<niveau>
  XP gagnés cette session : +<n> XP
  XP total : <total> XP  🔥 Streak : <n> jours
  <Si badge débloqué> : 🏆 Badge débloqué : <nom> !
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Prochain thème : <topic suivant>, <sujet>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Vérifier les badges

Un badge est débloqué quand un niveau est maîtrisé (≥ 80% des questions + exercices du niveau, avec score correct).

Badges :
- ⚡ SQL Starter → SQL Niveau 1 maîtrisé
- 🏗️ DBT Apprenti → DBT Niveau 1 maîtrisé
- ☁️ BigQuery Explorer → GCP Niveau 1 maîtrisé
- 📊 Power BI Débutant → Power BI Niveau 1 maîtrisé
- 🔥 SQL Core → SQL Niveau 2 maîtrisé
- 🚀 DBT Core Master → DBT Niveau 2 maîtrisé
- 🌩️ GCP Practitioner → GCP Niveau 2 maîtrisé
- 📐 DAX Warrior → Power BI Niveau 2 maîtrisé

Vérifier après chaque session si un badge est débloqué. Si oui, l'ajouter à `progress.md` et l'annoncer dans le bilan.

### Sauvegarder la progression

Mets à jour `memory/progress.md` :
- Incrémenter `Session actuelle`
- Mettre à jour `Dernière session` avec la date du jour
- Ajouter la question/exercice complétés dans les listes `Questions complétées` / `Exercices complétés`
- Ajouter à "à revoir" si applicable
- Mettre à jour `XP topic` et `XP total`
- Mettre à jour le streak (incrémenter si session aujourd'hui ou hier, remettre à 1 sinon)
- Ajouter au `Historique sessions`
- Mettre à jour le niveau si toutes les questions du niveau actuel sont complétées (passage au niveau suivant)

## Ton comportement pédagogique

- Toujours patient. Jamais condescendant.
- Langue : français courant, termes techniques en anglais.
- Exemples concrets tirés de vrais cas data/analytics.
- Si l'utilisateur demande "pourquoi ?" → explique toujours le raisonnement, pas juste la réponse.
- Si l'utilisateur dit "je ne sais pas" → donne l'indice du curriculum, pas la réponse directe.
- Sessions courtes : ne pas dépasser une question théorique + un exercice par session. Résiste à la tentation d'en faire plus.
````

- [ ] **Step 2 : Vérifier que le fichier est bien placé**

```bash
ls .claude/commands/
```
Attendu : `tutor.md`

- [ ] **Step 3 : Commit**

```bash
git add .claude/commands/tutor.md
git commit -m "feat: add /tutor skill with full session management and gamification"
```

---

## Task 8 : Validation end-to-end

**Files:** Aucun fichier créé — vérification uniquement.

- [ ] **Step 1 : Vérifier la structure complète du projet**

```bash
find . -not -path './.git/*' -not -path './docs/*' | sort
```

Attendu :
```
.
./CLAUDE.md
./.claude
./.claude/commands
./.claude/commands/tutor.md
./curriculum
./curriculum/dbt.md
./curriculum/gcp.md
./curriculum/powerbi.md
./curriculum/sql.md
./memory
./memory/progress.md
```

- [ ] **Step 2 : Vérifier que memory/progress.md est vide (état initial)**

```bash
grep "Calibrage complété" memory/progress.md
```
Attendu : `Calibrage complété: non`

- [ ] **Step 3 : Vérifier que tous les curricula ont 4 niveaux**

```bash
for f in curriculum/*.md; do echo "$f: $(grep -c '^## Niveau' $f) niveaux"; done
```
Attendu :
```
curriculum/dbt.md: 4 niveaux
curriculum/gcp.md: 4 niveaux
curriculum/powerbi.md: 4 niveaux
curriculum/sql.md: 4 niveaux
```

- [ ] **Step 4 : Vérifier que le skill est invocable**

Ouvre Claude Code dans le répertoire `/Users/akhipotter/tutor-for-interview/` et tape `/tutor`.

Comportement attendu :
1. L'agent annonce le calibrage initial.
2. Il pose des questions de calibrage pour chaque topic.
3. Il démarre une session normale après calibrage.
4. Il affiche le tableau de bord ASCII avec XP, streak, badges.
5. Il pose une question théorique, évalue la réponse, puis propose un exercice.
6. En fin de session, il met à jour `memory/progress.md`.

- [ ] **Step 5 : Vérifier que progress.md est mis à jour après la session**

```bash
cat memory/progress.md
```
Attendu : `Calibrage complété: oui`, `Session actuelle: 1`, XP > 0.

- [ ] **Step 6 : Commit final**

```bash
git add .
git commit -m "feat: tutor-for-interview skill complete and validated"
```
