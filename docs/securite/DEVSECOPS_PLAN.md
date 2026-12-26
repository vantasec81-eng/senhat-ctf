# DEVSECOPS_PLAN.md

# SENHAT CTF Championship — Plan DevSecOps

| Information | Valeur |
|---|---|
| Version | 3.2 |
| Date | 26 décembre 2026 |
| Responsable | Lead |
| Statut | Plan de référence. Aucun outil n'est installé, aucun pipeline n'existe |

Les conventions et outils de DEC-036 sont validés (26/12/2026) ; ils restent à mettre en place (T011, T012, T093).

---

# 1. Objectif

Intégrer développement, sécurité et exploitation à chaque modification, et non à la fin.

# 2. Objectifs

Détecter tôt les erreurs et vulnérabilités, maîtriser dépendances, images et secrets, automatiser les tests, contrôler les déploiements, surveiller, pouvoir revenir en arrière, documenter les incidents.

# 3. Cycle

Planification → développement → revue → tests automatisés → contrôles de sécurité → déploiement → surveillance → amélioration.

# 4. Environnements

| Environnement | Topologie | Données |
|---|---|---|
| Développement | Docker Compose, une machine | fictives |
| Préproduction | deux serveurs distincts | de test |
| Production | deux serveurs distincts | réelles |

L'isolation ne se vérifie qu'à partir de la préproduction. Aucun secret de production ailleurs qu'en production.

# 5. Git, revue et conventions

## 5.1 Dépôt et branches (DEC-036)
Un seul dépôt, **public** sur GitHub (DEC-041) : aucun secret, flag, solution ni source de challenge n'y entre ; les challenges vont dans un second dépôt, privé (DEC-045). `main` protégée, sans push direct ; branches courtes par tâche, fusionnées par Pull Request ; versions étiquetées. **Pas de branche `develop`** (deux développeurs).

| Préfixe | Usage |
|---|---|
| `feature/T023-user-model` | fonctionnalité |
| `fix/…` | correction |
| `security/…` | durcissement |
| `docs/…` | documentation |
| `hotfix/…` | urgence en production |

## 5.2 Commits et nommage (DEC-036)
Conventional Commits avec l'identifiant de tâche : `feat(scoring): add unique award constraint (T067)`. Code en anglais, documentation en français. Modèles en PascalCase, champs en snake_case, contraintes nommées ; composants React en PascalCase ; TypeScript strict. Tests : pytest dans `apps/<app>/tests/`, `*.test.tsx`, Playwright dans `frontend/e2e/`.

## 5.3 Revue
L'autre développeur relit avant fusion (délai visé : un jour ouvré ; moins de 400 lignes par PR). Une PR indique objectif, changements, tests, impact sécurité, migrations. Vérifier : permissions, validation des entrées, secrets, contraintes, tests, documentation. Attention renforcée : authentification, scores, flags, agent, migrations.

Si l'autre développeur est indisponible et que l'urgence l'exige, le Lead peut fusionner en consignant la raison dans la PR (DEC-036).

## 5.4 Assistants IA
L'auteur comprend chaque ligne fusionnée ; aucun secret ni donnée réelle dans les invites ; toute dépendance proposée est vérifiée ; un assistant ne déploie pas, n'applique pas de migration en production et ne fusionne pas seul.

Protection technique de `main` : Pull Request obligatoire, sans approbation imposée par la forge pour l'instant (DEC-046).

# 6. Pipeline CI/CD

Récupération → installation verrouillée → lint et format → tests unitaires et d'intégration (PostgreSQL et Redis réels) → build → SAST → dépendances → secrets → images → validation.

| Contrôle | Bloque la fusion | Tâche |
|---|---|---|
| Lint, format, build | oui | T094 |
| Tests | oui | T094 |
| Secrets | oui | T097 |
| SAST | constat élevé ou critique | T095 |
| Dépendances | critique ; élevé sauf exception écrite | T096 |
| Images | critère SECURITY_ARCHITECTURE §10.6 | T098 |
| Cohérence des migrations (`makemigrations --check`) | oui | T094 |
| Route sans permission déclarée | oui | T030 |

# 7. Outils (DEC-036)

Python 3.14, Django 5.2 LTS, Node 26 (DEC-042). GitHub et GitHub Actions ; ruff, Bandit, Semgrep ; ESLint, Prettier ; pip-audit, npm audit ; Gitleaks ; Trivy ; pytest, Playwright. Sélection minimale d'abord ; SonarQube seulement si utile.

# 8. Dépendances

Versions verrouillées dès la phase 1 ; nouvelles dépendances examinées (maintenance, licence, existence réelle) ; mises à jour régulières.

# 9. Secrets

Inventaire et détenteurs : SECURITY_ARCHITECTURE.md §17. Fichiers `.env` ignorés ; secrets de CI dans le coffre de la plateforme CI ; gestionnaire de secrets de production **à choisir** ; rotation ; secret exposé : révoquer avant de nettoyer.

# 10. Images Docker

Images de l'application : base fiable, non root, sans secret. Images de challenges : construites par la CI, référencées par digest dans la liste blanche versionnée (DEC-010), déployée sur la plateforme et l'agent. Les failles voulues sont attendues ; les règles d'isolation s'appliquent (SECURITY §10).

# 11. Tests

| Niveau | Contenu |
|---|---|
| Unitaires | règles métier, calculs, transitions |
| Base de données | DB-T01 à DB-T15 |
| API | matrice de permissions, contrat OpenAPI |
| Concurrence | soumissions, instances, confirmations |
| Frontend | composants, parcours Playwright |
| Sécurité | SECURITY_ARCHITECTURE §19 |
| Agent | AGENT_PROTOCOL §10 ; preuve de concept des flags (SECURITY §11.4, T126) |
| Charge | T105, objectifs de SECURITY §16.1 (DEC-039) |

Tout correctif arrive avec un test.

# 12. Vulnérabilités

Critique : bloque la livraison. Élevée : bloque sauf exception. Une exception précise la vulnérabilité, la raison, le risque restant, les compensations, la décision du Lead et la date de réévaluation.

# 13. Déploiement

CI verte → artefacts → analyses → préproduction → tests → approbation du Lead → sauvegarde → migrations → production → vérification → surveillance. Le code applicatif peut revenir en arrière ; une migration de données ne s'annule pas automatiquement : migrations compatibles en deux temps pour les changements destructeurs. **Gel des déploiements pendant une compétition**, sauf correctif urgent.

# 14. Observabilité

Disponibilité, latence, erreurs, échecs de connexion, CPU, mémoire, disque, PostgreSQL, Redis, files Celery, agent (dernier battement), instances, commandes en échec, alertes de triche, expiration des certificats TLS. Journaux structurés avec identifiant de corrélation ; horloges NTP. Outil **à choisir** ; export SIEM en V2.

# 15. Incidents

SECURITY_ARCHITECTURE §20. Priorité : isolation, comptes privilégiés, intégrité des scores.

# 16. Responsabilités

| Domaine | Responsable | Contribution |
|---|---|---|
| Pipeline, secrets, déploiement, surveillance, sauvegardes, hôte challenges | Lead | Développeur |
| Développement et tests | responsable de la tâche (TASK.md) | relecture par l'autre |

Le Lead est aussi développeur et responsable DevSecOps.

# 17. Mise en œuvre progressive

| Moment | Contrôles | Tâches |
|---|---|---|
| Phase 1 | Git, branches, secrets, hooks, CI initiale | T011, T012, T019, T020, T092, T093, T094, T097 |
| Phases 2 à 7 | tests en CI, SAST, dépendances, audit | T095, T096, T113 |
| Phase 5 | images, isolation, mTLS | T098, T053 à T063, T119, T120 |
| Phases 9 et 10 | surveillance, sauvegardes, rollback, recette | T100, T101, T104 à T111 |

# 18. Indicateurs

Zéro vulnérabilité critique ouverte et zéro secret actif exposé à la livraison ; toutes les images de production analysées ; restauration testée avant chaque événement ; 100 % des déploiements tracés.

# 19. À confirmer

Hébergeur, gestionnaire de secrets, outil de surveillance. Objectifs RPO/RTO et charge : SECURITY §16 (DEC-039).

# 20. Historique

| Version | Date | Description |
|---|---|---|
| 1.0 | 26/12/2026 | Proposition initiale (archivée) |
| 2.0 | 26/12/2026 | Responsabilités corrigées, conventions, contrôles reliés aux tâches |
| 3.0 | 26/12/2026 | Signer, tests DB-T11 à T13, renvois aux propositions |
| 3.1 | 26/12/2026 | DEC-036 et DEC-039 validées ; tests DB-T14 et T15 |
| 3.2 | 26/12/2026 | DEC-041 et DEC-042 ; lint, tests et build en CI rattachés à T094 |
