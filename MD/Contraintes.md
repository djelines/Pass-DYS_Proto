# Contraintes

Trois limites techniques et réglementaires ont été étudiées et tranchées. Elles ne bloquent pas le projet : chacune a une solution de remplacement.

---

## 1. Lieux adaptés aux dys : pas d'API toute faite

**Le constat.** Il n'existe pas d'API unique des « bibliothèques dys » ni des lieux adaptés. Plusieurs bases ouvertes sont exploitables :

- **data.gouv.fr** recense les bibliothèques publiques et une partie de leurs services (fonds « facile à lire », supports adaptés) ;
- le réseau **Bibliothèques Sonores** (Association Valentin Haüy) référence les points d'accès aux livres audio ;
- l'**Annuaire Santé** de la CNAM donne les professionnels de santé (voir point 2).

Aucune n'est spécifique aux dys.

**La solution.** Croiser ces sources, puis vérifier et enrichir chaque lieu à la main avec des critères propres à Pass'Dys (livres audio, format DAISY, bilans adultes, secteur 1…). Les utilisateurs ne proposent pas de lieux : pas de contribution, donc pas de modération à gérer. La démonstration porte sur Cergy.

---

## 2. Doctolib : pas d'accès à l'API

**Le constat.** L'API Doctolib est réservée aux partenaires accrédités, dans le cadre d'un accord commercial. Un développeur indépendant ou un projet étudiant ne peut pas l'obtenir.

**La solution.** L'**Annuaire Santé** de la CNAM (API officielle et gratuite : nom, adresse, spécialité) alimente l'annuaire, avec un lien sortant vers la page de prise de rendez-vous du praticien. Aucune disponibilité n'est affichée dans l'application. La personne peut en revanche importer dans son calendrier le fichier d'agenda (.ics) que Doctolib lui donne.

---

## 3. Certification HDS : hors de portée pour le projet

**Le constat.** La certification HDS (hébergeur de données de santé) n'est pas une autorisation qu'on demande. C'est un audit mené par un organisme accrédité par le COFRAC, en deux temps (audit documentaire, puis audit sur site), après des mois de préparation. Le certificat vaut trois ans, avec un audit de surveillance chaque année. Le coût et l'organisation demandés sont hors de portée d'un projet étudiant, quel que soit son statut.

**La solution.**

- Le coffre est codé normalement : API NestJS, fichiers sur un stockage compatible S3 (MinIO en local), chiffrés par l'application en AES-256-GCM.
- La démonstration utilise des **données fictives** (faux bilans, faux PAP).
- La mention « hébergement HDS non implémenté en MVP, prérequis identifié pour un passage en production » figure dans les informations légales de la maquette (mentions légales, hébergement) et doit figurer dans le dossier.
- Pour un vrai lancement, les hébergeurs prévus (OVH, Scaleway) proposent des offres certifiées HDS.

---

## Ce qui reste réalisable sans blocage

Tout le reste : les démarches, la carte de besoins, le coffre, Autour de moi, Lio et ses outils, la boutique. Les trois limites dures sont donc : pas de disponibilités Doctolib en temps réel, pas de certification HDS, et une carte des lieux qui demande un vrai travail de curation plutôt qu'un simple appel d'API.
