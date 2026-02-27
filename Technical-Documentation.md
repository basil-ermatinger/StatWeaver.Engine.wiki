# Vision & Goal

The StatWeaver Engine i a modular, multi-game RPG build planning platform designed to serve as a reusable foundation for multiple RPG systems.
The goal is to provide a clean, extensible engine that supports:

* Multiple games and versioned content
* Character classes and builds
* Skills, passive trees, and items
* Stats and modifier-based calculations
* Modular game-specific extensions

# High-Level Architecture
## Backend
* ASP.NET Core Web API - HTTP interface & host
* Entity Framework Core - ORM & persistence
* Microsoft SQL Server - relational database
* Clean Architecture - layered separation

## Frontend
* Framework to be defined
* Modular feature-based structure
* Skill tree visualization via graph rendering libraries

# Architectural Principle
* Clear separation of concerns (Domain, Application, Infrastructure, API)
* Game-agnostic core with modular game extensions
* Stronly typed relational model with flexible JSON extensions
* Extensible stat calculation engine
* Version-aware data modeling

# Solution Structure
The solution follows a strict Clean Architecture approach. Each layer is implemented as a separate project to enforce dependency boundaries and long-term scalability.

## StatWeaver.Engine.Domain
**Project type**: .Net Class Library
**Responsibility**: Pure domain model and business rules. No external framework dependencies.

**Contains**:
* Entities (Game, Skill, Build, Stat, etc.)
* Enums
* Domain Services (when logic doesn't belong to a single entity)
* Base abstraction (Entity, AggregateRoot)

**Folder Structure**
* /Entities        → Core domain aggregates
* /Enums           → Domain-specific enumerations

**Dependencies**: None (inner-most layer)
