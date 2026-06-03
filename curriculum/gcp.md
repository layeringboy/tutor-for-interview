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
