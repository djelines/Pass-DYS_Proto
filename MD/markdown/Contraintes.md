# Contraintes

## Vue d'ensemble

```mermaid
flowchart LR
    C(("<b>3 limites</b>")):::centre
    C --> L["<b>Lieux dys</b><br/>pas d'API toute faite"]:::a
    C --> D["<b>Doctolib</b><br/>API fermée"]:::d
    C --> H["<b>Certification HDS</b><br/>hors de portée"]:::c
    L --> L2["Curation à la main"]:::ok
    D --> D2["Annuaire Santé<br/>+ lien sortant"]:::ok
    H --> H2["Coffre chiffré<br/>+ données fictives"]:::ok

    classDef centre fill:#34475F,color:#fff,stroke:#34475F
    classDef a fill:#B4533A,color:#fff,stroke:#B4533A
    classDef d fill:#3B64A8,color:#fff,stroke:#3B64A8
    classDef c fill:#8A6412,color:#fff,stroke:#8A6412
    classDef ok fill:#97D4D0,color:#3E3A63,stroke:#2F7F77
```

Aucune ne bloque le projet : chacune a une solution.

## 1. Lieux dys : pas d'API toute faite

```mermaid
flowchart LR
    P["<b>Le problème</b><br/>aucune base<br/>spécifique aux dys"]:::pb
    P --> S1["data.gouv.fr<br/><i>bibliothèques,<br/>fonds facile à lire</i>"]:::src
    P --> S2["Bibliothèques Sonores<br/><i>AVH, livres audio</i>"]:::src
    P --> S3["Annuaire Santé<br/><i>CNAM, soignants</i>"]:::src
    S1 & S2 & S3 --> X["<b>Croiser</b><br/>puis vérifier<br/>chaque lieu"]:::sol
    X --> E["<b>Enrichir</b><br/>livres audio · DAISY<br/>bilans adultes · secteur 1"]:::sol
    E --> R(("Démo<br/>à Cergy")):::fin

    classDef pb fill:#F9CDB7,color:#3E3A63,stroke:#B4533A
    classDef src fill:#F8F6F1,color:#3E3A63,stroke:#E7E3DB
    classDef sol fill:#97D4D0,color:#3E3A63,stroke:#2F7F77
    classDef fin fill:#34475F,color:#fff,stroke:#34475F
```

- **On perd** : du temps de curation, et une démo limitée à Cergy.
- **Choix lié** : les utilisateurs ne proposent pas de lieux, donc pas de modération.

## 2. Doctolib : API fermée

```mermaid
flowchart LR
    P["<b>Le problème</b><br/>API réservée aux<br/>partenaires accrédités"]:::pb
    P --> A["<b>Annuaire Santé</b><br/>API officielle, gratuite<br/><i>nom, adresse, spécialité</i>"]:::sol
    A --> F["Fiche du soignant<br/>dans Autour de moi"]:::sol
    F --> B["Bouton<br/><b>Prendre rendez-vous</b><br/>lien sortant"]:::sol
    B --> I["Import du .ics<br/>donné par Doctolib<br/>dans le calendrier"]:::sol
    I --> R(("Rendez-vous<br/>dans la démarche")):::fin

    classDef pb fill:#F9CDB7,color:#3E3A63,stroke:#B4533A
    classDef sol fill:#97D4D0,color:#3E3A63,stroke:#2F7F77
    classDef fin fill:#34475F,color:#fff,stroke:#34475F
```

- **On perd** : les disponibilités en temps réel.

## 3. Certification HDS : hors de portée

```mermaid
flowchart LR
    P["<b>Le problème</b><br/>audit COFRAC en 2 temps<br/>des mois de préparation<br/>3 ans + audit annuel"]:::pb
    P --> C["<b>Coffre codé<br/>normalement</b>"]:::sol
    C --> C1["API NestJS"]:::sol
    C --> C2["Chiffrement<br/>AES-256-GCM"]:::sol
    C --> C3["Garage en local<br/>AWS S3 Paris en ligne"]:::sol
    P --> F["<b>Données fictives</b><br/>faux bilans, faux PAP"]:::sol
    P --> M["<b>Mention obligatoire</b><br/>mentions légales<br/>et dossier"]:::sol

    classDef pb fill:#F9CDB7,color:#3E3A63,stroke:#B4533A
    classDef sol fill:#97D4D0,color:#3E3A63,stroke:#2F7F77
```

- **La mention** : « hébergement HDS non implémenté en MVP, prérequis identifié pour un passage en production ».
- **On perd** : pas de vraies données de santé avant la production.
- **Pour un vrai lancement** : un hébergeur certifié HDS (AWS Paris, OVH ou Scaleway).

## Ce qui reste réalisable

```mermaid
flowchart LR
    subgraph OK["Réalisable"]
        direction TB
        D["Démarches"]:::d
        B["Carte de besoins"]:::b
        C["Coffre"]:::c
        A["Autour de moi"]:::a
        L["Lio et ses outils"]:::l
        S["Boutique"]:::s
    end
    subgraph NON["Exclu"]
        direction TB
        X1["Disponibilités Doctolib"]:::x
        X2["Certification HDS"]:::x
        X3["Base de lieux toute faite"]:::x
        X4["Contributions des utilisateurs"]:::x
    end

    classDef d fill:#3B64A8,color:#fff,stroke:#3B64A8
    classDef b fill:#6552C9,color:#fff,stroke:#6552C9
    classDef c fill:#8A6412,color:#fff,stroke:#8A6412
    classDef a fill:#B4533A,color:#fff,stroke:#B4533A
    classDef l fill:#2F7F77,color:#fff,stroke:#2F7F77
    classDef s fill:#F9CDB7,color:#3E3A63,stroke:#B4533A
    classDef x fill:#F8F6F1,color:#3E3A63,stroke:#E7E3DB,stroke-dasharray:4
```
