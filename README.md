# task-api

Spring Boot REST API for task management. Uses [task-core](https://github.com/NiangOos/task-core) as a library dependency.

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a new task |
| GET | `/api/tasks` | List all tasks |
| PUT | `/api/tasks/{id}/status` | Update a task's status |
| GET | `/api/tasks/done/count` | Count completed tasks |

## Request Examples

**Create a task:**
```bash
curl -X POST http://localhost:8085/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"My task","description":"Task description","status":"TODO"}'
```

**List all tasks:**
```bash
curl http://localhost:8085/api/tasks
```

**Update status:**
```bash
curl -X PUT http://localhost:8085/api/tasks/1/status \
  -H "Content-Type: application/json" \
  -d '{"status":"DONE"}'
```

**Count completed tasks:**
```bash
curl http://localhost:8085/api/tasks/done/count
```

## Configuration

`application.properties`:
- Server port: `8085`
- Database: MySQL (`taskdb`)

## Run Locally

Prerequisites: Java 21, Maven, MySQL running on port 3306 with a `taskdb` database.

```bash
mvn spring-boot:run
```

## Docker

```bash
mvn clean package -DskipTests
docker build -t niangoos/task-api:latest .
docker run -p 8085:8085 niangoos/task-api:latest
```

The image is available on Docker Hub: `niangoos/task-api:latest`

## Tech Stack

- Java 21
- Spring Boot 3.2.5
- task-core 0.3.0
- MySQL
- Docker
