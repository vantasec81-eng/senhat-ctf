# AGENT_PROTOCOL — Liaison plateforme / serveur de challenges

**Version :** 2.1 · **Date :** 26 décembre 2026 · **Décisions :** DEC-015 (validée), DEC-027 (validée ; preuve de concept T126 à faire) · **Statut :** conception de référence, non implémentée, à éprouver par prototype (T053, T119)

## 1. Choix et alternatives

| Option | Verdict |
|---|---|
| Agent worker Celery sur le Redis de la plateforme (PDF) | **Rejetée** : un hôte compromis tient des identifiants vers Redis (cache, classement, limite de débit) |
| Second Redis réservé à la file | Écartée : expose encore le protocole Redis et les mécanismes Celery à un hôte hostile |
| Broker de messages dédié | Écartée : composant de plus à exploiter |
| La plateforme appelle une API de l'agent | Écartée : aucune route vers la plateforme, mais une API de commande à l'écoute sur l'hôte le plus exposé |
| **L'agent interroge une API dédiée (mTLS + commandes signées)** | **Retenue** |

Conséquence assumée : l'hôte challenges a **une** route vers la plateforme, vers le port 8443. Les conteneurs, eux, n'en ont aucune.

## 2. Transport

- HTTPS (TLS 1.3) sur une écoute Nginx dédiée `:8443`, distincte du `:443` public.
- Pare-feu : `:8443` n'accepte que l'IP de l'hôte challenges ; aucun autre flux de cet hôte vers la plateforme.
- mTLS avec une autorité de certification privée ; un certificat par hôte, durée courte (90 jours, valeur de conception non couverte par une décision).
- La passerelle n'écoute que sur une socket locale accessible à Nginx. Nginx efface tout en-tête d'identité venant du client puis transmet l'empreinte du certificat vérifié ; la passerelle la compare à `ExecutionHost.cert_fingerprint` et vérifie `status = active`.
- Seules les routes `/agent/v1/` existent sur cette écoute ; elles n'existent pas sur `:443`.

## 3. Routes

| Méthode | Route | Rôle | Permission |
|---|---|---|---|
| POST | `/agent/v1/commands/claim` | Attente longue (25 s au plus), renvoie jusqu'à N commandes | P-AGT |
| POST | `/agent/v1/commands/{id}/result` | Résultat d'une commande | P-AGT |
| POST | `/agent/v1/heartbeat` | Capacité et inventaire des instances ; réponse : instances à détruire | P-AGT |

La réclamation utilise `SELECT ... FOR UPDATE SKIP LOCKED` et un bail. Un bail expiré rend la commande réclamable (3 essais au plus).

## 4. Commande

Enveloppe signée JWS, algorithme `EdDSA` (Ed25519). La signature est produite **par le worker interne « signer »** à la création de la commande (DEC-027) ; la passerelle relaie l'enveloppe sans pouvoir la modifier. L'agent ne détient que la clé **publique** de signature.

| Champ | Contenu |
|---|---|
| `v` | version du protocole (1) |
| `command_id` | UUID, usage unique |
| `host_id` | hôte destinataire |
| `type` | `start` ou `stop` (aucun autre) |
| `instance_id`, `access_id` | identifiants |
| `issued_at`, `expires_at` | validité 120 s à partir de la signature ; non réclamée à temps, la commande passe `expired` et l'instance `failed` |
| `params` (start) | `image_key`, `resource_profile`, `internal_port`, `protocol`, `ttl_seconds` (≤ 3600), `flag_sealed?` |

**Interdits dans une commande :** nom ou digest d'image libre, option Docker, ligne de commande, volume, variable d'environnement arbitraire, adresse réseau.

### 4.1 Flag dynamique (DEC-027)

1. L'API crée Instance (`starting`) et AgentCommand (`awaiting_signature`) dans la même transaction, puis publie une tâche dans la file Celery interne.
2. Le **signer** (worker sans écoute réseau) tire 128 bits aléatoires (CSPRNG), écrit dans Instance `flag_hmac` et `key_version`, scelle le flag pour la clé publique X25519 de l'hôte (boîte scellée libsodium ou HPKE, RFC 9180), signe l'enveloppe et passe la commande `pending`.
3. La passerelle relaie `signed_envelope`. Elle ne peut ni lire le flag ni signer.
4. L'agent vérifie la signature, descelle avec sa clé privée et injecte le flag par un fichier en `tmpfs` (jamais une variable d'environnement). Le flag n'est journalisé nulle part.

Il n'existe **aucune clé de dérivation** : aucun secret ne permet de recalculer un flag. Une relivraison après bail expiré renvoie la même enveloppe tant qu'elle n'a pas expiré ; l'agent, qui journalise `reçue` puis `terminée` par `command_id`, renvoie son résultat si elle est terminée et la reprend de façon idempotente (nom de conteneur = `instance_id`) si elle ne l'est pas.

## 5. Contrôles de l'agent

Refus si : signature invalide ; `v` inconnue ; `host_id` différent ; commande expirée ; `command_id` déjà terminé (journal persistant sur disque ; le résultat est renvoyé, rien n'est réexécuté) ; champ inconnu ; `image_key` ou `resource_profile` absent de **sa propre** configuration ; `ttl_seconds` hors borne ; capacité atteinte.

Les options de sécurité du conteneur (SECURITY_ARCHITECTURE.md §10) sont fixées dans le code et la configuration de l'agent : la plateforme ne peut pas les affaiblir.

La liste d'images (`image_key` → digest `sha256`) est versionnée et déployée sur la plateforme et sur l'agent par le pipeline (DEC-010).

## 6. Résultats : données non fiables

L'hôte challenges est considéré comme compromettable. La plateforme :
- valide le schéma et la taille ; n'accepte qu'un résultat pour une commande réclamée par cet hôte ;
- n'applique que les transitions d'état autorisées, de façon idempotente ;
- borne le port à la plage configurée ; construit l'adresse d'accès avec **son** nom de domaine, jamais avec une valeur fournie par l'agent ;
- n'accepte aucun score, flag ou donnée métier venant de l'agent.

## 7. Résilience

- L'agent détruit toute instance à son `expires_at`, sans ordre.
- Le battement (toutes les 30 s) réconcilie : la plateforme demande la destruction des conteneurs inconnus et marque `failed` les instances disparues.
- Plateforme injoignable : reprise avec recul exponentiel ; aucune création.

## 8. Droits, journaux, révocation

- Le processus passerelle utilise un compte PostgreSQL à droits **par colonne** (DATABASE_SCHEMA §8) : lire les commandes `pending`, mettre à jour leur bail et leur résultat, l'état technique des instances et le battement de l'hôte, insérer des lignes d'audit. Il ne peut écrire ni `flag_hmac`, ni `signed_envelope`, et ne détient ni clé de flag ni clé de signature.
- Journaux des deux côtés avec `command_id` : réception, refus et motif, exécution, résultat. Jamais le flag.
- Alerte sur : certificat inconnu, signature refusée, commande rejouée, hôte muet.
- Révocation : `ExecutionHost.status = disabled` (effet immédiat), puis révocation du certificat (CRL) et rotation.
- Rotation de la clé de signature : deux clés publiques acceptées pendant la transition.
- Limites : 60 requêtes par minute et par hôte hors attente longue ; corps ≤ 64 Kio.

## 9. Ce que la compromission donne encore

| Point de compromission | Accès obtenu |
|---|---|
| Un conteneur | Rien vers la plateforme ni les autres instances (réseau) |
| L'hôte challenges (évasion ou agent) | Toutes les instances de cet hôte et leurs flags, sa clé de descellement, résultats mensongers, les trois routes agent. **Pas** PostgreSQL, Redis, l'API publique avec un privilège, ni les flags d'autres hôtes ou d'instances futures une fois l'hôte révoqué |
| La passerelle agent | Relayer, retenir ou mentir sur des états d'instance. **Aucun** flag lisible, aucune commande forgeable |

Le second cas reste grave pour l'équité de la compétition : la réponse est d'isoler l'hôte, révoquer son identité, le reconstruire et revoir les résolutions.

## 10. Tests attendus

Rejeu refusé ; signature altérée refusée ; commande expirée refusée ; image inconnue refusée ; certificat révoqué refusé ; enveloppe destinée à un autre hôte indéchiffrable ; aucune clé de flag ni de signature dans l'environnement de la passerelle ; flag témoin absent des journaux et d'un export de la base ; `:8443` injoignable depuis un conteneur et depuis Internet ; PostgreSQL et Redis injoignables depuis l'hôte challenges ; destruction à expiration avec plateforme coupée.
