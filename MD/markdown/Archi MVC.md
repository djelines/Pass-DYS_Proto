# Architecture MVC

## Le principe

```mermaid
flowchart LR
    U(("Utilisateur")):::u --> V["<b>Vue</b><br/>Svelte<br/><i>web/</i>"]:::v
    V -- "requête HTTP" --> C["<b>Contrôleur</b><br/>NestJS<br/><i>api/</i>"]:::c
    C --> S["<b>Service</b><br/>les règles métier<br/><i>api/</i>"]:::c
    S --> M["<b>Modèle</b><br/>Drizzle + Zod<br/><i>api/ + shared/</i>"]:::m
    M --> DB[("Postgres")]:::db
    M -. "données" .-> S -. "réponse JSON" .-> C -. "affichage" .-> V

    classDef u fill:#F8F6F1,color:#3E3A63,stroke:#E7E3DB
    classDef v fill:#D2E2F6,color:#3E3A63,stroke:#3B64A8
    classDef c fill:#97D4D0,color:#3E3A63,stroke:#2F7F77
    classDef m fill:#F9CDB7,color:#3E3A63,stroke:#B4533A
    classDef db fill:#34475F,color:#fff,stroke:#34475F
```

- **Vue** : ce que l'utilisateur voit. Aucune règle métier, elle affiche et envoie.
- **Contrôleur** : reçoit la requête, valide l'entrée avec Zod, appelle le service.
- **Service** : les règles (vérifier les droits : propriétaire, partage, rôle ; créer les étapes d'un modèle ; chiffrer un document). Ajouté par NestJS entre C et M.
- **Modèle** : la forme des données (Zod), les tables (Drizzle) et les requêtes (repository).

C'est un MVC « séparé » : la vue tourne dans le navigateur, contrôleur et modèle sur le serveur. Ils se parlent en JSON.

## Arborescence du front : web/

C'est la **Vue**. Un dossier par feature, chaque dossier contient ses pages et ses composants.

```
web/src/
├── routes/
│   ├── +layout.svelte                 cadre commun à toutes les pages
│   ├── (public)/                      pages sans compte
│   │   ├── +page.svelte               vitrine
│   │   ├── login/                     connexion
│   │   └── signup/                    inscription en 5 étapes
│   │
│   └── (app)/                         pages avec compte
│       ├── home/                      accueil
│       │
│       ├── procedures/                démarches
│       │   ├── +page.svelte           liste des démarches
│       │   ├── [id]/+page.svelte      une démarche : tableau 4 colonnes
│       │   ├── components/
│       │   │   ├── Board.svelte       le tableau
│       │   │   ├── StepCard.svelte    une étape
│       │   │   └── StepDetail.svelte  le détail d'une étape
│       │   └── procedures.api.ts      appels vers l'API
│       │
│       ├── calendar/                  calendrier des rendez-vous
│       ├── needs/                     carte de besoins
│       ├── vault/                     coffre
│       ├── places/                    autour de moi
│       ├── lio/                       demander à Lio (discussion)
│       ├── tools/                     les 8 outils de Lio
│       │   ├── write-email/
│       │   ├── homework/
│       │   ├── read/
│       │   ├── write/
│       │   ├── calculate/
│       │   ├── organize/
│       │   ├── rephrase/
│       │   └── practice/
│       ├── shop/                      boutique
│       └── settings/                  réglages : confort, voix, rappels,
│                                      points, partage, mes données
│
└── lib/
    └── ui/                            boutons, cartes, champs communs
```

Chaque feature suit le même modèle que `procedures/` : des pages `+page.svelte`, un dossier `components/` et un fichier `.api.ts`.

## Arborescence du back : api/

C'est le **Contrôleur** et le **Modèle**. Un dossier par feature, chaque dossier contient ses 4 fichiers.

```
api/src/
├── main.ts                            démarrage
├── app.module.ts                      regroupe tous les modules
│
├── db/                                MODÈLE : les tables
│   ├── db.module.ts                   connexion à Postgres
│   └── schema/
│       ├── users.ts                   utilisateur, réglages, partage
│       ├── procedures.ts              démarches, étapes, rendez-vous
│       ├── vault.ts                   dossiers, documents
│       ├── needs.ts                   carte de besoins
│       ├── places.ts                  lieux gardés
│       ├── shop.ts                    articles, offres
│       └── lio.ts                     discussions, messages
│
├── procedures/                        démarches
│   ├── procedures.module.ts           relie les 3 fichiers suivants
│   ├── procedures.controller.ts       CONTRÔLEUR : les routes HTTP
│   ├── procedures.service.ts          SERVICE : les règles
│   └── procedures.repository.ts       MODÈLE : les requêtes Drizzle
│
├── auth/                              connexion
├── needs/                             carte de besoins
├── vault/                             coffre
├── places/                            autour de moi
├── lio/                               Lio
├── tools/                             les 8 outils
├── shop/                              boutique
├── sharing/                           partage de l'espace
└── settings/                          réglages, export des données
```

Chaque feature suit le même modèle que `procedures/` : module, controller, service, repository.

`auth/` contient aussi `jwt.strategy.ts` : la stratégie Passport qui vérifie le jeton JWT des routes protégées.

## Arborescence du commun : shared/

C'est le **Modèle commun** : les schémas Zod, utilisés à la fois par web et par api.

```
shared/src/
├── index.ts                           exporte tout
├── procedures.ts                      ProcedureSchema, StepSchema
├── needs.ts
├── vault.ts
├── places.ts
├── lio.ts
├── tools.ts
├── shop.ts
├── sharing.ts
└── settings.ts
```

## Un exemple : cocher une étape

```mermaid
sequenceDiagram
    actor U as Lucas
    participant V as Vue<br/>StepCard.svelte
    participant C as Contrôleur<br/>procedures.controller
    participant S as Service<br/>procedures.service
    participant M as Modèle<br/>procedures.repository
    participant DB as Postgres

    U->>V: coche « Certificat médical »
    V->>C: PATCH /procedures/12/steps/4
    C->>C: valide avec StepSchema (Zod)
    C->>S: moveStep(étape 4, colonne Fait, Lucas)
    S->>M: lire la démarche 12 (propriétaire, partage)
    M-->>S: démarche
    S->>S: vérifie que Lucas y a droit<br/>(sinon 404)
    S->>M: changer la colonne de l'étape
    M->>DB: UPDATE préparé (Drizzle)
    DB-->>M: ok
    S-->>C: étape à jour
    C-->>V: 200 + JSON
    V-->>U: l'étape passe dans « Fait »
```

## Les règles à tenir

```mermaid
flowchart LR
    R1["La vue ne parle<br/>jamais à la base"]:::r
    R2["Le contrôleur<br/>ne fait pas de SQL"]:::r
    R3["Le service ne connaît<br/>pas HTTP"]:::r
    R4["Le modèle ne connaît<br/>pas l'écran"]:::r
    R5["Un seul schéma Zod<br/>pour web et api"]:::r

    classDef r fill:#FBE7A1,color:#3E3A63,stroke:#8A6412
```

## Ce que ça donne pour chaque feature

Les tables reprennent celles du dossier `Base de données/` du dépôt Proto, traduites en anglais.

| Feature | Dossier | Vue (web) | Tables |
| --- | --- | --- | --- |
| Démarches | `procedures/` | liste, tableau 4 colonnes, étape | procedure_templates, template_steps, procedures, steps, checklist_items, step_labels, procedure_members, appointments |
| Calendrier | `calendar/` | mois, ajout, import .ics | appointments |
| Carte de besoins | `needs/` | carte, plein écran, QR | need_cards, needs, need_suggestions, card_links |
| Coffre | `vault/` | dossiers, envoi, partage | folders, documents, document_shares |
| Autour de moi | `places/` | carte, annuaire, fiche lieu | saved_places |
| Lio | `lio/` | discussion | discussions, messages |
| Outils | `tools/` | 8 pages d'outils | discussions, messages (devoirs) |
| Boutique | `shop/` | rayons, article, ma liste | articles, article_dys, offers, list_items |
| Réglages | `settings/` | confort, voix, rappels, points, partage, données | settings, space_shares |
| Utilisateur | `auth/` | connexion, inscription | users, user_difficulties |

Les 8 outils dans `tools/` : `write-email/`, `homework/`, `read/`, `write/`, `calculate/`, `organize/`, `rephrase/`, `practice/`.
