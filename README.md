# Students Management System API

ASP.NET Core 8 Web API, EF Core 8 Code-First, SQL Server, JWT auth, Repository
+ Service layers, FluentValidation, Swagger, global exception middleware.

## Project layout

```
StudentsManagementSystem/
├── StudentsManagementSystem.sln
└── src/StudentsManagementSystem.API/
    ├── Controllers/        AuthController, StudentsController
    ├── Data/                ApplicationDbContext
    ├── DTOs/Auth, DTOs/Students
    ├── Filters/             ValidationFilter (runs FluentValidation)
    ├── Helpers/             PasswordHasher (PBKDF2)
    ├── Middleware/          GlobalExceptionMiddleware
    ├── Migrations/          InitialCreate + snapshot
    ├── Models/               User, Student
    ├── Repositories/        Interfaces + Implementations
    ├── Services/            Interfaces + Implementations
    ├── Validators/          FluentValidation validators
    ├── Program.cs
    ├── appsettings.json
    └── StudentsManagementSystem.API.csproj
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server (LocalDB, a local instance, Docker, or Azure SQL)
- VS Code with the **C# Dev Kit** extension (or any editor)
- EF Core CLI tool: `dotnet tool install --global dotnet-ef`

## Step-by-step: from zero to running API

### 1. Open the project

```bash
cd StudentsManagementSystem
code .
```

### 2. Restore NuGet packages

```bash
dotnet restore
```

This pulls down EF Core, the SQL Server provider, JWT bearer auth,
FluentValidation, and Swashbuckle — everything listed in the `.csproj`.

### 3. Configure your connection string

Edit `src/StudentsManagementSystem.API/appsettings.json` and point
`ConnectionStrings:DefaultConnection` at your SQL Server instance, e.g.:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=StudentsManagementDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
}
```

For SQL auth instead of Windows auth, use something like:
`Server=localhost;Database=StudentsManagementDb;User Id=sa;Password=YourPassword;TrustServerCertificate=True;`

> For real production use, also replace `Jwt:Key` in `appsettings.json` with a
> long, random secret (store it via `dotnet user-secrets` or environment
> variables — never commit a real key).

### 4. Build

```bash
cd src/StudentsManagementSystem.API
dotnet build
```

### 5. Apply the EF Core migration (creates the database + tables + seed data)

The migration files are already included in `Migrations/`, so you can apply
them directly:

```bash
dotnet ef database update
```

This creates the `StudentsManagementDb` database with `Users` and `Students`
tables, the unique indexes, the `Students → Users` foreign key, and seeds one
admin row (`username: admin`, `password: Admin@123`).

> **Note:** `Program.cs` also calls `db.Database.Migrate()` automatically at
> startup, so simply running the app (step 6) will create/update the database
> too if you skip this step.

If you ever change a model class and want to (re)generate a migration
yourself instead of using the included one:

```bash
dotnet ef migrations add <MigrationName>
dotnet ef database update
```

### 6. Run the API

```bash
dotnet run
```

Or, for hot-reload during development:

```bash
dotnet watch run
```

The console will print the listening URLs (e.g. `https://localhost:7226`).
Swagger UI opens automatically at `/swagger`.

### 7. Try it out

**Login** (`POST /api/auth/login`):

```json
{
  "username": "admin",
  "password": "Admin@123"
}
```

Copy the `token` from the response, then in Swagger click **Authorize** and
paste the token (just the raw token — Swagger adds the `Bearer ` prefix).

**Student endpoints** (all require the Authorization header):

- `GET /api/students` — list all, each with `createdByUserName`
- `GET /api/students/{id}`
- `POST /api/students`
- `PUT /api/students/{id}`
- `DELETE /api/students/{id}`

Example `POST /api/students` body:

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "dateOfBirth": "2002-05-14",
  "course": "Computer Science",
  "enrollmentDate": "2024-09-01"
}
```

## Quick command reference (VS Code terminal)

```bash
# from the solution root
dotnet restore
dotnet build

# from src/StudentsManagementSystem.API
dotnet ef migrations add InitialCreate   # only if you need to regenerate
dotnet ef database update
dotnet watch run
```

## Architecture notes

- **Repository Pattern**: `IStudentRepository` / `IUserRepository` abstract
  EF Core away from the service layer, fulfilling the Dependency Inversion
  Principle — services depend on interfaces, not on `DbContext` directly.
- **Service Layer**: `IStudentService` / `IAuthService` hold business rules
  (e.g. duplicate-email checks, DTO mapping) and are the only layer
  controllers talk to (Single Responsibility per layer).
- **DTOs**: Controllers never expose EF entities directly — `StudentCreateDto`,
  `StudentUpdateDto`, and `StudentResponseDto` keep the public contract
  separate from the persistence model.
- **CreatedByUserName**: resolved with a LINQ query
  (`_context.Students.Include(s => s.CreatedByUser)`), which EF Core
  translates into a SQL `JOIN` against `Users`, avoiding N+1 queries.
- **JWT**: `TokenService` signs tokens with `HmacSha256` using the key from
  `appsettings.json:Jwt:Key`; `Program.cs` configures `JwtBearer` validation
  with matching issuer/audience/key. `[Authorize]` on `StudentsController`
  protects every CRUD action; `[AllowAnonymous]` on `Login` keeps it public.
- **Validation**: FluentValidation validators are auto-discovered via
  `AddValidatorsFromAssemblyContaining<T>()` and run by a global
  `ValidationFilter` action filter — no per-action boilerplate needed.
- **Global error handling**: `GlobalExceptionMiddleware` is the first
  middleware in the pipeline, so it catches anything thrown later
  (including by auth/MVC) and returns a consistent JSON error shape.
