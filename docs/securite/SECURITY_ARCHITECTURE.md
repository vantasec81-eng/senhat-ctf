# SECURITY_ARCHITECTURE

# SENHAT CTF Championship — Architecture de sécurité

| Information | Valeur |
|---|---|
| Version | 3.2 |
| Date | 26 décembre 2026 |
| Responsable du pilotage | Lead |
| Statut | Exigences de référence. **Aucun contrôle n'est implémenté ni testé** |

Liés : ARCHITECTURE.md, AGENT_PROTOCOL.md, PERMISSIONS_MATRIX.md, DATABASE_SCHEMA.md.
Les mentions « DEC-027 » à « DEC-040 » renvoient aux décisions validées le 26/12/2026 (DECISION_LOG §6bis). Une décision validée n'est pas un contrôle réalisé ni prouvé.

---

## 1. Objectif

Permettre à des participants de résoudre des challenges sans qu'un challenge, un participant ou un attaquant compromette la plateforme, les données, les comptes privilégiés, les autres équipes ou l'infrastructure.

## 2. Objectifs de sécurité

Confidentialité, intégrité (surtout des scores), disponibilité pendant les événements, isolation des challenges, traçabilité, authentification, autorisation.

## 3. Modèle de menace

**Attaquants :** participant tricheur ; participant visant une autre équipe ; utilisateur cherchant à élever ses privilèges ; attaquant externe ; challenge ou image malveillants ; compte organisateur ou créateur compromis ; perturbateur.

| Menace | Protection | § |
|---|---|---|
| Injection SQL, XSS, CSRF | ORM, échappement, CSP, jeton CSRF | 5, 6, 7 |
| IDOR, élévation de privilèges | matrice, filtrage par objet | 6 |
| Force brute, vol de compte | limites, Argon2, 2FA | 7 |
| Évasion de conteneur | hôte séparé, durcissement, gVisor (DEC-035) | 10 |
| Accès à l'instance d'une autre équipe | réseau par instance, identifiant d'accès | 10.5 |
| Rebond vers la plateforme | protocole agent | 4 |
| SSRF, métadonnées cloud | pare-feu, aucune requête vers une adresse fournie | 4, 10.4 |
| Partage de flags | flags dynamiques, alertes | 11 |
| Manipulation du score | contraintes, registre en ajout seul | 12 |
| Fork bomb, abus CPU/RAM/disque | quotas | 10.2 |
| Fichiers malveillants | contrôles, stockage isolé | 13 |
| Falsification des traces | audit en ajout seul, copie hors serveur | 15 |
| Déni de service | limites par IP, compte, inscription | 9 |

## 4. Réseau et communication entre serveurs

| Zone | Contenu | Accès entrant |
|---|---|---|
| Public | Nginx `:443`, passerelle d'instances | Internet |
| Agent | Nginx `:8443` | IP de l'hôte challenges seulement |
| Application | Next.js, Django, Celery | depuis Nginx |
| Données | PostgreSQL, Redis | depuis l'application seulement |
| Instances | réseaux Docker par instance | passerelle d'instances seulement |
| Administration | SSH, admin Django | VPN ou liste d'IP |

- La liaison entre serveurs suit **AGENT_PROTOCOL.md** (DEC-015) : connexions initiées par l'agent, mTLS, commandes signées à usage unique, résultats non fiables. L'agent n'a ni Redis ni PostgreSQL.
- L'hôte challenges ne détient aucun secret maître : seulement son certificat, la clé publique de signature et sa propre clé de descellement (DEC-027).
- La plateforme ne fait jamais de requête vers une adresse fournie par une instance, un agent ou un utilisateur.

## 5. Frontend

Aucun secret dans le code ou les variables publiques ; contenu des utilisateurs (descriptions, litiges) rendu en Markdown assaini ; CSP sans script en ligne ; `frame-ancestors 'none'` ; HSTS ; pas d'information sensible dans les URL ; aucune décision d'autorisation.

## 6. Backend et autorisations

- Production : `DEBUG=False`, `ALLOWED_HOSTS` strict, secrets hors dépôt, erreurs sans détail interne.
- Validation stricte des types, tailles et champs ; champs inattendus refusés ; pas de SQL concaténé.
- **Autorisation :** PERMISSIONS_MATRIX.md est la référence. Refus par défaut, filtrage par objet, 404 sur la ressource d'autrui.

## 7. Authentification (DEC-016, DEC-017)

### 7.1 Comptes et mots de passe
Identifiant : e-mail. Argon2. Longueur minimale 12 (DEC-030) ; mots de passe courants refusés (exigence de conception). E-mail vérifié avant toute inscription à une compétition (DEC-030).

### 7.2 Double authentification
TOTP. **Obligatoire** pour SA, OR, CR et toute personne affectée comme arbitre ; facultative sinon. Sans 2FA active, un compte privilégié n'accède qu'à l'activation de sa 2FA. Secret chiffré (clé hors base) ; 10 codes de secours à usage unique, hachés. Un code TOTP déjà utilisé est refusé (`mfa_last_used_step`).

### 7.3 Sessions
Sessions côté serveur ; cookie `__Host-`, `HttpOnly`, `Secure`, `SameSite=Lax` ; jeton CSRF sur toute écriture ; même origine, donc CORS fermé. Identifiant renouvelé à la connexion et à la validation 2FA.

| | Inactivité | Durée absolue |
|---|---|---|
| Participant (DEC-030) | 12 h | 24 h |
| Privilégié (DEC-030) | 30 min | 8 h |

**Révocation immédiate :** déconnexion, changement de mot de passe, réinitialisation, changement de rôle, désactivation, par incrément de `User.session_version` inclus dans l'empreinte de session. Les WebSocket associés sont fermés. Action sensible (rôle, 2FA, remplacement, ajustement) : nouvelle saisie du code 2FA si la dernière date de plus de 10 minutes (DEC-030).

### 7.4 Récupération
Réinitialisation : lien à usage unique valable 1 h, réponse identique que le compte existe ou non, ne désactive pas la 2FA. Perte de la 2FA : code de secours ; sinon réinitialisation par un SA après vérification d'identité, auditée. Il faut **au moins deux comptes SA** actifs (DEC-030, §7.6). Les liens de vérification et de réinitialisation sont des jetons signés à durée limitée.

### 7.5 Limites
Connexion : 5 essais par minute (DEC-030), comptés par compte et par IP, puis ralentissement progressif. La limite est **appliquée côté serveur** (Django avec compteurs Redis, complétés par la limite Nginx) ; un contrôle dans le frontend n'est qu'un confort et ne compte pas. Inscription, réinitialisation, 2FA : limitées. Réponses ne révélant pas l'existence d'un compte. Redis indisponible : connexion, inscription et réinitialisation refusées (503).

### 7.6 Comptes super administrateurs (DEC-030)

**Exigences validées :**
- Comptes **nominatifs et distincts**, un par personne ; **partage interdit**. La base garantit des adresses uniques, pas l'usage personnel : c'est aussi une règle d'exploitation.
- Au moins deux comptes SA actifs. Une opération qui en laisserait moins de deux (changement de rôle, désactivation, anonymisation) est refusée.
- 2FA obligatoire (DEC-017).
- Récupération contrôlée, tracée et auditée ; procédure d'urgence documentée ; toute récupération ou révocation laisse une ligne d'audit.

**Procédure de récupération (validé par le Lead le 26/12/2026, DECISION_LOG §6ter, C4-9 ; à éprouver en T029 et T031) :**

| Situation | Procédure | Trace d'audit |
|---|---|---|
| Mot de passe oublié | lien à usage unique (§7.4) ; la 2FA reste exigée ; sessions révoquées | demande et réinitialisation |
| Perte du second facteur, code de secours disponible | connexion par code de secours, puis régénération | usage du code, régénération |
| Perte du second facteur sans code de secours | un **autre** SA vérifie l'identité hors bande, ressaisit sa 2FA, indique le motif et réinitialise ; jamais soi-même | motif, auteur, cible, révocation des sessions |

**Procédure d'urgence (plus aucun SA ne peut se connecter ; validé par le Lead le 26/12/2026, DECISION_LOG §6ter, C4-8 ; non éprouvée) :**
1. Le responsable technique (le Lead) constate la perte d'accès et note la date et le motif.
2. Depuis le serveur plateforme, par l'accès d'administration (§4 : VPN ou liste d'IP, SSH par clé), il lance une commande de gestion dédiée. Aucune route HTTP ne fait cette opération.
3. La commande réinitialise les facteurs d'un compte SA **nominatif existant** ou en crée un nouveau, révoque les sessions, envoie un lien de définition du mot de passe et impose l'activation de la 2FA à la première connexion. Elle n'affiche ni ne fixe de mot de passe.
4. Elle écrit une ligne d'audit (acteur système, libellé de l'opérateur, motif) ; les autres SA sont prévenus.
5. L'incident est documenté et les accès revus.

À préciser avant production : la personne suppléante qui détient l'accès au serveur, et la conservation hors ligne des codes de secours.

## 8. PostgreSQL

Aucune exposition Internet ; comptes séparés migration / application / passerelle agent / sauvegarde (DATABASE_SCHEMA.md §8) ; connexions chiffrées si elles quittent la machine ; migrations relues ; contraintes d'intégrité en base.

## 9. Redis, Celery, débit

Redis interne seulement, authentifié, ACL, commandes dangereuses désactivées. Celery : sérialisation JSON uniquement, tâches connues, aucune commande système construite à partir d'un message. Soumissions : 10 par minute et par inscription, **refus si Redis est indisponible**. Quota d'instances actives par inscription (3, DEC-035), contrôlé sous verrou de l'inscription. Limite par IP dans Nginx ; protection réseau contre le DDoS à préciser avec l'hébergeur.

## 10. Isolation des challenges

Les challenges sont volontairement vulnérables. **Des conteneurs partagent le noyau de l'hôte : Docker seul n'est pas une frontière de sécurité absolue.** La garantie repose sur plusieurs couches, la dernière étant un hôte séparé, sans secret, reconstructible.

### 10.1 Obligatoire pour toute instance, sans exception

| Mesure | Menace |
|---|---|
| Aucun `--privileged`, aucun `--pid/--net/--ipc=host`, aucun périphérique hôte | évasion |
| `cap-drop=ALL` ; ajout seulement par profil relu | évasion |
| `no-new-privileges` | élévation |
| Utilisateur non root ; `userns-remap` ou Docker rootless | évasion |
| Profils seccomp et AppArmor versionnés | appels noyau |
| Racine en lecture seule, `tmpfs` bornés | persistance |
| Aucun montage de l'hôte ni du socket Docker | prise de contrôle |
| Image désignée par digest, présente dans la liste blanche | image malveillante |

### 10.2 Ressources
CPU, mémoire (swap désactivé), `pids-limit` (fork bombs), taille des `tmpfs`, rotation des journaux de conteneur, `ulimit`, durée de vie 60 min au plus, partition disque Docker séparée, capacité maximale par hôte. Valeurs par profil dans la configuration de l'agent.

### 10.3 Hôte et agent
L'agent pilote Docker : **il équivaut à root sur son hôte**. Hôte dédié, à jour, sans autre service, sans secret de la plateforme, reconstruit entre deux compétitions ; API Docker non exposée sur le réseau ; SSH par clé via VPN.

### 10.4 Réseau
Un réseau `internal` par instance, avec un pool d'adresses dimensionné (le pool Docker par défaut est insuffisant) ; aucune sortie Internet ; aucun trafic entre réseaux d'instances. Le pare-feu de l'hôte bloque, depuis ces réseaux, l'hôte lui-même, `169.254.169.254` et toutes les plages privées, dont la plateforme. Aucun port de conteneur publié directement sur Internet.

### 10.5 Accès aux instances
Seule la passerelle d'instances est exposée. Chaque instance a un `access_id` aléatoire de 128 bits : sous-domaine HTTPS pour le web, TLS avec SNI pour le TCP. La plateforme ne le communique qu'aux membres de la composition. La passerelle tient sa table de routage de l'agent local. Les instances utilisent un **domaine distinct** de celui de la plateforme (cookies et `SameSite`), avec son propre certificat générique (DEC-035).
**Risque résiduel :** c'est un secret porteur ; qui le connaît peut se connecter. SSH brut et UDP sont hors V1 (DEC-035).

### 10.6 Images
Liste blanche en configuration (DEC-010), digest obligatoire, construction dans la CI. **Critère d'analyse :** les failles voulues du challenge ne bloquent pas ; un secret dans une couche ou une faille de l'image de base permettant de sortir du conteneur bloque. Sources et solutions des challenges dans un dépôt à accès restreint.

### 10.7 Isolation plus forte
- **DEC-035 :** gVisor (`runsc`) par défaut pour les profils exécutant du code arbitraire (pwn, reverse dynamique), à valider par prototype (compatibilité et performance).
- **Micro-VM obligatoire** pour tout challenge visant le noyau, exigeant root réel ou des capacités larges. Faute de micro-VM, ces challenges sont **exclus de la V1** (DEC-035).

### 10.8 Vérification avant ouverture
En préproduction sur deux serveurs (T063, T106) : montages, privilèges, limites (dont fork bomb), absence de route vers l'hôte, les métadonnées, la plateforme et les autres instances, destruction à expiration. Tests d'évasion uniquement en laboratoire autorisé.

## 11. Flags (DEC-022 ; génération et transport : DEC-027)

### 11.1 Règles validées
- Jamais en clair en base, journaux, réponses d'API ou messages d'erreur. Un flag statique est saisi puis immédiatement transformé en empreinte.
- Un seul flag actif par challenge. Empreinte HMAC-SHA256 avec clé dédiée et versionnée, comparaison en temps constant.

### 11.2 Architecture recommandée (DEC-027)

```mermaid
flowchart LR
  API[API Django : K_verify] -->|Instance + commande à signer| DB[(PostgreSQL)]
  API -->|tâche| S[Signer interne : K_verify, K_sign]
  S -->|flag_hmac, enveloppe signée avec flag scellé| DB
  DB --> G[Passerelle agent : aucun secret de flag]
  A[Agent : clé privée X25519, K_sign publique] -->|mTLS sortant| G
  A -->|tmpfs| C[Conteneur : son seul flag]
```

| Secret | Où il réside | Qui l'utilise | Rotation |
|---|---|---|---|
| `K_verify` (HMAC de vérification) | API et signer | empreinte des soumissions et des flags | une version par compétition ; anciennes conservées jusqu'à l'archivage |
| `K_sign` (Ed25519 privée) | signer seul | signature des commandes | deux clés publiques acceptées pendant la transition |
| Clé privée de descellement (X25519) | hôte challenges seul | lecture des flags de ses propres instances | à chaque reconstruction de l'hôte |
| Flag dynamique en clair | mémoire du signer, de l'agent ; `tmpfs` du conteneur | le challenge | un par instance |
| Clé de dérivation | **n'existe plus** | — | — |

- **Circulation :** la base et la passerelle ne voient que `flag_hmac` et `flag_sealed`. L'agent reçoit le flag scellé dans une enveloppe signée (AGENT_PROTOCOL §4).
- **Authentification :** joueur par session ; agent par mTLS ; commandes par signature, usage unique, hôte destinataire, expiration 120 s (anti-rejeu).
- **Isolation :** un flag, une instance, un réseau ; un challenge compromis ne lit que son propre flag et n'a aucune route vers l'agent ni la plateforme.
- **Vérification :** l'empreinte de la soumission est calculée pour chaque version de clé active puis comparée aux instances **de la même inscription et du même challenge**, même expirées, non révoquées. Sinon, une recherche par `(challenge, flag_hmac)` détecte le flag d'une autre équipe : réponse identique à un flag faux, alerte à l'arbitre.
- **Révocation :** `flag_revoked_at` sur les instances touchées ; hôte `disabled` puis certificat révoqué ; incident sur l'hôte : révoquer les flags de ses instances et revoir les résolutions.
- **Traçabilité :** `command_id` et `instance_id` dans les journaux des deux côtés ; audit des révocations, rotations et changements d'hôte.
- **Confinement :** API compromise : `K_verify` et base, donc fausses résolutions possibles par écriture directe, mais aucune commande signée. Signer compromis : toutes les commandes et les nouveaux flags. Passerelle : déni de service et états mensongers. Hôte : ses instances seulement.

### 11.3 Architectures comparées

| Option | Avantages | Risques | Coût d'exploitation |
|---|---|---|---|
| A. Dérivation HMAC dans la passerelle agent (état antérieur) | rien à stocker, simple | clé maîtresse dans un processus joignable par l'hôte hostile | faible |
| B. Dérivation dans un worker, flag remis à la passerelle | clé hors de la passerelle | flag en clair chez la passerelle, stockage ou file à protéger | faible |
| C. Service de dérivation ou coffre (Transit/KMS) | clé non extractible, journal d'usage | une passerelle compromise garde un oracle ; service critique de plus | élevé |
| **D. Flag aléatoire, scellé pour l'hôte, signer interne (recommandé)** | aucun secret maître de dérivation ; passerelle sans secret | gestion d'une paire de clés par hôte ; `flag_sealed` à effacer après démarrage | faible à moyen |

DEC-027 retient l'option D. Si la preuve de concept échoue, un repli (option C ou B) exige une nouvelle décision écrite du Lead. L'option A n'est pas recommandée.

### 11.4 Preuve de concept obligatoire (T126) et limites
Tant que T126 n'a pas réussi, les flags dynamiques **ne doivent pas servir en compétition réelle**. Critères : (1) enveloppe altérée, rejouée, expirée ou destinée à un autre hôte refusée ; (2) passerelle sans clé, export de la base et journaux sans flag témoin ; (3) droits par colonne refusant l'écriture de `flag_hmac` par la passerelle ; (4) rotation de `K_verify` et `K_sign` sans perte ; (5) révocation effective ; (6) challenge piégé ne lisant ni le flag voisin ni l'agent ; (7) délai de démarrage mesuré. `flag_sealed` est effacé dès que l'instance quitte `starting`.

Flag statique : partageable entre équipes ; en tournoi, préférer le dynamique.

## 12. Scores et classements

Calcul côté serveur uniquement ; une transaction pour Submission, Solve et PointEntry ; unicité en base ; registre en ajout seul ; correction par contre-passation motivée ; invalidation tracée (DEC-024). Synchronisation NTP des deux serveurs : le départage repose sur l'heure.

## 13. Fichiers

50 Mo au plus ; nom généré côté serveur ; type réel vérifié ; stockage hors de toute arborescence exécutable ; téléchargement par lien signé de courte durée, sur un domaine distinct, en pièce jointe ; SHA-256 enregistré ; antivirus lorsque c'est possible (les fichiers de challenges peuvent le déclencher volontairement).

## 14. WebSocket

WSS ; vérification de l'origine ; session obligatoire sauf canal public de classement ; autorisation à chaque abonnement ; aucun message entrant autre que l'abonnement et le maintien ; limites de connexions et de débit ; fermeture à l'expiration ou à la révocation. Canaux : PERMISSIONS_MATRIX.md §5.

## 15. Journalisation, audit et données personnelles

### 15.1 Événements
Connexions, échecs, 2FA, rôles, comptes, compétitions, inscriptions, remplacements, instances, soumissions (sans valeur), résolutions, points, invalidations, matchs, sanctions, litiges, champion, certificats, hôtes et commandes agent, actions d'administration.

AuditLog en ajout seul (trigger et droits), sans secrets, avec identifiant de corrélation, horloge synchronisée ; `changes` contient des identifiants plutôt que des données personnelles. Copie quotidienne hors du serveur ; export SIEM en V2.

### 15.2 Cadre applicable (à vérifier, aucune conformité certifiée)
- **Exigence identifiée :** loi sénégalaise n° 2008-12 du 25 janvier 2008 sur la protection des données à caractère personnel ; autorité : Commission de protection des Données Personnelles (CDP). Elle prévoit des formalités préalables (déclaration ou autorisation), des droits d'information, d'accès, d'opposition, de rectification et de suppression, des obligations de sécurité et un encadrement des transferts hors du Sénégal.
- **Source :** recherche web du 26/12/2026 sur des sources secondaires ; le texte officiel n'a pas été relu. Une réforme était annoncée comme non adoptée à cette date.
- **À vérifier avant toute ouverture (T128) :** texte en vigueur, formalité exacte, mineurs et consentement parental, transfert en cas d'hébergement hors du Sénégal, mentions d'information, procédure en cas de violation.
- **À désigner :** le **responsable de traitement** (personne ou institution qui porte le projet). Il n'est pas connu ; le Lead porte le pilotage, ce qui n'en fait pas automatiquement le responsable légal.
- **Hypothèse :** aucune donnée sensible (santé, biométrie, etc.) n'est collectée.

### 15.3 Inventaire et conservation (durées : DEC-040)

| Donnée | Finalité | Accès | Conservation | Fin de conservation |
|---|---|---|---|---|
| E-mail, nom d'utilisateur, nom affiché, pays | compte, contact | titulaire, SA | tant que le compte vit ; inactif 24 mois | anonymisation |
| Mot de passe (haché), secret 2FA (chiffré), codes de secours | authentification | aucun humain | durée du compte | effacement |
| Adresses IP (audit, soumissions, sessions, Nginx) | sécurité, triche | SA (masquée à l'organisateur) | 6 mois | mise à NULL ou rotation |
| Journal d'audit | traçabilité | SA ; organisateur sur ses compétitions | 12 mois après la compétition | suppression par la purge |
| Équipes, inscriptions, résolutions, scores | résultats officiels | selon la matrice | durée du projet | noms remplacés à l'anonymisation |
| Litiges, sanctions, motifs | arbitrage | parties, arbitre, organisateur, SA | 24 mois | texte effacé |
| Invitations (e-mail invité) | rejoindre une équipe | capitaine | 30 jours après expiration ou réponse | suppression |
| Certificats (nom figé) | preuve, vérification publique | titulaire, organisateur ; code public | 5 ans | révocation et effacement du nom |
| Sauvegardes | reprise | responsable technique | 6 mois au plus | destruction par rotation |

### 15.4 Droits des participants et procédures
- **Information :** notice de confidentialité à l'inscription (finalités, durées, contact).
- **Accès et portabilité :** `GET /api/v1/auth/me/export/`. **Rectification :** profil. **Opposition et suppression :** `POST /api/v1/auth/me/deletion-request/`, traitée par un SA sous 30 jours.
- **Anonymisation :** le compte est désactivé ; e-mail, noms, pays, secrets remplacés ou effacés ; l'UUID et les résultats restent. Pendant une compétition en cours, elle attend sa fin. Les sauvegardes expirent par rotation ; après restauration, les anonymisations postérieures sont rejouées.
- **Purge :** compte de base dédié (DATABASE_SCHEMA §8), tâche planifiée et auditée ; seule exception à l'ajout seul.
- **Accès administratifs :** nominatifs, avec 2FA, audités ; aucun accès direct à la base hors maintenance consignée.

### 15.5 Responsabilités
Pilotage, sécurité, purge et réponse aux demandes : le Lead. Implémentation : T127. Vérification juridique : T128. Responsable de traitement : à désigner.

## 16. Capacité, disponibilité, sauvegardes et reprise (DEC-039)

**Objectifs de conception initiaux (DEC-039), et non des garanties de performance. Rien n'a été mesuré.**

### 16.1 Capacité cible du premier palier

| Indicateur | Objectif |
|---|---|
| Comptes | 1 000 |
| Équipes par compétition | 64 (le modèle en accepte 128) |
| Participants simultanés | 250 |
| Connexions WebSocket | 400 |
| Requêtes API | 30/s soutenues, 100/s en pointe |
| Soumissions | 10/s en pointe |
| Instances actives | 150 |
| Latence | p95 < 500 ms ; classement < 1 s après une résolution |

Moyens supposés, à calibrer (T105) : serveur plateforme 8 vCPU, 16 Go, 200 Go SSD ; hôte challenges 16 vCPU, 64 Go, 300 Go SSD ; profil par défaut 0,25 vCPU et 256 Mo. 64 équipes × 3 instances = 192 demandes possibles : au-delà de la capacité déclarée, la demande est refusée (`NO_CAPACITY`). 128 équipes exigent un second hôte et un test de charge.

### 16.2 Disponibilité et reprise

| Objectif | Hors compétition | Pendant une compétition |
|---|---|---|
| Disponibilité | 95 % par mois, sans astreinte | 99 % de la fenêtre, **hors perte d'un serveur** |
| RPO (données perdues au plus) | 24 h | 5 min |
| RTO plateforme | 24 h | 1 h |
| RTO hôte challenges (aucune donnée à restaurer) | 24 h | 30 min |

La perte d'un serveur pendant un événement ne permet pas de tenir 99 % : la compétition est suspendue et son échéance prolongée.

### 16.3 Sauvegardes

| Élément | Fréquence | Conservation |
|---|---|---|
| PostgreSQL complet | quotidienne | 7 quotidiennes, 4 hebdomadaires, 6 mensuelles |
| Journaux WAL | en continu pendant un événement (`archive_timeout` 5 min) | 14 jours |
| Fichiers de challenges | quotidienne | comme la base |
| Configuration et clés | à chaque changement, chiffrées **séparément** | versions des compétitions non archivées |

Copies chiffrées sur un troisième emplacement, avec un compte qui ne peut pas les effacer depuis la plateforme.

### 16.4 Restauration
1. Déclarer l'incident, suspendre l'accès, noter l'heure. 2. Préparer un serveur à partir de la configuration versionnée. 3. Restaurer les clés. 4. Restaurer la base (complète puis WAL jusqu'au dernier point sain) et les fichiers. 5. Rejouer les anonymisations. 6. Reconstruire Redis. 7. Vérifier scores, comptes d'administration, connexion de l'agent. 8. Détruire les instances orphelines. 9. Prolonger les échéances, informer, rédiger le retour d'expérience.

### 16.5 Vérification et limites
Restauration d'essai mensuelle et avant chaque événement, durée mesurée (T109) ; alerte si une sauvegarde ou l'archivage WAL échoue. Moyens nécessaires : stockage hors site, configuration reproductible, surveillance, deux personnes capables de restaurer. **Limites sans redondance :** serveur plateforme et PostgreSQL sont des points de défaillance uniques ; aucune bascule automatique.

## 17. Secrets et DevSecOps

| Secret | Détenteur |
|---|---|
| `SECRET_KEY` | plateforme (API, worker) |
| `K_verify` | API et signer |
| Clé privée de signature des commandes | signer seul (DEC-027) |
| Clé privée de descellement des flags | hôte challenges (DEC-027) |
| Clé de chiffrement 2FA | API |
| Autorité de certification agent | hors des deux serveurs |
| Certificat de l'agent | hôte challenges |
| Mots de passe PostgreSQL (un par compte), Redis, SMTP ; clé des liens de fichiers | plateforme, chaque processus ne recevant que les siens |
| Clé de chiffrement des sauvegardes | Le Lead, copie hors ligne |

Jamais dans Git ; séparés par environnement ; rotation ; secret exposé : révoquer d'abord. Les contrôles automatisés sont dans DEVSECOPS_PLAN.md.

## 18. Vulnérabilités

Critique : bloque la livraison. Élevée : bloque sauf exception écrite et datée. Moyenne : planifiée. Faible : selon priorité. Chaque entrée a identifiant, gravité, composant, responsable, statut, preuve de correction.

## 19. Tests de sécurité

Applicatifs : permissions et IDOR (matrice), injections, XSS, CSRF, sessions, 2FA, concurrence des scores, fichiers. Infrastructure : ports, segmentation, TLS, accès aux données. Docker : §10.8. Agent : AGENT_PROTOCOL.md §10.

## 20. Incidents

Détecter, qualifier, isoler, préserver les preuves, corriger, restaurer, vérifier, documenter, tirer les leçons. **Hôte challenges suspect :** désactiver l'hôte, couper son réseau, conserver une image disque, reconstruire, révoquer son certificat, revoir les résolutions.

## 21. Responsabilités

| Domaine | Responsable |
|---|---|
| Exigences, infrastructure, hôte challenges, secrets, surveillance, incidents | Lead |
| Sécurité du code backend et frontend | l'auteur de la tâche, relu par l'autre développeur |

## 22. Limites connues

Pas de redondance ; `access_id` partageable ; agent root sur son hôte ; noyau partagé entre conteneurs ; capacité non mesurée ; aucune de ces mesures n'est encore vérifiée.

Risques résiduels à garder à l'esprit : un hôte des challenges compromis atteint ses flags et ses résultats ; une API compromise permet d'écrire de fausses résolutions ; les flags statiques sont partageables ; la résistance au déni de service dépend de l'hébergeur ; les obligations légales ne sont pas vérifiées ; le partage d'un compte super administrateur ne peut pas être empêché techniquement ; la commande d'urgence donne la main à qui accède au serveur plateforme.
