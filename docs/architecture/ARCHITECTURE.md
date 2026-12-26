# ARCHITECTURE
# SENHAT CTF Championship

| Information | Valeur |
|---|---|
| Version | 2.1 |
| Date | 26 décembre 2026 |
| Statut | Architecture de référence. Rien n'est implémenté ni déployé |

## 1. Portée et documents remplacés

Ce document est l'architecture de référence. Avec les documents ci-dessous, il **remplace** le dossier « SENHAT CTF Championship architecture et modèle de données.pdf » (21/12/2026), qui reste conservé, non modifié, comme source historique.

| Sujet du PDF | Référence actuelle |
|---|---|
| Architecture, flux | ce document |
| Modèle de données | DATABASE_SCHEMA.md |
| Liaison avec l'hôte challenges | AGENT_PROTOCOL.md |
| Sécurité | SECURITY_ARCHITECTURE.md, PERMISSIONS_MATRIX.md |
| Décisions et points ouverts | DECISION_LOG.md, docs/suivi/OPEN_ISSUES.md |
| Plan en 10 sprints | TASK.md, PROJECT_ROADMAP.md |

## 2. Contexte

Plateforme de compétitions CTF : Jeopardy (8 catégories) et tournoi à élimination directe de 8 à 128 équipes. Trois exigences structurent l'architecture : aucun challenge ne doit atteindre la plateforme ; le classement bouge en direct ; chaque décision d'arbitrage est tracée. Les joueurs sont considérés comme des attaquants.

## 3. Vue d'ensemble

```mermaid
flowchart LR
    U[Joueurs, arbitres, organisateurs]
    subgraph P[Serveur plateforme]
      N[Nginx :443]
      AG[Nginx :8443 agent]
      F[Next.js]
      D[Django REST + Channels]
      G[Django passerelle agent]
      W[Celery worker et beat]
      S[Signer interne]
      DB[(PostgreSQL)]
      R[(Redis)]
    end
    subgraph C[Serveur challenges]
      A[Agent]
      IG[Passerelle d'instances]
      DK[Docker]
      I[Instances isolées]
    end
    U -->|HTTPS / WSS| N
    N --> F
    N --> D
    F --> D
    D --> DB
    D --> R
    W --> DB
    W --> R
    S --> DB
    S --> R
    A -->|mTLS sortant| AG
    AG --> G
    G --> DB
    A --> DK
    DK --> I
    U -->|TLS| IG
    IG --> I
```

## 4. Composants

| Composant | Rôle |
|---|---|
| Nginx :443 | TLS, même origine pour le site et l'API, limite de débit par IP |
| Nginx :8443 | Écoute dédiée à l'agent : mTLS, filtrée sur l'IP de l'hôte challenges |
| Next.js (TypeScript) | Interface ; aucune autorité de sécurité |
| Django REST + Channels | Règles métier, API, WebSocket. Monolithe modulaire, 7 apps |
| Passerelle agent | Même code, processus séparé, n'expose que `/agent/v1/` |
| Celery (worker, beat) | Expirations, recalcul du classement, e-mails, purge. Jamais sur l'hôte challenges |
| Signer (DEC-027) | Worker Celery à file dédiée : génère et scelle les flags, signe les commandes. Aucune écoute réseau |
| PostgreSQL | Seule source de vérité, et file des commandes d'instances |
| Redis | Cache, classement trié, limite de débit, couche Channels, broker Celery interne |
| Agent | Exécute les commandes signées ; seul à parler à Docker |
| Passerelle d'instances | Route une connexion vers l'instance désignée par son identifiant d'accès |

## 5. Flux principaux

**Lancer une instance**
1. Le joueur appelle l'API ; Django vérifie inscription, challenge, fenêtre de jeu, quota.
2. Une transaction crée l'Instance (`starting`) et l'AgentCommand ; le signer scelle le flag et signe la commande.
3. L'agent réclame la commande (relayée par la passerelle), la vérifie, crée le conteneur et son réseau.
4. L'agent renvoie le résultat ; la plateforme le valide et passe l'instance `running`.
5. Le joueur reçoit l'adresse d'accès. Destruction à l'expiration (60 min au plus), par l'agent même si la plateforme est injoignable.

**Soumettre un flag** — accès et fenêtre de jeu → limite de débit → empreinte → transaction (Submission, Solve, PointEntry) → après commit, classement et diffusion. Détail : DATABASE_SCHEMA.md §6.

**Classement** — Redis calcule le rang après commit, Channels le diffuse par compétition. Une tâche Celery le reconstruit depuis PostgreSQL. Un client reconnecté recharge par HTTP.

**Match** — `scheduled → in_progress → pending_validation → validated`. Le lot du tour est commun à tous les matchs. Égalité totale : barrage avec un lot distinct ; barrages successifs plafonnés, puis décision motivée de l'organisateur (DEC-037, plafond à confirmer).

## 6. Comportement en panne

| Panne | Effet attendu |
|---|---|
| Redis | Soumissions refusées (503) plutôt que sans limite ; classement reconstruit au retour |
| Hôte challenges | Instances indisponibles ; soumissions sur fichiers et flags statiques continuent |
| Plateforme | L'agent détruit les instances expirées ; il ne crée rien |
| PostgreSQL | Plateforme indisponible ; restauration selon la procédure de sauvegarde |
| Signer | Nouvelles instances en échec après 120 s ; le reste fonctionne |

Il n'y a qu'un serveur plateforme : pas de redondance en V1 (DEC-039).

## 7. Environnements

| Environnement | Topologie |
|---|---|
| Local | Docker Compose sur une machine. L'isolation n'y est **pas** vérifiable |
| Préproduction | Deux serveurs distincts |
| Production | Deux serveurs distincts (machines ou VM sans partage de noyau) |

## 8. Capacité

Pire cas cité par le PDF : 128 équipes × 5 challenges à instance = 640 conteneurs. **Rien n'a été mesuré.** Palier initial et dimensionnement supposé : SECURITY_ARCHITECTURE §16 (DEC-039) ; quota de 3 instances par inscription (DEC-035) ; capacité par hôte déclarée (`ExecutionHost.capacity`), calibrée en T105. L'ajout d'un second hôte challenges est prévu par le modèle.

## 9. Organisation du code (dépôt unique, DEC-036 ; T011-T013)

`backend/` (`config/`, `apps/<app>/`), `frontend/`, `agent/`, `infra/`, `docs/`. Identifiants de code en anglais, documentation en français. Ces dossiers existent ; ceux du code ne contiennent qu'un README, aucun code n'est écrit.
