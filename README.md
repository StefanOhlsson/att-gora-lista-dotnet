# Att göra-lista (.NET version)

[![Backend CI](https://github.com/StefanOhlsson/att-gora-lista-dotnet/actions/workflows/backend.yml/badge.svg)](https://github.com/StefanOhlsson/att-gora-lista-dotnet/actions/workflows/backend.yml)

En fristående .NET/C#-version av fullstackprojektet **Att göra-lista**. Samma funktionalitet som i originalet (Java/Spring Boot) är byggd med ASP.NET Core, Entity Framework Core, PostgreSQL och en React-frontend. API-kontraktet är detsamma, så frontend fungerar oavsett om backend är skriven i Java eller C#.

Med applikationen kan du skapa uppgifter, ändra status (med automatisk statushistorik) och ta bort uppgifter.

## Innehåll

- [Teknik](#teknik)
- [Snabbstart med Docker](#snabbstart-med-docker)
- [Lokal utveckling](#lokal-utveckling)
- [API](#api)
- [Arkitektur](#arkitektur)
- [Konfiguration](#konfiguration)
- [Tester och CI](#tester-och-ci)
- [Databas och migreringar](#databas-och-migreringar)
- [Felsökning](#felsökning)
- [Fortsatt utveckling](#fortsatt-utveckling)
- [Licens](#licens)

## Teknik

| Del | Teknik |
|---|---|
| Backend | .NET 8, ASP.NET Core Web API, Entity Framework Core 8, Npgsql |
| Databas | PostgreSQL 16 |
| Frontend | React 19, TypeScript, Vite 7, Axios |
| API-dokumentation | Swagger/OpenAPI (Swashbuckle) |
| Tester | xUnit och EF Core InMemory |
| Drift | Docker och Docker Compose, nginx för frontend |
| CI | GitHub Actions (build och test av backend) |

## Snabbstart med Docker

**Krav:** Docker Desktop med Docker Compose v2.

```bash
git clone https://github.com/StefanOhlsson/att-gora-lista-dotnet.git
cd att-gora-lista-dotnet
docker compose up --build
```

Första gången tar bygget en stund. Applikationen är uppe när loggen visar `Now listening on: http://[::]:8080` från backend.

Öppna sedan **http://localhost:5174/** i webbläsaren. Tio exempeluppgifter skapas automatiskt första gången databasen startar.

| Tjänst | Adress |
|---|---|
| Frontend | http://localhost:5174/ |
| Backend API | http://localhost:8081/api/todos |
| Swagger | http://localhost:8081/swagger |
| PostgreSQL | `localhost:5433` (databas `attgoralista`, användare `postgres`, lösenord `postgres`) |

> Portarna på värddatorn (5174, 8081 och 5433) skiljer sig från standardportarna så att Docker-versionen kan köras samtidigt som en lokal utvecklingsmiljö eller originalprojektet.

Stoppa lösningen:

```bash
docker compose down        # stoppar containrarna, databasen behålls
docker compose down -v     # stoppar och raderar även databasvolymen
```

## Lokal utveckling

**Krav:**

- .NET 8 SDK
- Node.js 20.19+ eller 22.12+ (krävs av Vite 7)
- PostgreSQL 16, lokalt installerad eller via Docker
- Valfri editor, till exempel Visual Studio 2022, Rider eller VS Code

| Tjänst | Adress |
|---|---|
| Frontend | http://localhost:5173/ |
| Backend API | http://localhost:8080/api/todos |
| Swagger | http://localhost:8080/swagger |

### 1. Starta PostgreSQL

Enklast är att bara starta databasen från `docker-compose.yml`:

```bash
docker compose up db -d
```

Den databasen exponeras på port **5433**, så du måste peka backend dit (se steg 2).

Använder du en lokalt installerad PostgreSQL på port 5432 räcker det med en användare `postgres` med lösenordet `postgres` och rätt att skapa databaser. Databasen `attgoralista` och dess tabeller skapas automatiskt när backend startar.

### 2. Starta backend

```bash
cd backend/AttGoraLista.Api
dotnet run
```

Backend startar på http://localhost:8080 i Development-läge (se `Properties/launchSettings.json`), så Swagger finns på http://localhost:8080/swagger.

Standardanslutningen i `appsettings.json` pekar på `localhost:5432`. Kör du databasen från Docker (port 5433) skriver du över den med en miljövariabel:

```powershell
# PowerShell
$env:ConnectionStrings__DefaultConnection = "Host=localhost;Port=5433;Database=attgoralista;Username=postgres;Password=postgres"
dotnet run
```

```bash
# bash
ConnectionStrings__DefaultConnection="Host=localhost;Port=5433;Database=attgoralista;Username=postgres;Password=postgres" dotnet run
```

### 3. Starta frontend

Öppna en ny terminal:

```bash
cd frontend
npm install
npm run dev
```

Öppna http://localhost:5173/ i webbläsaren.

Övriga frontendkommandon:

| Kommando | Funktion |
|---|---|
| `npm run dev` | Startar utvecklingsservern med hot reload |
| `npm run build` | Typkontrollerar (`tsc`) och bygger till `dist/` |
| `npm run preview` | Serverar den byggda versionen lokalt |

## API

### Endpoints

| Metod | Endpoint | Beskrivning | Svar |
|---|---|---|---|
| GET | `/api/todos` | Hämta alla uppgifter med historik | 200 |
| GET | `/api/todos/{id}` | Hämta en uppgift | 200, 404 |
| POST | `/api/todos` | Skapa en uppgift | 201 med `Location`-header, 400 |
| PUT | `/api/todos/{id}` | Ersätta alla redigerbara fält | 200, 400, 404 |
| PATCH | `/api/todos/{id}/status` | Ändra status och logga i historiken | 200, 400, 404 |
| DELETE | `/api/todos/{id}` | Ta bort uppgiften och dess historik | 204, 404 |

`PUT` finns i API:et men används inte av den nuvarande frontenden.

### Datamodell

Exempel på ett svar (`TodoResponse`):

```json
{
  "id": 1,
  "title": "Planera sprint",
  "description": "Gå igenom backlog och prioriteringar.",
  "priority": "HOG",
  "status": "STARTAD",
  "createdAt": "2026-11-26T08:00:00Z",
  "updatedAt": "2026-11-26T09:30:00Z",
  "history": [
    { "id": 1, "fromStatus": "REGISTRERAD", "toStatus": "STARTAD", "changedAt": "2026-11-26T09:30:00Z" }
  ]
}
```

Alla tider anges i UTC.

| Fält | Regler |
|---|---|
| `title` | Obligatoriskt, 1–200 tecken |
| `description` | Valfritt, högst 2000 tecken |
| `priority` | `LAG`, `NORMAL`, `HOG` eller `KRITISK`. Standard vid POST är `NORMAL` |
| `status` | `REGISTRERAD`, `STARTAD` eller `AVSLUTAD`. Standard vid POST är `REGISTRERAD` |

Enum-värdena skrivs med versaler och utan å, ä och ö för att API-kontraktet ska vara enkelt och portabelt.

### Exempel

Exemplen använder den lokala porten 8080. Kör du i Docker byter du till 8081.

**bash / Git Bash:**

```bash
# Skapa en uppgift
curl -X POST http://localhost:8080/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Förbered demo","description":"Skapa wow-effekt","priority":"KRITISK"}'

# Ändra status
curl -X PATCH http://localhost:8080/api/todos/1/status \
  -H "Content-Type: application/json" \
  -d '{"status":"STARTAD"}'
```

**PowerShell** (i Windows PowerShell 5.1 är `curl` ett alias för `Invoke-WebRequest`):

```powershell
# Skapa en uppgift
Invoke-RestMethod -Method Post -Uri http://localhost:8080/api/todos `
  -ContentType "application/json; charset=utf-8" `
  -Body '{"title":"Förbered demo","description":"Skapa wow-effekt","priority":"KRITISK"}'

# Ändra status
Invoke-RestMethod -Method Patch -Uri http://localhost:8080/api/todos/1/status `
  -ContentType "application/json" -Body '{"status":"STARTAD"}'
```

### Felhantering

- Ogiltiga anrop, som en tom rubrik eller ett okänt enum-värde, ger **400** med valideringsdetaljer.
- Okända ID:n ger **404**.
- Oväntade fel fångas av ASP.NET Cores problem-details-hantering och returneras som `application/problem+json`.

## Arkitektur

```text
frontend (React, lokalt 5173 / Docker 5174)
        |
        | HTTP / JSON
        v
backend (ASP.NET Core, lokalt 8080 / Docker 8081)
        |
        | Entity Framework Core
        v
PostgreSQL (lokalt 5432 / Docker 5433)
```

### Projektstruktur

```text
.
├── .github/workflows/backend.yml   CI: restore, build och test av backend
├── docker-compose.yml              db, backend och frontend
├── backend/
│   ├── AttGoraLista.sln
│   ├── AttGoraLista.Api/
│   │   ├── Controllers/            HTTP, statuskoder och validering av anrop
│   │   ├── Services/               Affärslogik och statusändringar
│   │   ├── Data/                   DbContext och exempeldata (SeedData)
│   │   ├── Models/                 Databasentiteter och enum-värden
│   │   ├── Dtos/                   API-kontrakt som skyddar databasen från direkt exponering
│   │   ├── Mapping/                Konvertering mellan entiteter och DTO:er
│   │   ├── Properties/             launchSettings.json för lokal körning
│   │   ├── Program.cs              Uppstart, DI, CORS, Swagger och databasinitiering
│   │   └── Dockerfile
│   └── AttGoraLista.Tests/         xUnit-tester för TodoService
└── frontend/
    ├── src/
    │   ├── App.tsx                 Gränssnittet: lista, formulär, status och borttagning
    │   ├── api.ts                  Alla anrop till backend
    │   └── types.ts                TypeScript-typer som speglar API:ets DTO:er
    ├── nginx.conf                  Serverar den byggda appen i Docker
    └── Dockerfile
```

## Konfiguration

| Variabel | Exempel | Funktion |
|---|---|---|
| `ConnectionStrings__DefaultConnection` | `Host=db;Port=5432;...` | PostgreSQL-anslutning. Skriver över `appsettings.json` |
| `ASPNETCORE_ENVIRONMENT` | `Development` | .NET-miljö. Swagger visas bara i `Development` |
| `ASPNETCORE_URLS` | `http://+:8080` | Adress som backend lyssnar på |
| `VITE_API_BASE_URL` | `http://localhost:8080/api` | Frontendens API-basadress. Läses vid **build**, inte vid körning |

`VITE_API_BASE_URL` byggs in i JavaScript-koden. Byter du adress i Docker måste frontend-avbildningen byggas om (`docker compose up --build`).

### CORS

Backend tillåter anrop från `http://localhost:5173` (lokalt) och `http://localhost:5174` (Docker), se `Program.cs`. I produktion ska tillåtna origins begränsas till den verkliga domänen.

## Tester och CI

Kör backendtesterna från repots rot:

```bash
dotnet test backend/AttGoraLista.sln
```

Testerna använder EF Core InMemory och kräver ingen databas. De verifierar att:

- en uppgift kan skapas
- en statusändring skapar en historikpost
- en uppgift som saknas ger ett kontrollerat resultat (`null`)

GitHub Actions ([backend.yml](.github/workflows/backend.yml)) bygger och testar backend vid varje push och pull request som rör `backend/`. Frontenden har ännu inga automatiska tester.

## Databas och migreringar

För att det ska vara enkelt att komma igång använder projektet `Database.EnsureCreatedAsync()`, som skapar databasen och tabellerna automatiskt. `SeedData` lägger bara in exempeldata om tabellen är tom.

`EnsureCreated` uppdaterar **inte** ett befintligt schema. Ändrar du modellerna måste databasen raderas och skapas om (se [Felsökning](#felsökning)).

För produktion bör du byta till EF Core-migreringar:

```bash
cd backend/AttGoraLista.Api
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
```

Byt därefter `EnsureCreatedAsync()` mot `MigrateAsync()` i `Program.cs`. Radera den befintliga databasen innan du kör första gången, eftersom tabellerna från `EnsureCreated` annars krockar med migreringen.

## Felsökning

| Problem | Lösning |
|---|---|
| Frontend visar nätverksfel lokalt | Kontrollera att backend körs på http://localhost:8080 och att frontend körs på port 5173, eftersom CORS bara tillåter 5173 och 5174 |
| Backend kan inte ansluta till databasen | Kontrollera porten: Docker-databasen ligger på **5433**, inte 5432 |
| En port är redan upptagen | Stoppa processen som använder porten, eller ändra portmappningen i `docker-compose.yml` |
| Fel om kolumner eller tabeller efter att modellen ändrats | Radera databasen: `docker compose down -v` och starta igen |
| `curl` beter sig konstigt i PowerShell | Använd `curl.exe` eller `Invoke-RestMethod` (se [Exempel](#exempel)) |

## Fortsatt utveckling

1. Lägg till autentisering med OpenID Connect och JWT.
2. Ersätt `EnsureCreated` med riktiga migreringar.
3. Lägg till integrationstester med `WebApplicationFactory` och Testcontainers för PostgreSQL.
4. Lägg till frontendtester och bygg frontend i CI.
5. Lägg till paginering, filtrering och optimistic concurrency.

## Licens

Ingen licens har valts ännu. Utan en licensfil har ingen annan rätt att använda, kopiera eller ändra koden.
