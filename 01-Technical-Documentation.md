# Vision & Goal

StatWeaver Engine is a modular, multi-game RPG build planning platform designed as a reusable foundation for multiple RPG systems.

The engine provides:

* Multi-game support
* Version-aware content modeling
* Modular stat & modifier calculation
* Clean Architecture separation
* Extensible game modules

# High-Level Architecture

## Backend

* ASP.NET Core Web API – HTTP interface & host
* Entity Framework Core – ORM & persistence
* Microsoft SQL Server – relational database
* Clean Architecture layering

## Frontend

* React + TypeScript
* Feature-based modular structure
* Skill tree visualization (graph-based rendering)

# Architectural Principle

* Strict separation of concerns
* Dependency rule (outer layers depend on inner layers only)
* Game-agnostic core domain
* Extensible stat calculation engine
* Version-aware modeling

# Solution Structure

The solution enforces Clean Architecture via separate projects per layer.<br>
StatWeaver.Engine.sln

## StatWeaver.Engine.Domain

**Project Type**: .NET Class Library<br>
**Responsibility**: Core business model & rules

**Contains**:

* Entities (Game, Build, Skill, Stat, etc.)
* Value Objects
* Enums
* Domain Rules
* Domain Events (optional)
* Base abstractions

**Folder Structure**:

* /Entities         → Aggregate Roots & entities (Game, Build, Skill, Stat, ...)
* /ValueObjects     → Immutable domain value types (e.g., StatKey, GameKey)
* /Enums            → Domain enums (ModifierKind, SkillType, ...)
* /Rules            → Business invariants & specifications
* /Services         → Domain services (only when logic doesn’t fit an entity)
* /Events           → Domain events (optional)
* /Common           → Base classes & shared domain abstractions (Entity, AggregateRoot)

**Dependencies**: None (inner-most layer)

## StatWeaver.Engine.Application

### Project Type
.NET Class Library<br>

### Responsibility
Use cases, orchestration, CQRS contracts, and application flow

### Contains

* Commands & Queries
* Handlers
* DTOs
* Validation
* Repository / query abstractions
* Result & error abstractions

### Folder Structure

* /Features → Feature slices (recommended)
  * /Games → List/Get game + version use cases
    * /Commands
      * /CreateGame → Command + handler + request-specific DTOs/validators
      * /UpdateGame → Command + handler + request-specific DTOs/validators
      * /DeleteGame → Command + handler
    * /Queries
      * /GetGame → Query + handler + response DTOs
      * /GetGames → Query + handler + response DTOs
      * /GetGameVersions → Query + handler + response DTOs  
  * /Builds         → Create/Update/Get/Calculate build use cases
    * /Commands → Build write use cases
    * /Queries → Build read use cases
  * ...
  * /ReferenceData  → Skills/Stats/Tags lookup use cases (optional)
* /Abstractions     → Interfaces (repositories, IClock, ICurrentUser, ...)
  * /CQRS           → Messaging contracts for the application layer (ICommand, IQuery, ICommandHandler, IQueryHandler)
  * /Persistence    → Data access contracts used by the application layer (e.g. IGameRepository, IGameQueries)
  * /Services       → Cross-cutting application service contracts
* /DTOs             → Application DTOs (use-case level contracts)
* /Validation       → Validators (FluentValidation or custom)
* /Mapping          → Mapping profiles (AutoMapper optional)
* /Errors           → Result types, error codes, exceptions mapping
* /Common           → Cross-cutting helpers (paging, request context)

### Placement Rules for Commands, Queries and Handlers

* **Commands** belong inside the feature-specific folder:
      /Features/[Feature]/Commands/[UseCase]
* **Command Handlers** belong in the same use-case folder as their command.
* **Queries** belong inside the feature-specific folder:
      /Features/[Feature]/Queries/[UseCase]
* **Query Handlers** belong in the same use-case folder as their query.
* **Feature-specific DTOs** should live alongside the corresponding command/query when they are only used by that use case.
* **Shared DTOs** can be placed in /DTOs when reused across multiple features.

**Dependencies**: Domain

## StatWeaver.Engine.Infrastructure

**Project Type**: .NET Class Library (EF Core)<br>
**Responsibility**: Technical implementations

**Contains**:

* DbContext
* EF configurations
* Migrations
* Repository implementations
* Seeding logic
* External integrations

**Folder Structure**:

* /Persistence
  * /DbContexts        → StatWeaverDbContext & factory classes  
  * /Configurations     → IEntityTypeConfiguration<> mappings
  * /Migrations         → EF Core migrations (auto-generated)
  * /Seeding            → Reference data initialization (Games, Skills, Stats)
  * /Interceptors       → SaveChanges interceptors (audit handling, etc.)
  * /Conventions        → Global EF conventions (string lengths, defaults)
* /Repositories         → Concrete implementations of Application abstractions
  * /Builds             → Build-specific repositories & projections
  * /Games              → Game & version repositories
  * /Common             → Shared base repository logic & helpers
* /UnitOfWork           → Optional transaction orchestration
* /Serialization        → JSON converters (ExtraJson handling, custom types)
* /Time                 → Infrastructure implementations (e.g., SystemClock)
* /Identity             → ICurrentUser implementation (future auth support)
* /ServiceRegistration  → AddInfrastructure(...) extension & infrastructure service wiring

**Dependencies**: Application, Domain

## StatWeaver.Engine.API

**Project Type**: ASP.NET Core Web API<br>
**Role**: Startup Project<br>
**Responsibility**: HTTP layer & application composition root

**Contains**:

* Controllers
* Middleware
* DI configuration
* Swagger/OpenAPI setup

**Folder Structure**:

* /Controllers      → REST endpoints (thin controllers)
* /Contracts        → API-specific request/response models (optional separation)
* /Middleware       → Exception handling, logging, correlation, etc.
* /Filters          → Action/Result filters (optional)
* /Auth             → Authentication/Authorization (future)
* /OpenApi          → Swagger configuration, examples
* /CompositionRoot  → Service registration (modules, pipeline wiring)
* Program.cs        → Host & HTTP pipeline
* appsettings*.json → Environment configuration

**Dependencies**: Application, Infrastructure (composition root)

## StatWeaver.Engine.GameModules.[GameName]

**Project Type**: .NET Class Library<br>
**Responsibility**: Game-specific extensions

**Contains**:

* Seed data
* Custom rule providers
* DI registration
* Optional overrides

**Folder Structure**:

* /Registration     → DI registration extension methods (Add[GameName]Module)
* /Data             → Seed/import files (JSON/CSV) + loaders
* /Rules            → Game-specific stat calculation providers
* /Overrides        → Optional engine override implementations
* /Mapping          → Game-to-core mapping helpers
* /Validation       → Game-specific validation (optional)

**Dependencies**: Application, Domain

## Testing Structure

Testing is split by test type, not by forcing one shared base class across all projects. SQL Server / EF Core integration test infrastructure is separated from pure unit tests.

### Recommended Test Projects

* StatWeaver.Engine.Application.Tests     → Application handler tests / use-case tests
* StatWeaver.Engine.Domain.Tests          → Pure domain unit tests
* StatWeaver.Engine.Infrastructure.Tests  → Repository / persistence integration tests (optional)
* StatWeaver.Engine.API.Tests             → API integration tests (optional)
* StatWeaver.Engine.Testing               → Shared test utilities and reusable test infrastructure

**Project Type**

.NET Class Library (Test utility library)

**Responsibility**:

Provides reusable test infrastructure and helper utilities shared across multiple test projects.

**Typical Contents**:
* Integration test base classes (e.g., `SqlServerIntegrationTestBase`)
* API test base classes (`ApiIntegrationTestBase`)
* Test data builders
* Fakes / stubs
* Custom assertions
* General testing helpers

**Dependencies:**

* StatWeaver.Engine.Infrastructure (for `DbContext` and EF configuration when required)
* Microsoft.EntityFrameworkCore
* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.VisualStudio.TestTools.UnitTesting

Other test projects ("Application.Tests", "Domain.Tests", "Infrastructure.Tests", "API.Tests") may reference this project to reuse shared testing infrastructure.

### Recommended Folder Structure for StatWeaver.Engine.Testing

* /TestInfrastructure → Shared test base classes and reusable test setup
  * SqlServerIntegrationTestBase.cs
  * ApiIntegrationTestBase.cs → optional, for WebApplicationFactory / API tests later
* /Builders → Test data builders (GameBuilder, GameVersionBuilder, ...)
* /Fakes → Reusable fakes / stubs / mocks
* /Assertions → Custom assertions and test helpers
* /Common → Shared testing utilities

### Usage Rules

* SqlServerIntegrationTestBase should be used only for tests that require a real SQL Server / EF Core database
* Domain.Tests should usually not inherit from SqlServerIntegrationTestBase
* Application.Tests may use SqlServerIntegrationTestBase when testing handlers against a real migrated database.
* Infrastructure.Tests are a natural place for SqlServerIntegrationTestBase
* Api.Tests should typically use a dedicated ApiIntegrationTestBase later instead of the SQL base class directly
* Shared test utilities that are reused across multiple test projects should live in StatWeaver.Engine.Testing

### Responsibility Split

* Domain.Tests → fast unit tests without database dependencies
* Application.Tests → handler/use-case tests, optionally with real database integration
* Infrastructure.Tests → persistence and repository tests
* API.Tests → full-stack HTTP integration tests
* Testing → reusable base classes, builders, fakes and helpers 

## Dependency Rules
* API → Application → Domain
* Infrastructure → Application & Domain
* GameModules → Application & Domain
* Domain never depends on outer layers.

# Core Engine Responsibilities

* Managing games and versions
* Managing builds and character classes
* Handling skill and passive selections
* Applying stat modifiers
* Providing calculation endpoints

# Database Strategy

* Relational core schema
* Hybrid identity strategy (int + Guid + Identifikation)
* Audit fields (_CreatedAt, _ModifiedAt)
* GameId as partition key
* Version-aware reference data

# Extensibility Strategy

* To integrate a new game:
* Create a GameModule project
* Register services via DI
* Provide seed data
* Implement custom calculation logic