# Tutor for Interview — Design Spec
**Date:** 2026-06-03  
**Status:** Approved

---

## 1. Objectif

Un skill Claude Code invocable via `/tutor` qui agit comme un tuteur technique structuré. Il aide l'utilisateur à monter en compétence sur DBT, GCP, SQL et Power BI à travers des sessions courtes (10-15 min) combinant Q/R et exercices pratiques, avec gamification et suivi de progression.

---

## 2. Périmètre

**Inclus :**
- 4 topics : DBT, GCP, SQL, Power BI
- 4 niveaux par topic (Fondamentaux → Core → Avancé → Real-world)
- Sessions courtes de 10-15 min
- Mémoire intégrée (progression persistée entre sessions)
- Gamification : XP, streaks, badges
- Feedback visuel en début/fin de session

**Exclus :**
- Interface web ou application standalone
- Intégration avec des outils externes (Jira, Notion, etc.)
- Correction automatisée de code réel (DBT/SQL exécuté en live)

---

## 3. Architecture

### 3.1 Structure des fichiers

```
/Users/akhipotter/tutor-for-interview/
├── .claude/
│   └── commands/
│       └── tutor.md          ← skill principal (/tutor)
├── curriculum/
│   ├── dbt.md                ← questions + exercices DBT par niveau
│   ├── gcp.md                ← questions + exercices GCP par niveau
│   ├── sql.md                ← questions + exercices SQL par niveau
│   └── powerbi.md            ← questions + exercices Power BI par niveau
├── memory/
│   └── progress.md           ← état de progression, XP, streaks, badges
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-06-03-tutor-for-interview-design.md
└── CLAUDE.md                 ← instructions projet pour Claude Code
```

### 3.2 Flux de données

```
/tutor invoqué
    → lecture memory/progress.md
    → affichage tableau de bord
    → sélection topic/niveau depuis curriculum/
    → session interactive (Q/R + exercice)
    → évaluation + explication
    → mise à jour memory/progress.md
    → affichage bilan + preview
```

---

## 4. Curriculum

### 4.1 Structure par topic

Chaque fichier `curriculum/<topic>.md` suit ce format :

```markdown
## Niveau N — <Nom du niveau>

### Question théorique
Q: ...
R: ...
Indice: ...
Points: 10 XP

### Exercice pratique
Contexte: ...
Consigne: ...
Correction: ...
Critères de réussite: ...
Points: 25 XP
```

### 4.2 Niveaux par topic

| Niveau | DBT | GCP | SQL | Power BI |
|--------|-----|-----|-----|----------|
| 1 - Fondamentaux | Sources, modèles, materializations | BigQuery basics, IAM | SELECT, JOINs, CTEs | Interface, connecteurs, visuels |
| 2 - Core | Tests, docs, snapshots | Cloud Storage, bq CLI | Window functions, agrégations | DAX basique, modèle en étoile |
| 3 - Avancé | Macros, packages, hooks | Dataflow, Cloud Run | Optimisation, partitionnement | DAX avancé, Row-level security |
| 4 - Real-world | Patterns CI/CD, best practices | Architecture data lake | Modélisation dimensionnelle | Déploiement, workspaces |

**Sources de référence utilisées pour remplir le curriculum :**
- DBT : documentation dbt-labs, cours dbt Learn
- GCP : Google Cloud docs, certif Professional Data Engineer
- SQL : Mode Analytics, Use The Index Luke
- Power BI : docs Microsoft, sqlbi.com (RADACAL)

### 4.3 Calibrage initial

À la première session, l'agent pose 3 questions de calibrage par topic pour déterminer le niveau de départ avant de positionner l'utilisateur dans le curriculum.

---

## 5. Système de progression

### 5.1 Structure de memory/progress.md

```markdown
## Progression globale
XP total: 340
Streak actuel: 4 jours
Dernière session: 2026-06-03

## Topics
### DBT
Niveau actuel: 2
Questions complétées: 8/10
Exercices complétés: 6/10
XP topic: 130

### GCP
Niveau actuel: 1
...

## Badges
- ⚡ SQL Starter (obtenu 2026-05-28)
- 🏗️ DBT Apprenti (obtenu 2026-06-01)

## Historique sessions
- Session 7 (2026-06-03): DBT N2, +45 XP
- Session 6 (2026-06-02): SQL N2, +35 XP
```

### 5.2 Système XP

| Action | XP |
|--------|-----|
| Bonne réponse Q/R | +10 XP |
| Exercice pratique réussi | +25 XP |
| Session complétée | +15 XP bonus |
| Streak 7 jours | +50 XP bonus |
| Niveau maîtrisé (80%+) | +100 XP |

### 5.3 Badges

Un badge est débloqué quand un niveau est maîtrisé (score ≥ 80% sur l'ensemble des questions + exercices du niveau).

Exemples : ⚡ SQL Starter, 🏗️ DBT Apprenti, ☁️ BigQuery Explorer, 📊 DAX Warrior, 🚀 DBT Core Master.

---

## 6. UX — Tableau de bord

Affiché en début et fin de chaque session :

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TUTOR FOR INTERVIEW — Session #7
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Thème actuel : DBT — Niveau 2 (Core)
  Progression  : ████████░░░░ 65%

  XP total : 340 pts   🔥 Streak : 4 jours
  Badges   : ⚡ SQL Starter  🏗️ DBT Apprenti
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 7. Déroulement d'une session

```
1. Chargement mémoire   (auto)   → lecture progress.md, affichage tableau de bord
2. Recap                (1 min)  → résumé de la dernière session
3. Question théorique   (5 min)  → Q/R sur le thème actuel, correction + explication
4. Exercice pratique    (7 min)  → cas concret, l'utilisateur propose une solution
5. Bilan                (2 min)  → score, XP gagnés, badge éventuel débloqué
6. Sauvegarde mémoire   (auto)   → mise à jour progress.md
7. Preview              (30 sec) → annonce du prochain thème
```

---

## 8. Skill tutor.md — Comportement attendu

Le skill `.claude/commands/tutor.md` doit :
- Lire `memory/progress.md` en début de session
- Sélectionner la prochaine question/exercice non complété dans le bon fichier curriculum
- Évaluer les réponses de l'utilisateur avec bienveillance et pédagogie
- Donner des explications claires avec des exemples concrets tirés des sources de référence
- Mettre à jour `memory/progress.md` en fin de session
- Ne jamais sauter l'étape de calibrage initial si `progress.md` est vide

**Rotation des topics :** chaque session travaille un seul topic. L'ordre par défaut est DBT → SQL → GCP → Power BI → cycle recommence. L'utilisateur peut demander explicitement un topic différent en lançant `/tutor dbt` ou `/tutor sql`.

**Gestion des réponses incorrectes :** si la réponse est fausse, l'agent donne un indice et laisse une seconde chance. Si la deuxième tentative est aussi fausse, il révèle et explique la correction complète. Aucun XP accordé, mais la question est marquée "à revoir" dans `progress.md` pour être reproposée lors de la prochaine session sur ce topic.

---

## 9. CLAUDE.md

Le fichier `CLAUDE.md` à la racine du projet indique à Claude Code :
- Le contexte du projet (tuteur technique)
- Les instructions pour lire la mémoire en début de session
- Le comportement pédagogique attendu (patient, précis, avec exemples)
