# Microservices Spring Cloud : du code au monitoring

> Projet du module **DevOps** : déployer une architecture microservices (Spring Boot / Spring Cloud) et l'accompagner d'une chaîne CI/CD complète : **Maven, Docker, GitHub Actions, Docker Hub, Prometheus, Grafana**.

---

## Sommaire

1. [Ce que ce projet permet de faire](#ce-que-ce-projet-permet-de-faire)
2. [Vue d'ensemble de l'architecture](#vue-densemble-de-larchitecture)
3. [Avant de commencer](#avant-de-commencer)
4. [Lancer le projet sans Docker](#lancer-le-projet-sans-docker)
5. [Passer à Docker](#passer-à-docker)
6. [Automatisation avec GitHub Actions](#automatisation-avec-github-actions)
7. [Supervision](#supervision)
8. [Le cycle DevOps en un coup d'oeil](#le-cycle-devops-en-un-coup-doeil)
9. [Problèmes rencontrés et solutions](#problèmes-rencontrés-et-solutions)
10. [Bilan](#bilan)

---

## Ce que ce projet permet de faire

- Versionner le code avec **Git** et **GitHub**.
- Compiler chaque microservice avec **Maven** et produire les fichiers JAR.
- Vérifier que les services se découvrent et communiquent (**Eureka**, **Gateway**).
- Conteneuriser chaque service avec **Docker**, puis tout lancer avec **Docker Compose**.
- Automatiser le build, la vérification et la publication des images via **GitHub Actions**.
- Surveiller l'état des services avec **Actuator**, **Prometheus** et **Grafana**.

---

## Vue d'ensemble de l'architecture

| Composant | À quoi il sert | Port |
|---|---|---|
| **Eureka-Service** | Annuaire des services : chacun s'y déclare et les autres le retrouvent par son nom | `8761` |
| **Caculatrice-Service** | Effectue les calculs (somme, ...) et enregistre les résultats dans MySQL | `8084` |
| **CalculStatistique-Service** | Calculs statistiques (moyenne, ...) ; appelle la calculatrice via OpenFeign | `8083` |
| **Gateway-Service** | Porte d'entrée unique (Spring Cloud Gateway) qui redirige vers les services connus d'Eureka | `8181` |
| **MySQL** | Base `calculdb1` utilisée par la calculatrice | `3306` (`3307` côté machine hôte) |
| **Prometheus** | Récupère les métriques des services | `9091` |
| **Grafana** | Affiche les tableaux de bord | `3000` |

```mermaid
flowchart LR
    Client --> Gateway[Gateway :8181]
    Gateway --> Calc[Calculatrice :8084]
    Gateway --> Stat[CalculStatistique :8083]
    Stat --> Calc
    Calc --> DB[(MySQL)]
    Gateway -.-> Eureka[Eureka :8761]
    Calc -.-> Eureka
    Stat -.-> Eureka
    Prometheus --> Calc
    Prometheus --> Stat
    Grafana --> Prometheus
```

**Comment ça marche ?**
Au démarrage, chaque microservice s'inscrit auprès d'Eureka. La Gateway consulte ensuite Eureka (grâce à `discovery.locator`) et crée automatiquement une route par service, par exemple `/calculatrice-service/**`. Le client n'a donc qu'**une seule adresse** à retenir.

---

## Avant de commencer

Vous aurez besoin de :

- **Java JDK 17** ou plus
- **Apache Maven 3.9** ou plus
- **Git**
- **Docker Desktop** (avec WSL 2 sous Windows)
- Un éditeur : **VS Code** ou **IntelliJ IDEA**

---

## Lancer le projet sans Docker

### 1. Construire les services

Dans le dossier de chaque service :

```bash
cd Eureka-Service
mvn clean package
```

Le JAR est créé dans `target/` (ex. `Eureka-Service-0.0.1-SNAPSHOT.jar`).

### 2. Démarrer dans le bon ordre

1. Eureka
2. Calculatrice
3. Statistique
4. Gateway

```bash
java -jar target/Eureka-Service-0.0.1-SNAPSHOT.jar
```

> **Attention :** MySQL doit tourner en local. La base `calculdb1` est créée toute seule grâce à `createDatabaseIfNotExist=true`.

### 3. Vérifier que tout répond

| Service | URL de test |
|---|---|
| Eureka | http://localhost:8761 |
| Calculatrice | http://localhost:8084/api/calcul/somme?a=10&b=20 |
| Statistique | http://localhost:8083/api/stats/moyenne?a=10&b=20 |
| Gateway | http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20 |

---

## Passer à Docker

### Un Dockerfile par service

Chaque microservice contient un `Dockerfile` à côté de son `pom.xml`, construit en **deux étapes** :

```dockerfile
# Étape 1 : compilation
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Étape 2 : image finale
FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]
```

**Pourquoi deux étapes ?**

- Le dossier `target/` n'est pas dans Git. Copier un JAR déjà compilé ferait échouer le build sur GitHub Actions.
- Maven compile dans la première étape ; seule la sortie (le JAR) est gardée dans l'image finale, qui est donc plus légère.
- Les tests sont désactivés (`-DskipTests`) : celui de la calculatrice exige une base MySQL, absente pendant la construction de l'image.

### Tout orchestrer avec Docker Compose

Le fichier `docker-compose.yml` à la racine relie tous les conteneurs via le réseau `micro-net`.

```bash
docker compose build          # construire les images
docker compose up -d          # démarrer en arrière-plan
docker compose ps             # voir l'état
docker compose logs gateway-service
docker compose down           # tout arrêter
```

**À retenir :**

- Dans Docker, les services se contactent par **nom de conteneur** (`http://eureka-server:8761/eureka/`), jamais par `localhost` (qui désignerait le conteneur lui-même).
- Eureka et MySQL sont configurés par **variables d'environnement** (`EUREKA_CLIENT_SERVICEURL_DEFAULTZONE`, `SPRING_DATASOURCE_URL`, ...) : le même code fonctionne en local et dans Docker.
- Un **healthcheck** sur MySQL combiné à `depends_on: condition: service_healthy` empêche la calculatrice de démarrer avant que la base soit prête.
- MySQL est publié sur le port **3307** de l'hôte pour éviter le conflit avec une installation locale (3306).

---

## Automatisation avec GitHub Actions

Deux workflows sont définis dans `.github/workflows/`.

### CI : `ci.yml` (Docker Compose CI)

Déclenché à chaque `push` ou `pull_request` sur `main`, il s'assure que l'ensemble fonctionne :

1. Récupération du code (`actions/checkout`)
2. `docker compose build` : construction des 4 images
3. `docker compose up -d` : démarrage des conteneurs
4. Pause de 60 secondes
5. `docker ps` et `docker compose logs` : état et journaux
6. `docker compose down` : arrêt systématique, même en cas d'échec

**Objectif :** repérer tout de suite une erreur de compilation, de configuration ou de démarrage.

### CD : `docker-publish.yml` (Build and Push Microservice Images)

Il construit puis publie les images sur Docker Hub. Une **matrice** lance le même job pour les 4 services en parallèle (`fail-fast: false` : un échec n'interrompt pas les autres).

Étapes :

1. Checkout du dépôt
2. Installation de Docker Buildx
3. Connexion à Docker Hub (sauf sur les pull requests)
4. Génération automatique des tags (`docker/metadata-action`)
5. Build et push (`docker/build-push-action`) avec cache GitHub Actions pour accélérer les exécutions suivantes

### Sécurité des identifiants

Aucun identifiant dans le code. Ils sont enregistrés dans **Settings > Secrets and variables > Actions** :

| Nom | Type | Contenu |
|---|---|---|
| `DOCKERHUB_USERNAME` | Variable | Nom d'utilisateur Docker Hub |
| `DOCKERHUB_TOKEN` | Secret | Jeton d'accès Docker Hub (droits Read & Write) |

**Remarque :** le jeton remplace le mot de passe, et on peut le révoquer à tout moment sans toucher au compte.

### Les tags des images

| Événement | Tags produits |
|---|---|
| Push sur `main` | `main` et `latest` |
| Tag Git `v1.0.0` | `1.0.0` et `1.0` |
| Pull request | aucun push (build de vérification seulement) |

- `main` : image issue de la branche principale.
- `latest` : dernière version publiée.
- `1.0.0` : version figée, idéale pour un déploiement reproductible.

Pour publier une version :

```bash
git tag v1.0.0
git push origin v1.0.0
```

### Images disponibles sur Docker Hub

Compte : **chaimabah3**

- `chaimabah3/eureka-service`
- `chaimabah3/calculatrice-service`
- `chaimabah3/calculstatistique-service`
- `chaimabah3/gateway-service`

```bash
docker pull chaimabah3/eureka-service:latest
```

---

## Supervision

### Actuator + Micrometer

Chaque service expose ses métriques grâce à :

- `spring-boot-starter-actuator`
- `micrometer-registry-prometheus`

et à cette configuration :

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=always
```

| Endpoint | Rôle |
|---|---|
| `/actuator/health` | État de santé du service |
| `/actuator/prometheus` | Métriques au format Prometheus (mémoire JVM, threads, CPU, requêtes HTTP) |

### Prometheus

Toutes les **15 secondes**, Prometheus lit `/actuator/prometheus` sur chaque service et conserve les valeurs sous forme de séries temporelles (configuration dans `prometheus.yml`).

Vérification : http://localhost:9091/targets (les cibles doivent être **UP**).

### Grafana

Grafana est relié automatiquement à Prometheus par provisioning (URL `http://prometheus:9090`). Accès : http://localhost:3000

| Panneau | Requête PromQL |
|---|---|
| Disponibilité des microservices | `up` |
| Mémoire JVM utilisée | `jvm_memory_used_bytes` |
| Threads JVM | `jvm_threads_live_threads` |

---

## Le cycle DevOps en un coup d'oeil

```text
Code -> Build (Maven) -> Test -> Package (Docker) -> Release (Docker Hub)
     -> Deploy (Docker Compose) -> Operate (ps / logs / restart) -> Monitor (Prometheus + Grafana)
```

---

## Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Accès refusé à MySQL local | Le projet utilisait `root` sans mot de passe | Mot de passe local réinitialisé, puis vidé dans le dépôt (aucun secret dans Git) |
| Gateway : erreur 404 dans Docker | Elle cherchait Eureka sur `localhost:8761`, introuvable depuis un conteneur | `defaultZone: ${EUREKA_CLIENT_SERVICEURL_DEFAULTZONE:http://localhost:8761/eureka/}` : valeur Docker si définie, sinon `localhost` |
| `/actuator/prometheus` en 404 | Dépendance Micrometer placée dans `<dependencyManagement>` au lieu de `<dependencies>` | Déplacée dans `<dependencies>`, puis image reconstruite |
| Conflit sur le port 3306 | MySQL déjà installé en local | MySQL Docker publié sur le port 3307 |
| Authentification GitHub refusée | Ancien jeton révoqué | Nouveau jeton créé avec les droits `repo` et `workflow` |

---

## Bilan

Ce projet m'a fait passer de microservices lancés à la main à une **chaîne entièrement automatisée** :

- le code est versionné sur GitHub ;
- chaque push déclenche la construction et la vérification des images ;
- les images validées sont publiées sur Docker Hub avec des tags clairs ;
- tout se déploie en **une seule commande** avec Docker Compose ;
- l'état des services est suivi en continu avec Prometheus et Grafana.
