# Toutes les features à coder

Liste alignée sur la maquette (https://djelines.github.io/Pass-DYS_Proto/). La mention *(pas encore dans la maquette)* signale ce qui est prévu mais pas encore maquetté.

## 0 · Socle

- [ ]  Écran d'accueil de l'inscription : Lio se présente, on clique sur « C'est parti »
- [ ]  Inscription 1/5 : confort de lecture, avec aperçu en direct
- [ ]  Inscription 2/5 : étape de vie (primaire, collège, lycée, études sup., vie active, parent)
- [ ]  Inscription 3/5 : difficultés (lire, écrire, compter, parler, s'organiser)
- [ ]  Inscription 4/5 : points et niveaux, oui ou non
- [ ]  Inscription 5/5 : création du compte (e-mail, mot de passe)
- [ ]  Connexion + mot de passe oublié
- [ ]  Accord d'un parent avant 15 ans, demandé à l'inscription *(pas encore dans la maquette)*
- [ ]  Rôles : enfant (primaire, collège, lycée), adulte, parent ; vouvoiement pour le parent
- [ ]  Confort de lecture appliqué partout : police (Atkinson, Figtree, OpenDyslexic), taille, espacement, contraste, thème clair ou sombre, guide de lecture, animations réduites, voix et vitesse
- [ ]  Réglages rapides par âge : primaire, collège et lycée, adulte
- [ ]  Son coupé par défaut, aucune lecture automatique
- [ ]  Réglages en dix catégories, avec recherche
- [ ]  Rappels dans l'application et par e-mail

## 1 · Démarches — le cœur

- [ ]  Catalogue de modèles : aménagement d'examens, PAP, PPS, dossier MDPH, RQTH, aménagement de poste, démarche libre
- [ ]  Modèles proposés selon l'étape de vie *(pas encore dans la maquette : tous les modèles sont proposés)*
- [ ]  Création d'une démarche à partir d'un modèle : étapes, documents attendus, échéances
- [ ]  Tableau en quatre colonnes : à faire, en cours, en attente d'une réponse, fait
- [ ]  Étape : titre, description, échéance, liste à cocher, étiquettes, personnes assignées
- [ ]  Déplacer une étape d'une colonne à l'autre, avec annulation
- [ ]  Membres d'une démarche et droits (voir ou modifier)
- [ ]  Source officielle et lieu affichés pour chaque démarche
- [ ]  Calendrier des rendez-vous, ajout d'un rendez-vous
- [ ]  Import d'un agenda (.ics)
- [ ]  Prochaine étape et progression affichées à l'accueil
- [ ]  Rattacher un document du coffre à une étape *(pas encore dans la maquette)*

## 2 · Carte de besoins

- [ ]  Besoins proposés selon l'étape de vie
- [ ]  Activer ou désactiver chaque besoin
- [ ]  Écrire un besoin personnalisé
- [ ]  Aperçu de la carte, sans diagnostic affiché
- [ ]  Carte de l'enfant pour un compte parent
- [ ]  Montrer la carte en plein écran
- [ ]  Partage par QR code
- [ ]  Partage par lien privé daté, désactivable
- [ ]  Export PDF imprimable

## 3 · Coffre

- [ ]  Dossiers : Fac, Bilans, MDPH, PAP et PPS, RQTH
- [ ]  Ajouter un document (photo ou fichier)
- [ ]  Recherche et filtres : tous, partagés, à renouveler (plus d'un an)
- [ ]  Aperçu, téléchargement et suppression
- [ ]  Partage document par document, et retrait du partage
- [ ]  Accord explicite pour les données de santé, demandé à l'ajout d'un document *(pas encore dans la maquette)*
- [ ]  Chiffrement au repos (AES-256-GCM) + données fictives en démo
- [ ]  Mention « HDS non implémenté en MVP »

## 4 · Autour de moi

- [ ]  Une seule liste de lieux, vue en carte ou en annuaire
- [ ]  Carte avec géolocalisation et distance
- [ ]  Familles : soignants, bilans, études (services handicap, ULIS), lecture, associations
- [ ]  Filtres : ouvert maintenant, nouveaux patients, secteur 1, tiers payant
- [ ]  Fiche d'un lieu : adresse, distance, horaires, services, appeler, itinéraire
- [ ]  Lien sortant vers la prise de rendez-vous du praticien *(pas encore dans la maquette)*
- [ ]  Import et curation des données ouvertes (Annuaire Santé, data.gouv.fr, Bibliothèques Sonores)
- [ ]  Source affichée pour chaque lieu *(pas encore dans la maquette)*

## 5 · Lio, le compagnon

- [ ]  Demander à Lio : comprendre une demande et ouvrir le bon outil
- [ ]  Historique des discussions (Demander à Lio et Faire mes devoirs seulement)
- [ ]  Brique commune : dictée → modèle de langage → synthèse vocale
- [ ]  Une consigne par outil, la même pour tous les profils
- [ ]  Écrire un mail : destinataire, objectif, idée, ton ; copier, envoyer, écouter
- [ ]  Faire mes devoirs : expliquer la consigne pas à pas, sans faire le devoir à la place
- [ ]  Lire : photo, fichier ou texte collé ; lire à voix haute, simplifier, expliquer un mot, résumer
- [ ]  Écrire : dictée corrigée, chaque faute expliquée
- [ ]  Calculer : extraire le calcul, le faire faire au serveur, l'expliquer pas à pas
- [ ]  Organiser : découper une tâche en étapes à cocher
- [ ]  Reformuler : remettre une idée orale au propre, version longue et courte
- [ ]  S'entraîner : jeu de rôle (service handicap, orthophoniste, entretien d'embauche, RQTH) et conseil après chaque réponse
- [ ]  Pas d'accès aux outils pour le compte parent
- [ ]  Garde-fous : clé d'API côté serveur, limite de questions par jour, ni le profil ni le coffre envoyés au modèle (seulement ce que la personne lui donne)
- [ ]  Dire à l'écran que Lio est une IA, pas seulement dans les CGU *(pas encore dans la maquette)*

## 6 · Boutique dys

- [ ]  Catalogue en six rayons : lire, écrire, compter, s'organiser, se concentrer, ordinateur et téléphone
- [ ]  Recherche dans le catalogue
- [ ]  Filtres (type de dys, prix) et tri (pertinence, prix)
- [ ]  Fiche produit : description, fourchette de prix, liens vers les marchands
- [ ]  « Ma liste » : garder des produits de côté
- [ ]  Aucune vente : uniquement des liens sortants
- [ ]  Réservée aux comptes parent et adulte

## 7 · Partage, points et transverse

- [ ]  Partager son espace avec un parent, un professeur, un soignant ou un autre invité
- [ ]  Révoquer un accès
- [ ]  Points et niveaux, désactivables
- [ ]  Accueil : bonjour, niveau, résumé de la semaine, prochaine étape, les huit outils
- [ ]  Accessibilité RGAA : contrastes, navigation au clavier, lecteur d'écran, déclaration d'accessibilité
- [ ]  Sécurité : authentification, validation des entrées, droits d'accès, requêtes préparées
- [ ]  RGPD : bandeau cookies, consentement, export et suppression de mes données
- [ ]  Effacement des comptes sans connexion depuis 3 ans, avec un e-mail avant
- [ ]  Mesure d'audience anonyme, désactivée par défaut (outil à choisir)
- [ ]  Pages légales : mentions, CGU, CGV, confidentialité, éco-conception
- [ ]  Responsive : ordinateur, tablette, téléphone

## 8 · Parcours à démontrer au jury

- [ ]  Lucas, 14 ans : PAP, Lio qui lit, bibliothèque avec livres audio
- [ ]  Manon, 20 ans : aménagement d'examens à la fac et préparation du rendez-vous
- [ ]  Camille, 27 ans : RQTH et mail à l'employeur
- [ ]  Julien, parent : suivi du PAP et du dossier MDPH, coffre partagé
