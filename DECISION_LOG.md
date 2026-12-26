# DECISION LOG
# SENHAT CTF Championship

**Document :** Registre des décisions du projet  
**Version :** 3.2  
**Date :** 26 décembre 2026  
**Statut :** référence des décisions — DEC-001 à DEC-046 validées par le Lead projet (DEC-030 et DEC-037 avec modification)

---

## 1. Objectif du document

Le présent document centralise les décisions fonctionnelles et techniques importantes du projet SENHAT CTF Championship.

Il permet de conserver une trace des décisions prises, de leur justification, de leur statut et de leur validation.

Ce registre constitue la référence commune de l'équipe pour éviter les ambiguïtés pendant la conception et le développement.

## 2. Gouvernance et statuts

Le Lead projet décide de la conception, de l'architecture, de l'organisation et du périmètre. Le Développeur développe et peut faire des revues techniques. Le professeur est l'initiateur du projet et reçoit les comptes rendus. Ni la revue du Développeur ni l'avis du professeur ne sont des autorisations préalables.

| Statut | Signification |
|---|---|
| Validée par le Lead projet | Décision applicable, référence pour le développement |
| À étudier | Analyse complémentaire nécessaire |
| Proposée | Recommandation non encore acceptée ; elle n'est pas une décision. Aucune entrée n'a ce statut à la version 3.1 |
| Rejetée | Examinée puis écartée |
| Remplacée | Modifiée par une décision plus récente |

## 3. Registre des décisions

### DEC-001 — Modèle de notation

**Problème :** définir la différence entre une résolution de challenge et les points attribués.

**Décision validée :**

- `Solve` représente le fait qu'un participant ou une équipe a résolu un challenge.
- `Points` représente un registre des mouvements de points.
- Les points sont enregistrés de manière append-only : les anciennes opérations ne sont pas supprimées ou modifiées directement. Une correction passe par une nouvelle opération.

**Justification :**

Cette séparation permet de conserver l'historique des résolutions et des modifications de score. Elle facilite également les audits et les arbitrages.

**Statut :** Validée par le Lead projet

### DEC-002 — Gestion des flags statiques et dynamiques

**Problème :** déterminer si les challenges doivent utiliser uniquement des flags statiques ou également des flags dynamiques.

**Décision validée :**

La plateforme prendra en charge les deux mécanismes :

- Flag statique : valeur identique pour tous les participants.
- Flag dynamique : valeur unique générée pour une instance ou un participant selon le fonctionnement du challenge.

**Justification :**

Cette approche permet de prendre en charge différents types de challenges et d'améliorer la personnalisation et le contrôle des instances.

**Statut :** Validée par le Lead projet

### DEC-003 — Gestion des joueurs individuels et des équipes

**Problème :** déterminer comment représenter les participants individuels dans le système.

**Décision validée :**

Un participant individuel sera représenté comme une équipe composée d'un seul membre.

**Justification :**

Cette approche permet d'utiliser un modèle de données commun pour les compétitions individuelles et par équipes. Elle évite de multiplier les mécanismes de gestion des participants.

**Statut :** Validée par le Lead projet

### DEC-004 — Composition et modification des équipes

**Problème :** déterminer si les membres d'une équipe peuvent changer après sa confirmation dans une compétition.

**Décision validée :**

- La composition de l'équipe est figée au moment de la confirmation de son inscription.
- Les membres ne peuvent pas être modifiés librement après cette confirmation.
- Un remplacement exceptionnel peut être autorisé par un administrateur.
- Toute modification exceptionnelle doit être justifiée et enregistrée dans les journaux d'audit.

**Justification :**

Cette règle protège l'équité des compétitions et empêche les modifications opportunistes de composition.

**Précision (26/12/2026) :** la composition est photographiée à la confirmation de l'inscription (`RegistrationMember`). Seul le super administrateur autorise un remplacement. Voir DEC-019.

**Statut :** Validée par le Lead projet

### DEC-005 — Gestion des tableaux incomplets dans les tournois

**Problème :** déterminer comment organiser un tournoi lorsque le nombre d'équipes inscrites ne correspond pas à une puissance de deux.

**Décision validée :**

- Les tableaux seront construits sur une taille correspondant à une puissance de deux.
- Les équipes bénéficiant des meilleurs classements ou têtes de série pourront recevoir un bye.
- Un bye permet à une équipe de passer automatiquement au tour suivant sans disputer de match à ce tour.

**Justification :**

Cette méthode permet de gérer les tournois avec un nombre variable d'équipes tout en conservant une structure d'élimination directe cohérente.

**Statut :** Validée par le Lead projet

### DEC-006 — Attribution des challenges aux matchs

**Problème :** déterminer comment les challenges sont attribués aux matchs d'un même tour.

**Décision validée :**

Tous les matchs d'un même tour utilisent le même lot de challenges.

Le lot est rattaché à la phase du tournoi et possède une durée définie.

**Justification :**

Cette approche garantit des conditions de compétition équitables entre les équipes participant au même tour.

**Référence :** décision déjà marquée comme validée dans le dossier d'architecture.

**Précision (26/12/2026) :** le lot est une entité (`ChallengeLot`) rattachée à la phase ; un barrage a son propre lot. Voir DEC-025.

**Statut :** Validée par le Lead projet

### DEC-007 — Propriété des challenges

**Problème :** déterminer si les challenges sont propres à une compétition ou proviennent d'une banque globale partagée.

**Décision validée :**

Dans la première version, les challenges seront associés à une compétition.

Une possibilité de duplication de challenges pourra être envisagée pour faciliter leur réutilisation.

**Justification :**

Cette approche simplifie la gestion des challenges et évite les dépendances complexes entre plusieurs compétitions.

**Statut :** Validée par le Lead projet

### DEC-008 — Portée des rôles utilisateurs

**Problème :** déterminer si les rôles doivent être globaux ou spécifiques à une compétition.

**Décision validée :**

- Le rôle de capitaine est associé à l'adhésion d'un membre à une équipe dans une compétition.
- Le rôle d'arbitre est associé à un match.
- Les autres rôles administratifs et de gestion sont gérés au niveau de la plateforme.

**Justification :**

Cette organisation permet d'attribuer des responsabilités adaptées au contexte sans donner inutilement des privilèges globaux.

**Précision (26/12/2026) :** le capitaine d'une compétition est porté par la composition figée (`RegistrationMember.is_captain`) ; l'adhésion à l'équipe porte le capitaine qui gère l'équipe avant inscription. Voir DEC-018.

**Statut :** Validée par le Lead projet

### DEC-009 — Cohérence entre les résolutions et les inscriptions

**Problème :** garantir qu'une résolution de challenge concerne un participant ou une équipe correctement inscrit à la compétition correspondante.

**Décision validée :**

Les contrôles de cohérence seront réalisés au niveau de la couche métier du backend.

Des tests automatisés devront vérifier les relations entre les inscriptions et les résolutions.

L'utilisation de contraintes supplémentaires en base de données pourra être étudiée si nécessaire.

**Justification :**

Cette approche protège l'intégrité des données et limite les incohérences dans les résultats des compétitions.

**Précision (26/12/2026, DEC-014) :** en plus de la couche service, des clés composites en base garantissent que résolution, inscription et challenge appartiennent à la même compétition. Le droit de jouer un challenge (lot, match, fenêtre de temps) reste contrôlé par le service, avec tests.

**Statut :** Validée par le Lead projet

### DEC-010 — Images Docker autorisées

**Problème :** déterminer quelles images Docker pourront être utilisées pour exécuter les challenges.

**Décision validée :**

La première version utilisera une liste d'images Docker autorisées (allowlist), définie et contrôlée par les administrateurs techniques.

Les organisateurs ne pourront pas ajouter librement des images Docker arbitraires.

Une gestion plus avancée du catalogue d'images pourra être envisagée ultérieurement.

**Justification :**

Cette mesure réduit les risques liés à l'exécution d'images non contrôlées sur le serveur des challenges.

**Précision (26/12/2026, Lead projet) :** la liste est définie **en configuration versionnée**, pas en table. Chaque entrée associe une clé d'image à un digest. L'agent la vérifie lui-même. Il n'existe pas d'interface de gestion des images en V1.

**Statut :** Validée par le Lead projet

### DEC-011 — Génération des certificats

**Problème :** déterminer si les certificats doivent être enregistrés systématiquement dans la base de données ou générés à la demande.

**Décision validée :**

Les certificats seront générés au format PDF à partir des résultats officiels des compétitions.

Ils ne seront pas stockés systématiquement si leur génération à la demande est suffisante.

**Justification :**

Cette approche évite de conserver inutilement de nombreux fichiers et permet de générer les certificats à partir des données officielles.

**Précision (26/12/2026, DEC-014) :** la délivrance est tracée (entité `Certificate` avec code de vérification et données figées). Le fichier PDF n'est pas stocké.

**Statut :** Validée par le Lead projet

### DEC-012 — Gestion des points fixes ou dégressifs

**Problème :** déterminer si la valeur des challenges doit être fixe ou diminuer en fonction du nombre de résolutions.

**Décision validée :**

La première version utilisera un système de points fixes.

La conception devra permettre d'envisager ultérieurement d'autres systèmes de notation sans remettre en cause l'ensemble du modèle.

**Justification :**

Un système fixe est plus simple à comprendre, à tester et à administrer pour une première version.

**Statut :** Validée par le Lead projet

### DEC-013 — Clarification de la règle « Un flag, un seul point »

**Problème :** le libellé présent dans le dossier d'architecture peut créer une confusion entre la soumission d'un flag et l'attribution des points.

**Décision validée :**

Remplacer le libellé par :

**« Un challenge, des points une seule fois. »**

La règle métier doit empêcher qu'une même équipe obtienne plusieurs fois les points d'un même challenge en soumettant plusieurs fois le bon flag.

**Justification :**

Cette formulation correspond mieux au fonctionnement attendu du système de notation.

**Statut :** Validée par le Lead projet

---

### DEC-014 — Modèle de données de référence

**Problème :** deux modèles incompatibles (dossier PDF, 20 entités en `bigint` ; DATABASE_SCHEMA.md 1.0, 29 tables en UUID).

**Décision :**

- Les 20 entités du PDF sont la base conceptuelle.
- Ajouts : composition figée par inscription, secret 2FA chiffré, historique des décisions d'arbitrage, trace des certificats sans stockage obligatoire du PDF.
- Clés primaires UUID (cela ne remplace aucun contrôle de permission).
- Un joueur ne peut pas appartenir à deux équipes d'une même compétition.
- L'unicité d'équipe active est revue pour le solo et la participation à plusieurs compétitions.
- L'unicité des attributions de points est protégée, avec corrections traçables.
- Le journal d'audit est dans une app indépendante, sans dépendance circulaire.
- Un barrage utilise un lot de challenges distinct.
- Le registre des points est protégé contre la modification et la suppression.

**Justification :** contraintes en base plus précises dans le PDF ; meilleur respect de DEC-004 et DEC-008 dans l'ancien schéma.

**Référence :** DATABASE_SCHEMA.md 2.0. Remplace la proposition DEC-014 (archivée).

**Statut :** Validée par le Lead projet

### DEC-015 — Communication plateforme / serveur de challenges

**Problème :** le PDF faisait lire à l'agent le Redis de la plateforme (OI-05).

**Décision :** l'agent initie toutes les connexions vers un point d'accès HTTPS dédié, avec authentification mutuelle (mTLS). Les commandes sont signées, à usage unique et expirantes. L'agent n'a aucun accès à Redis, PostgreSQL ni à l'API publique. La formule « aucune route vers la plateforme » est remplacée par « une seule route, vers un seul port, dédié à l'agent ».

**Référence :** AGENT_PROTOCOL.md. **Statut :** Validée par le Lead projet

### DEC-016 — Authentification et sessions

**Décision :** sessions Django côté serveur, cookies sécurisés et protection CSRF ; frontend et API sur la même origine ; mots de passe hachés en Argon2 ; identifiant de connexion : adresse e-mail.

**Référence :** SECURITY_ARCHITECTURE.md §7. **Statut :** Validée par le Lead projet

### DEC-017 — Double authentification

**Décision :** obligatoire pour le super administrateur, l'organisateur, le créateur de challenges et toute personne affectée comme arbitre. Facultative pour les autres.

**Statut :** Validée par le Lead projet

### DEC-018 — Rôles plateforme

**Décision :** un seul rôle plateforme par compte : participant, créateur de challenges, organisateur ou super administrateur. L'organisateur dispose aussi des droits de créateur. Capitaine et arbitre sont des rôles contextuels.

**Statut :** Validée par le Lead projet

### DEC-019 — Appartenance aux équipes

**Décision :** pas d'unicité globale « une équipe active par utilisateur ». Un joueur n'apparaît que dans une seule inscription par compétition. Le solo utilise une équipe personnelle d'un membre.

**Statut :** Validée par le Lead projet

### DEC-020 — Périmètre de la V1

| Classe | Fonctionnalités |
|---|---|
| V1 obligatoire | Comptes, 2FA, équipes, invitations, inscriptions, Jeopardy, tournoi, challenges, flags, instances, scores, classement temps réel, litiges, sanctions, forfait, disqualification, publication du champion, certificats, audit |
| V1 facultative | Check-in, indices, duplication de challenges |
| V2 | Points dégressifs, gestion des images dans l'interface, export SIEM |

**Statut :** Validée par le Lead projet. Le classement des autres fonctions (SPECIFICATIONS_FONCTIONNELLES.md §15) était « Proposé » ; il est validé par DEC-038 le 26/12/2026.

### DEC-021 — Valeurs par défaut et départage

**Décision :** instance 60 minutes ; 10 soumissions par minute et par inscription ; invitation valable 7 jours ; fichiers 50 Mo au plus. Départage d'un match, à égalité de points : heure de la première résolution, nombre de résolutions, rang de qualification, puis barrage. Départage Jeopardy : score, puis heure à laquelle ce score a été atteint.

**Statut :** Validée par le Lead projet

### DEC-022 — Flags

**Décision :** un seul flag actif par challenge. Comparaison par empreinte HMAC-SHA256 avec version de clé.

**Conception associée (détail technique) :** le flag dynamique est dérivé du challenge, de l'inscription, de l'instance et d'un aléa ; il n'est jamais stocké en clair.

**Note (26/12/2026) :** DEC-027, validée le 26/12/2026, remplace le seul détail de dérivation ci-dessus par un tirage aléatoire ; le flag actif unique et le HMAC versionné restent. Preuve de concept obligatoire (T126).

**Statut :** Validée par le Lead projet

### DEC-023 — Autorité sur les litiges

**Décision :** un litige lié à un match est tranché par l'arbitre du match ou l'organisateur de la compétition ; sans match, par l'organisateur.

**Statut :** Validée par le Lead projet

### DEC-024 — Fraude et correction de score

**Décision :** une résolution frauduleuse est marquée invalidée, jamais supprimée, et compensée par une ligne de points inverse.

**Statut :** Validée par le Lead projet

### DEC-025 — Lots de challenges et barrages

**Décision :** les challenges d'un tour forment un lot rattaché à la phase ; un barrage a un lot distinct, rattaché au match de barrage ; un challenge n'appartient qu'à un lot.

**Statut :** Validée par le Lead projet

### DEC-026 — Planning de référence

**Décision :** TASK.md est la seule référence des tâches et PROJECT_ROADMAP.md sa vue macro. Les 10 sprints du PDF et de la présentation, et les 10 phases de la charte 1.0, sont remplacés. T001 à T112 sont conservées ; les sujets non couverts sont ajoutés à partir de T113.

**Statut :** Validée par le Lead projet

---

## 4. Synthèse générale

| ID | Sujet | Statut |
|---|---|---|
| DEC-001 | Modèle de notation | Validée par le Lead projet |
| DEC-002 | Gestion des flags statiques et dynamiques | Validée par le Lead projet |
| DEC-003 | Gestion des joueurs individuels et des équipes | Validée par le Lead projet |
| DEC-004 | Composition et modification des équipes | Validée par le Lead projet |
| DEC-005 | Gestion des tableaux incomplets dans les tournois | Validée par le Lead projet |
| DEC-006 | Attribution des challenges aux matchs | Validée par le Lead projet |
| DEC-007 | Propriété des challenges | Validée par le Lead projet |
| DEC-008 | Portée des rôles utilisateurs | Validée par le Lead projet |
| DEC-009 | Cohérence entre les résolutions et les inscriptions | Validée par le Lead projet |
| DEC-010 | Images Docker autorisées | Validée par le Lead projet |
| DEC-011 | Génération des certificats | Validée par le Lead projet |
| DEC-012 | Gestion des points fixes ou dégressifs | Validée par le Lead projet |
| DEC-013 | Clarification de la règle « Un flag, un seul point » | Validée par le Lead projet |
| DEC-014 | Modèle de données de référence | Validée par le Lead projet |
| DEC-015 | Communication plateforme / serveur de challenges | Validée par le Lead projet |
| DEC-016 | Authentification et sessions | Validée par le Lead projet |
| DEC-017 | Double authentification | Validée par le Lead projet |
| DEC-018 | Rôles plateforme | Validée par le Lead projet |
| DEC-019 | Appartenance aux équipes | Validée par le Lead projet |
| DEC-020 | Périmètre de la V1 | Validée par le Lead projet |
| DEC-021 | Valeurs par défaut et départage | Validée par le Lead projet |
| DEC-022 | Flags | Validée par le Lead projet |
| DEC-023 | Autorité sur les litiges | Validée par le Lead projet |
| DEC-024 | Fraude et correction de score | Validée par le Lead projet |
| DEC-025 | Lots de challenges et barrages | Validée par le Lead projet |
| DEC-026 | Planning de référence | Validée par le Lead projet |
| DEC-027 | Flags dynamiques sans clé de dérivation, commandes signées hors exposition | Validée par le Lead projet |
| DEC-028 | Portée de l'organisateur, des créateurs et conflits d'intérêts | Validée par le Lead projet |
| DEC-029 | Relecture et publication des challenges | Validée par le Lead projet |
| DEC-030 | Paramètres des comptes et sessions | Validée par le Lead projet, avec modification |
| DEC-031 | Règles d'arbitrage de détail | Validée par le Lead projet |
| DEC-032 | Visibilité du classement, du tableau et des événements | Validée par le Lead projet |
| DEC-033 | Types de certificats | Validée par le Lead projet |
| DEC-034 | Check-in (fonction facultative) | Validée par le Lead projet |
| DEC-035 | Niveau d'isolation et accès aux instances | Validée par le Lead projet |
| DEC-036 | Dépôt, branches et outillage | Validée par le Lead projet |
| DEC-037 | Déroulement du tournoi et départage de dernier recours | Validée par le Lead projet, avec modification |
| DEC-038 | Compléments de périmètre | Validée par le Lead projet |
| DEC-039 | Objectifs de capacité, disponibilité et reprise | Validée par le Lead projet |
| DEC-040 | Données personnelles et conservation | Validée par le Lead projet |
| DEC-041 | Visibilité du dépôt | Validée par le Lead projet |
| DEC-042 | Versions de référence | Validée par le Lead projet |
| DEC-043 | Part du Développeur dans la clôture de la phase 0 | Remplacée par DEC-044 |
| DEC-044 | La phase 0 ne dépend pas du Développeur | Validée par le Lead projet |
| DEC-045 | Sources des challenges | Validée par le Lead projet |
| DEC-046 | Publication et protection de `main` | Validée par le Lead projet |

## 4bis. Traçabilité de DEC-001 à DEC-026

Le contexte, le problème, le choix et la justification figurent au §3 et ne sont pas réécrits. **Auteur de la décision :** Lead projet. **Statut :** validée par le Lead projet. **Date d'inscription au registre :** 26/12/2026 ; pour DEC-001 à DEC-013, la date réelle de la décision n'a pas été consignée (le PDF du 21/12/2026 les listait « À valider », sauf la règle du lot commun). « Non consignées » : les alternatives n'ont pas été enregistrées à l'époque et ne sont pas reconstituées.

| DEC | Alternatives étudiées | Conséquences | Documents | Tâches |
|---|---|---|---|---|
| DEC-001 | non consignées | registre des points séparé des résolutions | DB §4.7, SF §10 | T065, T066 |
| DEC-002 | flags statiques seuls | deux chemins de vérification ; les dynamiques exigent une instance | DB §4.6, SEC §11 | T046, T047 |
| DEC-003 | circuit distinct pour les joueurs seuls | équipe solo créée automatiquement | DB §4.3, SF §6 | T038 |
| DEC-004 | composition libre | photographie de la composition ; remplacement tracé | DB §4.4, SF §6.2-6.3 | T039, T040 |
| DEC-005 | non consignées | taille 8 à 128, byes | DB §4.5, SF §11 | T073, T074 |
| DEC-006 | lot propre à chaque match (ancien schéma) | lot rattaché à la phase | DB §4.6, SF §11 | T076 |
| DEC-007 | banque globale partagée | duplication facultative | DB §4.6 | T042, T125 |
| DEC-008 | rôles tous globaux | capitaine et arbitre contextuels | PERMISSIONS §2 | T026 |
| DEC-009 | trigger seul ; contrôle applicatif seul | clés composites en plus du service | DB §4.7 | T049, T065 |
| DEC-010 | table administrable | aucun écran de gestion des images en V1 | SEC §10.6, AGENT §5 | T057 |
| DEC-011 | PDF stockés ; aucune trace | entité Certificate, PDF régénéré | DB §4.7 | T116 |
| DEC-012 | points dégressifs | registre compatible avec le dégressif | DB §4.7 | T051 |
| DEC-013 | libellé « Un flag, un seul point » | unicité du Solve | SF §9 | T067 |
| DEC-014 | modèle 1.0 (29 tables) ; modèle PDF seul | 28 entités | DB | T023, T032, T035, T042 |
| DEC-015 | Redis partagé ; second Redis ; broker ; API sur l'agent (AGENT §1) | une route unique vers un port dédié | AGENT, SEC §4 | T053, T056, T119 |
| DEC-016 | non consignées | même origine, CORS fermé | SEC §7, API §1 | T024, T025 |
| DEC-017 | 2FA pour le super administrateur seul | 2FA exigée aussi des arbitres | SEC §7.2 | T029 |
| DEC-018 | plusieurs rôles par compte | organisateur = créateur + gestion | PERMISSIONS §2 | T026 |
| DEC-019 | une équipe active par joueur (PDF) | exclusion en base | DB §4.4 | T039 |
| DEC-020 | non consignées | T123 à T125 facultatives | SF §15 | T123-T125 |
| DEC-021 | non consignées | valeurs codées en paramètres | SF, DB §7 | T036, T061, T064, T077 |
| DEC-022 | plusieurs flags actifs | HMAC versionné ; détail de génération revu par DEC-027 | SEC §11 | T046-T048 |
| DEC-023 | arbitres seuls | l'organisateur tranche sans match | PERMISSIONS §3 | T079 |
| DEC-024 | suppression de la résolution | contre-passation | DB §4.7, §6 | T068 |
| DEC-025 | lot du tour rejoué au barrage | LotChallenge : un challenge, un lot | DB §4.6 | T076, T077 |
| DEC-026 | quatre découpages concurrents | TASK.md seul | TASK, ROADMAP | T010 |

## 5. Processus de gestion des décisions

Toute nouvelle décision importante devra suivre le processus suivant :

1. Identification du problème ou de la question.
2. Analyse des différentes possibilités.
3. Formulation d'une recommandation.
4. Revue technique par le Développeur si utile (non bloquante).
5. Décision du Lead projet.
6. Mise à jour du présent registre.

Une décision déjà validée ne devra pas être modifiée sans documenter la nouvelle décision, sa justification et la date de la décision du Lead.

## 6. Historique des modifications

| Version | Date | Auteur | Description |
|---|---|---|---|
| 1.0 | 26/12/2026 | Lead | Création du registre des décisions |
| 1.1 | 26/12/2026 | Lead | Mise à jour des 13 décisions |
| 2.0 | 26/12/2026 | Lead (rédaction assistée par IA) | Gouvernance, précisions à DEC-004, 006, 008 à 011, ajout de DEC-014 à DEC-026 |
| 3.0 | 26/12/2026 | Rédaction assistée par IA | Traçabilité de DEC-001 à DEC-026 ; DEC-027 à DEC-040 proposées (aucune validée) |
| 3.1 | 26/12/2026 | Lead (décision) ; rédaction assistée par IA | Validation de DEC-027 à DEC-040 par le Lead : 12 sans modification ; DEC-030 et DEC-037 avec modification |
| 3.2 | 26/12/2026 | Lead (décision) ; rédaction assistée par IA | §6ter : neuf choix de conception de détail validés sans modification |

## 6bis. Décisions DEC-027 à DEC-046

**Validées le 26/12/2026 par le Lead projet** : 12 sans modification, 2 avec modification (DEC-030 et DEC-037). Ce sont des décisions du Lead, et non des validations collectives. Les recommandations (contexte, choix, alternatives) sont conservées telles que rédigées par l'assistant IA ; « Choix recommandé » désigne désormais le choix retenu, complété le cas échéant par les modifications approuvées. Revue : OI_DECISIONS_REVIEW.md (archivée, état v3.3).

Une validation de décision n'est ni une réalisation ni une preuve : les conditions prévues restent à remplir (preuve de concept de DEC-027, prototype d'isolation de DEC-035, mesure des objectifs initiaux de DEC-039, vérification juridique T128 de DEC-040).

### DEC-027 — Flags dynamiques sans clé de dérivation, commandes signées hors exposition

- **Contexte :** La passerelle agent, joignable par l'hôte challenges, devait recalculer le flag et donc détenir la clé maîtresse de dérivation (OI-39).
- **Problème :** Un secret maître dans un processus exposé permet de calculer tous les flags.
- **Choix recommandé :** Flag aléatoire de 128 bits par instance, généré par un worker interne « signer » ; base : empreinte HMAC et flag scellé (chiffré) pour la clé publique de l'hôte ; commande signée par le signer ; la passerelle agent ne fait que relayer et ne détient aucun secret de flag ni de signature.
- **Alternatives :** A : dérivation dans la passerelle (état antérieur). B : dérivation dans un worker, flag transmis à la passerelle. C : service de dérivation ou coffre dédié (KMS/Transit). D : retenue. Comparaison : SECURITY_ARCHITECTURE §11.3.
- **Justification :** Supprime le secret maître au lieu de le protéger ; aucun service nouveau à exploiter hormis un worker Celery.
- **Conséquences :** Remplace le seul détail de dérivation de DEC-022 (le flag unique et le HMAC versionné restent). Nouvelle paire de clés sur l'hôte challenges. Preuve de concept obligatoire.
- **Documents :** SEC §11, AGENT_PROTOCOL, DB §4.6, §8 · **Tâches :** T126, T047, T055, T056, T119
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-028 — Portée de l'organisateur, des créateurs et conflits d'intérêts

- **Contexte :** DEC-018 ne dit pas sur quelles compétitions agit un rôle.
- **Problème :** Accès trop larges ; un membre du staff pourrait jouer.
- **Choix recommandé :** Un organisateur gère les compétitions qu'il a créées. Un créateur peut proposer un challenge dans toute compétition non terminée dont il voit les informations minimales ; il ne voit que ses challenges. Ne peuvent pas être inscrits dans une compétition : son organisateur, l'auteur d'un de ses challenges, l'arbitre d'un de ses matchs ; le super administrateur ne joue jamais.
- **Alternatives :** Organisateurs omnipotents ; affectation explicite des créateurs par compétition (table de plus).
- **Justification :** Simple, sans nouvelle entité.
- **Conséquences :** Contrôles à la confirmation, à la création de challenge et à l'affectation d'arbitre.
- **Documents :** PERMISSIONS §2, DB §4 · **Tâches :** T026, T037, T039, T044
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-029 — Relecture et publication des challenges

- **Contexte :** Le PDF permettait au créateur de publier.
- **Problème :** Publication sans seconde lecture.
- **Choix recommandé :** Le créateur soumet ; l'organisateur de la compétition ou le super administrateur publie, archive ou renvoie en brouillon avec motif.
- **Alternatives :** Publication par le créateur (PDF).
- **Justification :** Séparation des tâches.
- **Conséquences :** Route de renvoi en brouillon ; un organisateur auteur publie son propre challenge (limite acceptée).
- **Documents :** SF §7.1, API §6, PERMISSIONS · **Tâches :** T050
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-030 — Paramètres des comptes et sessions

- **Contexte :** DEC-016 et 017 ne fixent pas les valeurs.
- **Problème :** Valeurs improvisées.
- **Choix recommandé :** E-mail vérifié avant inscription ; mot de passe d'au moins 12 caractères ; sessions participant 12 h d'inactivité / 24 h, privilégié 30 min / 8 h ; nouvelle saisie 2FA après 10 min pour les actions sensibles ; au moins deux super administrateurs ; révocation des sessions par version de session ; 5 essais de connexion par minute.
- **Alternatives :** Sessions plus longues ; pas de ressaisie 2FA.
- **Justification :** Compromis usuel entre gêne et risque.
- **Conséquences :** Champs User.session_version et mfa_last_used_step.
- **Documents :** SEC §7, DB §4.2 · **Tâches :** T024, T025, T029
- **Modifications approuvées par le Lead (26/12/2026) :** tous les paramètres ci-dessus sont conservés sans changement, ainsi que les champs `User.session_version` et `mfa_last_used_step`. Renforcements ajoutés :
  1. les comptes super administrateurs sont nominatifs et distincts ; le partage d'un compte privilégié est interdit ;
  2. la 2FA est obligatoire pour les comptes super administrateurs (DEC-017) ;
  3. la récupération d'un compte super administrateur suit une procédure contrôlée, tracée et auditée ;
  4. une procédure d'urgence documentée couvre la perte d'accès aux comptes super administrateurs ;
  5. la limitation des tentatives de connexion est appliquée côté serveur et ne dépend pas du seul frontend ;
  6. les opérations de récupération et de révocation laissent des traces d'audit.
- **Documents ajoutés par la modification :** API §2 et §12, PERMISSIONS §2-3 · **Tâches ajoutées :** T027, T031, T122
- **Statut :** Validée par le Lead projet, avec modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-031 — Règles d'arbitrage de détail

- **Contexte :** DEC-023 fixe qui tranche, pas le reste.
- **Problème :** Cas non couverts.
- **Choix recommandé :** L'arbitre peut avertir, pénaliser, déclarer forfait sur son match ; disqualification et bannissement : organisateur. Validation de match par l'organisateur en repli avec motif. Double absence : annulation ou décision motivée de l'organisateur. Litige : jusqu'à la validation du match, ou 24 h après la fin en Jeopardy ; révision par l'organisateur sans effacement.
- **Alternatives :** Toutes les sanctions réservées à l'organisateur ; aucun délai de litige.
- **Justification :** Arbitrage rapide, traces complètes.
- **Conséquences :** Contrôles de portée dans le service.
- **Documents :** SF §11-12, PERMISSIONS · **Tâches :** T077, T078, T117
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-032 — Visibilité du classement, du tableau et des événements

- **Contexte :** Canaux publics et authentifiés confondus (OI-15).
- **Problème :** Fuite d'information.
- **Choix recommandé :** Réglage par compétition : public (défaut) ou participants ; il s'applique au classement, au tableau et aux scores de match. `solve.created` aux seuls participants et au staff. Gel du classement en V2.
- **Alternatives :** Toujours public ; toujours authentifié ; gel en V1.
- **Justification :** Couvre les finales en salle et les compétitions fermées.
- **Conséquences :** Anonyme : 404 si réservé aux participants.
- **Documents :** PERMISSIONS §5, API §13 · **Tâches :** T069, T070, T088
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-033 — Types de certificats

- **Contexte :** DEC-011 ne liste pas les types.
- **Problème :** Contenu indéfini.
- **Choix recommandé :** Participation (par membre), classement, champion (par membre). Émission par l'organisateur après publication ; vérification publique minimale.
- **Alternatives :** Certificats d'équipe seuls.
- **Justification :** Utile aux participants.
- **Conséquences :** Payload figé avec noms ; effacement sur demande par révocation et réémission anonymisée (DEC-040).
- **Documents :** SF §13, DB §4.7 · **Tâches :** T116
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-034 — Check-in (fonction facultative)

- **Contexte :** Trois règles contradictoires : forfait automatique (PDF, SF), forfait proposé (T123), état `check_in` de match sans champ par équipe.
- **Problème :** Comportement indéfini.
- **Choix recommandé :** Si réalisé : check-in par inscription, avant le début de la compétition ; l'absence est signalée à l'organisateur, qui prononce ou non le forfait. Pas de check-in par match ; l'état `check_in` de match est retiré en V1.
- **Alternatives :** Forfait automatique ; check-in par match (deux champs de plus).
- **Justification :** Aucune élimination sans décision humaine.
- **Conséquences :** Aucun champ ajouté.
- **Documents :** SF §6.2, DB §5 · **Tâches :** T123
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-035 — Niveau d'isolation et accès aux instances

- **Contexte :** DEC-010 et 015 ne fixent pas le durcissement.
- **Problème :** Évasion ou accès croisé.
- **Choix recommandé :** gVisor par défaut pour pwn et reverse dynamique, sous réserve du prototype ; challenges noyau ou root exclus sans micro-VM ; ni SSH brut ni UDP ; instances sous un nom de domaine distinct de celui de la plateforme ; 3 instances actives au plus par inscription.
- **Alternatives :** runc seul ; micro-VM partout (coût).
- **Justification :** Réduit le risque pour un coût maîtrisable.
- **Conséquences :** Second domaine et certificat générique sur l'hôte challenges.
- **Documents :** SEC §10 · **Tâches :** T054, T058, T061, T120
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-036 — Dépôt, branches et outillage

- **Contexte :** Convention non confirmée.
- **Problème :** Pratiques divergentes.
- **Choix recommandé :** Dépôt unique, `main` protégée, branches courtes, pas de `develop`, Conventional Commits, fusion urgente sans relecture seulement avec motif écrit ; outillage initial de DEVSECOPS §7.
- **Alternatives :** Deux dépôts ; GitFlow.
- **Justification :** Adapté à deux développeurs.
- **Conséquences :** À appliquer en T011-T012. Complétée par DEC-041 (dépôt public).
- **Documents :** DEVSECOPS §5, §7 · **Tâches :** T011, T012, T093
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-037 — Déroulement du tournoi et départage de dernier recours

- **Contexte :** DEC-021 et 025 ne décrivent pas le barrage en cours d'exécution.
- **Problème :** Match bloqué ou résultat contestable.
- **Choix recommandé :** Les matchs d'une phase démarrent ensemble. Égalité totale : le match reste « à valider », un match de barrage est créé, l'organisateur lui attribue un lot puis le démarre ; son vainqueur devient celui du match d'origine (`win_reason = playoff`) ; nouvel ex æquo : nouveau barrage. Jeopardy : après score et heure d'atteinte, heure de confirmation de l'inscription.
- **Alternatives :** Démarrages décalés ; tirage au sort.
- **Justification :** Déterministe et équitable.
- **Conséquences :** Des challenges de réserve doivent être prêts.
- **Documents :** DB §4.5, §7, SF §11 · **Tâches :** T077
- **Modifications approuvées par le Lead (26/12/2026) :** les règles ci-dessus sont conservées. Le système ne permet pas une succession illimitée de barrages :
  1. un nombre maximal de barrages successifs est défini ;
  2. ce maximum atteint sans départage, le match reste en attente d'une décision de l'organisateur ;
  3. l'organisateur applique une procédure exceptionnelle de départage documentée, équitable et auditée ;
  4. la décision exceptionnelle est motivée et enregistrée ;
  5. l'historique des barrages, des résultats et de la décision finale n'est jamais supprimé ;
  6. aucun tirage au sort improvisé n'est effectué ;
  7. le système empêche qu'un match reste bloqué indéfiniment sans possibilité de traitement.
- **Paramètre non fixé :** le nombre maximal de barrages successifs reste **à confirmer** par le Lead (configuration métier). Aucune valeur n'est retenue.
- **Documents ajoutés par la modification :** API §9, PERMISSIONS §3 · **Tâches ajoutées :** T076, T080, T117
- **Statut :** Validée par le Lead projet, avec modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-038 — Compléments de périmètre

- **Contexte :** DEC-020 ne classe pas toutes les fonctions.
- **Problème :** Dérive du périmètre.
- **Choix recommandé :** V1 : e-mails de vérification, invitation et réinitialisation. V2 : notifications, co-organisateurs, gel du classement, banque partagée. Hors périmètre : paiement, messagerie, application mobile native, Attack-Defense, King of the Hill. Interface en français. Fichiers : tout type, 50 Mo, contrôles SECURITY §13.
- **Alternatives :** Inclure les notifications en V1.
- **Justification :** Protège la charge de deux personnes.
- **Conséquences :** Aucune tâche V2 au backlog.
- **Documents :** SF §15, §17 · **Tâches :** T045, T081, T118
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-039 — Objectifs de capacité, disponibilité et reprise

- **Contexte :** Aucun objectif chiffré (OI-24).
- **Problème :** Dimensionnement et sauvegardes impossibles à vérifier.
- **Choix recommandé :** Objectifs initiaux de SECURITY_ARCHITECTURE §16 : palier 64 équipes et 250 participants simultanés, 150 instances ; disponibilité 99 % sur la fenêtre de compétition hors perte d'un serveur ; RPO 5 min et RTO 1 h en événement, 24 h hors événement.
- **Alternatives :** Haute disponibilité (second serveur, réplication) ; aucun objectif.
- **Justification :** Atteignable sans redondance par une petite équipe.
- **Conséquences :** Stockage hors site, archivage WAL, exercice de restauration ; 128 équipes non garanties sans second hôte et test de charge.
- **Documents :** SEC §16, ARCHITECTURE §8 · **Tâches :** T105, T107, T109
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-040 — Données personnelles et conservation

- **Contexte :** Aucune durée ni droits définis (OI-25) ; les journaux en ajout seul empêchent toute purge.
- **Problème :** Conservation illimitée, demandes impossibles à traiter.
- **Choix recommandé :** Inventaire et durées de SECURITY_ARCHITECTURE §15 ; export et anonymisation de compte ; purge par un compte dédié, seule exception aux triggers ; vérification juridique et formalités CDP avant toute ouverture à des participants réels.
- **Alternatives :** Conservation illimitée ; journal des IP dans une table séparée (29e entité).
- **Justification :** Minimisation sans nouvelle entité.
- **Conséquences :** Compte de base « purge » ; exception contrôlée à l'ajout seul.
- **Documents :** SEC §15, DB §8, API §2, §12 · **Tâches :** T127, T128
- **Statut :** Validée par le Lead projet, sans modification · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Recommandation rédigée par :** assistant IA (26/12/2026)

### DEC-041 — Visibilité du dépôt

- **Contexte :** Sur GitHub, la protection de `main` (DEC-036) n'est disponible avec l'offre gratuite que sur un dépôt public (documentation GitHub, à revérifier en T011).
- **Choix :** Dépôt unique **public**. Complète DEC-036.
- **Alternatives :** Dépôt privé avec offre payante ; décider plus tard.
- **Conséquences :** Conception, sécurité et code visibles de tous, y compris des participants ; ce qui a été publié peut être copié. Aucun secret, flag, solution ni source de challenge dans ce dépôt. Reste à décider : l'emplacement des sources de challenges (OI-49). Les archives ont été sorties du dossier du projet (26/12/2026) et ne sont pas publiées.
- **Documents :** DEVSECOPS §5.1 ; TASK T011
- **Statut :** Validée par le Lead projet · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Options rédigées par :** assistant IA

### DEC-042 — Versions de référence

- **Contexte :** Aucune version de Python ni de Node n'était fixée.
- **Choix :** Python 3.14, Django 5.2 LTS, Node 26.
- **Alternatives :** Python 3.13 et Node 24 ; décider plus tard.
- **Conséquences :** Postes et CI alignés sur ces versions ; la compatibilité de Next.js et des autres dépendances se vérifie en T013 et T014.
- **Documents :** DEVSECOPS §7 ; TASK T013, T014
- **Statut :** Validée par le Lead projet · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Options rédigées par :** assistant IA

### DEC-043 — Part du Développeur dans la clôture de la phase 0

- **Contexte :** T001 et T004 dépendaient du Développeur alors que sa revue n'est pas un préalable.
- **Choix :** La lecture T001 du Développeur, T003 et T004 peuvent être différées par une décision écrite du Lead, avec échéance avant T023.
- **Alternatives :** Participation du Développeur obligatoire.
- **Conséquences :** Un report ne vaut pas réalisation : la tâche n'est pas « Terminée ».
- **Documents :** TASK T001, T003, T004 ; ROADMAP §4
- **Statut :** Validée par le Lead projet · **Décideur :** Lead projet · **Date de validation :** 26/12/2026 · **Options rédigées par :** assistant IA

### DEC-044 — La phase 0 ne dépend pas du Développeur

- **Contexte :** DEC-043 permettait de différer par écrit la part du Développeur, avec échéance avant T023.
- **Choix :** La lecture T001 du Développeur, T003 et T004 ne sont plus des conditions de clôture de la phase 0, ni de T023. Remplace DEC-043.
- **Conséquences :** T003 et T004 restent au backlog avec leur statut réel ; aucune n'est réputée faite. Le modèle de données et l'API n'auront pas de relecture par un second développeur avant la clôture.
- **Documents :** TASK T001, T003, T004 ; ROADMAP §4
- **Statut :** Validée par le Lead projet · **Décideur :** Lead projet · **Date de validation :** 26/12/2026

### DEC-045 — Sources des challenges

- **Contexte :** Le dépôt principal est public (DEC-041) et les sources de challenges contiennent flags et solutions.
- **Choix :** Un second dépôt, **privé**, réservé aux challenges, créé quand le premier challenge sera écrit. Complète DEC-036 (« dépôt unique »).
- **Conséquences :** Aucun flag, solution ni source de challenge dans le dépôt public.
- **Documents :** DEVSECOPS §5.1 ; TASK T011, T057, T098
- **Statut :** Validée par le Lead projet · **Décideur :** Lead projet · **Date de validation :** 26/12/2026

### DEC-046 — Publication et protection de `main`

- **Contexte :** Un auteur ne peut pas approuver sa propre Pull Request.
- **Choix :** `main` exige une Pull Request, sans approbation obligatoire pour l'instant ; la relecture par l'autre développeur reste une règle d'équipe. Les communications externes et le journal de clôture ne sont pas versionnés. Les commits utilisent l'adresse masquée de GitHub.
- **Documents :** DEVSECOPS §5.3 ; TASK T011, T012
- **Statut :** Validée par le Lead projet · **Décideur :** Lead projet · **Date de validation :** 26/12/2026

---

## 6ter. Conception de détail validée — complément à DEC-030 et DEC-037

**Le 26/12/2026, le Lead projet a accepté sans modification la totalité du §C.4** du rapport de validation DECISIONS_027_040 (archivé, état v3.3) : neuf choix de conception de détail rédigés par l'assistant IA pour appliquer DEC-030 et DEC-037. C'est une décision du Lead, et non une décision collective. Elle ne crée pas de nouvelle DEC et ne modifie pas le texte des DEC-030 et DEC-037.

| Réf. | Choix validé | Complète | Raison | Documents |
|---|---|---|---|---|
| C4-1 | Barrages successifs chaînés par `playoff_of` | DEC-037 | l'index unique n'autorisait qu'un barrage non annulé par match | DB §4.5 |
| C4-2 | Champ `Match.tiebreak_decisions` (ajout seul) | DEC-037 | le journal d'audit est purgé à 12 mois (DEC-040) ; la décision finale ne doit jamais être supprimée | DB §4.5 |
| C4-3 | `win_reason = organizer_decision`, route `tiebreak-decision`, permission P-MATCH-TIEBREAK | DEC-037 | rendre la décision exceptionnelle distincte et contrôlée | DB §4.5, API §9, PERMISSIONS §3 |
| C4-4 | P-MATCH-TIEBREAK ouverte à l'organisateur et au super administrateur, pas à l'arbitre | DEC-037 | le Lead désigne l'organisateur ; le super administrateur a déjà tous les droits | PERMISSIONS §3 |
| C4-5 | Génération d'un tableau refusée tant que le plafond n'est pas configuré | DEC-037 | éviter une valeur improvisée | DB §4.5, API §9 |
| C4-6 | Barrage annulé remplacé et non compté | DEC-037 | éviter un match sans issue | DB §4.5 |
| C4-7 | Cadre de la procédure : annoncée avant le début, identique pour tous, fondée sur des éléments vérifiables | DEC-037 | équité | SF §11.3 |
| C4-8 | Procédure d'urgence SA par commande sur le serveur, hors API | DEC-030 | seule issue si aucun SA ne peut se connecter | SECURITY §7.6, API §12 |
| C4-9 | Tableau de récupération SA : mot de passe, code de secours, réinitialisation par un autre SA | DEC-030 | formaliser la procédure contrôlée | SECURITY §7.6 |

**Restent ouverts, à décider par le Lead :** (1) le nombre maximal de barrages successifs ; (2) les critères précis du départage exceptionnel ; (3) la procédure applicable lorsque les challenges de réserve sont épuisés avant le plafond. La validation de C4-7 porte sur le cadre, pas sur les critères.

## 7. Suivi du document

| Action | Responsable | Date | Statut |
|---|---|---|---|
| Décisions DEC-014 à DEC-026 | Lead projet | 26/12/2026 | Validées |
| Décisions DEC-027 à DEC-040 | Lead projet | 26/12/2026 | Validées (030 et 037 avec modification) |
| Conception de détail de DEC-030 et DEC-037 (§6ter) | Lead projet | 26/12/2026 | Validée sans modification |
| Décisions DEC-041 à DEC-043 | Lead projet | 26/12/2026 | Validées |
| Lecture de DEC-001 à DEC-043 (T002) : aucune objection | Lead projet | 26/12/2026 | Confirmée ; T002 « Terminée » après T001 |
| Décision DEC-044 | Lead projet | 26/12/2026 | Validée |
| **Clôture de la phase 0** (T003 et T004 non requises) | Lead projet | 26/12/2026 | **Déclarée** |
| Décisions DEC-045 et DEC-046 | Lead projet | 26/12/2026 | Validées |
| Critères du départage exceptionnel | Lead projet | — | **À fixer** |
| Réserve de challenges épuisée avant le plafond | Lead projet | — | **À décider** |
| Nombre maximal de barrages (DEC-037) | Lead projet | — | **À confirmer** |
| Preuve de concept des flags (DEC-027, T126) | Lead | — | Non réalisée |
| Prototype d'isolation (DEC-035, T054) | Lead | — | Non réalisé |
| Mesure des objectifs initiaux (DEC-039, T105, T109) | Lead | — | Non réalisée |
| Vérification juridique (DEC-040, T128) | Lead | — | Non réalisée |
| Revue technique | Développeur | — | Non faite, non bloquante |
| Compte rendu | Professeur | — | À transmettre |

---

**Fin du document — DECISION_LOG.md**

*Ce registre constitue la référence de suivi des décisions du projet SENHAT CTF Championship.*
