# La stack de Pass'Dys

<sub>● installé &nbsp;&nbsp; ◐ en partie &nbsp;&nbsp; ○ prévu</sub>

## Socle

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ● | **TypeScript 6** | Langage | Un seul langage partout | JS : pas de types. Python : 2e langage | Indispensable en web |
| ● | **Node 26** | Moteur JS | Fait tourner front et back | Deno, Bun : moins compatibles avec NestJS | Standard du marché |
| ● | **npm workspaces** | Monorepo `web` `api` `shared` | Types et règles partagés | pnpm : rien de plus ici. Turborepo : trop pour 3 dossiers | Un seul dépôt à gérer |
| ● | **Zod 4** | Validation | Mêmes règles front et API | class-validator : règles écrites en double | Réflexe sécurité |

## Front

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ● | **SvelteKit 3 · Svelte 5** | Pages et composants | Code court, proche du HTML | React : plus verbeux. Next.js : pensé serveur, mal adapté au mobile | Envie d'apprendre Svelte |
| ● | **Tailwind 4** | Style | Rapide, réglages dys en variables | CSS seul : plus long. Bootstrap : style imposé | Rapide pour prototyper |
| ○ | **Bits UI** | Composants accessibles | Clavier et lecteur d'écran gérés | shadcn-svelte : style par défaut contraire à la DA. Melt UI : plus bas niveau | Accessibilité concrète |
| ○ | **MapLibre + OpenStreetMap** | Carte des lieux | Gratuit, sans clé | Google Maps : payant, question RGPD. Leaflet : rendu moins fluide | Manipuler une carte |
| ○ | **Capacitor 8** | App mobile | Un code : web, iPhone, Android | React Native : front à refaire. Flutter : Dart en plus | Publier sur les stores |

## Back

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ● | **NestJS 12** | API | Couches notées au CDA | Express : aucune structure. FastAPI : 2e langage | Archi d'entreprise |
| ● | **Swagger** | Doc de l'API | Générée depuis le code | Doc à la main : vite périmée | Documenter comme un pro |
| ○ | **argon2 + JWT** | Connexion | Mot de passe haché, comptes chez nous | Auth0, Clerk : payants, comptes stockés chez eux | Comprendre l'auth de A à Z |
| ○ | **@nestjs/schedule** | Rappels d'échéances | Sans service en plus | BullMQ + Redis : un service en plus pour rien | Tâches planifiées |
| ○ | **@nestjs/throttler** | Anti-abus | Limite requêtes et coût IA | Redis : inutile avec un seul serveur | Sécurité OWASP |

## Données

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ● | **PostgreSQL 17** | Base | Données liées entre elles | MongoDB : pas relationnel | Habitude des projets d'école |
| ● | **Drizzle 0.45** | ORM et migrations | SQL visible au jury | Prisma : cache le SQL. TypeORM : plus lourd | Garder la main sur le SQL |
| ● | **Adminer** | Voir la base | Léger, dans Docker | pgAdmin : lourd. DBeaver : à installer sur le Mac | Déboguer vite |
| ○ | **Garage** | Coffre en local | Imite S3 dans Docker | MinIO : abandonné en 2025 | Apprendre S3 |
| ○ | **AWS S3 Paris** | Coffre en ligne | Certifié HDS, fichiers chiffrés | Cloudflare R2 : société US, pas de région France | Standard du cloud |

## IA (Lio)

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ○ | **Ministral 3 8B** | Texte courant | Europe, 0,15 $ / M jetons | Entraîner un modèle : inutile et coûteux | Intégrer un LLM |
| ○ | **Mistral Small 4** | Mails, devoirs | Plus fin, toujours bon marché | GPT : hébergé hors Europe | Choisir le bon modèle |
| ○ | **Mistral OCR** | Lire une photo | 2 à 4 $ / 1 000 pages | Tesseract : moins fiable sur les photos | Traiter des documents |
| ○ | **Web Speech · Voxtral** | Voix et dictée | Gratuit sur le téléphone, Voxtral en secours | Google TTS : payant, société US | Accessibilité audio |

## Outils et DevOps

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ● | **Docker Compose** | Tout lancer | Une seule commande | À la main : fragile, différent sur chaque machine | Environnement identique |
| ● | **ESLint · oxlint** | Lint web · api | oxlint : défaut NestJS 12, rapide | Biome : moins de règles, peu utilisé avec Svelte | Code propre |
| ● | **Prettier** | Format | Même style partout | Biome : support de Svelte encore partiel | Lisibilité |
| ○ | **GitHub Actions** | CI | Tests à chaque push | GitLab CI : le dépôt est sur GitHub | Livrer comme en entreprise |
| ○ | **VPS France + Caddy** | Production | HTTPS automatique | Render, Fly.io : hébergeurs étrangers, plus chers | Déployer soi-même |

## Tests

| | Outil | Rôle | Pourquoi | Écarté | Pour moi |
|:-:|---|---|---|---|---|
| ○ | **Vitest** | Unitaires | Défaut NestJS 12, rapide | Jest : lent et mal adapté à l'ESM | Tester la logique |
| ○ | **Supertest** | API | Teste les routes NestJS | Postman : manuel, pas lancé en CI | Tester l'API |
| ○ | **Playwright** | Parcours | Simule un vrai utilisateur | Cypress : plus lourd, moins de navigateurs | Tests de bout en bout |
| ○ | **axe** | Accessibilité | Base pour le RGAA | Lighthouse seul : contrôle trop léger | Prouver l'accessibilité |

---

<details>
<summary><b>Lexique</b></summary>

| Terme | En une ligne |
|---|---|
| **argon2** | Hache le mot de passe en empreinte illisible |
| **JWT** | Badge signé remis à la connexion, renvoyé à chaque appel |
| **S3** | Standard de stockage de fichiers dans le cloud |
| **Garage** | Logiciel libre qui imite S3 en local |
| **HDS** | Certification obligatoire pour les données de santé |
| **Cloud Act** | Loi US qui peut forcer AWS à livrer des données, d'où le chiffrement |
| **RGAA** | Référentiel français d'accessibilité |

</details>

<details>
<summary><b>Sources</b></summary>

- [Mistral : tarifs](https://docs.mistral.ai/inference/pricing)
- [NestJS 12](https://infoq.com/news/2026/10/nestjs-12-observability)
- [SvelteKit 3](https://infoq.com/news/2026/09/sveltekit-3-vite)
- [Drizzle : versions](https://orm.drizzle.team/docs/latest-releases)
- [MinIO en 2026](https://dev.to/rosgluk/minio-ce-in-2026-retired-upstream-source-only-and-what-to-use-1k02)
- [Capacitor 8](https://ionic.io/blog/announcing-capacitor-8)

</details>
