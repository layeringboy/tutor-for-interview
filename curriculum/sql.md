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
