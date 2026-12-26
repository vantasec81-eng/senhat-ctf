# PERMISSIONS_MATRIX — Autorisations

**Version :** 2.2 · **Date :** 26 décembre 2026 · **Décisions :** DEC-008, 017, 018, 019, 023 ; DEC-028, 029, 030, 031, 032, 037 · Référencée par API_SPECIFICATION.md

## 1. Règle générale

**Refus par défaut.** Toute route et tout message WebSocket déclare une permission de ce tableau. Une opération absente d'ici est interdite. L'interface n'est jamais une frontière de sécurité.

## 2. Acteurs

| Code | Acteur | Nature | Portée |
|---|---|---|---|
| AN | Anonyme | — | pages publiques |
| US | Compte connecté (tout rôle) | rôle plateforme | ses propres données |
| MB | Membre | contextuel | son équipe, son inscription |
| CP | Capitaine | contextuel | son équipe, son inscription |
| CR | Créateur de challenges | rôle plateforme | ses challenges |
| AR | Arbitre | contextuel | les matchs qui lui sont affectés |
| OR | Organisateur | rôle plateforme | les compétitions qu'il a créées (DEC-028) |
| SA | Super administrateur | rôle plateforme | tout |

OR a aussi les droits de CR (DEC-018). CR, OR, SA et toute personne agissant comme AR exigent une session avec 2FA validée (DEC-017). MB et CP s'ajoutent au rôle plateforme.

**MB et CP dépendent de la ressource — ne jamais les confondre :**
- **Équipe** (`P-TEAM-*`, `P-REG-CREATE`) : adhésion active (`Membership`, `left_at` vide) ; CP = adhésion capitaine.
- **Inscription confirmée et tout ce qui en dépend** (challenges, instances, soumissions, scores, matchs, litiges, certificats, WebSocket) : ligne active de la composition figée (`RegistrationMember`, `removed_at` vide) ; CP = `is_captain`. Rejoindre l'équipe après la confirmation ne donne aucun droit ; la quitter n'en retire aucun (remplacement par le SA).
- **Inscription en attente :** adhésion active.

**Conflits d'intérêts (DEC-028) :** dans une compétition, on ne peut pas être membre inscrit si l'on en est l'organisateur, l'auteur d'un challenge, ou l'arbitre d'un de ses matchs. Le super administrateur ne joue pas.

## 3. Matrice

| ID | Opération | Autorisé | Conditions |
|---|---|---|---|
| P-PUB | Lire les compétitions non brouillon, le tableau et le classement, vérifier un certificat | AN, US | tableau et classement : si `scoreboard_visibility = public`, sinon participants et staff (DEC-032) |
| P-AUTH | S'inscrire, se connecter, réinitialiser un mot de passe | AN | limite de débit |
| P-SELF | Lire et modifier son profil, sa session, sa 2FA | US | champs `role`, `is_active` exclus |
| P-TEAM-CREATE | Créer une équipe | US | 5 équipes actives au plus comme capitaine |
| P-TEAM-READ | Voir une équipe et ses membres | MB, CP, OR, SA | OR : équipes inscrites chez lui |
| P-TEAM-MANAGE | Modifier, inviter, révoquer, retirer un membre, transférer le capitanat | CP | jamais sur la composition figée |
| P-TEAM-JOIN | Accepter ou refuser une invitation, quitter | US | invitation à son adresse vérifiée |
| P-REG-CREATE | Inscrire, confirmer, retirer, check-in | CP | e-mail vérifié, fenêtre ouverte ; solo : soi-même |
| P-REG-READ | Voir une inscription | MB, CP, OR, SA | |
| P-REG-MANAGE | Fixer seed et rang de qualification | OR, SA | avant génération |
| P-REG-REPLACE | Remplacement exceptionnel | SA | motif, audit (DEC-004) |
| P-COMP-CREATE | Créer une compétition | OR, SA | |
| P-COMP-MANAGE | Modifier, ouvrir, clore, démarrer, terminer, publier, annuler | OR, SA | compétition publiée : SA seul |
| P-CHAL-PLAY | Voir challenges et fichiers, lancer et arrêter une instance, soumettre, ouvrir un indice | MB, CP | composition confirmée, compétition en cours ; tournoi : challenge du lot de son match en cours |
| P-CHAL-CREATE | Créer un challenge ; voir les informations minimales pour le faire | CR, OR, SA | compétition non terminée ; pas d'inscription de l'appelant dans celle-ci (DEC-028) |
| P-CHAL-EDIT | Lire en entier, modifier, flags, fichiers, indices, soumettre à relecture | auteur, OR, SA | OR : de sa compétition ; aucune lecture du flag en clair |
| P-CHAL-PUBLISH | Publier, archiver, renvoyer en brouillon | OR, SA | OR : sa compétition ; le créateur soumet, il ne publie pas (DEC-029) |
| P-SCORE-READ | Détail des points et résolutions d'une inscription | MB, CP (la leur), OR, SA | |
| P-SCORE-ADJUST | Ajustement, bonus, contre-passation | OR, SA | motif, audit |
| P-SOLVE-INVALIDATE | Invalider une résolution | OR, SA | motif, audit (DEC-024) |
| P-TOUR-MANAGE | Générer le tableau, lots, horaires, démarrer et clore un match, annuler | OR, SA | |
| P-REF-ASSIGN | Affecter un arbitre | OR, SA | 2FA active, pas membre des équipes |
| P-MATCH-READ | Détail d'un match | MB, CP des deux équipes, AR, OR, SA | lot visible des joueurs à partir du début |
| P-MATCH-VALIDATE | Valider le résultat | AR, OR, SA | aucun litige ouvert ; OR ou SA : motif (DEC-031) |
| P-MATCH-TIEBREAK | Décision exceptionnelle de départage d'un match | OR, SA | OR : sa compétition ; plafond de barrages atteint ; motif, ressaisie 2FA, audit ; pas l'arbitre (DEC-037 ; DECISION_LOG §6ter, C4-4) |
| P-MATCH-REOPEN | Rouvrir un match validé | SA | motif, audit ; match suivant non démarré |
| P-SANCTION | Prononcer et révoquer : avertissement, pénalité, forfait, disqualification, bannissement | OR, SA ; AR : avertissement, pénalité, forfait sur son match (DEC-031) | motif, audit |
| P-DISPUTE-OPEN | Déposer un litige | CP | sa propre inscription |
| P-DISPUTE-READ | Lire un litige et ses décisions | CP, MB (les leurs), AR (ses matchs), OR, SA | |
| P-DISPUTE-DECIDE | Prendre en charge, trancher, réviser | AR (son match), OR, SA | sans match : OR ou SA (DEC-023) |
| P-CHAMPION | Publier le champion | OR | finale validée ; SA aussi |
| P-CERT-READ | Télécharger un certificat | MB, CP concernés, OR, SA | compétition publiée |
| P-CERT-ISSUE | Émettre, révoquer | OR, SA | |
| P-AUDIT-READ | Lire le journal d'audit | SA ; OR limité à ses compétitions | lecture seule, IP masquée pour OR |
| P-USER-ADMIN | Lister, désactiver des comptes, changer un rôle, réinitialiser une 2FA | SA | jamais son propre rôle ni sa propre 2FA par cette voie ; ressaisie 2FA ; toujours deux SA actifs au moins ; récupérations et révocations auditées (DEC-030) |
| P-INSTANCE-ADMIN | Superviser et arrêter toute instance | OR (sa compétition), SA | |
| P-HOST-ADMIN | Déclarer, désactiver un hôte d'exécution | SA | audit |
| P-SUBMISSION-REVIEW | Examiner soumissions et alertes de triche, sans valeur | OR, SA, AR | AR : inscriptions de ses matchs ; IP réservée au SA |
| P-WS-SCOREBOARD | S'abonner au classement | AN, US, MB, CP, OR, SA | mêmes conditions de visibilité que P-PUB |
| P-WS-REGISTRATION | Événements d'une inscription | MB, CP | composition active |
| P-WS-MATCH | Événements d'un match | MB, CP des deux équipes, AR, OR, SA | |
| P-WS-STAFF | Alertes et litiges ouverts | AR, OR, SA | AR : ses matchs seulement ; **jamais** le flag |
| P-AGT | Routes agent | hôte authentifié par mTLS | jamais un utilisateur |

## 4. Protection contre les accès non autorisés

- **Horizontal (IDOR) :** chaque requête filtre par l'inscription ou la compétition de l'appelant *dans la requête de base*, pas après lecture. Une ressource d'autrui renvoie 404.
- **Vertical :** le rôle est lu en base à chaque requête, jamais dans les données du client. Un changement de rôle détruit les sessions.
- **Affectation de masse :** les champs modifiables sont listés explicitement.
- **Comptes SA :** nominatifs et distincts, partage interdit ; procédure d'urgence hors API (SECURITY §7.6, DEC-030).
- **Admin Django :** réservé au SA, derrière liste d'IP ou VPN plus 2FA ; résultats et audit en lecture seule.

## 5. WebSocket

Canaux et permissions : `P-WS-*` au §3 ; événements : API_SPECIFICATION §14. L'autorisation est vérifiée à l'abonnement ; la révocation d'une session ou d'un droit ferme la connexion.

## 6. Tests obligatoires

Pour chaque permission : un cas autorisé, un refus par rôle non autorisé, un refus sur la ressource d'une autre équipe ou compétition. La matrice sert de jeu de cas paramétré (T031, T104).
