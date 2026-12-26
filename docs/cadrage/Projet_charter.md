# PROJECT CHARTER

# SENHAT CTF Championship

**Document :** Charte du projet
**Version :** 3.1
**Date :** 26 décembre 2026
**Statut :** Charte de référence, arrêtée par le Lead projet (DEC-014 à DEC-040)

---

## 1. Présentation du projet

SENHAT CTF Championship est un projet de plateforme web dédiée à l'organisation de compétitions de cybersécurité de type Capture The Flag (CTF).

La plateforme doit permettre aux participants de s'inscrire à des compétitions, de rejoindre des équipes, de résoudre des challenges de cybersécurité et de suivre leur progression à travers un système de classement.

Elle doit également fournir aux organisateurs les outils nécessaires pour créer et gérer les compétitions, administrer les challenges, suivre les matchs et traiter les éventuelles contestations.

Le projet prévoit deux formats principaux de compétition :

- **Jeopardy :** les participants résolvent des challenges répartis dans différentes catégories.
- **Tournoi à élimination directe :** les équipes s'affrontent dans des matchs successifs jusqu'à la désignation du vainqueur.

Le développement n'a pas encore commencé. La phase de cadrage et de préparation (phase 0) a été close le 26 décembre 2026.

## 2. Vision du projet

Construire une plateforme CTF fiable, sécurisée et évolutive, capable d'organiser des compétitions de cybersécurité dans un environnement contrôlé.

La sécurité doit être intégrée dès la conception, notamment en raison de l'exécution de challenges potentiellement dangereux dans des environnements isolés.

## 3. Objectifs du projet

Les objectifs principaux sont :

1. Mettre à disposition une plateforme de gestion des compétitions CTF.
2. Permettre la gestion des participants et des équipes.
3. Proposer les formats Jeopardy et tournoi à élimination directe.
4. Permettre aux créateurs de concevoir et gérer des challenges.
5. Mettre en place un système de soumission et de vérification des flags.
6. Afficher les classements et les résultats en temps réel.
7. Permettre aux arbitres de traiter les contestations.
8. Garantir la traçabilité des opérations sensibles.
9. Isoler les environnements d'exécution des challenges.
10. Mettre en place une démarche DevSecOps tout au long du projet.

## 4. Périmètre fonctionnel

Formats Jeopardy et tournoi à élimination directe. Le périmètre V1, V2 et hors périmètre fait l'objet de SPECIFICATIONS_FONCTIONNELLES.md §15 (DEC-020, DEC-038). Toute nouvelle fonction est analysée avant intégration.

---

## 5. Architecture technique de référence

Deux serveurs séparés (plateforme et challenges) : voir ARCHITECTURE.md et AGENT_PROTOCOL.md.

---

## 6. Organisation de la sécurité

La sécurité est intégrée dès la conception : voir SECURITY_ARCHITECTURE.md et PERMISSIONS_MATRIX.md.

---

## 7. Démarche DevSecOps

Voir DEVSECOPS_PLAN.md.

---

## 8. Organisation de l'équipe et gouvernance

| Personne | Rôle | Responsabilités |
|---|---|---|
| Lead | Lead projet, développeur, responsable DevSecOps | Décisions de conception, d'architecture, d'organisation et de périmètre ; pilotage ; développement ; infrastructure et sécurité |
| Développeur | Développeur | Développement, tests, revues techniques |
| Professeur | Initiateur du projet | Reçoit les comptes rendus |

La revue du Développeur et l'avis du professeur ne sont pas des autorisations préalables.

---

## 9. Phases du projet

Le découpage de référence est celui de TASK.md (11 phases, 0 à 10), regroupé en 7 étapes dans PROJECT_ROADMAP.md (DEC-026).

---

## 10. Gestion des risques

Voir PROJECT_ROADMAP.md §8 et SECURITY_ARCHITECTURE.md §22.

---

## 11. Critères de réussite

Le projet sera considéré comme réussi lorsque :

- Les fonctionnalités prévues et validées seront opérationnelles.
- Les utilisateurs pourront participer aux compétitions.
- Les organisateurs pourront gérer les compétitions et les challenges.
- Le système de soumission et de notation fonctionnera correctement.
- Les classements seront cohérents.
- Les environnements de challenges seront isolés.
- Les contrôles de sécurité auront été réalisés.
- Les procédures de sauvegarde et de restauration auront été vérifiées.
- Le déploiement sera documenté.
- La documentation technique et utilisateur sera disponible.

## 12. Livrables attendus

| Livrable | État |
|---|---|
| Projet_charter.md, DECISION_LOG.md, SPECIFICATIONS_FONCTIONNELLES.md | produits |
| ARCHITECTURE.md, AGENT_PROTOCOL.md, DATABASE_SCHEMA.md, API_SPECIFICATION.md | produits |
| SECURITY_ARCHITECTURE.md, PERMISSIONS_MATRIX.md, DEVSECOPS_PLAN.md | produits |
| TASK.md, PROJECT_ROADMAP.md | produits |
| TEST_PLAN.md, DEPLOYMENT_GUIDE.md, USER_DOCUMENTATION.md, TECHNICAL_DOCUMENTATION.md | à produire avec le code |

---

## 13. Suivi et communication

Le suivi du projet reposera sur :

- Un registre centralisé des tâches.
- Un suivi régulier de l'avancement.
- Une documentation des décisions.
- Une identification des blocages.
- Des revues techniques.
- Un suivi des risques.
- Une traçabilité des modifications importantes.

Chaque tâche devra avoir un responsable, un statut et un résultat attendu.

## 14. Conditions de démarrage du développement

Phase 0 close (DECISION_LOG §7). La phase 1 suit l'ordre des dépendances de TASK.md ; aucun `migrate` avant T023.

---

## 15. Points à confirmer

- Nombre maximal de barrages successifs (DEC-037).
- Calendrier : estimations indicatives dans TASK.md, aucune date fixée.
- Hébergement, budget, responsable de traitement des données personnelles.
- Modalités de compte rendu au professeur.

---

## 16. Suivi du document

| Action | Responsable | Date | Statut |
|---|---|---|---|
| Préparation et décision | Lead projet | 26/12/2026 | Fait |
| Revue technique | Développeur | — | Non faite, non bloquante |
| Compte rendu | Professeur | — | À chaque jalon |

---

**Fin du document — Projet_charter.md**

*Ce document constitue la base de référence pour le pilotage du projet SENHAT CTF Championship. Toute modification importante devra être documentée et validée selon le processus de gouvernance du projet.*
