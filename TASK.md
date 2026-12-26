# TASKS — SENHAT CTF Championship (fichier TASK.md)

**Version :** 3.6 · **Date :** 26 décembre 2026 · **Équipe :** un Lead et un développeur

## 1. Règles

- Ce fichier est la **seule** référence des tâches (DEC-026). PROJECT_ROADMAP.md en est la vue macro.
- T001 à T112 sont conservées ; T113 à T122 et T126 à T128 couvrent des sujets obligatoires ; T123 à T125 sont facultatives (DEC-020).
- Chaque tâche a **un** responsable ; l'autre développeur relit. « Dépend de » liste les tâches à terminer avant.
- L'identifiant ne donne pas l'ordre : l'ordre vient des dépendances. Exemple : T047 attend T061 ; T113 suit T023.
- Les estimations sont indicatives (§2) ; aucune date n'est fixée.
- Les tâches sensibles ont une fiche détaillée au §5bis.
- DEC-027 à DEC-040 sont validées (26/12/2026). Une décision validée **ne change pas le statut** d'une tâche : aucune n'est réalisée du fait de cette validation.

**Statuts :** *À faire* ; *En cours* ; *Livrable produit* (document préparé avec assistance IA, à confirmer par le responsable) ; *Terminée* (critère vérifié par le responsable).

**Une tâche de code est terminée** quand : critère vérifié, tests verts, revue faite, sécurité examinée, fusionnée dans Git, documentation à jour.

## 2. Tableau de bord

| Indicateur | Valeur |
|---|---:|
| Tâches | 128 (112 d'origine, 13 ajoutées, 3 facultatives) |
| Terminées | 8 |
| Livrable produit, à confirmer | 1 |
| En cours | 1 |
| À faire | 118 |
| Responsable Lead | 67 |
| Responsable Développeur | 61 |

### Estimations indicatives

Jours idéaux d'une personne, revue comprise hors aléas. **Ni engagement ni date.** À recalibrer après la phase 1. Nature : C conception, D développement, T tests, S sécurité.

| Responsable | Conception | Développement | Tests | Sécurité | Total (hors facultatif) | Facultatif |
|---|---:|---:|---:|---:|---:|---:|
| Lead | 9.5 | 64.5 | 35.5 | 53 | 162.5 | 0 |
| Développeur | 2 | 120 | 9 | 11 | 142 | 4.5 |

Total : 304.5 jours idéaux. La plus longue chaîne de dépendances pèse 61.5 jours. **Lecture :** à deux, à temps plein et avec environ 60 % de temps productif, la charge représente de l'ordre de 12 à 14 mois ; à temps partiel, bien davantage. Le Lead porte aussi le pilotage et les revues : réévaluer la répartition à chaque jalon (déplacer d'abord des tâches d'interface T083-T084 ou de CI vers le Développeur si le Lead sature).

## 3. Phases

| Phase | Domaine | Résultat | Tâches |
|---|---|---|---:|
| 0 | Cadrage et préparation | projet prêt à démarrer | 10 |
| 1 | Préparation technique | fondations locales et CI initiale | 15 |
| 2 | Authentification et utilisateurs | comptes et permissions | 12 |
| 3 | Compétitions et équipes | inscriptions fiables | 11 |
| 4 | Challenges et flags | challenges administrables | 12 |
| 5 | Exécution Docker | instances isolées | 14 |
| 6 | Scores et classements | scores exacts et en direct | 9 |
| 7 | Tournoi et arbitrage | tournoi jouable jusqu'au champion | 11 |
| 8 | Interface utilisateur | parcours complets | 11 |
| 9 | Sécurité et DevSecOps | contrôles transversaux | 11 |
| 10 | Validation et production | livraison | 12 |

La sécurité est répartie dans les phases : T019, T020, T023 à T031, T048, T053, T060, T063, T113, T114. La phase 9 regroupe les contrôles transversaux, et **T092, T093 et T097 se font dès la phase 1**, avec T095 et T096 dès que le code existe.

## 4. Backlog

### Phase 0 — Cadrage et préparation

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T001 | Relire et comprendre l'architecture | Lead | — | Le Lead sait expliquer les deux serveurs et les flux de ARCHITECTURE.md (DEC-044) | Terminée | 1 | C |
| T002 | Examiner les décisions d'architecture | Lead | T001 | Toutes les DEC lues ; objections consignées au registre | Terminée | 1 | C |
| T003 | Faire examiner le modèle de données par le Développeur | Développeur | T001 | Remarques du Développeur écrites et traitées ; non requise pour clore la phase 0 (DEC-044 ; DEC-014 reste applicable) | À faire | 1 | C |
| T004 | Examiner les spécifications API | Développeur | T001 | Routes manquantes ou ambiguës signalées par écrit ; non requise pour clore la phase 0 (DEC-044) | Livrable produit | 1 | C |
| T005 | Examiner l'architecture de sécurité | Lead | T001 | Exigences de SECURITY_ARCHITECTURE.md relues et confirmées par le responsable (choix de détail validés : DEC-027, 030, 035, 039, 040) | Terminée | 1 | S |
| T006 | Identifier les incohérences documentaires et techniques | Lead | T001 | OPEN_ISSUES.md à jour, aucune contradiction connue non listée | Terminée | 1 | C |
| T007 | Définir les responsabilités détaillées | Lead | — | Chaque tâche a un responsable unique | Terminée | 0.5 | C |
| T008 | Définir les règles de collaboration et de revue | Lead | T007 | DEVSECOPS_PLAN.md §5 accepté par le Lead | Terminée | 0.5 | C |
| T009 | Définir les conventions Git et de nommage | Lead | T008 | Convention unique écrite (DEVSECOPS_PLAN.md §5) | Terminée | 0.5 | C |
| T010 | Préparer le backlog et son suivi | Lead | T006, T007 | Backlog avec dépendances et critères ; aucun cycle | Terminée | 1 | C |

### Phase 1 — Préparation technique

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T011 | Préparer le dépôt Git | Lead | T009 | Dépôt unique public créé (DEC-041), documentation versionnée, `main` protégée (DEC-036) ; aucun secret, flag, solution ni source de challenge | En cours | 0.5 | D |
| T012 | Configurer la stratégie de branches | Lead | T009, T011, T093 | Push direct refusé ; fusion soumise à revue et CI ; branches courtes, pas de `develop`, Conventional Commits ; fusion urgente sans relecture seulement avec motif écrit (DEC-036) | À faire | 0.5 | D |
| T013 | Initialiser le projet Django | Développeur | T011 | Python 3.14 et Django 5.2 LTS (DEC-042) ; le serveur démarre ; aucune migration exécutée avant T023 | À faire | 1 | D |
| T014 | Initialiser le projet Next.js | Lead | T011 | Node 26 (DEC-042) ; la page d'accueil démarre en local | À faire | 1 | D |
| T015 | Configurer TypeScript et les conventions frontend | Lead | T014, T020 | Mode strict ; lint et format frontend passent, en hook | À faire | 0.5 | D |
| T016 | Configurer PostgreSQL de développement | Développeur | T013 | Django s'y connecte ; extension btree_gist disponible | À faire | 0.5 | D |
| T017 | Configurer Redis de développement | Développeur | T013 | Connexion authentifiée depuis Django | À faire | 0.5 | D |
| T018 | Préparer Docker Compose de développement | Lead | T013, T014, T016, T017, T019 | Une commande lance tous les services ; démarrage refusé si un secret manque ; aucun `migrate` automatique avant T023 | À faire | 2 | D |
| T019 | Configurer variables d'environnement et secrets locaux | Lead | T011 | .env ignoré ; .env.example sans valeur ; liste des secrets obligatoires écrite | À faire | 1 | S |
| T020 | Mettre en place les premières vérifications du dépôt | Lead | T011, T019 | Détection de secrets active en hook (le lint s'ajoute avec T015 et T021) | À faire | 1 | S |
| T021 | Définir les conventions de tests | Développeur | T013, T014, T020 | Un test exemple sans base de données passe côté backend et frontend ; lint backend en hook ; aucune migration avant T023 | À faire | 1 | T |
| T022 | Documenter installation et lancement local | Développeur | T018, T019 | Installation réussie sur une machine vierge par l'autre développeur | À faire | 1 | D |
| T114 | Configurer Nginx, TLS et limite de débit | Lead | T018 | HTTPS local ; en-têtes de sécurité (la préproduction est vérifiée en T107) | À faire | 2 | S |
| T115 | Mettre en place Celery et Channels | Développeur | T017, T013 | Une tâche et un WebSocket de test fonctionnent ; JSON seul | À faire | 2 | D |
| T121 | Établir le contrat OpenAPI | Développeur | T013 | Contrat généré et versionné en CI | À faire | 1.5 | D |

### Phase 2 — Authentification et utilisateurs

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T023 | Créer le modèle utilisateur | Développeur | T013, T016 | User personnalisé (DATABASE_SCHEMA §4.2) avant toute migration ; unicité e-mail sans casse testée | À faire | 2 | D |
| T024 | Implémenter l'inscription et la connexion | Développeur | T017, T023, T121 | CA-001 ; e-mail vérifié avant inscription et mot de passe ≥ 12 ; 5 essais de connexion par minute appliqués côté serveur ; réponses neutres (DEC-030) | À faire | 3 | D |
| T025 | Implémenter la gestion des sessions | Développeur | T024, T115 | Cookies et CSRF conformes à SECURITY §7.3 ; 12 h/24 h et 30 min/8 h ; révocation par `session_version` testée et auditée (DEC-030) | À faire | 2 | S |
| T026 | Implémenter les rôles et permissions | Développeur | T023 | Matrice implémentée en refus par défaut, dont portée de l'organisateur et conflits d'intérêts (DEC-028) | À faire | 3 | S |
| T027 | Mettre en place la protection des comptes | Développeur | T024, T025, T113 | Limitation serveur (5 par minute puis progressive), sans dépendre du frontend, et journalisation des échecs testées (DEC-030) | À faire | 2 | S |
| T028 | Implémenter la gestion des profils | Développeur | T024 | Champs role et is_active non modifiables par le titulaire | À faire | 1 | D |
| T029 | Mettre en place la double authentification des comptes privilégiés | Lead | T025, T026, T113 | CA-015, CA-028 ; secret chiffré ; codes de secours à usage unique ; ressaisie 2FA après 10 min ; récupération SA et commande d'urgence documentées, testées et auditées (DEC-030, SECURITY §7.6) | À faire | 3 | S |
| T030 | Protéger les routes frontend et les endpoints | Développeur | T026, T029 | Aucune route sans permission déclarée (test automatique) | À faire | 2 | S |
| T031 | Tester permissions et authentification | Lead | T027, T029, T030 | Tests paramétrés par la matrice, dont IDOR ; récupération et révocation SA auditées ; limite de connexion vérifiée sans frontend | À faire | 3 | T |
| T113 | Mettre en place le journal d'audit commun | Développeur | T023 | DB-T07 pour AuditLog ; aucune dépendance vers les autres apps | À faire | 2 | S |
| T118 | Envoi d'e-mails, vérification et réinitialisation | Lead | T023, T115 | Liens à usage unique ; SMTP hors dépôt | À faire | 2 | D |
| T122 | Administration : utilisateurs, rôles, audit, hôtes | Développeur | T026, T113, T042 | Routes §12 de l'API testées ; refus de laisser moins de deux SA actifs ; réinitialisations et révocations auditées (DEC-030) | À faire | 3 | D |

### Phase 3 — Compétitions et équipes

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T032 | Créer les modèles de compétition | Développeur | T023, T026 | Contraintes DATABASE_SCHEMA §4.4 testées | À faire | 2 | D |
| T033 | Implémenter la gestion des compétitions | Développeur | T032, T030, T113 | Cycle de vie ; transitions interdites refusées ; CA-003 | À faire | 3 | D |
| T034 | Implémenter formats et paramètres de compétition | Développeur | T032 | Jeopardy et tournoi ; bornes validées (les catégories de challenges sont en T043) | À faire | 1.5 | D |
| T035 | Créer les modèles d'équipe | Développeur | T023 | Contraintes Team, Membership, Invitation testées | À faire | 2 | D |
| T036 | Implémenter équipes, invitations et capitanat | Développeur | T035, T030, T118 | Invitation à usage unique, 7 jours ; transfert de capitaine ; liste des invitations reçues | À faire | 4 | D |
| T037 | Implémenter les inscriptions | Développeur | T032, T035 | DB-T04 ; fenêtre et droits respectés ; liste de mes inscriptions (API §5) | À faire | 3 | D |
| T038 | Implémenter le joueur solo | Développeur | T037 | CA-004 ; équipe personnelle unique | À faire | 1 | D |
| T039 | Gérer la confirmation et le gel de composition | Développeur | T037 | CA-005, CA-018, DB-T05 y compris en concurrence | À faire | 3 | D |
| T040 | Implémenter le remplacement exceptionnel avec audit | Lead | T039, T113 | CA-006 ; historique conservé | À faire | 2 | D |
| T041 | Tester inscriptions et appartenances | Lead | T036, T038, T039, T040 | Scénarios solo, équipe, doublon, retrait, remplacement | À faire | 3 | T |
| T123 | (Facultatif) Check-in | Développeur | T039 | Absence signalée à l'organisateur, qui prononce ou non le forfait ; aucun forfait automatique ni check-in par match (DEC-034) | À faire | 1.5 | D |

### Phase 4 — Challenges et flags

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T042 | Créer les modèles de challenges | Développeur | T032 | Challenge, Flag, ChallengeFile conformes au §4.6 | À faire | 2 | D |
| T043 | Implémenter les catégories de challenges | Développeur | T042 | Huit catégories, filtre en API | À faire | 0.5 | D |
| T044 | Implémenter création et modification des challenges | Développeur | T042, T030, T057 | Droits auteur et organisateur ; image et profil choisis dans la configuration ; liste des compétitions ouvertes à l'écriture (API §3) | À faire | 3 | D |
| T045 | Gérer descriptions et fichiers | Développeur | T044 | Contrôles SECURITY §13 ; lien signé ; suppression d'un fichier avant publication | À faire | 3 | D |
| T046 | Implémenter les flags statiques | Développeur | T042 | CA-007 ; empreinte HMAC versionnée ; aucun clair | À faire | 2 | D |
| T047 | Concevoir et implémenter les flags dynamiques | Lead | T046, T061, T126 | CA-008 ; génération et scellement selon SECURITY §11 (DEC-027) ; T126 réussie, sinon nouvelle décision du Lead ; alerte sur flag d'autrui préparée | À faire | 3 | S |
| T048 | Protéger stockage et vérification des flags | Lead | T046 | Comparaison en temps constant ; rien dans les journaux (test) | À faire | 2 | S |
| T049 | Associer les challenges à leur compétition | Développeur | T042 | Unicité du titre et du slug ; DB-T08 | À faire | 1 | D |
| T050 | Implémenter relecture, publication, disponibilité | Développeur | T044 | Seuls OR et SA publient (DEC-029) ; challenge non publié invisible ; renvoi en brouillon avec motif | À faire | 2 | D |
| T051 | Gérer les points des challenges | Développeur | T044 | Points > 0, gelés après résolution (trigger vérifié avec T065) | À faire | 1 | D |
| T052 | Tester création et publication des challenges | Lead | T045, T048, T049, T050, T051 | Droits, états et fichiers couverts (la validation des flags est testée en T071) | À faire | 3 | T |
| T125 | (Facultatif) Duplication de challenges | Développeur | T044 | Copie sans flag ni résolution | À faire | 1 | D |

### Phase 5 — Exécution Docker

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T053 | Spécifier et prototyper le protocole agent | Lead | T005 | Prototype mTLS et signature conforme à AGENT_PROTOCOL.md ; écarts reportés | À faire | 5 | S |
| T054 | Préparer le serveur de challenges séparé | Lead | T053 | Hôte durci ; prototype gVisor et réseau par instance mesuré ; résultat écrit qui valide ou non l'isolation de DEC-035 | À faire | 4 | S |
| T055 | Implémenter la file des commandes d'instances | Développeur | T042, T039, T053, T126 | Instance et AgentCommand atomiques ; double clic refusé ; quota de 3 instances par inscription (DEC-035) ; signer : flag scellé et commande signée (DEC-027) | À faire | 3 | D |
| T056 | Développer l'agent d'exécution | Lead | T053, T055, T119 | Tous les cas de refus d'AGENT_PROTOCOL §5 et §10 testés ; journal anti-rejeu ; descellement du flag avec la clé de l'hôte (DEC-027) | À faire | 8 | D |
| T057 | Implémenter la liste blanche d'images en configuration | Développeur | T042 | Liste versionnée lisible par la plateforme ; image inconnue ou sans digest refusée (côté agent : T056) | À faire | 1 | D |
| T058 | Implémenter lancement et arrêt des conteneurs | Lead | T054, T056, T057 | Options SECURITY §10.1 appliquées et vérifiées ; gVisor pour pwn et reverse dynamique si le prototype T054 le valide ; challenge noyau ou root refusé sans micro-VM (DEC-035) | À faire | 4 | D |
| T059 | Configurer les limites de ressources | Lead | T058 | Fork bomb et saturation disque contenues | À faire | 2 | S |
| T060 | Mettre en place l'isolation réseau | Lead | T058 | Aucune route vers hôte, métadonnées, plateforme, autres instances | À faire | 4 | S |
| T061 | Implémenter le cycle de vie des instances | Développeur | T055, T056, T058 | Expiration 60 min, réconciliation, états du §5 | À faire | 5 | D |
| T062 | Journaliser et surveiller les instances | Lead | T061, T113 | command_id corrélé ; alertes ; aucun flag | À faire | 2 | D |
| T063 | Tester isolation et exécution | Lead | T059, T060, T061, T062, T120 | SECURITY §10.8 réussi ; CA-016 | À faire | 5 | T |
| T119 | Passerelle agent mTLS et gestion des certificats | Lead | T053, T114 | :8443 limité à l'hôte ; révocation effective | À faire | 3 | S |
| T120 | Passerelle d'accès aux instances | Lead | T054, T061 | Accès par access_id ; aucun port de conteneur exposé | À faire | 6 | D |
| T126 | Preuve de concept des flags dynamiques et de la signature | Lead | T053 | Les 7 critères de SECURITY §11.4 réussis, rapport écrit (condition de DEC-027) | À faire | 4 | S |

### Phase 6 — Scores et classements

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T064 | Implémenter la soumission des flags | Développeur | T017, T039, T046, T050 | Ordre des contrôles ; 429 sans écriture ; CA-009 ; alertes et consultation des soumissions (API §8) | À faire | 3 | D |
| T065 | Implémenter les résolutions (Solve) | Développeur | T064 | Clés composites et unicité ; CA-010 | À faire | 2 | D |
| T066 | Implémenter le registre des points | Développeur | T065, T113 | CHECK par motif ; DB-T07, DB-T09 | À faire | 3 | D |
| T067 | Empêcher les doubles attributions | Lead | T065, T066 | DB-T06 à deux transactions réelles ; CA-011 | À faire | 2 | T |
| T068 | Implémenter calcul, correction et invalidation | Développeur | T066 | CA-020 ; départage Jeopardy | À faire | 4 | D |
| T069 | Implémenter le classement | Lead | T068 | Reconstruction depuis PostgreSQL identique au cache ; visibilité publique ou participants respectée, 404 sinon (DEC-032) | À faire | 3 | D |
| T070 | Mettre à jour le classement en temps réel | Lead | T069, T115 | Moins d'une seconde en local ; droits des canaux testés ; `solve.created` réservé aux participants et au staff (DEC-032) | À faire | 3 | D |
| T071 | Tester calculs, concurrence et validation des flags | Lead | T047, T052, T067, T069, T070 | Flags statiques et dynamiques, concurrence, invalidation | À faire | 4 | T |
| T124 | (Facultatif) Indices | Développeur | T066, T044 | Une seule déduction par équipe et indice | À faire | 2 | D |

### Phase 7 — Tournoi et arbitrage

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T072 | Créer les modèles de tournoi et de phase | Développeur | T032, T037 | DB-T03 ; contraintes §4.5 | À faire | 2 | D |
| T073 | Générer les tableaux à élimination directe | Lead | T072, T039 | Tableaux 8 à 128 ; refus sous 8 équipes | À faire | 4 | D |
| T074 | Gérer byes et têtes de série | Développeur | T073 | CA-012 | À faire | 1.5 | D |
| T075 | Associer les matchs aux équipes | Développeur | T073 | Équipes de la bonne compétition ; avancement automatique | À faire | 2 | D |
| T076 | Associer les lots de challenges aux phases | Développeur | T072, T049 | CA-013 ; lot distinct pour chaque barrage (DB-T10) ; challenges de réserve disponibles (DEC-037) | À faire | 2 | D |
| T077 | Gérer déroulement, résultats, départage, barrage | Développeur | T065, T075, T076, T078, T113 | États du match ; CA-019, CA-025, CA-026 ; DB-T14, DB-T15 ; validation bloquée par litige ; plafond de barrages lu en configuration métier, **valeur à confirmer par le Lead avant la fin de la tâche** ; aucun tirage au sort (DEC-031, DEC-037) | À faire | 6 | D |
| T078 | Implémenter les litiges | Développeur | T075 | Dépôt par le capitaine dans le délai de DEC-031 ; droits de lecture | À faire | 2 | D |
| T079 | Implémenter les décisions d'arbitrage | Lead | T078, T113 | CA-014 ; historique non modifiable ; DEC-023 | À faire | 2 | D |
| T080 | Tester tournoi et arbitrage | Lead | T074, T077, T079, T117 | Tableau de 32 joué jusqu'au champion, avec barrages successifs jusqu'au plafond et décision exceptionnelle | À faire | 4 | T |
| T116 | Générer et vérifier les certificats | Développeur | T077, T068, T113 | CA-017 ; types participation, classement, champion (DEC-033) ; PDF depuis données figées ; vérification publique minimale ; révocation | À faire | 3 | D |
| T117 | Sanctions, forfait, disqualification, champion | Développeur | T066, T077 | CA-021 ; portée des sanctions de l'arbitre (DEC-031) ; publication par OR après finale validée, y compris issue d'une décision exceptionnelle ; consultation des sanctions par l'équipe | À faire | 4 | D |

### Phase 8 — Interface utilisateur

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T081 | Définir la structure de l'interface | Lead | T014, T121 | Arborescence des écrans par rôle validée par le Lead ; interface en français, périmètre DEC-038 | À faire | 2 | C |
| T082 | Créer les composants communs | Lead | T081, T015 | Composants accessibles au clavier | À faire | 3 | D |
| T083 | Créer les pages d'authentification | Lead | T082, T024, T029 | Inscription, connexion, 2FA, réinitialisation | À faire | 3 | D |
| T084 | Créer le tableau de bord participant | Lead | T083, T037 | Équipes, inscriptions, matchs | À faire | 4 | D |
| T085 | Créer la gestion des compétitions | Développeur | T082, T033 | Parcours organisateur complet | À faire | 4 | D |
| T086 | Créer la gestion des équipes | Développeur | T082, T036, T039 | Invitation, confirmation, composition figée visible | À faire | 3 | D |
| T087 | Créer les écrans de challenges | Développeur | T082, T044, T061, T064 | Résolution et instance de bout en bout | À faire | 5 | D |
| T088 | Créer le classement | Développeur | T082, T070 | Mise à jour en direct et après reconnexion | À faire | 2 | D |
| T089 | Créer les écrans de tournoi et matchs | Développeur | T082, T077 | Tableau, lot, score, temps restant | À faire | 4 | D |
| T090 | Créer les écrans d'administration et d'arbitrage | Développeur | T082, T079, T117, T122 | Aucune action hors matrice | À faire | 5 | D |
| T091 | Vérifier accessibilité et responsivité | Lead | T083, T084, T085, T086, T087, T088, T089, T090, T116 | Parcours utilisables sur mobile et au clavier | À faire | 2 | T |

### Phase 9 — Sécurité et DevSecOps

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T092 | Définir les contrôles de sécurité du cycle | Lead | T009 | Contrôles bloquants listés (DEVSECOPS §6) | À faire | 1 | S |
| T093 | Mettre en place le pipeline CI | Lead | T011, T092 | Pipeline exécuté sur chaque PR et bloquant ; lint, tests et build ajoutés par T094 | À faire | 2 | D |
| T094 | Intégrer les tests automatisés dans la CI | Lead | T093, T021, T015 | Lint, format, tests et build exécutés sur chaque PR ; services PostgreSQL et Redis réels ; aucun `migrate` avant T023 | À faire | 1.5 | T |
| T095 | Intégrer l'analyse statique | Lead | T093 | Constat élevé bloque la PR | À faire | 1 | S |
| T096 | Analyser les dépendances | Lead | T093 | Versions verrouillées ; vulnérabilité critique bloque | À faire | 1 | S |
| T097 | Détecter les secrets | Lead | T093 | Historique complet analysé ; secret factice détecté | À faire | 0.5 | S |
| T098 | Analyser les images Docker | Lead | T093, T057 | Critère SECURITY §10.6 appliqué | À faire | 1 | S |
| T099 | Définir la gestion des vulnérabilités | Lead | T092 | Registre avec gravité, responsable, échéance | À faire | 0.5 | S |
| T100 | Mettre en place journaux, surveillance, alertes | Lead | T062, T113 | Alertes SECURITY §15 et AGENT §8 déclenchées en test | À faire | 3 | S |
| T101 | Vérifier et documenter les contrôles | Lead | T094, T095, T096, T097, T098, T099, T100 | Rapport avec preuve par exigence | À faire | 2 | S |
| T127 | Données personnelles : export, anonymisation, purge | Développeur | T113, T122 | CA-024 ; DB-T12 ; inventaire et durées de SECURITY §15.3 (DEC-040) ; les matchs et `tiebreak_decisions` ne sont pas purgés | À faire | 4 | D |

### Phase 10 — Validation et production

| ID | Tâche | Responsable | Dépend de | Critère d'acceptation | Statut | Est. (j) | Nature |
|---|---|---|---|---|---|---|---|
| T102 | Tests fonctionnels de bout en bout | Développeur | T080, T091, T116 | CA-001 à CA-028 réussis (hors fonctions facultatives non réalisées) | À faire | 5 | T |
| T103 | Tests d'intégration frontend/backend | Développeur | T091, T121 | Conformité au contrat OpenAPI | À faire | 3 | T |
| T104 | Tests de permissions et de sécurité | Lead | T102, T101 | Matrice complète ; aucune vulnérabilité critique | À faire | 4 | S |
| T105 | Tests de charge et de performance | Lead | T107, T102 | Objectifs initiaux de SECURITY §16.1 (DEC-039) mesurés et écarts consignés ; ce ne sont pas des garanties | À faire | 3 | T |
| T106 | Vérifier l'isolation du serveur de challenges | Lead | T107, T063 | SECURITY §10.8 sur deux serveurs | À faire | 2 | S |
| T107 | Préparer les environnements de déploiement | Lead | T054, T018, T114 | Préproduction sur deux serveurs ; domaine des instances distinct de la plateforme (DEC-035) ; stockage hors site et archivage WAL (DEC-039) ; HTTPS et en-têtes de sécurité de T114 vérifiés en préproduction | À faire | 4 | D |
| T108 | Configurer le pipeline de déploiement | Lead | T093, T107 | Déploiement approuvé, traçable, migrations séparées | À faire | 3 | D |
| T109 | Sauvegardes et test de restauration | Lead | T107 | Restauration complète avec les clés, durée mesurée et comparée au RPO/RTO de DEC-039 | À faire | 2 | S |
| T110 | Définir le retour arrière | Lead | T108 | Rollback répété en préproduction | À faire | 1 | D |
| T111 | Recette finale et correction des anomalies | Lead | T103, T104, T105, T106, T109, T110, T127, T128 | Aucune anomalie bloquante ; décision de mise en production écrite | À faire | 5 | T |
| T112 | Documentation et livraison | Lead | T111 | Guides d'exploitation et utilisateur ; compte rendu au professeur | À faire | 4 | D |
| T128 | Vérification juridique et formalités données personnelles | Lead | T010 | Responsable de traitement désigné ; texte en vigueur vérifié ; formalité CDP accomplie ou écartée par écrit ; obligatoire avant ouverture à des participants réels (DEC-040) | À faire | 2 | C |

## 5. Ordonnancement

Vérifié par script : 128 identifiants uniques, toutes les dépendances existent, aucun cycle. Chaîne la plus longue en jours (61.5 j, 21 tâches) : T007 → T008 → T009 → T011 → T013 → T016 → T023 → T026 → T032 → T037 → T039 → T055 → T056 → T058 → T061 → T087 → T091 → T102 → T104 → T111 → T112.

**Points de vigilance :** T023 (avant toute migration) ; T053 puis T126 tôt (ils conditionnent la phase 5) ; T109 : premier essai de restauration dès que la préproduction existe ; T128 à lancer tôt (délais administratifs inconnus).

## 5bis. Fiches des tâches sensibles

Dépendances et critère d'acceptation : voir le backlog. Aucune n'est commencée.

### T011 — Préparer le dépôt Git
- **Objectif :** Disposer d'un historique fiable. **Périmètre :** dépôt unique, documentation actuelle et archives.
- **Livrables :** dépôt, `.gitignore`, protection de `main`. **Réussite :** push direct refusé.
- **Tests attendus :** essai de push direct. **Sécurité :** dépôt **public** (DEC-041) : aucun secret, flag, solution ni source de challenge ; analyse Gitleaks avant premier envoi ; aucun PDF source modifié. **Challenges :** dépôt privé distinct (DEC-045). **Dépend de :** T009.

### T023 — Créer le modèle utilisateur
- **Objectif :** Modèle User définitif avant toute migration. **Périmètre :** DB §4.2 entier.
- **Livrables :** modèle, migration, tests. **Réussite :** aucune migration antérieure ; unicités sans casse.
- **Tests attendus :** DB-T01 ; doublons de casse. **Sécurité :** Argon2 ; secret 2FA chiffré ; `session_version`. **Dépend de :** T013, T016.

### T025 — Implémenter la gestion des sessions
- **Objectif :** Sessions révocables. **Périmètre :** SECURITY §7.3, DEC-030.
- **Livrables :** configuration, révocation. **Réussite :** cookies et CSRF conformes.
- **Tests attendus :** révocation après changement de rôle, mot de passe, désactivation ; WebSocket fermé. **Sécurité :** renouvellement d'identifiant ; refus si fixation de session. **Dépend de :** T024, T115.

### T026 — Implémenter les rôles et permissions
- **Objectif :** Autorisation par défaut refusée. **Périmètre :** PERMISSIONS §2-4.
- **Livrables :** classes de permission, filtres de requête. **Réussite :** chaque route déclare une permission.
- **Tests attendus :** matrice paramétrée ; CA-022. **Sécurité :** les deux contextes MB/CP ; filtrage dans la requête. **Dépend de :** T023.

### T029 — Mettre en place la double authentification des comptes privilégiés
- **Objectif :** 2FA des comptes privilégiés. **Périmètre :** DEC-017, DEC-030, SECURITY §7.6 (DECISION_LOG §6ter, C4-8 et C4-9).
- **Livrables :** TOTP, codes de secours, procédures de récupération et d'urgence des comptes SA. **Réussite :** compte privilégié sans 2FA limité à l'activation.
- **Tests attendus :** rejeu TOTP, codes consommés, récupération par un autre SA, procédure d'urgence, traces d'audit. **Sécurité :** secret chiffré, clé hors base ; limites côté serveur. **Dépend de :** T025, T026, T113.

### T039 — Gérer la confirmation et le gel de composition
- **Objectif :** Composition figée fiable. **Périmètre :** DB §4.4, DEC-019.
- **Livrables :** service, contraintes SQL. **Réussite :** CA-005, CA-018, CA-023.
- **Tests attendus :** DB-T05 à deux transactions. **Sécurité :** verrou sur l'inscription ; audit. **Dépend de :** T037.

### T053 — Spécifier et prototyper le protocole agent
- **Objectif :** Valider le protocole avant de le construire. **Périmètre :** AGENT_PROTOCOL entier.
- **Livrables :** prototype jetable, écarts écrits. **Réussite :** mTLS et signature démontrés.
- **Tests attendus :** rejeu, altération, expiration. **Sécurité :** CA privée hors des serveurs. **Dépend de :** T005.

### T126 — Preuve de concept des flags dynamiques et de la signature
- **Objectif :** Prouver la faisabilité de DEC-027. **Périmètre :** SECURITY §11.
- **Livrables :** prototype signer et descellement, rapport. **Réussite :** 7 critères de §11.4.
- **Tests attendus :** les mêmes. **Sécurité :** résultat écrit ; en cas d'échec, un repli (option C ou B) exige une nouvelle décision du Lead. **Dépend de :** T053.

### T056 — Développer l'agent d'exécution
- **Objectif :** Agent minimal et méfiant. **Périmètre :** AGENT §4-7.
- **Livrables :** agent, configuration, journal. **Réussite :** tout cas interdit refusé.
- **Tests attendus :** AGENT §10. **Sécurité :** l'agent vaut root : dépendances minimales, relecture obligatoire. **Dépend de :** T053, T055, T119.

### T058 — Implémenter lancement et arrêt des conteneurs
- **Objectif :** Conteneurs durcis. **Périmètre :** SECURITY §10.1-10.3.
- **Livrables :** profils, lancement, arrêt. **Réussite :** inspection conforme à chaque option.
- **Tests attendus :** test qui échoue si une option manque. **Sécurité :** aucune option venant de la plateforme. **Dépend de :** T054, T056, T057.

### T060 — Mettre en place l'isolation réseau
- **Objectif :** Aucun rebond depuis une instance. **Périmètre :** SECURITY §10.4.
- **Livrables :** réseaux, règles de pare-feu. **Réussite :** aucune destination interdite joignable.
- **Tests attendus :** balayage depuis un conteneur d'essai sur deux serveurs. **Sécurité :** métadonnées, hôte, plateforme, voisins. **Dépend de :** T058.

### T120 — Passerelle d'accès aux instances
- **Objectif :** Accès réservé à l'équipe. **Périmètre :** SECURITY §10.5.
- **Livrables :** passerelle, table de routage, certificat. **Réussite :** seul `access_id` valide connecte.
- **Tests attendus :** identifiant faux, expiré, voisin. **Sécurité :** domaine distinct ; limites de connexions. **Dépend de :** T054, T061.

### T064 — Implémenter la soumission des flags
- **Objectif :** Soumission sûre. **Périmètre :** API §8, DB §6.
- **Livrables :** endpoint, limite de débit. **Réussite :** CA-007 à CA-011.
- **Tests attendus :** 429 sans écriture ; Redis coupé → 503. **Sécurité :** valeur jamais journalisée. **Dépend de :** T017, T039, T046, T050.

### T067 — Empêcher les doubles attributions
- **Objectif :** Des points une seule fois. **Périmètre :** DEC-013.
- **Livrables :** contraintes, test de concurrence. **Réussite :** CA-011.
- **Tests attendus :** DB-T06. **Sécurité :** contraintes en base, pas seulement en code. **Dépend de :** T065, T066.

### T077 — Gérer déroulement, résultats, départage, barrage
- **Objectif :** Tournoi sans blocage. **Périmètre :** SF §11, DB §4.5, DEC-031, DEC-037.
- **Livrables :** service d'états, barrages chaînés, plafond configurable, décision exceptionnelle. **Réussite :** CA-013, CA-019, CA-025, CA-026.
- **Tests attendus :** égalités successives jusqu'au plafond, historique conservé, double absence, litige ouvert.
- **Conception validée par le Lead :** DECISION_LOG §6ter (C4-1 à C4-7).
- **À confirmer par le Lead :** plafond de barrages, critères de la procédure exceptionnelle, réserve de challenges épuisée. **Sécurité :** transitions sous verrou, auditées. **Dépend de :** T065, T075, T076, T078, T113.

### T113 — Mettre en place le journal d'audit commun
- **Objectif :** Traces fiables. **Périmètre :** DB §4.1.
- **Livrables :** app `audit`, trigger, droits. **Réussite :** ajout seul.
- **Tests attendus :** DB-T07 ; aucun secret dans `changes`. **Sécurité :** compte applicatif sans UPDATE ni DELETE. **Dépend de :** T023.

### T119 — Passerelle agent mTLS et gestion des certificats
- **Objectif :** Entrée agent isolée. **Périmètre :** AGENT §2, §8.
- **Livrables :** écoute :8443, CA, révocation. **Réussite :** certificat révoqué refusé.
- **Tests attendus :** accès depuis Internet et conteneur refusé. **Sécurité :** socket locale ; droits par colonne (DB-T11). **Dépend de :** T053, T114.

### T109 — Sauvegardes et test de restauration
- **Objectif :** Restaurer réellement. **Périmètre :** SECURITY §16.
- **Livrables :** scripts, procédure, rapport de durée. **Réussite :** RPO et RTO mesurés contre les objectifs.
- **Tests attendus :** restauration complète sur machine vierge (objectifs initiaux DEC-039). **Sécurité :** chiffrement ; clés à part. **Dépend de :** T107.

### T127 — Données personnelles : export, anonymisation, purge
- **Objectif :** Droits des participants. **Périmètre :** SECURITY §15.
- **Livrables :** export, anonymisation, purge. **Réussite :** CA-024.
- **Tests attendus :** DB-T12. **Sécurité :** export sans secret ; audit ; compte de purge dédié. **Dépend de :** T113, T122.

## 6. Priorités immédiates

1. Phase 0 close le 26/12/2026. Le Lead fixe le plafond de barrages de DEC-037 (nécessaire avant T077).
2. T011, T019, T020, puis T092, T093, T012, T097.
3. T013 et T014 ; T023 avant tout `migrate`, puis T113.

## 7. Historique

| Version | Date | Description |
|---|---|---|
| 1.1 | 26/12/2026 | Backlog initial (archivé) |
| 2.0 | 26/12/2026 | Responsable unique, dépendances, critères, T113 à T125 |
| 3.0 | 26/12/2026 | Estimations, fiches, dépendances corrigées, T126 à T128 |
| 3.1 | 26/12/2026 | Critères alignés sur DEC-027 à DEC-040 validées ; T029 dépend aussi de T113 ; statuts et estimations inchangés |
| 3.2 | 26/12/2026 | Renvois à la conception de détail validée (§6ter) ; statuts et estimations inchangés |
| 3.3 | 26/12/2026 | Écarts E1 à E8 corrigés (critères et dépendances) ; DEC-041 à DEC-043 ; statuts et estimations inchangés |
| 3.4 | 26/12/2026 | T007, T008, T009 « Terminées » : critères vérifiés et confirmés par le Lead |
| 3.5 | 26/12/2026 | DEC-044 : la clôture de la phase 0 ne dépend pas du Développeur |
| 3.6 | 26/12/2026 | T001, T002, T005, T006, T010 « Terminées » : confirmées par le Lead |
| — | 26/12/2026 | Phase 0 déclarée close par le Lead |
