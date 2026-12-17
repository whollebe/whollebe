<p align="center">
	<img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3178C6?style=for-the-badge&logo=react&logoColor=white" alt="React et TypeScript"/>
	<img src="https://img.shields.io/badge/Backend-Python%20%2B%20Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Python et Django"/>
	<img src="https://img.shields.io/badge/Database%20access-Django%20ORM-092E20?style=for-the-badge&logo=django&logoColor=white" alt="ORM Django"/>
	<img src="https://img.shields.io/badge/Realtime-Django%20Channels-6A5ACD?style=for-the-badge" alt="Django Channels"/>
	<img src="https://img.shields.io/badge/ASGI-Daphne-4B275F?style=for-the-badge" alt="Daphne"/>
	<img src="https://img.shields.io/badge/Code%20execution-Judge0-2E8B57?style=for-the-badge" alt="Judge0"/>
	<img src="https://img.shields.io/badge/AI-LLM%20%2B%20RAG-8A2BE2?style=for-the-badge" alt="LLM et RAG"/>
	<img src="https://img.shields.io/badge/RAG%20API-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
	<img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
	<img src="https://img.shields.io/badge/Cache%20%26%20WebSockets-Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
	<img src="https://img.shields.io/badge/Vector%20database-ChromaDB-E85D3F?style=for-the-badge" alt="ChromaDB"/>
	<img src="https://img.shields.io/badge/Reverse%20proxy-Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
	<img src="https://img.shields.io/badge/Infrastructure-Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose"/>
</p>

# ft_transcendence

Plateforme web d'apprentissage du C et de compétition entre joueurs, réalisée dans le cadre du cursus 42. Le projet combine un parcours d'exercices en solo, des duels chronométrés, l'exécution de code dans un environnement isolé et des fonctionnalités communautaires.

> **Emplacement du code :** dans l'arborescence actuelle du dépôt, les sources et les fichiers de lancement se trouvent dans [`Cercle_6/Transcendence`](../Transcendence/). Les commandes ci-dessous sont à exécuter depuis ce dossier. Ce README est conservé dans `Cercle_6/ft_transcendence` pour correspondre au lien du README principal.

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Architecture](#architecture)
- [Organisation du projet](#organisation-du-projet)
- [Prérequis](#prérequis)
- [Configuration et lancement](#configuration-et-lancement)
- [Commandes utiles](#commandes-utiles)
- [Tests et vérifications](#tests-et-vérifications)
- [Ce que nous avons appris](#ce-que-nous-avons-appris)
- [Déploiement](#déploiement)
- [Documentation complémentaire](#documentation-complémentaire)

## Fonctionnalités

### Comptes et profils

- Création de compte et connexion avec une adresse e-mail et un mot de passe.
- Connexion via GitHub OAuth, récupération et réinitialisation du mot de passe.
- Profil personnel avec avatar, statistiques, historique de matchs et succès.
- Consultation de profils publics, recherche de joueurs, suivi et désabonnement.
- Classements des joueurs et des exercices.

### Apprentissage en solo

- Parcours progressif organisé en chapitres et niveaux, avec suivi de la progression.
- Énoncés d'exercices de programmation en C, prototypes, fonctions autorisées et restrictions éventuelles.
- Éditeur de code intégré au navigateur.
- Exécution du code pour obtenir rapidement un résultat, puis soumission aux tests de l'exercice.
- Assistance pédagogique contextuelle : une question peut être accompagnée du code courant et du contexte de l'exercice.

### Duels multijoueurs

- Envoi, réception, acceptation et refus de défis entre joueurs.
- Tentatives individuelles chronométrées sur un exercice commun.
- Soumission et évaluation du code, suivi du score et consultation du résultat du duel.
- Gestion des défis expirés, des abandons et des tentatives terminées.
- Classement Elo des joueurs et évolution de la difficulté Elo des exercices.
- Notifications en temps réel pour les défis et les résultats ; l'état officiel d'un match reste enregistré et récupérable via l'API.

### Communauté et temps réel

- Chat global accessible aux utilisateurs connectés.
- Historique récent du chat conservé dans Redis (jusqu'à 50 messages).
- Indicateur du nombre d'utilisateurs en ligne et présence des personnes suivies.
- Connexion WebSocket rétablie automatiquement côté client après une interruption.

### Assistant de programmation

L'assistant utilise une approche RAG : il recherche du contenu pertinent dans une base vectorielle ChromaDB avant de transmettre la question et le contexte à un modèle de langage. Le contexte peut comprendre l'énoncé, les fonctions autorisées, les indications de l'exercice et le code de l'utilisateur. Il est conçu pour expliquer et donner des pistes, plutôt que fournir la solution complète.

## Technologies

| Partie | Technologies |
|---|---|
| Interface | React, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query |
| Éditeur | CodeMirror |
| API, logique métier et accès aux données | Python, Django et son ORM |
| Serveur applicatif et temps réel | Daphne (serveur ASGI), Django Channels, WebSockets |
| Couche de diffusion temps réel | Redis, Channels Redis |
| Base de données applicative | PostgreSQL |
| Exécution des exercices | Judge0 et son sandbox Isolate |
| Assistant pédagogique | FastAPI, ChromaDB, API de modèle de langage |
| Reverse proxy et serveur web | Nginx |
| Environnement | Docker Compose |

## Architecture

```text
Navigateur
    │ HTTP(S) / WebSocket
    ▼
  Nginx ───────────────► Frontend React (Vite en développement)
    │
    └──────────────────► Backend Django / Channels
                             ├── PostgreSQL : comptes, exercices, progression et matchs
                             ├── Redis : WebSockets, présence et historique temporaire du chat
                             ├── Judge0 : compilation et évaluation du code C
                             └── Service RAG : recherche ChromaDB et génération de réponses
```

Le navigateur passe par Nginx. Le frontend ne se connecte pas directement à PostgreSQL, Judge0 ni au service RAG : le backend Django coordonne les requêtes vers ces services.

Le projet sépare les environnements de développement et de production avec des fichiers Compose complémentaires :

- `docker-compose.yml` décrit les services communs, les réseaux, volumes et secrets.
- `docker-compose.dev.yml` ajoute Vite, les ports de développement et le rechargement des sources.
- `docker-compose.prod.yml` configure le frontend compilé et Nginx pour HTTPS.

## Organisation du projet

```text
Cercle_6/
├── ft_transcendence/
│   └── README.md
└── Transcendence/
    ├── docker-compose.yml
    ├── docker-compose.dev.yml
    ├── docker-compose.prod.yml
    ├── Makefile
    ├── doc/
    ├── secrets/                 # Secrets locaux, à ne pas versionner
    └── srcs/
        ├── backend/
        │   └── app/
        │       ├── accounts/    # Comptes, authentification et profils
        │       ├── chatbot/     # API Django de l'assistant
        │       ├── excersises/  # Exercices C, règles et tests
        │       ├── leaderboards/
        │       ├── multiplayer/ # Défis, tentatives et Elo
        │       ├── solo/        # Parcours et progression
        │       ├── submisions/  # Soumissions et appels à Judge0
        │       └── ws/          # Chat, présence et notifications WebSocket
        ├── frontend/
        │   └── src/
        │       ├── app/         # Routes et structure de l'application
        │       ├── components/
        │       └── features/    # Auth, solo, multijoueur, profils, chat...
        ├── judge0/
        ├── nginx/
        └── rag-service/
```

Les noms `excersises` et `submisions` sont les noms de dossiers employés dans le code.

## Prérequis

- Docker avec le plugin Docker Compose.
- GNU Make.
- Un environnement capable d'exécuter l'image Judge0 en `linux/amd64`.
- Une configuration compatible avec Isolate pour l'exécution des programmes soumis.

Judge0 a des contraintes particulières sur l'architecture processeur et les cgroups. Sur certaines installations Linux récentes et sur Apple Silicon, une configuration supplémentaire de la machine virtuelle Docker peut être nécessaire. Consulter la section Judge0 dans [`doc/containers.md`](../Transcendence/doc/containers.md) avant de diagnostiquer une erreur d'exécution ou de compilation.

## Configuration et lancement

Depuis la racine du dépôt :

```bash
cd Cercle_6/Transcendence
cp .env.example .env
```

Compléter `.env` avec les paramètres locaux nécessaires (base de données, hôtes autorisés, paramètres Django et identifiants OAuth GitHub, le cas échéant). Les mots de passe et clés ne doivent pas être placés dans Git : Compose les lit depuis des fichiers du dossier `secrets/`.

Créer et renseigner les fichiers secrets attendus par le Compose commun :

```text
secrets/db_password.txt
secrets/django_secret_key.txt
secrets/ws_redis_password.txt
secrets/email_host_password.txt
secrets/judge0_db_password.txt
secrets/judge0_redis_password.txt
secrets/llm_api_key.txt
```

Chaque fichier doit contenir le secret correspondant à votre environnement. Ne copiez pas de véritables secrets dans le README, dans `.env.example` ou dans un commit. L'envoi d'e-mails nécessite aussi une configuration SMTP valide ; l'authentification GitHub nécessite une application OAuth configurée avec les URL de redirection adaptées à l'environnement.

Démarrer tous les services de développement :

```bash
make dev-up
```

Ouvrir ensuite **http://localhost:8080**. Nginx sert de point d'entrée ; en développement, il transmet l'interface à Vite et les requêtes API à Django. Les migrations et les données de base sont initialisées automatiquement par la configuration de développement.

Pour suivre les services au premier démarrage :

```bash
make logs
```

Le service Judge0 a besoin d'un temps de démarrage supplémentaire. Depuis un environnement Apple Silicon sous Colima, la documentation du projet recommande une VM configurée avec Rosetta et cgroup v1 ; voir [`doc/containers.md`](../Transcendence/doc/containers.md).

## Commandes utiles

| Commande | Description |
|---|---|
| `make help` | Affiche les cibles Make disponibles. |
| `make dev` | Démarre la pile de développement au premier plan. |
| `make dev-up` | Démarre la pile de développement en arrière-plan. |
| `make dev-light` | Démarre une pile réduite pour travailler sur le cœur de l'application. |
| `make up-judge0` | Démarre les services Judge0. |
| `make check-ports` | Vérifie les principaux points d'accès publiés en développement. |
| `make backend-check` | Lance les vérifications système de Django. |
| `make backend-test ARGS=app.multiplayer` | Lance les tests Django de l'application indiquée. |
| `make backend-makemigrations` | Génère les migrations à partir des modèles. |
| `make backend-migrations-check` | Vérifie que les migrations correspondent aux modèles. |
| `make backend-migrate` | Applique les migrations Django. |
| `make backend-seed` | Charge les données de base et le parcours d'exercices. |
| `make down` | Arrête les conteneurs. |
| `make clean` | Arrête les conteneurs et supprime les conteneurs/réseaux orphelins. |

`make fclean` supprime également les volumes Docker du projet et nettoie le cache Docker. Cette commande peut effacer les données persistées (base applicative, données Judge0 et base Chroma) : l'utiliser uniquement si cette suppression est voulue.

## Tests et vérifications

Tests du backend :

```bash
make backend-test
```

Pour cibler une application :

```bash
make backend-test ARGS=app.accounts
make backend-test ARGS=app.multiplayer
make backend-test ARGS=app.solo
```

Les tests marqués `judge0` nécessitent que les conteneurs Judge0 soient lancés :

```bash
make up-judge0
make judge0-test
```

Vérifications du frontend, depuis `srcs/frontend` :

```bash
npm ci
npm run lint
npm run build
```

La compilation du frontend comprend la vérification TypeScript avant la génération des fichiers Vite.

## Ce que nous avons appris

Ce projet nous a permis de concevoir et d'assembler une application web complète, en faisant communiquer une interface, une API, une base de données et plusieurs services spécialisés. Nous avons notamment travaillé sur :

- **Développement frontend avec React et TypeScript :** structuration d'une application par fonctionnalités, navigation avec React Router, formulaires, éditeur CodeMirror, gestion des états distants avec TanStack Query et intégration des appels API.
- **Développement backend avec Django et son ORM :** organisation du code en applications métier, modélisation des utilisateurs, exercices et matchs, définition des relations et contraintes en base, requêtes via l'ORM, écriture de vues et de services, gestion des migrations et chargement de données initiales.
- **Conception d'API et intégration frontend/backend :** définition des échanges JSON, validation des requêtes, gestion des sessions et des erreurs, et séparation des responsabilités entre le client et le serveur.
- **Communication temps réel :** mise en place de WebSockets avec Django Channels et Redis pour le chat, la présence, les compteurs d'utilisateurs en ligne et les notifications de défis ; prise en compte des reconnexions et des connexions ouvertes dans plusieurs onglets.
- **Concurrence et règles métier :** gestion de l'état des défis et des tentatives, de délais individuels, de soumissions tardives en cours d'évaluation et des transitions de match ; calcul des scores et des variations Elo.
- **Évaluation de code non fiable :** intégration de Judge0 pour compiler et exécuter des programmes C dans un environnement isolé, et compréhension des contraintes d'exécution liées à Isolate, à l'architecture processeur et aux cgroups.
- **Recherche augmentée et assistant pédagogique :** assemblage d'un service FastAPI, de ChromaDB et d'un modèle de langage, transmission du contexte de l'exercice et du code, et formulation de consignes pour favoriser des réponses explicatives plutôt que des solutions toutes faites.
- **Conteneurisation et orchestration :** description des services, réseaux, volumes, dépendances et contrôles de santé avec Docker Compose ; distinction entre configurations de développement et de production.
- **Reverse proxy et déploiement web :** configuration de Nginx pour distribuer les requêtes vers le frontend et l'API, servir les fichiers médias, prendre en charge le routage d'une SPA et préparer le HTTPS en production.
- **Authentification et sécurité :** intégration de l'authentification par session et de GitHub OAuth, configuration des hôtes et des cookies, utilisation de fichiers secrets hors du dépôt, contrôle de l'origine des WebSockets et exécution isolée du code non fiable.
- **Tests et maintenance :** tests Django par application, tests d'intégration nécessitant Judge0, vérifications TypeScript et lint du frontend, suivi des migrations et documentation des routes et de l'infrastructure.

## Déploiement

La configuration de production se lance avec :

```bash
make prod
```

Elle attend un nom de domaine et des certificats TLS accessibles via `/etc/letsencrypt`. Le domaine configuré dans `docker-compose.prod.yml` est actuellement `katagame.ch` : adapter ce réglage, les hôtes Django et les URL de rappel OAuth avant tout déploiement sur un autre domaine. Les services de données ne sont pas publiés directement sur les ports de l'hôte en production ; Nginx constitue l'entrée publique.

## Documentation complémentaire

- [Architecture des conteneurs et configuration Judge0](../Transcendence/doc/containers.md)
- [Configuration et fonctionnement de Nginx](../Transcendence/doc/nginx.md)
- [Migrations et chargement des données](../Transcendence/doc/migration.md)
- [Routes de l'API](../Transcendence/doc/routes.md)
- [Schéma de la base de données](../Transcendence/doc/db_tables/README.md)
- [Redis](../Transcendence/doc/redis.md)
- [Architecture du chat et de la présence](../Transcendence/doc/chat_presence.md)
- [Exemple de configuration des variables](../Transcendence/.env.example)