# Cahier des charges – Plateforme Katika

**Version source:** document fourni, daté du 7 décembre 2026. Cette transcription Markdown conserve les exigences fonctionnelles et métier utiles au dépôt. Le document juridique et les règlements restent des livrables séparés.

## 1. Contexte, objectifs et vision

Katika est une plateforme mobile et web de jeux multijoueurs avec mises d'argent garanties, lancée au Cameroun. Le produit prévoit des lives où les spectateurs peuvent encourager, discuter et, ultérieurement, offrir des cadeaux ou parier. Aujourd'hui les mises en présentiel et en direct sont souvent consignées manuellement, ce qui expose les joueurs aux impayés et aux conflits.

Objectifs : garantir le paiement du gagnant au moyen d'un séquestre et d'un arbitrage serveur ; proposer plusieurs jeux, matchmaking par mise et niveau ; créer une expérience sociale en direct ; fidéliser par classements, ligues et tournois ; protéger les joueurs par KYC, limites et jeu responsable. Promesse : **« Jouez, gagnez, soyez payé. »** Aucune mise de biens personnels n'est autorisée.

## 2. Périmètre et phasage

| Phase | Inclus | Exclus |
| --- | --- | --- |
| 1 – MVP | Comptes, KYC, portefeuille Mobile Money, Ludo à 2 et 4, escrow, matchmaking par mise, spectateurs et chat, classement par victoires, limites et jeu responsable, back-office de base | Pièces, cadeaux, paris de spectateurs, ligues avec récompenses, tournois, autres jeux |
| 2 – Pièces et cadeaux | Monnaie interne, cadeaux, hôtes, salles et tournois animés, ligues avec récompenses, dames, dominos, cartes, échecs, parrainage | Paris des spectateurs |
| 3 – Paris des spectateurs | Paris en pool, duels entre spectateurs, anti-collusion renforcée | Cotes fixes définies par la plateforme |

**Portes de validation :** MVP vers phase 2 après preuve de confiance et de rétention ; phase 2 vers phase 3 après avis juridique favorable et anti-collusion opérationnelle. Aucun flux d'argent réel ne s'ouvre avant avis juridique et autorisations requises.

**Hors périmètre :** bookmaker à cotes fixes, mises de biens personnels, jeux de casino contre la plateforme, mineurs et joueurs situés dans les pays où le service est interdit (géoblocage).

## 3. Acteurs et rôles

- **Visiteur :** consulter les lives et les règles, s'inscrire.
- **Joueur :** adulte inscrit et vérifié ; jouer, miser, déposer, retirer, consulter historique et limites.
- **Spectateur :** suivre un live et discuter ; cadeaux en phase 2 ; paris en phase 3 avec KYC obligatoire.
- **Hôte de live :** créer des salles, inviter et animer ; rémunération en phase 2.
- **Modérateur :** modérer le chat, traiter les signalements, suspendre un live.
- **Support :** demandes, litiges et historique des parties.
- **Conformité :** validation KYC, alertes fraude et blanchiment.
- **Finance :** flux, rapprochement des paiements, retraits sensibles.
- **Administrateur :** jeux, commissions, limites, accès et journaux.

## 4. Exigences fonctionnelles – comptes, portefeuille et parties

### Comptes et conformité (phase 1)

- **F-01 :** inscription par téléphone et code SMS.
- **F-02 :** connexion sécurisée, liste des appareils et déconnexion à distance.
- **F-03 :** profil avec pseudo unique, avatar, pays et langue.
- **F-04 :** âge minimum de 18 ans et KYC (pièce d'identité et selfie) avant le premier dépôt.
- **F-05 :** un compte par personne et détection des comptes multiples.
- **F-06 :** limites personnelles quotidiennes/hebdomadaires de dépôt, mise et perte ; pause et auto-exclusion.

### Portefeuille (phase 1)

- **F-10 :** dépôts MTN MoMo et Orange Money.
- **F-11 :** soldes disponible et bloqué en escrow distincts.
- **F-12 :** retrait vers un numéro Mobile Money vérifié au nom du titulaire.
- **F-13 :** historique des transactions consultable et exportable.
- **F-14 :** frais et commission affichés avant confirmation.
- **F-15 :** délai de retrait annoncé ; validation manuelle au-delà d'un seuil à définir.

### Jeux et parties

- **F-20 (phase 1) :** Ludo à 2 et 4 joueurs.
- **F-21 (phase 1) :** matchmaking par mise et niveau.
- **F-22 (phase 1) :** parties privées par code d'invitation.
- **F-23 (phase 1) :** bloquer les mises en escrow avant le départ et régler automatiquement à la fin.
- **F-24 (phase 1) :** logique de jeu et dés côté serveur, générateur aléatoire sécurisé.
- **F-25 (phase 1) :** reprise après déconnexion pendant un délai défini, puis forfait.
- **F-26 (phase 1) :** abandon volontaire = défaite ; annulation plateforme = remboursement intégral.
- **F-27 (phase 1) :** historique et rediffusion conservés pour les litiges.
- **F-28 (phase 2) :** dames, dominos, cartes et échecs.

## 5. Direct, cadeaux, paris et progression

- **F-30 (phase 1) :** fil des parties en direct (jeu, hôte, mise, spectateurs).
- **F-31 (phase 1) :** chat modéré, filtres, signalement et exclusion d'un spectateur.
- **F-32 (phase 1) :** délai de diffusion et absence d'information cachée (dés à venir, cartes).
- **F-33 (phase 1) :** notifications d'invitation, partie prête, gain et retrait.
- **F-36 (phase 1) :** classement par victoires mondial et par pays.
- **F-34/F-35 (phase 2) :** achat et historique de pièces ; cadeaux aux joueurs/hôtes, conversion et part plateforme.
- **F-37 (phase 2) :** ligues par niveau, montée/descente et récompenses.
- **F-38/F-39 (phase 2) :** hôtes, salles, tournois animés, inscription, tableau, gains et rémunération.
- **F-40 (phase 2) :** parrainage plafonné et contrôlé contre les abus.
- **F-41/F-42 (phase 3) :** paris en pool et duels entre spectateurs, fonds bloqués.
- **F-43/F-44 (phase 3) :** clôture après le deuxième tour ; interdiction de parier sur sa propre partie, y compris via des comptes liés.

Les parties arrangées ou répétées entre mêmes comptes ne comptent pas pour classements et ligues.

## 6. Back-office et administration

Application web réservée à l'équipe, avec droits par rôle et journal d'audit non modifiable :

- Utilisateurs : recherche, fiche, suspension et gel de compte.
- KYC : file, validation/refus avec motif.
- Finance : dépôts, retraits, rapprochement opérateur, validation manuelle, escrow en cours.
- Configuration : activation des jeux, commissions, mises min/max, limites par défaut.
- Litiges : dossier, rediffusion, décision motivée, remboursement et historique.
- Modération : chat, signalements, suspension de live ou d'hôte.
- Fraude/conformité : comptes liés, collusion, blanchiment, rapports requis.
- Analytique : actifs, volume de mises, commissions et rétention.
- Audit : toutes les actions de l'équipe, horodatées et immuables.
- Accès : droits par rôle et double validation des actions sensibles (gros retrait, changement de commission).

## 7. Règles métier

- **R-01 :** débiter et bloquer chaque mise avant le premier tour ; pas de solde suffisant, pas de partie.
- **R-02 :** payer le gagnant le pot moins commission dans une transaction atomique.
- **R-03 :** commission uniquement sur parties terminées ; pourcentage à définir (fourchette indicative 5–15 %).
- **R-04 :** mises min/max et plafonds journaliers/hebdomadaires à définir.
- **R-05 :** partage du pot à 4 joueurs à définir.
- **R-06 :** délai de reprise avant forfait ; si tous sont déconnectés, annuler. Délai à définir.
- **R-07 :** panne ou annulation plateforme : remboursement intégral sans commission.
- **R-08 :** égalité ou résultat impossible à déterminer : remboursement.
- **R-09 :** litige signalé dans un délai à définir ; journal serveur faisant foi, décision motivée et traçable.
- **R-10 :** paris (phase 3) clos après le 2e tour, remboursés si annulation ; commission sur cagnotte.
- **R-11 :** cadeaux non remboursables ; conversion selon barème à définir, avec part plateforme.
- **R-12 :** retrait au numéro vérifié du titulaire, avec délai annoncé et seuil de validation manuelle à définir.
- **R-13 :** fonds des joueurs séparés de la trésorerie de la société.
- **R-14 :** restitution des soldes inactifs/clôture à valider avec avocat.

## 8. Exigences non fonctionnelles

- Android prioritaire, puis iOS et web ; application légère pour téléphones d'entrée de gamme.
- Jeu fluide sur réseau mobile moyen, reprise automatique ; tests 3G/4G à Douala et Yaoundé.
- Latence à mesurer, serveurs proches des joueurs.
- Disponibilité proposée : 99,5 % mensuelle ; maintenance annoncée.
- Capacité simultanée à chiffrer avant mise en production.
- Français et anglais au lancement ; langues locales plus tard.
- Accessibilité : contraste et texte lisible, zones tactiles minimum 44 px.
- Sauvegardes et reprise après sinistre à définir et tester.
- Tests, journaux, supervision et mises à jour sans interruption dès phase 1.

## 9. Architecture technique visée

Les applications web/mobile et le back-office passent par une passerelle API/temps réel vers les services jeu, portefeuille, live/chat et comptes/KYC, surveillés par les fonctions anti-fraude. Base transactionnelle et mémoire temps réel pour les parties en cours. Services externes limités aux paiements Mobile Money, SMS et vérification d'identité. Le choix de technologies est laissé à l'équipe technique.

## 10. Sécurité, conformité et données

- TLS partout ; données sensibles chiffrées au repos ; pièces KYC séparées et chiffrées.
- Authentification téléphone/SMS et vérification renforcée des retraits.
- Serveur seul autorité pour jeu, dés et gains ; RNG sécurisé audité par un tiers avant lancement.
- Journal d'argent immuable et rapprochement quotidien ; secrets hors du code, environnements séparés, moindre privilège.
- Revue de sécurité et test d'intrusion avant argent réel.
- Détection des comptes multiples/liés (appareil, réseau, Mobile Money, transferts), parties arrangées, collusion, gains anormaux, robots et abus de parrainage.
- KYC, lutte contre blanchiment/financement du terrorisme et signalements selon la loi applicable.
- Droit camerounais de protection des données à confirmer avec avocat ; RGPD si diaspora UE visée. Collecte minimale, conservation définie, droits d'accès/suppression.
- Géoblocage et plan de réponse aux incidents, incluant notifications exigées par la loi.

## 11. Paiements et comptabilité

Monnaie initiale : XAF. Dépôts/retraits MTN MoMo et Orange Money via agrégateur à choisir avec un second en secours. Parcours : dépôt → disponible → escrow → règlement gagnant/commission → retrait.

Chaque mouvement est enregistré en comptabilité à double entrée, immuable ; correction par nouvelle écriture. Les opérations rejouées sont idempotentes. Rapprochement quotidien avec relevés opérateurs, alerte sur écart. Comptes séparés pour fonds des joueurs et revenus plateforme. Frais opérateur affichés et pris en compte ; procédures d'impayés/contestation/remboursement ; fiscalité à définir avec expert-comptable et avocat. Reporting mensuel : mises, commissions, frais et retraits.

## 12. Planning, équipe et livrables

Étapes : (0) cadrage juridique ; (1) conception et règles figées ; (2) développement MVP ; (3) bêta fermée en monnaie virtuelle ; (4) audit d'équité, sécurité, charge et recette ; (5) ouverture argent réel uniquement avec licence/accord et validations ; (6) phases 2 puis 3 après portes de validation.

Équipe prévue : produit, développeurs mobile/web et temps réel/paiements, design, sécurité/infrastructure, QA, conformité/KYC, support et modération.

Livrables : applications mobile/web, serveur jeu/portefeuille et back-office ; documentation technique, jeux d'essai et rapports ; audit d'équité et d'intrusion ; documentation juridique/règlements séparés ; guide de marque et écrans.

## 13. Indicateurs, recette MVP et questions ouvertes

Indicateurs à fixer : joueurs vérifiés/actifs mensuels, volume de mises, revenu par joueur actif, rétention à 30 jours, délai moyen de retrait et taux de litiges.

**Critères de recette MVP :** règlement automatique de bout en bout ; aucune partie sans mises bloquées ; aucune perte/doublon lors de coupures/pannes ; client incapable de modifier dés/coups/gains ; retrait Mobile Money réel réussi avant ouverture ; KYC requis avant dépôt ; limites non contournables ; audit tiers favorable sur l'équité ; rapprochement quotidien sans écart.

**Décisions ouvertes :** structure juridique/licence ou partenaire agréé au Cameroun ; commissions, mises et plafonds ; partage du pot à 4 ; agrégateur, frais et délais ; délais de reconnexion et contestation ; règles de ligue ; budget/calendrier MVP ; auditeur d'équité et test d'intrusion ; nom final et disponibilité de marque.
