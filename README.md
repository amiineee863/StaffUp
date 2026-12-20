# StaffUp

![Backend CI](https://github.com/amiineee863/StaffUp/actions/workflows/backend-ci.yml/badge.svg)
![Frontend CI](https://github.com/amiineee863/StaffUp/actions/workflows/frontend-ci.yml/badge.svg)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB)

**Plateforme de staffing pour ESN** : gestion des consultants, des missions et des affectations,
avec un matching consultant ↔ mission basé sur les compétences et une analyse de fiches de mission par IA.

### 🚀 [Démo en ligne](https://staffup.onrender.com)

| Compte | Email | Rôle |
|---|---|---|
| Manager | `manager@staffup.dev` | Gestion complète, dashboard, matching, analyse IA |
| Admin | `admin@staffup.dev` | Tout, y compris la gestion des comptes |
| Consultant | `sarah.lefebvre@staffup.dev` | Lecture, et modification de ses propres compétences |

Mot de passe : `Password123!` · [Documentation de l'API (Swagger)](https://staffup-api.onrender.com/swagger-ui.html)

> Hébergement gratuit : le premier chargement peut prendre jusqu'à une minute (réveil du serveur).
> En ligne, l'analyse IA fonctionne en mode « mots-clés » (pas de GPU) ; le mode LLM s'active en local avec Ollama.

![Dashboard](docs/screenshots/dashboard.png)

---

## Fonctionnalités

- **Consultants** : fiches, recherche, pagination, compétences avec niveau (1 à 5)
- **Missions** : compétences requises, période, statut (à pourvoir, staffée, clôturée)
- **Affectations** avec règles métier : pas de chevauchement de périodes, affectation dans la période de la mission, statut de la mission mis à jour automatiquement
- **Matching** : classement des consultants par score de compatibilité, disponibilité, compétences présentes et manquantes
- **Dashboard** : taux de staffing, intercontrat, fins de mission à venir, demande vs offre de compétences
- **Analyse IA** : extraction des compétences d'une fiche de mission en texte libre, puis matching et création de la mission pré-remplie
- **Sécurité** : authentification JWT, 3 rôles, règles d'accès par URL et par donnée

| Matching d'une mission | Analyse IA d'une fiche de mission |
|---|---|
| ![Matching](docs/screenshots/mission-matching.png) | ![Analyse IA](docs/screenshots/ai-analysis.png) |

## Architecture

```mermaid
flowchart LR
    U[Navigateur] -->|HTTPS| F["Front React + TypeScript<br/>(site statique)"]
    U -->|"REST + JWT"| A["API Spring Boot 4<br/>(conteneur Docker)"]
    A -->|"JDBC / SSL"| D[("PostgreSQL")]
    A -.->|"optionnel"| O["Ollama<br/>(LLM local)"]
    G["GitHub Actions<br/>tests + build"] -->|"merge sur main"| R["Déploiement continu<br/>(Render)"]
```

### Modèle de données

```mermaid
erDiagram
    CONSULTANT ||--o{ CONSULTANT_SKILL : possede
    SKILL ||--o{ CONSULTANT_SKILL : "niveau 1-5"
    MISSION }o--o{ SKILL : requiert
    CONSULTANT ||--o{ ASSIGNMENT : "est affecte"
    MISSION ||--o{ ASSIGNMENT : regroupe
    APP_USER |o--o| CONSULTANT : "est lie a"
```

## Stack technique

| Domaine | Technologies |
|---|---|
| Backend | Java 21, Spring Boot 4, Spring Data JPA, Hibernate, Spring Security (JWT), Bean Validation, springdoc-openapi |
| Base de données | PostgreSQL 17, Flyway |
| IA | Spring AI, Ollama (LLM local), repli par mots-clés |
| Frontend | React, TypeScript, Vite, React Router, TanStack Query, React Hook Form, Zod, Tailwind CSS, Recharts |
| Tests | JUnit 5, Mockito, AssertJ, MockMvc, Testcontainers (58 tests backend) |
| DevOps | Docker (multi-stage), Docker Compose, Nginx, GitHub Actions, Render, Neon |

## Choix techniques

- **TDD sur les règles métier** des affectations : les tests ont été écrits avant l'implémentation (visible dans l'historique Git).
- **Tests d'intégration sur un vrai PostgreSQL** (Testcontainers) plutôt que H2, pour tester le même SQL qu'en production.
- **Un matching déterministe et explicable** : l'IA aide à extraire les compétences, mais le classement reste un algorithme simple, testé, dont chaque score s'explique.
- **Des garde-fous sur la sortie du LLM** : liste blanche des compétences, contrôle de plausibilité, et repli automatique sur une analyse par mots-clés si le modèle est indisponible ou peu fiable.
- **Des erreurs au format standard** `ProblemDetail` (RFC 9457), affichées champ par champ dans les formulaires.
- **Le problème N+1 traité** (`batch_fetch_size`, `@EntityGraph`, `join fetch`), et pas de transaction ouverte pendant un appel externe lent.

## Lancer le projet

### Avec Docker (le plus simple)

```bash
cp .env.example .env              # puis renseigner JWT_SECRET (openssl rand -base64 48)
docker compose up --build
```

Application : http://localhost:3000. Avec l'IA locale : `docker compose --profile ai up --build`.

### En développement

```bash
# Backend (JDK 21 + Docker) — PostgreSQL est lancé automatiquement
cd backend && cp .env.example .env && ./mvnw spring-boot:run

# Frontend (Node 22+)
cd frontend && npm install && npm run dev
```

### Tests

```bash
cd backend && ./mvnw verify          # tests unitaires + intégration (Docker requis)
cd frontend && npm run lint && npm run build
```

## Déploiement

L'application est déployée en continu sur des services gratuits :

| Composant | Hébergement | Détails |
|---|---|---|
| Frontend React | **Render** (site statique) | Build Vite servi depuis un CDN, toujours disponible |
| API Spring Boot | **Render** (web service Docker) | Image construite depuis `backend/Dockerfile`, région Francfort |
| Base de données | **Neon** (PostgreSQL 17 géré) | Connexion chiffrée (SSL), région Francfort |

```mermaid
flowchart LR
    U[Navigateur] -->|HTTPS| F["staffup.onrender.com<br/>site statique React"]
    U -->|"REST + JWT (CORS)"| A["staffup-api.onrender.com<br/>Spring Boot en Docker"]
    A -->|"JDBC + SSL"| D[("Neon<br/>PostgreSQL 17")]
```

### Chaîne CI/CD

```mermaid
flowchart LR
    B[Branche de fonctionnalité] --> PR[Pull request]
    PR --> CI["GitHub Actions<br/>tests backend + lint/build front"]
    CI -->|"checks verts"| M[Merge sur main]
    M --> R["Render reconstruit<br/>et redéploie automatiquement"]
```

- Chaque **pull request** déclenche la CI : `./mvnw verify` (tests unitaires + intégration avec Testcontainers) et `npm run lint && npm run build`.
- La branche `main` est protégée : on ne peut pas merger si la CI échoue.
- Chaque **merge sur `main`** redéploie automatiquement l'API et le front sur Render.

### Images Docker

Les deux images utilisent un **build multi-stage**, pour une image finale légère qui ne contient ni compilateur ni code source :

| Image | Étape de build | Image d'exécution | Particularités |
|---|---|---|---|
| Backend | `eclipse-temurin:21-jdk-alpine` + Maven | `eclipse-temurin:21-jre-alpine` | Jar découpé en couches, utilisateur non-root, health check sur `/actuator/health` |
| Frontend | `node:22-alpine` | `nginx-unprivileged:alpine` | Nginx sans root, reverse proxy `/api`, fallback SPA, cache long des assets |

L'image Nginx du front est utilisée avec `docker compose` (front et API sur la même origine, donc sans CORS).
Sur Render, le front est déployé en site statique, ce qui évite de consommer les heures gratuites d'un deuxième conteneur.

### Configuration de production

Le profil Spring `prod` (`application-prod.yml`) est activé dans l'image Docker. Toute la configuration passe par **variables d'environnement** (aucun secret dans le code) :

| Variable | Rôle |
|---|---|
| `SPRING_DATASOURCE_URL` / `_USERNAME` / `_PASSWORD` | Connexion à PostgreSQL (`?sslmode=require`) |
| `JWT_SECRET` | Clé de signature des jetons. Obligatoire en prod : l'application refuse de démarrer sans elle |
| `CORS_ALLOWED_ORIGINS` | Origine autorisée à appeler l'API (l'URL exacte du front) |
| `STAFFUP_AI_PROVIDER` | `none` en ligne (analyse par mots-clés), `ollama` en local |
| `JAVA_TOOL_OPTIONS` | JVM adaptée à un conteneur de 512 Mo (SerialGC, démarrage rapide) |
| `PORT` | Port imposé par l'hébergeur (8080 par défaut) |
| `VITE_API_URL` | URL de l'API, inscrite dans le front **au moment du build** |

Points d'attention en production :

- **Health check** : Render surveille `/actuator/health`, qui vérifie aussi la connexion à la base.
- **Derrière un proxy** : `server.forward-headers-strategy: framework` permet à Spring de connaître l'URL vue par le navigateur (en-têtes `X-Forwarded-*`).
- **Arrêt propre** : `server.shutdown: graceful` termine les requêtes en cours lors d'un redéploiement.
- **Migrations** : Flyway applique automatiquement le schéma et les données de démo au premier démarrage.
- **Secrets distincts** entre le développement et la production.

### Limites de l'hébergement gratuit

- L'API **s'endort après 15 minutes** sans trafic et met jusqu'à une minute à se réveiller. Le front affiche un message pendant ce temps.
- Pas de GPU : l'analyse IA tourne en **mode mots-clés** en ligne. Le mode LLM (Ollama) s'active en local.
- La démo est publique : une branche Neon `demo-seed` sert de point de restauration des données.

### Redéployer sa propre instance

1. Créer une base PostgreSQL (par exemple sur Neon) et récupérer l'URL de connexion **directe** (sans pooler, pour Flyway).
2. Créer un **web service Docker** pointant sur le dossier `backend`, avec les variables ci-dessus et le health check `/actuator/health`.
3. Créer un **site statique** pointant sur le dossier `frontend` :
    - build : `npm ci && npm run build`
    - dossier publié : `dist`
    - variable `VITE_API_URL` = URL de l'API
    - règle de réécriture `/*` → `/index.html` (pour que le rafraîchissement d'une page fonctionne)
4. Renseigner l'URL exacte du front dans `CORS_ALLOWED_ORIGINS`, sans `/` final.

## Pistes d'amélioration

- Refresh tokens et stockage du jeton dans un cookie `httpOnly`
- Limitation du nombre de tentatives de connexion (rate limiting)
- Contrainte d'exclusion PostgreSQL contre les affectations concurrentes
- Tests front (Vitest, Playwright)
- Notifications par événements (Kafka) lors d'une nouvelle affectation

## Auteur

**Amine** — étudiant en Master 1 MIAGE, Université de Lille.
Recherche un stage de développeur Java / Spring Boot / React d'avril à août/septembre 2027.
[LinkedIn](https://www.linkedin.com/in/mohamed-elamine-hadj-ali-a87a22268/) · [GitHub](https://github.com/amiineee863)
