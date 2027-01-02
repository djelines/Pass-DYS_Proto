<div align="center">

# Les features de Pass'Dys

### 6 parties, 1 socle, 2 profils, 4 parcours complets

</div>

---

## Sommaire

1. [Vue d'ensemble](#vue-densemble)
2. [Inscription](#0-inscription)
3. [Démarches](#1-démarches--le-cœur)
4. [Carte de besoins](#2-carte-de-besoins)
5. [Coffre](#3-coffre)
6. [Autour de moi](#4-autour-de-moi)
7. [Lio](#5-lio--8-outils)
8. [Boutique dys](#6-boutique-dys)
9. [Socle et partage](#7-socle-et-partage)
10. [Les 2 profils](#les-2-profils)
11. [Parcours complets](#parcours-complets)
12. [Volontairement exclu](#volontairement-exclu)

---

## Vue d'ensemble

```mermaid
flowchart TD
    I["<b>Inscription</b><br/>5 étapes"] --> H(("<b>Accueil</b>"))
    H --> D["<b>Démarches</b>"]
    H --> O["<b>Outils de Lio</b>"]
    H --> C["<b>Coffre</b>"]
    H --> A["<b>Autour de moi</b>"]
    H --> L["<b>Demander à Lio</b>"]
    H --> K["<b>Compte</b>"]
    K --> B["<b>Carte de besoins</b>"]
    H --> S["<b>Boutique dys</b>"]
    K --> R["<b>Réglages</b>"]
    K --> P["<b>Partage</b>"]
    L -. ouvre le bon outil .-> O
    D -. documents .-> C
    O -. mail .-> D
    classDef start fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    classDef home fill:#34475F,stroke:#34475F,color:#FFFFFF
    classDef page fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    classDef lio fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    class I start
    class H home
    class D,C,A,K,B,S,R,P page
    class O,L lio
```

- **Ordinateur** · onglets Accueil, Démarches, Autour de moi, Coffre, Outils, Boutique, et le bouton « Demander à Lio »
- **Téléphone** · barre en bas, **Lio au centre**
- **Accueil** · bonjour, niveau, résumé de la semaine, prochaine étape, les 8 outils
- **Accès** · tout le monde a accès à toutes les pages, parent compris

---

## 0. Inscription

> En deux minutes, l'appli est **réglée pour la personne** avant même qu'elle ait un compte.

```mermaid
flowchart LR
    W["<b>Lio se présente</b><br/>« C'est parti »"] --> S1["<b>1/5</b><br/>Confort de lecture<br/><i>aperçu en direct</i>"]
    W -. "« J'ai déjà un carnet »" .-> CO["<b>Connexion</b><br/>mot de passe oublié"] --> H(("Accueil"))
    S1 --> S2["<b>2/5</b><br/>Pour qui ?<br/><i>pour moi · pour mon enfant</i>"]
    S2 --> S3["<b>3/5</b><br/>Difficultés<br/><i>lire · écrire · compter<br/>parler · s'organiser</i>"]
    S3 --> S4["<b>4/5</b><br/>Points<br/><i>oui ou non</i>"]
    S4 --> S5["<b>5/5</b><br/>E-mail, mot de passe,<br/>conditions d'utilisation"]
    S5 --> H
    style W fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style H fill:#34475F,stroke:#34475F,color:#FFFFFF
    classDef etape fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class S1,S2,S3,S4,S5,CO etape
```

- Le **confort de lecture** choisi à l'étape 1 s'applique tout de suite à toutes les pages suivantes
- Les étapes **1 et 3** peuvent être passées
- Un parent peut donner le **prénom de son enfant**, sans obligation
- Les **difficultés** sont enregistrées, mais l'accueil ne change pas
- Il faut accepter les **conditions d'utilisation** pour créer le compte
- **Moins de 15 ans** · l'accord d'un parent sera décidé plus tard

---

## 1. Démarches · le cœur

> Un dossier de vingt pages devient **une action à faire aujourd'hui**.

### Ce qu'il y a dedans

```mermaid
flowchart TD
    D(("<b>Démarches</b>")) --> M["<b>Modèles</b>"]
    D --> T["<b>Tableau</b>"]
    D --> E["<b>Étape</b>"]
    D --> P["<b>Membres</b>"]
    D --> C["<b>Calendrier</b>"]
    M --> M1["Aménagement d'examens"]
    M --> M2["PAP"]
    M --> M7["PPS"]
    M --> M3["Dossier MDPH"]
    M --> M4["RQTH"]
    M --> M5["Aménagement de poste"]
    M --> M6["Démarche libre"]
    T --> T1["4 colonnes au départ<br/>ajouter, renommer, supprimer"]
    T --> T2["Glisser une étape<br/>avec annulation"]
    T --> T3["Menu « Déplacer »<br/>sans glisser"]
    T --> T4["Filtre par personne<br/>toutes · les miennes<br/>celles d'un membre"]
    E --> E1["Échéance"]
    E --> E2["Liste à cocher"]
    E --> E3["Étiquettes<br/>4 par défaut pour tous<br/>+ les siennes (nom et couleur)"]
    E --> E4["Un seul responsable<br/>le créateur au départ"]
    E --> E5["Document du coffre"]
    E --> E6["« Rédiger avec Lio »<br/>« Proposer une liste »"]
    P --> P3["Inviter par e-mail"]
    P --> P1["Voir ou modifier"]
    P --> P2["Retirer l'accès"]
    C --> C1["Rendez-vous"]
    C --> C2["Import .ics"]
    C --> C3["Rappels appli<br/>et e-mail"]
    style D fill:#3B64A8,stroke:#3B64A8,color:#FFFFFF
    classDef n1 fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    classDef n2 fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class M,T,E,P,C n1
    class M1,M2,M3,M4,M5,M6,M7,T1,T2,T3,T4,E1,E2,E3,E4,E5,E6,P1,P2,P3,C1,C2,C3 n2
```

### La vie d'une étape

```mermaid
flowchart LR
    A["<b>À faire</b>"] --> B["<b>En cours</b>"] --> C["<b>En attente</b><br/>d'une réponse"] --> D["<b>Fait</b>"]
    C -. relance .-> B
    style A fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style B fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style C fill:#F9CDB7,stroke:#3E3A63,color:#3E3A63
    style D fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
```

### Exemple : un dossier MDPH

```mermaid
flowchart TD
    M["Choisir le modèle<br/><b>Dossier MDPH</b>"] --> G["L'appli crée 5 étapes<br/>avec documents et échéances"]
    G --> E1["1. Remplir le formulaire<br/><i>Cerfa 15692, Lio aide à rédiger</i>"]
    E1 --> E2["2. Certificat médical<br/><i>Cerfa 15695, moins d'un an</i>"]
    E2 --> E3["3. Rassembler les pièces<br/><i>identité, domicile</i>"]
    E3 --> E4["4. Déposer le dossier<br/><i>en ligne, par courrier ou sur place</i>"]
    E4 --> E5["5. Attendre la réponse<br/><i>colonne En attente</i>"]
    E5 --> F(("<b>Fait</b>"))
    style M fill:#3B64A8,stroke:#3B64A8,color:#FFFFFF
    style F fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    classDef st fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class G,E1,E2,E3,E4,E5 st
```

> Étapes tirées de [service-public.gouv.fr](https://www.service-public.gouv.fr/particuliers/vosdroits/R19993) et de [monparcourshandicap.gouv.fr](https://www.monparcourshandicap.gouv.fr/aides/le-depot-du-dossier-et-le-traitement-de-la-demande-par-la-maison-departementale-des-personnes).

- Les **7 modèles** sont visibles par tout le monde
- La **source officielle** est toujours affichée, et reprise dans le texte de « Rédiger avec Lio » : service-public.gouv.fr, monparcourshandicap.gouv.fr, agefiph.fr
- La **prochaine étape** et la progression remontent à l'accueil
- Une démarche **appartient à la personne qui l'a créée**. Elle peut la partager, en lecture ou en modification, démarche par démarche
- On peut **supprimer** une démarche, une étape ou un rendez-vous
- Les **étiquettes** : 4 par défaut (documents, rendez-vous, courrier, urgent), les mêmes pour tout le monde, qu'on ne peut pas supprimer. Chacun peut aussi créer ses propres étiquettes (un nom et une couleur) et les supprimer
- L'appli **refuse** deux démarches avec le même nom chez la même personne, et le dit clairement

---

## 2. Carte de besoins

> Dire ce qui aide **sans se justifier**, et sans jamais afficher de diagnostic.

```mermaid
flowchart TD
    B(("<b>Carte de besoins</b>")) --> E["<b>Contenu</b>"]
    B --> V["<b>Affichage</b>"]
    B --> S["<b>Partage</b>"]
    E --> E1["Besoins proposés<br/>selon la situation choisie<br/>sur la carte"]
    E --> E2["Activer · désactiver"]
    E --> E3["Écrire les siens"]
    V --> V1["Aperçu"]
    V --> V2["Plein écran"]
    V --> V3["Carte de l'enfant<br/>pour le parent"]
    S --> S1["QR code"]
    S --> S2["Lien privé désactivable<br/>24 heures, 7 jours<br/>ou 30 jours"]
    S --> S3["PDF"]
    style B fill:#6552C9,stroke:#6552C9,color:#FFFFFF
    classDef n1 fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    classDef n2 fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class E,V,S n1
    class E1,E2,E3,V1,V2,V3,S1,S2,S3 n2
```

**Exemple de carte, pour un collégien**
- Plus de temps pendant les contrôles
- Consignes lues à voix haute
- Polycopiés en police plus grande
- Pas de lecture à voix haute devant la classe
- Utiliser un ordinateur pour écrire

---

## 3. Coffre

> Ne plus chercher ses papiers **à chaque rentrée**.

```mermaid
flowchart TD
    C(("<b>Coffre</b>")) --> D["<b>Dossiers</b>"]
    C --> A["<b>Ajouter</b>"]
    C --> T["<b>Trouver</b>"]
    C --> P["<b>Partager</b>"]
    D --> D1["Fac"]
    D --> D2["Bilans"]
    D --> D3["MDPH"]
    D --> D4["PAP et PPS"]
    D --> D5["RQTH"]
    D --> D6["Nouveau dossier<br/>nom et couleur"]
    A --> A1["Photo"]
    A --> A2["Fichier<br/>ou glisser-déposer"]
    A --> A3["Accord pour<br/>les données de santé"]
    T --> T1["Recherche"]
    T --> T2["Filtres : tous,<br/>partagés, à renouveler"]
    T --> T3["Aperçu ·<br/>téléchargement"]
    T --> T4["Écouter<br/>un document"]
    P --> P1["Document<br/>par document"]
    P --> P2["Qui a accès"]
    P --> P3["Retirer l'accès"]
    P --> P4["« Ce que voit telle personne »<br/>tous ses accès<br/>au même endroit"]
    style C fill:#8A6412,stroke:#8A6412,color:#FFFFFF
    classDef n1 fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    classDef n2 fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class D,A,T,P n1
    class D1,D2,D3,D4,D5,D6,A1,A2,A3,T1,T2,T3,T4,P1,P2,P3,P4 n2
```

```mermaid
flowchart LR
    P["Photo du<br/>certificat"] --> R["Rangé dans<br/><b>Bilans</b>"] --> L["Rattaché à l'étape<br/>de la démarche"] --> S["Partagé avec<br/>le service handicap"] --> X["Accès retiré<br/>après le rendez-vous"]
    style P fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style R fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style L fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    style S fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style X fill:#F9CDB7,stroke:#3E3A63,color:#3E3A63
```

- **Chiffré** et privé par défaut
- L'**accord pour les données de santé** est demandé au moment d'ajouter le document
- Un document peut être **renommé, déplacé ou supprimé**, avec annulation
- Un document du coffre peut être **joint à une étape** d'une démarche
- Un document de plus d'un an passe dans le filtre **à renouveler**
- Données fictives pour la démo, avec la mention « HDS non implémenté en MVP »

---

## 4. Autour de moi

> Rendre visible une offre **que personne ne trouve**, surtout les bilans adultes.

```mermaid
flowchart TD
    A(("<b>Autour de moi</b>")) --> F["<b>Familles</b>"]
    A --> V["<b>Vues</b>"]
    A --> X["<b>Recherche<br/>et filtres</b>"]
    A --> K["<b>Fiche d'un lieu</b>"]
    F --> F1["Soignants"]
    F --> F2["Bilans"]
    F --> F3["Études<br/>services handicap · ULIS"]
    F --> F4["Lecture<br/>bibliothèques, livres audio"]
    F --> F5["Associations"]
    V --> V1["Carte<br/>géolocalisation, distance"]
    V --> V2["Annuaire"]
    X --> X5["Recherche par nom,<br/>métier ou adresse"]
    X --> X1["Ouvert maintenant"]
    X --> X2["Nouveaux patients"]
    X --> X3["Secteur 1"]
    X --> X4["Tiers payant"]
    K --> K1["Adresse, horaires<br/>de toute la semaine"]
    K --> K2["Services"]
    K --> K3["Appeler"]
    K --> K4["Itinéraire"]
    K --> K5["Prendre rendez-vous<br/>lien sortant"]
    K --> K6["Partager le lieu"]
    style A fill:#B4533A,stroke:#B4533A,color:#FFFFFF
    classDef n1 fill:#F9CDB7,stroke:#3E3A63,color:#3E3A63
    classDef n2 fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class F,V,X,K n1
    class F1,F2,F3,F4,F5,V1,V2,X1,X2,X3,X4,X5,K1,K2,K3,K4,K5,K6 n2
```

- Données : **Annuaire Santé**, **data.gouv.fr**, **Bibliothèques Sonores**, puis tri à la main
- Démo sur **Cergy**, chaque lieu affiche sa source

---

## 5. Lio · 8 outils

> Un seul compagnon, une voix, **pas huit applications à apprendre**.

### Comment Lio répond

```mermaid
flowchart LR
    U["La personne écrit<br/>ou dicte"] --> L(("<b>Lio</b>")) --> O["Ouvre le<br/>bon outil"] --> R["Réponse à l'écran<br/>et à voix haute"]
    L -. pseudonymisé .-> M["Modèle d'IA<br/>Mistral"]
    style L fill:#2F7F77,stroke:#2F7F77,color:#FFFFFF
    style U fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style O fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style R fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style M fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
```

### Les 8 outils

```mermaid
flowchart TD
    L(("<b>Lio</b>")) --> M["<b>Écrire un mail</b><br/>destinataire, objectif,<br/>idée, ton, longueur,<br/>pièces jointes du coffre"]
    L --> D["<b>Faire mes devoirs</b><br/>consigne pas à pas,<br/>sans faire le devoir"]
    L --> R["<b>Lire</b><br/>voix haute, simplifier, résumer,<br/>syllabes en couleur,<br/>une ligne à la fois · <i>dyslexie</i>"]
    L --> E["<b>Écrire</b><br/>dictée corrigée,<br/>fautes expliquées · <i>dysgraphie</i>"]
    L --> C["<b>Calculer</b><br/>calcul, facture,<br/>tableau · <i>dyscalculie</i>"]
    L --> O["<b>Organiser</b><br/>tâche en étapes<br/>à cocher · <i>dyspraxie</i>"]
    L --> F["<b>Reformuler</b><br/>idée en vrac,<br/>version longue et courte,<br/>phrases prêtes à dire · <i>dysphasie</i>"]
    L --> S["<b>S'entraîner</b><br/>jeu de rôle<br/>et conseils"]
    style L fill:#2F7F77,stroke:#2F7F77,color:#FFFFFF
    classDef outil fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    class M,D,R,E,C,O,F,S outil
```

### Exemple : S'entraîner pour un entretien

```mermaid
flowchart LR
    C["Choisir le scénario<br/><b>Entretien d'embauche</b>"] --> Q["Lio joue<br/>le recruteur"] --> A["La personne<br/>répond à l'oral"] --> F["Lio conseille<br/>« essaie plus court »"] --> B["Bilan<br/><i>à définir plus tard</i>"]
    style C fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style Q fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style A fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style F fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style B fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
```

- **Demander à Lio** · discussion libre, avec l'historique des discussions, aussi pour les devoirs
- **Écrire un mail** · variantes plus court, plus formel, plus simple
- **Lire** · les mots difficiles sont expliqués
- **S'entraîner** · service handicap, orthophoniste, entretien d'embauche, RQTH chez Cap emploi, ou un rendez-vous de son choix
- Garde-fous : clé côté serveur, limite par jour, ni profil ni coffre envoyés au modèle
- L'écran dit clairement que **Lio est une IA**
- **Tout le monde a accès** aux outils, parent compris

---

## 6. Boutique dys

> Savoir **quoi acheter et où**, sans rien vendre.

```mermaid
flowchart LR
    R["<b>6 rayons</b>"] --> F["Recherche, tri par prix<br/>filtres type de dys,<br/>prix, gratuit"] --> P["<b>Fiche produit</b><br/>description,<br/>fourchette de prix"] --> M["Liens vers<br/>les marchands"]
    P --> L["<b>Ma liste</b><br/>total estimé, copie"]
    P --> V["Articles souvent<br/>utilisés avec"]
    style R fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    style F fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style P fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style M fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    style L fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    style V fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
```

- **Aucune vente** : pas de conflit d'intérêt
- Ouverte à **tout le monde**, avec son onglet dans la barre du haut

---

## 7. Socle et partage

```mermaid
flowchart TD
    S(("<b>Socle</b>")) --> C["<b>Confort de lecture</b>"]
    S --> P["<b>Partage</b>"]
    S --> G["<b>Motivation</b>"]
    S --> N["<b>Conformité</b>"]
    C --> C1["Police : Atkinson,<br/>Figtree, OpenDyslexic"]
    C --> C2["Taille, espacement,<br/>contraste, thème"]
    C --> C3["Guide de lecture,<br/>animations réduites"]
    C --> C5["Liens soulignés,<br/>grand curseur"]
    C --> C6["Réglages rapides par âge,<br/>recherche dans les réglages"]
    C --> C4["Voix et vitesse<br/>son coupé par défaut"]
    P --> P1["Parent · professeur<br/>soignant · autre"]
    P --> P3["Au choix : démarches,<br/>rendez-vous, carte,<br/>documents"]
    P --> P4["Par e-mail ou par lien<br/>de 7 jours"]
    P --> P2["Révocable<br/>à tout moment"]
    G --> G1["Points et niveaux<br/>désactivables"]
    G --> G2["Pas de séries<br/>ni de badges"]
    N --> N1["RGAA"]
    N --> N2["RGPD : export<br/>et suppression"]
    N --> N3["Pages légales"]
    N --> N4["Comptes inactifs<br/>effacés après 3 ans"]
    N --> N5["Gestion des cookies"]
    N --> N6["Raccourcis clavier,<br/>signaler un problème"]
    style S fill:#34475F,stroke:#34475F,color:#FFFFFF
    classDef n1 fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    classDef n2 fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class C,P,G,N n1
    class C1,C2,C3,C4,C5,C6,P1,P2,P3,P4,G1,G2,N1,N2,N3,N4,N5,N6 n2
```

---

## Les 2 profils

```mermaid
flowchart LR
    E["<b>Personne dys</b><br/>enfant ou adulte<br/><br/>tutoiement<br/>sa carte, ses démarches"]
    P["<b>Parent</b><br/><br/>vouvoiement<br/>carte de l'enfant<br/>ce qui est partagé avec lui"]
    T["<b>Toutes les pages</b><br/>outils de Lio, boutique,<br/>démarches, coffre, lieux"]
    E --> T
    P --> T
    P -. suit, si la personne le décide .-> E
    style E fill:#D2E2F6,stroke:#3E3A63,color:#3E3A63
    style P fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style T fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
```

- Avoir accès à toutes les pages **ne donne pas accès aux données des autres** : le parent voit seulement ce qui est partagé avec lui

---

## Parcours complets

### Lucas, 14 ans · collégien dyslexique

> Son PAP avance, et il révise sans s'épuiser.

```mermaid
flowchart TD
    A["<b>Inscription</b><br/>police OpenDyslexic,<br/>difficulté : lire"] --> C["<b>Démarches</b><br/>modèle PAP créé,<br/>père invité en lecture"]
    C --> D["<b>Carte de besoins</b><br/>plus de temps, consignes lues"]
    D --> E["Montre la carte en<br/><b>QR code</b> à sa prof"]
    E --> F["<b>Lio · Lire</b><br/>photo de la leçon d'histoire,<br/>lue à voix haute et résumée"]
    F --> G["<b>Autour de moi</b><br/>bibliothèque avec<br/>livres audio près de Cergy"]
    G --> H(("<b>+ 20 points</b><br/>niveau 2"))
    style A fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style H fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    classDef st fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class C,D,E,F,G st
```

### Manon, 20 ans · étudiante en licence

> Elle retrouve à la fac ses aménagements du lycée, et prépare son rendez-vous.

```mermaid
flowchart TD
    A["<b>Accueil</b><br/>prochaine étape :<br/>3 documents avant samedi"] --> B["<b>Démarches</b><br/>modèle Aménagement d'examens"]
    B --> C["<b>Coffre</b><br/>bilan orthophonique<br/>déjà rangé dans Bilans"]
    C --> D["Certificat médical :<br/>une <b>photo</b>"]
    D --> E["<b>Lio · Écrire un mail</b><br/>dicté en vrac,<br/>remis au propre"]
    E --> F["Documents <b>partagés</b><br/>avec le service handicap"]
    F --> G["<b>Lio · S'entraîner</b><br/>scénario service handicap"]
    G --> H["Rendez-vous noté<br/>dans le <b>calendrier</b>"]
    H --> I(("<b>Fait</b><br/>son père voit<br/>l'étape passer"))
    style A fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style I fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    classDef st fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class B,C,D,E,F,G,H st
```

### Camille, 27 ans · salariée

> Elle obtient sa RQTH et en parle à son employeur sans se sentir illégitime.

```mermaid
flowchart TD
    A["<b>Démarches</b><br/>modèle RQTH"] --> B["Sources affichées :<br/>monparcourshandicap.gouv.fr<br/>service-public.gouv.fr"]
    B --> C["<b>Autour de moi</b><br/>filtre Bilans adultes,<br/>secteur 1"]
    C --> D["Bilan fait,<br/>rangé dans le <b>Coffre</b>"]
    D --> E["Dossier envoyé,<br/>colonne <b>En attente</b>"]
    E --> F["RQTH reçue :<br/>étape <b>Fait</b>"]
    F --> G["<b>Démarches</b><br/>modèle Aménagement de poste"]
    G --> H["<b>Lio · Écrire un mail</b><br/>à son employeur,<br/>ton professionnel"]
    H --> I["<b>Lio · S'entraîner</b><br/>rendez-vous RQTH<br/>chez Cap emploi"]
    I --> J(("<b>Poste aménagé</b>"))
    style A fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style J fill:#97D4D0,stroke:#3E3A63,color:#3E3A63
    classDef st fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class B,C,D,E,F,G,H,I st
```

### Julien, 45 ans · parent de Lucas

> Il suit le PAP et la MDPH sans chercher les papiers, et sans prendre la main.

```mermaid
flowchart TD
    A["<b>Invitation</b><br/>Lucas partage son espace"] --> B["<b>Accueil parent</b><br/>vouvoiement,<br/>toutes les pages"]
    B --> C["<b>Démarches</b><br/>PAP en lecture,<br/>MDPH en modification"]
    C --> D["Coche l'étape<br/>« Certificat médical »"]
    D --> E["<b>Rappel</b> par e-mail :<br/>dossier MDPH à envoyer"]
    E --> F["<b>Coffre partagé</b><br/>retrouve le bilan<br/>en 10 secondes"]
    F --> G["<b>Boutique</b><br/>règle de lecture,<br/>ajoutée à Ma liste"]
    G --> H(("Lucas peut<br/><b>retirer l'accès</b><br/>à tout moment"))
    style A fill:#FBE7A1,stroke:#3E3A63,color:#3E3A63
    style H fill:#F9CDB7,stroke:#3E3A63,color:#3E3A63
    classDef st fill:#FFFFFF,stroke:#3E3A63,color:#3E3A63
    class B,C,D,E,F,G st
```

---

## Volontairement exclu

- **Disponibilités en temps réel** · l'API Doctolib est réservée, on met un lien sortant
- **Certification HDS** · hors de portée, données fictives
- **Contribution des utilisateurs sur la carte** · curation seule
- **Séries de jours et badges** · points et niveaux seulement
- **Vente** · la boutique renvoie vers les marchands
- **Diagnostic affiché** · jamais, nulle part
