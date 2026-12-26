# SENHAT CTF Championship — Documentation

Plateforme de compétitions CTF. **État : phase 0 close le 26/12/2026 ; phase 1 non commencée, aucun code.** Ce fichier est le point d'entrée.

**Date :** 26 décembre 2026

## 1. Hiérarchie (en cas de contradiction, le rang le plus petit l'emporte)

| Rang | Document | Fait foi sur |
|---|---|---|
| 1 | DECISION_LOG.md (décisions **validées** seulement) | tout ce qu'elles fixent |
| 2 | SPECIFICATIONS_FONCTIONNELLES.md | règles métier, périmètre |
| 3 | ARCHITECTURE.md, AGENT_PROTOCOL.md | architecture technique |
| 4 | DATABASE_SCHEMA.md | modèle de données |
| 5 | API_SPECIFICATION.md, PERMISSIONS_MATRIX.md | contrats ; **droits : la matrice** |
| 6 | SECURITY_ARCHITECTURE.md | exigences de sécurité |
| 7 | DEVSECOPS_PLAN.md | pratiques et livraison |
| 8 | TASK.md | tâches |
| 9 | PROJECT_ROADMAP.md | vue macro |
| 10 | `docs/project-review/` | suivi daté, jamais une règle |
| 11 | archives et documents antérieurs | historique, sans autorité |

Une exigence de sécurité plus stricte qu'un document de rang supérieur sans le contredire s'applique. Une contradiction réelle est corrigée et journalisée, pas arbitrée en silence. `Projet_charter.md` décrit le cadre et la gouvernance ; il ne fixe pas de règle technique.

## 2. Dépendances

```mermaid
flowchart TD
  CH[Charte] --> DL[DECISION_LOG]
  DL --> SF[Spécifications]
  SF --> AR[ARCHITECTURE + AGENT_PROTOCOL]
  AR --> DB[DATABASE_SCHEMA]
  DB --> API[API + PERMISSIONS]
  API --> SEC[SECURITY]
  SEC --> DSO[DEVSECOPS]
  DSO --> TK[TASK]
  TK --> RM[ROADMAP]
  TK --> REV[Suivi]
```

## 3. Inventaire

Un document de référence par sujet : ceux du tableau §1, plus :

| Fichier | Rôle |
|---|---|
| Projet_charter.md | cadre, équipe, gouvernance |
| docs/project-review/OPEN_ISSUES.md | problèmes ouverts et fermés (OI) |

**Archives :** hors du dossier du projet, dans `../SENHAT_CTF_archives/` (états `etat-initial` à `etat-v3.3`, avec empreintes). Elles ne sont pas versionnées dans le dépôt public. Les documents et les renvois à `docs/archive/` antérieurs à la version 3.3 s'y trouvent.
