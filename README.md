# DSList

REST API for game lists, built with Java 17 and Spring Boot. Games can be grouped into lists and reordered.

## Stack

- Java 17, Spring Boot 3
- Spring Data JPA
- H2 for tests and PostgreSQL for dev and production
- Maven

## Endpoints

| Method | Route | Description |
|---|---|---|
| GET | /games | List all games |
| GET | /games/{id} | Get game details |
| GET | /lists | List all game lists |
| GET | /lists/{listId}/games | Games in a list |
| POST | /lists/{listId}/replacement | Move a game to a new position in a list |

## How to run

```bash
./mvnw spring-boot:run
```

The default `test` profile uses an in-memory H2 database seeded from `import.sql`. Set `APP_PROFILE=dev` to use PostgreSQL.
