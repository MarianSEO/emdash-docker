# EmDash Blog Template

A clean, minimal blog built with [EmDash](https://github.com/emdash-cms/emdash). Runs on any Node.js server with SQLite and local file storage.

![Blog template homepage](https://raw.githubusercontent.com/emdash-cms/emdash/main/assets/templates/blog/latest/homepage-light-desktop.jpg)

## What's Included

- Featured post hero on the homepage
- Post archive with reading time estimates
- Category and tag archives
- Full-text search
- RSS feed
- SEO metadata and JSON-LD
- Dark/light mode
- Audit log plugin

## Quick Start with Docker

**Prérequis :** [Docker](https://docs.docker.com/get-docker/) et Docker Compose uniquement.

```bash
git clone https://github.com/MarianSEO/emdash-docker.git
cd emdash-docker
docker compose up --build
```

C'est tout ! Une fois le build terminé, ouvrez :

| URL | Description |
|-----|-------------|
| http://localhost:4321 | Site public |
| http://localhost:4321/_emdash/admin | Interface d'administration |

### Commandes Docker utiles

```bash
# Lancer en arrière-plan
docker compose up --build -d

# Voir les logs
docker compose logs -f

# Arrêter
docker compose down

# Arrêter et supprimer les données
docker compose down -v
```

## Getting Started (sans Docker)

```bash
npm install
npm run bootstrap
npm run dev
```

Open http://localhost:4321 for the site and http://localhost:4321/_emdash/admin for the CMS.

## Pages

| Page | Route |
|---|---|
| Homepage | `/` |
| All posts | `/posts` |
| Single post | `/posts/:slug` |
| Category archive | `/category/:slug` |
| Tag archive | `/tag/:slug` |
| Search | `/search` |
| Static pages | `/pages/:slug` |
| 404 | fallback |

## Structure du projet

```
.
├── astro.config.mjs    # Configuration Astro + EmDash
├── seed/seed.json      # Schéma et contenu initial
├── src/                # Pages et layouts Astro
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Infrastructure

- **Runtime:** Node.js
- **Database:** SQLite (local file)
- **Storage:** Local filesystem
- **Framework:** Astro with `@astrojs/node`

## Mise à jour d'EmDash

Pour mettre à jour EmDash vers la dernière version :

```bash
docker run -it --rm -v "$(pwd)":/app -w /app node:22-alpine npm install emdash@latest
docker compose up --build
```

Pour mettre à jour toutes les dépendances :

```bash
docker run -it --rm -v "$(pwd)":/app -w /app node:22-alpine npm update
docker compose up --build
```

## See Also

- [EmDash documentation](https://github.com/emdash-cms/emdash/tree/main/docs)
