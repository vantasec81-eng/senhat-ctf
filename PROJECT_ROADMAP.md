# PROJECT_ROADMAP.md

# SENHAT CTF Championship — Feuille de route

**Version :** 3.2 · **Date :** 26 décembre 2026 · **Statut :** prévisionnel, sans dates
**Équipe :** un Lead et un développeur · **Initiateur :** le professeur
**Backlog de référence :** `TASK.md` · **Architecture de référence :** `ARCHITECTURE.md`

---

# 1. Objectif

Vue macro du backlog. En cas d'écart, **TASK.md fait foi** (DEC-026). Les 10 sprints du dossier PDF et de la présentation sont remplacés.

# 2. Organisation

Le Lead dirige, développe et porte le DevSecOps ; il décide. Le Développeur développe et relit. Le professeur reçoit les comptes rendus.

# 3. Étapes

| Étape | Nom | Tâches | Résultat |
|---|---|---|---|
| 1 | Cadrage | T001–T010 | Projet prêt à démarrer |
| 2 | Fondations et DevSecOps | T011–T022, T114, T115, T121 ; T092, T093, T094, T097 | Environnement et CI |
| 3 | Comptes, compétitions, équipes | T023–T041, T113, T118, T122 | Socle métier |
| 4 | Challenges et exécution | T042–T063, T119, T120, T126 | Moteur CTF isolé |
| 5 | Scores, tournois, certificats | T064–T080, T116, T117 | Compétition complète |
| 6 | Interface et sécurité transversale | T081–T091, T095, T096, T098–T101, T127 | Version candidate |
| 7 | Validation et production | T102–T112, T128 | Livraison |
| — | Facultatif | T123, T124, T125 | Selon la marge |

Les étapes se chevauchent quand les dépendances le permettent : les écrans suivent les API, et les tâches de la phase 9 citées à l'étape 2 se font dès le début. T047 (flags dynamiques) attend les instances (T061) et la preuve de concept (T126). T128 est classée à l'étape 7 parce qu'elle conditionne l'ouverture, mais se lance dès la phase 0 terminée.

# 4. Jalons

| Jalon | Condition vérifiable |
|---|---|
| J1 Cadrage | T001, T002 et T005 à T010 confirmées par le Lead ; T003 et T004 non requises (DEC-044) |
| J2 Environnement | Les deux développeurs lancent le projet ; CI verte exigée sur chaque PR |
| J3 Socle métier | T031 et T041 réussis |
| J4 Moteur CTF | T126 et T063 réussis |
| J5 Compétition | T071 et T080 réussis |
| J6 Candidate | T091 et T101 terminées |
| J7 Livraison | T111 : recette, isolation, restauration et charge vérifiées |

# 5. Travaux en parallèle

| Flux | Après J2 |
|---|---|
| Métier backend | T023 → T026 → T032, T035 → T037 → T039 |
| Infrastructure | T053 → T126, T054, T119 → T056 → T058 → T061 |

T053 puis T126 n'attendent pas J2 : ils commencent dès que T005 est close.
| Frontend | T081, T082 puis les écrans au rythme des API |

# 6. DevSecOps transversal

Voir DEVSECOPS_PLAN.md §17. Chaque phase livre ses propres tests de sécurité.

# 7. Calendrier

**Aucune date n'est fixée.** TASK.md donne des estimations indicatives : 304.5 jours idéaux hors facultatif, chaîne la plus longue 61.5 jours. Après J2 : comparer au réel, intégrer les disponibilités et une marge, puis seulement proposer une date cible.

# 8. Risques

| Risque | Mesure | Responsable |
|---|---|---|
| Périmètre V1 trop large pour deux personnes | Facultatif en dernier ; réestimer à chaque jalon | Lead |
| Charge concentrée sur le Lead | Rééquilibrer selon les disponibilités | Lead |
| Isolation Docker insuffisante | Prototype tôt (T054), tests T063 et T106 | Lead |
| Protocole agent plus complexe que prévu | T053 avant la phase 5 | Lead |
| Code généré par IA mal vérifié | Revue et tests | les deux |
| Capacité non mesurée | Mesurer les objectifs initiaux de DEC-039 (T105) | Lead |
| Obligations sur les données personnelles non vérifiées | T128 tôt | Lead |
| Mauvaise configuration des serveurs, fuite de secrets, perte de données | Durcissement (T054), gestion des secrets (T019, T097), sauvegardes testées (T109) | Lead |
| Vulnérabilités applicatives, élévation de privilèges | Tests de sécurité et revues (T031, T104) | les deux |
| Manque de coordination | Un responsable par tâche, suivi du §9 | Lead |

## 8bis. Hypothèses à vérifier

| ID | Hypothèse | Si fausse | Vérification |
|---|---|---|---|
| H-01 | Deux serveurs (ou VM sans noyau partagé) seront disponibles | isolation impossible à garantir | T107 |
| H-02 | gVisor est compatible avec les challenges prévus | exclure des challenges | T054 |
| H-03 | Deux noms de domaine utilisables | revoir l'accès aux instances | T120 |
| H-04 | Le premier événement ne dépasse pas 64 équipes | second hôte, test de charge | T105 |
| H-05 | Le Lead et le Développeur peuvent consacrer un temps régulier | calendrier à revoir | après phase 1 |
| H-06 | Aucune donnée sensible n'est collectée | formalités différentes | T128 |
| H-07 | La loi n° 2008-12 reste le texte applicable | revoir SEC §15 | T128 |
| H-08 | Un fournisseur d'e-mail (SMTP) sera disponible | pas de vérification ni d'invitation | T118 |

# 9. Suivi

Point court quotidien ; revue hebdomadaire du backlog et des risques ; compte rendu au professeur à chaque jalon.

# 10. État au 26 décembre 2026

Documentation de conception harmonisée ; DEC-027 à DEC-040 validées. **Aucun code, aucune migration, aucun pipeline, aucune infrastructure.**

# 11. Prochaines actions

1. Phase 0 close le 26/12/2026 ; fixer le plafond de barrages avant la fin de T077 (DEC-037).
2. Créer le dépôt Git (T011).
3. Recalibrer les estimations après la phase 1.
4. Démarrer la phase 1.

# 12. Historique

| Version | Date | Description |
|---|---|---|
| 1.0 | 26/12/2026 | Feuille de route initiale (archivée) |
| 2.0 | 26/12/2026 | Alignement sur le backlog 2.0 |
| 3.0 | 26/12/2026 | T126 à T128, estimations |
| 3.1 | 26/12/2026 | DEC-027 à DEC-040 validées ; jalons inchangés |
| 3.2 | 26/12/2026 | T094 à l'étape 2 ; jalon J1 et départ de T053 alignés sur TASK.md (DEC-043) |
