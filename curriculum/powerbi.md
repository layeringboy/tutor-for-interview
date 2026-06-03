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
