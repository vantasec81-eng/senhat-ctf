# DATABASE SCHEMA
# SENHAT CTF Championship

| Information | Valeur |
|---|---|
| Version | 3.2 |
| Date | 26 décembre 2026 |
| SGBD | PostgreSQL 15 au moins (`UNIQUE NULLS NOT DISTINCT`) |
| Statut | Modèle conceptuel de référence (DEC-014 ; DEC-027 à DEC-040 intégrées). Non implémenté, non testé |

Ce document est la **seule** référence du modèle de données. Il remplace la version 1.0 (29 tables) et la section « Modèle de données » du dossier PDF. Il ne contient ni modèle Django ni migration : aucun n'existe.

---

## 1. Principes

1. PostgreSQL est la seule source de vérité. Redis est reconstructible.
2. Toutes les clés primaires sont des UUID. Un identifiant non devinable ne remplace aucun contrôle de permission.
3. Toutes les entités ont `created_at` ; les entités modifiables ont `updated_at`. Les dates sont en `timestamptz` (UTC).
4. Les choix sont des textes courts (`TextChoices`) limités par CHECK.
5. Les règles qui protègent les résultats vivent en base quand c'est possible (UNIQUE, CHECK, index partiel, exclusion, trigger), sinon dans un service transactionnel testé.
6. Rien n'est supprimé en cascade sur les résultats : `on_delete=PROTECT`.

## 2. Apps Django et dépendances

Une app ne dépend que des apps placées avant elle.

```text
audit → accounts → teams → competitions → tournaments → challenges → scoring
```

| App | Entités | Nombre |
|---|---|---:|
| audit | AuditLog | 1 |
| accounts | User, MfaRecoveryCode | 2 |
| teams | Team, Membership, Invitation | 3 |
| competitions | Competition, Registration, RegistrationMember | 3 |
| tournaments | Bracket, Phase, Match, Sanction, Dispute, ArbitrationDecision | 6 |
| challenges | Challenge, ChallengeLot, LotChallenge, Flag, ChallengeFile, Hint, Instance, ExecutionHost, AgentCommand | 9 |
| scoring | Submission, Solve, PointEntry, Certificate | 4 |
| **Total** | | **28** |

**Règles de dépendance**

- `audit` ne porte **aucune clé étrangère** vers les autres apps : `actor_id`, `competition_id` et `target_id` sont des UUID simples. C'est ce qui évite le cycle avec `accounts`.
- Une opération qui touche plusieurs apps est un service de l'app la plus haute concernée (exemple : appliquer une pénalité est dans `scoring`, pas dans `tournaments`).

**Origine des entités.** 20 viennent du PDF. 8 sont ajoutées : RegistrationMember, ArbitrationDecision, Certificate (DEC-014), ChallengeLot, LotChallenge (DEC-025), ExecutionHost, AgentCommand (DEC-015), MfaRecoveryCode (DEC-016). Le secret 2FA est un champ de User. Les images autorisées sont en configuration (DEC-010), pas en table.

## 3. Relations

```mermaid
erDiagram
    User ||--o{ Membership : "adhère"
    Team ||--o{ Membership : "regroupe"
    Team ||--o{ Invitation : "émet"
    Competition ||--o{ Registration : "accueille"
    Team ||--o{ Registration : "s'inscrit"
    Registration ||--o{ RegistrationMember : "fige"
    User ||--o{ RegistrationMember : "joue"
    Competition ||--o| Bracket : "a"
    Bracket ||--o{ Phase : "contient"
    Phase ||--o{ Match : "contient"
    Registration ||--o{ Match : "dispute"
    Competition ||--o{ Challenge : "possède"
    Phase ||--o{ ChallengeLot : "a"
    ChallengeLot ||--o{ LotChallenge : "liste"
    Challenge ||--o| LotChallenge : "figure dans"
    Challenge ||--o{ Flag : "a"
    Challenge ||--o{ ChallengeFile : "joint"
    Challenge ||--o{ Hint : "propose"
    Challenge ||--o{ Instance : "exécute"
    Registration ||--o{ Instance : "utilise"
    Instance ||--o{ AgentCommand : "pilote"
    ExecutionHost ||--o{ Instance : "héberge"
    Registration ||--o{ Submission : "envoie"
    Submission ||--o| Solve : "produit"
    Solve ||--o{ PointEntry : "génère"
    Registration ||--o{ PointEntry : "cumule"
    Match ||--o{ Dispute : "concerne"
    Dispute ||--o{ ArbitrationDecision : "reçoit"
    Registration ||--o{ Sanction : "subit"
    Registration ||--o{ Certificate : "obtient"
```

## 4. Entités

Notation : `→` clé étrangère (PROTECT sauf mention), `?` facultatif.

### 4.1 audit

**AuditLog** — `actor_id?` (vide : action système), `actor_label`, `action`, `target_type`, `target_id?`, `competition_id?`, `reason?`, `changes` (jsonb avant/après), `ip_address?`, `request_id?`, `created_at`.
- Index : `(target_type, target_id)`, `(competition_id, created_at)`, `(actor_id, created_at)`.
- Ajout seul : trigger refusant UPDATE, DELETE et TRUNCATE ; le compte applicatif n'a que INSERT et SELECT.
- Jamais de mot de passe, flag, secret, jeton ou cookie.

### 4.2 accounts

**User** — `email`, `username`, `display_name`, `country?` (ISO 3166-1 alpha-2), `password` (Argon2), `role` (participant, challenge_creator, organizer, super_admin), `mfa_enabled`, `mfa_secret_encrypted?`, `mfa_enabled_at?`, `email_verified_at?`, `is_active`, `last_login?`, `session_version` (1), `mfa_last_used_step?`, `anonymized_at?`.
- `UNIQUE (lower(email))`, `UNIQUE (lower(username))`.
- CHECK : `mfa_enabled` ⇒ `mfa_secret_encrypted` non nul.
- La clé de chiffrement du secret 2FA est hors de la base.
- Un utilisateur n'est jamais supprimé : il est désactivé, et ses données personnelles peuvent être anonymisées en conservant l'UUID (e-mail remplacé par `anon-{uuid}@invalid`, noms neutres).
- `session_version` entre dans l'empreinte de session : l'incrémenter révoque toutes les sessions. `mfa_last_used_step` empêche le rejeu TOTP. Les sessions utilisent la table du framework, hors des 28 entités (DEC-030).
- Comptes `super_admin` nominatifs (un par personne, jamais partagés) ; le service refuse, sous verrou, toute opération laissant moins de deux SA actifs. Récupérations et révocations écrivent dans AuditLog (SECURITY §7.6). Aucune entité ni colonne supplémentaire.

**MfaRecoveryCode** — `user →`, `code_hash`, `used_at?`. `UNIQUE (user, code_hash)`. Usage unique.

### 4.3 teams

**Team** — `name`, `slug`, `country?`, `avatar?`, `is_solo`, `solo_owner → User?`, `is_active`.
- `UNIQUE (lower(name)) WHERE NOT is_solo` ; `UNIQUE (slug)` ; `UNIQUE (solo_owner) WHERE is_solo`.
- CHECK : `is_solo = (solo_owner IS NOT NULL)`.
- Une équipe solo est créée automatiquement, n'a qu'un membre et n'accepte pas d'invitation. Elle sert à toutes les compétitions de son propriétaire.
- Une équipe qui a des résultats est désactivée, jamais supprimée.

**Membership** — `team →`, `user →`, `role` (captain, member), `joined_at`, `left_at?`.
- `UNIQUE (team, user) WHERE left_at IS NULL`.
- `UNIQUE (team) WHERE role = 'captain' AND left_at IS NULL`.
- CHECK `left_at > joined_at`. Clôture par `left_at`, pas de suppression. Le capitaine transfère son rôle avant de partir.
- Un utilisateur peut avoir plusieurs adhésions actives (DEC-019).

**Invitation** — `team →`, `invited_by → User`, `email`, `invitee → User?`, `token_hash`, `status` (pending, accepted, declined, revoked, expired), `expires_at`, `answered_at?`.
- `UNIQUE (token_hash)` ; `UNIQUE (team, lower(email)) WHERE status = 'pending'` ; CHECK `expires_at > created_at`.
- Seul le capitaine invite. Jeton à usage unique, valable 7 jours, stocké en empreinte SHA-256.

### 4.4 competitions

**Competition** — `name`, `slug`, `description`, `format` (jeopardy, tournament), `scope` (local, national, international), `status`, `registration_opens_at`, `registration_closes_at`, `starts_at`, `ends_at`, `min_team_size`, `max_team_size`, `submissions_per_minute` (10), `tiebreak_order` (jsonb), `scoreboard_visibility` (public, participants), `checkin_opens_minutes?` (facultatif), `champion → Registration?`, `champion_published_at?`, `champion_published_by → User?`, `created_by → User`.
- `UNIQUE (slug)` ; CHECK `ends_at > starts_at`, `registration_closes_at <= starts_at`, `1 <= min_team_size <= max_team_size`, `submissions_per_minute > 0`, `champion_published_at` rempli seulement avec `champion`.
- Le champion doit être une inscription de cette compétition (clé composite).

**Registration** (pivot du modèle) — `competition →`, `team →`, `status`, `registered_by → User`, `confirmed_at?`, `checked_in_at?`, `seed?`, `qualification_rank?`.
- `UNIQUE (competition, team)` : **une équipe ne peut pas être inscrite deux fois**. Une inscription retirée est réactivée, pas recréée.
- `UNIQUE (id, competition)` (cible des clés composites).
- `UNIQUE (competition, seed) WHERE seed IS NOT NULL` ; idem `qualification_rank` ; CHECK `seed >= 1`.

**RegistrationMember** (composition figée) — `registration →`, `competition →`, `user →`, `is_captain`, `added_at`, `removed_at?`, `released_at?`, `replacement_reason?`, `replaced_by → RegistrationMember?`, `authorized_by → User?`.
- Créé à la confirmation, à partir des adhésions actives.
- Clé composite `(registration, competition)` → Registration.
- **Un joueur, une seule équipe par compétition :**
  `EXCLUDE USING gist (competition_id WITH =, user_id WITH =, registration_id WITH <>) WHERE (released_at IS NULL)` (extension `btree_gist`). Un joueur retiré d'une composition ne peut donc pas rejoindre une autre équipe de la même compétition.
- `UNIQUE (registration, user) WHERE removed_at IS NULL`.
- `UNIQUE (registration) WHERE is_captain AND removed_at IS NULL`.
- `released_at` est rempli seulement si l'inscription est retirée **avant** le début de la compétition.
- Aucune ligne n'est supprimée ni réécrite : un remplacement pose `removed_at` et ajoute une ligne.
- **C'est la composition, pas l'adhésion, qui ouvre les droits de jeu** : voir PERMISSIONS_MATRIX §2.

### 4.5 tournaments

**Bracket** — `competition →`, `size`, `seeding_method` (random, qualification_rank), `status` (draft, generated, running, finished), `generated_at?`.
- `UNIQUE (competition)` ; CHECK `size IN (8, 16, 32, 64, 128)`.
- Un tableau généré ne se régénère que tant qu'aucun match n'a démarré (suppression des matchs prévus, auditée). Généré après clôture des inscriptions ; la taille ne change plus ensuite. Taille : plus petite puissance de deux ≥ nombre d'inscriptions confirmées (minimum 8, maximum 128). Moins de 8 inscriptions : pas de tableau.

**Phase** — `bracket →`, `number`, `name`, `duration_minutes`, `starts_at?`, `ends_at?`, `status`.
- `UNIQUE (bracket, number)` ; CHECK `number BETWEEN 1 AND 7`, `duration_minutes > 0`, `ends_at > starts_at`.
- Une phase ne démarre que lorsque tous les matchs de la précédente sont validés.

**Match** — `phase →`, `position`, `team_a → Registration?`, `team_b → Registration?`, `winner → Registration?`, `win_reason?` (score, first_solve, solve_count, qualification_rank, playoff, organizer_decision, forfeit, disqualification, bye), `score_a`, `score_b`, `status`, `referee → User?`, `next_match → Match?`, `next_slot?` (A, B), `playoff_of → Match?`, `tiebreak_decisions?` (jsonb, ajout seul), `validated_by → User?`, `validated_at?`, `starts_at?`, `ends_at?`.
- `UNIQUE (phase, position) WHERE playoff_of IS NULL` ; `UNIQUE (playoff_of) WHERE status <> 'cancelled'`.
- CHECK : `team_a <> team_b` ; `winner` vide ou égal à `team_a` ou `team_b` ; `validated` ⇒ `winner` et `validated_at` remplis ; scores ≥ 0.
- Les matchs d'une phase démarrent ensemble (DEC-037).
- Barrage (DEC-037) : le match d'origine reste `pending_validation` ; le barrage (`playoff_of`) est créé `scheduled`, reçoit un lot puis démarre ; son vainqueur est reporté sur le match d'origine (`win_reason = playoff`), qui seul alimente `next_match`.
- Les règles de chaînage, d'enregistrement de la décision, de blocage de la génération et de remplacement d'un barrage annulé ci-dessous sont validées par le Lead le 26/12/2026 (DECISION_LOG §6ter, C4-1, 2, 3, 5, 6).
- Barrages successifs : ils forment une **chaîne**, chaque nouveau barrage ayant pour `playoff_of` le match resté à égalité (origine, puis barrage précédent). L'index unique ci-dessus est ainsi respecté. À la résolution, le vainqueur est reporté sur l'origine et sur les barrages à égalité de la chaîne, avec le même `win_reason` ; leurs scores restent inchangés.
- Plafond : `max_successive_playoffs`, paramètre de **configuration métier**, **valeur à confirmer** (aucune valeur retenue). Il compte les barrages non annulés de la chaîne. Un barrage annulé est remplacé et ne compte pas. Tant que la valeur n'est pas fixée, la génération d'un tableau est refusée (C4-5).
- Plafond atteint sans départage : aucun nouveau barrage ; le match reste `pending_validation` jusqu'à la décision de l'organisateur (`win_reason = organizer_decision`). La décision (vainqueur, motif, auteur, date) est ajoutée à `tiebreak_decisions` du match d'origine et journalisée. Elle vit sur le match parce que l'audit est purgé à 12 mois (DEC-040). Une réouverture ajoute une entrée et n'en efface aucune.
- CHECK : sur un match d'origine, `win_reason = organizer_decision` ⇒ `tiebreak_decisions` non vide. Trigger : la liste ne peut que s'allonger.
- Un barrage créé n'est jamais supprimé.
- Service : les deux équipes et la phase appartiennent à la même compétition (non exprimé en base : Match n'a pas de `competition`) ; l'arbitre a la 2FA active et n'est membre d'aucune des deux équipes.
- Un bye est un match à une équipe, validé à la génération.

**Sanction** — `competition →`, `registration → Registration?`, `user →?`, `match →?`, `kind` (warning, point_penalty, forfeit, disqualification, ban), `reason`, `penalty_points?`, `issued_by →`, `revoked_at?`, `revoked_by →?`, `revoke_reason?`.
- CHECK : au moins une cible ; `reason` non vide ; `point_penalty` ⇒ `penalty_points > 0` ; `point_penalty`, `forfeit`, `disqualification` ⇒ `registration` non nulle.
- Révoquer une pénalité contre-passe sa ligne de points.
- Une sanction se révoque, ne se supprime pas. `ban` vaut pour la compétition ; suspendre un compte passe par `User.is_active`.

**Dispute** — `competition →`, `match →?`, `registration →`, `opened_by →`, `subject`, `description`, `status` (open, under_review, resolved, rejected), `assigned_to → User?`, `resolved_at?`.
- Un litige ouvert sur un match bloque sa validation.

**ArbitrationDecision** (historique, ajout seul) — `dispute →`, `decided_by → User`, `outcome` (upheld, rejected, amended), `justification`, `supersedes → ArbitrationDecision?`, `decided_at`.
- CHECK `justification` non vide ; `UNIQUE (supersedes)`. La décision en vigueur est la dernière ; réviser ajoute une ligne.

### 4.6 challenges

**Challenge** — `competition →`, `title`, `slug`, `category` (web, crypto, forensics, reverse, pwn, osint, stegano, misc), `difficulty` (easy, medium, hard, expert), `points`, `description`, `author →`, `status` (draft, review, published, archived), `needs_instance`, `image_key?`, `resource_profile?`, `internal_port?`, `protocol?` (http, tcp), `published_at?`.
- `UNIQUE (competition, slug)` ; `UNIQUE (competition, lower(title))` ; `UNIQUE (id, competition)`.
- CHECK `points > 0` ; `needs_instance` ⇒ `image_key`, `resource_profile`, `internal_port`, `protocol` non nuls.
- `image_key` et `resource_profile` désignent des entrées de la configuration ; aucune option Docker libre.
- Un challenge qui a une résolution ne change plus de `points` (trigger).

**ChallengeLot** — `phase → Phase`, `playoff_match → Match?`.
- `UNIQUE (phase) WHERE playoff_match IS NULL` ; `UNIQUE (playoff_match) WHERE playoff_match IS NOT NULL`.
- Le lot est figé au démarrage de son premier match. Le lot d'un barrage est attribué après la création du match de barrage.

**LotChallenge** — `lot →`, `challenge →`. `UNIQUE (challenge)` : un challenge n'appartient qu'à un lot, donc un barrage utilise forcément d'autres challenges.

**Flag** — `challenge →`, `kind` (static, dynamic), `value_hmac?`, `key_version?`, `case_sensitive`, `format_hint?`, `is_active`, `created_by →`.
- `UNIQUE (challenge) WHERE is_active`.
- CHECK : static ⇒ `value_hmac` et `key_version` remplis ; dynamic ⇒ `value_hmac` vide.
- Dynamique ⇒ le challenge a `needs_instance` (service). Changer un flag : désactiver l'ancien, créer le nouveau.
- Normalisation avant empreinte : espaces de début et de fin retirés ; minuscules si `case_sensitive` est faux.

**ChallengeFile** — `challenge →`, `storage_key`, `original_name`, `mime_type`, `sha256`, `size_bytes`, `uploaded_by →`. `UNIQUE (challenge, sha256)` ; CHECK `size_bytes > 0` ; taille ≤ 50 Mo (service).

**Hint** (V1 facultative) — `challenge →`, `order`, `content`, `cost`. `UNIQUE (challenge, order)` ; CHECK `order >= 1`, `cost >= 0`.

**Instance** — `challenge →`, `registration →`, `competition →`, `host → ExecutionHost?`, `access_id` (aléa de 128 bits), `container_ref?`, `port?`, `status` (starting, running, stopping, stopped, expired, failed), `flag_hmac?`, `flag_sealed?`, `key_version?`, `flag_revoked_at?`, `started_by →`, `expires_at`, `stopped_at?`.
- Clés composites `(challenge, competition)` et `(registration, competition)`.
- `UNIQUE (registration, challenge) WHERE status IN ('starting','running','stopping')`.
- `UNIQUE (access_id)` ; `UNIQUE (host, container_ref) WHERE container_ref IS NOT NULL`.
- CHECK `expires_at > created_at AND expires_at <= created_at + interval '60 minutes'`.
- Index `(challenge, flag_hmac)` pour détecter le flag d'une autre équipe. `flag_sealed` est effacé quand l'instance quitte `starting` (DEC-027).
- Quota par inscription contrôlé sous verrou de la Registration.
- `starting` et `stopping` ont un délai maximal : au-delà, une tâche passe l'instance en `failed` et ordonne sa destruction.

**ExecutionHost** — `name`, `cert_fingerprint`, `sealing_public_key` (DEC-027), `status` (active, disabled), `capacity`, `last_seen_at?`. `UNIQUE (name)`, `UNIQUE (cert_fingerprint)`.

**AgentCommand** — `host →`, `instance →`, `type` (start, stop), `status` (awaiting_signature, pending, claimed, succeeded, failed, expired), `signed_envelope?`, `envelope_expires_at?`, `claimed_at?`, `lease_expires_at?`, `attempts`, `result?` (jsonb validé), `completed_at?`.
- `UNIQUE (instance, type) WHERE status IN ('awaiting_signature','pending','claimed')`.
- **Ne contient jamais le flag en clair** : l'enveloppe signée porte le flag scellé pour l'hôte (DEC-027).

### 4.7 scoring

**Submission** — `registration →`, `challenge →`, `competition →`, `user →`, `match →?`, `value_hmac`, `key_version`, `is_correct`, `matched_instance → Instance?` (flag d'une autre équipe), `ip_address`, `submitted_at`.
- Clés composites `(registration, competition)` et `(challenge, competition)`.
- `UNIQUE (id, registration, challenge)`.
- `ip_address` est mise à NULL après 6 mois par la purge (DEC-040).
- Index : `(registration, submitted_at)`, `(challenge, is_correct)`.
- La valeur soumise n'est jamais stockée ni journalisée.

**Solve** (le fait) — `registration →`, `challenge →`, `competition →`, `submission →`, `solved_by →`, `match →?`, `solved_at`, `invalidated_at?`, `invalidated_by →?`, `invalidation_reason?`.
- `UNIQUE (registration, challenge)` : **des points une seule fois**, y compris après invalidation.
- `UNIQUE (submission)` ; `UNIQUE (id, registration)`.
- Clé composite `(submission, registration, challenge)` → Submission ; `(registration, competition)` ; `(challenge, competition)`. Une résolution ne peut donc pas mêler deux compétitions.
- CHECK : les trois champs d'invalidation sont tous vides ou tous remplis.
- Trigger : seule la transition « valide → invalidée » est permise ; aucun DELETE.
- Index `(challenge, solved_at)`.

**PointEntry** (le registre, « Points ») — `registration →`, `competition →`, `match →?`, `amount`, `reason` (solve, hint, penalty, bonus, adjustment, reversal), `solve →?`, `hint →?`, `sanction →?`, `reverses → PointEntry?`, `comment`, `created_by →?`, `created_at`.
- `UNIQUE (solve) WHERE reason = 'solve'`.
- `UNIQUE (sanction) WHERE reason = 'penalty'`.
- `UNIQUE (registration, hint) WHERE reason = 'hint'`.
- `UNIQUE (reverses) WHERE reason = 'reversal'`.
- `UNIQUE (id, registration)` ; clés composites `(solve, registration)`, `(reverses, registration)`, `(registration, competition)` : une ligne ne peut pas créditer une autre équipe que celle de sa résolution.
- CHECK par motif :

| reason | Exigences |
|---|---|
| solve | `solve` rempli, `amount > 0` |
| hint | `hint` rempli, `amount <= 0` |
| penalty | `sanction` rempli, `amount < 0` |
| bonus | `amount > 0`, `comment` et `created_by` remplis |
| adjustment | `amount <> 0`, `comment` et `created_by` remplis |
| reversal | `reverses` rempli, `comment` et `created_by` remplis |

- Trigger : une ligne `reversal` a `amount = -(montant de la ligne visée)`, qui n'est pas elle-même une reversal.
- Ajout seul : trigger refusant UPDATE, DELETE et TRUNCATE ; compte applicatif limité à INSERT et SELECT.

**Certificate** — `competition →`, `registration →`, `user →?` (vide : certificat d'équipe), `type` (participation, rank, champion), `verification_code`, `payload` (jsonb : noms, rang, score figés), `issued_by →`, `issued_at`, `revoked_at?`, `revoke_reason?`.
- `UNIQUE (verification_code)` ; `UNIQUE NULLS NOT DISTINCT (registration, user, type) WHERE revoked_at IS NULL`.
- Émis seulement pour une compétition publiée. Le PDF est régénéré à la demande à partir de `payload`.

### 4.8 Index, suppressions, historique et droits indirects

Les clés uniques et les index cités ci-dessus sont complétés par un index sur chaque clé étrangère filtrée par les permissions (`registration`, `competition`, `match`, `author`).

| Entités | Suppression | Historique | Droit hérité de |
|---|---|---|---|
| AuditLog, PointEntry, ArbitrationDecision | jamais (sauf purge d'audit) | ajout seul | compétition ou inscription |
| Solve, Submission, Sanction, Dispute, Certificate, RegistrationMember, Membership | jamais ; état, date de fin ou révocation | colonnes datées | inscription, équipe |
| User, Team, Competition, Registration, Challenge, Flag, ExecutionHost | désactivation, annulation ou archivage | états + audit | propriétaire ou compétition |
| Invitation, MfaRecoveryCode | purge après échéance ; régénération | — | équipe, utilisateur |
| ChallengeFile, Hint, LotChallenge, ChallengeLot, Bracket, Phase, Match | seulement avant publication ou démarrage ; barrages : jamais | audit ; `tiebreak_decisions` | challenge, compétition |
| Instance, AgentCommand | jamais (conteneur détruit, ligne conservée) | états | inscription ; hôte |

## 5. États

| Entité | Transitions autorisées |
|---|---|
| Competition | draft → registration_open → registration_closed → running → finished → published ; draft, registration_open, registration_closed → cancelled |
| Registration | pending → confirmed → [checked_in] ; pending, confirmed → withdrawn (avant le début) ; withdrawn → pending (fenêtre ouverte) ; confirmed, checked_in → forfeit, disqualified |
| Challenge | draft → review → published → archived ; review → draft |
| Instance | starting → running → stopping → stopped ou expired ; starting, running, stopping → failed |
| Match | scheduled → in_progress → pending_validation → validated ; scheduled → validated (bye, forfait) ; in_progress → validated (disqualification) ; scheduled → cancelled ; validated → pending_validation (réouverture par le super administrateur) ; pas d'état `check_in` en V1 (DEC-034) |
| Dispute | open → under_review → resolved ou rejected |
| Invitation | pending → accepted, declined, revoked, expired |
| Bracket | draft → generated → running → finished |
| Phase | scheduled → in_progress → finished |
| AgentCommand | awaiting_signature → pending → claimed → succeeded ou failed ; awaiting_signature, pending → expired ; claimed → pending (bail expiré, 3 essais) |

Les transitions passent par un service, dans une transaction, avec une ligne d'audit.

## 6. Transactions atomiques

**Soumission d'un flag**
1. Contrôles d'accès et fenêtre de jeu ; limite de débit (Redis) avant toute écriture.
2. Calcul de l'empreinte et comparaison en temps constant.
3. Dans une transaction : Submission ; si correcte, Solve avec `ON CONFLICT (registration, challenge) DO NOTHING` ; si le Solve est créé, PointEntry `solve`.
4. Un conflit n'annule pas la Submission : la réponse est « déjà résolu ».
5. Après le commit seulement : mise à jour du classement Redis et diffusion.

**Demande d'instance** — verrou sur l'inscription, quota et capacité, Instance + AgentCommand (`awaiting_signature`) dans la même transaction ; après commit, tâche du signer ; une tâche périodique reprend les oubliées. L'index partiel bloque le double clic.

**Confirmation d'inscription** — verrou sur l'inscription, contrôle de taille, création des RegistrationMember ; l'exclusion rejette un joueur déjà engagé.

**Remplacement** — super administrateur ; verrou ; `removed_at`, nouvelle ligne, capitaine désigné, audit.

**Correction de score** — nouvelle ligne `reversal` ou `adjustment` + audit. Aucune ligne modifiée.

**Invalidation** — Solve marqué + `reversal` de sa ligne (même `match` ; ignorée si déjà contre-passée) + audit, puis recalcul du classement. Une invalidation est irréversible : réparer une erreur passe par un `adjustment`. Elle ne change pas seule un match déjà validé : le super administrateur peut le rouvrir avec motif tant que le match suivant n'a pas démarré.

**Validation de match** — verrou sur le match ; aucun litige ouvert ; scores figés ; vainqueur placé dans `next_match`.

**Décision exceptionnelle de départage** — verrou sur le match d'origine ; plafond atteint ; aucun litige ouvert ; ajout à `tiebreak_decisions`, validation de la chaîne, avancement du vainqueur et audit dans la même transaction.

## 7. Scores et classement

- Score = `SUM(amount)` des PointEntry d'une inscription.
- Score de match = somme des PointEntry de l'inscription portant ce `match`.
- Départage (DEC-021). Match : heure de la première résolution non invalidée, nombre de résolutions, rang de qualification, barrage. Jeopardy : heure à laquelle le score courant a été atteint, soit le plus grand `created_at` des lignes à `amount <> 0` ; en dernier recours (DEC-037) heure de confirmation de l'inscription.
- Au match, deux équipes à score égal sans aucune résolution ne sont départagées que par le rang de qualification ; sans rang, barrage.
- Le « first blood » ignore les résolutions invalidées.

## 8. Comptes de base de données

| Compte | Droits |
|---|---|
| migration (propriétaire des tables) | DDL, utilisé seulement au déploiement |
| application (API, worker) | DML ; INSERT et SELECT seulement sur AuditLog, PointEntry, ArbitrationDecision ; aucun DELETE sur Solve |
| signer (DEC-027) | lire Instance, Challenge, ExecutionHost ; écrire `Instance.flag_hmac, flag_sealed, key_version` et `AgentCommand.signed_envelope, envelope_expires_at, status` |
| passerelle agent | lire AgentCommand et ExecutionHost ; écrire par colonne le bail et le résultat de la commande, `Instance.status, container_ref, port, stopped_at`, `ExecutionHost.last_seen_at` ; INSERT sur AuditLog ; **aucun** droit d'écriture sur les flags et enveloppes |
| purge (DEC-040) | mettre à NULL les IP et supprimer les lignes d'audit échues ; les triggers ne l'autorisent qu'à lui, au-delà des durées |
| sauvegarde | lecture seule |

Les triggers ne protègent pas contre le propriétaire : d'où la séparation des comptes et la copie hors serveur.

## 9. Notes d'implémentation

- Les clés composites, l'exclusion et les triggers ne sont pas exprimables entièrement par l'ORM : ils passeront par des migrations SQL explicites et relues. Chaque contrainte rejetée doit être traduite en erreur métier par le service, et les entités de résultats sont en lecture seule dans l'admin Django (sinon une contrainte SQL produit une erreur 500).
- Modèle User personnalisé obligatoire **avant la première migration** (T023 avant tout `migrate`).

**Garanties seulement applicatives, chacune à tester :** droit de jouer un challenge ; cohérence des équipes, de la phase et du lot d'un match avec la compétition ; arbitre non membre ; quota d'instances ; conflits d'intérêts. Le propriétaire des tables contourne les triggers. Une anonymisation doit aussi traiter `Certificate.payload`.

## 10. Vérifications à écrire avec le code

| ID | Vérification |
|---|---|
| DB-T01 | Base vide : les migrations s'appliquent sans reste |
| DB-T02 | « Les Lions » puis « les lions » : refusé |
| DB-T03 | Tableau de 12 refusé ; 8 et 128 acceptés |
| DB-T04 | Même équipe inscrite deux fois : refusé |
| DB-T05 | Même joueur dans deux équipes d'une compétition, y compris après retrait : refusé |
| DB-T06 | Deux soumissions correctes simultanées : un Solve, une ligne de points |
| DB-T07 | UPDATE ou DELETE sur PointEntry et AuditLog : refusé |
| DB-T08 | Solve ou Instance mêlant deux compétitions : refusé |
| DB-T09 | Deux reversals de la même ligne : refusé |
| DB-T10 | Barrage avec un challenge déjà dans un lot : refusé |
| DB-T11 | Compte passerelle : écriture de `flag_hmac` ou `signed_envelope` refusée |
| DB-T12 | Purge avant échéance ou par le compte application : refusée |
| DB-T13 | Deux demandes d'instance simultanées au quota : une seule acceptée |
| DB-T14 | Barrages successifs : chaîne acceptée ; au plafond, aucun barrage de plus ; aucun barrage supprimable |
| DB-T15 | Décision exceptionnelle sans motif refusée ; entrée de `tiebreak_decisions` non modifiable et non effaçable |

## 11. Historique

| Version | Date | Description |
|---|---|---|
| 1.0 | 26/12/2026 | Schéma logique initial (archivé) |
| 2.0 | 26/12/2026 | Modèle unique selon DEC-014 à DEC-025 |
| 3.0 | 26/12/2026 | Champs de session, scellement des flags, barrage, comptes signer et purge, états complétés ; toujours 28 entités |
| 3.1 | 26/12/2026 | Validation de DEC-027 à DEC-040 ; barrages chaînés, plafond configurable, décision exceptionnelle (DEC-037) ; règles SA (DEC-030) ; toujours 28 entités |
| 3.2 | 26/12/2026 | Validation par le Lead de la conception de détail (DECISION_LOG §6ter) ; aucun changement de modèle |
