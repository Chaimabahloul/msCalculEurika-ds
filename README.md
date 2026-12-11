# msCalculEurika : Architecture microservices et déploiement Docker

Projet de base fourni par l'enseignante dans le cadre du cours DevOps.
Déploiement, tests et documentation réalisés par [Ton nom].

## Architecture

| Service | Port | Rôle |
|---|---|---|
| Eureka-Service | 8761 | Serveur de découverte de services |
| Caculatrice-Service | 8084 | Calcul (somme...) avec base MySQL |
| CalculStatistique-Service | 8083 | Statistiques (moyenne), appelle Calculatrice via Eureka |
| Gateway-Service | 8181 | Point d'entrée unique (Spring Cloud Gateway) |
| MySQL | 3306 | Base `calculdb1` |

## Prérequis

Java 17, Maven 3.9, Git, Docker Desktop.

## Build

    cd Eureka-Service && .\mvnw.cmd clean package -DskipTests && cd ..
    cd Caculatrice-Service && .\mvnw.cmd clean package -DskipTests && cd ..
    cd CalculStatistique-Service && .\mvnw.cmd clean package -DskipTests && cd ..
    cd Gateway-Service && .\mvnw.cmd clean package -DskipTests && cd ..

## Déploiement

    docker compose up -d --build
    docker compose ps

## Tests

- Eureka : http://localhost:8761
- Somme : http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20
- Moyenne : http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=10&b=20
- Routes Gateway : http://localhost:8181/actuator/gateway/routes

Résultat obtenu : [écris ce que tu as vraiment vu, ex. somme = 30]

## Points techniques

- Dans un conteneur, `localhost` désigne le conteneur lui-même : les services joignent Eureka via la variable
  `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/`.
- Les conteneurs communiquent sur le même réseau Docker (créé par Compose).

## Monitoring

Prometheus (`prometheus.yml`) collecte `/actuator/prometheus`, Grafana affiche les dashboards (http://localhost:3000).

## Commandes utiles

    docker compose logs gateway-service
    docker compose restart
    docker compose down
