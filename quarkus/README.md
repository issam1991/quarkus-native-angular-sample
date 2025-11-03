# Quarkus Native Users (MariaDB)

A minimal Quarkus project that mirrors the Spring Boot Native sample: REST CRUD for users, MariaDB persistence, OpenAPI docs, and native Docker image.

## Tech
- Quarkus 3.15.1
- RESTEasy Reactive + Jackson
- Hibernate ORM with Panache
- MariaDB JDBC
- SmallRye OpenAPI + Swagger UI

## Run (JVM)
```bash
./mvnw quarkus:dev
# or
./mvnw clean package && java -jar target/quarkus-app/quarkus-run.jar
```

## Build Native Docker Image (container build)
No local GraalVM required.
```bash
mvn -Pnative -Dquarkus.native.container-build=true -Dquarkus.container-image.build=true -Dquarkus.container-image.name=quarkus-native-users -Dquarkus.container-image.tag=latest clean package
```
This will build and publish a native image container (if you are logged in to the registry).

Alternatively, build a local native executable then containerize:
```bash
./mvnw -Pnative -Dquarkus.native.container-build=true clean package
# Then (if not automatically built):
docker build -f src/main/docker/Dockerfile.native -t quarkus-native-users:latest .
```

## Docker Compose (MariaDB + App)
```bash
docker compose up -d
```
- App: http://localhost:8081
- OpenAPI: http://localhost:8081/q/swagger-ui

## API
- GET /api/users
- GET /api/users/{id}
- POST /api/users
- PUT /api/users/{id}
- DELETE /api/users/{id}
- GET /api/users/count

## Config
`src/main/resources/application.properties` controls DB connection and OpenAPI path.

## Notes
- Adjust `docker-compose.yml` image name to match your registry if needed.
- On first run, MariaDB can take a few seconds to initialize; Compose waits on healthcheck.
