# Security Demo

Spring Boot security demo application with JWT authentication, role-based access control, and an in-memory H2 database.

## What It Includes

- Spring Boot 3.5.15
- Spring Security with stateless JWT authentication
- JDBC-backed users and authorities stored in H2
- Demo endpoints for public, user, and admin access

## Requirements

- Java 17
- Maven 3.9+ or the included Maven Wrapper

## Run The App

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
mvnw.cmd spring-boot:run
```

The application starts on the default Spring Boot port, `8080`.

## Authentication Flow

1. Start the app.
2. Call `POST /sign-in` with a JSON body containing `username` and `password`.
3. Copy the returned JWT token.
4. Send the token in the `Authorization` header as `Bearer <token>`.

Example login request:

```json
{
  "username": "user1",
  "password": "password1"
}
```

Example response:

```json
{
  "jwtToken": "<token>",
  "username": "user1",
  "roles": ["ROLE_USER"]
}
```

## Demo Users

The app seeds two users on startup:

- `user1` / `password1` with role `USER`
- `admin` / `adminPass` with role `ADMIN`

## Available Endpoints

- `GET /hello` - public endpoint
- `POST /sign-in` - authenticate and receive a JWT
- `GET /user` - requires role `USER`
- `GET /admin` - requires role `ADMIN`
- `GET /h2-console` - H2 database console

## H2 Console

The H2 console is enabled for local development.

- Console URL: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:test`
- Username and password are not configured in this project, so use the defaults required by your local Spring/H2 setup if prompted.

## Project Structure

- `src/main/java/com/example/securitydemo` - application code and security configuration
- `src/main/java/com/example/securitydemo/jwt` - JWT request, response, utilities, and filter classes
- `src/main/resources/schema.sql` - H2 schema for users and authorities

## Notes

- Authentication is stateless.
- JWT secrets and expiration settings are configured in `src/main/resources/application.properties`.