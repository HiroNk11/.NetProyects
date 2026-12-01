# C# and .NET practice projects

[English](README.en.md) · [Español](README.md)

A collection of independent C#, .NET Framework and ASP.NET Core projects covering console, desktop, web, APIs and data persistence. Each project has its own scope and can evolve independently.

## Featured projects

- [Web help desk](Web/01-MesaAyuda/README.md): users and roles, ticket tracking, comments, history and concurrency control. ASP.NET Core MVC on .NET 10, Identity, EF Core and SQLite, with unit and HTTP integration tests.
- [Space-booking API](WebApi/05-ReservasEspacios/README.md): private authentication, non-overlapping reservations, idempotent retries and cancellation. ASP.NET Core 10 and SQLite, with OpenAPI and HTTP concurrency tests.

## Repository map

| Directory | Scope |
| --- | --- |
| `Consola/` | 17 examples: calculator, conversion, guessing game, tasks, students, contacts/CSV, products, ATM, library, sales, hotel bookings, expenses, appointments, invoicing, bank accounts and LINQ reports |
| `WindowsForms/` | Visual calculator, tasks, MVC contacts, SOLID products, MVC sales and an EF-ready product example |
| `SOLID/` | Order notifications, reports and payment processing |
| `Arquitectura/` | Clean Architecture inventory, room reservations and support tickets |
| `PatronesDiseno/` | Strategy, Factory, Repository, Observer, Adapter, Command, Decorator, Mediator and Chain of Responsibility |
| `SqlServer/` | Contacts and orders with tables, stored procedures and triggers |
| `MVC/` | MVC task manager |
| `Datos/` | Power BI sales dashboard |
| `EntityFramework/` | EF6 migration guide |
| `WebApi/` | Products, orders, appointments, library and modern space reservations |
| `Web/` | Modern help desk |
| `Herramientas/` | File logging, App.config and JSON/XML serialization |
| `Pruebas/` | Basic unit tests without external packages |

The [Spanish index](README.md#estructura) lists the exact existing subdirectory names. Paths and identifiers are intentionally unchanged.

## Technical scope

Examples explore validation, business rules, services/repositories, MVC, SOLID, layered architecture, files, LINQ, SQL Server and EF. Some use test data or in-memory storage. The EF guide describes a pending integration; roadmap sections describe proposals rather than implemented features.

## Run and validate

Open the individual project in Visual Studio and use `Ctrl + F5`. For the modern help desk, follow its [.NET CLI setup](Web/01-MesaAyuda/README.md#ejecutar-localmente); Visual Studio and SQL Server are not required. For reservations, follow the [setup and HTTP walkthrough](WebApi/05-ReservasEspacios/README.md#ejecutar). Configure credentials privately.

```powershell
# Windows; .NET 10 SDK is required to include the help desk.
./scripts/build-all.ps1
# Only .NET Framework projects:
./scripts/build-all.ps1 -FrameworkOnly
```

GitHub Actions includes .NET Framework builds, `mesa-ayuda.yml` for Linux build/tests/publish validation, and `reservas-espacios.yml` for modern API/HTTP concurrency checks. Consult Actions for actual run results.

## Roadmap

Potential extensions include Facade/Proxy/Template Method, SQL-backed Windows Forms applications, ASP.NET MVC web apps and commercial dashboards/star schemas. These are development directions, not claims of completed functionality. Individual technical guides currently retain their source language.
