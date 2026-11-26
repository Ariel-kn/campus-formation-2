# Guide de Déploiement : Docker & Netlify — Campus Médias

Ce document explique comment déployer et faire fonctionner **Campus Médias** avec la base de données MySQL complète intégrée.

---

## 1. Déploiement Docker (Recommandé — Tout-en-un)

Le projet est entièrement **dockerisé** avec deux conteneurs coordonnés :
1. **`campus-mysql`** : Serveur MySQL 8.0 qui initialise automatiquement votre base de données grâce au script `docker/initdb/init.sql`.
2. **`campus-app`** : Serveur fullstack Node.js (Express + tRPC + React Vite) connecté à MySQL.

### Comment le lancer en 1 seule commande :
Assurez-vous que [Docker Desktop](https://www.docker.com/products/docker-desktop/) est installé et démarré, puis ouvrez un terminal dans le dossier du projet et tapez :

```bash
docker compose up --build -d
```

- **Accès au site** : Ouvrez votre navigateur sur `http://localhost:3000`
- **Accès direct Démo** : Cliquez sur **"Accès Démo Direct"** sur la page d'accueil pour tester en tant qu'administrateur ou apprenant.
- **Arrêter les conteneurs** :
```bash
docker compose down
```

---

## 2. Déploiement sur Netlify : Ce qu'il faut comprendre

> [!IMPORTANT]
> **Netlify est une plateforme d'hébergement statique / serverless.**
> Elle ne peut pas faire tourner un serveur Node.js / Express persistant ni une base de données MySQL locale.
> 
> **L'architecture standard pour Netlify est la suivante :**
> - **Le Frontend (React / Vite)** est hébergé sur **Netlify** (CDN mondial ultra-rapide).
> - **Le Backend (Node.js + MySQL)** est hébergé sur une plateforme gratuite pour serveurs comme **Render.com**, **Railway.app** ou votre propre VPS Docker.
> - Le fichier `netlify.toml` fourni redirige automatiquement toutes les requêtes `/api/*` vers votre backend.

### Étape 1 : Héberger le Backend + MySQL (ex. Render.com ou Railway)
1. Créez un compte gratuit sur [Render.com](https://render.com).
2. Créez un **Web Service** lié à votre dépôt GitHub ou au code source Docker.
3. Créez une base de données **MySQL** (ex: sur [TiDB Cloud](https://tidbcloud.com) ou [Aiven](https://aiven.io) 100% gratuit).
4. Importez-y le fichier `campus-formation-base-de-donnees-complete.sql`.
5. Renseignez la variable `DATABASE_URL` sur Render.
6. Notez l'URL publique de votre backend (ex: `https://campus-backend.onrender.com`).

### Étape 2 : Déployer le Frontend sur Netlify
1. Connectez-vous à [Netlify](https://app.netlify.com).
2. Dans le fichier `netlify.toml`, remplacez l'URL `https://campus-medias-backend.onrender.com` par l'URL réelle de votre backend obtenu à l'étape 1 :
   ```toml
   [[redirects]]
     from = "/api/*"
     to = "https://VOTRE-BACKEND-URL/api/:splat"
     status = 200
     force = true
   ```
3. Glissez-déposez l'archive **`Campus-Medias-Netlify-Frontend.zip`** sur Netlify, ou connectez votre dépôt GitHub.
4. Netlify lance automatiquement la commande `npm run build:client` et publie le dossier `dist/public`.

---

## 3. Déploiement 100% Clé en Main sur Render.com (Alternative plus simple que Netlify)

Si vous préférez héberger le frontend et le backend au même endroit sans découpage :
1. Créez un nouveau **Web Service** sur [Render.com](https://render.com).
2. Choisissez l'environnement **Docker**.
3. Renseignez votre `DATABASE_URL` (votre base TiDB Cloud ou Aiven).
4. Render compile et démarre l'application complète automatiquement.
