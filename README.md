# 🎓 InnoSistemas — Core Service (Auth, Users & Projects)

**Spring Boot microservice for an academic collaboration platform: JWT authentication, role-based access for professors and students, and project management on PostgreSQL.**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(Neon)-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

## Overview

InnoSistemas helps professors and students manage team projects, tasks and deliverables. The platform is split into microservices:

| Service | Responsibility |
|---|---|
| **InnoSistemas-Backend** (this repo) | Authentication, users, roles and projects |
| [**InnoSistemas Feedback & Comments**](https://github.com/JuanCOD001116/InnoSistemas-retroalimentacion-comentarios) | Feedback and comments on projects, tasks and deliverables, with real-time notifications (RabbitMQ + WebSocket) |

## Features

- 🔐 **Stateless security:** Spring Security with a custom JWT filter (HS256) and a `UserDetailsService` backed by the database.
- 👥 **Role-based access control:** users, roles and permissions modeled in the domain (professor and student roles).
- 📁 **Project management** endpoints: `AuthController`, `UserController`, `RoleController`, `UserRoleController`, `ProjectController`.
- 🗄️ **Versioned schema:** Flyway migrations on PostgreSQL (Neon serverless).
- 📖 **API docs:** OpenAPI/Swagger configuration and a database health-check endpoint.
- 🔑 **Secrets out of the code:** all database credentials come from environment variables.

## Quick start

```bash
cd InnoSistemas/InnoSistemas
export DB_URL="jdbc:postgresql://<host>:5432/<database>?sslmode=require"
export DB_USERNAME="<db-user>"
export DB_PASSWORD="<db-password>"
./mvnw spring-boot:run
```

---

## Documentación (español)

## Configuración de variables de entorno y manejo de secretos

Para evitar commitear credenciales en texto plano, la aplicación lee la configuración de la base de datos desde variables de entorno.

### Variables requeridas
- `DB_URL`: URL JDBC de PostgreSQL. Ejemplo Neon (AWS): `jdbc:postgresql://<your-neon-host>:5432/neondb?sslmode=require&channel_binding=require`
- `DB_USERNAME`: usuario de la base de datos. Ej: `<db-user>`
- `DB_PASSWORD`: contraseña del usuario. Debe establecerse siempre por variable de entorno.

Si no defines estas variables, por defecto se usará la URL y el usuario de Neon anteriores, pero la app no arrancará sin `DB_PASSWORD`.

### Cómo establecer variables de entorno (Neon)

#### Windows PowerShell
```powershell
$env:DB_URL = "jdbc:postgresql://<your-neon-host>:5432/neondb?sslmode=require&channel_binding=require"
$env:DB_USERNAME = "<db-user>"
$env:DB_PASSWORD = "<your-db-password>"

./mvnw spring-boot:run
```

Para que persistan entre sesiones, configúralas en el perfil de Windows o usa un gestor de secretos.

#### Linux / macOS (bash/zsh)
```bash
export DB_URL="jdbc:postgresql://<your-neon-host>:5432/neondb?sslmode=require&channel_binding=require"
export DB_USERNAME="<db-user>"
export DB_PASSWORD="<your-db-password>"

./mvnw spring-boot:run
```

#### Maven (variables inline)
```bash
DB_URL="jdbc:postgresql://<your-neon-host>:5432/neondb?sslmode=require&channel_binding=require" \
DB_USERNAME=<db-user> \
DB_PASSWORD="<your-db-password>" \
./mvnw spring-boot:run
```

### Dónde se usan en la app
En `src/main/resources/application.properties`:
```properties
spring.datasource.url=${DB_URL:jdbc:postgresql://<your-neon-host>:5432/neondb?sslmode=require&channel_binding=require}
spring.datasource.username=${DB_USERNAME:<db-user>}
spring.datasource.password=${DB_PASSWORD}
```

### Manejo de secretos (recomendaciones)
- No commitees contraseñas en repositorios. Usa variables de entorno o un Secret Manager.
- Para despliegues (Docker/Kubernetes/CI):
  - Docker: usa `--env-file` o secretos de Docker.
  - Kubernetes: usa `Secret` y móntalo como variables o volúmenes.
  - CI (GitHub Actions, GitLab CI): almacena en Secrets del proyecto y expórtalos en el job.
- Rota contraseñas periódicamente y limita permisos del usuario de DB.
- Habilita `sslmode=require` (ya configurado) para cifrar la conexión.
