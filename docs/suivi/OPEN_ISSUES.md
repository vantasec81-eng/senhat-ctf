# OPEN_ISSUES — Suivi des problèmes

**Projet :** SENHAT CTF Championship · **Version :** 3.3 · **Date :** 26 décembre 2026
Descriptions initiales de OI-01 à OI-36 : `../SENHAT_CTF_archives/etat-initial/project-review/OPEN_ISSUES.md`. OI-40 à OI-45 sont issus de l'audit de cette version.

## Statuts

| Statut | Signification |
|---|---|
| **Fermé** | Décision et documentation cohérentes |
| **Conçu** | Solution documentée ; sa preuve dépend du développement |
| **Partiel** | Une partie reste à définir, à décider par le Lead ou à exécuter |
| **Ouvert** | Décision ou solution essentielle absente |

## Synthèse

| Statut | Nombre | Identifiants |
|---|---:|---|
| Fermé | 31 | OI-01, OI-02, OI-03, OI-04, OI-08, OI-12, OI-13, OI-14, OI-16, OI-17, OI-18, OI-19, OI-20, OI-21, OI-22, OI-23, OI-26, OI-27, OI-28, OI-29, OI-30, OI-31, OI-33, OI-34, OI-35, OI-36, OI-40, OI-44, OI-46, OI-47, OI-48 |
| Conçu | 13 | OI-05, OI-06, OI-07, OI-09, OI-10, OI-11, OI-15, OI-24, OI-39, OI-41, OI-42, OI-45, OI-49 |
| Partiel | 5 | OI-25, OI-32, OI-37, OI-38, OI-43 |
| Ouvert | 0 | — |

Les « Partiel » ne sont **pas** résolus : ils attendent une action, une vérification ou une valeur à fixer. Les « Conçu » sont décidés et documentés mais **non prouvés** : la validation des DEC-027 à 040 ne ferme aucun point qui exige une preuve technique ou juridique.

## Détail

| ID | Gravité | Sujet | Cause ou risque | Solution et examen | Références | Tâches | Statut |
|---|---|---|---|---|---|---|---|
| OI-01 | Bloquant | Deux modèles de données | migrations à refaire | modèle unique de 28 entités ; répond à la cause | DEC-014, DB | T023, T032 | Fermé |
| OI-02 | Bloquant | Dossier d'architecture antérieur | deux références concurrentes | dossier déclaré remplacé | ARCHITECTURE §1 | — | Fermé |
| OI-03 | Bloquant | Quatre découpages de planning | aucune référence | TASK.md seul | DEC-026 | T010 | Fermé |
| OI-04 | Bloquant | Composition globale ou par compétition | DEC-004 violée | composition figée | DEC-019, DB §4.4 | T039 | Fermé |
| OI-05 | Bloquant | Agent sur le Redis plateforme | rebond vers la plateforme | HTTPS mTLS, commandes signées ; preuve à venir | DEC-015, AGENT | T053, T119 | Conçu |
| OI-06 | Critique | Un joueur dans deux équipes | triche | contrainte d'exclusion, non exécutée | DB §4.4 | T039 | Conçu |
| OI-07 | Critique | Points en double | scores faux | index partiels, clés composites, triggers | DB §4.7 | T066, T067 | Conçu |
| OI-08 | Critique | Score de match et barrage | score faux, égalité sans issue | `match` sur les lignes, lot distinct ; déroulé complété (OI-43) | DEC-025, DB §4.6 | T076, T077 | Fermé |
| OI-09 | Critique | Évasion de conteneur, agent root | prise de l'hôte | durcissement, hôte jetable, gVisor (DEC-035) ; prototype et tests à faire | SEC §10, DEC-035 | T054, T058, T063 | Conçu |
| OI-10 | Critique | Accès réseau aux instances | accès croisé | réseau par instance, passerelle ; résiduel : secret porteur | SEC §10.4-10.5 | T120 | Conçu |
| OI-11 | Critique | Dérivation et transport des flags | fuite, collision | unicité et HMAC validés ; génération et transport fixés par DEC-027 ; preuve T126 à faire | DEC-022, DEC-027 | T047, T126 | Conçu |
| OI-12 | Élevé | Un ou plusieurs flags | validation divergente | un seul actif | DEC-022 | T046 | Fermé |
| OI-13 | Élevé | 2FA contradictoire | compte faible | obligatoire aux privilégiés et arbitres | DEC-017 | T029 | Fermé |
| OI-14 | Élevé | Qui tranche un litige | droits divergents | arbitre ou organisateur | DEC-023 | T079 | Fermé |
| OI-15 | Élevé | Classement public ou authentifié | fuite | réglage par compétition (DEC-032) ; contrôle à implémenter et tester | DEC-032 | T069, T070 | Conçu |
| OI-16 | Élevé | Valeurs non inscrites | valeurs improvisées | inscrites au registre | DEC-021 | — | Fermé |
| OI-17 | Élevé | Périmètre flou | dérive | classement par fonction, complété par DEC-038 | DEC-020, SF §15 | T081 | Fermé |
| OI-18 | Élevé | Tables manquantes | routes sans données | entités ajoutées | DEC-014 | T035, T072 | Fermé |
| OI-19 | Élevé | Lot par match ou par phase | lots divergents | ChallengeLot par phase | DEC-025 | T076 | Fermé |
| OI-20 | Élevé | Routes absentes | règles irréalisables | routes ajoutées ; complément OI-44 | API | T121 | Fermé |
| OI-21 | Élevé | Authentification et matrice | IDOR | sessions et matrice | DEC-016, PERMISSIONS | T026 | Fermé |
| OI-22 | Élevé | Cycle entre apps | migrations bloquées | app `audit` sans clé étrangère | DB §2 | T113 | Fermé |
| OI-23 | Élevé | Pas d'invalidation | classement faux | marquage et contre-passation | DEC-024 | T068 | Fermé |
| OI-24 | Élevé | Capacité, disponibilité, RPO, RTO | panne en événement | objectifs initiaux acceptés (DEC-039), non garantis ; capacité et restauration à mesurer | SEC §16, DEC-039 | T105, T109 | Conçu |
| OI-25 | Élevé | Données personnelles et conservation | conservation illimitée, non-conformité | inventaire, durées, droits, purge validés (DEC-040) ; responsable de traitement à désigner, droit non vérifié (T128) | SEC §15, DEC-040 | T127, T128 | Partiel |
| OI-26 | Élevé | Pas de tâche certificats | oubli | T113 à T122 | TASK | T116 | Fermé |
| OI-27 | Élevé | Ordre des tâches impossible | blocages | dépendances ; erreurs restantes corrigées (T044/T057, T077/T078, T122/T042) | TASK §4 | — | Fermé |
| OI-28 | Moyen | Liste d'images : configuration ou table | modèles divergents | configuration | DEC-010 | T057 | Fermé |
| OI-29 | Moyen | Trace des certificats | invérifiables | entité Certificate | DEC-011 | T116 | Fermé |
| OI-30 | Moyen | Rôle du Lead | contradiction | charte et plan alignés | Charte §8 | — | Fermé |
| OI-31 | Moyen | Traçabilité des validations | décisions sans auteur ni date | seul le registre des décisions fait foi | DECISION_LOG §2, §7 | — | Fermé |
| OI-32 | Moyen | Fichiers, noms, Git | références cassées | noms actuels conservés, PDF cité par nom ; Git reste à créer (T011) | README | T011 | Partiel |
| OI-33 | Moyen | Deux conventions de branches | pratiques divergentes | convention unique validée (DEC-036) ; application en T011-T012 | DEC-036 | T012 | Fermé |
| OI-34 | Moyen | Dépendances, critères, estimations | pas de calendrier | ajoutés ; estimations à recalibrer | TASK §2 | T010 | Fermé |
| OI-35 | Moyen | Formats d'API | divergence | contrat détaillé par route ; OpenAPI à générer | API | T121 | Fermé |
| OI-36 | Moyen | États et `on_delete` | improvisation | états complets, PROTECT | DB §1, §5 | — | Fermé |
| OI-37 | Élevé | Communication de l'état d'avancement | attentes erronées sur l'avancement | point à faire avec le professeur | Projet_charter §13 | — | Partiel |
| OI-38 | Moyen | Choix de détail non soumis | appliqués sans accord | DEC-028 à 040 validées ; restent quelques valeurs de détail non couvertes par une DEC (par exemple le certificat agent de 90 jours, AGENT_PROTOCOL) | DECISION_LOG §6bis | — | Partiel |
| OI-39 | Critique | Clé de dérivation dans la passerelle agent | tous les flags calculables | architecture sans clé maîtresse validée (DEC-027) ; **preuve de concept T126 non réalisée** | DEC-027, SEC §11 | T126 | Conçu |
| OI-40 | Élevé | « Membre » : adhésion courante ou composition | accès aux flags par un non-inscrit, perte d'accès d'un inscrit | la composition ouvre les droits de jeu (conséquence de DEC-004) | PERMISSIONS §2 | T026, T031 | Fermé |
| OI-41 | Élevé | Durées de conservation contre ajout seul | purge impossible | compte de purge et exception contrôlée validés (DEC-040) ; à prouver (DB-T12) ; la décision de départage est conservée hors audit | DEC-040, DB §8 | T127 | Conçu |
| OI-42 | Élevé | Révocation de session et rejeu TOTP sans champ | sessions non révoquées | `session_version`, `mfa_last_used_step` | DB §4.2, SEC §7 | T025, T029 | Conçu |
| OI-43 | Élevé | Barrage et check-in incohérents | match bloqué, forfait automatique ou non | check-in tranché (DEC-034) ; déroulé et dernier recours écrits (DEC-037), conception de détail validée par le Lead (DECISION_LOG §6ter) ; **restent à fixer par le Lead : plafond de barrages, critères de la procédure exceptionnelle, réserve épuisée avant le plafond** | DEC-034, DEC-037 | T077, T123 | Partiel |
| OI-44 | Moyen | Routes manquantes (alertes, soumissions, mes inscriptions, invitations reçues, sanctions de l'équipe, données personnelles, relecture, fichiers) | règles non réalisables | routes ajoutées | API | T121 | Fermé |
| OI-45 | Moyen | Instances sur un domaine lié à la plateforme | attaque inter-sous-domaines | domaine distinct validé (DEC-035) ; noms de domaine à choisir, à prouver en T120 | DEC-035, SEC §10.5 | T120 | Conçu |
| OI-46 | Élevé | Critères invérifiables au rang prévu, jalon J1 et départ de T053 divergents (E1 à E8 du rapport de clôture) | tâches impossibles à clore | critères et dépendances corrigés ; DEC-043 | TASK 3.3, ROADMAP 3.2 | T001, T012, T021, T093, T114 | Fermé |
| OI-47 | Élevé | Protection de `main` indisponible sur dépôt privé gratuit (E9) | T011 irréalisable | dépôt public | DEC-041 | T011 | Fermé |
| OI-48 | Moyen | Versions de Python et Node non fixées, Gitleaks absent de la checklist (E10) | environnements divergents | versions fixées, checklist complétée | DEC-042 | T013, T014 | Fermé |
| OI-49 | Élevé | Dépôt public : sources de challenges et archives | flags ou solutions divulgués ; noms de personnes publiés | sources de challenges dans un dépôt privé distinct, à créer ; archives hors projet | DEC-041, DEC-045 | T011, T057, T098 | Conçu |
