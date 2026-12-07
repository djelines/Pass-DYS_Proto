# Stack Comparatif

La stack de Pass'Dys, brique par brique : le choix, pourquoi, ce qui a été écarté, et ce que ça m'apporte.

Vérifié dans le code le 7 décembre 2026. **Installé** : déjà dans le projet. **Prévu** : choisi, pas encore installé.

| Brique | Choix | État | Pourquoi | Écarté | Intérêt perso |
| --- | --- | --- | --- | --- | --- |
| Langage | TypeScript | Installé | Un seul langage : front, back et partagé | JavaScript : pas de types. Python : 2e langage | Indispensable en web aujourd'hui |
| Front | SvelteKit 3 avec Svelte 5 | Installé | Svelte + son cadre officiel (pages, routes, build) | React : plus verbeux. Next.js : côté serveur | J'ai envie d'apprendre Svelte |
| Style | Tailwind 4 | Installé | Styles directs dans le HTML, réglages dys en variables | CSS seul : plus long. Bootstrap : style imposé | Très utilisé, rapide pour prototyper |
| Mobile | Capacitor 8 | Prévu | Un seul code pour web, iPhone et Android | React Native : à refaire. Flutter : Dart en plus | Publier une vraie app sur les stores |
| Back | NestJS 12 | Installé | Couches notées au CDA, même langage partout | Express : sans structure. FastAPI : 2e langage | Archi d'entreprise, très demandée |
| Base | PostgreSQL + Drizzle | Installé | Données liées entre elles, SQL visible au jury | MongoDB : pas relationnel. Prisma : cache le SQL | J'ai l'habitude avec mes projets d'école |
| Validation | Zod 4 | Installé | Mêmes règles partout, lu directement par NestJS 12 | class-validator : règles en double | Réflexe sécurité réutilisable partout |
| Connexion | argon2 + JWT | Prévu | Mot de passe juste haché (argon2), JWT pour rester connecté | Auth0, Clerk : comptes stockés chez eux | Comprendre l'authentification de A à Z |
| Coffre | Stockage S3 | Prévu | Local : Garage. En ligne : AWS S3 Paris (certifié HDS) | MinIO : abandonné en 2025. En base : trop lourd | Apprendre S3, standard du cloud |
| IA (Lio) | Mistral | Prévu | Hébergé en Europe, 0,15 $ le million de jetons | Entraîner un modèle : inutile. Claude : en secours | Intégrer un LLM : compétence clé |
| DevOps | Docker Compose + GitHub Actions | Docker installé, CI prévue | Lancé en une commande, tests à chaque push | À la main : fragile. GitLab CI : hors GitHub | Livrer comme en entreprise |
| Tests | Vitest + Playwright et axe | Prévu | Unitaires, API, parcours et accessibilité (RGAA) | Jest : ancien défaut NestJS. Cypress : plus lourd | Prouver que ça marche devant le jury |

## Lexique

- **SvelteKit 3 / Svelte 5** : Svelte (version 5) sert à écrire les composants ; SvelteKit (version 3) est son cadre officiel, qui ajoute les pages, les routes et le build.
- **argon2** : transforme le mot de passe en empreinte illisible avant de le ranger en base.
- **JWT** : badge signé que l'API donne après la connexion, renvoyé à chaque appel.
- **Garage** : logiciel libre qui imite S3 sur sa machine, pour coder en local dans Docker.
- **AWS S3 Paris** : certifié HDS depuis avril 2026 ; AWS reste une société américaine, soumise au Cloud Act.
