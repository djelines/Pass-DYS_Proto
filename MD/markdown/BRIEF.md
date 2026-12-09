# BRIEF

# Pass'Dys — contexte du projet

---

## Conventions

On parle français, sans emoji nulle part : ni dans les documents, ni dans l'interface. Le nom du projet est **Pass'Dys** (Dys'Pass et Passerelle sont d'anciens noms).

Les personas sont ceux de l'Analyse Agile : **Lucas** (14 ans, collégien), **Manon** (20 ans, étudiante), **Camille** (27 ans, salariée) et **Julien** (45 ans, parent). Les comptes de démonstration de la maquette gardent d'autres prénoms : Léa (collège), Adam Charfi (étudiant, compte par défaut), Sofia (salariée) et Amadou (parent de Léa).

---

## Le projet en trois phrases

Pass'Dys est un **compagnon numérique pour les personnes dys** (dyslexie, dyscalculie, dysphasie, dyspraxie, dysgraphie). Il les accompagne **du primaire jusqu'à l'emploi**, sur téléphone et sur ordinateur, et embarque le parent quand il y en a un.

Ce qui le distingue : les outils existants s'arrêtent au bac. À la fac, les aménagements ne suivent pas automatiquement et il faut refaire une demande ; au travail, cela s'appelle la RQTH, et personne ne prévient. Pass'Dys suit **la personne**, pas l'établissement.

Principe fondateur : on affiche **des besoins concrets, jamais un diagnostic**.

---

## Le périmètre, tel que la maquette l'organise

1. **Démarches, le cœur du projet.** Aménagement d'examens, PAP, PPS, dossier MDPH, RQTH, aménagement de poste. Chaque démarche est un tableau à étapes (à faire, en cours, en attente d'une réponse, fait), avec échéances, documents attendus, source officielle, calendrier des rendez-vous et partage avec le parent.
2. **Carte de besoins.** Besoins proposés selon l'étape de vie, montrée en plein écran ou partagée par QR code, lien daté révocable ou PDF.
3. **Coffre.** Documents rangés par dossier (Fac, Bilans, MDPH, PAP et PPS, RQTH), chiffrés, partagés document par document.
4. **Autour de moi.** Les mêmes lieux en carte ou en annuaire : soignants, centres de bilan, services handicap et dispositifs ULIS, bibliothèques adaptées, associations. Lien sortant vers la prise de rendez-vous du praticien (à ajouter à la maquette).
5. **Lio, le compagnon.** « Demander à Lio » comprend une demande et oriente vers le bon outil. Huit outils : Écrire un mail, Faire mes devoirs, Lire, Écrire, Calculer, Organiser, Reformuler, S'entraîner.
6. **Boutique dys.** Catalogue de matériel adapté en six rayons, sans aucune vente : chaque produit renvoie vers les marchands. Réservée aux comptes parent et adulte.
7. **Le socle.** Inscription en cinq étapes, confort de lecture appliqué partout, partage révocable (parent, professeur, soignant), rappels, points et niveaux désactivables, mentions légales, cookies et déclaration d'accessibilité.

Le détail de chaque partie est dans `Features.md`, la liste à coder dans `Toutes les features à coder.md`.

---

## Trois murs techniques déjà tranchés — ne pas les rouvrir

- **Pas d'API Doctolib** (réservée aux partenaires accrédités) → Annuaire Santé de la CNAM + lien sortant vers la fiche.
- **Pas de certification HDS** pour un projet étudiant → données fictives en démonstration, et mention explicite « HDS non implémenté en MVP, prérequis identifié pour la production ».
- **Pas d'API « bibliothèques dys »** → croisement data.gouv.fr + Bibliothèques Sonores, puis curation par moi.

Le détail est dans `Contraintes.md`.

---

## Modèle économique

Pas encore tranché. Pistes retenues : publicité et version payante (coffre, rédaction de mail, voix de synthèse premium). Pour le jury, tout est gratuit et les données sont fictives ; les CGV de la maquette décrivent un service gratuit.

---

## La direction artistique

**Couleurs** — fond crème, vert d'eau `#97D4D0`, bleu nuit `#34475F`, encre `#3E3A63`, post-it `#FBE7A1`, corail `#F9CDB7`, bleu pâle `#D2E2F6`. Par rubrique : démarches `#3B64A8`, Lio `#2F7F77`, autour de moi `#B4533A`, coffre `#8A6412`, MDPH `#6552C9`. Les couleurs fixes sont dans `palette.mjs` et les couleurs de thème (clair et sombre) dans les jetons CSS.

**Typographie** — Figtree pour les titres, Atkinson Hyperlegible pour le texte. Dans les réglages, l'utilisateur choisit sa police de lecture entre Atkinson, Figtree et OpenDyslexic.

**Formes** — rayons 8 / 12 / 16 / 999 px, grille de 8, bordures fines, fond blanc pour les cartes. Les boutons ont un relief net : une bordure basse plus foncée, sans flou.

**Interdits** — aucune ombre floue décorative (seules les fenêtres et menus en ont une, discrète), aucun dégradé, aucun effet verre ou néon, aucun emoji, aucune photo de banque d'images dans l'application, jamais de texte blanc sur vert d'eau (contraste 1,66), jamais de vocabulaire médical affiché.

**Ton** — tutoiement pour la personne, vouvoiement pour le compte parent. Phrases courtes, une action claire. Jamais « Bravo champion ! », jamais « Veuillez compléter votre dossier ».

---

## Où ça en est

- Prototype cliquable en ligne : https://djelines.github.io/Pass-DYS_Proto/ (vitrine, inscription, application, informations légales).
- Maquette Figma : 24 écrans de l'application, 8 de l'inscription, et la vitrine.
- Analyse : personas, empathy maps, elevator pitch, impact mapping et arbre fonctionnel dans `Analyse Agile/`.

---

## Ce qu'exige le titre CDA

Couvrir **3 activités-types et 11 compétences** : environnement de travail, interfaces, composants métier, gestion de projet, analyse et maquettage, architecture en couches, base relationnelle, accès aux données (pour Pass'Dys, les référents ont validé SQL seul), plan de tests, documentation de déploiement, CI/CD. Le détail est dans `Critères du titre CDA.md`.

**Livrables** : dossier écrit de 40 à 60 pages et un diaporama.
**Examen** : 2 h 15 — présentation 40 min, entretien technique 45 min, questionnaire 30 min (documentation technique en anglais), entretien final 20 min.
**Jalons** : point d'étape les 4 et 11 février 2027, rendu final les 24 et 25 mai 2027. Référents : Thibaud et Robin.

---

## Ce qui reste à faire

Le développement, cette année. Et des tests avec de vraies personnes dys.
