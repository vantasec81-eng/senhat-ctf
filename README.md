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
| 10 | `docs/suivi/` | suivi daté, jamais une règle |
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

## 3. Organisation du dépôt

```
README.md, TASK.md      point d'entrée et tâches
docs/cadrage/           charte, spécifications, feuille de route
docs/architecture/      architecture, protocole agent, données, API
docs/securite/          sécurité, permissions, DevSecOps
docs/decisions/         registre des décisions
docs/suivi/             problèmes ouverts
backend/ frontend/      code de la plateforme (aucun à ce jour)
agent/ infra/           agent d'exécution et infrastructure (aucun à ce jour)
```

## 4. Documents

Les documents se citent entre eux par leur nom de fichier ; voici où les trouver.

| Document | Contenu |
|---|---|
| [TASK.md](TASK.md) | tâches, dépendances, critères |
| [Projet_charter.md](docs/cadrage/Projet_charter.md) | cadre, équipe, gouvernance |
| [SPECIFICATIONS_FONCTIONNELLES.md](docs/cadrage/SPECIFICATIONS_FONCTIONNELLES.md) | règles métier et périmètre |
| [PROJECT_ROADMAP.md](docs/cadrage/PROJECT_ROADMAP.md) | étapes et jalons |
| [ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) | architecture de référence |
| [AGENT_PROTOCOL.md](docs/architecture/AGENT_PROTOCOL.md) | liaison entre les deux serveurs |
| [DATABASE_SCHEMA.md](docs/architecture/DATABASE_SCHEMA.md) | modèle de données |
| [API_SPECIFICATION.md](docs/architecture/API_SPECIFICATION.md) | routes et contrats |
| [SECURITY_ARCHITECTURE.md](docs/securite/SECURITY_ARCHITECTURE.md) | exigences de sécurité |
| [PERMISSIONS_MATRIX.md](docs/securite/PERMISSIONS_MATRIX.md) | droits |
| [DEVSECOPS_PLAN.md](docs/securite/DEVSECOPS_PLAN.md) | pratiques et livraison |
| [DECISION_LOG.md](docs/decisions/DECISION_LOG.md) | décisions (fait foi) |
| [OPEN_ISSUES.md](docs/suivi/OPEN_ISSUES.md) | problèmes ouverts et fermés |
