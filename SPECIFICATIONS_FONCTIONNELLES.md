# SPÉCIFICATIONS FONCTIONNELLES
# SENHAT CTF Championship

| Information | Valeur |
|---|---|
| Version | 3.2 |
| Date | 26 décembre 2026 |
| Statut | Référence fonctionnelle. Aucune fonctionnalité n'est développée. DEC-027 à DEC-040 validées le 26/12/2026 |

---

# 1. Introduction

SENHAT CTF Championship organise des compétitions de cybersécurité Capture The Flag, en **Jeopardy** et en **tournoi à élimination directe**.

Documents liés : Projet_charter.md, DECISION_LOG.md, ARCHITECTURE.md, DATABASE_SCHEMA.md, API_SPECIFICATION.md, PERMISSIONS_MATRIX.md, SECURITY_ARCHITECTURE.md, AGENT_PROTOCOL.md, TASK.md.

# 2. Formats

## 2.1 Jeopardy
Challenges indépendants en huit catégories : Web, Cryptographie, Forensics, Reverse Engineering, Pwn, OSINT, Stéganographie, Divers. Chaque challenge a un titre, une description, une catégorie, une difficulté, une valeur fixe en points, **un seul flag actif** (statique ou dynamique), éventuellement des fichiers, des indices (facultatif) et une instance.

## 2.2 Tournoi
De 8 à 128 équipes, élimination directe. Tableau de taille égale à une puissance de deux ; les meilleures têtes de série reçoivent les byes. Tous les matchs d'un tour jouent le même lot de challenges pendant une durée fixe.

## 2.3 Portée
Chaque compétition est locale, nationale ou internationale (information, sans règle particulière en V1).

# 3. Acteurs

Quatre rôles plateforme (un seul par compte) : **participant, créateur de challenges, organisateur, super administrateur**. Deux rôles contextuels : **capitaine** (équipe et inscription) et **arbitre** (match). L'organisateur a aussi les droits de créateur. Droits détaillés : PERMISSIONS_MATRIX.md.

| Acteur | Fonctions |
|---|---|
| Participant | Compte, équipes, inscriptions, challenges, flags, instances, scores, matchs, certificats |
| Capitaine | Membres et invitations, inscription et confirmation de l'équipe, check-in, dépôt de litiges |
| Créateur | Créer et modifier ses challenges, flags, fichiers, indices ; les soumettre à relecture |
| Arbitre | Matchs affectés, validation des résultats, litiges, sanctions limitées à son match |
| Organisateur | Ses compétitions : paramètres, inscriptions, challenges et publication, tableau, arbitres, sanctions, corrections, champion, certificats |
| Super administrateur | Comptes, rôles, remplacements exceptionnels, audit, hôtes d'exécution, toutes les compétitions |

# 4. Comptes et authentification

- Création avec e-mail, nom d'utilisateur, nom affiché, mot de passe ; pays facultatif.
- Vérification de l'e-mail avant inscription à une compétition (DEC-030).
- Export de ses données et demande de suppression (anonymisation) : SECURITY §15.4.
- Connexion par e-mail ; sessions ; déconnexion ; réinitialisation du mot de passe.
- 2FA **obligatoire** pour super administrateur, organisateur, créateur et arbitre (DEC-017).
- Comptes super administrateurs nominatifs, au moins deux, jamais partagés ; récupération contrôlée et procédure d'urgence (DEC-030, SECURITY §7.6).
- Un compte est désactivé, jamais supprimé.

Détail : SECURITY_ARCHITECTURE.md §7.

# 5. Compétitions

Paramètres : nom, description, format, portée, fenêtre d'inscription, début, fin, taille minimale et maximale d'équipe, limite de soumissions (10/min), ordre de départage, visibilité du classement (publique ou participants).

**Cycle :** brouillon → inscriptions ouvertes → inscriptions closes → en cours → terminée → publiée. Annulation possible avant le début. Une compétition publiée n'est modifiable que par le super administrateur. Annulée ou brouillon : voir PERMISSIONS §3.

| Champs | Modifiables jusqu'à |
|---|---|
| format, tailles d'équipe, départage | ouverture des inscriptions |
| dates d'inscription, limite de soumissions | début |
| nom, description, visibilité | publication |
| `ends_at` | pendant la compétition, pour prolonger (motif, audit) |

« Publier » une compétition signifie publier ses résultats ; en tournoi, le champion est publié avant.

Les challenges appartiennent à une seule compétition (DEC-007). Duplication : V1 facultative.

# 6. Équipes et inscriptions

## 6.1 Équipes
- Un joueur solo = une équipe personnelle d'un membre, créée automatiquement.
- Le capitaine invite par e-mail ; invitation à usage unique valable 7 jours ; acceptée ou refusée ; révocable.
- Un joueur peut appartenir à plusieurs équipes, mais **ne joue que pour une équipe dans une compétition donnée** (DEC-019).
- Nom d'équipe unique sans tenir compte de la casse (hors équipes solo).

## 6.2 Inscription
1. Le capitaine inscrit l'équipe (en attente).
2. Il confirme : l'effectif actif doit respecter les bornes, et aucun membre ne doit déjà jouer pour une autre équipe.
3. La **composition est figée** à cet instant ; les adhésions de l'équipe peuvent ensuite changer sans effet sur elle.
4. Retrait possible avant le début.
5. Check-in (facultatif, DEC-034) : avant le début ; l'absence est signalée à l'organisateur, qui prononce ou non le forfait.

Les droits de jeu viennent de la composition figée : un membre ajouté ensuite à l'équipe n'en a aucun.

## 6.3 Remplacement exceptionnel
Super administrateur uniquement, avec motif et audit. L'ancienne composition reste visible dans l'historique. Le joueur retiré ne peut pas rejoindre une autre équipe de la même compétition.

# 7. Challenges et flags

## 7.1 Cycle
Brouillon → en relecture → publié → archivé. Le créateur soumet ; l'organisateur de la compétition publie ou renvoie en brouillon avec motif (DEC-029). Les points ne changent plus après la première résolution.

## 7.2 Flags
- Statique : même valeur pour tous.
- Dynamique : propre à l'instance d'une inscription ; exige un challenge à instance.
- Jamais stocké ni réaffiché en clair ; pour le changer, on en saisit un nouveau.
- Le flag dynamique est tiré au hasard à chaque instance (DEC-027).
- Indices (facultatif) : ouverts dans l'ordre, un coût unique par équipe.

## 7.3 Images
Choisies dans une liste blanche en configuration (DEC-010). Aucun ajout par l'interface.

# 8. Instances

1. Un membre inscrit demande une instance d'un challenge jouable.
2. La plateforme vérifie les droits et le quota, puis enregistre la demande.
3. L'agent du serveur challenges la récupère, l'exécute et renvoie le résultat (AGENT_PROTOCOL.md).
4. Le joueur reçoit une adresse d'accès propre à son équipe.
5. Arrêt à la demande ou automatique après **60 minutes** ; une nouvelle instance peut être demandée.

Une seule instance vivante par équipe et par challenge. États : démarrage, en marche, arrêt en cours, arrêtée, expirée, échec.

# 9. Soumissions

Contrôles dans l'ordre : session ; inscription et composition ; compétition en cours ; challenge jouable (en tournoi : lot du match en cours) ; limite de 10 essais par minute et par équipe ; validité du flag.

| Cas | Réponse | Effet |
|---|---|---|
| Incorrect | incorrect | tentative enregistrée, 0 point |
| Correct, première fois | correct | résolution et points |
| Correct, déjà résolu | déjà résolu | 0 point |
| Flag d'une autre équipe | incorrect | alerte à l'arbitre et à l'organisateur |
| Trop d'essais | refus 429 | rien n'est écrit |

**Un challenge, des points une seule fois** (DEC-013).

# 10. Scores et classements

- **Solve** : le fait qu'une équipe a résolu un challenge. **Points** : registre en ajout seul de lignes signées (résolution, indice, pénalité, bonus, ajustement, contre-passation). Score = somme.
- Correction : nouvelle ligne motivée.
- Fraude : la résolution est marquée invalidée et contre-passée ; elle ne donne plus droit à des points.
- Départage Jeopardy : score, puis heure à laquelle il a été atteint.
- Le classement se met à jour en direct et reste consultable par rechargement.
- Visibilité publique (défaut) ou réservée aux participants, appliquée aussi au tableau (DEC-032).
- Gel du classement avant la fin : V2 (DEC-038).

# 11. Tournois

## 11.1 Génération
Après la clôture des inscriptions, avec 8 équipes confirmées au moins. Têtes de série aléatoires ou selon le rang de qualification.

## 11.2 Match
Prévu → en cours → à valider → validé. Annulation d'un match prévu avec motif. Les matchs d'un tour démarrent ensemble (DEC-037) ; les deux équipes jouent le lot du tour pendant la durée fixée.

## 11.3 Départage
À égalité de points : heure de la première résolution, nombre de résolutions, rang de qualification, puis **barrage** avec un lot distinct : l'organisateur attribue des challenges de réserve au match de barrage et le démarre ; son vainqueur gagne le match d'origine (DEC-037). En cas de nouvel ex æquo, un nouveau barrage peut être créé.

**Dernier recours (DEC-037).** Les barrages successifs sont plafonnés. **Le nombre maximal n'est pas encore fixé** (valeur à confirmer en configuration métier). Au plafond :
- le match reste en attente d'une décision de l'organisateur, qui est alerté ;
- l'organisateur applique une procédure exceptionnelle de départage documentée, équitable et auditée ;
- sa décision est motivée et enregistrée ;
- aucun tirage au sort improvisé ;
- barrages, résultats et décision finale ne sont jamais supprimés ;
- aucun match ne doit rester bloqué sans possibilité de traitement.

**Cadre de la procédure (validé par le Lead le 26/12/2026, DECISION_LOG §6ter, C4-7 ; les critères précis de départage restent à fixer) :** règle annoncée aux participants avant le début, identique pour toutes les équipes, fondée sur des éléments vérifiables de la compétition, appliquée par l'organisateur, motivée par écrit.

L'organisateur prévoit assez de challenges de réserve. La procédure applicable lorsque la réserve est épuisée avant le plafond **n'est pas décidée**.

## 11.4 Résultat
L'arbitre du match valide (organisateur ou super administrateur en repli, avec motif, DEC-031). Le vainqueur avance automatiquement. Après la finale, l'organisateur publie le champion.

## 11.5 Forfait et disqualification
Prononcés par sanction motivée ; l'adversaire est qualifié. Si les deux équipes sont absentes ou disqualifiées, l'organisateur annule ou désigne la suite avec motif (DEC-031).

# 12. Arbitrage et sanctions

- Le capitaine dépose un litige (match facultatif). **Délai (DEC-031) :** jusqu'à la validation du match, ou 24 h après la fin en Jeopardy.
- Tranché par l'arbitre du match ou l'organisateur ; sans match, par l'organisateur (DEC-023).
- Chaque décision est conservée ; une révision par l'organisateur ajoute une décision sans effacer (DEC-031).
- Un litige ouvert bloque la validation du match.
- Sanctions : avertissement, pénalité de points, forfait, disqualification, bannissement d'une compétition ; révocables, jamais supprimées. L'arbitre se limite aux trois premières sur son match (DEC-031). L'équipe sanctionnée voit ses sanctions.

# 13. Certificats

- Types : participation, classement, champion (DEC-033).
- Émis par l'organisateur après publication de la compétition ; PDF généré à la demande à partir de données figées.
- Code de vérification public : affiche nom, compétition, type, date et validité, rien d'autre.
- Révocable.

# 14. Administration

Comptes et rôles, désactivation, réinitialisation 2FA, journal d'audit, supervision des instances, hôtes d'exécution, corrections tracées. Les images autorisées ne se gèrent pas dans l'interface en V1.

# 15. Périmètre (DEC-020)

| Fonction | Classe | Données | API | Sécurité | Tâches |
|---|---|---|---|---|---|
| Sanctions, forfait, disqualification | V1 obligatoire | Sanction, PointEntry | §9 | motif, audit | T117 |
| Publication du champion | V1 obligatoire | Competition | §9 | audit | T117 |
| Certificats | V1 obligatoire | Certificate | §11 | vérification publique minimale | T116 |
| Invitations | V1 obligatoire | Invitation | §4 | jeton haché | T036 |
| E-mails nécessaires (vérification, invitation, réinitialisation) | V1 obligatoire (DEC-038) | — | §2 | SMTP, secrets | T118 |
| Check-in | V1 facultative | `checked_in_at` | §5 | capitaine | T123 |
| Indices | V1 facultative | Hint, PointEntry | §6 | coût unique | T124 |
| Duplication de challenges | V1 facultative | Challenge | §6 | droits sur la source ; flags non copiés | T125 |
| Points dégressifs | V2 | PointEntry déjà compatible | — | — | — |
| Gestion des images dans l'interface | V2 | table à créer | — | — | — |
| Export SIEM | V2 | — | — | — | — |
| Notifications, co-organisateurs, gel du classement, banque de challenges partagée | V2 (DEC-038) | — | — | — | — |
| Paiement, messagerie intégrée, application mobile native, formats Attack-Defense et King of the Hill | Hors périmètre (DEC-038) | — | — | — | — |

Une fonction facultative n'est commencée que si les obligatoires sont en bonne voie ; son absence ne bloque pas la livraison.

# 16. Règles métier

| ID | Règle |
|---|---|
| RB-001 | Un joueur individuel est une équipe d'un membre. |
| RB-002 | La composition est figée à la confirmation de l'inscription. |
| RB-003 | Un remplacement exceptionnel exige le super administrateur, un motif et une trace. |
| RB-004 | Un challenge appartient à une seule compétition. |
| RB-005 | Flags statiques et dynamiques ; un seul actif par challenge. |
| RB-006 | Aucun flag stocké en clair. |
| RB-007 | Points fixes en V1. |
| RB-008 | Un challenge, des points une seule fois. |
| RB-009 | Solve et Points sont distincts. |
| RB-010 | Le registre des points est en ajout seul. |
| RB-011 | Inscription, challenge et résolution appartiennent à la même compétition. |
| RB-012 | Images en liste blanche, en configuration, par digest. |
| RB-013 | La plateforme ne pilote jamais Docker directement. |
| RB-014 | Les matchs d'un tour utilisent le même lot ; un barrage a un lot distinct. |
| RB-015 | Arbitrages, sanctions et corrections sont tracés. |
| RB-016 | 2FA obligatoire pour les comptes privilégiés et les arbitres. |
| RB-017 | Les certificats viennent des résultats officiels publiés. |
| RB-018 | Une équipe n'est inscrite qu'une fois ; un joueur n'est que dans une équipe par compétition. |
| RB-019 | Seule une équipe autorisée à jouer un challenge peut le résoudre. |

# 17. Exigences non fonctionnelles

- **Sécurité :** SECURITY_ARCHITECTURE.md.
- **Performance et capacité (DEC-039) :** classement visible en moins d'une seconde ; 95 % des requêtes API en moins de 500 ms à la charge cible de SECURITY §16.1. Non mesuré.
- **Disponibilité et reprise :** SECURITY_ARCHITECTURE.md §16 (DEC-039).
- **Données personnelles :** SECURITY_ARCHITECTURE.md §15 (DEC-040).
- **Intégrité :** DATABASE_SCHEMA.md.
- **Accessibilité :** interface utilisable au clavier et sur mobile.
- **Langue :** interface en français en V1 (DEC-038).

# 18. Critères d'acceptation

| ID | Scénario | Résultat attendu |
|---|---|---|
| CA-001 | Création de compte | Compte créé, mot de passe haché |
| CA-002 | Accès non autorisé | Refus selon la matrice |
| CA-003 | Création d'une compétition | Enregistrée en brouillon |
| CA-004 | Inscription d'un joueur solo | Équipe d'un membre |
| CA-005 | Confirmation | Composition figée |
| CA-006 | Remplacement exceptionnel | Historique et audit conservés |
| CA-007 | Flag statique | Validation correcte |
| CA-008 | Flag dynamique | Lié à l'instance de l'équipe |
| CA-009 | Flag incorrect | Aucun point |
| CA-010 | Flag correct | Résolution et points |
| CA-011 | Flag répété ou simultané | Aucun point supplémentaire |
| CA-012 | Tableau incomplet | Byes aux meilleures têtes de série |
| CA-013 | Matchs d'un même tour | Même lot |
| CA-014 | Litige | Décision tracée |
| CA-015 | Connexion d'un compte privilégié | 2FA exigée |
| CA-016 | Demande d'instance | Passe par le protocole agent |
| CA-017 | Certificat | Conforme aux résultats, vérifiable par code |
| CA-018 | Joueur déjà inscrit dans une autre équipe | Confirmation refusée |
| CA-019 | Égalité totale | Barrage avec lot distinct |
| CA-020 | Résolution invalidée | Score corrigé, historique intact |
| CA-021 | Sanction avec pénalité | Ligne négative et audit |
| CA-022 | Membre ajouté à l'équipe après confirmation | Aucun accès aux challenges ni instances |
| CA-023 | Organisateur, auteur ou arbitre concerné tente de jouer | Confirmation refusée |
| CA-024 | Demande de suppression d'un compte | Anonymisation ; résultats conservés |
| CA-025 | Égalité au dernier barrage autorisé | Aucun barrage de plus ; match en attente ; organisateur alerté |
| CA-026 | Décision exceptionnelle de départage | Motif obligatoire ; vainqueur avancé ; historique des barrages intact |
| CA-027 | Retrait d'un des deux derniers super administrateurs | Refusé |
| CA-028 | Perte du second facteur d'un super administrateur | Réinitialisation par un autre SA, sessions révoquées, audit |

# 19. Points à préciser

| Ancien ID | Réponse |
|---|---|
| PF-001 à 003, 005, 007 à 010, 012, 014 | Répondus dans les §4 à §12 (valeurs fixées par les DEC citées) |
| PF-004 Informations du compte | §4 |
| PF-006 Fichiers | tout type, 50 Mo (DEC-021), contrôles SECURITY §13 (DEC-038) |
| PF-011 Délai de litige | §12 (DEC-031) |
| PF-013 Certificats | §13 (DEC-033) |
| PF-015 Notifications | V2 (DEC-038) ; seuls les e-mails nécessaires en V1 |

Charge cible, disponibilité et conservation : fixées par DEC-039 (objectifs initiaux) et DEC-040 (sous réserve de T128).

# 20. Historique

| Version | Date | Description |
|---|---|---|
| 1.0 | 26/12/2026 | Version initiale (archivée) |
| 2.0 | 26/12/2026 | Alignement sur DEC-014 à DEC-026 |
| 3.0 | 26/12/2026 | Workflows complétés, renvois aux propositions DEC-027 à DEC-040 |
| 3.1 | 26/12/2026 | DEC-027 à DEC-040 validées ; dernier recours après barrages ; CA-025 à CA-028 |
| 3.2 | 26/12/2026 | Cadre de la procédure exceptionnelle validé par le Lead |
