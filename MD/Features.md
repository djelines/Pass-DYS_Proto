# Features

Ce document décrit chaque partie de Pass'Dys telle que la maquette la montre : **l'idée**, **le but**, **ce qu'on voit à l'écran**, et **pourquoi ça compte**. La liste à coder est dans `Toutes les features à coder.md`.

Navigation : sur ordinateur, onglets Accueil, Démarches, Outils, Coffre, Autour de moi, avec « Demander à Lio » à côté ; sur téléphone, une barre en bas avec Lio au centre. Le compte donne accès aux réglages, à la carte de besoins et à la déconnexion.

---

## 1 · Démarches — le cœur du projet

**L'idée.** Décomposer les démarches complexes en étapes claires, avec échéances et rappels, dans un tableau partagé avec le parent.

**Le but.** Transformer un dossier de vingt pages et six interlocuteurs en **une action à faire aujourd'hui**.

**À l'écran.**

- Un catalogue de modèles : aménagement d'examens, plan d'accompagnement personnalisé (PAP), projet personnalisé de scolarisation (PPS), dossier MDPH, RQTH, aménagement de poste, ou une démarche libre. Lio prépare les étapes, tout reste modifiable.
- Chaque démarche est un **tableau** en quatre colonnes : à faire, en cours, en attente d'une réponse, fait. Chaque étape a une échéance, une liste à cocher, une étiquette (documents, rendez-vous, courrier, administratif, urgent) et la personne qui s'en charge.
- Chaque démarche cite sa **source officielle** (service-public.fr, monparcourshandicap.gouv.fr, agefiph.fr) et le lieu concerné.
- Des **membres** avec des droits : le parent peut voir ou modifier, démarche par démarche.
- Un **calendrier** des rendez-vous, avec l'import d'un fichier d'agenda (.ics, celui que donnent Doctolib, Google Agenda ou Outlook).

**Pourquoi ça compte.** C'est là que se joue la fatigue des familles. Tout le reste de l'application gravite autour. Pour le titre CDA, c'est aussi le vrai composant métier : étapes, échéances, droits de partage.

---

## 2 · Carte de besoins

**L'idée.** Un profil que la personne configure elle-même, avec des besoins concrets plutôt qu'un diagnostic : « qu'on me lise les consignes », « du temps en plus aux contrôles », « les diaporamas avant le cours ».

**Le but.** Ne plus avoir à se justifier à l'oral, dans l'instant, devant un professeur ou un employeur, et ne jamais exposer une étiquette médicale pour obtenir une aide simple.

**À l'écran.** Un choix d'étape de vie (primaire, collège, lycée, études supérieures, vie active, parent), cinq besoins proposés pour chaque étape, des besoins personnalisés, et un aperçu de la carte. Trois façons de la partager : QR code, lien privé daté et désactivable, PDF imprimable. « Montrer ma carte » l'affiche en plein écran. Pour un compte parent, c'est la carte de l'enfant.

**Pourquoi ça compte.** Un collégien et un salarié n'ont pas les mêmes besoins à formuler, mais l'un comme l'autre doit pouvoir le faire **sans discours**.

---

## 3 · Coffre

**L'idée.** Un espace unique pour les bilans, les notifications MDPH, les PAP et PPS, la RQTH, les documents de la fac.

**Le but.** Ne plus chercher dans des mails et des photos éparpillées à chaque nouvelle démarche, à chaque rentrée.

**À l'écran.** Une colonne de dossiers (Fac, Bilans, MDPH, PAP et PPS, RQTH) et un tableau des documents. L'ajout par photo ou par fichier, une recherche, et trois filtres : tous, partagés, à renouveler (document de plus d'un an). Pour chaque document, on voit qui y a accès et on peut retirer le partage.

**Pourquoi ça compte.** Les documents sont chiffrés, et un journal des accès garde la trace de qui a consulté quoi. Sur des données de santé, c'est la base.

---

## 4 · Autour de moi : carte et annuaire

**L'idée.** Montrer ce qui existe autour de soi : orthophonistes et autres soignants, centres de bilan, services handicap et dispositifs ULIS, bibliothèques avec supports adaptés, associations comme la FFDys.

**Le but.** Rendre visible une offre qui existe mais que personne ne trouve, surtout les centres de bilan pour adultes, point noir quand on sait combien de dys sont diagnostiqués tard.

**À l'écran.** Une seule liste de lieux, vue en **carte** ou en **annuaire**. Cinq familles (Soignants, Bilans, Études, Lecture, Associations) et des filtres : ouvert maintenant, nouveaux patients, secteur 1, tiers payant. La fiche d'un lieu donne l'adresse, la distance, les horaires, les services (livres audio, format DAISY, bilans adultes…), un bouton pour appeler et l'itinéraire. Le lien sortant vers la page de prise de rendez-vous du praticien reste à ajouter à la maquette.

**Pourquoi ça compte.** Il n'existe aucune base « lieux dys » toute faite. La valeur vient du croisement des données ouvertes (Annuaire Santé, data.gouv.fr, Bibliothèques Sonores), vérifiées par moi. La démonstration se fait sur Cergy.

---

## 5 · Lio, le compagnon

**L'idée.** Même personnage, même voix, mêmes outils pour tout le monde. Lio ne change pas selon le profil dys : ce qui change, c'est l'outil qu'on ouvre.

**Demander à Lio.** On écrit ou on dit sa demande avec ses mots, même avec des fautes, et Lio répond ou ouvre le bon outil. Les discussions sont gardées dans un historique.

**Les huit outils**, dans cet ordre partout dans l'application :

| Outil | Ce qu'il fait | Pensé surtout pour |
| --- | --- | --- |
| **Écrire un mail** | Rédige le mail à partir du destinataire, de l'objectif, de l'idée et du ton | Toutes les démarches |
| **Faire mes devoirs** | Explique la consigne pas à pas et pose des questions pour avancer, sans faire le devoir à la place ; historique des devoirs | Tous les dys |
| **Lire** | Lit une photo, un fichier ou un texte collé, à voix haute ; simplifie, explique un mot, résume | Dyslexie |
| **Écrire** | On dicte, il corrige l'orthographe et la structure et explique chaque faute | Dysgraphie |
| **Calculer** | Décompose un calcul, une facture ou un tableau étape par étape | Dyscalculie |
| **Organiser** | Découpe une tâche du quotidien en petites étapes à cocher | Dyspraxie |
| **Reformuler** | On dit son idée en vrac, il la remet au propre, en version longue et courte | Dysphasie |
| **S'entraîner** | Joue le recruteur, le médecin ou le référent handicap, et conseille après chaque réponse | Les rendez-vous qui comptent |

**S'entraîner, le préparateur d'entretien.** Un scénario à choisir (service handicap, orthophoniste, entretien d'embauche, RQTH chez Cap emploi), puis une conversation où Lio pose les questions probables, laisse reformuler et corrige doucement : « essaie plus court », « reformule sans dire que tu es nulle en maths ». Préparer à l'oral plutôt que remplir un formulaire : quelqu'un qui bloque à l'oral sous stress a besoin de s'entraîner, pas d'écrire.

**Techniquement.** Une seule brique IA : dictée, modèle de langage avec une consigne par outil, synthèse vocale. Le détail est dans `IA - Lio.md`.

---

## 6 · Boutique dys

**L'idée.** Un catalogue du matériel qui aide au quotidien : règles de lecture, stylos ergonomiques, calculatrices parlantes, minuteurs, casques antibruit, logiciels de dictée ou de synthèse vocale.

**Le but.** Savoir quoi acheter, et où, sans passer des soirées à comparer des sites spécialisés.

**À l'écran.** Six rayons (lire, écrire, compter, s'organiser, se concentrer, ordinateur et téléphone), une recherche, des filtres par type de dys et par prix, un tri, une fiche par produit avec sa fourchette de prix et les marchands, et « Ma liste » pour garder des produits de côté.

**Pourquoi ça compte.** Pass'Dys ne vend rien : chaque produit renvoie vers les marchands, ce qui évite tout conflit d'intérêt. La boutique est réservée aux comptes parent et adulte ; un compte enfant (primaire, collège, lycée) ne la voit pas.

---

## 7 · Le socle, invisible mais décisif

**L'inscription.** Un écran d'accueil où Lio se présente, puis cinq étapes : confort de lecture (avec aperçu en direct), étape de vie, difficultés (lire, écrire, compter, parler, s'organiser), points et niveaux oui ou non, création du compte.

**Le confort de lecture.** Police (Atkinson, Figtree, OpenDyslexic), taille, espacement, contraste renforcé, thème clair ou sombre, guide de lecture, réduction des animations, voix et vitesse de Lio. Des réglages rapides par âge (primaire, collège et lycée, adulte). Réglé une fois à l'inscription, appliqué partout. Le son est coupé par défaut, rien n'est lu automatiquement.

**L'accueil.** Bonjour, niveau, un résumé court de la semaine, la prochaine étape à faire, et les huit outils.

**Le partage.** La personne choisit qui voit quoi : parent, professeur, soignant ou autre invité. Elle peut tout révoquer, et le journal des accès montre qui a consulté quoi.

**Le compte parent.** Vouvoiement, carte de besoins de l'enfant, suivi des démarches et du coffre partagé. Pas d'accès aux outils de Lio, qui sont ceux de l'enfant.

**Les points et niveaux.** Des points à chaque étape franchie et un niveau, désactivables dans les réglages. Assez pour encourager, jamais assez pour infantiliser.

**Les rappels.** Dans l'application et par e-mail, réglables.

**La conformité.** Mentions légales, CGU, politique de confidentialité, bandeau cookies, export et suppression des données, déclaration d'accessibilité (auto-évaluation honnête), démarche d'éco-conception.

---

## Les quatre parcours à montrer

| Persona | Le parcours de démonstration |
| --- | --- |
| **Lucas**, 14 ans, collégien | Son PAP qui avance, Lio qui lit pour réviser, une bibliothèque avec des livres audio |
| **Manon**, 20 ans, étudiante | Aménagement d'examens à la fac, étape par étape, et préparation du rendez-vous avec S'entraîner |
| **Camille**, 27 ans, salariée | Demande de RQTH et mail à l'employeur écrit avec Lio |
| **Julien**, 45 ans, parent | Suivi du PAP et du dossier MDPH de son enfant, coffre partagé, rappels |

---

## Ce qui est volontairement exclu

- **Pas de disponibilités de rendez-vous en temps réel.** L'API Doctolib est réservée aux partenaires accrédités : on affiche les coordonnées officielles et un lien sortant.
- **Pas de certification HDS.** Hors de portée d'un projet étudiant : données fictives en démonstration, et le prérequis identifié pour un passage en production.
- **Pas de contribution des utilisateurs sur la carte.** Les lieux viennent des données ouvertes et de ma curation ; pas de proposition de lieu ni de modération.
- **Pas de séries de jours ni de badges.** Points et niveaux seulement.
- **Aucune vente.** La boutique renvoie vers les marchands.
- **Aucun diagnostic affiché.** Jamais, nulle part.
