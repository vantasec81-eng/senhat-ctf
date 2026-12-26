# API_SPECIFICATION.md

# SENHAT CTF Championship — Spécification de l'API

**Version :** 3.2 · **Date :** 26 décembre 2026 · **Statut :** référence de conception, rien n'est implémenté ni testé

---

# 1. Conventions

| Élément | Règle |
|---|---|
| Protocole | HTTPS ; WSS pour le temps réel |
| Préfixe | `/api/v1/` (agent : `/agent/v1/` sur écoute dédiée) |
| Format | JSON UTF-8 ; fichiers en `multipart/form-data` |
| Identifiants | UUID |
| Chemins | noms pluriels, barre finale, action en `POST …/{id}/verbe/` |
| Authentification | session Django par cookie + jeton CSRF sur toute écriture (DEC-016). Colonne « Auth » : **S** session ; **S2** session avec 2FA validée (2FA aussi exigée de tout compte privilégié et de tout arbitre sur les autres routes) |
| Autorisation | colonne « Perm. » : PERMISSIONS_MATRIX.md ; refus par défaut ; filtrage par objet |
| Pagination | `?page=1&page_size=20`, 100 au plus ; réponse `data: [...]`, `meta: {page, page_size, total}` |
| Dates | ISO 8601 UTC |
| Contrat | OpenAPI généré depuis Django, versionné ; types TypeScript dérivés (T121) |

**Erreurs communes à toutes les routes**, non répétées dans les tableaux : 400 champ inconnu ou invalide ; 401 non authentifié ; 403 droit, CSRF ou 2FA manquant ; 404 inexistant ou appartenant à autrui ; 429 limite générale ; 500.

**Validation commune :** `{id}` = UUID ; champs en liste fermée ; chaînes bornées et sans caractères de contrôle ; texte libre rendu en Markdown assaini ; motif (`reason`) de 5 à 1000 caractères.

**Journalisation :** la colonne « Audit » indique ce qui va dans AuditLog (acteur, cible, identifiant de requête) ; « — » : journal d'accès seulement. Jamais de mot de passe, flag, jeton ou cookie.

`{registration_id}` désigne une inscription ; scores et certificats visent l'inscription, pas l'équipe.

# 2. Authentification, profil et données personnelles

`login` renvoie `mfa_required` sans ouvrir de session complète tant que le code n'est pas validé.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/auth/csrf/` | P-AUTH | aucune | — | 204 + cookie | — | pose le jeton CSRF | — |
| POST | `/api/v1/auth/register/` | P-AUTH | aucune | `email, username, display_name, password, country?` ; e-mail valide ; mot de passe ≥ 12 ; pays ISO | 202, réponse neutre | 429, 503 | crée le compte si libre ; e-mail de vérification ; ne révèle pas l'existence | compte créé |
| POST | `/api/v1/auth/email/verify/` | P-AUTH | aucune | `token` signé, limité dans le temps | 204 | 400 | pose `email_verified_at` | e-mail vérifié |
| POST | `/api/v1/auth/login/` | P-AUTH | aucune | `email, password` | 200 `{user}` ou `{mfa_required}` | 400 message unique, 429, 503 | renouvelle la session ; 5 essais par minute, par compte et IP, contrôlés côté serveur (DEC-030) | succès et échec |
| POST | `/api/v1/auth/mfa/verify/` | P-AUTH | aucune | `code` TOTP ou secours ; session partielle | 200 `{user}` | 400, 429 | refuse un pas TOTP déjà utilisé ; consomme le code de secours | succès et échec, usage d'un code de secours |
| POST | `/api/v1/auth/logout/` | P-SELF | S | — | 204 | — | détruit la session, ferme les WebSocket | déconnexion |
| GET | `/api/v1/auth/me/` | P-SELF | S | — | 200 profil, rôle, état 2FA | — | — | — |
| PATCH | `/api/v1/auth/me/` | P-SELF | S | `display_name?, username?, country?` ; liste fermée | 200 | 400, 409 | `role`, `is_active`, `email` non modifiables | modification |
| POST | `/api/v1/auth/password/change/` | P-SELF | S | `old_password, new_password` | 204 | 400, 429 | révoque les autres sessions | changement |
| POST | `/api/v1/auth/password/reset/` | P-AUTH | aucune | `email` | 202 identique que le compte existe ou non | 429, 503 | lien à usage unique, 1 h | demande |
| POST | `/api/v1/auth/password/reset/confirm/` | P-AUTH | aucune | `token, new_password` | 204 | 400 | révoque toutes les sessions ; 2FA conservée | réinitialisation |
| POST | `/api/v1/auth/mfa/enable/` | P-SELF | S | `password` | 200 secret et URI, une seule fois | 409 | 2FA non active avant confirmation | demande |
| POST | `/api/v1/auth/mfa/confirm/` | P-SELF | S | `code` | 200 10 codes de secours | 400 | active la 2FA, renouvelle la session | activation |
| POST | `/api/v1/auth/mfa/disable/` | P-SELF | S | `password, code` | 204 | 403 si 2FA obligatoire | efface le secret | désactivation |
| POST | `/api/v1/auth/mfa/recovery-codes/` | P-SELF | S | `code` | 200 nouveaux codes | 400 | remplace les anciens | régénération |
| GET | `/api/v1/auth/me/export/` | P-SELF | S | ressaisie 2FA si active | 200 JSON de ses données | 429 | sans secret ni empreinte ; DEC-040 | export |
| POST | `/api/v1/auth/me/deletion-request/` | P-SELF | S | `password` | 202 | 409 demande déjà ouverte | prévient les SA ; DEC-040 | demande |

# 3. Compétitions

Les brouillons ne sont visibles que de leur organisateur et du super administrateur (et, en informations minimales, par la route d'écriture de challenges).

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/competitions/` | P-PUB | aucune (session facultative) | filtres `status, format, scope` ; pagination | 200 liste | 400 | exclut les brouillons d'autrui | — |
| GET | `/api/v1/authoring/competitions/` | P-CHAL-CREATE | S2 | — | 200 `id, name, format, starts_at` des non terminées | — | brouillons inclus, rien d'autre ; DEC-028 | — |
| POST | `/api/v1/competitions/` | P-COMP-CREATE | S2 | `name, description, format, scope, dates, min/max_team_size, submissions_per_minute?` 1-60, `tiebreak_order?, scoreboard_visibility?` ; contraintes DB §4.4 | 201 | 400, 409 slug | statut `draft`, `created_by` = appelant | création |
| GET | `/api/v1/competitions/{id}/` | P-PUB | aucune (session facultative) | — | 200 | 404 | — | — |
| PATCH | `/api/v1/competitions/{id}/` | P-COMP-MANAGE | S2 | champs selon SF §5 ; `reason` pour `ends_at` en cours | 200 | 400, 409 `INVALID_TRANSITION` | champs gelés refusés | avant / après |
| POST | `/api/v1/competitions/{id}/open-registration/` | P-COMP-MANAGE | S2 | — | 200 | 409 | draft → registration_open | transition |
| POST | `/api/v1/competitions/{id}/close-registration/` | P-COMP-MANAGE | S2 | — | 200 | 409 | → registration_closed | transition |
| POST | `/api/v1/competitions/{id}/start/` | P-COMP-MANAGE | S2 | — | 200 | 409 (tournoi sans tableau) | → running ; diffusion `competition.started` | transition |
| POST | `/api/v1/competitions/{id}/finish/` | P-COMP-MANAGE | S2 | — | 200 | 409 matchs non validés | → finished ; arrêt des instances | transition |
| POST | `/api/v1/competitions/{id}/publish/` | P-COMP-MANAGE | S2 | — | 200 | 409 litige ouvert ou champion non publié | publie les résultats ; finished → published | transition |
| POST | `/api/v1/competitions/{id}/cancel/` | P-COMP-MANAGE | S2 | `reason` | 200 | 409 déjà démarrée | → cancelled | transition, motif |

# 4. Équipes et invitations

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/teams/` | P-SELF | S | pagination | 200 mes équipes | — | adhésions actives seulement | — |
| POST | `/api/v1/teams/` | P-TEAM-CREATE | S | `name` 3-50, `country?` | 201 | 409 nom pris, 429 | créateur = capitaine ; quota de 5 équipes actives | création |
| GET | `/api/v1/teams/{id}/` | P-TEAM-READ | S | — | 200 | 404 | — | — |
| PATCH | `/api/v1/teams/{id}/` | P-TEAM-MANAGE | S | `name?, country?, avatar?, is_active?` | 200 | 409 | équipe solo non modifiable ; désactivation refusée si inscription active | modification |
| GET | `/api/v1/teams/{id}/members/` | P-TEAM-READ | S | — | 200 sans e-mail | 404 | — | — |
| POST | `/api/v1/teams/{id}/members/{membership_id}/remove/` | P-TEAM-MANAGE | S | — | 204 | 404, 409 capitaine | pose `left_at` ; la composition figée est inchangée | retrait |
| POST | `/api/v1/teams/{id}/transfer-captain/` | P-TEAM-MANAGE | S | `membership_id` actif | 200 | 409 | une transaction | transfert |
| POST | `/api/v1/teams/{id}/leave/` | P-TEAM-JOIN | S | — | 204 | 404, 409 capitaine | pose `left_at` | départ |
| GET | `/api/v1/teams/{id}/invitations/` | P-TEAM-MANAGE | S | pagination | 200 sans jeton | 404 | — | — |
| POST | `/api/v1/teams/{id}/invitations/` | P-TEAM-MANAGE | S | `email` | 202 | 409 déjà invité ou membre, 429 | jeton haché, 7 jours, e-mail | invitation |
| GET | `/api/v1/invitations/` | P-TEAM-JOIN | S | — | 200 invitations reçues en attente | — | filtrées sur l'e-mail vérifié | — |
| POST | `/api/v1/invitations/{id}/revoke/` | P-TEAM-MANAGE | S | — | 204 | 404, 409 | pending → revoked | révocation |
| POST | `/api/v1/invitations/accept/` | P-TEAM-JOIN | S | `token` ou `invitation_id` | 200 | 400, 409, 410 expirée | e-mail concordant ; crée l'adhésion | acceptation |
| POST | `/api/v1/invitations/decline/` | P-TEAM-JOIN | S | `token` ou `invitation_id` | 204 | 400, 409, 410 | → declined | refus |

# 5. Inscriptions

Une inscription individuelle envoie `solo: true` ; le serveur utilise l'équipe personnelle.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/me/registrations/` | P-SELF | S | pagination | 200 mes inscriptions (composition ou équipe dirigée) | — | tableau de bord | — |
| POST | `/api/v1/competitions/{id}/registrations/` | P-REG-CREATE | S | `team_id` ou `solo` | 201 `pending` | 403 e-mail non vérifié, 409 `TEAM_ALREADY_REGISTERED` | fenêtre ouverte ; réactive une inscription retirée | inscription |
| GET | `/api/v1/competitions/{id}/registrations/` | P-REG-MANAGE | S2 | filtre `status` ; pagination | 200 | 404 | — | — |
| GET | `/api/v1/registrations/{id}/` | P-REG-READ | S | — | 200 avec composition | 404 | — | — |
| PATCH | `/api/v1/registrations/{id}/` | P-REG-MANAGE | S2 | `seed?, qualification_rank?` ≥ 1 | 200 | 409 doublon ou tableau généré | — | modification |
| POST | `/api/v1/registrations/{id}/confirm/` | P-REG-CREATE | S | — | 200 | 409 `ROSTER_SIZE`, `PLAYER_ALREADY_REGISTERED`, `CONFLICT_OF_INTEREST` | fige la composition sous verrou | confirmation |
| POST | `/api/v1/registrations/{id}/withdraw/` | P-REG-CREATE | S | — | 200 | 409 compétition démarrée | pose `released_at` | retrait |
| POST | `/api/v1/registrations/{id}/check-in/` | P-REG-CREATE | S | facultatif (T123) | 200 | 409 hors fenêtre | pose `checked_in_at` | check-in |
| POST | `/api/v1/registrations/{id}/replacements/` | P-REG-REPLACE | S2 | `removed_user_id, added_user_id, reason, new_captain_id?` ; ressaisie 2FA | 200 | 409 taille ou joueur engagé | DB §6 Remplacement ; accès retirés immédiatement | avant / après, motif |
| GET | `/api/v1/registrations/{id}/sanctions/` | P-REG-READ | S | — | 200 type, motif, état | 404 | sans identité de l'auteur pour les joueurs | — |

# 6. Challenges, flags, fichiers, indices

Aucune route ne renvoie un flag. Auteur, organisateur et super administrateur accèdent aux fichiers de leurs challenges par `manage/`.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/competitions/{id}/challenges/` | P-CHAL-PLAY | S | filtre `category` | 200 publiés et jouables | 404, 409 `COMPETITION_NOT_RUNNING` | tournoi : lot du match en cours seulement | — |
| GET | `/api/v1/challenges/{id}/` | P-CHAL-PLAY | S | — | 200 description, points, fichiers, indices ouverts, état | 404 | brouillon invisible | — |
| GET | `/api/v1/competitions/{id}/manage/challenges/` | P-CHAL-EDIT | S2 | filtre `status` | 200 | 404 | créateur : les siens | — |
| POST | `/api/v1/competitions/{id}/challenges/` | P-CHAL-CREATE | S2 | `title, category, difficulty, points` > 0, `description, needs_instance, image_key?, resource_profile?, internal_port?, protocol?` ; clés de la liste blanche | 201 | 400, 409 titre, `CONFLICT_OF_INTEREST` | `draft`, `author` = appelant | création |
| GET | `/api/v1/challenges/{id}/manage/` | P-CHAL-EDIT | S2 | — | 200 complet, flag : type et état seulement | 404 | — | — |
| PATCH | `/api/v1/challenges/{id}/` | P-CHAL-EDIT | S2 | mêmes champs, partiels | 200 | 409 points gelés, publié | publié : texte seul, image et points figés | avant / après |
| POST | `/api/v1/challenges/{id}/submit-review/` | P-CHAL-EDIT | S2 | — | 200 | 409 sans flag actif | draft → review | transition |
| POST | `/api/v1/challenges/{id}/reject-review/` | P-CHAL-PUBLISH | S2 | `reason` | 200 | 409 | review → draft ; DEC-029 | transition, motif |
| POST | `/api/v1/challenges/{id}/publish/` | P-CHAL-PUBLISH | S2 | — | 200 | 409 | review → published | transition |
| POST | `/api/v1/challenges/{id}/archive/` | P-CHAL-PUBLISH | S2 | `reason` | 200 | 409 lot figé | published → archived ; arrêt des instances | transition |
| PUT | `/api/v1/challenges/{id}/flag/` | P-CHAL-EDIT | S2 | `kind, value?` (statique, 1-256), `case_sensitive?, format_hint?` | 204 | 400, 409 dynamique sans instance | écriture seule ; désactive l'ancien ; HMAC immédiat | changement, sans valeur |
| POST | `/api/v1/challenges/{id}/files/` | P-CHAL-EDIT | S2 | multipart, 50 Mo, type vérifié | 201 | 400, 409 doublon, 413 | SECURITY §13 | ajout |
| DELETE | `/api/v1/files/{id}/` | P-CHAL-EDIT | S2 | — | 204 | 404, 409 publié | brouillon ou relecture seulement | suppression |
| POST | `/api/v1/files/{id}/download-link/` | P-CHAL-PLAY | S | — | 200 lien signé court | 404 | domaine de fichiers, pièce jointe | — |
| GET | `/api/v1/config/execution-options/` | P-CHAL-CREATE | S2 | — | 200 clés d'images, profils | — | lecture de la configuration | — |
| POST | `/api/v1/challenges/{id}/hints/` | P-CHAL-EDIT | S2 | facultatif : `order, content, cost` ≥ 0 | 201 | 409 ordre | T124 | ajout |
| PATCH | `/api/v1/hints/{id}/` | P-CHAL-EDIT | S2 | facultatif : `content?, cost?` | 200 | 409 déjà ouvert : coût figé | T124 | modification |
| POST | `/api/v1/hints/{id}/open/` | P-CHAL-PLAY | S | facultatif | 200 contenu | 409 indice précédent non ouvert | une seule ligne `hint` par équipe | ouverture |
| POST | `/api/v1/challenges/{id}/duplicate/` | P-CHAL-EDIT | S2 | facultatif : `competition_id` | 201 | 403, 409 | ni flag ni résolution ; droits sur la source | duplication |

# 7. Instances

Le client n'envoie ni image ni option. `access_url` n'apparaît que pour l'inscription propriétaire.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| POST | `/api/v1/challenges/{id}/instances/` | P-CHAL-PLAY | S | corps vide | 202 `starting` | 409 `INSTANCE_ALREADY_ACTIVE`, `INSTANCE_QUOTA`, `CHALLENGE_NOT_PLAYABLE` ; 503 `NO_CAPACITY` | DB §6 Demande d'instance | demande |
| GET | `/api/v1/instances/{id}/` | P-CHAL-PLAY | S | — | 200 état, `expires_at`, `access_url` | 404 | — | — |
| POST | `/api/v1/instances/{id}/stop/` | P-CHAL-PLAY | S | — | 202 | 404, 409 | commande `stop` signée | arrêt |
| GET | `/api/v1/admin/instances/` | P-INSTANCE-ADMIN | S2 | filtres `competition, status, host` | 200 sans secret | — | organisateur : ses compétitions | — |
| POST | `/api/v1/admin/instances/{id}/stop/` | P-INSTANCE-ADMIN | S2 | `reason, revoke_flag?` | 202 | 404, 409 | peut poser `flag_revoked_at` | arrêt, motif |

# 8. Soumissions et scores

Corps de soumission : `{"flag": "..."}`. Le serveur détermine l'inscription et les instances ; aucun `instance_id` n'est accepté.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| POST | `/api/v1/challenges/{id}/submissions/` | P-CHAL-PLAY | S | `flag` 1-256 caractères | 200 `result` : `correct`, `incorrect`, `already_solved` | 409 `CHALLENGE_NOT_PLAYABLE`, `COMPETITION_NOT_RUNNING` ; 429 ; 503 | DB §6 ; flag d'autrui → `incorrect` + alerte ; 429 sans écriture | tentative et résolution, sans valeur |
| GET | `/api/v1/competitions/{id}/submissions/` | P-SUBMISSION-REVIEW | S2 | filtres `registration, challenge, correct, foreign_flag` | 200 sans valeur ni empreinte | 404 | arbitre : ses matchs ; IP réservée au SA | consultation |
| GET | `/api/v1/competitions/{id}/cheat-alerts/` | P-SUBMISSION-REVIEW | S2 | pagination | 200 | 404 | mêmes filtres ; équivalent HTTP de `cheat.alert` | — |
| GET | `/api/v1/competitions/{id}/scoreboard/` | P-PUB | aucune (session facultative) | pagination | 200 rang, équipe, score, horodatage | 404 si réservé aux participants | cache Redis, reconstruit depuis PostgreSQL | — |
| GET | `/api/v1/registrations/{id}/score/` | P-SCORE-READ | S | — | 200 | 404 | — | — |
| GET | `/api/v1/registrations/{id}/point-entries/` | P-SCORE-READ | S | pagination | 200 | 404 | — | — |
| GET | `/api/v1/registrations/{id}/solves/` | P-SCORE-READ | S | pagination | 200 | 404 | invalidations visibles | — |
| POST | `/api/v1/registrations/{id}/point-entries/` | P-SCORE-ADJUST | S2 | `reason` bonus ou adjustment, `amount` ≠ 0, `comment, match_id?` ; `Idempotency-Key` | 201 | 400, 409 | nouvelle ligne ; classement | motif |
| POST | `/api/v1/point-entries/{id}/reverse/` | P-SCORE-ADJUST | S2 | `comment` ; `Idempotency-Key` | 201 | 409 déjà contre-passée | montant inverse, même match | motif |
| POST | `/api/v1/solves/{id}/invalidate/` | P-SOLVE-INVALIDATE | S2 | `reason` ; ressaisie 2FA | 200 | 409 déjà invalidée | marque et contre-passe ; irréversible | motif |

# 9. Tournoi, matchs, sanctions

Une tâche planifiée clôt le match à la fin du temps et crée le barrage en cas d'égalité totale, tant que le plafond de barrages successifs n'est pas atteint (DEC-037, valeur à confirmer en configuration métier). Au plafond, elle ne crée plus rien et alerte l'organisateur. La route `tiebreak-decision` et le refus de génération sans plafond configuré sont validés par le Lead le 26/12/2026 (DECISION_LOG §6ter, C4-3 à C4-5).

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/competitions/{id}/bracket/` | P-PUB | aucune (session facultative) | — | 200 phases, matchs, noms | 404 (même visibilité que le classement) | lots non exposés | — |
| POST | `/api/v1/competitions/{id}/bracket/generate/` | P-TOUR-MANAGE | S2 | `seeding_method` | 201 | 409 inscriptions ouvertes, moins de 8, match démarré, `PLAYOFF_LIMIT_NOT_CONFIGURED` | crée tableau, phases, matchs, byes | génération |
| PATCH | `/api/v1/phases/{id}/` | P-TOUR-MANAGE | S2 | `name?, duration_minutes?, starts_at?` | 200 | 409 phase démarrée (sauf prolongation motivée) | — | avant / après |
| PUT | `/api/v1/phases/{id}/lot/` | P-TOUR-MANAGE | S2 | `challenge_ids` publiés, hors autre lot | 200 | 409 lot figé | remplace le lot | modification |
| PUT | `/api/v1/matches/{id}/playoff-lot/` | P-TOUR-MANAGE | S2 | `challenge_ids` | 200 | 409 pas un barrage, lot figé | — | modification |
| GET | `/api/v1/matches/{id}/` | P-MATCH-READ | S | — | 200 équipes, état, horaires | 404 | — | — |
| GET | `/api/v1/matches/{id}/challenges/` | P-MATCH-READ | S | — | 200 | 404, 409 avant le début (joueurs) | lot visible à partir du début | — |
| GET | `/api/v1/matches/{id}/score/` | P-MATCH-READ | S | — | 200 | 404 | somme des lignes du match | — |
| GET | `/api/v1/referee/matches/` | P-MATCH-READ | S | pagination | 200 matchs affectés | — | — | — |
| PUT | `/api/v1/matches/{id}/referee/` | P-REF-ASSIGN | S2 | `user_id` | 200 | 409 2FA inactive, `CONFLICT_OF_INTEREST` | révoque les droits du précédent | affectation |
| POST | `/api/v1/matches/{id}/start/` | P-TOUR-MANAGE | S2 | — | 200 | 409 lot vide, phase précédente non validée | → in_progress, `ends_at` | transition |
| POST | `/api/v1/matches/{id}/finish/` | P-TOUR-MANAGE | S2 | `reason` | 200 | 409 | → pending_validation avant l'heure | transition, motif |
| POST | `/api/v1/matches/{id}/validate/` | P-MATCH-VALIDATE | S | `reason` si repli | 200 | 409 `DISPUTE_OPEN`, barrage en cours, `TIEBREAK_DECISION_REQUIRED` | fige scores, avance le vainqueur | validation |
| POST | `/api/v1/matches/{id}/tiebreak-decision/` | P-MATCH-TIEBREAK | S2 | `{id}` = match d'origine ; `winner_registration_id` parmi les deux équipes, `reason` ; ressaisie 2FA | 200 | 409 plafond non atteint, `DISPUTE_OPEN`, déjà décidé | procédure exceptionnelle (SF §11.3) ; aucun tirage au sort ; DB §6 ; `win_reason = organizer_decision` | motif, auteur, vainqueur, chaîne des barrages |
| POST | `/api/v1/matches/{id}/reopen/` | P-MATCH-REOPEN | S2 | `reason` ; ressaisie 2FA | 200 | 409 match suivant démarré | retire le vainqueur du suivant ; conserve `tiebreak_decisions` | motif |
| POST | `/api/v1/matches/{id}/cancel/` | P-TOUR-MANAGE | S2 | `reason` | 200 | 409 non `scheduled` | → cancelled | motif |
| GET | `/api/v1/competitions/{id}/sanctions/` | P-SANCTION | S2 | filtres | 200 | 404 | arbitre : ses matchs | — |
| POST | `/api/v1/competitions/{id}/sanctions/` | P-SANCTION | S2 | `registration_id?, user_id?, match_id?, kind, reason, penalty_points?` ; `Idempotency-Key` | 201 | 400, 403 type interdit à l'arbitre | pénalité → ligne de points ; forfait → adversaire qualifié | motif |
| POST | `/api/v1/sanctions/{id}/revoke/` | P-SANCTION | S2 | `reason` | 200 | 409 | contre-passe la pénalité ; ne défait pas un match validé | motif |
| POST | `/api/v1/competitions/{id}/champion/publish/` | P-CHAMPION | S2 | — | 200 | 409 finale non validée | pose champion et date | publication |

# 10. Litiges

La liste est filtrée selon l'appelant. Les décisions ne sont ni modifiables ni supprimables.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| POST | `/api/v1/competitions/{id}/disputes/` | P-DISPUTE-OPEN | S | `subject` ≤ 150, `description` ≤ 5000, `match_id?` | 201 | 409 délai dépassé | bloque la validation du match ; alerte staff | ouverture |
| GET | `/api/v1/competitions/{id}/disputes/` | P-DISPUTE-READ | S | filtre `status` | 200 | 404 | — | — |
| GET | `/api/v1/disputes/{id}/` | P-DISPUTE-READ | S | — | 200 avec décisions | 404 | — | — |
| POST | `/api/v1/disputes/{id}/take/` | P-DISPUTE-DECIDE | S | — | 200 | 409 déjà pris | open → under_review | prise en charge |
| POST | `/api/v1/disputes/{id}/decisions/` | P-DISPUTE-DECIDE | S | `outcome, justification, supersedes?` | 201 | 400, 403 révision par l'arbitre | ajoute une décision ; ferme le litige ; n'altère pas les scores seule | décision |

# 11. Certificats

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| POST | `/api/v1/competitions/{id}/certificates/` | P-CERT-ISSUE | S2 | `types[]` ; `Idempotency-Key` | 202 | 409 non publiée | émission idempotente, payload figé | émission |
| GET | `/api/v1/registrations/{id}/certificates/` | P-CERT-READ | S | — | 200 | 404 | — | — |
| GET | `/api/v1/certificates/{id}/pdf/` | P-CERT-READ | S | — | 200 PDF | 404, 409 révoqué | généré depuis `payload` | téléchargement |
| POST | `/api/v1/certificates/{id}/revoke/` | P-CERT-ISSUE | S2 | `reason` | 200 | 409 | — | motif |
| GET | `/api/v1/certificates/verify/{code}/` | P-PUB | aucune (session facultative) | code aléatoire non devinable | 200 nom, compétition, type, date, validité | 404, 429 | rien d'autre | — |

# 12. Administration

Aucune route ne gère les images autorisées (DEC-010). Les actions sensibles exigent la ressaisie 2FA. La procédure d'urgence des comptes SA (SECURITY §7.6) est une commande sur le serveur, volontairement **absente de l'API** (DEC-030 ; DECISION_LOG §6ter, C4-8).

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| GET | `/api/v1/admin/users/` | P-USER-ADMIN | S2 | recherche, rôle, pagination | 200 | — | — | — |
| PATCH | `/api/v1/admin/users/{id}/` | P-USER-ADMIN | S2 | `role?, is_active?, reason` | 200 | 403 soi-même, 409 moins de deux SA actifs resteraient | incrémente `session_version` (révocation) ; ressaisie 2FA | avant / après, révocation |
| POST | `/api/v1/admin/users/{id}/reset-mfa/` | P-USER-ADMIN | S2 | `reason` | 204 | 403 soi-même | efface la 2FA, révoque les sessions ; identité vérifiée hors bande ; pour un SA : SECURITY §7.6 | motif, auteur, cible, révocation |
| POST | `/api/v1/admin/users/{id}/anonymize/` | P-USER-ADMIN | S2 | `reason` | 202 | 409 compétition en cours, moins de deux SA actifs resteraient | SECURITY §15.4 (DEC-040) | motif |
| GET | `/api/v1/audit-logs/` | P-AUDIT-READ | S2 | filtres `competition, actor, action, période` | 200 | 403 | organisateur : ses compétitions, IP masquée | consultation |
| GET | `/api/v1/admin/execution-hosts/` | P-HOST-ADMIN | S2 | — | 200 | — | — | — |
| POST | `/api/v1/admin/execution-hosts/` | P-HOST-ADMIN | S2 | `name, cert_fingerprint, sealing_public_key, capacity` | 201 | 409 | — | déclaration |
| PATCH | `/api/v1/admin/execution-hosts/{id}/` | P-HOST-ADMIN | S2 | `status?, capacity?, cert_fingerprint?, sealing_public_key?` | 200 | 404 | `disabled` : effet immédiat | avant / après |

# 13. Agent (écoute `:8443` seulement)

Contrat détaillé : AGENT_PROTOCOL.md. Aucune session ni CSRF : mTLS.

| Méthode | Route | Perm. | Auth | Requête et validation | Réponse | Erreurs propres | Règles et effets | Audit |
|---|---|---|---|---|---|---|---|---|
| POST | `/agent/v1/commands/claim` | P-AGT | mTLS | `max` ≤ 10 | 200 enveloppes signées (attente ≤ 25 s) | 401, 403 hôte désactivé, 429 | bail, `SKIP LOCKED` | réclamation |
| POST | `/agent/v1/commands/{id}/result` | P-AGT | mTLS | `status, container_ref?, port?, error_code?` ; ≤ 64 Kio | 204 | 404 commande d'un autre hôte, 409 | transitions autorisées, idempotent | résultat |
| POST | `/agent/v1/heartbeat` | P-AGT | mTLS | capacité, inventaire | 200 instances à détruire | 401, 403 | réconciliation | hôte muet : alerte |

# 14. Temps réel

| Canal | Perm. | Événements |
|---|---|---|
| `/ws/competitions/{id}/scoreboard/` | P-WS-SCOREBOARD | `scoreboard.updated`, `competition.started`, `competition.finished` ; `solve.created` pour participants et staff |
| `/ws/registrations/{id}/` | P-WS-REGISTRATION | `instance.updated`, `dispute.updated` |
| `/ws/matches/{id}/` | P-WS-MATCH | `match.updated` |
| `/ws/competitions/{id}/staff/` | P-WS-STAFF | `cheat.alert`, `dispute.opened` (arbitre : ses matchs seulement) |

Format : `{"type": "...", "at": "...", "data": {...}}`. Aucun message entrant autre que le maintien de connexion. Tout état reste récupérable par HTTP.

# 15. Réponses et erreurs

```json
{ "success": true, "data": { "result": "correct" } }
{ "success": false, "error": { "code": "ROSTER_FROZEN", "message": "...", "fields": {}, "request_id": "..." } }
```

| HTTP | Usage |
|---|---|
| 200, 201, 202, 204 | succès |
| 400 | requête ou données invalides (**422 n'est pas utilisé**) |
| 401 | non authentifié |
| 403 | authentifié mais droit ou 2FA manquant |
| 404 | inexistant **ou appartenant à autrui** |
| 409, 410, 413 | conflit d'état, expiré, trop volumineux |
| 429 | trop de requêtes (`Retry-After`) |
| 500, 503 | erreur interne, service indisponible |

Codes métier : `ROSTER_FROZEN`, `ROSTER_SIZE`, `PLAYER_ALREADY_REGISTERED`, `TEAM_ALREADY_REGISTERED`, `CONFLICT_OF_INTEREST`, `INSTANCE_ALREADY_ACTIVE`, `INSTANCE_QUOTA`, `NO_CAPACITY`, `COMPETITION_NOT_RUNNING`, `CHALLENGE_NOT_PLAYABLE`, `DISPUTE_OPEN`, `PLAYOFF_LIMIT_NOT_CONFIGURED`, `TIEBREAK_DECISION_REQUIRED`, `INVALID_TRANSITION`, `MFA_REQUIRED`. Aucun message ne révèle un secret ni l'existence d'un compte.

`Idempotency-Key` : accepté là où c'est indiqué ; clé liée à l'utilisateur et à la route, réponse conservée 24 h dans Redis.

# 16. Sécurité et tests

HTTPS ; CSRF ; CORS fermé (même origine) ; tailles limitées ; débit limité sur authentification, invitations, soumissions et vérification publique (SECURITY_ARCHITECTURE.md).

Tests attendus (non réalisés) : chaque route avec cas autorisé, refus de rôle et refus sur ressource d'autrui ; concurrence des soumissions, instances et confirmations ; transitions interdites ; conformité au contrat OpenAPI.

Hors V1 : aucune route de notification ni de co-organisation. Les demandes de suppression n'ont pas d'entité dédiée : elles sont tracées dans AuditLog et notifiées aux super administrateurs.

# 17. Historique

| Version | Date | Description |
|---|---|---|
| 1.0 | 26/12/2026 | Proposition initiale (archivée) |
| 2.0 | 26/12/2026 | Authentification arrêtée, permissions par route, routes manquantes, protocole agent |
| 3.0 | 26/12/2026 | Contrat détaillé par route ; routes ajoutées (alertes, soumissions, données personnelles, relecture, sanctions de l'équipe) |
| 3.1 | 26/12/2026 | DEC-027 à DEC-040 validées ; décision exceptionnelle de départage (DEC-037) ; limites de connexion et comptes SA (DEC-030) |
| 3.2 | 26/12/2026 | Validation par le Lead de la conception de détail (DECISION_LOG §6ter) ; aucun changement de contrat |
