# Student Management CRUD API

A beginner-friendly Maven-based Spring Boot REST API for managing students.

## Tech stack

- Java 25
- Spring Boot 4.0.8
- Maven
- Spring Web
- Spring Data JPA
- H2 in-memory database

## Run in VS Code (Windows)

1. Extract this project folder.
2. Open the `studentcrud` folder in VS Code.
3. Make sure JDK 25 is installed and `java -version` works.
4. Open Terminal > New Terminal.
5. Run:

```powershell
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run
```

The first run downloads Maven and project dependencies, so an internet connection is required.

Application base URL: `http://localhost:8080`

## REST endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/students` | Create a student |
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get one student |
| PUT | `/api/students/{id}` | Update a student |
| DELETE | `/api/students/{id}` | Delete a student |

### Example POST body

```json
{
  "name": "Aarav Sharma",
  "email": "aarav@example.com",
  "course": "Computer Engineering"
}
```

Use Postman or the VS Code REST Client extension to test the endpoints.

## Database note

This starter project uses an H2 in-memory database so it can run without installing MySQL. Data is cleared when the application stops. We can switch to MySQL in a later development step.

H2 console: `http://localhost:8080/h2-console`

- JDBC URL: `jdbc:h2:mem:studentdb`
- Username: `sa`
- Password: (leave blank)

## Push to GitHub

Create an empty repository on GitHub named `studentcrud` (do not initialize it with a README, license, or .gitignore).

Then run these commands from the project folder, replacing `YOUR-USERNAME` with your GitHub username:

```powershell
git init
git add .
git commit -m "Initial Student CRUD Spring Boot project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/studentcrud.git
git push -u origin main
```

If Git asks you to authenticate, complete the GitHub sign-in flow in your browser.
